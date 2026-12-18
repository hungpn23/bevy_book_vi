---
aliases:
  - "Compiling Release Builds"
source: "https://bevy.org/learn/book/releasing-projects/release-builds/"
---

# Biên dịch bản release

Trong quá trình compile, Rust compiler có thể đưa ra nhiều lựa chọn khác nhau để cân đối giữa khả năng debug và thời gian compile với kích thước và hiệu năng của binary cuối cùng.

Có một số thiết lập quan trọng mà ta có thể thử nghiệm ở đây. Các thiết lập compile được ghi trong file `Cargo.toml` ở thư mục gốc và nên được nhóm thành các [profiles](https://doc.rust-lang.org/cargo/reference/profiles.html) dành cho những tác vụ khác nhau. Bạn nên lưu thiết lập cho các bản build đã tối ưu trong profile `release` mặc định. Dưới đây là hai cách thiết lập khả thi (hãy chọn một cách!).

```toml
# Optimized for size
# Good for mobile or web
[profile.release]
opt-level = 'z'
lto = "fat"
codegen-units = 1
strip = true
```

```toml
# Optimized for speed
# Good for desktop
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
strip = "debuginfo"
```

Mỗi lần bạn gọi `cargo build --release`, các tùy chọn này sẽ được `rustc` sử dụng để tạo ra một bản build dự án của bạn đã sẵn sàng cho môi trường production.

Bạn có thể thực hiện các thay đổi tương tự cho profile `dev` của bạn, được sử dụng mặc định khi sử dụng `cargo run`. Chúng tôi luôn khuyến nghị bật tối ưu hóa trong các dependency của bạn (như `bevy`) bằng:

```toml
[profile.dev.package."*"]
opt-level = 3
```

Điều này bảo toàn thông tin debug cần thiết mà không hy sinh tốc độ compile cần thiết cho việc kiểm thử.

Phần lớn lời khuyên trong chương này bắt nguồn từ hướng dẫn [min-sized-rust](https://github.com/johnthagen/min-sized-rust) xuất sắc. Các tùy chọn được liệt kê ở đây tương đối an toàn và dễ tiếp cận, chỉ tốn thời gian compile. Ngay cả các mẹo nâng cao hơn (như `panic = "abort"`) với những sự đánh đổi tinh tế hơn cũng có thể tìm thấy ở đó.

## Thiết lập Rust compiler

### `opt-level`

Thiết lập quan trọng nhất trả lời câu hỏi “chúng ta muốn compiler tối ưu cho mục tiêu nào?”. Bạn điều khiển việc này bằng thiết lập [opt-level](https://doc.rust-lang.org/cargo/reference/profiles.html#opt-level).

Trong hầu hết trường hợp, `opt-level = 'z'` sẽ tạo ra file binary nhỏ nhất (đổi lại, hiệu năng khi chạy bị giảm). Tuy nhiên, bạn nên thử các giá trị khác vì hiệu quả của từng giá trị có thể khác nhau tùy dự án.

Việc thay đổi cài đặt này sẽ làm chậm quá trình compile.

### Link-Time Optimization

Theo mặc định, mỗi compilation unit (thường là một crate) được compile và tối ưu riêng biệt. [Link time optimization](https://llvm.org/docs/LinkTimeOptimization.html) giúp tối ưu tốt hơn bằng cách cho phép linker xem xét chương trình một cách tổng thể hơn.

Ngoài việc tăng hiệu năng, cách này còn có thể giúp phát hiện dead code tốt hơn, qua đó giảm kích thước file binary.

Đặt `lto = "thin"` cho bản build release là một lựa chọn mặc định tốt vì mức tăng hiệu năng gần tương đương với `lto = "fat"`, trong khi thời gian cần thiết ngắn hơn đáng kể nhờ khả năng chạy song song. Trong Cargo, `lto = true` và `lto = "fat"` có cùng ý nghĩa.

Theo mặc định, các bản build release dùng `lto = false`, tức “thin local LTO”, để thực hiện LTO trong phạm vi crate. Mức LTO này giúp bù lại những tổn thất khi số codegen unit lớn hơn 1. Nếu số codegen unit bằng 1 thì bước này được bỏ qua.

Bạn có thể muốn thử LTO đầy đủ (“fat” LTO) cho các bản build cuối cùng đem phát hành. Tuy nhiên, hãy chuẩn bị cho thời gian build dài hơn nhiều và mức sử dụng bộ nhớ cao nhất trong lúc compile cũng lớn hơn.

Việc thay đổi cài đặt này sẽ làm chậm quá trình compile.

### Code-Gen Units

Tương tự, ta có thể tắt cơ chế compile song song bên trong từng crate bằng cách đặt `codegen-units = 1`. Chia việc compile một crate cho nhiều codegen unit giúp compile nhanh hơn, nhưng làm tăng kích thước bản build và mất đi một số cơ hội tối ưu hóa.

Việc thay đổi cài đặt này sẽ làm chậm quá trình compile.

### Loại bỏ symbols

Thiết lập [`strip`](https://doc.rust-lang.org/cargo/reference/profiles.html#strip) kiểm soát những symbol mà compiler loại bỏ, qua đó giúp giảm kích thước file binary cuối cùng và, có lẽ hơi bất ngờ, còn giúp [rút ngắn thời gian compile](https://kobzol.github.io/rust/rustc/2025/05/20/disable-debuginfo-to-improve-rust-compile-times.html).

Nếu không tối ưu kích thước file binary, chúng tôi khuyên bạn chỉ nên loại bỏ debug symbol bằng `strip = "debuginfo"` thay vì dùng `strip = true`, vì nhiều công cụ profiling cần dùng bảng symbol.

## `wasm-opt`

Kích thước binary đặc biệt quan trọng trên web, vì nó ảnh hưởng đến thời gian tải trang. Khi làm việc với các bản build WASM cụ thể, chúng ta có một công cụ khác: [`wasm-opt`](https://github.com/WebAssembly/binaryen).

Đây là một bước riêng biệt chạy _sau_ khi compile và có thể được tinh chỉnh để tối ưu tốc độ hoặc kích thước. Bạn nên gọi công cụ này _sau_ [`wasm-bindgen`](https://github.com/wasm-bindgen/wasm-bindgen) hoặc các công cụ tương tự.

```sh
# Optimize for size (z profile).
wasm-opt -Oz --strip-debug -o output.wasm input.wasm

# Optimize for size (s profile).
wasm-opt -Os -o output.wasm input.wasm

# Optimize for speed.
wasm-opt -O3 -o output.wasm input.wasm

# Optimize for both size and speed.
wasm-opt -O -ol 100 -s 100 -o output.wasm input.wasm
```

---

[← Profiling](02%20Profiling.md) · [Mục lục](../README.md) · [Giảm lượng code cần compile →](04%20Giảm%20lượng%20code%20cần%20compile.md) · [Bản gốc](https://bevy.org/learn/book/releasing-projects/release-builds/)
