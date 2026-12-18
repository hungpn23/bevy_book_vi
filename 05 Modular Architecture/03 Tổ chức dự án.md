---
aliases:
  - "Project Organization"
source: "https://bevy.org/learn/book/modular-architecture/project-organization/"
---

# Tổ chức dự án

Khi dự án Bevy của bạn phát triển, việc lưu trữ mọi thứ trong một file `main.rs` duy nhất sẽ trở nên khó chịu! Nhưng bạn nên chia tách nó như thế nào, và các công cụ nào bạn có thể sử dụng để làm điều đó?

Thật may mắn, cộng đồng Bevy đã có câu trả lời cho những câu hỏi này:

- Tách code của bạn dựa trên "domain" mà nó bao phủ.
  - Hãy nghĩ xem bạn có thể tái sử dụng, hoặc vô hiệu hóa có chọn lọc một số tính năng nào.
  - Code thay đổi cùng nhau nên cũng phải sống chung.
  - Đừng cố nhóm các object lại theo "loại", chẳng hạn như "components" và "systems".
- Đừng cố gắng làm cho nó hoàn hảo ngay từ đầu.
  - Hãy chia nhỏ các vấn đề dần dần, khi các khu vực trở nên phức tạp và khó kiểm soát.
  - Sau đó, bạn sẽ có cái nhìn rõ ràng hơn về hình dạng của chương trình.
  - Nó cũng giúp bạn tiết kiệm thời gian ở giai đoạn đầu của dự án.
