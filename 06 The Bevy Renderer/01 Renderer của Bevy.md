---
aliases:
  - "The Bevy Renderer"
source: "https://bevy.org/learn/book/the-renderer/"
---

# Renderer của Bevy

Rất có thể bạn muốn game của mình có các yếu tố hình ảnh, chẳng hạn như thêm sprite cho nhân vật, dùng mesh 3D để biểu diễn vật thể hay thậm chí tạo shader tùy chỉnh cho các hiệu ứng hình ảnh độc đáo. Tất cả những trường hợp này đều cần đến **renderer**, công cụ cho phép bạn tùy chỉnh diện mạo cuối cùng của một chương trình đồ họa. Theo mặc định, Bevy cung cấp đầy đủ các công cụ rendering hiện đại cho cả game 2D và 3D.

Khi nói đến “Bevy Renderer”, thực ra chúng ta đang nói đến một tập hợp các crate và feature flag mà bạn có thể bật hoặc tắt để thêm chức năng cụ thể vào ứng dụng Bevy. Ví dụ, crate [`bevy_render`](https://docs.rs/bevy_render/latest/bevy_render/) chứa các tính năng rendering cốt lõi, còn các crate như [`bevy_light`](https://docs.rs/bevy_light/latest/bevy_light/) và [`bevy_shader`](https://docs.rs/bevy_shader/latest/bevy_shader/) lần lượt hỗ trợ chiếu sáng và các loại shader tùy chỉnh. Tất cả đều thuộc nhóm “render” và chúng ta sẽ lần lượt tìm hiểu chúng trong chương này.

---

[← Tổ chức dự án](../05%20Modular%20Architecture/03%20Tổ%20chức%20dự%20án.md) · [Mục lục](../README.md) · [Kiến trúc rendering của Bevy →](02%20Kiến%20trúc%20rendering%20của%20Bevy.md) · [Bản gốc](https://bevy.org/learn/book/the-renderer/)
