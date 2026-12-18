---
aliases:
  - "Creating libraries for Bevy"
source: "https://bevy.org/learn/book/releasing-projects/libraries-for-bevy/"
---

# Tạo thư viện cho Bevy

Một thế mạnh của Bevy là có rất nhiều **ecosystem crate** do bên thứ ba phát triển. Nhiều crate trong số này được tách ra bằng cách refactor các dự án đang hoạt động. Mở mã nguồn một phần dự án theo cách này là một cách hay để đóng góp lại cho cộng đồng. Bạn cũng có thể hưởng lợi khi những người đóng góp giúp bạn tinh chỉnh và hoàn thiện crate mà giờ đây dự án của bạn phụ thuộc vào.

Chương này trình bày một số thực hành tốt nhất khi tạo ra các thư viện mã nguồn mở với Bevy. Phần lớn các mục này cũng sẽ *áp dụng* nếu bạn tách công việc ra để tái sử dụng giữa các dự án!

## Thiết lập crate

### Đặt tên cho crate

Đặt tên vốn nổi tiếng là một trong những bài toán khó nhất của khoa học máy tính. Đặt tên cho crate cũng không ngoại lệ.

Khi cân nhắc đặt tên cho crate của bạn, chúng ta khuyến nghị rằng bạn:

- **Luôn dùng `_` thay vì `-`.** Điều này giúp tên crate nhất quán với cách người dùng nhập nó.
- **Chọn một tên cho crate của bạn phản ánh được điều gì nó làm** theo một cách khá đặc biệt.
- **Tránh nhầm lẫn với các crate Bevy chính thức tiềm năng.** `crates.io` hiện chưa có không gian tên, và `bevy_color` cùng `bevy_colour` dễ gây nhầm lẫn.
- **Hãy cân nhắc chọn một tên “thương hiệu”** cho nhóm crate của bạn (ví dụ `leafwing`). Cách này có thể thống nhất các dự án của bạn mà không làm rối namespace chính của crate.

### Cấp phép

Để người khác có thể sử dụng sản phẩm của bạn, bạn cần cấp phép cho nó. Giấy phép quy định cách người khác được phép sử dụng, sửa đổi và phân phối sản phẩm. Nếu không có giấy phép, người khác không thể sử dụng sản phẩm đó một cách hợp pháp.

Hệ sinh thái Bevy đã thống nhất sử dụng **giấy phép kép MIT và Apache 2.0** (dual licensing), giống như chính Bevy và đại đa số crate trong hệ sinh thái. Đây cũng là lựa chọn tiêu chuẩn của các dự án Rust nói chung. Chúng tôi khuyên bạn dùng cách này trừ khi có lý do cụ thể để làm khác. Nếu sau này bạn muốn sản phẩm của mình trở thành một phần của chính Bevy thì đây là cách cấp phép cần áp dụng.

Để áp dụng điều này cho crate của bạn:

