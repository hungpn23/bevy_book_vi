---
aliases:
  - "Asset Processing"
source: "https://bevy.org/learn/book/assets/processing/"
---

# Xử lý Assets

Đến đây, chúng ta vẫn hình dung asset đơn giản là “những thứ trên ổ đĩa mà bạn muốn đưa vào bộ nhớ”. Trên thực tế, asset có hai “trạng thái”. Một là các file “thô” bạn có được trong quá trình phát triển (từ Internet, từ họa sĩ trong nhóm, v.v.). Hai là các asset “đã qua xử lý”, sẵn sàng dùng trong game. Với một số asset, hai dạng này giống hệt nhau, bạn chỉ việc phát hành kèm game những file asset đã nhận được. Tuy nhiên, một số asset cần được chuyển sang dạng phù hợp hơn để dùng trong game.

Lấy một ví dụ, việc sử dụng một texture với độ phân giải cực cao trong game của bạn (có lẽ) không phải là điều bạn muốn. Điều này làm tăng kích thước tải xuống, làm chậm tốc độ tải và có khả năng làm giảm hiệu năng hiển thị. Đây sẽ là "file thô" của bạn. Thông thường, các phiên bản chất lượng cao như vậy sẽ được nén, thu nhỏ kích thước, v.v., trước khi được sử dụng trong game. Phiên bản cuối cùng này là phiên bản đã sẵn sàng cho game của chúng ta.

Chúng ta có thể bật **asset processing** để thực hiện việc chuyển đổi này. Khi tính năng này được bật, các processor đã đăng ký sẽ tự động xử lý những asset trong thư mục `assets` để tạo ra các phiên bản sẵn sàng dùng trong game. Game sẽ tự động sử dụng các asset đã qua xử lý (bạn không cần thay đổi gì thêm).

> [!info]
>
> Dù có thể bật asset processing ngay trước khi phát hành để thực hiện những bước như nén dữ liệu, chúng tôi **rất** khuyến khích bạn quyết định ngay từ đầu dự án xem có dùng tính năng này hay không. Nhìn chung, **không có gì bảo đảm** rằng quá trình xử lý sẽ hoàn toàn trong suốt với code sử dụng asset. Chẳng hạn, “phiên bản sẵn sàng dùng trong game” của file `.gltf` thực tế có thể là một asset `Scene`, khác với asset `Gltf`. Hai loại này có cấu trúc hoàn toàn khác nhau! Bevy chủ ý không bảo đảm rằng asset sau khi xử lý sẽ có cùng type với asset ban đầu. Bạn cũng có thể hình dung asset processing như một **quá trình import**. Khi import một file, bạn có thể nhận về một type hoàn toàn khác.
>

