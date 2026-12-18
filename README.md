# Bevy Book tiếng Việt

Bản dịch tiếng Việt không chính thức của [The Bevy Book](https://bevy.org/learn/book/intro/), tài liệu của cộng đồng Bevy về lập trình game 2D và 3D bằng Rust với Bevy Engine.

**50 trang · 11 phần** từ Entity Component System (ECS), Query, System và Game Loop đến rendering, quản lý asset, kiểm thử, profiling và phát hành game. Bản dịch giữ nguyên các ví dụ code và dùng thuật ngữ tiếng Anh để bạn dễ đối chiếu với [tài liệu API của Bevy](https://docs.rs/bevy/latest/bevy/).

## Cách đọc

- **Trên GitHub**, mở [Giới thiệu](01%20Introduction/01%20Giới%20thiệu.md) hoặc chọn một trang trong mục lục. Cuối mỗi trang có liên kết chuyển trang và đối chiếu bản gốc.
- **Trong Obsidian**, clone repository hoặc tải ZIP và giải nén. Chọn **Open folder as vault** rồi mở thư mục chứa file `README.md` này. Các hình minh họa dùng đường dẫn gốc và cần kết nối mạng.

```sh
git clone https://github.com/hungpn23/bevy_book_vi.git
```

## Nguồn và giấy phép

Bản dịch được thực hiện và rà soát với sự hỗ trợ của AI, dựa trên [bevyengine/bevy-website, commit 55d698a](https://github.com/bevyengine/bevy-website/tree/55d698a34d6f325885f5998667b3402d93acd55f/content/learn/book). Nội dung trên website có thể thay đổi sau mốc này.

Copyright © 2020 Bevy Engine · [Giấy phép MIT](LICENSE)

## Mục lục

### 01 · [Giới thiệu](01%20Introduction/01%20Giới%20thiệu.md)

- [Ba chữ E, C và S](01%20Introduction/02%20Ba%20chữ%20E,%20C%20và%20S.md)
- [Resources, Queries và Commands](01%20Introduction/03%20Resources,%20Queries%20và%20Commands.md)
- [Apps và Worlds](01%20Introduction/04%20Apps%20và%20Worlds.md)

### 02 · [Lưu trữ dữ liệu](02%20Storing%20Data/01%20Lưu%20trữ%20dữ%20liệu.md)

- [Entities có Components](02%20Storing%20Data/02%20Entities%20có%20Components.md)
- [Thiết kế Components](02%20Storing%20Data/03%20Thiết%20kế%20Components.md)
- [World](02%20Storing%20Data/04%20World.md)
- [Queries](02%20Storing%20Data/05%20Queries.md)
- [Resources](02%20Storing%20Data/06%20Resources.md)
- [Relations](02%20Storing%20Data/07%20Relations.md)
- [Lưu trữ dữ liệu cục bộ của System](02%20Storing%20Data/08%20Lưu%20trữ%20dữ%20liệu%20cục%20bộ%20của%20System.md)

### 03 · [Control Flow](03%20Control%20Flow/01%20Control%20Flow.md)

- [Systems](03%20Control%20Flow/02%20Systems.md)
- [Bỏ qua một số System](03%20Control%20Flow/03%20Bỏ%20qua%20một%20số%20System.md)
- [States](03%20Control%20Flow/04%20States.md)
- [Commands](03%20Control%20Flow/05%20Commands.md)
- [Xử lý lỗi](03%20Control%20Flow/06%20Xử%20lý%20lỗi.md)
- [Change Detection](03%20Control%20Flow/07%20Change%20Detection.md)
- [Events](03%20Control%20Flow/08%20Events.md)
- [Vòng đời của Component](03%20Control%20Flow/09%20Vòng%20đời%20của%20Component.md)
- [Messages](03%20Control%20Flow/10%20Messages.md)
- [Điều khiển theo thời gian](03%20Control%20Flow/11%20Điều%20khiển%20theo%20thời%20gian.md)

### 04 · [Game Loop](04%20The%20Game%20Loop/01%20Game%20Loop.md)

- [App](04%20The%20Game%20Loop/02%20App.md)
- [Schedules](04%20The%20Game%20Loop/03%20Schedules.md)
- [Time](04%20The%20Game%20Loop/04%20Time.md)

### 05 · [Kiến trúc module](05%20Modular%20Architecture/01%20Kiến%20trúc%20module.md)

- [Plugins](05%20Modular%20Architecture/02%20Plugins.md)
- [Tổ chức dự án](05%20Modular%20Architecture/03%20Tổ%20chức%20dự%20án.md)

### 06 · [Renderer của Bevy](06%20The%20Bevy%20Renderer/01%20Renderer%20của%20Bevy.md)

- [Kiến trúc rendering của Bevy](06%20The%20Bevy%20Renderer/02%20Kiến%20trúc%20rendering%20của%20Bevy.md)
- [Pipelined Rendering](06%20The%20Bevy%20Renderer/03%20Pipelined%20Rendering.md)
- [Cameras](06%20The%20Bevy%20Renderer/04%20Cameras.md)

### 07 · [Assets](07%20Assets/01%20Assets.md)

- [Asset Framework của Bevy](07%20Assets/02%20Asset%20Framework%20của%20Bevy.md)
- [Tải trước Assets](07%20Assets/03%20Tải%20trước%20Assets.md)
- [Assets tùy chỉnh](07%20Assets/04%20Assets%20tùy%20chỉnh.md)
- [Xử lý Assets](07%20Assets/05%20Xử%20lý%20Assets.md)

### 08 · [Thực hành phát triển](08%20Development%20Practices/01%20Thực%20hành%20phát%20triển.md)

- [Rút ngắn thời gian compile](08%20Development%20Practices/02%20Rút%20ngắn%20thời%20gian%20compile.md)
- [Hot Reloading Assets](08%20Development%20Practices/03%20Hot%20Reloading%20Assets.md)
- [Kiểm thử ứng dụng Bevy](08%20Development%20Practices/04%20Kiểm%20thử%20ứng%20dụng%20Bevy.md)

### 09 · [Phát hành dự án](09%20Releasing%20Projects/01%20Phát%20hành%20dự%20án.md)

- [Profiling](09%20Releasing%20Projects/02%20Profiling.md)
- [Biên dịch bản release](09%20Releasing%20Projects/03%20Biên%20dịch%20bản%20release.md)
- [Giảm lượng code cần compile](09%20Releasing%20Projects/04%20Giảm%20lượng%20code%20cần%20compile.md)
- [Tạo thư viện cho Bevy](09%20Releasing%20Projects/05%20Tạo%20thư%20viện%20cho%20Bevy.md)

### 10 · [Bevy có phù hợp với dự án của bạn không?](10%20Is%20Bevy%20Right%20for%20Your%20Project/01%20Bevy%20có%20phù%20hợp%20với%20dự%20án%20của%20bạn%20không.md)

### 11 · [Tài liệu đọc thêm](11%20Further%20Reading/01%20Tài%20liệu%20đọc%20thêm.md)
