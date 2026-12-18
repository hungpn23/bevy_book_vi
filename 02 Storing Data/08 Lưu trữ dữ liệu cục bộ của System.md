---
aliases:
  - "System-Local Data Storage"
source: "https://bevy.org/learn/book/storing-data/local-system-param/"
---

# Lưu trữ dữ liệu cục bộ của System

ECS còn có thể lưu dữ liệu ở một nơi nữa, đó là ngay trong các system. Nhờ system parameter [`Local<T>`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Local.html), bạn có thể lưu dữ liệu vào cache từ lần chạy này sang lần chạy tiếp theo của cùng một system.

Trong hầu hết trường hợp, dùng [resource](06%20Resources.md) sẽ linh hoạt hơn vì bạn có thể đọc và thay đổi nó từ các system khác. Tuy vậy, đôi khi bạn sẽ muốn làm những việc sau.

- Lưu state riêng của system về giá trị gần nhất.
- Duy trì cache chứa các kết quả trung gian để tăng hiệu quả tính toán.
- Tránh phải cấp phát một cấu trúc dữ liệu lớn mới ở mỗi frame.

Trong chính Bevy có hai trường hợp tiêu biểu sử dụng system parameter `Local`.

1. Trong abstraction [`MessageReader`](https://docs.rs/bevy/latest/bevy/ecs/message/struct.MessageReader.html), để theo dõi xem mỗi system đã đọc những event nào.
2. Trong các run condition như [`on_timer`](https://docs.rs/bevy/latest/bevy/time/common_conditions/fn.on_timer.html), để theo dõi thời gian đã trôi qua.

## Giá trị ban đầu

System parameter `Local` luôn được khởi tạo với một giá trị mặc định. Giá trị này do trait [`FromWorld`](https://docs.rs/bevy/latest/bevy/prelude/trait.FromWorld.html) hoặc trait [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html) xác định. Trait [`FromWorld`](https://docs.rs/bevy/latest/bevy/prelude/trait.FromWorld.html) cho phép bạn truy cập bất kỳ dữ liệu nào trong world, nhờ đó có thể thực hiện các bước khởi tạo phức tạp hơn.

Nếu chưa nghĩ ra giá trị mặc định phù hợp, hãy nhớ rằng [`Option<T>`](https://doc.rust-lang.org/core/option/enum.Option.html) có implement `Default`, ngay cả khi `T` không implement trait này!

```rust

struct NoGoodDefaultValue(u8);

fn increment_local_system_data(mut local: Local<Option<NoGoodDefaultValue>>){
    if local.is_none() {
        *local = Some(NoGoodDefaultValue(0));
    }

    local.as_mut().unwrap().0 += 1;
}
```

---

[← Relations](07%20Relations.md) · [Mục lục](../README.md) · [Control Flow →](../03%20Control%20Flow/01%20Control%20Flow.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/local-system-param/)