Bước đầu tiên để bật tính năng xử lý asset là thiết lập `AssetPlugin::mode` cho phù hợp.

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins.set(AssetPlugin {
            mode: AssetMode::Processed,
            ..Default::default()
        }))
        .run();
}
```

Điều này cho Bevy biết sử dụng các phiên bản đã xử lý của asset. Để xử lý asset trong quá trình phát triển, hãy đặt tính năng `asset_processor` trên `bevy`/`bevy_asset` (nên **không đặt** khi xuất bản game của bạn).

Bây giờ, tất cả còn lại là thêm các processor để bắt đầu xử lý các asset. Ví dụ, khi bật tính năng `compressed_image_saver`, nó sẽ tự động thêm một asset processor cho các file `.png` để nén và ghi chúng (trong bộ nhớ) dưới định dạng `.basisu`.

> [!warning]
>
> Theo mặc định, asset đã xử lý được ghi vào `imported_assets/` (thay vì thư mục asset “thông thường” là `assets/`). **Đừng** đưa các asset đã xử lý vào hệ thống quản lý phiên bản (version control). Thư mục `imported_assets/` _chỉ nên chứa dữ liệu hoàn toàn tạm thời_. Bạn có thể xóa thư mục này và Bevy sẽ tự động xử lý lại các asset. Nói cách khác, trong quá trình phát triển, các asset ở thư mục `assets/` mới là “source of truth”.
>
> Ngược lại, khi xuất bản, bạn nên xuất bản thư mục `imported_assets/` thay vì thư mục `assets/`. Thư mục `imported_assets/` chứa các asset đã sẵn sàng cho game, chính là những gì game xuất bản của bạn nên sử dụng!
>

## Tự viết Asset Processors

Bevy cung cấp một số processor phổ biến, nhưng có rất nhiều processor liên quan đến game (hoặc thậm chí là liên quan đến asset) có thể cần thiết cho người dùng. Nếu bạn cần một processor mà Bevy không cung cấp, bạn có thể tạo ra một!

Trait [`Process`](https://docs.rs/bevy/latest/bevy/asset/processor/trait.Process.html) là trait ở cấp thấp nhất dành cho việc xử lý asset. Implementation của [`Process`](https://docs.rs/bevy/latest/bevy/asset/processor/trait.Process.html) nhận một `&mut dyn Reader` và phải ghi asset đã xử lý vào một `&mut dyn Writer`. Đây là phiên bản linh hoạt nhất của interface này, dù hơi rườm rà. Việc implement trực tiếp [`Process`](https://docs.rs/bevy/latest/bevy/asset/processor/trait.Process.html) cho phép bạn tối ưu cho rất nhiều trường hợp sử dụng (chẳng hạn như xử lý từng phần nhỏ dữ liệu từ reader để tránh phải nạp cả file vào bộ nhớ).

Tuy nhiên, trên thực tế, hầu hết người dùng chỉ cần cách xử lý đơn giản nhất là load file, thay đổi asset theo cách nào đó (thậm chí có thể đổi cả type của nó) rồi lưu lại. Để làm việc này, ta có type [`LoadTransformAndSave`](https://docs.rs/bevy/latest/bevy/asset/processor/struct.LoadTransformAndSave.html). Bạn chỉ cần chỉ định [`AssetLoader`](https://docs.rs/bevy/latest/bevy/asset/trait.AssetLoader.html) dùng để load, [`AssetTransformer`](https://docs.rs/bevy/latest/bevy/asset/transformer/trait.AssetTransformer.html) cần áp dụng và [`AssetSaver`](https://docs.rs/bevy/latest/bevy/asset/saver/trait.AssetSaver.html) dùng để lưu là đã có một implementation mới của [`Process`](https://docs.rs/bevy/latest/bevy/asset/processor/trait.Process.html).

Cho đến nay, chúng ta sẽ giả định rằng chúng ta có ba thứ này: `MyLoader`, `MyTransformer`, và `MySaver` (chúng ta sẽ mô tả chúng chi tiết hơn sau). Để đăng ký processor, hãy sử dụng `register_asset_processor`:

```rust
// This type alias is **not** required. However it makes using the processor a little easier!
type MyProcessor = LoadTransformAndSave<MyLoader, MyTransformer, MySaver>;
// It's up to you to create the transformer and saver. In this case, we assume they both have a
// `new` function. The loader must be separately registered (see below).
app.register_asset_processor(MyProcessor::new(MyTransformer::new(), MySaver::new()));
```

Đến đây, bạn có thể dùng processor thông qua các file meta (xem thêm bên dưới). Tuy nhiên, phần lớn processor được thiết kế để áp dụng cho mọi asset có cùng phần mở rộng file nhất định. Bạn có thể làm điều này khá dễ dàng như sau.

```rust
// That type alias came in handy! We can reuse it here to set which extension it should process.
app.set_default_processor::<MyProcessor>("my_file_extension");
// We can also register more extensions to process.
app.set_default_processor::<MyProcessor>("smolext");
```

Bây giờ, bất kỳ asset nào như `blah.my_file_extension` hay `cute.smolext` sẽ tự động được xử lý bởi processor của chúng ta.

### AssetLoader

Đây chính là asset loader đã đề cập trong phần [Assets tùy chỉnh](04%20Assets%20tùy%20chỉnh.md). Lưu ý rằng `LoadTransformAndSave` chỉ có thể dùng asset loader của bạn nếu loader đó đã được đăng ký.

### AssetTransformer

Trait này nhận một type [`AssetInput`](https://docs.rs/bevy/latest/bevy/asset/transformer/trait.AssetTransformer.html#associatedtype.AssetInput) và chuyển đổi nó thành type [`AssetOutput`](https://docs.rs/bevy/latest/bevy/asset/transformer/trait.AssetTransformer.html#associatedtype.AssetOutput). Cách bạn thực hiện phép chuyển đổi này hoàn toàn tùy thuộc vào bạn! Trong ví dụ dưới đây, chúng ta chỉ gọi method `NewAssetType::new` với giá trị asset gốc:

```rust
#[derive(TypePath)]
struct MyTransformer;

