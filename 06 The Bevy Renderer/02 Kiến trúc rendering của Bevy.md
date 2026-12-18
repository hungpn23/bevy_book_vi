---
aliases:
  - "Bevy's Rendering Architecture"
source: "https://bevy.org/learn/book/the-renderer/render-architecture/"
---

# Kiến trúc rendering của Bevy

Renderer của Bevy gồm một loạt công cụ có cấu trúc module, hiệu năng cao và tương thích với nhiều nền tảng. Nó cung cấp các tính năng theo tiêu chuẩn của ngành mà vẫn dễ tiếp cận và dễ sử dụng với cả những người chưa quen lập trình đồ họa. Mục tiêu sau cùng của renderer trong Bevy là giúp người dùng tạo ra phong cách hình ảnh mà game của họ cần. Suy cho cùng, nếu người dùng không thể tạo ra diện mạo mình muốn thì renderer còn có ý nghĩa gì nữa!

Dù nhà phát triển game là nhóm người dùng chính của Bevy, chúng tôi biết rằng Bevy còn được dùng rộng rãi hơn thế nhiều. Bevy không thể đáp ứng sẵn mọi nhu cầu sử dụng. Đó là lý do chúng tôi chú trọng tính module. Renderer của Bevy cần đủ linh hoạt để tạo pixel art, đồ họa 2D cách điệu, PBR cao cấp, hình ảnh trực quan cho CAD hay bất kỳ thứ gì bạn có thể hình dung. Chúng tôi cũng muốn người dùng có thể tự xây dựng mọi tính năng họ cần mà Bevy chưa cung cấp sẵn. Nếu một tính năng chưa được triển khai trực tiếp, bạn cần có khả năng phát triển tiếp trên nền tảng sẵn có hoặc có đủ tự do để tự xây dựng chức năng đó.

Trước khi đi vào chi tiết _cách_ sử dụng nhiều tính năng của renderer trong Bevy, sẽ rất hữu ích nếu bạn hiểu renderer thực sự _là gì_ và _vì sao_ nó được thiết kế như vậy. Nắm được các khái niệm này, bạn sẽ có cái nhìn tổng quan về quy trình rendering và biết nên tìm ở đâu khi bắt đầu làm việc với renderer.

## Graphics Stack

Máy tính hiện đại có thể được trang bị phần cứng cực kỳ mạnh mẽ. Đặc biệt, GPU đã trở thành lực lượng chủ lực trong các game hiện đại, tận dụng hàng nghìn, thậm chí hàng chục nghìn nhân để render đồ họa phức tạp với tốc độ đáng kinh ngạc. Nhưng bản thân GPU không biết cách tạo ra hình ảnh “một con tàu cướp biển chân thực như ảnh chụp” hay “một thế giới voxel đầy những sinh vật hình lập phương”. Suy cho cùng, chính bạn là người tạo ra những scene ấy và tìm ra “diện mạo hoàn hảo” cho chúng.

Để giúp bạn đạt được diện mạo “hoàn hảo” ấy, Bevy cho phép bạn can thiệp vào quy trình rendering ở bất kỳ mức độ nào bạn muốn. Bạn có thể thiết lập mọi thứ ngay trong Bevy và để các công cụ của chúng tôi lo những phần việc phức tạp. Hoặc bạn có thể bỏ qua các lớp abstraction của Bevy, làm việc trực tiếp với các graphics API và tự mình kiểm soát toàn bộ quá trình rendering!

Điều này được kích hoạt bởi một loạt các lớp truyền dữ liệu từ game của bạn đến GPU của máy tính. Ở cấp độ cao, các lớp này (thân thiện được gọi là "đống") trông như thế này:

1. Renderer của Bevy
2. Abstraction Layer (WGPU)
3. API đồ họa (Vulkan, Metal, DirectX12, WebGPU, v.v.)
4. Driver của GPU (AMD, NVIDIA, Intel, Apple, v.v.)
5. Phần cứng GPU (card đồ họa rời hoặc thiết bị đồ họa tích hợp thực tế)

