---
aliases:
  - "Bevy's Asset Framework"
source: "https://bevy.org/learn/book/assets/bevy-s-asset-framework/"
---

# Asset Framework của Bevy

**Assets** có hai đặc điểm then chốt quyết định cách Bevy làm việc với chúng.

1. Bạn có thể load và unload chúng lúc runtime (thay vì đưa chúng vào code của game). Thông thường, asset được lưu trong filesystem trên ổ đĩa của người dùng.
2. Chúng thường rất lớn: các file asset có thể đạt hàng megabyte, trong khi các component lưu trữ dữ liệu điển hình chỉ được đo bằng byte.

Đặc điểm đầu tiên có nghĩa là chúng ta cần công cụ để tải (và dỡ) asset một cách linh hoạt trong lúc chạy. [`AssetServer`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetServer.html) đảm nhiệm việc này, xử lý quá trình phức tạp chuyển đường dẫn của asset thành dữ liệu có thể sử dụng trong bộ nhớ. Đặc điểm thứ hai có nghĩa là ta rất muốn tránh lưu nhiều bản sao của cùng một asset vì mức sử dụng RAM và VRAM thường là một giới hạn lớn đối với hiệu năng game.

Trong Bevy, mỗi asset thuộc type `A` có một bản chuẩn duy nhất, lưu trong resource tương ứng là [`Assets<A>`](https://docs.rs/bevy/latest/bevy/asset/struct.Assets.html). Object 3D được lưu trong `Assets<Mesh>`, hình ảnh trong `Assets<Image>`, font trong `Assets<Font>`, và cứ như vậy với từng type implement trait [`Asset`](https://docs.rs/bevy/latest/bevy/prelude/trait.Asset.html).

Khi muốn dùng các asset này trong game, ta lưu một [`Handle<A>`](https://docs.rs/bevy/latest/bevy/asset/struct.Handle.html) trong component liên quan để reference tới dữ liệu asset đã lưu. Điều này có nghĩa là bản thân các component như [`Mesh3d`](https://docs.rs/bevy/latest/bevy/mesh/struct.Mesh3d.html) hay [`Sprite`](https://docs.rs/bevy/latest/bevy/sprite/struct.Sprite.html) chỉ lưu reference đến dữ liệu asset chứ không trực tiếp lưu dữ liệu đó.

> [!info]
>
> Khi bạn load một asset từ cùng một đường dẫn, Bevy không đọc lại dữ liệu từ ổ đĩa để tạo bản sao mới. Các lời gọi trùng nhau được loại bỏ dựa trên [`AssetPath`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetPath.html).
>

Tiếp đó, các system khác nhau đọc những handle lưu trong component này, tra cứu asset mà chúng trỏ tới rồi dùng thông tin đó để làm những việc như “render chúng” hoặc “xác định va chạm”.

Cách giải thích này giúp bạn hình dung rất rõ luồng dữ liệu chính của asset trong Bevy. Tuy vậy, vẫn còn một vài chi tiết tinh tế đáng tìm hiểu trong chương này, chẳng hạn như cách thay đổi asset và cơ chế reference counting của handle.

Nhưng trước khi đi sâu vào chuyện đó, hãy tải những asset đầu tiên của chúng ta!

## Kiến thức cơ bản về việc tải Assets

Việc tải một asset khá đơn giản.

1. Hãy gọi load trên asset của bạn: `AssetServer::load("bevy_bird.png")`, ví dụ.
2. Nó sẽ cung cấp cho bạn một handle cho asset.
3. Hãy đặt handle bên trong một component cần dữ liệu asset để điều khiển hình dạng, hành vi hoặc âm thanh của nó.

```rust
// Breaking the steps down for clarity
fn spawn_bevy_bird_verbose(mut commands: Commands, asset_server: Res<AssetServer>) {
    // AssetServer::load takes a relative path:
    // we're looking inside the "assets" folder for the "branding" subdirectory,
    // then looking for the file named "bevy_bird_dark.png"
    let handle_to_bevy_bird_image: Handle<Image> = asset_server.load("branding/bevy_bird_dark.png");

    commands.spawn(Sprite {
        image: handle_to_bevy_bird_image,
        ..default()
    });
}

// In practice, you'd use something more like this
fn spawn_bevy_bird_idiomatic(mut commands: Commands, asset_server: Res<AssetServer>) {
    commands.spawn(Sprite::from_image(
        asset_server.load("branding/bevy_bird_dark.png"),
    ));
}
```

> [!info]
>
> Bevy tìm asset trong thư mục `assets`. Trong quá trình phát triển, thư mục này nên nằm trong thư mục dự án, cùng cấp với `Cargo.toml` của binary crate. Khi bạn phát hành game, thư mục `assets` cần nằm cùng cấp với file binary cuối cùng.
>
> Hành vi này phù hợp với hầu hết dự án. Tuy nhiên, bạn có thể ghi đè hành vi đó bằng cách đặt biến môi trường `BEVY_ASSET_ROOT` cho chương trình hoặc thiết lập `AssetPlugin::file_path`.
>

Theo mặc định, Bevy tải asset bất đồng bộ. Nghĩa là chương trình sẽ không dừng lại để chờ asset tải xong. Nếu cố dùng handle của asset ngay, có thể bạn sẽ gặp tình trạng object không được render, âm thanh không phát, v.v. Bạn có thể gọi `AssetServer::load("bevy_bird.png")` và nhận về [`Handle<Image>`](https://docs.rs/bevy/latest/bevy/asset/struct.Handle.html) dùng để tạo [`Sprite`](https://docs.rs/bevy/latest/bevy/sprite/struct.Sprite.html), nhưng có thể bạn chưa nhìn thấy ngay hình ảnh `"bevy_bird.png"` trong game.

Hầu hết game xử lý tình huống này bằng cách hiển thị một màn hình chờ trong lúc tải asset. Trong Bevy, bạn có thể làm việc đó bằng [`AssetServer::load_state`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetServer.html#method.load_state), một method cho phép bạn kiểm tra trạng thái tải của asset, cùng một số method khác của [`AssetServer`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetServer.html) có chức năng tương tự. Trang [Tải trước Assets](03%20Tải%20trước%20Assets.md#Chờ%20tải%20Assets) minh họa một phiên bản của chức năng này (không dùng màn hình riêng).

> [!info]
>
> Trong khi việc tải dữ liệu dưới dạng asset phức tạp hơn nhiều so với việc hardcode nó, việc làm như vậy lại mở khóa [asset hot reloading](../08%20Development%20Practices/03%20Hot%20Reloading%20Assets.md). Điều này cho phép chúng ta thay đổi file asset trong quá trình test và thấy những thay đổi đó được phản ánh theo thời gian thực.
>

## So sánh thay đổi Handle và thay đổi Asset

Hiểu rõ sự khác biệt giữa [`Handle<A>`](https://docs.rs/bevy/latest/bevy/asset/struct.Handle.html) và [`Assets<A>`](https://docs.rs/bevy/latest/bevy/asset/struct.Assets.html) trở nên rất quan trọng khi bạn muốn thay đổi asset. Bạn nên thay đổi handle mà sprite của bạn đang giữ, hay là asset mà handle đó trỏ đến?

Cả hai cách tiếp cận này đều sẽ thay đổi cách sprite của bạn trông, và cả hai đều hợp lệ để thực hiện, nhưng hiệu ứng của chúng khác nhau ở hai khía cạnh quan trọng:

- Thay đổi _handle_ sẽ đổi asset [`Image`](https://docs.rs/bevy/latest/bevy/render/texture/struct.Image.html) mà entity sprite của bạn đang trỏ đến.
  - Điều này chỉ ảnh hưởng đến entity bạn chỉ định.
  - Bạn có thể nghĩ về nó như là thay thế một `&` reference bằng một `&` reference khác.
- Thay đổi _asset_ sẽ đổi dữ liệu bên dưới mà handle đang trỏ đến.
  - Thao tác này ảnh hưởng đến *tất cả* entity trỏ đến cùng asset đó.
  - Điều này giống như việc thay đổi dữ liệu thực tế mà một `&` reference đang trỏ đến.

Để thay đổi một handle (90% các trường hợp):

```rust
fn swap_player_image(
    mut sprite: Single<&mut Sprite, With<Player>>,
    asset_server: Res<AssetServer>,
) {
    // Only this entity's appearance changes;
    // other sprites are unaffected
    sprite.image = asset_server.load("new_image.png");
}
```

Để thay đổi chính asset bên dưới (10% trường hợp), ta làm như sau.

```rust
fn fade_enemy_image_asset(
    sprite: Single<&Sprite, With<EnemyToFade>>,
    mut images: ResMut<Assets<Image>>,
) {
    if let Some(image) = images.get_mut(&sprite.image) {
        // Every entity using this image will be affected!
        for y in 0..image.height() {
            for x in 0..image.width() {
                if let Ok(mut color) = image.get_color_at(x, y) {
                    color.set_alpha(color.alpha() / 2.0);
                    let _ = image.set_color_at(x, y, color);
                }
            }
        }
    }
}
```

> [!warning]
>
> Rendering là một trong những phần sử dụng asset nhiều nhất trong Bevy. Nó dùng hình ảnh và model mà ta load để tạo ra những pixel đẹp mắt. Để làm được điều đó, ta cần nạp dữ liệu vào VRAM trên GPU thay vì RAM thông thường phía CPU. Vì thế, bạn có thể cấu hình một số [`RenderAsset`](https://docs.rs/bevy/latest/bevy/render/render_asset/trait.RenderAsset.html) để unload dữ liệu phía CPU và tiết kiệm một lượng RAM đáng kể.
>
> Điều này có thể gây khó khăn khi bạn muốn sửa dữ liệu asset. Dù asset vẫn ở trạng thái đã load, dữ liệu thực tế (như dữ liệu pixel của ảnh) đã được chuyển sang GPU. Bạn có thể cấu hình hành vi này bằng cách đặt [`RenderAssetUsages`](https://docs.rs/bevy/latest/bevy/asset/struct.RenderAssetUsages.html) khi load asset.
>

## Handles sử dụng cơ chế reference counting

Type [`Handle`](https://docs.rs/bevy/latest/bevy/asset/struct.Handle.html) có thể được hiểu như một [smart pointer](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html) với hai tính chất chính:

1. Nó sử dụng [`AssetId`](https://docs.rs/bevy/latest/bevy/asset/enum.AssetId.html) để reference đến asset mà nó trỏ, thay vì một con trỏ thực sự.
2. Nó được [reference-counted](https://doc.rust-lang.org/std/rc/index.html): khi tất cả các handle dẫn đến một asset nào đó bị thả, asset đó sẽ được unload.

Mỗi khi một handle được tạo (hoặc clone), bộ đếm số handle tham chiếu đến asset này tăng thêm một. Khi handle bị drop (do bị thay thế, do despawn entity, gỡ component hoặc xóa resource lưu handle), bộ đếm giảm đi một. Nếu lúc đó số handle tham chiếu đến asset về không, dữ liệu sẽ được unload.

Hành vi này khá hữu ích, vì nó cho phép chúng ta động spawn và despawn các entity phụ thuộc vào dữ liệu asset khác nhau mà không cần giữ tất cả asset của chúng mãi mãi. Nếu dữ liệu asset không được unload khi không còn sử dụng, nó sẽ, về cơ bản, là một memory leak.

Tuy nhiên, bạn cần lưu ý hành vi này khi muốn tải trước asset. Việc tải trước tất cả asset sẽ chẳng có tác dụng nếu bạn drop các handle ngay sau đó, vì như vậy bạn đang báo cho hệ thống asset rằng mình không cần các asset đó nữa! Bạn phải tìm cách giữ lại chúng. Một resource lưu cấu trúc như `HashMap<String, Handle<Image>>` có thể đáp ứng tốt nhu cầu này. Một số game lại chọn tạo một tập hợp các entity hoặc scene đã tải sẵn nhưng được ẩn đi để có thể nhanh chóng clone chúng vào game khi cần.

---

[← Assets](01%20Assets.md) · [Mục lục](../README.md) · [Tải trước Assets →](03%20Tải%20trước%20Assets.md) · [Bản gốc](https://bevy.org/learn/book/assets/bevy-s-asset-framework/)
