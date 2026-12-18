---
aliases:
  - "Is Bevy Right for Your Project?"
source: "https://bevy.org/learn/book/is-bevy-right-for-your-project/"
---

# Bevy có phù hợp với dự án của bạn không?

Chúng tôi thấy Bevy rất tuyệt, nhưng không phải dự án nào cũng phù hợp với Bevy. Hãy dùng thông tin trên trang này để đưa ra quyết định có cơ sở.

## Vì sao nên dùng Bevy?

Dùng Bevy rất thú vị! Bạn nên dùng Bevy trong những trường hợp sau.

- _Bạn thích Rust._
  - Đây là một ngôn ngữ hiện đại, an toàn, có hiệu năng cao với bộ công cụ tuyệt vời và một cộng đồng thân thiện.
- _Bạn thích ECS._
  - ECS vừa nhanh, vừa tinh gọn, vừa có khả năng chạy song song rất cao nên xử lý tốt cả những tình huống cực kỳ phức tạp.
- _Bạn thích cách tiếp cận code-first khi xây dựng logic game._
  - Toàn bộ Bevy đều được viết bằng Rust thuần túy.
- _Bạn đang làm một thứ gì đó khác thường._
  - Dù bạn làm phần mềm CAD, tác phẩm nghệ thuật sắp đặt hay mô phỏng khoa học, Bevy đều có thể đáp ứng rất linh hoạt.
- _Bạn quan tâm đến phần mềm mã nguồn mở._
  - Bạn có thể đọc, tìm hiểu và tùy biến các công cụ của mình từ đầu đến cuối.
- _Bạn muốn một engine có [cộng đồng](https://bevy.org/community/) sôi nổi._
  - Người dùng, các nhà phát triển engine và những người xây dựng hệ sinh thái cùng chung sức từ khắp nơi trên thế giới.
- _Bạn muốn mãi mãi không phải trả phí bản quyền hay lo bị ràng buộc vào một nhà cung cấp._
  - Bevy miễn phí và có mã nguồn mở từ nay đến mãi về sau.

## Vì sao có thể không nên dùng Bevy?

Chúng tôi yêu thích Bevy, nhưng không phải dự án nào cũng phù hợp với công cụ này. Bạn không nên dùng Bevy trong những trường hợp sau.

- _Bạn cần một công cụ ổn định, đã có thời gian phát triển đủ lâu để hoàn thiện._
  - Bevy phát triển nhanh và khoảng bốn tháng một lần lại phát hành những thay đổi phá vỡ tính tương thích (breaking changes).
  - Nhiều người dùng Bevy một cách nghiêm túc vẫn nâng cấp Bevy giữa dự án nhờ các [hướng dẫn migration](https://bevy.org/learn/migration-guides/introduction/) của chúng tôi, nhưng việc này có thể ngốn rất nhiều thời gian ở các dự án lớn.
- _Bạn muốn phát hành game (thuộc thể loại tương đối truyền thống) thật nhanh._
  - Bevy vẫn chưa phải là phần mềm hoàn thiện và ổn định. Nhiều tính năng quan trọng vẫn còn thiếu.
  - Dù bạn có thể tự xây dựng các tính năng này hoặc hợp tác với những người khác trong cộng đồng, việc đó sẽ tiêu tốn thời gian phát triển quý báu và làm tăng rủi ro.
  - [Godot](https://godotengine.org/) là một lựa chọn tuyệt vời cho nhiều thể loại game phổ biến và thậm chí còn cho phép bạn [viết script bằng Rust](https://github.com/godot-rust/gdext).
- _Bạn cần tạo nhiều nội dung cho game._
  - Hiện tại Bevy chưa có trình biên tập đồ họa.
- _Bạn muốn có sẵn hỗ trợ cho ngôn ngữ scripting._
  - Khác với nhiều game engine khác, trong Bevy, logic gameplay được viết bằng cùng ngôn ngữ (và cùng phong cách) với logic của engine.
  - Dù vậy, bạn vẫn có thể dùng scripting. Bevy và Rust cung cấp các công cụ cần thiết để tích hợp Lua, Python và nhiều ngôn ngữ khác.
  - Hãy xem [Bevy Assets](https://bevy.org/assets) để biết cộng đồng đã cung cấp những lựa chọn nào.
- _Bạn muốn phát hành game trên console._
  - Các console của Sony và Nintendo hiện chưa hỗ trợ Rust (và do đó cũng chưa hỗ trợ Bevy).

## Ứng dụng Bevy ngoài lĩnh vực game

Về bản chất, game engine là bộ mô phỏng thời gian thực có hiệu năng cao kết hợp với một framework để tạo đồ họa có độ chân thực cao và âm thanh sống động. Game engine được thiết kế để khai thác tối đa hiệu năng của phần cứng sẵn có (cả CPU lẫn GPU). Thành quả của những nỗ lực này hữu ích cho việc trực quan hóa dữ liệu và thiết kế có sự hỗ trợ của máy tính cũng như cho việc xây dựng các sản phẩm giải trí.

Nhờ có cấu trúc module linh hoạt, Bevy đặc biệt phù hợp với những ứng dụng khác thường này. Nhiều công ty thành công và nhiều dự án lớn đang dùng Bevy để xây dựng đủ thứ, từ phần mềm CAD đến các tác phẩm nghệ thuật sắp đặt. Hãy lấy những gì bạn cần, bỏ qua hoặc viết lại phần còn lại.

Dù tài liệu và các ưu tiên phát triển của chúng tôi tập trung vào game, chúng tôi cũng quan tâm đến tất cả những người dùng Bevy ngoài lĩnh vực game, bất kể bạn đang xây dựng gì.

---

[← Tạo thư viện cho Bevy](../09%20Releasing%20Projects/05%20Tạo%20thư%20viện%20cho%20Bevy.md) · [Mục lục](../README.md) · [Tài liệu đọc thêm →](../11%20Further%20Reading/01%20Tài%20liệu%20đọc%20thêm.md) · [Bản gốc](https://bevy.org/learn/book/is-bevy-right-for-your-project/)
