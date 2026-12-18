---
aliases:
  - "Hot Reloading Assets"
source: "https://bevy.org/learn/book/development-practices/hot-reloading/"
---

# Hot Reloading Assets

Khi chạy game của bạn, điều thường thấy là bạn phát hiện một số lỗi hoặc muốn thử nghiệm một số điều chỉnh nhỏ. Tuy nhiên, việc compile lại có thể chậm và yêu cầu bạn đóng game, dẫn đến mất state game.

Để làm điều này dễ dàng hơn, Bevy hỗ trợ **hot reloading**, cho phép bạn thay đổi asset của game và tự động tải các thay đổi này vào một bản chạy của game.

Hot reloading hữu ích trong quá trình phát triển, nhưng thường bạn sẽ không muốn đưa feature này vào game khi phát hành chính thức. Trừ khi chủ đích của bạn là hỗ trợ mod, hãy tắt các thiết lập này khi [phát hành dự án](../09%20Releasing%20Projects/01%20Phát%20hành%20dự%20án.md).

## Hot Reloading Assets

System asset luôn có khả năng xử lý các thay đổi đối với các file asset. Các nguồn asset có thể định nghĩa một [`AssetWatcher`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetWatcher.html), nhận một kênh để gửi bất kỳ thay đổi nào được phát hiện.

Đối với nguồn asset mặc định, bạn chỉ cần kích hoạt bộ theo dõi này bằng cách sử dụng flag `file_watcher`:

```sh
cargo run --features bevy/file_watcher
```

Khi bật feature này, các asset đã tải trong game sẽ tự động được tải lại mỗi khi file tương ứng thay đổi. Cụ thể, resource `Assets<T>` sẽ được cập nhật để chứa dữ liệu asset mới.

Để phát hiện các thay đổi xảy ra do hot-reloading, hãy lắng nghe [`AssetEvent::Modified`](https://docs.rs/bevy/latest/bevy/asset/enum.AssetEvent.html), hoặc sử dụng query filter [`AssetChanged`](https://docs.rs/bevy/latest/bevy/asset/prelude/struct.AssetChanged.html).

> [!info]
> Nếu cũng dùng embedded asset (qua macro [`load_embedded_asset!`](https://docs.rs/bevy/latest/bevy_asset_macro/macro.load_embedded_asset.html)), bạn có thể thấy hữu ích khi bật thêm feature `embedded_watcher`.

## Logic gameplay do Asset điều khiển

Khả năng tải lại asset (asset hot-reloading) hữu ích và mạnh mẽ đến mức một số dự án chọn tận dụng nó, và có chủ đích thiết kế game của họ để điều khiển các parameter cốt lõi của game thông qua asset, nhằm mục đích đơn giản hóa quá trình phát triển và chỉnh sửa.

Khi nói đến asset trong game, người ta thường nghĩ đến các asset phục vụ phần “nghệ thuật” (mesh, hình ảnh, âm thanh...). Tuy nhiên, về bản chất, không có gì ràng buộc pattern hay hạ tầng này với riêng các asset đó. Nếu bạn định nghĩa dữ liệu gameplay bằng các file văn bản có cấu trúc mà con người dễ đọc (như `.ron` hoặc `.json`), bạn cũng có thể hot reload các file này.

```ron
(
    items: {
        (
            value: 814380520,
        ): (
            name: "sword",
            description: "A sharp sword",
            value: 10,
            weight: 2.0,
            max_stack: 1,
        ),
        (
            value: 113295724,
        ): (
            name: "shield",
            description: "A sturdy shield",
            value: 5,
            weight: 5.0,
            max_stack: 1,
        ),
    },
)
```

Mỗi object này tương ứng với một struct Rust mà bạn có thể serialize (ghi ra đĩa) và deserialize (tải từ đĩa) nhờ crate [`serde`](https://docs.rs/serde/latest/serde/).

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize, PartialEq)]
struct Item {
    name: String,
    description: String,
    value: i32,
    weight: f32,
    max_stack: u8,
}
```

Bạn có thể đọc các file này để điền vào một "manifest" các object, lưu nó trong một resource:

```rust
use bevy::prelude::*;
use serde::{Deserialize, Serialize};

/// A strongly typed identifier for an object that can be stored in a manifest
#[derive(Component, Hash, PartialEq, Eq, Reflect, Serialize, Deserialize)]
pub struct Id<T> {
    value: u64,
    #[reflect(ignore)]
    #[serde(skip)]
    _phantom: core::marker::PhantomData<T>,
}


/// Contains the canonical data for all the items in the game.
#[derive(Debug, Resource, Asset, TypePath, Serialize, Deserialize, PartialEq)]
struct ItemManifest {
    items: HashMap<Id<Item>, Item>,
}
```

Các ID này được lưu trữ trong các component của bạn, sau đó các system sẽ tra cứu chúng khi cần tham chiếu giá trị. Vì các manifest của chúng ta là các file asset, bạn có thể tận dụng khả năng tải lại nóng để điều chỉnh hoặc cân bằng ngay lập tức chỉ bằng cách chỉnh sửa file tương ứng một cách trực tiếp.

Khi dữ liệu của bạn trở nên phức tạp hơn, cách tiếp cận của bạn cũng nên trở nên tinh vi hơn: chia quá trình thành nhiều bước để giải quyết các tham chiếu chéo giữa các object, thêm xử lý lỗi và v.v.

Dù workflow này có thể rất mạnh mẽ và tiện lợi, pattern này không phù hợp với mọi dự án. Khâu thiết lập tốn khá nhiều công sức, bạn phải đi qua nhiều lớp trung gian và dữ liệu không thể biểu diễn logic gameplay phức tạp đến mức tùy ý. Pattern này phù hợp nhất với những game có nhiều dữ liệu gameplay có cấu trúc cần tinh chỉnh. Chẳng hạn, nó rất hợp với game ARPG nhưng lại kém hiệu quả với game thuộc thể loại walking simulator.

> [!info]
>
> Trong ngành game, những game dùng pattern này đôi khi được gọi là “data-driven”. Đừng nhầm thuật ngữ này với “data-driven” theo nghĩa dùng dữ liệu để ra quyết định, hoặc với “data-oriented”, tức tổ chức game sao cho phù hợp với phần cứng bên dưới để chạy nhanh hơn. Để tránh nhầm lẫn, Bevy dùng thuật ngữ “asset-driven” khi nói về pattern này.
>

---

[← Rút ngắn thời gian compile](02%20Rút%20ngắn%20thời%20gian%20compile.md) · [Mục lục](../README.md) · [Kiểm thử ứng dụng Bevy →](04%20Kiểm%20thử%20ứng%20dụng%20Bevy.md) · [Bản gốc](https://bevy.org/learn/book/development-practices/hot-reloading/)
