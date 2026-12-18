---
aliases:
  - "Fast Compiles"
source: "https://bevy.org/learn/book/development-practices/fast-compiles/"
---

# Rút ngắn thời gian compile

Với thiết lập mặc định của [Rust compiler](https://doc.rust-lang.org/rustc/what-is-rustc.html), thời gian compile có thể khá dài. May thay, có một số cách giúp chúng ta rút ngắn thời gian compile.

## Tối ưu hóa linking

Rust compiler chuyển source code của bạn thành binary code dưới dạng một library để dùng trong các dự án khác hoặc một chương trình thực thi độc lập. **Linking** là một phần quan trọng của quá trình compile. Ở bước này, tất cả file của chương trình, library và dependency bên ngoài được tập hợp và ghép lại để code trong dự án có thể truy cập. Theo mặc định, Rust compiler dùng **static** linking cho dự án, nghĩa là toàn bộ code (kể cả code của các dependency bên ngoài) được đưa vào file thực thi của dự án.

### Dynamic Linking

Khác với static linking, **dynamic** linking tạo các reference đến shared library thay vì sao chép chúng nhiều lần. Các reference này được nạp vào bộ nhớ lúc runtime, nhờ đó kích thước binary nhỏ hơn. Đây là cách giúp giảm thời gian compile nhiều nhất!

Bạn có thể compile `bevy` thành dynamic library để tránh phải thực hiện static linking với nó mỗi khi build lại dự án. Bạn có thể bật tùy chọn này bằng feature flag `dynamic_linking`.

```sh
cargo run --features bevy/dynamic_linking
```

Nếu không muốn thêm `--features bevy/dynamic_linking` vào mỗi lần chạy, bạn có thể đặt cố định flag này bằng lệnh sau.

```sh
# This edits your project Cargo.toml file.
cargo add bevy -F dynamic_linking
```

> [!warning]
> Trên Windows, bạn cũng phải bật [tối ưu hóa hiệu năng](../09%20Releasing%20Projects/03%20Biên%20dịch%20bản%20release.md), hoặc bạn sẽ gặp lỗi ["too many exported symbols"](https://github.com/bevyengine/bevy/issues/1110#issuecomment-1312926923).
>
> Để chạy `cargo test --doc`, bạn cũng cần thêm đường dẫn được trả về bởi `rustc --print target-libdir` vào biến môi trường `PATH` của bạn.

> [!info]
> Chúng tôi không khuyến nghị bật dynamic linking khi phát hành game vì bạn sẽ phải phân phối `libbevy_dylib` cùng với game, không thể áp dụng một số cách tối ưu hóa và có thể làm tăng kích thước game. Nếu bỏ feature `dynamic_linking`, file thực thi của game có thể chạy độc lập.

### Các linker khác

Nếu không muốn hoặc không thể dùng dynamic linking, chúng ta có thể dùng các linker khác khi compile. Tuy nhiên, đổi sang một linker khác với linker mặc định của nền tảng có thể không mang lại lợi ích đáng kể (thậm chí khó nhận thấy khác biệt). Chẳng hạn, [với Rust 1.90.0](https://blog.rust-lang.org/2025/09/01/rust-lld-on-1.90.0-stable/), Rust compiler bắt đầu mặc định dùng linker `lld` của LLVM trên các nền tảng đích `x86_64-unknown-linux-gnu` để tăng tốc độ liên kết.

> [!example]- Mold
>
> [Mold](https://github.com/rui314/mold) là một lựa chọn linker khác trên Linux, được giới thiệu là nhanh hơn linker `lld` của LLVM. Tuy nhiên, nó cũng có những hạn chế như chỉ hỗ trợ một số nền tảng và đôi khi gặp vấn đề về độ ổn định. Để cài Mold, hãy dùng trình quản lý gói bạn thích.
>
> Ví dụ
>
> - **Ubuntu**: `sudo apt-get install mold clang`
> - **Fedora**: `sudo dnf install mold clang`
> - **Arch** — `sudo pacman -S mold clang`
>
> Bạn cũng cần thêm nội dung sau vào cấu hình Cargo của bạn tại `/path/to/project/.cargo/config.toml`:
>
> ```toml
> [target.x86_64-unknown-linux-gnu]
> linker = "clang"
> rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
> # Where "/path/to/mold" is the location of your mold installation.
> ```
>
> > [!info]
> > Tắt `bevy/dynamic_linking` có thể cải thiện hiệu năng của Mold.
> > <sup>[cần dẫn nguồn]</sup>
>

<a name="Rust compiler bản nightly"></a>

## Rust compiler bản nightly

Điều này mang lại quyền truy cập vào các cải tiến hiệu suất mới nhất và các tối ưu hóa "không ổn định", bao gồm cả [generic sharing](02%20Rút%20ngắn%20thời%20gian%20compile.md#Generic%20Sharing) ở bên dưới.

Để tạo file `rust-toolchain.toml` ở gốc dự án của bạn, ngay cạnh file `Cargo.toml`.

```toml
[toolchain]
channel = "nightly"
```

Để biết thêm thông tin, hãy xem [mục Overrides trong sách Rustup](https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file).

## Cranelift

Cách này dùng một codegen mới chỉ có trên bản nightly, cho tốc độ compile nhanh hơn LLVM khoảng 30%. Hiện tại, nó hoạt động tốt nhất trên Linux.

Để cài đặt Cranelift, hãy chạy lệnh sau.

```sh
rustup component add rustc-codegen-cranelift-preview --toolchain nightly
```

Để kích hoạt nó cho dự án của bạn, hãy thêm đoạn sau vào file `.cargo/config.toml` của bạn.

```toml
[unstable]
codegen-backend = true

[profile.dev]
codegen-backend = "cranelift"

[profile.dev.package."*"]
codegen-backend = "llvm"
```

Cấu hình này giúp binary của bạn compile nhanh hơn, trong khi Bevy và các dependency khác vẫn được build bằng backend LLVM có khả năng tối ưu tốt hơn. Hãy xem [hướng dẫn thiết lập Cranelift](https://github.com/rust-lang/rustc_codegen_cranelift#download-using-rustup) để biết những cách khác để bật Cranelift. Việc cài đặt trên Windows phức tạp hơn một chút. Hãy tham khảo tài liệu trong link để được hướng dẫn. Trên macOS, các bản build hiện có thể khiến app Bevy crash, nên bạn hãy chờ thêm một thời gian trước khi dùng Cranelift trên nền tảng này.

Dù Cranelift compile rất nhanh, các binary tạo ra lại chưa được tối ưu về tốc độ chạy. Ngoài ra, Cranelift nhìn chung vẫn đang trong quá trình hoàn thiện nên bạn có thể gặp vấn đề khi dùng. Đáng chú ý là các bản build WASM hiện vẫn chưa hoạt động.

Khi phát hành game của bạn, bạn vẫn nên compile nó với LLVM.

> [!caution]
> Bật Cranelift sẽ khiến bạn không thể kiểm tra biến local khi debug. Bạn chỉ có thể kiểm tra các biến static. Nguyên nhân là `rustc_codegen_cranelift` chưa hỗ trợ DWARF. Xem thêm ở [`Cranelift #166`](https://github.com/rust-lang/rustc_codegen_cranelift/issues/166).

<a name="Generic Sharing"></a>

## Generic Sharing

Cơ chế này cho phép các crate dùng chung phần code generic đã qua monomorphization thay vì tạo các bản sao. Trong một số trường hợp, nhờ vậy ta có thể “compile trước” code generic để nó không ảnh hưởng đến những lần compile tiếp theo trong quá trình phát triển. Hiện tính năng này chỉ có trên Rust nightly ([xem ở trên](02%20Rút%20ngắn%20thời%20gian%20compile.md#Rust%20compiler%20bản%20nightly)).

### Thiết lập Generic Sharing

Xem [file này](https://github.com/bevyengine/bevy/blob/latest/.cargo/config_fast_builds.toml) để có một ví dụ toàn diện hơn, hoạt động trên nhiều nền tảng.

```toml
# /path/to/project/.cargo/config.toml
[target.x86_64-unknown-linux-gnu]
rustflags = [
# (Nightly) Make the current crate share its generic instantiations
"-Zshare-generics=y",
]
```

## sccache

[sccache](https://github.com/mozilla/sccache) là bộ nhớ cache cho compiler, bao quanh `rustc` để lưu trữ các sản phẩm đã được compile.

Trong quy trình phát triển thông thường trên máy cá nhân, `sccache` đem lại ít lợi ích. Giá trị của nó thể hiện rõ khi bạn build dự án với nhiều thư mục target khác nhau hoặc thường xuyên bật tắt các feature flag.

Điều này đặc biệt đúng khi xây dựng trong môi trường container như Docker hoặc Podman. Bằng cách cấu hình `sccache` và gắn một thư mục cache chung vào các container của bạn, bạn có thể tái sử dụng các sản phẩm đã compile và giảm đáng kể thời gian compile.

Để kích hoạt `sccache`, hãy cài đặt nó và cập nhật cấu hình Cargo của bạn.

1. Cài đặt `sccache`:

   ```sh
   cargo install sccache
   ```

2. Bật `sccache` trong `.cargo/config.toml` toàn cục hoặc dự án của bạn:
   ```toml
   [build]
   rustc-wrapper = "sccache"
   ```

## Loại bỏ các feature không dùng đến của Bevy

Code nhiều hơn đồng nghĩa với thời gian compile nhiều hơn. Nếu có một số phần của Bevy (hoặc các dependency khác của bạn) mà bạn hoàn toàn không cần, bạn có thể cải thiện đáng kể thời gian compile bằng cách loại bỏ chúng. Để được hướng dẫn về cách điều hướng bộ feature (feature flags) của Bevy, hãy xem [Giảm lượng code cần compile](../09%20Releasing%20Projects/04%20Giảm%20lượng%20code%20cần%20compile.md).

---

[← Thực hành phát triển](01%20Thực%20hành%20phát%20triển.md) · [Mục lục](../README.md) · [Hot Reloading Assets →](03%20Hot%20Reloading%20Assets.md) · [Bản gốc](https://bevy.org/learn/book/development-practices/fast-compiles/)
