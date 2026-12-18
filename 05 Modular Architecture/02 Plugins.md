---
aliases:
  - "Plugins"
source: "https://bevy.org/learn/book/modular-architecture/plugins/"
---

# Plugins

**Plugins** là công cụ quan trọng nhất để tổ chức các dự án Bevy của chúng ta, cho phép chúng ta chia logic sang nhiều file, dễ dàng bật/tắt hành vi để kiểm tra và tái sử dụng chức năng giữa các dự án.

Plugin phù hợp nhất để tổ chức code theo từng chức năng. Những cái tên như `WorldGenPlugin`, `InventoryPlugin` hay `AudioPlugin` đều hợp lý. Trong mỗi plugin, bạn có thể khởi tạo resource, thêm system, thiết lập observer, đăng ký type và nói chung là thực hiện các bước thiết lập cần thiết để subsystem hoạt động. Hoàn tất các bước đó là plugin đã làm xong việc. Nó biến mất, còn các system và resource mà nó thêm vào vẫn tiếp tục hoạt động để đảm nhiệm chức năng ấy.

Ở trung tâm, [`Plugin`](https://docs.rs/bevy/latest/bevy/app/trait.Plugin.html) trait cực kỳ đơn giản. Nó trông hơi giống như thế này:

```rust
trait Plugin {
    fn build(&self, app: &mut App) {}
}
```

Hãy cùng phân tích điều đó:

- Vì đây là một trait, chúng ta cần thực hiện việc implement nó cho một type do người dùng định nghĩa.
- `build` nhận `&self`, cho phép bạn thay đổi hành vi dựa trên giá trị.
- Method này nhận một reference `&mut App`, cho phép bạn thoải mái thay đổi state của [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html).
  - Thêm system qua [`App::add_systems`](https://docs.rs/bevy/latest/bevy/app/struct.App.html?search=add#method.add_systems) là method phổ biến và quan trọng nhất.
  - Như đã nói trong phần về [apps](../04%20The%20Game%20Loop/02%20App.md), [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html) chứa một [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html), cho phép bạn thêm resource, thực hiện query, spawn entity và làm nhiều việc khác.
- Vì điều này đơn giản đến vậy, chúng ta có thể chỉ copy và dán code từ `main.rs` vào các plugin khi chúng ta sẵn sàng dọn dẹp.

Hãy cùng xem cách nó hoạt động trong thực tế:

```rust
// We don't have any config, so a unit struct works fine
struct PlayerPlugin;

impl Plugin for PlayerPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(Update, check_if_player_is_dead);
    }
}

App::new().add_plugins(PlayerPlugin);
```

Vì plugin của chúng ta đơn giản đến vậy (không cần cấu hình nào và chỉ sử dụng method `build`), chúng ta có thể thay vì chọn sử dụng [blanket impl cho mọi function nhận `&mut App`](https://docs.rs/bevy/latest/bevy/app/trait.Plugin.html#impl-Plugin-for-T):

```rust
fn player_plugin(app: &mut App){
    app.add_systems(Update, check_if_player_is_dead);
}

App::new().add_plugins(player_plugin);
```

Sự lựa chọn này chủ yếu mang tính phong cách: phong cách "fn plugin" hơi ngắn gọn, nhưng phong cách "struct plugin" lại dễ dàng thay đổi hơn nếu bạn phát hiện rằng plugin của mình cần thêm tính năng trong tương lai.

## Cấu hình Plugins

Như đã gợi ý ở trên, bạn có thể dùng argument `&self` trong [`Plugin::build`](https://docs.rs/bevy/latest/bevy/app/trait.Plugin.html#tymethod.build) để thay đổi hành vi của plugin theo cấu hình truyền vào. Nhưng liệu bạn có *nên* dùng pattern này không?

Mỗi khi có thể, bạn nên ưu tiên sử dụng resource để cấu hình, cảnh báo người dùng về sự hiện diện của chúng thông qua tài liệu, và phản ứng động với các thay đổi trong giá trị của chúng.

Điều này vốn dĩ linh hoạt hơn, cho phép người dùng điều chỉnh các cài đặt ở runtime để đáp ứng các nhu cầu thay đổi. Nó *cũng* tương thích tốt hơn với các công cụ, cho phép người dùng dễ dàng kiểm tra và sửa đổi động các giá trị.

Nhưng đôi khi, giá trị được truyền vào *chỉ* có ý nghĩa khi được cung cấp một lần duy nhất, vào thời điểm định nghĩa plugin. Một ví dụ khá phổ biến cho trường hợp này là cho phép người dùng cấu hình schedule mà các system của plugin của bạn sẽ được thêm vào. Trong trường hợp đó, việc sử dụng một struct với các field làm type `Plugin` của bạn là lựa chọn tốt nhất và là lựa chọn duy nhất.

## Plugin Groups

Bạn có thể đã nhận ra rằng [`App::add_plugins`](https://docs.rs/bevy/latest/bevy/app/struct.App.html?search=add#method.add_plugins) là một method nhận `&mut App`. Điều đó có nghĩa là bạn có thể thêm plugin thông qua các plugin khác không? Có, có, đúng vậy.

Đối với code game, điều này có thể thực sự tiện lợi, cho phép bạn dễ dàng nhóm chức năng vào một hierarchy đẹp mắt.

Tuy nhiên, nếu bạn đang viết một thư viện, bạn có lẽ không nên lồng các plugin như vậy. Điều này có thể khiến việc theo dõi những gì đang xảy ra trở nên khó khăn hơn, và nó trở nên thách thức để vô hiệu hóa chọn lọc các plugin cho mục đích kiểm thử hoặc các công việc như "xây dựng một máy chủ".

Thay vào đó, bạn nên sử dụng một [`PluginGroup`](https://docs.rs/bevy/latest/bevy/app/trait.PluginGroup.html). Bạn có lẽ đã từng gặp những cái này rồi: [`DefaultPlugins`](https://docs.rs/bevy/latest/bevy/struct.DefaultPlugins.html) chính là một [`PluginGroup`](https://docs.rs/bevy/latest/bevy/app/trait.PluginGroup.html)!

[`PluginGroup`](https://docs.rs/bevy/latest/bevy/app/trait.PluginGroup.html) mang lại một vài tiện ích bổ sung hơn là chỉ đơn giản là đệ quy thêm các plugin:

1. Bạn có thể viết tài liệu chuyên biệt cho tập hợp các plugin.
2. Bạn có thể ghi đè giá trị của các plugin được chứa thông qua [`PluginGroup::set`](https://docs.rs/bevy/latest/bevy/prelude/trait.PluginGroup.html#method.set), từ đó thay đổi cấu hình mặc định.
3. Với [`PluginGroupBuilder`](https://docs.rs/bevy/latest/bevy/app/struct.PluginGroupBuilder.html), bạn có thể bật và tắt các plugin được chứa bên trong một cách gọn gàng.

## Thứ tự chạy và dependency giữa các plugin

Khi làm việc với nhiều plugin, hãy nhớ rằng về thực chất chúng chỉ là các function thay đổi [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html) ngay khi được gọi. Vì thế, các plugin [được đánh giá theo thứ tự bạn thêm chúng vào `App`](https://github.com/bevyengine/bevy/issues/1255). Điều này có thể gây ra những bug rất khó chịu khi người dùng làm những việc tưởng chừng vô hại như sắp xếp danh sách plugin theo thứ tự bảng chữ cái. Hãy cố gắng để plugin của bạn vẫn hoạt động ổn định trong những trường hợp như vậy.

Hiện tại, chưa có [chưa có cách chính thức để khai báo rằng một plugin cần có một plugin khác](https://github.com/bevyengine/bevy/issues/69). Sử dụng phương pháp [duck typing](https://en.wikipedia.org/wiki/Duck_typing), nơi bạn kiểm tra sự tồn tại của các resource cần thiết, là giải pháp ít tệ nhất hiện nay.

Tương tự, để tránh các bug khó phát hiện, theo mặc định, việc thêm cùng một plugin vào app nhiều lần sẽ gây panic. Bạn có thể thay đổi hành vi này bằng cách ghi đè implementation mặc định của method [`Plugin::is_unique`](https://docs.rs/bevy/latest/bevy/app/trait.Plugin.html#method.is_unique). Bạn cũng có thể dùng chính cách duck typing vừa nêu để kiểm tra xem plugin đã tồn tại chưa, tránh thêm lại plugin mà một dependency khác đã đưa vào.

## Vòng đời của `Plugin`

Khi một plugin được thêm thông qua [`App::add_plugins`](https://docs.rs/bevy/latest/bevy/app/struct.App.html?search=add#method.add_plugins), app sẽ gọi `Plugin::build`, và plugin thường truy cập và cấu hình world. Sau đó, khi app được chạy, một vài chức năng vòng đời plugin khác được gọi, và cuối cùng chúng ta bước vào vòng lặp chạy:

- App sẽ kiểm tra `Plugin::ready` cho đến khi tất cả các plugin đã thêm trả về `true`.
- App gọi `Plugin::finish` trên tất cả các plugin.
- App gọi `Plugin::cleanup` cho tất cả các plugin.
- App gọi function run loop trên chính nó.

Trong hầu hết các trường hợp, độ phức tạp này có thể hoàn toàn bị bỏ qua, nhưng khi làm việc với các hệ con yêu cầu khởi tạo trì hoãn, nó có thể hữu ích.

---

[← Kiến trúc module](01%20Kiến%20trúc%20module.md) · [Mục lục](../README.md) · [Tổ chức dự án →](03%20Tổ%20chức%20dự%20án.md) · [Bản gốc](https://bevy.org/learn/book/modular-architecture/plugins/)
