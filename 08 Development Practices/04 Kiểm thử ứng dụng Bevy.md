---
aliases:
  - "Testing Bevy Apps"
source: "https://bevy.org/learn/book/development-practices/testing/"
---

# Kiểm thử ứng dụng Bevy

Các game và các app đồ họa vốn dĩ rất khó để kiểm thử, nhưng điều đó không có nghĩa là bạn không nên thử. Ngay cả trong một dự án thay đổi nhanh chóng, dành vài phút để viết các test có thể giúp bạn tiết kiệm hàng giờ debug sau này.

Bevy cố gắng hết sức để hỗ trợ bạn trong việc này. Ở đây, chúng tôi đã tổng hợp một số kinh nghiệm tốt từ các dự án thực tế. Chương này là khóa học cấp tốc dành cho người mới làm quen với testing trong Rust hoặc các developer giàu kinh nghiệm hơn đang tìm lời khuyên riêng cho Bevy về các pattern hiệu quả. Để tìm hiểu đầy đủ hơn về testing trong Rust, hãy xem [Rust Book](https://doc.rust-lang.org/book/ch11-00-testing.html), [Rust by Example](https://doc.rust-lang.org/rust-by-example/testing.html) hoặc [tài liệu rustc về kiểm thử](https://doc.rust-lang.org/rustc/tests/index.html).

## Unit Tests

Unit test kiểm tra xem từng phần chức năng nhỏ, cụ thể có hoạt động như mong đợi hay không. Chúng đặc biệt hữu ích khi bạn có logic phức tạp, các phép toán khó hoặc những invariant quan trọng cần duy trì.

Khi làm game, có thể bạn muốn viết unit test để đảm bảo lượng máu hiện tại luôn nằm giữa `0` và mức máu `MAX`, dữ liệu có thể được serialize rồi deserialize mà không mất thông tin, hoặc việc tra cứu tile không bao giờ gây panic ngay cả khi truy cập ngoài phạm vi. Hãy cố gắng viết thêm một unit test mỗi lần bạn sửa một bug khó hoặc chưa tự tin rằng một hành vi nào đó là đúng.

Trong Rust, unit test nằm trong cùng file với code cần test, thường ở một module riêng tên là `tests`. Ta dùng flag đặc biệt `test` để đảm bảo code trong module này chỉ được compile khi chạy test.

Trong module này, chúng ta viết các test. Mỗi test nên là một function được đặt tên mô tả, có gắn chú thích riêng `#[test]`. Test có thể gây ra panic, thường thông qua các lời gọi `.unwrap`, `.expect`, `assert!` hoặc `assert_eq!`. Một panic đồng nghĩa với việc test thất bại:

```rust
#[cfg(test)]
mod test {
	#[test]
	fn one_plus_one_is_two(){
		assert_eq!(1 + 1, 2)
	}
}
```

## Documentation Tests

Rust cho phép bạn nhúng code bên trong tài liệu API tuyến tính của bạn một cách trực tiếp. Bạn có thể viết một test tài liệu như sau:

```rust
/// The life of a creature.
/// 
/// # Usage
/// 
/// ```rust
/// use my_crate::Life;
/// 
/// let mut life = Life::new(100);
/// life += Life(3);
/// 
/// assert_eq!(life.current, life.max);
/// ```
struct Life {
	current: u32,
	max: u32,
}
```

Riêng với doc test, assertion là tùy chọn. Thường thì chỉ cần code compile được là đủ.

Doc tests có ba mục đích:

1. Giới thiệu cho người đọc về cách sử dụng dự định của API.
2. Chức năng như một con chim sẻ báo hiệu khi các thay đổi trong code khiến tài liệu của bạn trở nên lỗi thời.
3. Chạy các unit test nhanh để kiểm tra các invariant.

Không có gì ngạc nhiên khi thấy chúng cực kỳ hữu ích để dạy người dùng về các thư viện! Tuy nhiên, chúng lại không còn thuyết phục bằng trong một game hoặc app.

Bạn có thể sẽ muốn dần dần dọn dẹp source code của bạn khi dự án của bạn ổn định, đặc biệt nếu bạn đang làm việc trong một nhóm. Tài liệu và test là một phần quan trọng của quá trình này.

Tuy nhiên, doc test minh họa cách sử dụng sẽ ít hữu ích hơn khi tính năng “go to usages” đã đưa người đọc đến hàng chục chỗ áp dụng ý tưởng đó trong thực tế.

Xét cho cùng, nếu _chỉ_ đánh giá các công cụ này ở vai trò test thì unit test làm tốt hơn. Unit test không làm ngắt mạch đọc và thường được IDE hỗ trợ tốt hơn. Hãy dành doc test để hướng dẫn cách sử dụng và giải thích những invariant quan trọng, còn khi mục tiêu chính là kiểm thử thì hãy dùng unit test.

## Integration Tests

Các integration test được sử dụng để đảm bảo rằng tất cả các phần của dự án của bạn khớp với nhau và tạo ra kết quả cuối cùng mong muốn.

Trong Rust, các integration test thường được viết bằng cách tạo một file `.rs` chứa các function `#[test]` bên trong thư mục `tests` của dự án. Khác với unit test, các test này chỉ có thể truy cập công khai API của crate.

Đối với các game cụ thể, các bài kiểm tra tích hợp mang lại một số vấn đề nghiêm trọng:

1. Hầu hết game cần có đồ họa để chạy. Nếu không khởi tạo được đồ họa, game thường sẽ panic mà không cho biết rõ nguyên nhân. Hầu hết nhà cung cấp CI đều không cung cấp GPU hay màn hình.
2. Hầu hết game cần input từ người dùng để tiếp tục diễn tiến.
3. Điều kiện khiến test thất bại có thể rất khó nhận ra và thường đòi hỏi con người đánh giá hoặc xử lý thông tin bằng mắt. Nếu mã hóa cứng nhắc các state mong muốn, bạn có thể tạo ra những test dễ hỏng và phải viết lại liên tục.

Với nhóm nhỏ, công sức bỏ ra để vượt qua những trở ngại này thường không đáng. Có thể bạn chỉ cần unit test và manual testing.

## Tăng tốc manual testing

Dù quy trình test tự động phức tạp đến đâu, bạn vẫn nên thường xuyên test dự án bằng tay để phát hiện những bug bất ngờ và đánh giá tổng thể dự án.

Bạn sẽ làm điều này *nhiều*, vì vậy hãy dành thời gian để quy trình này vừa nhanh vừa dễ chịu. Hãy tận dụng các công cụ phát triển hiện có, tự tạo thêm chúng và làm cho việc nhảy sang các state game có vấn đề trở nên dễ dàng hơn.

Bạn nên tạo riêng một feature flag `devtools` cho app (và bật mặc định) để bật tất cả tiện ích test và debug mà dự án có thể cần. Việc tái hiện các bug khó có thể cực kỳ tốn thời gian. Hẳn bạn không muốn phải compile lại game chỉ để bật các công cụ này. Sau đó, khi [build để phát hành](../09%20Releasing%20Projects/03%20Biên%20dịch%20bản%20release.md), hãy tắt feature flag `devtools`.

Các ví dụ trong Rust là một công cụ test mạnh đến bất ngờ, cho phép bạn tạo thêm các binary với cấu hình riêng. Bạn có thể cấu hình một binary để khởi động game với menu cài đặt đang mở, một binary khác để nhận argument từ command line và chuyển thẳng đến màn chơi được chỉ định, và binary thứ ba để bắt đầu lượt chơi mới với nhân vật tạo sẵn.

Việc thêm system vào các ví dụ này có thể khá đơn giản. Một pattern hữu ích là thay đổi trực tiếp [state](../03%20Control%20Flow/04%20States.md) mong muốn để đưa bạn đến một thời điểm cụ thể trong game. Run condition [`run_once`](https://docs.rs/bevy/latest/bevy/ecs/schedule/common_conditions/fn.run_once.html) cũng đặc biệt hữu ích để tránh hành vi bất ngờ sau khi thiết lập xong. Bạn thậm chí có thể thêm assertion để kiểm tra xem các bước thiết lập đã cho kết quả như mong muốn chưa.

Theo thời gian, có thể bạn sẽ muốn tích hợp workflow này trực tiếp vào cơ chế lưu game, chẳng hạn để nhanh chóng load và lưu các snapshot của những game state đáng chú ý. Cách này có thể rất hiệu quả, nhưng bạn nên cân nhắc kỹ chiến lược migration. File lưu game không có những thông báo lỗi hữu ích như khi compiler báo lỗi, và việc tự động nâng cấp các file đó là một bài toán khó.

<a name="Kiểm thử với ECS"></a>

## Kiểm thử với ECS

Khi kiểm tra các app Bevy một cách tích hợp hơn, phần lớn những gì chúng ta quan tâm nằm trong ECS. Để kiểm tra xem logic game của chúng ta có hoạt động hay không, chúng ta cần thiết lập một số state world và sau đó xác nhận một số điều về nó.

Các công cụ dưới đây được trình bày theo thứ tự tăng dần về mức độ thực tế và độ phức tạp. Bạn có thể kết hợp chúng, nhưng hãy ưu tiên các method đơn giản hơn khi có thể.

### ECS tốt nhất là không cần ECS

Chỉ vì dữ liệu của bạn nằm bên trong ECS không có nghĩa là bạn bắt buộc phải sử dụng ECS trong các test. Đây là một nhận xét hiển nhiên, nhưng đáng ngạc nhiên là rất dễ bị bỏ qua.

Nếu một component hoặc resource có method cần test, bạn có thể tạo trực tiếp một instance của type đó và test method mà không cần thiết lập rườm rà.

```rust
#[derive(Component)]
struct Life {
    current: u32,
    max: u32,
}

impl Life {
    fn new(max: u32) -> Self {
        Life { current: max, max }
    }

    fn heal(&mut self, amount: u32) {
        self.current = (self.current + amount).min(self.max);
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn healing_is_clamped_to_max() {
        let mut life = Life { current: 90, max: 100 };
        life.heal(50);
        assert_eq!(life.current, 100);
    }
}
```

Đây là những bài test nhanh nhất và đơn giản nhất mà bạn có thể viết, và chúng nên là mặc định của bạn khi logic bạn quan tâm bị cô lập trong một component hoặc resource duy nhất. Nếu function bạn đang test không cần một `World`, thì bài test của bạn cũng không cần.

### Kiểm thử trực tiếp bằng `World`

Khi bạn cần kiểm tra các function trợ giúp thiết lập các entity hoặc resources, bạn có thể tạo một [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html) trực tiếp và thực hiện các assertions đối với nó.

Lưu ý rằng function hỗ trợ `spawn_enemy` bên dưới nhận trực tiếp `&mut World`. Đây là pattern phổ biến cho các tiện ích kiểm thử và code thiết lập, nhưng trong các system gameplay thực tế, bạn thường không làm vậy (thay vào đó nên dùng `Commands`).

```rust
fn spawn_enemy(world: &mut World, health: u32) -> Entity {
    world.spawn((Enemy, Life::new(health))).id()
}

#[test]
fn enemies_spawn_at_full_health() {
    let mut world = World::new();
    let goblin = spawn_enemy(&mut world, 20);
    let dragon = spawn_enemy(&mut world, 500);

    assert_eq!(world.get::<Life>(goblin).unwrap().current, 20);
    assert_eq!(world.get::<Life>(dragon).unwrap().current, 500);
}
```

Khi sử dụng mẫu này, các method `World` sau cực kỳ hữu ích:

- [`World::get`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.get) và [`get_mut`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.get_mut) để đọc và ghi nhanh chóng vào các component trên một entity đã được lưu trữ.
- [`World::resource`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.resource) và [`resource_mut`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.resource_mut) thực hiện cùng chức năng cho các resource.
- Dùng [`World::query`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.query) để duyệt qua nhiều entity.
- [`World::write_message`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.write_message) để gửi message.
- [`World::trigger`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.trigger) dùng để gửi các event.

Cách này phù hợp để test các function thiết lập và logic đơn giản phụ thuộc vào world. Tuy nhiên, làm việc trực tiếp với `World` có thể buộc bạn viết nhiều boilerplate code và khiến bạn đau đầu với borrow checker. Nếu thấy nản hoặc muốn test trực tiếp các system của game, bạn nên dùng một trong những cách dưới đây.

### Chạy Systems thủ công

[`World::run_system_once`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.run_system_once) chạy một system duy nhất trên `World` rồi trả quyền điều khiển về nơi gọi. Bạn chỉ cần chuẩn bị dữ liệu, chạy system và kiểm tra kết quả.

```rust
#[derive(Component)]
struct Poisoned;

#[derive(Resource)]
struct PoisonStrength(u32);

fn apply_poison(
    mut query: Query<&mut Life, With<Poisoned>>,
    strength: Res<PoisonStrength>,
) {
    for mut life in &mut query {
        life.current = life.current.saturating_sub(strength.0);
    }
}

#[test]
fn poison_only_hurts_poisoned_creatures() {
    let mut world = World::new();
    world.insert_resource(PoisonStrength(5));
    let poisoned = world.spawn((Life::new(100), Poisoned)).id();
    let healthy = world.spawn(Life::new(100)).id();

    world.run_system_once(apply_poison).unwrap();

    assert_eq!(world.get::<Life>(poisoned).unwrap().current, 95);
    assert_eq!(world.get::<Life>(healthy).unwrap().current, 100);
}
```

Nếu system của bạn trả về một giá trị, `run_system_once` sẽ truyền nó qua `Result`. Điều này có thể hữu ích để tạo các trợ giúp test phức tạp đánh giá state của world, trả về một giá trị sạch duy nhất mà bạn có thể viết các assertion về qua nhiều test.

Nếu dùng [`run_system_once_with`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html#method.run_system_once_with), bạn còn có thể truyền các giá trị input để cấu hình chính xác cách system hoạt động. Tuy nhiên, như thường lệ, hãy hết sức thận trọng với những test quá cầu kỳ. Chúng chẳng giúp ích gì nếu bản thân chúng còn dễ sai hơn đoạn code bạn đang kiểm thử.

Các thao tác trì hoãn (deferred operations) được đưa vào queue qua [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Commands.html) sẽ tự động được áp dụng khi system chạy xong.

Lưu ý rằng mỗi lần gọi sẽ tạo mới system. Các biến [`Local`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Local.html) sẽ bị reset sau mỗi lần gọi và những filter dùng cho change detection như `Added` hay `Changed` sẽ không hoạt động như trong một schedule thực sự. Nếu cần các chức năng đó, hãy dùng [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html) (xem phần tiếp theo).

Đây nên là cách tiếp cận mặc định của chúng ta để kiểm tra các system thực tế từ app và thiết lập các kịch bản phức tạp. Chúng ta có quyền truy cập đầy đủ dữ liệu và sự thoải mái khi sử dụng ECS của Bevy, nhưng vẫn kiểm soát chính xác những gì được chạy và khi nào.

### Chạy toàn bộ Schedule

Khi hành vi bạn quan tâm xuất phát từ sự tương tác *giữa* các system, bạn có thể xây dựng một [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html) và chạy nó trên một `World`. Điều này cho phép bạn xác minh [thứ tự chạy system](../03%20Control%20Flow/02%20Systems.md#Chạy%20Systems%20trong%20Schedules) và [run conditions](../03%20Control%20Flow/03%20Bỏ%20qua%20một%20số%20System.md), những thứ mà `run_system_once` không thể làm được.

```rust
fn regenerate(mut query: Query<&mut Life>) {
    for mut life in &mut query {
        life.heal(1);
    }
}

#[test]
fn ordering_affects_outcome() {
    let mut world = World::new();
    world.insert_resource(PoisonStrength(5));
    world.spawn((Life::new(100), Poisoned));

    let mut schedule = Schedule::default();
    schedule.add_systems((apply_poison, regenerate).chain());
    schedule.run(&mut world);

    let life = world.query::<&Life>().single(&world);
    // poison runs first: 100 - 5 + 1 = 96
    // without .chain(), the order would be ambiguous
    assert_eq!(life.current, 96);
}
```

Mỗi lần gọi [`schedule.run`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html#method.run) sẽ thực thi các system một lần. Bạn có thể gọi nó trong một vòng lặp nếu cần mô phỏng nhiều tick.

Bây giờ, các test của bạn phụ thuộc vào nhiều thành phần hơn, nên việc xác định nguyên nhân khi có lỗi trở nên khó khăn hơn. Hãy thử test các system riêng lẻ trước những nơi bạn có thể, và hãy dành các test ở cấp độ schedule cho những lúc bạn đang kiểm tra cụ thể về thứ tự của system hoặc tương tác giữa chúng.

### Chạy từng bước trong vòng lặp `App`

Nhìn xa hơn một bước nữa, bạn thậm chí còn có thể xây dựng một [`App`](https://docs.rs/bevy/latest/bevy/app/struct.App.html), thêm các plugin của bạn, và tiến nó về phía trước bằng [`app.update()`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.update). Mỗi lần gọi `update` sẽ chạy một frame đầy đủ: `Startup` (lần gọi đầu tiên), sau đó là `PreUpdate`, `Update`, `PostUpdate`, và cứ tiếp tục như vậy.

Lý do chúng ta chọn [plugins](../05%20Modular%20Architecture/02%20Plugins.md) thay vì một `Schedule` thô là vì plugins. Giả sử game của chúng ta có một `CombatPlugin` đăng ký resource `PoisonStrength` và system `apply_poison`. Bạn có thể thử nghiệm toàn bộ plugin mà không cần thủ công tái tạo các thành phần bên trong của nó:

```rust
#[test]
fn combat_plugin_applies_poison_each_frame() {
    let mut app = App::new();
    app.add_plugins((MinimalPlugins, CombatPlugin));

    let entity = app.world_mut().spawn((Life::new(100), Poisoned)).id();

    app.update();

    // CombatPlugin registered PoisonStrength(5) and the apply_poison system
    let life = app.world().get::<Life>(entity).unwrap();
    assert_eq!(life.current, 95);
}
```

Đây là cách gần nhất với việc “chạy game” mà bạn có thể làm trong một unit test. Các system của bạn sẽ chạy trong môi trường plugin và schedule thực tế mà không cần chạy toàn bộ phần còn lại của game.

Tuy nhiên, để mô phỏng sát thực tế như vậy, ta phải chấp nhận rằng các test này dễ hỏng hơn nhiều. Code hoàn toàn không liên quan cũng có thể làm test thất bại. Khi refactor, ta thường chuyển logic quan trọng vào hoặc ra khỏi những plugin đang test. Hãy xem cách này như một hình thức integration testing gọn nhẹ. Nó giúp bạn đảm bảo mọi phần phối hợp với nhau như mong đợi, nhưng cũng khá mất công bảo trì. Hãy dành các test này cho logic quan trọng của game và cân nhắc kỹ các assertion để tránh làm hỏng test vì những thay đổi không liên quan.

#### Chạy đến khi hoàn tất

Đôi khi bạn không quan tâm *khi nào* một sự kiện xảy ra, chỉ quan tâm *rằng* nó đã xảy ra. Ví dụ: một level được tải, một animation kết thúc, một nhân vật chết, v.v. Bạn có thể gọi [`app.update()`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.update) trong một vòng lặp và kiểm tra sau mỗi tick:

```rust
#[test]
fn poisoned_creature_eventually_dies() {
    let mut app = App::new();
    app.add_plugins((MinimalPlugins, CombatPlugin));
    let entity = app.world_mut().spawn((Life::new(30), Poisoned)).id();

    // 30 hp at 5 damage/tick = 6 ticks to die; cap at 20 for margin
    for _ in 0..20 {
        app.update();

        if app.world().get::<Life>(entity).unwrap().current == 0 {
            return; // Test passed!
        }
    }

    panic!("creature did not die to poison within 20 ticks");
}
```

Bạn cần giới hạn số vòng lặp, vì nếu không, một bug có thể khiến test rơi vào vòng lặp vô hạn. Hãy chọn một con số cao hơn mức dự kiến một chút để có khoảng dự phòng, nhưng đừng đặt quá cao đến mức bạn phải chờ mất vài phút khi test bị kẹt.

Đây là pattern tốn nhiều công sức nhất trong số những pattern được trình bày ở đây. Nó chỉ thực sự đáng dùng cho các test dạng mô phỏng khi số frame chính xác không quan trọng.

## Mock input của người dùng

Xét thuần túy về kỹ thuật, việc mock input của người dùng trong Bevy khá đơn giản. Nếu bạn gửi các message thích hợp (ví dụ như `MouseButtonInput`) từ `bevy_winit`, `bevy_input` hoặc nguồn tương tự trong `First`, tất cả system của Bevy sẽ tự động tiếp nhận và xử lý chúng thành các hành động trong game.

Các thách thức đến từ:

1. Xác định *khi nào* gửi các event.
2. Xác định abstraction layer phù hợp để làm việc.
3. Đảm bảo rằng các test này không quá mong manh.

Các vấn đề này liên quan chặt chẽ với nhau. Thao tác ở mức pixel, tọa độ và mili giây dễ triển khai và cho kết quả sát thực tế, nhưng mọi test viết theo cách này sẽ hỏng mỗi khi giao diện người dùng thay đổi.

Bạn nên ưu tiên:

1. Gửi input người dùng ở mức cao nhất có thể. Ưu tiên hành động thay vì input, thao tác state thay vì đi qua các trung gian.
2. Tìm các object để tương tác bằng cách query chúng, thay vì sử dụng phím tắt hoặc cú nhấp chuột giả lập vị trí.
3. Xác định state app bằng cách lấy dữ liệu cơ sở trực tiếp.
4. Quyết định xem có nên tiến hành polling để kiểm tra xem state có thay đổi hay không (kèm thời gian chờ).

Chỉ gửi các input cấp thấp khi mục tiêu rõ ràng là kiểm tra lớp dịch chuyển từ cấp thấp sang cấp cao, chẳng hạn như khi bạn đang viết bộ quản lý input của riêng mình.

## Thiết kế kiến trúc để dễ kiểm thử

Khi tự hỏi _“làm thế nào để kiểm thử chương trình Bevy này?”_, bạn nên nghĩ ngay đến những khó khăn khi kiểm thử kết quả hiển thị. Lý do là việc kiểm thử đồ họa có những đặc điểm sau.

1. Đơn giản là không thể thực hiện được trong hầu hết các bộ CI giá rẻ hoặc miễn phí.
2. Rất khó để thực hiện một cách vững chắc, và
3. Nó chậm hơn đáng kể và tốn kém hơn ngay cả khi bạn đã có một bộ cài đặt hoạt động.

Vì vậy, điều bạn cần quan tâm nhất là tách phần đồ họa khỏi toàn bộ phần còn lại của ứng dụng để dễ kiểm thử *những phần đó* hơn.

Khi làm việc với các unit test, điều này khá dễ dàng. Hãy giữ phạm vi của các test ở mức thấp để chúng không bao giờ phải khởi tạo bất kỳ code đồ họa nào. Miễn là kiến trúc plugin của bạn hợp lý (bổ sung `DefaultPlugins` và các thành phần tương tự trực tiếp vào app chính của bạn), việc này sẽ trở nên đơn giản.

Khó khăn xuất hiện khi bạn muốn viết headless integration test. Nếu điều này quan trọng với dự án, bạn nên tạo ngay một headless integration test và luôn kiểm tra kỹ để đảm bảo test ấy tiếp tục chạy được. Gỡ một dependency vào rendering mà bạn vô tình thêm vào từ một tháng trước khó hơn nhiều so với ngăn nó lọt vào branch `main` ngay từ đầu.

Các plugin của chính Bevy được thiết kế để hoạt động khá ổn định ngay cả khi không có rendering. Chẳng hạn, `bevy_ui` và `bevy_ui_render` là hai crate riêng biệt, mỗi crate có plugin riêng. Cách tốt nhất để đảm bảo code chạy được mà không cần rendering (đôi khi gọi là chạy “headless”) là tạo một feature flag `headless` cho app, rồi tắt các plugin gây crash trong một khối cfg được điều khiển bằng feature flag đó.

```rust
let mut app = App::new();

#[cfg(not(feature = "headless"))]
app.add_plugins(DefaultPlugins);

#[cfg(feature = "headless")]
app.add_plugins(
	DefaultPlugins.build()
	// Not a complete list!
	.disable::<AudioPlugin>()
	.disable::<UiRenderPlugin>()
);

app.run()
```

Bạn cũng có thể dùng các feature có điều kiện để giảm lượng code phải compile cho cấu hình headless (xem [Giảm lượng code cần compile](../09%20Releasing%20Projects/04%20Giảm%20lượng%20code%20cần%20compile.md)), nhưng cách này thường gây nhiều phiền toái và khó migration hơn so với việc xử lý từng panic ngay khi nó phát sinh.

Trong code của mình, hãy cẩn thận đừng bao giờ để logic gameplay phụ thuộc vào cách render một thứ gì đó. Dù trong trường hợp nào, đây cũng là cách làm hợp lý để tránh các bug bất ngờ. Tách code thành nhiều crate có thể giúp bạn duy trì invariant này vì Cargo sẽ giúp phát hiện các dependency vòng. Tuy nhiên, với dự án nhỏ, cách làm đó có thể khiến mỗi vòng thử nghiệm và chỉnh sửa chậm đi đáng kể.

## Kiểm thử kết quả hiển thị

Như đã thảo luận ở trên, việc kiểm tra output đồ họa là *khó*. Tuy nhiên, đôi khi bạn không có lựa chọn nào khác.

Có ba vấn đề cần giải quyết:

1. **Thu thập dữ liệu** từ màn hình một cách tự động.
2. **Chạy mà không có GPU thực tế**, vì hầu hết các nhà cung cấp CI đều không cung cấp một.
3. **Đánh giá kết quả**, khi "đúng" mang tính chủ quan, khó phân tích bằng máy tính và thay đổi liên tục.

Việc thiết lập tất cả những điều này khá phức tạp. Chúng ta sẽ đi qua các khái niệm và chỉ dẫn bạn đến các công cụ phù hợp, nhưng hãy chuẩn bị tinh thần dành nhiều thời gian để tìm hiểu tài liệu bên ngoài và dành hàng giờ để khắc phục các lỗi nhằm đạt được một cấu hình mà bạn cảm thấy hài lòng.

### Ghi lại dữ liệu đồ họa

Bevy cung cấp component [`Screenshot`](https://github.com/bevyengine/bevy/blob/latest/examples/window/screenshot.rs) để ghi màn hình theo chương trình. Hãy tạo một entity với component `Screenshot` và gắn một observer để xử lý kết quả:

```rust
fn take_screenshot(mut commands: Commands) {
commands
    .spawn(Screenshot::primary_window())
    .observe(save_to_disk("screenshot.png"));
}
```

[`save_to_disk`](https://docs.rs/bevy/latest/bevy/render/view/window/screenshot/fn.save_to_disk.html) ghi lại hình ảnh đã bắt được vào một file. Nếu bạn cần dữ liệu pixel thô, hãy quan sát event [`ScreenshotCaptured`](https://docs.rs/bevy/latest/bevy/render/view/window/screenshot/struct.ScreenshotCaptured.html) trực tiếp để lấy [`Image`](https://docs.rs/bevy/latest/bevy/image/struct.Image.html). Ví dụ [`screenshot`](https://github.com/bevyengine/bevy/blob/latest/examples/window/screenshot.rs) có một minh họa hoàn chỉnh.

Với các CI pipeline, Bevy cung cấp plugin [`bevy_ci_testing`](https://docs.rs/bevy/latest/bevy/dev_tools/ci_testing/index.html) để đọc file cấu hình RON và phát event (bao gồm chụp ảnh màn hình và thoát app) tại những frame có số thứ tự chỉ định. Bạn cần bật feature flag `bevy_ci_testing` mới dùng được plugin này. Dưới đây là file `.ron` và lệnh `bash` mà Bevy dùng để kiểm thử chính các ví dụ rendering của mình trong CI.

```ron
(
    // Fix the timestep so animations are deterministic
    frame_time: Some(0.0166),
    events: [
        (100, Screenshot),
        (101, AppExit),
    ],
)
```

```bash
CI_TESTING_CONFIG=ci_config.ron cargo run --example my_example --features bevy_ci_testing
```

`bevy_ci_testing` cũng có thể chụp ảnh có tên, ghi lại video, di chuyển camera và xử lý các event tùy chỉnh. Xem [tài liệu API](https://docs.rs/bevy/latest/bevy/dev_tools/ci_testing/index.html) của nó để biết thêm chi tiết.

Nếu cần render mà không mở bất kỳ cửa sổ nào (chẳng hạn trên build server không có display server), ví dụ [`headless_renderer`](https://github.com/bevyengine/bevy/blob/latest/examples/app/headless_renderer.rs) của Bevy minh họa cách render lên một texture ngoài màn hình bằng `RenderTarget::Image` khi đã tắt `WinitPlugin`.

### Chạy kiểm thử đồ họa trong CI

Hầu hết CI runner đều không có GPU. Muốn render bất kỳ thứ gì, bạn cần hai thứ sau.
- Một **renderer phần mềm** để mô phỏng GPU trên CPU,
- Và trên Linux, một **virtual display** để đáp ứng các yêu cầu của hệ thống cửa sổ.

#### Software Renderers

Software renderer thực hiện toàn bộ công việc của GPU trên CPU. Chúng chậm hơn nhiều so với phần cứng thực, nhưng vẫn tạo ra kết quả rendering thật và giúp phát hiện các bug thực sự trong quá trình rendering.

Các tùy chọn của bạn thay đổi tùy theo nền tảng:

| Nền tảng | Graphics API | Software Renderer        | Ghi chú                                        |
| -------- | ------------ | ------------------------ | -------------------------------------------- |
| Linux    | Vulkan       | [Lavapipe](https://docs.mesa3d.org/drivers/llvmpipe.html)               | Cài đặt qua `mesa-vulkan-drivers`            |
| Windows  | DX12         | [WARP](https://learn.microsoft.com/en-us/windows/win32/direct3darticles/directx-warp)                   | Có sẵn trong Windows                           |
| macOS    | Metal        | Thường không có sẵn | Một số runner macOS của GitHub có GPU vật lý |

Trong CI, thông thường bạn sẽ muốn dùng các biến môi trường để buộc chương trình sử dụng software renderer.

```bash
# Force a specific backend
WGPU_BACKEND=vulkan cargo run --example my_example

# Or select a specific adapter by name
WGPU_ADAPTER_NAME=llvmpipe cargo run --example my_example
```

Bạn có thể thử software rendering trên máy của mình bằng cách cấu hình [`WgpuSettings`](https://docs.rs/bevy/latest/bevy/render/settings/struct.WgpuSettings.html) như sau.

```rust
App::new()
    .add_plugins(DefaultPlugins.set(RenderPlugin {
        render_creation: RenderCreation::Automatic(WgpuSettings {
            force_fallback_adapter: true,
            ..default()
        }),
        ..default()
    }));
```

#### Màn hình ảo trên Linux khi chạy headless

Trên Linux, việc tạo cửa sổ đòi hỏi phải có display server (X11 hoặc Wayland), trong khi các CI runner thường không có sẵn dịch vụ này. [`xvfb-run`](https://manpages.ubuntu.com/manpages/noble/man1/xvfb-run.1.html) bọc command của bạn trong một framebuffer X11 ảo như sau.

```bash
sudo apt-get install xvfb
xvfb-run cargo run --example my_example --features bevy_ci_testing
```

#### Self-Hosted Runners

Software renderer dùng được, nhưng chạy chậm và không hoạt động hoàn toàn giống GPU thật. Trong ngành phát triển game, việc tự vận hành CI runner trên máy có phần cứng đồ họa thật phổ biến hơn ở các lĩnh vực phát triển phần mềm khác. Một máy tính để bàn có GPU tầm trung đặt dưới gầm bàn là đủ để chạy test đồ họa trên phần cứng thật. Kết quả sẽ sát hơn nhiều với những gì người chơi thực sự thấy.

Cả [GitHub Actions](https://docs.github.com/en/actions/hosting-your-own-runners) lẫn [GitLab CI](https://docs.gitlab.com/runner/install/) đều hỗ trợ self-hosted runner. Cách thiết lập khá đơn giản. Hãy cài runner agent lên máy có GPU và màn hình (hoặc `xvfb`), đăng ký runner với nhà cung cấp CI rồi gắn tag cho các test cần phần cứng thật để chúng dùng runner đó.

Đổi lại, bạn phải lo việc bảo trì. Bạn chịu trách nhiệm giữ cho máy luôn hoạt động, được cập nhật và an toàn. Dùng software renderer trên dịch vụ CI có người quản lý tốn ít công bảo trì hơn nhiều. Vì vậy, hầu hết các nhóm bắt đầu từ đó và chỉ chuyển sang phần cứng tự quản lý khi software rendering trở thành bottleneck hoặc kết quả chưa đủ sát với thực tế.

#### Kết hợp tất cả các bước

Cấu hình CI cho đồ họa đòi hỏi nhiều thao tác tỉ mỉ và phụ thuộc rất nhiều vào từng nền tảng. Thay vì liệt kê mọi tổ hợp ở đây, chúng tôi khuyên bạn tìm hiểu các workflow CI của chính Bevy trong thư mục [`.github/workflows/`](https://github.com/bevyengine/bevy/tree/main/.github/workflows) của repository Bevy. Các workflow này test ví dụ trên Linux (lavapipe + `xvfb`), Windows (WARP) và macOS (GPU thật dùng Metal), chụp ảnh màn hình rồi tải ảnh lên để so sánh trực quan. Hãy dùng chúng làm implementation tham khảo.

### Đánh giá kết quả hiển thị

Sau khi bạn có thể chụp ảnh màn hình, bạn cần quyết định xem những gì bạn đã chụp có *đúng* hay không. Đây là nơi mọi thứ trở nên thực sự khó khăn, và các lựa chọn của bạn dao động từ đơn giản đến phức tạp.

#### Smoke Testing

Phép kiểm thử đồ họa đơn giản nhất là trả lời câu hỏi **ứng dụng có chạy được mà không crash không?** Nhiều lỗi rendering biểu hiện dưới dạng panic, lỗi validation trên GPU hoặc treo ứng dụng. Một test khởi động ứng dụng, chạy vài trăm frame rồi thoát bình thường sẽ phát hiện được nhiều lỗi hồi quy hơn bạn tưởng (thậm chí không cần viết logic đánh giá kết quả!).

Thực hành này được gọi là **smoke testing**, và là thứ mà `bevy_ci_testing` với một `AppExit` event mang lại cho bạn. Đây là nơi bạn nên bắt đầu.

#### Visual Regression Testing

Bước tiếp theo là so sánh ảnh chụp màn hình với những mốc chuẩn đã biết là đúng. Hãy chụp màn hình tại một thời điểm có thể tái lập (scene cố định, số frame cố định, timestep cố định), so sánh từng pixel với ảnh tham chiếu đã lưu và đánh dấu những khác biệt vượt ngưỡng.

Cách này phát hiện được các lỗi regression trong rendering (shader bị hỏng, thiếu texture, transform sai, v.v.) mà bạn không phải viết logic đánh giá nào. Cái khó là nó đòi hỏi **deterministic rendering**, một yêu cầu khó đáp ứng hơn bạn tưởng.

Animation, particle system, physics và sự khác biệt trong tính toán floating-point giữa các hãng GPU đều tạo ra sai khác giữa các frame, khiến cách so sánh đơn giản đòi hỏi từng pixel phải khớp tuyệt đối thất bại. Để áp dụng visual regression testing trong thực tế, hãy làm như sau.

- **Cố định timestep.** Hãy dùng tùy chọn `frame_time` của `bevy_ci_testing` hoặc [`TimeUpdateStrategy::ManualDuration`](https://docs.rs/bevy/latest/bevy/time/enum.TimeUpdateStrategy.html) để các animation luôn khớp với cùng một frame.
- **Đặt random seed.** Nếu game hoặc scene của bạn có *bất kỳ* yếu tố ngẫu nhiên nào, hãy luôn dùng cùng một random seed cố định mỗi lần chạy.
- **Dùng scene tĩnh.** Hãy chụp khi mọi thứ đã ổn định, không còn animation đang chạy, không có bất thường khi tải asset và không có yếu tố ngẫu nhiên.
- **Đặt ngưỡng khác biệt.** Anti-aliasing và làm tròn số điểm thập phân khác nhau giữa các nền tảng. Cho phép một số sai lệch pixel thay vì đòi hỏi sự khớp chính xác.
- **So sánh theo từng nền tảng.** Mỗi GPU và mỗi bộ renderer phần mềm sẽ tạo ra kết quả hơi khác nhau. Đừng so sánh hình ảnh Linux với hình ảnh macOS.

Để làm việc này, Bevy dùng [Pixel Eagle](https://pixel-eagle.com), một dịch vụ bên ngoài lưu ảnh chụp màn hình theo từng commit và từng nền tảng rồi so sánh chúng với ảnh trên branch `main`. Nếu một PR làm thay đổi kết quả rendering, bot sẽ bình luận trên PR đó kèm link đến bản so sánh hình ảnh (visual diff).

Đối với dự án của chính bạn, bạn có thể sử dụng Pixel Eagle, hoặc bạn cũng có thể xây dựng một thứ đơn giản hơn bằng một thư viện so sánh hình ảnh như [`nv-flip-rs`](https://github.com/gfx-rs/nv-flip-rs).

Xét cho cùng, **visual regression testing dùng để phát hiện thay đổi ngoài dự kiến, chứ không xác minh tính đúng đắn.** Con người vẫn phải kiểm tra xem hình ảnh làm mốc (baseline) có đúng hay không. Công cụ tự động chỉ báo cho bạn biết khi có gì đó *thay đổi*. Chính bạn quyết định thay đổi đó là bug hay cải tiến.

#### Sức hấp dẫn của Computer Vision

Thứ chúng ta *thực sự* mong muốn là đặt những câu hỏi dễ hiểu cho con người như "ảnh này có ổn không?" hay "có phần giao diện nào bị che khuất không?" đến một máy biết tất cả, và nó sẽ tự động trả lời cho chúng ta. Trong thời đại hiện nay, bạn có thể nghĩ đến việc tìm đến **computer vision** – lĩnh vực học máy được thiết kế để trả lời chính xác những câu hỏi như vậy.

Tuy nhiên, thị giác máy tính hiện tại không phù hợp lắm cho nhiệm vụ này, ít nhất là đối với các đội nhỏ. Việc chỉ gọi các API công khai có ba vấn đề:

1. Chúng có chi phí biên cao: CI cần phân tích *một lượng lớn* các hình ảnh chụp màn hình cho một game sản xuất.
2. Chúng không được huấn luyện trên các nhiệm vụ này, và có thể gặp khó khăn trong việc xác định các object bạn quan tâm hoặc thích nghi với phong cách nghệ thuật của bạn.
3. Chúng có thể thay đổi dưới chân bạn, khi một phiên bản mới của mô hình được triển khai.

Tự huấn luyện model để làm việc này (có lẽ bằng cách fine-tuning) nghe có vẻ hấp dẫn, nhưng đòi hỏi rất nhiều quyết tâm. Có vô số lý do khiến cách làm này có thể thất bại. Phong cách đồ họa và các tính năng của bạn liên tục thay đổi, các kết quả false positive gây khó chịu và làm mất thời gian, còn để làm tốt thì phải đầu tư đáng kể cả về chuyên môn lẫn phần cứng, v.v.

Như thường lệ, hãy giữ cho việc kiểm tra của bạn đơn giản nhất có thể.

#### Khi nào nên chuyển sang kiểm thử logic?

Trước khi đầu tư vào cơ sở hạ tầng kiểm thử đồ họa, hãy tự hỏi: **liệu điều này có thể được kiểm thử mà không cần nhìn vào các pixel không?**

Với câu hỏi _“Thanh máu có đang ở mức 50% không?”_, kiểm tra component `Life` dễ hơn phân tích ảnh chụp màn hình. Với câu hỏi _“Nhân vật của người chơi có vung kiếm không?”_, kiểm tra bằng assertion trên state của animation tốt hơn so sánh sự khác biệt giữa các frame.

Trong game, phần mô phỏng (điều *thực sự diễn ra*) và phần hiển thị (điều đó *trông như thế nào*) vốn tách biệt một cách tự nhiên. Các kỹ thuật ở phần [Kiểm thử với ECS](04%20Kiểm%20thử%20ứng%20dụng%20Bevy.md#Kiểm%20thử%20với%20ECS) giúp kiểm thử phần mô phỏng với chi phí thấp và độ tin cậy cao. Hãy dành việc kiểm thử đồ họa cho những vấn đề thực sự liên quan đến đồ họa.

---

[← Hot Reloading Assets](03%20Hot%20Reloading%20Assets.md) · [Mục lục](../README.md) · [Phát hành dự án →](../09%20Releasing%20Projects/01%20Phát%20hành%20dự%20án.md) · [Bản gốc](https://bevy.org/learn/book/development-practices/testing/)
