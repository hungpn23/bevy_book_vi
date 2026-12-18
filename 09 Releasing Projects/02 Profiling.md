---
aliases:
  - "Profiling"
source: "https://bevy.org/learn/book/releasing-projects/profiling/"
---

# Profiling

Bạn không thể tối ưu hóa những thứ bạn không thể đo lường.

Nếu bạn muốn cải thiện hiệu năng cho game, thư viện hoặc app của mình, trước hết bạn _phải_ đo lường nó. Điều này bao gồm việc xác định một cơ sở để kiểm tra xem các thay đổi của bạn có hiệu quả hay không, cũng như phân tích chi phí phát sinh từ việc thực hiện các thay đổi đó.

Quá trình này gọi là **profiling** và rất cần thiết khi bạn muốn tối ưu hóa một cách nghiêm túc. Lúc nào cũng còn những vòng lặp for có thể viết lại, những lần cấp phát bộ nhớ có thể tránh, những draw call có thể gom thành batch, v.v. Sức người có hạn, bạn sẽ chẳng bao giờ có thể “tối ưu hóa hoàn toàn” bất kỳ dự án nào. Về cơ bản, hiệu năng của dự án bị giới hạn bởi thời gian và công sức bạn có thể dành cho việc tối ưu hóa. Hãy chỉ dùng những nguồn lực khan hiếm đó ở nơi chúng mang lại hiệu quả lớn nhất.

Có một số công cụ hoạt động rất tốt với Bevy, và chúng ta sẽ đi sâu vào chúng ở phần dưới. Việc dành thời gian để học chúng một cách kỹ lưỡng sẽ mang lại lợi ích to lớn.

## CPU Runtime

### Tổng quan

