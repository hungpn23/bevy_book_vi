---
aliases:
  - "Compiling Less Code"
source: "https://bevy.org/learn/book/releasing-projects/compiling-less-code/"
---

# Giảm lượng code cần compile

Với tư cách là một game engine, Bevy cung cấp một loạt các feature phong phú ngay từ đầu. Tuy nhiên, khả năng cao là dự án của bạn sẽ không tận dụng hết mọi feature cùng một lúc. Việc bật tất cả các feature sẽ dẫn đến thời gian compile tăng lên và kích thước file binary của dự án bị phình to. Tuy nhiên, mỗi dự án có thể cần một tổ hợp các feature khác nhau.

Để tận dụng hết cả hai world, chúng ta cần cho phép người dùng tùy chỉnh những phần nào của Bevy được kích hoạt. Điều này được gọi là **compilation điều kiện**. Trong Rust, điều này được thực hiện thông qua việc sử dụng [feature flags](https://doc.rust-lang.org/cargo/reference/features.html).

## Các feature mặc định của Bevy

Rust cho phép chúng ta chỉ định các "feature" mặc định cho Bevy, khiến chúng được bật tự động cho những người dùng thêm Bevy vào dự án của họ. Khi bạn gọi `cargo add bevy`, điều này tạo ra mục sau trong `Cargo.toml` của bạn, theo dõi các dependency của dự án:

```toml
bevy = "0.19"
```

Đây tương đương với:

```toml
bevy = { version = "0.19", default-features = true }
```

Các feature mặc định của Bevy được thiết kế để người mới có thể dùng ngay mà không cần cấu hình thêm, cả khi bắt đầu dự án mới lẫn khi tìm hiểu các ví dụ có sẵn. Vì vậy, hầu hết chức năng của Bevy đều được bật và cấu hình thu được không đặc biệt gọn nhẹ.

Các feature mặc định không tạo ra sự phân biệt giữa opt-in và opt-out. Trong Rust, nhiều nguồn có thể bật feature nhưng không nguồn nào có thể trực tiếp tắt feature.

Để tắt các feature mặc định của Bevy, bạn cần cấu hình `Cargo.toml` như sau:

```toml
bevy = { version = "0.19", default-features = false }
```

Trong hầu hết các dự án Bevy đã xuất bản, bạn nên đặt `default-features = false`, và thay vào đó chọn chỉ các features bạn cần. Đối với hầu hết người dùng, tập hợp features là mức độ chi tiết phù hợp.

## Các nhóm feature

Bevy là một dự án lớn với nhiều chức năng khác nhau và mỗi người dùng lại có những nhu cầu riêng. Vì vậy, Bevy có _rất nhiều_ feature flag và các feature flag này thường thay đổi nhanh qua các phiên bản.

Để dễ quản lý hơn, Bevy cung cấp các “feature collection”. Đây là các feature flag chỉ có nhiệm vụ bật những feature khác. Bạn có thể xem danh sách đầy đủ các feature trong file [Cargo.toml](https://github.com/bevyengine/bevy/blob/latest/Cargo.toml) của `bevy`. Dưới đây là những feature quan trọng nhất.

- `2d`: Cho các game 2D.
- `3d`: Cho các game 3D.
- `ui` bật các giải pháp UI tích hợp sẵn của Bevy.
- `audio` bật giải pháp âm thanh của Bevy.
- `dev`: Các công cụ khác nhau cho phát triển dự án.
  - Flag này không nên được bật cho các bản build đã phát hành.

Tắt các feature mặc định và sử dụng những feature collection này giúp bạn nhanh chóng loại bỏ nhiều phần lớn của engine mà dự án không cần đến, không phải mất nhiều thời gian tìm hiểu và cập nhật từng feature flag chi tiết hơn.

> [!info]
>
> ECS của Bevy khiến việc phân tích dead code khó hơn người ta tưởng. Các system vẫn được đăng ký bất kể có entity nào mang những component đó tồn tại hay không. Mọi type được tham chiếu và mọi method được dùng khi ấy đều được đánh dấu là còn hoạt động, nên compiler không thể loại chúng khỏi file binary cuối cùng.
>
> Do đó, tắt các plugin hoặc xóa các system khỏi schedules sẽ không dẫn đến việc giảm kích thước binary.
>

## Chọn lọc feature kỹ hơn

Nếu đặc biệt quan tâm đến việc tối ưu kích thước binary, thời gian compile hay thậm chí cả hiệu năng lúc runtime, bạn có thể thấy hữu ích khi thử thu hẹp hơn nữa tập feature flag đang dùng. Quá trình này có thể rất tốn thời gian và dễ gây nản (nhất là khi cập nhật phiên bản Bevy), nên chúng tôi khuyên bạn chỉ làm khi thật sự cần thiết. Bạn _sẽ_ phải thường xuyên tìm hiểu chi tiết bên trong và lần theo cách các feature được truyền qua nhiều crate.

Các feature (feature flags) của Bevy tuân theo một quy trình khá phức tạp:

1. Một sub-crate của Bevy (ví dụ `bevy_ecs`) định nghĩa một feature.
2. Crate này được bọc bởi `bevy_internal` (một chi tiết triển khai nhằm tối ưu thời gian compile). Crate bọc bên ngoài cung cấp một phần hoặc toàn bộ các feature flag của crate bên trong dưới dạng feature.
3. Các feature flag này được phản ánh trong `bevy`.
4. Các feature flag được gộp thành các tập feature, bao gồm `default`.

Có hai cách tiếp cận khả thi để xây dựng một bộ feature tối thiểu:

1. Khi bắt đầu một dự án mới, hãy đặt `default-features = false` và chỉ thêm các feature khi chức năng mà bạn muốn sử dụng bị thiếu hoặc hoạt động không đúng.
2. Hãy bắt đầu với một tập feature tương đối rộng, xây dựng một dự án chạy được rồi thu hẹp dần. Thay mỗi feature collection bằng tập feature tương ứng, sau đó thử bỏ từng feature một để xem phần nào ngừng hoạt động.

Cả hai cách tiếp cận này đều có thể hoạt động tốt; phương pháp 1 ưu tiên thời gian compile nhanh hơn trong suốt quá trình phát triển, trong khi phương pháp 2 sẽ giúp bạn dễ dàng bắt đầu hơn. Một lần nữa, quy trình này là _hoàn toàn_ tùy chọn: bạn không nên cảm thấy rằng _phải_ làm điều này trừ khi bạn có dữ liệu thực tế cho thấy điều đó quan trọng cho dự án cụ thể của bạn.

> [!info]
>
> Các feature trong Rust có tính _cộng dồn_ (additive). Nghĩa là chỉ cần một crate trong dependency tree bật một feature của một crate nào đó thì feature ấy sẽ được bật cho tất cả những nơi dùng crate đó.
>
> Hãy lưu ý rằng các crate trong hệ sinh thái hoặc chính các sub-crate của `bevy` có thể bật nhiều feature của các sub-crate. Chỉ riêng việc bạn không bật chúng là chưa đủ.
>
> Bạn có thể kiểm tra các feature nào đã được kích hoạt bằng `cargo tree -f {p} {f}`.
>
> Nếu một dependency vô tình bật feature bạn không cần, hãy mở issue hoặc PR! Trong nhiều trường hợp, đây chỉ là một sơ suất nhỏ mà bạn có thể khắc phục bằng cách tắt `default-features` hoặc dùng feature flag riêng để kiểm soát việc bật một số chức năng của dependency đó.
>

## Tìm các crate trùng lặp

Khác với các ngôn ngữ khác, các dự án Rust có thể có nhiều phiên bản khác nhau của cùng một dependency. Điều này giúp việc xây dựng dependency tree phức tạp trở nên dễ dàng hơn, nhưng cũng có thể vô nghĩa làm tăng kích thước binary và thời gian compile.

Công cụ tốt nhất để khám phá các dependency trong Rust là [cargo tree](https://doc.rust-lang.org/cargo/commands/cargo-tree.html). Bạn có thể tìm kiếm các dependency trùng lặp bằng `cargo tree -d`.

Xử lý các dependency trùng lặp có thể khá khó khăn. Lịch sự đề nghị các maintainer ở upstream nâng phiên bản dependency thường là một cách hiệu quả, nhưng việc phối hợp các đợt release có thể khá phức tạp!

Khi giải quyết các phiên bản crate, tất cả các crate có cùng phiên bản phụ đều được xử lý như thay thế cho nhau, bởi vì chúng (ít nhất là về mặt lý thuyết) là [tương thích theo semver](https://doc.rust-lang.org/cargo/reference/semver.html). [Khoảng phiên bản](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#comparison-requirements) có thể được sử dụng trong các crate upstream, cho phép hành vi tương tự xuyên suốt các phiên bản chính. Tuy nhiên, điều này có thể khá khó để kiểm tra một cách tự động (đặc biệt nếu việc này được thực hiện cho nhiều crate).

Bạn có thể dùng tính năng patch của `cargo` để thay đổi phiên bản của một crate mà dự án phụ thuộc vào trên phạm vi toàn dự án. Như mô tả trong chương [Ghi đè dependencies](https://doc.rust-lang.org/cargo/reference/overriding-dependencies.html) của Cargo Book, bạn có thể chỉ định phiên bản dùng cho một dependency cụ thể như sau.

```toml
[patch.crates-io]
rand = "0.8.5"
```

Tuy nhiên, quy trình này cũng không hoàn toàn tránh khỏi những vấn đề. Các lỗi compile hoặc các lỗi tinh vi là rất có thể xảy ra, vì các dependency của bạn chưa được compile hoặc kiểm thử với một phiên bản chính lớn khác của crate đó.

Nếu điều này cực kỳ quan trọng đối với dự án của bạn, bạn có thể cân nhắc việc [duy trì các bản fork của bạn](04%20Giảm%20lượng%20code%20cần%20compile.md#Duy%20trì%20các%20bản%20fork%20của%20bạn), và patch các crate mà bạn phụ thuộc để đồng bộ hóa các phiên bản cần thiết, đồng thời sửa chữa các lỗi phát sinh do thay đổi các dependency.

<a name="Duy trì các bản fork của bạn"></a>

## Duy trì các bản fork của bạn

Để cố gắng compile ít hơn một chút hoặc sửa một vài lỗi nghiêm trọng, có thể có cám dỗ để duy trì các bản fork riêng của Bevy hoặc các dependency khác.

Điều này có thể cực kỳ hiệu quả: chỉ việc xóa bỏ code không sử dụng là một cách tuyệt vời để không cần compile nó! Tuy nhiên, điều này đi kèm với một chi phí rất lớn: việc thiết lập, kiểm thử và duy trì các nhánh fork tốn rất nhiều thời gian và chuyên môn. Những chi phí này tăng lên đáng kể khi bạn càng đi xa dòng upstream, đặc biệt là nếu có các tính năng mới và các sửa lỗi bug trong Bevy mà bạn muốn port về fork của mình.

Vì vậy, chúng ta khuyến nghị:

1. Chỉ fork ở giai đoạn cuối của vòng đời dự án, khi bạn không còn nâng cấp phiên bản Bevy nữa.
2. Chỉ duy trì bản fork cho các dependency đặc biệt nặng hoặc để sửa những bug nghiêm trọng.
3. Hạn chế tối đa sự khác biệt so với upstream, trừ khi bạn có lý do chính đáng để làm khác.
4. Commit file `Cargo.lock` và kiểm thử kỹ mỗi bản cập nhật hoặc thay đổi từ upstream.

Bạn có thể dùng các bản fork local của một dự án thông qua cơ chế patch của Cargo.

```toml
[patch.crates-io]
bevy = { path = "../bevy" }
```

Đối với các đội ngũ lớn hoặc phức tạp, bạn có thể ưu tiên sử dụng [crate registry khác](https://doc.rust-lang.org/cargo/reference/registries.html), cho phép bạn phối hợp các phiên bản của các crate bạn đang sử dụng trên nhiều dự án.

---

[← Biên dịch bản release](03%20Biên%20dịch%20bản%20release.md) · [Mục lục](../README.md) · [Tạo thư viện cho Bevy →](05%20Tạo%20thư%20viện%20cho%20Bevy.md) · [Bản gốc](https://bevy.org/learn/book/releasing-projects/compiling-less-code/)