Mỗi frame, game của bạn sẽ gửi dữ liệu đến renderer để xác định những gì cần được hiển thị trên màn hình của người chơi. Mặc định, Bevy sử dụng một công cụ trừu tượng hóa để dịch dữ liệu này thành các lệnh gọi API đồ họa nền tảng của máy tính (Vulkan, Metal, DirectX12, WebGPU, v.v.). Cuối cùng, các lệnh này được gửi đi và sau đó được xử lý bởi driver GPU trước khi được thực thi trên phần cứng GPU. Kết quả cuối cùng là một frame được GPU hiển thị và hiển thị trên màn hình!

## WGPU

[WGPU](https://wgpu.rs/) là một thư viện đồ họa hiện đại ở mức độ thấp. Nó là một triển khai của [WebGPU API](https://webgpu.org/), một giao diện đồ họa đa nền tảng được thiết kế ban đầu để cho phép gia tốc GPU trong trình duyệt web. Tuy nhiên, nó không chỉ dành cho trình duyệt web. Việc sử dụng một triển khai của WebGPU có nghĩa là một app có thể nhắm mục tiêu nguyên bản mọi giao diện đồ họa hiện đại được phát hành sau năm 2010, cụ thể là Vulkan, DirectX12, Metal, WebGL2 hoặc WebGPU tùy thuộc vào system.

Bevy dùng WGPU (thông qua crate [`wgpu`](https://crates.io/crates/wgpu)) để thống nhất quy trình rendering. Nhờ WGPU cung cấp một interface chung cho rendering, Bevy không phải hỗ trợ riêng từng graphics API. Miễn là nền tảng đích được hỗ trợ (Windows, MacOS, Linux, Android và iOS), WGPU có thể chuyển yêu cầu của bạn thành các lời gọi graphics API thích hợp.

> [!info]
> ### Vì sao dùng WGPU?
>
> Sau khi tìm hiểu những gì Bevy dùng để thiết lập rendering, có thể bạn đang thắc mắc vì sao Bevy lại dựa vào công cụ của bên thứ ba thay vì tự xây dựng giải pháp riêng. Suy cho cùng, chúng tôi biết mình muốn thiết lập rendering ra sao, hỗ trợ những nền tảng nào và triển khai những tính năng gì. Chúng tôi có thể tự viết các lớp abstraction cho từng graphics API và cung cấp những tính năng ấy thông qua một API riêng. Một giải pháp rendering dành riêng cho Bevy thậm chí có thể đem lại hiệu năng tốt hơn nhờ tích hợp chặt chẽ hơn các tính năng cốt lõi của engine.
>
> Việc xây dựng một giải pháp riêng cho Bevy sẽ đem lại một số lợi ích, nhưng trên thực tế WGPU đã đáp ứng nhu cầu hiện tại của Bevy. Khi chọn dựa vào WGPU, chúng ta giảm được nhiều gánh nặng như hỗ trợ nhiều graphics API, triển khai tính năng thống nhất trên các API đó, phát hiện giới hạn riêng của từng phần cứng, v.v. Việc chia sẻ kiến thức và tài liệu học tập với WGPU cũng đem lại nhiều lợi ích vì chúng ta không phải tự tạo toàn bộ tài liệu riêng. Mục tiêu cuối cùng là tìm được giải pháp đáp ứng nhu cầu của Bevy và giảm bớt công việc không cần thiết cho những người bảo trì. Hiện tại, WGPU phù hợp nhất với những mục tiêu đó.
>

Chương này tập trung vào các tính năng hiển thị riêng của Bevy, nhưng sở hữu kiến thức rộng hơn rất hữu ích, và bạn có thể đôi khi muốn tương tác trực tiếp với WGPU để sử dụng các tính năng nâng cao. Nếu bạn quan tâm tìm hiểu thêm về WGPU, chúng ta có thể chỉ dẫn bạn đến [Learn WGPU](https://sotrh.github.io/learn-wgpu/), một loạt các bài hướng dẫn có thể giúp bạn tìm hiểu thêm về việc làm việc với WGPU và các khái niệm lập trình đồ họa nói chung.

---

[← Renderer của Bevy](01%20Renderer%20của%20Bevy.md) · [Mục lục](../README.md) · [Pipelined Rendering →](03%20Pipelined%20Rendering.md) · [Bản gốc](https://bevy.org/learn/book/the-renderer/render-architecture/)