Bevy có các span tích hợp sẵn của [tracing](https://github.com/tokio-rs/tracing) để giúp việc profile các system ECS, logic render, phần cứng của engine và code app người dùng trở nên rẻ và dễ dàng. Để kích hoạt các span tích hợp sẵn của Bevy, hãy bật tính năng `trace` trong cargo.

Nếu muốn đưa cả các tracing span của `wgpu` vào quá trình profiling, hãy lưu ý rằng chúng được phát ở mức `info` của `tracing`. Bạn cần đảm bảo field `filter` của [`LogPlugin`](https://docs.rs/bevy/latest/bevy/log/struct.LogPlugin.html) không lọc bỏ chúng. Field này có giá trị mặc định là `wgpu=error`. Bạn có thể làm điều đó bằng cách đặt biến môi trường `RUST_LOG=info` khi chạy app.

Bạn cũng cần chọn một backend `tracing` bằng cách sử dụng một trong các tính năng cargo được mô tả ở các phần bên dưới.

> [!info]
> Khi GPU là bottleneck của app, bạn có thể gặp những frame mà nhiều system thuộc set prepare đều mất nhiều thời gian bất thường để chạy xong và cùng kết thúc gần như một lúc.
>
> Xem phần về GPU profiling để xác định công việc GPU nào là nút cổ chai.
>
> Bạn có thể tìm thêm chi tiết trong tài liệu cho [`prepare_windows`](https://docs.rs/bevy/latest/bevy/render/view/fn.prepare_windows.html).

![Lỗi ở span prepare_windows](https://github.com/bevyengine/bevy/assets/2771466/15c0819b-0e07-4665-aa1e-579caa24fece)

### Thêm span của riêng bạn

Thêm spans vào app của bạn như thế này (chúng nằm trong `bevy::prelude::*` và `bevy::log::*`, giống như các macro ghi log bình thường).

```rust
{
  // creates a span and starts the timer
  let my_span = info_span!("span_name", name = "span_name").entered();
  do_something_here();
} // my_span is dropped here ... this stops the timer


// You can also "manually" enter the span if you need more control over when the timer starts
// Prefer the previous, simpler syntax unless you need the extra control.
let my_span = info_span!("span_name", name = "span_name");
{
  // starts the span's timer
  let guard = my_span.enter();
  do_something_here();
} // guard is dropped here ... this stops the timer
```

Tìm kiếm `info_span!` trong repository này để lấy một số ví dụ thực tế.

Để biết thêm chi tiết, hãy xem [tài liệu về span của tracing](https://docs.rs/tracing/*/tracing/span/index.html).

### Tracy Profiler

Công cụ [công cụ profiling Tracy](https://github.com/wolfpld/tracy) là:

> Công cụ profiler thời gian thực cho game và các ứng dụng khác, có độ phân giải đến nano giây, hỗ trợ thu thập dữ liệu từ xa và kết hợp profiling theo frame với phương pháp lấy mẫu.

Đã có sẵn các bản binary cho Windows. Bạn có thể tìm hướng dẫn cài đặt và build cho các hệ điều hành khác trong [tài liệu Tracy dạng PDF](https://github.com/wolfpld/tracy/releases/latest/download/tracy.pdf).

Tracy có công cụ dòng lệnh để ghi lại quá trình thực thi ứng dụng đồ họa và lưu vào file profile. Tracy cũng có GUI để xem các file profile này. Ứng dụng GUI còn hỗ trợ ghi trực tiếp, cho phép bạn xem trace của ứng dụng theo thời gian thực. Phiên bản Tracy phải khớp với phiên bản tracing-tracy dùng trong Bevy. Bạn có thể xem bảng tương thích trên [crates.io](https://crates.io/crates/tracing-tracy) và xem phiên bản đang dùng [tại đây](https://github.com/bevyengine/bevy/blob/latest/crates/bevy_log/Cargo.toml).

Trên macOS, bạn có thể cài Tracy qua Homebrew bằng lệnh `brew install tracy` rồi chạy `tracy` để mở GUI client.

Trong một terminal, hãy chạy: `./capture-release -o my_capture.tracy`. Điều này sẽ chờ đợi một app được instrument hóa bởi tracy bắt đầu, và khi nó xảy ra, nó sẽ tự động kết nối và bắt đầu ghi lại.

Tên và vị trí của công cụ dòng lệnh Tracy tùy thuộc vào cách bạn cài đặt. Tên file thực thi mặc định là `capture-release` trên Linux, `tracy` trên macOS và `capture.exe` trên Windows. Trong một terminal, hãy chạy `./capture-release -o my_capture.tracy`. Công cụ này sẽ chờ một app đã được tích hợp công cụ đo của Tracy khởi động, sau đó tự động kết nối và bắt đầu ghi dữ liệu.

Sau đó, hãy chạy ứng dụng và bật feature `trace_tracy` bằng lệnh `cargo run --release --features bevy/trace_tracy`. Nếu bạn muốn theo dõi cả các lần cấp phát bộ nhớ và chấp nhận tăng chi phí xử lý khi chạy, hãy bật feature `trace_tracy_memory` thay thế bằng lệnh `cargo run --release --features bevy/trace_tracy_memory`.

Sau khi chạy app của bạn, bạn có thể mở file profile đã ghi lại (`my_capture.tracy` trong ví dụ trên) trong app Tracy GUI để xem timeline của các span đã thực thi.

Một cách khác là mở thẳng GUI của Tracy rồi chạy ứng dụng của bạn để ghi trực tiếp. Tuy nhiên, hãy lưu ý rằng khi chạy trên cùng máy, ứng dụng đồ họa dùng để ghi trực tiếp sẽ cạnh tranh tài nguyên với ứng dụng của bạn và có thể ảnh hưởng đến kết quả. Bạn nên ghi trước dữ liệu profile bằng công cụ CLI để có trace chính xác hơn.

Trong bất kỳ trường hợp nào, bạn sẽ thấy vết truy vết của mình trong cửa sổ GUI:

![Dòng thời gian trong Tracy thể hiện phân bổ thời gian thực thi của một app Bevy](https://user-images.githubusercontent.com/302146/163988636-25c017ab-64bc-4da7-a897-a80098b667ef.png)

Có một nút để hiển thị thống kê về thời gian trung bình mỗi lần gọi (MTPC) cho tất cả các system:

![Bảng trong giao diện Tracy hiển thị MTPC (thời gian trung bình mỗi lần gọi) của tất cả các span được gắn công cụ đo trong ứng dụng](https://user-images.githubusercontent.com/302146/163988302-c21102d8-b7eb-476d-a741-a2c28d9bf8c1.png)

Hoặc bạn có thể chọn một system riêng lẻ và kiểm tra các thống kê của nó (có sẵn thông qua nút "statistics" trong menu trên cùng) để xem các thông tin như phân phối thời gian thực thi dưới dạng biểu đồ, hoặc các tổng hợp thống kê như trung bình, trung vị, độ lệch chuẩn, v.v. Nó sẽ trông như thế này:

![Biểu đồ và số liệu thống kê trong giao diện Tracy cho thấy phân bố thời gian thực thi của một span được đo trong ứng dụng](https://user-images.githubusercontent.com/302146/163988464-86e1a3ee-e97b-49ae-9f7e-4ff2b8b761ad.png)

Nếu bạn đã bật tính năng theo dõi bộ nhớ, cửa sổ Zone Info cũng hiển thị các event cấp phát bộ nhớ diễn ra trong một span.

![Bảng trong giao diện Tracy hiển thị chi tiết các lần cấp phát bộ nhớ diễn ra trong một span](https://user-images.githubusercontent.com/8672791/228987498-77b26178-ef60-4e37-8356-dd07320ee159.png)

Lưu ý rằng các view `Bottom-up call stack tree` và `Top-down call stack tree` có thể truy cập bằng cách nhấp vào nút `Memory` ở trên cùng của giao diện sẽ không hiển thị backtrace có thể sử dụng, ngay cả khi theo dõi bộ nhớ đã được kích hoạt, vì backtrace chưa được hỗ trợ đầy đủ.

Nếu bạn lưu nhiều trace hơn một, bạn có thể so sánh các span giữa chúng bằng cách nhấp vào nút `Compare` ở trên cùng của giao diện. Điều này sẽ mở một hộp thoại yêu cầu tải một trace thứ hai. Từ đó, bạn có thể chọn bất kỳ family span nào để so sánh chính xác hơn thời gian và phân phối của một span cụ thể.

![Biểu đồ và số liệu thống kê trong giao diện Tracy so sánh phân bố thời gian thực thi của một span được đo giữa hai bản trace](https://user-images.githubusercontent.com/3137680/205834698-84405b2f-97b5-43a3-9dba-385167ac1db5.png)

### Định dạng Chrome Tracing

`cargo run --release --features bevy/trace_chrome`

Sau khi chạy app của bạn, một file `json` theo định dạng "chrome tracing format" sẽ được tạo ra. Bạn có thể mở file này trong trình duyệt của mình bằng <https://ui.perfetto.dev>. Nó sẽ trông như thế này:

![Hình ảnh](https://user-images.githubusercontent.com/2694663/141657409-6f4a3ad3-59b6-4378-95ba-66c0dafecd8e.png)

### Flame Graph với `perf`

Cách này không đòi hỏi thêm instrumentation và cho bạn xem các flame graph chi tiết hơn về call tree khi code thực sự chạy. Điều này rất hữu ích khi bạn muốn xác định chính xác function nào là “hot spot”. Nhược điểm là overhead cao hơn nên app sẽ chạy chậm hơn bình thường.

Để cài đặt [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph), [bật debug symbols trong bản release](https://github.com/flamegraph-rs/flamegraph#improving-output-when-running-with---release), sau đó chạy app của bạn bằng một trong các command dưới đây. Lưu ý rằng `cargo-flamegraph` truyền các argument sang cargo. Bạn nên xem command `cargo-flamegraph` như một thay thế cho `cargo run --release`. Các command dưới đây bao gồm `--example EXAMPLE_NAME` để minh họa, nhưng bạn có thể loại bỏ các argument này để thay bằng bất kỳ cách nào bạn sử dụng để chạy app:

- Flame Graph dạng đồ thị — `RUSTFLAGS='-C force-frame-pointers=y' cargo flamegraph -c "record -g" --example EXAMPLE_NAME`
- Flat-ish Flame Graph: `RUSTFLAGS='-C force-frame-pointers=y' cargo flamegraph --example EXAMPLE_NAME`

Sau khi đóng app của bạn, một file `svg` tương tác sẽ được tạo ra:
![Hình ảnh](https://user-images.githubusercontent.com/2694663/141657609-0089675d-fb6a-4dc4-9a59-871e95e31c8a.png)

## GPU Runtime

Trước hết, hãy điểm qua cách lập trình GPU hoạt động. Về cơ bản, GPU là một máy tính riêng, có compiler, scheduler, bộ nhớ riêng (với GPU rời), v.v. Để GPU thực hiện công việc, bạn không thể chỉ gọi function là xong. Bạn giao tiếp với GPU bằng cách dùng GPU driver để gửi dữ liệu qua lại trên bus PCIe.

Cụ thể, bạn ghi lại một danh sách các tác vụ (commands) mà GPU cần thực hiện vào một CommandBuffer, sau đó gửi nó vào một Queue để gửi đến GPU. Vào một thời điểm nào đó trong tương lai, GPU sẽ nhận được các command này và thực thi chúng.

Tùy vào khâu mà ứng dụng dành nhiều thời gian để xử lý đồ họa, nút thắt có thể nằm ở CPU (trích xuất dữ liệu sang render world, theo dõi resource của wgpu, ghi các command vào CommandBuffer hoặc chạy code của driver GPU), ở GPU (khi GPU thực sự chạy các command của bạn), hoặc thậm chí ở quá trình truyền dữ liệu (tải asset mới hoặc dữ liệu khác lên GPU qua bus PCIe).

Công việc liên quan đến đồ họa không phải chỉ là công việc của CPU hay chỉ là công việc của GPU, mà là sự kết hợp của cả hai, và bạn nên tìm ra điểm nghẽn và phân tích hiệu năng bằng công cụ phù hợp cho từng trường hợp.

### Công cụ của nhà sản xuất

Nếu CPU profiling đã chỉ ra rằng GPU work là nút cổ chai, thì giờ đây chúng ta cần profile GPU.

Để phân tích công việc GPU, bạn nên sử dụng công cụ tương ứng với nhà sản xuất GPU của bạn:

- NVIDIA - [Nsight Graphics](https://developer.nvidia.com/nsight-graphics)
- AMD - [Radeon GPU Profiler](https://gpuopen.com/rgp)
- Intel - [Graphics Frame Analyzer](https://www.intel.com/content/www/us/en/developer/tools/graphics-performance-analyzers/graphics-frame-analyzer.html)
- Apple – [Xcode](https://developer.apple.com/documentation/xcode/optimizing-gpu-performance)

Lưu ý rằng trong khi RenderDoc là một công cụ debug tuyệt vời, nó _không_ phải là một profiler, và không nên được sử dụng cho mục đích này.

#### Metal Debugger của Xcode

Để bắt đầu debug GPU trên macOS, hãy làm theo các bước dưới đây. Bạn không cần tạo một dự án Xcode.

1. Trong thanh menu, hãy nhấp vào Debug > Debug Executable…

   ![Thanh menu Xcode đang mở mục Debug > Debug Executable...](https://github.com/user-attachments/assets/efdc5037-0957-4227-b29d-9a789ba17a0a)

2. Chọn file thực thi trong thư mục target của dự án.
3. Cửa sổ Scheme Editor sẽ mở ra. Nếu các asset không nằm cạnh file thực thi, bạn có thể vào tab Arguments và đặt `BEVY_ASSET_ROOT` thành đường dẫn tuyệt đối đến dự án (thư mục cha của thư mục assets). Bạn có thể giữ nguyên các thiết lập mặc định còn lại.

   ![Schema Editor của Xcode đang hiển thị cấu hình biến môi trường](https://github.com/user-attachments/assets/29cafb05-0c49-4777-8d41-8643812e8f6a)

4. Bấm vào nút Play ở góc trên bên trái và app Bevy của bạn sẽ được khởi động.

   ![Con trỏ đặt trên nút Play trong Xcode](https://github.com/user-attachments/assets/859580e2-779b-4db8-8ea6-73cf4ef696c9)

5. Quay lại Xcode, nhấp vào biểu tượng Metal ở bảng phía dưới rồi chọn Capture trong menu hiện ra.

   ![Con trỏ đặt trên nút Capture trong menu gỡ lỗi Metal](https://github.com/user-attachments/assets/c0ce1591-0a53-499b-bd1b-4d89538ea248)

6. Bắt đầu debug và phân tích hiệu năng!

![Xcode đang mở thẻ Performance trong Debug Navigator](https://github.com/user-attachments/assets/52732391-9306-44a9-ae01-dcf4573f77ab)

Các hướng dẫn này được tạo cho Xcode 16.4.

### Tracy RenderQueue

Mặc dù nó không cung cấp nhiều chi tiết như các công cụ chuyên biệt cho từng nhà cung cấp, Tracy cũng có thể được sử dụng để đo lường hiệu năng GPU một cách sơ sài.

Khi bạn compile với feature `trace_tracy` của Bevy, các GPU span sẽ xuất hiện trên một hàng riêng ở đầu cửa sổ Tracy, có nhãn `RenderQueue`.

> [!info]
> Do xung nhịp thay đổi linh hoạt, thời gian xử lý của GPU sẽ dao động đáng kể giữa các frame, trừ khi bạn dùng một công cụ bên ngoài để khóa xung nhịp GPU ở mức cơ bản. Khi đo hiệu năng GPU bằng Tracy, hãy chỉ xem cột MTPC trong bảng thống kê của Tracy hoặc phân bố và trung vị của thời gian thực thi span. Đừng dựa vào dữ liệu của riêng một frame nào.

> [!info]
> Khác với các system ECS, Bevy sẽ không tự động thêm các span theo dõi GPU. Bạn sẽ cần tự thêm các span theo dõi thời gian GPU cho bất kỳ công việc render tùy chỉnh nào. Xem tài liệu [`RenderDiagnosticsPlugin`](https://docs.rs/bevy/latest/bevy/render/diagnostic/struct.RenderDiagnosticsPlugin.html) để biết thêm chi tiết.

## Kích thước file binary

Binary mà bạn thực sự gửi đến người dùng sẽ được tìm thấy trong thư mục `target` của bạn. Ví dụ, điều này có thể là `target/release/super_boids.exe`. Bạn có thể xem nó lớn đến mức nào bằng cách chỉ đơn giản kiểm tra nó trong trình duyệt file của bạn.

Kích thước thư mục `target` _không phải_ là kích thước của file binary cuối cùng. Thư mục này lưu rất nhiều kết quả compile trong cache, giúp compile lại nhanh hơn nhưng chiếm thêm dung lượng ổ đĩa.

Khi giữ nguyên cấu hình compiler, kích thước binary có tương quan chặt chẽ với thời gian compile. Nhiều công cụ trong phần [thời gian compile](02%20Profiling.md#Thời%20gian%20compile) bên dưới cũng rất hữu ích khi tìm hiểu điều gì ảnh hưởng đến kích thước binary.

<a name="Thời gian compile"></a>

## Thời gian compile

### Lời khuyên chung

- Chạy `cargo clean` trước khi chạy command để đo thời gian.
- Nếu bạn đang sử dụng một lớp vỏ rustc (như `sccache`), hãy tắt nó bằng cách đặt `RUSTC_WRAPPER=""`.
- Để đo độ nhiễu trong thời gian, hãy chạy command nhiều lần và lấy giá trị trung bình. [`hyperfine`](https://github.com/sharkdp/hyperfine) có thể làm điều đó cho bạn với việc dọn dẹp giữa mỗi lần thực thi (`hyperfine --cleanup "sleep 1; cargo clean" "cargo build"`).
- Tránh chạy benchmark trên máy tính có thể thực hiện giảm công suất hoặc giảm nhiệt độ, chẳng hạn như laptop.
- Tránh chạy benchmark trên CPU có nhiều loại nhân khác nhau (nhân tiết kiệm điện và nhân hiệu năng cao), trừ khi bạn có thể buộc CPU chỉ dùng một loại nhân.

### Cargo Timings

Thêm `--timings` vào lệnh cargo của app (ví dụ như `cargo build --timings`). Nếu muốn có bản profile “đầy đủ”, hãy nhớ chạy `cargo clean` trước (lưu ý rằng thao tác này sẽ xóa các báo cáo đã tạo trước đó). Lệnh này sẽ cho bạn biết vị trí lưu báo cáo trong thư mục `cargo-timings/` bên dưới thư mục target. Báo cáo là một file `.html` mà bạn có thể mở và xem bằng trình duyệt để biết thời gian build từng crate trong dependency tree của app.

![Thời gian build do Cargo ghi nhận](https://user-images.githubusercontent.com/2694663/141657811-f4e15e3b-c9fc-491b-9313-236fd8c01288.png)

### rustc Self-Profile

Cargo có thể tạo self-profile khi build một crate. Đây là một feature chưa ổn định nhưng bạn vẫn có thể dùng nó trên stable toolchain với `RUSTC_BOOTSTRAP`.

Lệnh sau sẽ tạo self-profile cho crate `bevy_render`.

```sh
RUSTC_BOOTSTRAP=1 cargo rustc --package bevy_render --  -Z self-profile -Z self-profile-events=default,args
```

Thao tác này tạo một file có tên tương tự `bevy_render-<id>>.mm_profdata` trong thư mục hiện tại. Bạn có thể dùng [`crox`](https://github.com/rust-lang/measureme/blob/master/crox/README.md) để chuyển file này thành trace cho Chrome profiler rồi xem trace thu được trong [perfetto](https://ui.perfetto.dev/).

![Self-profile của rustc](https://github.com/user-attachments/assets/12645add-c647-4611-b533-9145cbcbac1c)

### cargo-llvm-lines

[`cargo-llvm-lines`](https://github.com/dtolnay/cargo-llvm-lines) có thể cho biết số dòng LLVM mà các generic function trong code của bạn sinh ra. Từ lượng code do mỗi function sinh ra, bạn có thể nhận diện những vấn đề tiềm ẩn về hiệu năng build.

### cargo-bloat

[`cargo-bloat`](https://github.com/RazrFalcon/cargo-bloat) có thể hiển thị kích thước của từng function trong code của bạn. Điều này có thể giúp bạn xác định các function lớn cuối cùng nằm trong binary cuối cùng.

---

[← Phát hành dự án](01%20Phát%20hành%20dự%20án.md) · [Mục lục](../README.md) · [Biên dịch bản release →](03%20Biên%20dịch%20bản%20release.md) · [Bản gốc](https://bevy.org/learn/book/releasing-projects/profiling/)
