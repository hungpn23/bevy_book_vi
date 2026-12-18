---
aliases:
  - "The World"
source: "https://bevy.org/learn/book/storing-data/world/"
---

# World

[`World`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html) là nơi chứa *đủ mọi thứ*. Entities, components, resources, assets — tất cả đều tồn tại trong một world. Đây là nơi lưu trữ dữ liệu của bạn.

## World dưới góc nhìn database

Nếu đã quen với các thuật ngữ của database SQL, bạn có thể hình dung world như một database. Cũng như database, world chứa nhiều bảng gọi là **Archetypes**. Mỗi [entity](02%20Entities%20có%20Components.md) là một bản ghi trong database này, được lưu dưới dạng một hàng trong một trong các bảng archetype. Các component trên entity tạo thành các cột của bảng archetype. Nhờ vậy, ta có thể lưu các bảng archetype dưới dạng mảng đặc, mỗi bảng chỉ chứa những entity có tập hợp component giống hệt nhau. Tuy nhiên, điều đó cũng có nghĩa là khi thêm hoặc gỡ component, ta phải chuyển entity từ bảng này sang bảng khác.

## Sử dụng World

Với một reference `&World`, bạn có thể đọc bất cứ thứ gì trong ECS. Với `&mut World`, bạn còn có thể ghi dữ liệu vào đó.

---

[← Thiết kế Components](03%20Thiết%20kế%20Components.md) · [Mục lục](../README.md) · [Queries →](05%20Queries.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/world/)