- Hãy tận dụng module, crate và cơ chế visibility của Rust để tổ chức code.
  - Hãy chú ý đến [orphan rules](https://doc.rust-lang.org/reference/items/implementations.html#orphan-rules) khi kiến trúc các dự án đa crate.
- Một [plugin](02%20Plugins.md) cho mỗi module, và một plugin cho mỗi crate (có thể chứa nhiều plugin lồng nhau) là một mặc định tốt.
  - Đặt chúng ở đầu các file của bạn có thể hoạt động như một "mục lục" đơn giản và nhất quán.

## Modules

Rust's [module system](https://doc.rust-lang.org/book/ch07-02-defining-modules-to-control-scope-and-privacy.html) linh hoạt và dễ sử dụng, cho phép bạn chia code sang nhiều file.

Thông thường, chúng ta nhận thấy rằng việc chia nhỏ các file vượt quá khoảng 1000 dòng là kích thước phù hợp cho các dự án Rust và Bevy. Nếu file quá nhỏ, bạn sẽ phải liên tục chuyển đổi giữa các file, và nếu file quá lớn, việc tìm kiếm source code trong một file sẽ trở nên khó chịu.

Module nằm bên trong file không đặc biệt hữu ích, nhưng bạn có thể dùng chúng để kiểm soát visibility, cho phép gập code (code folding) và thường gặp chúng trong các test.

## Crates

Khi dự án phát triển hơn nữa, bạn nên cân nhắc dùng [workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html) để chia dự án thành nhiều [crates](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html).

Việc sử dụng các crate rất hữu ích khi tái sử dụng code giữa các dự án, chuẩn hóa API cho các lĩnh vực cụ thể, hoặc [tạo thư viện](../09%20Releasing%20Projects/05%20Tạo%20thư%20viện%20cho%20Bevy.md) để chia sẻ với các người dùng Bevy khác. Code game nhìn chung khá giống code thư viện trong Bevy, vì vậy việc dần dần tách ra các khối ổn định từ cơ sở hạ tầng của game của bạn là một việc hợp lý và tự nhiên.

Ngay cả khi chỉ làm một game, việc tách dự án thành nhiều crate vẫn có thể rất đáng công! Vì [Rust thực hiện compile song song ở cấp crate](https://www.feldera.com/blog/cutting-down-rust-compile-times-from-30-to-2-minutes-with-one-thousand-crates), chia code thành nhiều crate có thể rút ngắn đáng kể thời gian compile ở các dự án lớn, ngoài những lợi ích mà bạn đã có từ các [mẹo thiết lập để compile nhanh hơn](../08%20Development%20Practices/02%20Rút%20ngắn%20thời%20gian%20compile.md) của chúng tôi.

[`cargo build --timings`](https://doc.rust-lang.org/cargo/reference/timings.html) là một công cụ vô cùng hữu ích để đo lường và tối ưu hóa điều này. Hãy cố gắng giảm các điểm nghẽn bằng cách có ý thức về các dependency giữa các crate, nhưng hãy nhớ rằng khi phát triển game, thời gian compile tăng dần quan trọng hơn nhiều so với thời gian compile sạch.

Đây là một lý do cốt lõi khiến việc chia code của bạn thành các crate lại có ích cho việc làm việc với Bevy: nó cho phép compiler giới hạn các thay đổi chỉ vào các crate bạn đã chỉnh sửa, và sử dụng kết quả compile được lưu cache cho mọi thứ còn lại.

## Visibility của item

Rust cho phép bạn giới hạn một cách chi tiết phần code nào có thể truy cập các item và struct khác nhau. Cơ chế này gọi là [visibility](https://doc.rust-lang.org/reference/visibility-and-privacy.html). Tài liệu tham khảo trong link giải thích rất rõ các chi tiết.

Khi làm game, bạn có thể thấy việc cân nhắc visibility có phần quá mức cần thiết. Ta muốn thử nghiệm và chỉnh sửa thật nhanh! Cứ mày mò xem sao! Tìm ra điều thú vị! Thậm chí có khi cả nhóm chỉ có mình bạn!

Nghĩ vậy phần lớn cũng đúng. Lập trình game thường cần một cách làm linh hoạt, ít ràng buộc hơn. Dù vậy, vẫn có vài lý do chính đáng để tận dụng cơ chế visibility của Rust.

- Cẩn thận duy trì các invariant.
  - Các pattern getter/setter đơn giản có kèm validation rất hiệu quả.
  - Với những pattern phức tạp hơn, việc dùng command hoặc system parameter tùy chỉnh thường có ích vì giúp đảm bảo chỉ có một workflow được khuyến nghị.
  - Encapsulation tốt đảm bảo rằng khi muốn thay đổi cách một phần code hoạt động, bạn chỉ cần sửa ở một nơi.
- Phát hiện dead code.
  - Nếu các type, method hay function của bạn là `pub`, Rust sẽ không biết chúng có phải dead code hay không.
  - Dead code làm tăng thời gian compile, khiến người đọc khó hiểu và dần trở nên lỗi thời.
- Giữ cho code gọn gàng *ở mức hợp lý*.
  - Việc thử nghiệm và chỉnh sửa nhanh rất quan trọng. Rust sẽ hỗ trợ bạn khi refactor, nên hãy chú ý đừng để các phần code phụ thuộc chằng chịt vào nhau.
  - Buộc bên sử dụng code phải dùng đúng cách sẽ giúp bạn thay đổi phần triển khai bên trong dễ dàng hơn về sau.

Tóm lại, `pub(crate)` là mức visibility mặc định hợp lý cho các item trong dự án lớn. Các method nội bộ, invariant và chi tiết triển khai nên để private, vốn là mặc định của Rust. Cuối cùng, chỉ nên dùng `pub` hoàn toàn cho các interface bạn chủ ý chia sẻ, các component hoặc resource cốt lõi như `Player` hay `TileMapIndex` và các plugin mà bạn thêm vào `main.rs` để đưa những chức năng cuối cùng vào ứng dụng.

Các field nên có cùng mức visibility với struct chứa chúng. Bạn có thể bỏ qua các method getter/setter, trừ khi cần thực hiện validation.

## Ví dụ về cách tổ chức dự án

Giờ ta đã nắm được các công cụ sẵn có. Hãy cùng xem một dự án giả định có thể thay đổi và phát triển ra sao. Studio nhỏ của chúng ta đang làm một game bắn súng góc nhìn thứ nhất dành cho một người chơi, lấy bối cảnh miền Tây hoang dã!

Bước đầu tiên là tạo một dự án mới. Cấu trúc thư mục của chúng ta sẽ trông như sau:

- src/
  - main.rs
- Cargo.toml

Đơn giản vậy thôi! Chúng ta viết chương trình Hello World với [`DefaultPlugins`](https://docs.rs/bevy/latest/bevy/struct.DefaultPlugins.html), thêm vài plugin của bên thứ ba mà ta biết sẽ cần rồi đặt tất cả vào `main.rs`.

Tiếp theo, ta sẽ cần một character controller cho game bắn súng góc nhìn thứ nhất. Ta tìm trên mạng một template hoặc ví dụ có giấy phép ít hạn chế rồi sao chép vào file mới `player.rs` trong dự án và khai báo file này làm module con trong `main.rs`. Ta tạo một `PlayerPlugin`, thêm nó vào `fn main` rồi kiểm tra xem nhân vật đã có thể nhảy quanh và ngắm bắn chưa. Ta *không* dùng thêm library cho phần này vì biết rằng mình sẽ cần tùy chỉnh hành vi của nhân vật rất nhiều.

Chúng ta cũng cần vài asset tạm, nên ta lên [itch.io](https://itch.io/) và lấy một thứ có tỷ lệ gần đúng với nhu cầu. Lúc này dự án có cấu trúc như sau.

- assets/
  - main_character.gltf
- src/
  - main.rs
  - player.rs
- Cargo.toml

Giờ một phần gameplay cơ bản đã hoạt động, đã đến lúc xây dựng phần hạ tầng mà ta biết chắc sẽ cần, cụ thể là menu và màn hình chờ tải. Ta xem lại công việc ở các dự án trước rồi thoải mái sao chép những phần cần thiết sang nhiều file trong thư mục `ui` mới. Lúc này, ta thiết lập một `GameState` cơ bản để có thể tạm dừng và khởi động lại game cũng như xử lý việc mở và đóng menu. Ta đặt nó trong `main.rs` vì nó được dùng trong toàn dự án. Giờ dự án có cấu trúc như sau.

- assets/
  - main_character.gltf
- src/
  - ui/
    - mod.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - main.rs
  - player.rs
- Cargo.toml

Ta đã có khởi đầu thuận lợi, giờ là lúc thêm vài tính năng nữa! Hãy tạo một số kẻ địch cơ bản. Khoan đã, ta muốn dùng chung character controller cho cả người chơi lẫn kẻ địch. Sau khi refactor nhanh, ta có cấu trúc như sau.

- assets/
  - main_character.gltf
- src/
  - characters/
    - mod.rs
    - controller.rs
    - player.rs
  - ui/
    - mod.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - main.rs
- Cargo.toml

Với sự trợ giúp của Rust compiler, điều đó không quá tệ. Và giờ, chúng ta có thể cuối cùng thêm các kẻ thù!

- assets/
  - main_character.gltf
  - enemy.gltf
- src/
  - characters/
    - mod.rs
    - controller.rs
    - enemies.rs
    - player.rs
  - ui/
    - mod.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - main.rs
- Cargo.toml

Hãy thêm vài cơ chế chiến đấu. Sau vài commit, dự án của ta có thêm một thư mục hoàn toàn mới chứa rất nhiều logic game và kẻ địch đã thực sự biết hành động.

- assets/
  - main_character.gltf
  - enemy.gltf
- src/
  - characters/
    - mod.rs
    - ai.rs
    - controller.rs
    - enemies.rs
    - player.rs
  - combat/
    - mod.rs
    - life_and_damage.rs
    - weapons.rs
  - ui/
    - mod.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - main.rs
- Cargo.toml

Logic và hành vi của kẻ địch ngày càng phức tạp và rối rắm. Hãy tìm hiểu một chút rồi chuyển sang giải pháp [Goal Oriented Action Planning](https://goap.crashkonijn.com/readme/theory) tinh vi hơn. Giờ đây ta có cấu trúc sau.

- assets/
  - main_character.gltf
  - enemy.gltf
- src/
  - characters/
    - ai/
      - mod.rs
      - goals.rs
      - actions.rs
      - planning.rs
    - mod.rs
    - controller.rs
    - enemies.rs
    - player.rs
  - combat/
    - mod.rs
    - life_and_damage.rs
    - weapons.rs
  - ui/
    - mod.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - main.rs
- Cargo.toml

Chà, thời gian compile bắt đầu kéo dài đáng kể và mọi thứ cũng dần phức tạp hơn. Hãy refactor dự án thành một workspace. Ta cứ làm từng bước một, trước tiên thiết lập đúng cấu hình đơn giản nhất, sau đó mới tách các sub-crate ra. Ta sẽ tạo một app dạng binary và một library duy nhất, chuyển mọi thứ trừ nội dung của main.rs vào library rồi khai báo library ấy làm dependency của binary.

- assets/
  - main_character.gltf
  - enemy.gltf
- wild_west_game/
  - src/
    - main.rs
  - Cargo.toml
- wild_west_lib/
  - src/
    - characters/
      - ai/
        - mod.rs
        - goals.rs
        - actions.rs
        - planning.rs
      - mod.rs
      - controller.rs
      - enemies.rs
      - player.rs
    - combat/
      - mod.rs
      - life_and_damage.rs
      - weapons.rs
    - ui/
      - mod.rs
      - main_menu.rs
      - pause_menu.rs
      - settings_menu.rs
    - lib.rs
    - Cargo.toml
- Cargo.toml

Chúng ta đã phải di chuyển `GameState` vào `lib.rs` để có thể sử dụng nó trong các plugin của chúng ta, nhưng điều đó cũng không quá tệ. Bây giờ khi mọi thứ đã hoạt động trở lại, hãy bắt đầu tách các thành phần ra! Chúng ta chắc chắn có thể tách riêng thư viện AI mới của chúng ta: đó là thứ mà chúng ta có thể muốn xuất bản vào một ngày nào đó!

- assets/
  - main_character.gltf
  - enemy.gltf
- wild_west_game/
  - src/
    - main.rs
  - Cargo.toml
- wild_west_lib/
  - src/
    - characters/
      - mod.rs
      - controller.rs
      - enemies.rs
      - player.rs
    - combat/
      - mod.rs
      - life_and_damage.rs
      - weapons.rs
    - ui/
      - mod.rs
      - main_menu.rs
      - pause_menu.rs
      - settings_menu.rs
    - lib.rs
- better_goap/
  - src/
    - lib.rs
    - goals.rs
    - actions.rs
    - planning.rs
  - Cargo.toml
- Cargo.toml

Chúng ta vẫn chưa chắc chắn chính xác cách hoạt động của hệ thống chiến đấu sẽ ra sao, và nó cần tương tác chặt chẽ với code nhân vật của chúng ta. Hãy để vấn đề này ở yên cho lúc này. Tuy nhiên, chúng ta đã từng bị "code spaghetti" (spaghetti code) với giao diện người dùng (UI) làm phiền trước đây: hãy tách nó ra và giảm bớt sự cám dỗ. Chúng ta sẽ định nghĩa các cài đặt khác nhau cho UI trong `wild_west_lib` bằng cách sử dụng resources, và `wild_west_ui` mới của chúng ta chỉ đơn giản là đọc và ghi các giá trị của các resources này.

- assets/
  - main_character.gltf
  - enemy.gltf
- wild_west_game/
  - src/
    - main.rs
  - Cargo.toml
- wild_west_lib/
  - src/
    - characters/
      - mod.rs
      - controller.rs
      - enemies.rs
      - player.rs
    - combat/
      - mod.rs
      - life_and_damage.rs
      - weapons.rs
    - lib.rs
- wild_west_ui/
  - src/
    - lib.rs
    - main_menu.rs
    - pause_menu.rs
    - settings_menu.rs
  - Cargo.toml
- better_goap/
  - src/
    - lib.rs
    - goals.rs
    - actions.rs
    - planning.rs
  - Cargo.toml
- Cargo.toml

Qua câu chuyện studio giả định này phát triển game, ta có thể hiểu vì sao lại có hai lời khuyên “đừng cố làm đúng ngay từ đầu” và “hãy tổ chức code theo chức năng”.

Khi bạn xây dựng dự án, nhu cầu của bạn sẽ thay đổi, và việc thiết kế kiến trúc quá mức với một cấu trúc file đẹp mắt sẽ lãng phí thời gian và làm chậm tiến độ của bạn. Nhưng điều đó không có nghĩa là bạn nên hoàn toàn mù quáng trước các nhu cầu tiềm năng trong tương lai! Bằng cách nhóm các code liên quan lại với nhau, chúng ta có thể nhanh chóng và đáng tin cậy tách các file ra, và tách các thư mục thành các crate riêng biệt khi cần thiết.

Nếu bạn giữ cho mỗi refactor nhỏ, sử dụng version control và đảm bảo dự án của bạn luôn chạy được, việc thử nghiệm với project structure và architecture sẽ trở nên dễ dàng và an toàn!

---

[← Plugins](02%20Plugins.md) · [Mục lục](../README.md) · [Renderer của Bevy →](../06%20The%20Bevy%20Renderer/01%20Renderer%20của%20Bevy.md) · [Bản gốc](https://bevy.org/learn/book/modular-architecture/project-organization/)
