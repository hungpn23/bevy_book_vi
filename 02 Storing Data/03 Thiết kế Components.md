---
aliases:
  - "Designing Components"
source: "https://bevy.org/learn/book/storing-data/designing-components/"
---

# Thiết kế Components

Trong những chương trước, bạn đã làm quen với các thao tác cơ bản trên component. Nhưng nếu muốn xây dựng những dự án phức tạp, bạn nên cân nhắc kỹ cách mô hình hóa lĩnh vực của mình bằng dữ liệu. Trong Bevy, điều đó thường có nghĩa là quyết định dữ liệu nào thuộc về component nào.

Chương này trình bày một số vấn đề tổng quát cần cân nhắc khi thiết kế component và giới thiệu thêm vài công cụ hữu ích khi lập kế hoạch tổ chức component.

## Hướng dẫn tổ chức Components

Theo thời gian, cộng đồng Bevy đã thống nhất một số lời khuyên tiêu chuẩn về cách cấu trúc và định nghĩa dữ liệu component:

- Hãy cố gắng giữ cho các component của bạn tương đối nhỏ.
  - Ta có thể đặt chức năng dùng chung trên một “required component” mà các bên cùng sử dụng (sẽ nói kỹ hơn ở phần dưới).
  - Xây dựng những system nhỏ, có tính module dựa trên hành vi chung.
  - Giảm lượng dữ liệu được lưu trữ để cải thiện hiệu năng cache và song song hóa system.
  - Hãy nhóm các thuộc tính vào cùng một component nếu bạn cần duy trì các invariant.
    - Ví dụ — _Lượng máu hiện tại của người chơi luôn nhỏ hơn hoặc bằng lượng máu tối đa của họ._
  - Ngoài ra, nếu cần các method hoạt động trên nhiều phần dữ liệu, hãy nhóm các thuộc tính lại trong một component duy nhất.
    - Ví dụ: _Tính khoảng cách giữa hai điểm._
- Các method đơn giản trên component giúp bạn viết code gọn gàng, dễ kiểm thử.
  - Các method giúp chúng ta dễ dàng hiểu rõ hơn về logic gameplay thực tế trong các system, và sửa lỗi trong một nơi duy nhất.
  - Những logic gắn liền với cách component hoạt động (như tung xúc xắc hoặc hồi máu) rất phù hợp để viết thành method.
  - Logic chỉ được lặp lại một lần thường thuộc về các system.
- **Marker components** (dùng unit struct) rất hữu ích khi bạn muốn mở rộng thiết kế.
  - Lọc theo sự có mặt hoặc vắng mặt của component thường nhanh và rõ ràng hơn là duyệt qua một danh sách các giá trị boolean.
    - Ví dụ: Nhanh chóng tìm kiếm "tất cả các entity là một `Tower`", hoặc "tất cả các entity là `Chilled`".
  - Hãy cố gắng mô hình hóa các nhóm có ý nghĩa ở nhiều mức trừu tượng và/hoặc dọc theo nhiều trục.
    - Ví dụ: `Unit`, `Ant`, `Combatant`, v.v.
- Component dạng enum cho phép bạn biểu đạt nhiều ý nghĩa và giúp giảm lỗi.
  - Enum có thể chứa dữ liệu khác nhau trong mỗi variant, cho phép bạn nắm bắt thông tin một cách hiệu quả.
  - Nếu bạn có một số lượng lựa chọn cố định cho một giá trị, hãy lưu nó dưới dạng enum.
    - Ví dụ: `Team::Red`, `Team::Blue`, `Team::Green`, `Team::Yellow`, v.v.