impl AssetTransformer for MyTransformer {
    type AssetInput = MyAssetType;
    type AssetOutput = NewAssetType;
    type Settings = ();
    type Error = BevyError;

    async fn transform<'a>(
        &'a self,
        mut asset: TransformedAsset<Self::AssetInput>,
        _settings: &Self::Settings,
    ) -> Result<TransformedAsset<Self::AssetOutput>, Self::Error> {
        // Do something to produce the output type. Here we imagine our asset type has a `new`
        // function that takes `&MyAssetType`.
        let new_asset = NewAssetType::new(asset.get());

        // Using `replace_asset` keeps all the "subassets" from the initial asset load. In practice,
        // this means all the handles in the original `asset` will remain valid.
        Ok(asset.replace_asset(new_asset))
    }
}
```

Đương nhiên, [`AssetInput`](https://docs.rs/bevy/latest/bevy/asset/transformer/trait.AssetTransformer.html#associatedtype.AssetInput) phải khớp với type [`AssetLoader::Asset`](https://docs.rs/bevy/latest/bevy/asset/trait.AssetLoader.html#associatedtype.Asset) từ loader của chúng ta.

### AssetSaver

Trait này nhận một [`TransformedAsset`](https://docs.rs/bevy/latest/bevy/asset/transformer/struct.TransformedAsset.html) và ghi nó dưới dạng bytes vào [`Writer`](https://docs.rs/bevy/latest/bevy/asset/io/type.Writer.html) được cung cấp. Cách nó ghi các bytes này là tùy thuộc vào bạn! Điều này phụ thuộc rất lớn vào định dạng file. Phần lớn thời gian, điều này được thực hiện bằng cách sử dụng crate [`serde`](https://docs.rs/serde/latest/serde/) để tạo các implementation cho serialization và deserialization, sau đó là một crate định dạng như [`ron`](https://docs.rs/ron/latest/ron/).

Ngoài ra, [`AssetSaver`](https://docs.rs/bevy/latest/bevy/asset/saver/trait.AssetSaver.html) phải chỉ định loader sẽ dùng để load output. Nhờ đó, asset sau khi xử lý sẽ được load bằng một loader thực sự đọc được định dạng đã ghi.

```rust
#[derive(TypePath)]
struct MySaver;

impl AssetSaver for MySaver {
    type Asset = NewAssetType;
    type Settings = ();
    type Error = BevyError;
    type OutputLoader = NewAssetLoader;

