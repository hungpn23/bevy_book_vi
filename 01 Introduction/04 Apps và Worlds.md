---
aliases:
  - "Apps and Worlds"
source: "https://bevy.org/learn/book/intro/apps-worlds/"
---

# Apps và Worlds

Những khái niệm cốt lõi cuối cùng mà mọi người dùng Bevy cần nắm đều liên quan đến cách tổ chức dữ liệu. Một **World** lưu trữ dữ liệu ECS của chúng ta, còn một **App** lưu trữ một [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html) và điều khiển vòng lặp bên ngoài chi phối cách game vận hành.

## Worlds

World chứa toàn bộ dữ liệu trong game hoặc ứng dụng của bạn. Mọi thứ chúng ta đã nói đến từ đầu tới giờ đều thuộc một trong hai nhóm, hoặc là dữ liệu *được lưu trữ* trong một [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html) (entities, components, resources), hoặc là các thao tác *được thực hiện trên* một [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html) (systems, queries, commands). Trong mô hình database, world *chính là* database.

Bạn có thể có nhiều world, cũng có thể có một world mà không cần app, nhưng trường hợp phổ biến hơn cả là chạy một world duy nhất trong một **app** duy nhất.

## Apps

Bevy cung cấp một runtime multi-threaded có cấu trúc module, gọi là [`App`](../04%20The%20Game%20Loop/02%20App.md). Nếu từng dùng web server, có lẽ bạn sẽ thấy những ý tưởng cơ bản về app khá quen thuộc. Bạn cấu hình app bằng các thiết lập và logic, sau đó gọi `run()` để bước vào update loop. Cụ thể như sau.

```rust
use bevy::prelude::*;

fn main() {
    App::new()                          // Create a new app
        .add_systems(Update, my_system) // Configure its behavior
        .run();                         // Enter a run loop
}
```

Trong hầu hết các trường hợp, world sẽ nằm trong app của bạn. App chịu trách nhiệm lập lịch và thực thi các system, đồng thời truyền dữ liệu vào và ra khỏi các system đó một cách phù hợp.

Bạn cũng có thể cấu hình app bằng những module có thể tái sử dụng gọi là [plugin](../05%20Modular%20Architecture/02%20Plugins.md).

```rust
App::new()
    .add_plugins((DefaultPlugins, PlayerPlugin, TreePlugin))
    .run();
```

## Các bước tiếp theo

Đến đây, bạn đã có đủ những gì cần thiết để bắt đầu [khám phá các ví dụ của chúng tôi](https://github.com/bevyengine/bevy/tree/latest/examples#examples) hoặc đi sâu vào phần còn lại của cuốn sách.

Các chương còn lại của cuốn sách không theo trình tự tuyến tính. Bạn có thể đọc hoặc tra cứu chúng theo bất kỳ thứ tự nào.

---

[← Resources, Queries và Commands](03%20Resources,%20Queries%20và%20Commands.md) · [Mục lục](../README.md) · [Lưu trữ dữ liệu →](../02%20Storing%20Data/01%20Lưu%20trữ%20dữ%20liệu.md) · [Bản gốc](https://bevy.org/learn/book/intro/apps-worlds/)