- Việc triển khai các trait như [`Add`](https://doc.rust-lang.org/std/ops/trait.Add.html) hoặc [`Display`](https://doc.rust-lang.org/std/fmt/trait.Display.html) có thể cung cấp hành vi hữu ích theo cách tự nhiên.
- Hãy sử dụng [`Deref`](https://doc.rust-lang.org/std/ops/trait.Deref.html) và [`DerefMut`](https://doc.rust-lang.org/std/ops/trait.DerefMut.html) cho các tuple struct chỉ có một phần tử (gọi là [newtypes](https://doc.rust-lang.org/rust-by-example/generics/new_types.html)).
  - Điều này cho phép bạn truy cập dữ liệu bên trong bằng `*my_component` thay vì `my_component.0`.
  - Quan trọng hơn, bạn có thể gọi trực tiếp các method của type được bọc bên trong ngay trên component của mình.
- Hãy cân nhắc định nghĩa các trait cho các component có liên quan.
  - Điều này cho phép bạn đảm bảo một giao diện nhất quán.
  - Cách này rất hiệu quả khi kết hợp với các generic system sử dụng trait bounds.

## Required Components

Trong chương trước, chúng ta đã xem xét cách nhiều component đơn giản có thể được kết hợp để tạo thành một entity phức tạp. Thường thì, một component nào đó sẽ cần các component khác để thực hiện bất kỳ tác dụng hữu ích nào. Ví dụ, có lẽ không có nhiều ý nghĩa khi đánh dấu một entity là `Combatant` nếu nó không có thêm `Life`.

Để tránh lỗi do bỏ sót (và đơn giản hóa việc spawn), Bevy cho phép bạn khai báo rằng một component cần có sự hiện diện của một component khác.

```rust
#[derive(Component)]
struct Life(u8);

#[derive(Component)]
#[require(Life)]
struct Combatant;
```

Ở đây, chúng ta đã chỉ cho engine rằng `Combatant` cần `Life`:

- _“Mỗi khi chèn một component `Combatant`, hãy chèn thêm một component `Life`.”_

Tuy nhiên, trong mệnh đề `require`, chúng ta chưa chỉ định cần cấp _bao nhiêu_ `Life` cho entity mới. Kết quả là entity nhận được `Life::default()`. Ta có thể làm tốt hơn bằng cách cung cấp biểu thức khởi tạo.

```rust
#[derive(Component)]
struct Life(u8);

#[derive(Component)]
#[require(Life(10))]
struct Combatant;
```

Như vậy, theo mặc định mỗi `Combatant` sẽ nhận được 10 `Life`. Tuy nhiên, đây chỉ là giá trị mặc định. Bạn có thể ghi đè nó bằng cách khai báo tường minh component `Life` trong bundle ban đầu lúc spawn hoặc chèn component này vào sau.

Macro `require` là cách đơn giản nhất để khai báo các required component. Bạn cũng có thể định nghĩa chúng bằng code khi tự implement trait [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html). Hãy xem tài liệu của trait [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html) để biết hướng dẫn mới nhất.

## Tái sử dụng logic cho Components

Có thể bạn đã nghe rằng (trong ECS) các component chỉ là "dữ liệu" và không thể hoặc không nên lưu trữ logic. Thông thường, lời khuyên này là đúng đắn; thực hiện logic trong các system dựa trên sự có mặt/không có mặt của component và giá trị của chúng thì nhanh và có thể dẫn đến thiết kế game linh hoạt tạo ra hành vi nổi lên thú vị.

Tuy nhiên, giống như mọi lời khuyên, nó cũng có giới hạn về tính hợp lệ. Khả năng thực hiện các thao tác phổ biến hoặc phức tạp trên dữ liệu một cách nhất quán chính là nền tảng của một sự trừu tượng hóa tốt. Hãy định nghĩa các thao tác này một lần, sử dụng chúng ở mọi nơi, và nếu bạn cần sửa đổi chúng thì chỉ cần cập nhật chúng một lần duy nhất.

Có nhiều công cụ giúp bạn tái sử dụng logic liên quan đến component. Chúng ta sẽ liệt kê chúng theo độ phức tạp tăng dần. Trong hầu hết trường hợp, các trait và method đơn giản là đủ, nhưng biết thêm những công cụ mạnh hơn cũng rất hữu ích.

### Methods và Traits của các type `Component`

Component chỉ là các type Rust: struct, enum, hoặc thậm chí là tuple struct (trong số các type khác)! Giống như bất kỳ type Rust nào, bạn có thể định nghĩa các method cho các type này và implement các trait cho chúng.

```rust
#[derive(Component)]
pub struct Life {
  current: u32,
  max: u32,
}

impl Life {
  fn set(&mut self, new: u32) {
    self.current = if new > self.max {
      self.max
    } else {
      new
    }
  }
}

impl Sub<u32> for Life {
  type Output = Life;

  fn sub(self, rhs: u32) -> Self::Output {
    self.current = self.current.saturating_sub(rhs)
  }
}
```

Đặt các field ở chế độ private có thể rất hữu ích để bảo đảm các invariant quan trọng luôn được duy trì. Trong ví dụ trên, ta dùng cách này để bảo đảm lượng máu _hiện tại_ không thể vượt quá lượng máu _tối đa_.

### Lưu function bên trong component

Đôi khi bạn muốn lưu ngay trên component một phần logic dành riêng cho một trường hợp cụ thể, với độ phức tạp tùy ý. Nhu cầu này thường xuất hiện khi làm UI hoặc xây dựng hành vi giống như script. Bạn muốn từng instance của những object tương tự nhau có thể thực hiện hành vi dễ tùy chỉnh để phản hồi một tín hiệu nào đó (chẳng hạn khi có người nhấn nút hoặc khi người chơi tương tác với một vật thể). Các pattern mô tả ở đây chạy tương đối chậm (do cache locality kém) và khó debug hơn, nhưng có thể dễ sử dụng hơn những cách dựa vào rất nhiều marker component.

Mẫu cốt lõi ở đây là lưu một [trait object](https://doc.rust-lang.org/reference/types/trait-object.html) được sở hữu bên trong component của bạn, thường là trong một [`Box`](https://doc.rust-lang.org/stable/std/boxed/struct.Box.html).

Ví dụ đơn giản nhất là lưu một `Box<dyn Command>`:

```rust
#[derive(Component)]
struct ClickableProp {
  on_click: Box<dyn Command + Clone>
}

// This is an observer!
// We're listening to picking events here!
fn handle_clickable_props(trigger: On<Pointer<Click>>, query: Query<&ClickableProp>, mut commands: Commands){
  let Ok(clickable_prop) = query.get(trigger.entity()) else {
    return;
  };

  commands.queue(clickable_prop.on_click)
}
```

Điều này có thể được lặp lại với các trait khác: [`Event`](https://docs.rs/bevy/latest/bevy/ecs/event/trait.Event.html) và [`Message`](https://docs.rs/bevy/latest/bevy/ecs/message/trait.Message.html) rất mạnh mẽ nếu bạn muốn kết nối vào logic hiện có.

Lưu [one-shot systems](../03%20Control%20Flow/02%20Systems.md) có thể giúp bạn diễn đạt ý định còn rõ hơn nữa. Hãy xem [ví dụ về callback](https://github.com/bevyengine/bevy/blob/latest/examples/ecs/callbacks.rs) để biết cách áp dụng pattern này.

Nếu kết quả benchmark cho thấy bạn cần cải thiện hiệu năng của pattern này, hãy cân nhắc chuyển sang [function pointers](https://doc.rust-lang.org/std/primitive.fn.html). Tuy nhiên, bạn sẽ phải đánh đổi một phần tính linh hoạt. Khi dùng function pointer, bạn không thể dùng các method của trait, cũng không thể capture môi trường xung quanh lúc tạo chúng.

### Truy cập dữ liệu bên ngoài Component

Khi logic của bạn ngày càng trở nên phức tạp, bạn có thể sẽ phát hiện rằng mình cần truy cập dữ liệu từ nhiều entity, component, hoặc thậm chí là resources cùng lúc một cách lặp đi lặp lại. Ví dụ, bạn có thể phát hiện rằng mình cần thực hiện liên tục:

- Cập nhật index của tilemap khi chỉnh sửa dữ liệu tile.
- Tạo animation cho một goblin bằng cách thay đổi cả vũ khí của nó lẫn entity gốc.
- Kiểm tra xem một kỹ năng có thể được sử dụng hay không bằng cách xem lượng mana sẵn có, thời gian chờ và khoảng cách đến mục tiêu.

Việc sao chép các đoạn logic phức tạp này có thể vừa dễ gây lỗi, vừa nhàm chán! Ý tưởng đầu tiên của bạn nên là hỏi "Chúng ta có thể gộp dữ liệu này thành một component duy nhất không?", nhưng điều đó không phải lúc nào cũng khả thi (thậm chí đôi khi vì những lý do nằm ngoài tầm kiểm soát của bạn).

Một cách để trừu tượng hóa những thao tác tra cứu ECS phức tạp như vậy là dùng các derive macro có sẵn để tạo các type [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html), [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html) và [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) của riêng mình. [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) và [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html) hữu ích khi dữ liệu nằm trong các component riêng biệt trên cùng một entity và rất dễ kết hợp với nhau (bạn luôn có thể bổ sung thêm các phần tử vào [`Query`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Query.html)!). Còn [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) phù hợp nhất khi bạn cần truy cập nhiều entity khác nhau, resource, command, message hoặc những dạng dữ liệu khác trong cùng một đoạn logic.

Chỉ riêng việc định nghĩa các type này đã giúp giảm boilerplate và hạn chế lỗi. Khi chúng ta triển khai method cho chúng, chúng còn mạnh hơn rất nhiều. Các method đó sẽ tự động kết hợp dữ liệu từ nhiều nguồn khác nhau vào một thao tác nguyên tử duy nhất. Khi làm việc với các type [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) tùy chỉnh, hãy nhớ rằng bạn có thể triển khai method cho các type [`QueryData::Item`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html#associatedtype.Item) được sinh tự động (và bị ẩn trong tài liệu). Nhờ vậy, bạn có thể định nghĩa thao tác áp dụng cho một phần tử riêng lẻ trong các query phức tạp của mình.

---

[← Entities có Components](02%20Entities%20có%20Components.md) · [Mục lục](../README.md) · [World →](04%20World.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/designing-components/)