    async fn save(
        &self,
        writer: &mut Writer,
        asset: SavedAsset<'_, '_, Self::Asset>,
        _settings: &Self::Settings,
        _asset_path: AssetPath<'_>,
    ) -> Result<NewAssetLoader::Settings, BevyError> {
        // Note: this is a simplified example where we assume we have no "subassets". If we did,
        // we'd likely need to "encode" those subassets in some way in our output data.
        let ron_string = ron::to_string(asset.get())?;
        writer.write_all(&ron_string).await?;
        Ok(NewAssetLoader::Settings::default())
    }
}
```

Cũng như với các [`AssetLoader`](https://docs.rs/bevy/latest/bevy/asset/trait.AssetLoader.html), bạn cần “encode” type của mình bằng một cách nào đó, có thể dùng [`serde`](https://docs.rs/serde/latest/serde/) hoặc công cụ khác. Bạn có thể phải tạo một phiên bản “serializable” của asset. Phần [Assets tùy chỉnh](04%20Assets%20tùy%20chỉnh.md) mô tả việc này chi tiết hơn.

## File meta

Trong suốt phần mô tả cách implement [`LoadTransformAndSave`](https://docs.rs/bevy/latest/bevy/asset/processor/struct.LoadTransformAndSave.html), ta đã bỏ qua các associated type `Settings` khác nhau. Những type này cho phép processor cung cấp các thiết lập để thay đổi cách xử lý từng asset. Với [`LoadTransformAndSave`](https://docs.rs/bevy/latest/bevy/asset/processor/struct.LoadTransformAndSave.html), bạn có thể điều chỉnh thiết lập riêng cho từng bước (load, transform và save). Vậy làm thế nào để cấu hình các thiết lập ấy cho một asset?

File meta! File meta cho phép bạn định nghĩa xem một asset có nên được xử lý/tải với processor/tải nào và với các cài đặt cho processor/tải đó. File meta mặc định cho một asset có thể được tạo bằng [`AssetProcessor::write_default_meta_file_for_path`](https://docs.rs/bevy/latest/bevy/asset/processor/struct.AssetProcessor.html#method.write_default_meta_file_for_path). Đối với một asset tại `path/to/my/asset.ext`, file meta được ghi vào `path/to/my/asset.ext.meta`. Dưới đây là một ví dụ về một file meta như vậy:

```ron
(
    meta_format_version: "1.0",
    asset: Process(
        processor: "LoadTransformAndSave<MyLoader, MyTransformer, MySaver>",
        settings: (
            loader_settings: (),
            transformer_settings: (),
            saver_settings: (),
        ),
    ),
)
```

Theo cấu hình trong file meta này, asset sẽ được xử lý bằng processor [`LoadTransformAndSave`](https://docs.rs/bevy/latest/bevy/asset/processor/struct.LoadTransformAndSave.html) mà ta tạo ở phần trước. Processor dùng các thiết lập đã chỉ định cho cả ba bước. Trong ví dụ này, các thiết lập chỉ là `()` nên ta chẳng có gì thú vị để cấu hình. Nhưng nếu muốn, ta hoàn toàn có thể làm vậy!

Như đã đề cập trước đó, chúng ta có thể sử dụng **bất kỳ** processor nào đã được đăng ký, không chỉ những processor đã được đăng ký làm processor mặc định cho một số định dạng file. Điều này cho phép bạn tạo các processor nhằm mục tiêu các asset cụ thể, thay vì tất cả các asset của một định dạng cụ thể.

### File meta cho thao tác “Load”

Bạn cũng có thể dùng file meta để cấu hình các [`AssetLoader`](https://docs.rs/bevy/latest/bevy/asset/trait.AssetLoader.html) ở bước load thay vì ở bước xử lý. Nhờ đó, bạn có thể bỏ qua bước xử lý cho một asset cụ thể bằng cách chỉ định rằng asset đó sẽ được load trực tiếp. Dưới đây là một file meta như vậy.

```ron
(
    meta_format_version: "1.0",
    asset: Load(
        loader: "MyLoader",
        settings: (),
    ),
)
```

Cách này đảm bảo asset tương ứng với file meta sẽ được load bằng `MyLoader` thay vì được xử lý bằng processor của chúng ta. Ta cũng có thể chỉ định các thiết lập (dù cũng như với processor, các thiết lập này chẳng có gì thú vị vì chúng chỉ là `()`).

Các meta file "Load" có thể được sử dụng **kể cả khi không có xử lý asset**. Chúng rất mạnh mẽ khi được kết hợp với các [`AssetLoader`](https://docs.rs/bevy/latest/bevy/asset/trait.AssetLoader.html) có thể cấu hình.

> [!info]
>
> Một trường hợp sử dụng phổ biến cho các "load" meta file này là thiết lập [`RenderAssetUsages`](https://docs.rs/bevy/latest/bevy/asset/struct.RenderAssetUsages.html) cho một asset. Việc thiết lập các asset render như mesh hoặc texture để sử dụng [`RenderAssetUsages::RENDER_WORLD`](https://docs.rs/bevy/latest/bevy/asset/struct.RenderAssetUsages.html#associatedconstant.RENDER_WORLD) chỉ cho phép dữ liệu mesh và texture chỉ tồn tại trên GPU, giải phóng RAM trên CPU để làm những việc khác. **Điều này có thể là một tối ưu hóa rất đáng giá.** Tuy nhiên, điều này cũng đi kèm với những lưu ý: vì dữ liệu không còn có mặt trên CPU, nó không thể được sử dụng bởi các system thông thường. Tuy nhiên, phần lớn các mesh và texture không được sử dụng theo cách này.
>

---

[← Assets tùy chỉnh](04%20Assets%20tùy%20chỉnh.md) · [Mục lục](../README.md) · [Thực hành phát triển →](../08%20Development%20Practices/01%20Thực%20hành%20phát%20triển.md) · [Bản gốc](https://bevy.org/learn/book/assets/processing/)
