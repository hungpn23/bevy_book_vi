---
aliases:
  - "App"
source: "https://bevy.org/learn/book/the-game-loop/app/"
---

# App

[`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html) là điểm vào của một game Bevy. App cho phép bạn cấu hình Bevy trước khi khởi động, chẳng hạn như đăng ký [systems](../03%20Control%20Flow/02%20Systems.md), khởi tạo [resources](../02%20Storing%20Data/06%20Resources.md), đăng ký [events](../03%20Control%20Flow/08%20Events.md), v.v. Sau khi cấu hình xong, bạn có thể khởi chạy app bằng [`App::run`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.run). Lời gọi này tiếp quản main thread và bước vào game loop.

Bạn có thể hình dung một `App` gồm ba phần.

+ Một [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/index.html) lưu trữ toàn bộ dữ liệu của app.
+ Một function chạy vòng lặp để thực thi [schedules](03%20Schedules.md).
+ Một tập hợp các [plugins](../05%20Modular%20Architecture/02%20Plugins.md). Chúng quan trọng đến mức xứng đáng có hẳn một phần riêng.

Hầu hết các thao tác cấu hình app (đăng ký system, v.v.) suy cho cùng đều là thay đổi world. Để đơn giản hóa việc này, [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html) chuyển tiếp lời gọi đến phần lớn API của [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/index.html). Bạn cũng có thể truy cập trực tiếp world qua [`App::world_mut`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.world_mut).

Điểm khác biệt chính giữa [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html) và world là function runner. Chính function này định nghĩa game loop và cũng như mọi thứ khác trong Bevy, bạn có thể cấu hình nó. Bạn có thể tự thiết lập runner bằng [`App::set_runner`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.set_runner), nhưng thường không cần làm vậy. Khi bạn dùng [`DefaultPlugins`](https://docs.rs/bevy/latest/bevy/struct.DefaultPlugins.html) hoặc [`MinimalPlugins`](https://docs.rs/bevy/latest/bevy/struct.MinimalPlugins.html), Bevy đã thiết lập runner sẵn cho bạn. Chúng ta sẽ tìm hiểu kỹ hơn về function runner trong chương về [vòng lặp tùy chỉnh](03%20Schedules.md).

---

[← Game Loop](01%20Game%20Loop.md) · [Mục lục](../README.md) · [Schedules →](03%20Schedules.md) · [Bản gốc](https://bevy.org/learn/book/the-game-loop/app/)