1. Thêm các file `LICENSE-MIT` và `LICENSE-APACHE` vào gốc của repository của bạn. Bạn có thể sao chép chúng từ [repository của Bevy](https://github.com/bevyengine/bevy).
2. Đặt field `license` trong file `Cargo.toml` của bạn:

```toml
[package]
license = "MIT OR Apache-2.0"
```

Nếu bạn mới tìm hiểu về giấy phép mã nguồn mở, điểm mấu chốt là các giấy phép ít hạn chế (permissive license) như MIT và Apache 2.0 cho phép bất kỳ ai dùng code của bạn vào bất kỳ mục đích nào, kể cả trong các dự án thương mại, miễn là họ đính kèm nội dung giấy phép. Apache 2.0 còn cấp quyền sử dụng sáng chế một cách rõ ràng. Đây là lý do người ta ưa chuộng cách cấp phép kép (dual licensing). Người dùng có thể chọn giấy phép phù hợp hơn với mình.

Giấy phép copyleft (như GPL) yêu cầu những người sửa đổi crate của bạn chia sẻ các thay đổi của họ. Vì thế, các công ty dùng Bevy có thể sẽ ngần ngại chọn crate của bạn làm dependency. Tùy góc nhìn, đây có thể là ưu điểm hoặc nhược điểm. Bạn nên tránh dùng các giấy phép ít gặp hoặc có điều khoản khác thường trong hầu hết trường hợp, vì chúng sẽ cản trở đáng kể cả việc sử dụng sản phẩm lẫn việc đóng góp trở lại cho crate.

### Khai báo dependency vào Bevy

Khi tạo một crate phụ thuộc vào Bevy, có hai chiến lược:

- **Tận dụng trực tiếp `bevy`.** Dễ dàng thiết lập và cập nhật, và dễ dàng sửa đổi nếu người dùng muốn chỉ đến fork của họ hoặc `bevy/main`.
- **Tận dụng các sub-crates của Bevy**, chẳng hạn như `bevy_ecs` và `bevy_input`. Phương pháp này phù hợp cho các dự án không phụ thuộc trực tiếp vào `bevy`, đồng thời cho phép tốc độ compile nhanh hơn: crate của bạn có thể compile trước khi `bevy` hoàn tất.

Chúng tôi khuyên bạn nên dùng các sub-crate, chủ yếu vì lợi ích về thời gian compile.

Dù bạn chọn phương án nào, bạn cũng nên *luôn luôn* chỉ định `default-features = false` trong `Cargo.toml`. Điều này đảm bảo rằng crate của bạn không kéo vào code không cần thiết. Hãy nhớ rằng: trong Rust, các feature chỉ có thể được kích hoạt, không thể bị tắt.

## Hoàn thiện crate

### Viết code theo idiom của Bevy và Rust

Người dùng sẽ mong crate của bạn đem lại cảm giác như một phần mở rộng tự nhiên của Bevy. Chỉ cần tuân theo một vài quy ước sau là bạn đã tiến gần đến mục tiêu đó.

- **Xuất plugin.** Điểm vào tiêu chuẩn cho một thư viện Bevy là một [`Plugin`](https://docs.rs/bevy/latest/bevy/app/trait.Plugin.html). Ngay cả khi crate của bạn đơn giản, việc bao bọc logic thiết lập của bạn trong một plugin sẽ cung cấp cho người dùng một cách thức nhất quán và có thể dự đoán để tích hợp nó: `app.add_plugins(YourPlugin)`.
- **Dùng ECS ở những nơi phù hợp.** Người dùng Bevy mong các crate họ dùng sẽ tận dụng component, resource, event và message. Tổ chức crate theo cách này giúp bạn dễ mở rộng, sửa đổi và kiểm tra nó hơn.
- **Đừng panic.** Code của library hầu như không bao giờ nên gây crash. Hãy lập trình theo hướng phòng ngừa lỗi và trả về `Result` khi có vấn đề. Nếu không có chỗ nào để trả lỗi về, hãy log lỗi hoặc cảnh báo. Chỉ dùng panic khi cần bảo vệ các invariant đảm bảo soundness. Đọc thêm về [cách xử lý lỗi tại đây](../03%20Control%20Flow/06%20Xử%20lý%20lỗi.md).
- **Tuân theo các hướng dẫn API của Rust.** Các [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) là một tài liệu tham khảo tuyệt vời cho việc đặt tên, tài liệu và thiết kế API.
- **Dùng feature flag để người dùng chủ động bật những chức năng tốn tài nguyên hoặc chỉ phục vụ nhu cầu đặc thù.** Nếu crate của bạn có các tích hợp tùy chọn (ví dụ serialization, công cụ debug, hỗ trợ một số subsystem của Bevy), hãy dùng [các feature của Cargo](https://doc.rust-lang.org/cargo/reference/features.html) để kiểm soát việc bật chúng thay vì mặc định đưa tất cả vào. Cách này giúp rút ngắn thời gian compile và tránh buộc người dùng phải cài những dependency không mong muốn. Dưới đây là một vài hướng dẫn.
  - Hãy đặt tên các feature dựa trên những gì chúng cho phép (ví dụ: `serialize`, `bevy_ui`), chứ không phải dựa trên những gì chúng phụ thuộc.
  - Giữ các feature mặc định ở mức tối thiểu.
  - Hãy mô tả các feature trong `Cargo.toml` bằng cách viết comment phía trên từng feature.
- **Hãy cân nhắc hỗ trợ `no_std`.** Nếu crate của bạn chủ yếu là logic — toán học, cấu trúc dữ liệu, mẫu ECS — thì có thể bạn hoàn toàn không cần thư viện tiêu chuẩn. Điều này giúp crate của bạn có thể sử dụng được trong nhiều môi trường hơn, bao gồm cả các nền tảng nhúng và WebAssembly mà không cần một runtime đầy đủ.
  - Điều này dễ dàng nhất khi thiết lập ngay từ đầu dự án; việc lắp đặt nó sau này sẽ khó hơn nhưng vẫn không phải là điều không thể.
  - Thêm `#![no_std]` vào `lib.rs` của bạn, với một `std` feature flag để kích hoạt bất kỳ thứ gì cần nó.
  - Trong hầu hết các trường hợp, bạn có thể chỉ sử dụng `core` hoặc `alloc` trực tiếp thay vì...
  - Hãy xác nhận các dependency của bạn hoạt động được khi không có `std` bằng cách compile cho một target không có `std` (chẳng hạn như `wasm32v1-none`).
  - Để có thêm lời khuyên về chủ đề này, hãy xem xét [ví dụ `no_std`](https://github.com/bevyengine/bevy/tree/latest/examples/no_std/library) của Bevy, nơi sẽ hướng dẫn bạn các thực hành tốt nhất và cách thiết lập.

### Giảm thiểu dependencies

Bạn nên cố gắng giữ dependency tree của mình gọn gàng. Mọi dependency bạn thêm đều là dependency mà người dùng của bạn thừa hưởng, và là thứ bạn cần cập nhật thường xuyên.

Hãy nhìn kỹ từng dependency được đưa vào: chúng thường có thể được thay thế bằng cách sử dụng một cách tiếp cận hơi khác, hoặc bằng cách vendoring chỉ một phần nhỏ của thư viện bạn cần.

Nếu bạn cần sử dụng một dependency, hãy ưu tiên sử dụng các dependency giống như Bevy, và tìm các crate được bảo trì tốt, được sử dụng rộng rãi nếu không.

Hãy *đặc biệt* thận trọng khi thêm những dependency có thể khiến người dùng bị ràng buộc chặt vào một hệ sinh thái, chẳng hạn như `tokio`.

### Tài liệu

Tài liệu tốt là yếu tố thiết yếu cho cả việc tiếp nhận ban đầu và việc sử dụng lâu dài. Thêm vào đó, nó giúp crate của bạn dễ dàng duy trì hơn!

Tối thiểu, crate của bạn cần có:

- Một **README** giải thích crate làm gì và hiển thị một ví dụ sử dụng tối thiểu. Đây là thứ đầu tiên mọi người nhìn thấy trên crates.io và GitHub.
  - Nếu crate của bạn liên quan đến hình ảnh (rendering, UI, animation), việc thêm ảnh chụp màn hình hoặc GIF vào README sẽ tạo ra khác biệt rất lớn. Một đoạn ghi hình ngắn khi chạy ví dụ có thể giúp người đọc hiểu crate của bạn làm gì nhanh hơn bất kỳ đoạn văn nào.
- **Một doc comment ở cấp crate** (dùng `//!` ở đầu file `lib.rs`) để giới thiệu tổng quan và liên kết đến những type quan trọng nhất.

  - Bạn có thể tránh việc phải duy trì cả một file README và một comment tài liệu ở cấp độ crate bằng cách sử dụng `#![doc = include_str!("../README.md")]` ở đầu `lib.rs`. Điều này sẽ đưa README của bạn vào làm tài liệu của crate trên [docs.rs](https://docs.rs), giúp mọi thứ đồng bộ.
- **Thêm chú thích tài liệu cho tất cả các mục công khai.** `cargo doc --open` nên tạo ra tài liệu hữu ích và có thể điều hướng được.
  - Theo quy ước, dòng đầu tiên của mỗi doc comment trong Rust mô tả type đó là *gì* hoặc module đó làm gì.
  - Sau đó, sau một dòng trống, thông tin chi tiết được cung cấp. Điều này có thể bao gồm cách sử dụng, giá trị trả về, các method liên quan hoặc các trường hợp mà code gây ra panic.
  - Bật lint `missing_docs` để phát hiện các vấn đề một cách tự động.

Rust hỗ trợ doc comments với các ví dụ in-line (doc-tests) được compile và kiểm thử bởi `cargo test`. Những điều này giúp giữ cho tài liệu của bạn chính xác khi code của bạn phát triển.

Bạn cũng nên cân nhắc viết các chú thích mô tả ở cấp độ module (`//!` ở đầu mỗi module) để giải thích mục đích của module đó và cách các nội dung của nó liên quan đến nhau. Những chú thích này đặc biệt có giá trị trong các crate lớn nơi người dùng điều hướng qua tài liệu theo cấp độ module.

### Ví dụ

Người dùng trước hết sẽ học cách sử dụng crate của bạn bằng cách đọc và chạy các ví dụ, vì vậy hãy đầu tư để làm cho crate của bạn rõ ràng và tự thân.

- **Đặt các ví dụ trong thư mục `examples/`** ở gốc của crate của bạn.
- **Hãy biến mỗi ví dụ thành một chương trình hoàn chỉnh, có thể chạy được.** Người dùng nên có thể chạy `cargo run --example <name>` và thấy thứ gì đó hoạt động.
- **Hãy giữ các ví dụ tập trung.** Một khái niệm mỗi ví dụ là tốt hơn một demo khổng lồ duy nhất.
- **Thêm chú thích** giải thích ví dụ minh họa điều gì và bất kỳ phần thiết lập nào không hiển thị ngay lập tức.

```toml
# Cargo.toml
[[example]]
name = "basic_usage"
path = "examples/basic_usage.rs"
```

Khi khai báo dependency vào Bevy hoặc các sub-crate của Bevy, bạn luôn nên dùng `default-features=false`. Tuy nhiên, bạn thường cần thêm feature để tạo một ví dụ có tính tương tác. Bạn có thể khai báo `bevy` dưới dạng `dev-dependency` với mọi feature cần thiết để tận dụng ưu điểm của cả hai cách.

### Kiểm soát chất lượng tự động

Hãy thiết lập CI sớm. Một workflow GitHub Actions cơ bản có thể phát hiện các lỗi trước khi chúng đến tay người dùng và giúp việc chấp nhận đóng góp trở nên dễ dàng hơn nhiều.

Đây là một điểm khởi đầu tốt và đơn giản:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy
      - run: cargo fmt --all -- --check
      - run: cargo clippy --all-targets --all-features -- -D warnings
      - run: cargo test --all-features
      - run: cargo doc --all-features --no-deps
```

Điều này kiểm tra định dạng, chạy các lint của Clippy, chạy các test của bạn và xác minh tài liệu của bạn được compile — tất cả trong một workflow duy nhất.

Chúng ta có một vài gợi ý thiết lập bổ sung:

- **Kiểm tra đối với phiên bản Rust hỗ trợ tối thiểu (MSRV)** nếu bạn đã khai báo.
- **Chạy các ví dụ trong CI** để bảo đảm chúng không dần hỏng theo thời gian. Lệnh `cargo run --example <name>` dùng được cho các ví dụ headless. Các ví dụ có đồ họa có thể cần môi trường headless hoặc phần cứng riêng, hoặc bạn chỉ cần compile mà không chạy.
- **Từ chối cảnh báo trong CI, không phải trong crate của bạn.** Hãy sử dụng `-D warnings` làm cờ Clippy trong CI thay vì `#![deny(warnings)]` trong code của bạn, vì điều này có thể làm hỏng build cho các user của bạn khi các phiên bản Rust mới thêm các lint.
- **Tắt lint `type_complexity`.** Code Bevy vốn thường có những type phức tạp, nhất là trong query và system parameter. Hãy đặt lint này ở mức allow trong `Cargo.toml` để tránh các cảnh báo gây nhiễu vốn không phản ánh vấn đề thực sự trong code viết theo phong cách Bevy.

  ```toml
  [lints.clippy]
  type_complexity = "allow"
  ```

Hãy xem chương của chúng ta về [Kiểm thử](../08%20Development%20Practices/04%20Kiểm%20thử%20ứng%20dụng%20Bevy.md): lời khuyên này đặc biệt hữu ích cho các tác giả thư viện.

### Cấu hình repository trên GitHub

Có một vài điều chúng ta nên cấu hình cho mọi dự án mã nguồn mở công khai mới:

- **Bảo vệ branch chính.** Yêu cầu các PR phải vượt qua CI trước khi merge. Điều này giúp người đóng góp tránh vô tình làm hỏng thứ gì đó và cho bạn cơ hội review các thay đổi trước khi merge. Trên GitHub, hãy cấu hình trong Settings → Branches → Branch protection rules.
- **Dùng squash-and-merge.** Gộp các commit của một PR thành một commit duy nhất giúp lịch sử branch chính gọn gàng, dễ đọc. Mỗi lần merge tạo thành một mục độc lập trong `git log`, nhờ đó việc viết changelog, bisect và revert đơn giản hơn nhiều. Bạn có thể đặt cách này làm chiến lược merge mặc định (hoặc duy nhất) trong phần cài đặt repository trên GitHub.

## Chia sẻ crate

### Xuất bản

Trước khi xuất bản lên [crates.io](https://crates.io), hãy đảm bảo rằng `Cargo.toml` của bạn có các metadata giúp người dùng tìm và đánh giá crate của bạn:

```toml
[package]
name = "bevy_your_crate"
version = "0.1.0"
edition = "2024"
license = "MIT OR Apache-2.0"
description = "A short, one-line description of what your crate does"
repository = "https://github.com/you/bevy_your_crate"
readme = "README.md"
keywords = ["bevy", "gamedev"]
categories = ["game-development"]
```

Tiền tố `bevy_` là một quy ước mạnh mẽ trong hệ sinh thái — nó giúp crate của bạn được phát hiện và ngay lập tức báo hiệu rằng đó là một thư viện Bevy.

Khi bạn đã sẵn sàng, hãy xuất bản với:

```sh
cargo publish
```

Hãy dùng [semantic versioning](https://semver.org/) cho các bản release. Với crate chưa đến phiên bản 1.0 (như hầu hết crate trong hệ sinh thái Bevy), tăng minor version (`0.1.0` → `0.2.0`) báo hiệu có breaking change, còn tăng patch version (`0.1.0` → `0.1.1`) báo hiệu các bản sửa lỗi tương thích ngược.

### Giới thiệu crate

Nếu bạn đã bỏ công sức để tạo và xuất bản một crate, thì có lẽ bạn muốn mọi người sử dụng nó. Việc đưa crate của bạn đến trước mắt người dùng:

- **Viết một bài blog hoặc thông báo ngắn.** Giải thích *vì sao* bạn xây dựng crate và nó giải quyết những vấn đề nào sẽ giúp mọi người có lý do để dùng thử.
- **Gửi crate lên [Bevy Assets](https://bevy.org/assets/).** Đây là danh mục chính thức các crate trong hệ sinh thái Bevy và là nơi nhiều người dùng tìm đến đầu tiên. Hãy mở một PR trên [repository bevy-assets](https://github.com/bevyengine/bevy-assets) để gửi crate của bạn.
- **Đăng bài trên [Bevy Discord](https://discord.gg/bevy).** Kênh `#showcase` là một nơi chào đón, nơi cộng đồng chia sẻ các bản phát hành mới. Cộng đồng rất sẵn lòng cung cấp phản hồi.
- **Chia sẻ trên mạng xã hội.** Các bài viết trên Reddit ([r/bevy](https://reddit.com/r/bevy), [r/rust](https://reddit.com/r/rust), [r/rust_gamedev](https://reddit.com/r/rust_gamedev)), Mastodon và Bluesky có gắn hashtag `#BevyEngine` có thể tiếp cận đông đảo độc giả.

Hãy đảm bảo README, tài liệu crate và các bài đăng trên mạng xã hội của bạn nói rõ bạn đã làm ra thứ gì và vì sao người khác có thể muốn dùng nó. Đừng xem nhẹ giá trị của một ảnh chụp màn hình hoặc GIF đẹp mắt. Sự chỉn chu là dấu hiệu rõ ràng cho thấy maintainer đã dành thời gian tạo ra một sản phẩm đáng dùng.

## Bảo trì crate

### Theo kịp các phiên bản Bevy

Major version của Bevy mà crate của bạn dùng phải khớp với phiên bản Bevy mà người dùng đang sử dụng. Vì vậy, người dùng kỳ vọng các crate trong hệ sinh thái luôn theo sát các bản release của Bevy.

Việc này có thể tốn khá nhiều công sức, nhưng có một vài thực hành giúp ích:

- **Ghi rõ crate của bạn hỗ trợ phiên bản Bevy nào** trong cả README lẫn tài liệu ở cấp crate. Một pattern phổ biến là dùng bảng tương thích như sau.

  | `your_bevy_crate` | Bevy |
  | ----------------- | ---- |
  | 0.3-0.4           | 0.15 |
  | 0.2               | 0.14 |
  | 0.1               | 0.13 |

- **Phát hành phiên bản mới của crate mỗi khi Bevy ra phiên bản mới.** Người dùng sẽ cần một phiên bản tương thích và việc cập nhật kịp thời cho thấy crate của bạn đang được bảo trì tích cực.
- **Tách breaking change khỏi việc nâng phiên bản.** Nếu bạn tách các breaking change trong API của mình khỏi những lần nâng phiên bản Bevy, người dùng sẽ dễ xử lý hơn nhiều vì có thể giải quyết từng vấn đề một.
- **Dùng branch hoặc tag** để duy trì các phiên bản cũ nếu bạn cần backport các bản sửa lỗi.
- **Chuẩn bị bản phát hành tiếp theo trong giai đoạn release candidate của Bevy.** Giai đoạn này tồn tại để dành thời gian cho các tác giả crate trong hệ sinh thái cập nhật và phát hiện các vấn đề sớm: hãy tận dụng nó!
- **Cùng cộng đồng cập nhật phiên bản.** Các crate được phát triển tích cực thường nhận được PR từ những người dùng nóng lòng muốn nâng phiên bản. Hãy phối hợp với họ để hoàn thiện quá trình migration và chia sẻ khối lượng công việc.
- **Sử dụng [hướng dẫn migration của Bevy](https://bevy.org/learn/migration-guides/).** Đây là resource chính để cập nhật code của bạn.

### Quản lý các đóng góp

Khi crate của bạn được nhiều người quan tâm, sẽ có người muốn đóng góp. Hãy tạo điều kiện để người dùng tự giải quyết vấn đề họ gặp phải và đừng cản trở họ.

Có một vài thực hành quản lý dự án đơn giản nhưng lại mang lại hiệu quả lớn:

- **Thêm CONTRIBUTING.md** để giải thích cách xây dựng dự án, chạy các test và những loại đóng góp nào bạn mong đợi. Ngay cả một bản ngắn cũng sẽ loại bỏ một rào cản thực tế.
- **Sử dụng nhãn vấn đề** để giúp các cộng tác viên tìm các điểm khởi đầu tốt và tìm kiếm trong danh sách công việc chưa hoàn thành. Tự do điều chỉnh các danh mục để đáp ứng nhu cầu của bạn.
- **Bổ sung co-maintainer khi crate phát triển.** Chỉ có một maintainer vừa tạo ra bottleneck vừa khiến dự án phụ thuộc vào một người duy nhất (bus factor). Nếu một người đóng góp thường xuyên đã có được sự tin tưởng của bạn, hãy cấp cho họ quyền merge trên GitHub và thêm họ làm owner trên crates.io bằng lệnh `cargo owner --add <username>`. Nhờ vậy, crate vẫn có thể tiếp tục phát hành các bản cập nhật ngay cả khi bạn bận việc riêng.

Nhưng mã nguồn mở cũng là một quá trình xã hội không kém gì một chiến lược kỹ thuật. Đây là những lời khuyên quan trọng nhất của chúng ta về việc trở thành một người duy trì mã nguồn mở tốt:

- **Hãy xác định rõ ràng mục đích của crate bạn.** Một tầm nhìn rõ ràng sẽ giúp giảm thiểu xung đột và thúc đẩy sự hợp tác hiệu quả. Đừng ngại nói về những thứ crate của bạn *không phải là*.
- **Hãy phản hồi kịp thời và tử tế.** Khi đóng góp cho dự án mã nguồn mở, người khác đang dành tặng bạn thời gian của họ. Một câu trả lời nhanh chóng và thân thiện luôn được hoan nghênh, kể cả khi câu trả lời là “cảm ơn bạn, nhưng đề xuất này chưa phù hợp với định hướng của dự án”.
- **Đặt kỳ vọng về khả năng sẵn sàng của bạn.** Nếu bạn duy trì crate vào thời gian rảnh rỗi, hãy nói rõ điều đó. Các cộng tác viên đánh giá cao sự trung thực về thời gian phản hồi, và đáng ngạc nhiên là họ rất thông cảm nếu bạn cởi mở về những giới hạn của mình.
- **Hãy xem xét các PR một cách cẩn thận.** Hãy giải thích *tại sao* bạn yêu cầu thay đổi, chứ không chỉ *cái gì* cần thay đổi. Những đánh giá tốt sẽ giúp các cộng tác viên hiểu được các quy ước của crate của bạn và khiến các PR trong tương lai trở nên tốt hơn.
- **Khuyến khích đánh giá từ cộng đồng.** Người dùng và những người đóng góp của bạn có những góc nhìn hữu ích về các thay đổi tiềm năng. Bạn nên chào đón sự quan tâm và chuyên môn của họ. Bevy làm điều này một cách rất hiệu quả!
- **Hãy nhờ giúp đỡ khi cần.** Bảo trì một crate mã nguồn mở có thể khiến bạn quá tải, nhất là khi làm một mình. Cộng đồng Bevy thân thiện và giàu kinh nghiệm. Đừng ngần ngại xin lời khuyên, nhờ review hay tìm sự giúp đỡ trên [Bevy Discord](https://discord.gg/bevy). Nếu bạn kiệt sức vì công việc bảo trì, bạn hoàn toàn có thể nói rõ điều đó và kêu gọi tình nguyện viên đứng ra hỗ trợ.

### Duy trì changelog

Khi crate của bạn phát triển, hãy giúp người dùng của bạn theo kịp.

- **Duy trì file CHANGELOG.md** theo định dạng [Keep a Changelog](https://keepachangelog.com/). Với mỗi bản phát hành, hãy nhóm các thay đổi theo các tiêu đề Added, Changed, Deprecated, Removed và Fixed. Nhờ vậy, người dùng có thể nhanh chóng biết có gì mới và những gì có thể ảnh hưởng đến họ.
- **Nêu bật các breaking change.** Khi một bản release có breaking change, hãy liệt kê rõ ràng ngay ở đầu release notes kèm theo hướng dẫn migration.
- **Với những breaking change lớn, hãy viết hướng dẫn migration.** Bạn không cần viết quá cầu kỳ. Thường chỉ cần vài dòng minh họa trước và sau khi thay đổi là đủ.

  ```rust
  // Before (0.2)
  app.add_plugins(YourPlugin { speed: 5.0 });

  // After (0.3)
  app.add_plugins(YourPlugin::default())
     .insert_resource(YourSettings { speed: 5.0 });
  ```

- **Gắn tag cho các bản release trong Git** và dùng GitHub Releases (hoặc tính năng tương đương trên nền tảng bạn dùng) để công bố release notes cùng với tag. Nhờ đó, người dùng biết ngay nên xem những thay đổi ở đâu.

### Hỗ trợ người dùng

Khi cơ sở người dùng của bạn tăng lên, mọi người sẽ yêu cầu trợ giúp để sử dụng crate của bạn. Bạn không cần cảm thấy bị ép buộc phải làm điều đó (bạn gần như chắc chắn không được trả tiền cho việc này), nhưng có một vài thực hành có thể giúp ích:

- **Cập nhật tài liệu để đáp ứng các câu hỏi của người dùng.** Nếu người dùng có một câu hỏi, có thể là tài liệu chưa rõ ràng. Hãy cập nhật chúng để bạn không cần phải làm điều này lại.
- **Tạo một thread trong #ecosystem-crates trên Discord của Bevy.** Hãy nhờ các moderator hỗ trợ việc này trong #community và tập hợp mọi người tại một nơi để có thể giúp đỡ lẫn nhau.
- **Bật Github Discussions.** Đây có thể là một nơi tuyệt vời được chỉ mục bởi công cụ tìm kiếm để mọi người đặt câu hỏi và nhận được sự hỗ trợ.
- **Đừng nghĩ mình phải làm hài lòng tất cả mọi người.** Không có crate nào phù hợp với tất cả mọi người. Bạn không có nghĩa vụ sửa crate để đáp ứng mọi trường hợp sử dụng hay chỉ dẫn từng người dùng mới cách giải quyết vấn đề riêng của họ. Bạn hoàn toàn có thể từ chối hoặc đôi khi không trả lời.

---

[← Giảm lượng code cần compile](04%20Giảm%20lượng%20code%20cần%20compile.md) · [Mục lục](../README.md) · [Bevy có phù hợp với dự án của bạn không? →](../10%20Is%20Bevy%20Right%20for%20Your%20Project/01%20Bevy%20có%20phù%20hợp%20với%20dự%20án%20của%20bạn%20không.md) · [Bản gốc](https://bevy.org/learn/book/releasing-projects/libraries-for-bevy/)
