---
aliases:
  - "Introduction"
source: "https://bevy.org/learn/book/intro/"
---

# Giới thiệu

## Bevy là gì?

Bevy là một game engine hiện đại, được viết bằng Rust và lấy ECS (Entity Component System) làm nền tảng. Bevy sẽ mãi mãi [miễn phí và có mã nguồn mở](https://github.com/bevyengine/bevy)! Chúng tôi hướng tới những mục tiêu sau đây.

- **Đầy đủ tính năng** — Cung cấp trọn bộ tính năng cho cả 2D và 3D.
- **Đơn giản** — Dễ làm quen với người mới và đủ linh hoạt cho người dùng chuyên sâu.
- **Có cấu trúc module** — Chỉ dùng những gì bạn cần. Thay thế những gì bạn không thích.
- **Nhanh** — Logic của app cần chạy nhanh và chạy song song khi có thể.
- **Hiệu quả** — Thời gian compile ngắn và tốc độ refresh nhanh giúp bạn rút ngắn mỗi vòng lặp phát triển.

Trong thực tế, điều này có nghĩa là bạn sẽ làm việc như sau.

- Bạn mô hình hóa game state dưới dạng dữ liệu trong ECS.
- Bạn biểu diễn hành vi bằng các system đọc và ghi dữ liệu đó.
- Bạn xây dựng chức năng bằng cách kết hợp các phần nhỏ, độc lập theo từng module.
- Bạn có thể dùng cùng một ngôn ngữ và bộ công cụ để xem xét code của engine, code trong hệ sinh thái và code game của mình.

Ban đầu, cách làm này có thể khiến bạn thấy lạ, nhất là nếu bạn từng dùng các engine theo mô hình object-oriented. Nhưng đừng lo, bạn sẽ sớm hiểu ra thôi.

## Ai xây dựng Bevy?

Hàng trăm [người đóng góp trong cộng đồng](https://bevy.org/learn/contribute/introduction) cùng phát triển Bevy một cách công khai. Không cá nhân hay công ty nào sở hữu Bevy, nên cũng không có bên nào được toàn quyền quyết định người khác có thể sử dụng Bevy ra sao.

[Bevy Foundation](https://bevy.org/foundation/) là một tổ chức phi lợi nhuận theo mục 501(c)(3), được thành lập để phát triển Bevy và giúp mọi người học cách sử dụng Bevy.

## Bevy Book là gì?

Cuốn sách này là [tài liệu giải thích](https://diataxis.fr/) các ý tưởng cốt lõi của Bevy. Bạn có thể đọc từ đầu đến cuối hoặc chuyển thẳng đến những phần mình quan tâm.

Nếu mới làm quen với Bevy, bạn hãy [đọc chương đầu tiên](02%20Ba%20chữ%20E,%20C%20và%20S.md) trước khi tiếp tục. Chương này giới thiệu từ vựng về ECS và các thuật ngữ cốt lõi bạn sẽ cần trong phần còn lại của sách. Sau đó, bạn có thể dùng thanh bên để chuyển đến bất kỳ chương nào mình cần. Chúng tôi đã cố gắng sắp xếp các chương theo một trình tự hữu ích, nhưng mỗi chương đều được viết sao cho bạn có thể đọc ngay cả khi chưa đọc các chương trước.

Nếu muốn có cái nhìn bao quát hơn về hệ sinh thái tài liệu của Bevy (hướng dẫn bắt đầu nhanh, ví dụ, tài liệu API và nhiều nội dung khác), hãy xem [Tài liệu đọc thêm](../11%20Further%20Reading/01%20Tài%20liệu%20đọc%20thêm.md).

Nếu đang cân nhắc xem Bevy có phù hợp với dự án của mình hay không, bạn hãy đọc [Bevy có phù hợp với dự án của bạn không?](../10%20Is%20Bevy%20Right%20for%20Your%20Project/01%20Bevy%20có%20phù%20hợp%20với%20dự%20án%20của%20bạn%20không.md).

> [!info] Sửa đổi và bổ sung
>
> Cũng như mọi tài liệu tốt, Bevy Book liên tục được cập nhật.
>
> Nếu phát hiện vấn đề, bạn hãy [gửi nhanh một PR](https://github.com/bevyengine/bevy-website/pulls). Các file dùng để tạo cuốn sách này đều là file Markdown và nằm trong `content/learn/book`. Nếu muốn refactor nội dung nào đó hoặc thêm một mục mới, bạn hãy đọc [Hướng dẫn đóng góp](https://bevy.org/learn/contribute/introduction/). Chúng tôi rất vui được chào đón bạn gia nhập cộng đồng Bevy!

---

[Mục lục](../README.md) · [Ba chữ E, C và S →](02%20Ba%20chữ%20E,%20C%20và%20S.md) · [Bản gốc](https://bevy.org/learn/book/intro/)
