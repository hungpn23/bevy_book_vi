---
aliases:
  - "Skipping Systems"
source: "https://bevy.org/learn/book/control-flow/run-conditions/"
---

# Bỏ qua một số System

Thay vì return sớm từ một system, bạn có thể bỏ qua hẳn system đó. Cách này có thể giúp việc sử dụng system đơn giản hơn vì tách biệt hai câu hỏi _“system làm gì”_ và _“có nên chạy system hay không”_. Bỏ qua hẳn system cũng có thể giảm overhead vì system bị hủy trước khi được điều phối để chạy. Theo mặc định, các system chạy song song nên khi bỏ qua một system, tổng khối lượng công việc của app sẽ giảm.

Bevy có hai cách bổ trợ cho nhau để bỏ qua system là **run condition** và **fallible system parameter**.

<a name="Run Conditions"></a>

## Run Conditions

Run condition là các function có thể được gắn vào system thông qua method [`.run_if()`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoScheduleConfigs.html#method.run_if) ngay khi chúng được thêm vào schedule. Cụ thể hơn, bất kỳ system nào đọc chỉ đọc và trả về `bool` đều có thể được sử dụng làm run condition. Điều này cho phép bạn truy cập thông tin về [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html) và thậm chí lưu trữ state cục bộ khi xác định xem một system có nên được chạy hay không.

Để tiện sử dụng, Bevy cung cấp sẵn một số run condition. Bạn có thể tìm chúng bằng cách tra [common conditions](https://docs.rs/bevy/latest/bevy/prelude/index.html?search=common_conditions) trong tài liệu Bevy. Mỗi run condition này phục vụ một lĩnh vực cụ thể nên được định nghĩa trong các sub-crate khác nhau của Bevy tùy theo nhu cầu. Chẳng hạn, chúng có thể giúp bạn [chỉ chạy system khi nhận được input](https://docs.rs/bevy/latest/bevy/input/common_conditions/index.html), [chạy system theo timer](https://docs.rs/bevy/latest/bevy/time/common_conditions/index.html) hoặc [chạy system khi game ở một state nhất định](https://docs.rs/bevy/latest/bevy/ecs/schedule/common_conditions/index.html).

Hầu hết các run condition được tạo sẵn này sẽ không tự động chạy. Thay vào đó, bạn sẽ phải cung cấp cho chúng một giá trị, từ đó tạo ra một function có thể được sử dụng làm run condition.

Bạn cũng có thể kết hợp các run condition. Bạn có thể nối nhiều lời gọi `.run_if()` theo logic AND, và trait [`SystemCondition`](https://docs.rs/bevy/latest/bevy/ecs/schedule/trait.SystemCondition.html) còn cung cấp nhiều phép toán boolean khác nhau.

Bạn cũng có thể áp dụng run condition cho nhiều system cùng lúc bằng [`SystemSet`](https://docs.rs/bevy/latest/bevy/ecs/schedule/trait.SystemSet.html). Khi gán run condition cho một system set, điều kiện này được đánh giá một lần mỗi frame cho cả set. Nếu kết quả là false, các system trong set sẽ bị bỏ qua.

Vì vậy, run condition rất hữu ích khi làm việc với system do người khác viết. Bạn có thể dùng chúng để quyết định có chạy các system ấy hay không và chạy trong điều kiện nào, miễn là tác giả crate đã công khai function của system hoặc một system set chứa nó.

## Fallible System Parameters

Mỗi system parameter đều yêu cầu một số dữ liệu cụ thể phải có sẵn trong `World`. Ví dụ, `Res<T>` yêu cầu rằng `T` đã được khởi tạo như một resource. Nếu dữ liệu đó không được tìm thấy, các tác giả [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) có thể lựa chọn cách xử lý như sau:

- System có thể thất bại và gây ra panic,
- Hoặc có thể bỏ qua system mà không gây lỗi.

Tuy vậy, bạn vẫn còn những lựa chọn khác ngoài việc panic hoặc bỏ qua system. Bạn có thể cấu hình cách xử lý khi system parameter gặp lỗi (xem chi tiết trong phần [xử lý lỗi](06%20Xử%20lý%20lỗi.md)), nhưng theo mặc định, lỗi ở system parameter sẽ gây panic.

Một khả năng khác là khi validation thất bại, system parameter có thể khiến Bevy bỏ qua system chứa nó. Trường hợp này biểu thị một state khác thường của app nhưng đã được dự liệu, nên cần được xử lý âm thầm mà không gây vấn đề gì.

Ví dụ, system parameter [`Single`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Single.html) hoạt động giống như [`Query`](https://docs.rs/bevy/latest/bevy/prelude/struct.Query.html) nhưng chỉ thành công nếu query khớp chính xác một entity. Nếu chỉ có một entity khớp, giá trị trả về sẽ được cung cấp và tiện lợi để unwrapped. Nếu không có entity nào khớp hoặc nhiều hơn một entity khớp, system sẽ không được chạy.

Logic này có thể hữu ích, chẳng hạn khi xử lý trường hợp nhân vật của người chơi có thể đã chết. Trong lúc chờ nhân vật respawn, chúng ta không cần cập nhật chỉ số của họ, nhưng chắc chắn cũng không muốn chương trình panic!

Nếu bạn đang tự viết [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html), hành vi này có thể được cấu hình thông qua method [`SystemParam::validate_param`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html#method.validate_param).

---

[← Systems](02%20Systems.md) · [Mục lục](../README.md) · [States →](04%20States.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/run-conditions/)
