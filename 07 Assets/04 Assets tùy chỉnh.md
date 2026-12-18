---
aliases:
  - "Custom Assets"
source: "https://bevy.org/learn/book/assets/custom-assets/"
---

# Assets tùy chỉnh

Bevy cung cấp sẵn asset type cho đủ loại thao tác thông dụng, từ [`Mesh`](https://docs.rs/bevy/latest/bevy/mesh/struct.Mesh.html) đến [`Image`](https://docs.rs/bevy/latest/bevy/image/struct.Image.html) và [`AudioSource`](https://docs.rs/bevy/latest/bevy/prelude/struct.AudioSource.html). Tuy vậy, một số game có thể cần asset có type tùy chỉnh riêng. Như các trang trước đã giải thích, asset cho phép bạn truy cập dữ liệu mà không phải compile dữ liệu đó vào app, giúp rút ngắn mỗi vòng thử nghiệm và chỉnh sửa. Chẳng hạn, nếu làm game xây dựng bộ bài, bạn có thể định nghĩa mỗi lá bài là một asset chứa các chỉ số và mọi hiệu ứng đặc biệt của lá bài đó. Vì các lá bài không được compile vào app, muốn đổi chỉ số bạn chỉ cần sửa file.

## Định nghĩa một Asset Type

Việc tạo một asset type bắt đầu bằng việc định nghĩa type đó và derive trait [`Asset`](https://docs.rs/bevy/latest/bevy/asset/trait.Asset.html):

```rust
#[derive(Asset)]
struct Card {
    energy: u32,
    health: u32,
    effects: Vec<Effect>,
}
```

Nếu asset của bạn chứa bất kỳ [`Handle`](https://docs.rs/bevy/latest/bevy/asset/enum.Handle.html) hay [`UntypedHandle`](https://docs.rs/bevy/latest/bevy/asset/enum.UntypedHandle.html) nào, hãy đảm bảo bạn đã gán nhãn chúng với `#[dependency]`.

```rust
#[derive(Asset)]
struct Card {
    energy: u32,
    health: u32,
    #[dependency]
    art: Handle<Image>,
    effects: Vec<Effect>,
}
```

Nhờ vậy, những method như [`AssetServer::is_loaded_with_dependencies`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetServer.html#method.is_loaded_with_dependencies) có thể theo dõi cả asset tùy chỉnh của bạn lẫn mọi asset khác mà nó tham chiếu tới.

> [!info]
>
> Theo dõi này được thực hiện thông qua [`VisitAssetDependencies`](https://docs.rs/bevy/latest/bevy/asset/trait.VisitAssetDependencies.html) trait, có thể được derive độc lập từ [`Asset`](https://docs.rs/bevy/latest/bevy/asset/trait.Asset.html). Vì vậy, trong ví dụ trên, chúng ta có thể có:
>
> ```rust
> #[derive(Asset)]
> struct Card {
>     energy: u32,
>     health: u32,
>     #[dependency]
>     art: Handle<Image>,
>     #[dependency]
>     effects: Vec<Effect>,
> }
>
> #[derive(VisitAssetDependencies)]
> struct Effect {
>     #[dependency]
>     particles: Handle<Image>,
> }
> ```
>

Cuối cùng, trong function `main` của bạn, hãy gọi `init_asset` với asset type của bạn để đăng ký nó:

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .init_asset::<Card>()
        .run()
}
```

Giờ bạn có thể dùng type này với những thứ như `ResMut<Assets<Card>>`! Bạn có thể thêm các asset này bằng `add` và truy cập chúng giống như mọi asset khác.

## Tạo Asset Loader

Ở thời điểm này, asset type tùy chỉnh của chúng ta _đã_ hoàn toàn có thể sử dụng, tuy nhiên trong hầu hết các trường hợp, bạn sẽ muốn tạo một asset type tùy chỉnh để tải nó từ các file. Để làm điều này, chúng ta cần định nghĩa một asset loader: Bevy cần biết cách nó nên đọc các byte trên đĩa và chuyển đổi chúng thành asset type của bạn.

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .init_asset::<Card>()
        .register_asset_loader(CardLoader)
        .run()
}

struct CardLoader;

impl AssetLoader for CardLoader {
    type Asset = Card;
    type Settings = ();
    type Error = BevyError;

    async fn load(
        &self,
        reader: &mut dyn Reader,
        _settings: &Self::Settings,
        load_context: &mut LoadContext<'_>,
    ) -> Result<Card, Self::Error> {
        todo!()
    }

    fn extensions(&self) -> &[&str] {
        // We'll give our files the extension "card.ron".
        &["card.ron"]
    }
}
```

Điều này cung cấp cho chúng ta một khung cơ bản để làm việc, nhưng bạn có thể mở rộng nó thêm. Mỗi định dạng file đều khác nhau, nên các chi tiết cụ thể sẽ phụ thuộc vào tình huống riêng của bạn.

Trong ví dụ của chúng ta, chúng ta sẽ sử dụng định dạng `ron` để lưu trữ dữ liệu. Thông thường, điều này được thực hiện bằng cách sử dụng [`serde`](https://crates.io/crates/serde) và crate [`ron`](https://crates.io/crates/ron) - và chúng ta cũng sẽ sử dụng chiến lược này! Tuy nhiên, có một vấn đề: `Card` không thực hiện [`serde::Deserialize`](https://docs.rs/serde/1.0.228/serde/trait.Deserialize.html) (và thực tế là nó không thể). [`Handle`](https://docs.rs/bevy/latest/bevy/asset/enum.Handle.html) cũng không thực hiện [`serde::Deserialize`](https://docs.rs/serde/1.0.228/serde/trait.Deserialize.html).

Để giải quyết điểm nghẽn này, chúng ta có thể tạo một type **có** định nghĩa [`serde::Deserialize`](https://docs.rs/serde/1.0.228/serde/trait.Deserialize.html) (cùng với [`serde::Serialize`](https://docs.rs/serde/1.0.228/serde/trait.Serialize.html)), sau đó chúng ta có thể chuyển đổi nó thành type asset thực tế của chúng ta.

```rust
#[derive(Serialize, Deserialize)]
struct CardData {
    energy: u32,
    health: u32,
    // We've replaced our `art` handle with a string that we can load to get the actual handle.
    art_path: String,
    effects: Vec<EffectData>,
}

// This replaces our `todo` from before.
let mut buffer = vec![];
reader.read_to_end(&mut buffer).await?;
let card_data: CardData = ron::de::from_bytes(&buffer)?;

Ok(Card {
    energy: card_data.energy,
    health: card_data.health,
    // We perform a "nested load" to get the handle for our art from its path.
    art: load_context.load(card_data.art_path),
    effects: card_data.effects.map(EffectData::to_effect).collect(),
})
```

Chúng ta chỉ cần vậy thôi! Giờ ta có thể tải các `Card` như bất kỳ asset nào khác.

```rust
let exodia_leg: Handle<Card> = asset_server.load("exodia_s_leg.card.ron");
```

---

[← Tải trước Assets](03%20Tải%20trước%20Assets.md) · [Mục lục](../README.md) · [Xử lý Assets →](05%20Xử%20lý%20Assets.md) · [Bản gốc](https://bevy.org/learn/book/assets/custom-assets/)
