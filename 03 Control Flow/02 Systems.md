---
aliases:
  - "Systems"
source: "https://bevy.org/learn/book/control-flow/systems/"
---

# Systems

**Systems** là cách chủ yếu để các ứng dụng Bevy tương tác với [`World`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html). Khi cần thực thi logic theo lịch định kỳ, [`System`](https://docs.rs/bevy/latest/bevy/ecs/prelude/trait.System.html) thường là công cụ phù hợp nhất. Là trụ cột thứ ba của mô hình ECS, system cho phép chúng ta thao tác hiệu quả trên số lượng lớn entity tương tự nhau. Khi chúng ta tạo các entity có những component tương tự nhau, các component này được đặt cạnh nhau trong bộ nhớ. Nhờ vậy, chúng ta có được [cache locality](https://en.wikipedia.org/wiki/Locality_of_reference) tốt khi xử lý chúng theo lô.

Trong Bevy, bất kỳ function Rust nào mà mọi argument đều implement trait [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) đều là một `System`. Một số parameter bạn sẽ thường gặp và sử dụng trong Bevy gồm [`Query`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Query.html), [`Res`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.Res.html), [`ResMut`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.ResMut.html), [`MessageReader`](https://docs.rs/bevy/latest/bevy/ecs/message/struct.MessageReader.html), [`MessageWriter`](https://docs.rs/bevy/latest/bevy/ecs/message/struct.MessageWriter.html), [`Local`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Local.html) và [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html). Sách có chương riêng cho từng parameter này, nhưng ngay ở đây ta sẽ dùng chúng để giải thích những khái niệm liên quan trực tiếp đến system.

```rust
// A simple system accessing a Commands parameter, a Query parameter,
// and a mutable Resource (ResMut) parameter.
fn register_players_system(
    // Our System's System Parameters.
    mut commands: Commands,
    player_query: Query<Entity, With<ActivePlayerMarker>>,
    mut player_resource: ResMut<PlayerListResource>
) {
    // Using our parameters in a System.
    for player_entity in player_query.iter() {
        // Insert a InGameMarker component into the Entity returned by the Query.
        commands.entity(player_entity).insert(InGameMarker);
        // Add the Entity to our Resource.
        player_resource.player_list.push(player_entity);
    }
}

// A simple Component to mark a newly added active Player.
#[derive(Component)]
struct ActivePlayerMarker;

// A simple Component to mark a Player as being in game.
#[derive(Component)]
struct InGameMarker;

// A simple Resource to track a list of players in the current game.
#[derive(Resource)]
struct PlayerListResource {
    pub player_list: Vec<Entity>,
}
```

Nếu chúng ta có nhiều parameter mà muốn truy cập lặp lại cùng nhau, chúng ta có thể làm cho việc này thân thiện hơn: chúng ta có thể tạo một system parameter tùy chỉnh bằng cách derive trait [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) cho một struct tùy chỉnh. Miễn là mọi field trên struct tùy chỉnh của chúng ta đều là một system parameter, chúng ta có thể truy cập struct tùy chỉnh này như một system parameter duy nhất.

```rust
// Create a custom system parameter accessing a ResMut resource and a Query.
#[derive(SystemParam)]
pub struct PlayerSystemParameter{
    commands: Commands<'w, 's>,
    player_query: Query<'w, 's, Entity, With<ActivePlayerMarker>>,
    list_of_players: ResMut<'w, PlayerListResource>,
}

// Use our custom system parameter to replicate the same functionality
// as the system in the previous example.
fn register_players_system(mut player_parameter: PlayerSystemParameter) {
    for player_entity in player_parameter.player_query.iter() {
        player_parameter.commands.entity(player_entity).insert(InGameMarker);
        
        player_parameter.list_of_players.player_list.push(player_entity);
    }
}
```

Tuy nhiên, có một số lưu ý và hạn chế bổ sung đi kèm với `SystemParam` trait, nhưng những điều này nằm ngoài phạm vi của phần này. Nếu bạn quan tâm, bạn có thể xem trang [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) để biết thêm chi tiết.

## Truy cập dữ liệu trong Systems

Một lợi ích lớn của cơ chế system trong Bevy là nó có thể dễ dàng và hiệu quả chia nhỏ quyền borrow đối với một `World` (["splits the borrow"](https://doc.rust-lang.org/nomicon/borrow-splitting.html)). Khi system chạy, dữ liệu mà nó yêu cầu tự động được lấy từ `World`. Các system khác sẽ bị ngăn truy cập dữ liệu này nếu việc truy cập đó vi phạm quy tắc của borrow checker. Nguyên tắc cốt lõi của Rust vẫn được áp dụng. Quyền truy cập dữ liệu trong `World` có thể là mutable *hoặc* shared, nhưng không bao giờ là cả hai cùng lúc.

Ta có thể thấy cơ chế này hoạt động khi dùng nhiều system. Nếu hai system truy cập những phần dữ liệu không giao nhau trong world, chúng có thể chạy đồng thời. Trong ví dụ dưới đây, cả hai system đều có thể chạy song song vì chúng không truy cập cùng một dữ liệu.

```rust
// This System accesses two Queries, one for the Player Entity, 
// and one for the Enemy Entity.
fn player_and_enemy_access(
    player_query: Single<&Transform, With<Player>>,
    enemy_query: Single<&Transform, With<Enemy>>
) {
    println!("Player Location: {:?}", player_query.translation);
    println!("Enemy Location: {:?}", enemy_query.translation);
}

// While this System accesses a Resource.
fn access_resource(custom_resource: Res<CustomResource>) {
    println!("Custom Resource Value: {:?}", custom_resource.value);
}
```

Các system có thể chạy song song miễn là không có system nào truy cập ở chế độ *mutable* vào cùng dữ liệu component mà system kia đang truy cập. Cả hai system trong ví dụ dưới đây đều truy cập cùng dữ liệu, nhưng cả hai đều không thay đổi dữ liệu đó. Chúng có thể chạy song song.

```rust
// This System immutably accesses the Transform component. 
fn print_player_and_enemy_locations(
    player_query: Single<&Transform, With<Player>>,
    enemy_query: Single<&Transform, With<Enemy>>
) {
    println!("Player Location: {:?}", player_query.translation);
    println!("Enemy Location: {:?}", enemy_query.translation);
}

// Even though `Stats` is mutably accessed in this system, `Transform` isn't.
// This means `damage_player` can run alongside `print_player_and_enemy_locations`.
fn damage_player(
    mut player_query: Single<(&Transform, &mut Stats), With<Player>>,
    enemy_query: Single<&Transform, With<Enemy>>,
) {
    let (player_transform, player_stats) = player_query.deref_mut();

    let distance_to_player = enemy_query
        .translation
        .distance(player_transform.translation);

    if distance_to_player < DAMAGE_RADIUS {
        player_stats.health -= 1
    }
}
```

Dù chúng ta vừa nói về nhiều system, ngay cả một system riêng lẻ cũng phải tuân theo borrow checker khi truy cập dữ liệu. Chẳng hạn, bạn không thể đồng thời truy cập dữ liệu `Component` ở cả chế độ mutable lẫn immutable nếu không áp dụng một số cách xử lý đặc biệt (bạn có thể đọc thêm trong [phần Queries trong sách](../02%20Storing%20Data/05%20Queries.md)). Nguyên tắc này cũng áp dụng khi truy cập resource.

```rust
// This system would not compile because it accesses the 
// Transform component data both mutably and immutably.
fn player_and_enemy_access(
    player_query: Single<&Transform, With<Player>>,
    enemy_query: Single<&mut Transform, With<Enemy>>
) {
    ...
}

// This system would not compile because it accesses the same resource 
// data both mutably and immutably.
fn access_resource(
    custom_resource: Res<CustomResource>,
    mut mut_custom_resource: ResMut<CustomResource>
) {
    ...
}
```

Ngoài dữ liệu lấy từ `World`, mỗi system còn có state riêng được lưu trong cache. System state này được dùng để tối ưu hiệu năng (chẳng hạn cho query), nhưng bạn cũng có thể dùng nó để theo dõi state nội bộ của riêng system hoặc làm vùng nhớ tạm. Xem thêm ở phần [local system state](../02%20Storing%20Data/08%20Lưu%20trữ%20dữ%20liệu%20cục%20bộ%20của%20System.md).

<a name="Chạy Systems trong Schedules"></a>

## Chạy Systems trong Schedules

Các system thường chạy nhiều lần trong suốt vòng đời của ứng dụng. Khi đưa các system vào một [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html), chúng ta có thể kiểm soát thời điểm và thứ tự chạy của chúng. Cách đơn giản nhất là dùng method [`App::add_systems`](https://docs.rs/bevy/latest/bevy/app/struct.App.html#method.add_systems). Method này cho phép chúng ta chỉ định `System` cần chèn vào một `Schedule` cụ thể đang chạy trong ứng dụng.

```rust
fn main() {
    App::new()
        .add_systems(Update, my_system);
}
```

Trong ví dụ trên, ta chạy system `my_system` trong schedule [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html). `Update` là một trong những schedule *tiêu chuẩn* do Bevy cung cấp, nhưng bạn còn rất nhiều lựa chọn khác. Mỗi schedule tiêu chuẩn ứng với một thời điểm khác nhau trong một frame, cho phép bạn bố trí system tùy theo state của frame tại thời điểm đó. Bạn có thể đọc thêm trong [mục Schedules](../04%20The%20Game%20Loop/03%20Schedules.md). Còn bây giờ, bạn chỉ cần biết vài điều sau đây.

- Theo mặc định, các system nằm trong cùng một schedule sẽ chạy song song.
- Các system nằm trong cùng một schedule cũng có thể được sắp xếp rõ ràng để chạy theo thứ tự tương đối với nhau.
- Mỗi schedule tiêu chuẩn đều được đánh giá *một lần mỗi frame*.
- Chúng ta cũng có các schedule [`Fixed`](https://docs.rs/bevy/latest/bevy/prelude/struct.Fixed.html) chạy ở khoảng thời gian đều đặn.

## One-Shot Systems

Bạn cũng có thể chạy system theo yêu cầu bằng pattern “one-shot”. Đây là công cụ cực kỳ linh hoạt, cho phép bạn dễ dàng thực thi bất kỳ logic nào trên world vào bất cứ lúc nào bạn muốn. One-shot system đặc biệt hữu ích khi viết test, xử lý callback trong UI hoặc tạo các event theo kịch bản.

Ta có hai cách chạy one-shot system.

- Đăng ký và gọi [`SystemId`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.SystemId.html) của một system.
- T truy cập một System theo tên, lưu nó trong một [`CachedSystemId`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.CachedSystemId.html).

Cả hai cách đều liên quan đến việc truy cập *state* của một system cụ thể. Khi làm việc với các system one-shot, các entity được spawn để lưu trữ thông tin này. Các [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) identifier cho mỗi system được lưu trong một `SystemId` (hoặc `CachedSystemId`).

Nếu chúng ta muốn xử lý `SystemId` một cách thủ công, chúng ta phải đăng ký nó một cách thủ công trong app của chúng ta bằng cách sử dụng [`World::register_system`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html#method.register_system). Sau khi system được đăng ký, chúng ta có thể sử dụng [`World::run_system`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html#method.run_system) và truyền giá trị `SystemId` để chạy system tại một điểm cho trước.

```rust
// This System will register and then run two One-shot Systems.
fn register_one_shot_systems(world: &mut World) {
    // Register two One-shot Systems.
    let some_system_id = world.register_system(one_shot_system);
    let another_system_id = world.register_system(one_shot_system_with_input);
    
    // Run the first One-shot System. 
    world.run_system(some_system_id);
    // Run the second One-shot System.
    world.run_system_with(another_system_id, 5);
}

// System that runs on command.
fn one_shot_system() {
    println!("This is a one-shot system that is run on demand.");
}

// System that runs on command and takes a usize input.
fn one_shot_system_with_input(In(input): In<usize>) {
    println!("This is a one-shot system run on demand with input: {}", input);
}
```

Ngoài ra, nếu chúng ta không muốn xử lý `SystemId` một cách thủ công, chúng ta có thể sử dụng [`World::run_system_cached`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html#method.run_system_cached). Điều này sẽ tự động lưu cache system và lấy `SystemId` của nó dựa trên [`TypeId`](https://doc.rust-lang.org/nightly/core/any/struct.TypeId.html) của nó. Tuy nhiên, cách tiếp cận này có thể khó để trừu tượng hóa và giới hạn bạn chỉ có một bản sao của mỗi system. Mọi state bên trong (như [locals](../02%20Storing%20Data/08%20Lưu%20trữ%20dữ%20liệu%20cục%20bộ%20của%20System.md) hoặc thông tin [change detection](07%20Change%20Detection.md)) sẽ được chia sẻ.

```rust
fn run_one_shot_systems(world: &mut World) {
    // This will print a `local_value: 1` since this is the first time
    // the system is run.
    world.run_system_cached(one_shot_system);
    // This will print a `local_value: 2` since this is the second time 
    // the system is run, and `local_value` is cached from the first run 
    // of the system.
    world.run_system_cached(one_shot_system);
}

fn one_shot_system(mut local_value: Local<usize>) {
    *local_value += 1;
    println!("local_value: {}", local_value);
}
```

Lưu ý rằng các system này có thể chạy *không* thành công. Các method `World::run_system`, `World::run_system_with` và `World::run_system_cached` (cùng với những method khác dùng để chạy system) đều trả về một `Result`. Tuy nhiên, nếu không lấy giá trị trả về, bạn có thể không nhận ra là đã có lỗi. Chẳng hạn, nếu bạn thử chạy system bằng một ID chưa đăng ký, bạn sẽ nhận được `Result` chứa enum [`RegisteredSystemError`](https://docs.rs/bevy/latest/bevy/ecs/system/enum.RegisteredSystemError.html) với variant `SystemIdNotRegistered`.

```rust
// Use a SystemId for a system that hasn't been registered.
let result = world.run_system(999);
// Attempting to use the Result of the above will result 
// in a RegisteredSystemError.
assert_eq!(result.unwrap_err(), RegisteredSystemError::SystemIdNotRegistered(999))
```

Để tiện sử dụng, [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html) có một bộ method tương đương cho phép bạn đưa system vào queue từ bên trong system khác. Việc này có thể dẫn đến đệ quy, nên hãy sử dụng khả năng này một cách thận trọng!

```rust
// This is the same as World::register_system, but is queued to run 
// instead of executing immediately.
commands.register_system(some_system);

// This is the same as World::run_system, but is queued to run 
// instead of executing immediately.
commands.run_system(SystemId);

// This is the same as World::run_system_with, but is queued to
// run instead of executing immediately.
commands.run_system_with(SystemId, SystemInput);
```

Lưu ý rằng bạn cũng có thể chạy cả một [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html) theo yêu cầu theo cách tương tự. Điều này đặc biệt hữu ích khi cần chạy các khối logic phức tạp để phản ứng với những trigger cụ thể hoặc chạy với tần suất khác “mỗi frame một lần”.

```rust
// A custom Schedule that we would run Systems in. 
#[derive(ScheduleLabel, Hash, Debug, PartialEq, Eq, Clone, Copy)]
struct FooSchedule;

// Queue all of the Systems within FooSchedule to run.
commands.run_schedule(FooSchedule);
```

<a name="Exclusive Systems"></a>

## Exclusive Systems

Từ đầu đến giờ, ta đã dùng các system parameter khác nhau để truy cập an toàn những phần dữ liệu không giao nhau trong `World`. Vậy làm cách nào để truy cập an toàn chính `World`? Để thay đổi `World` một cách an toàn, ta phải dùng **exclusive system**.

Exclusive Systems

- *Có thể* truy cập bất cứ dữ liệu nào trong world.
- *Không thể* chạy song song với bất kỳ system nào khác.
- *Không dùng* [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html), kể cả khi spawn hay despawn entity hoặc khi thêm hay gỡ component.
- Chúng ta tạo ra chúng bằng cách sử dụng `&mut World` làm system parameter đầu tiên.

```rust
// This system exclusively accesses `World` in a mutable way.
fn exclusive_system(world: &mut World) {
    // This registers a System.
    world.register_system(my_system);
    // This removes all entities from the World.
    world.clear_entities();
    // This adds a custom schedule to be run in the World.
    world.add_schedule(MySchedule);
}

// A system we want to register.
fn my_system(mut commands: Commands) {...}

// A custom schedule to use.
#[derive(ScheduleLabel)]
struct MySchedule;
```

Exclusive system rất hữu ích cho những thao tác đòi hỏi thay đổi lớn hoặc đặc thù đối với `World`. Một ví dụ là spawn nhiều entity cùng lúc, vì bạn không phải chịu thêm chi phí *đưa các thay đổi vào hàng đợi* như khi dùng `Commands`. Exclusive system cũng đặc biệt hữu ích cho logic game hoặc control flow phức tạp khác thường. Bạn có thể dùng chúng để chạy ngay schedule và one-shot system (kể cả các exclusive system khác).

Tuy vậy, việc sắp lịch chạy exclusive system khó hơn vì nó ngăn mọi system khác chạy cùng lúc và vì thứ tự chạy của nó so với mọi system khác trong cùng schedule đều không rõ ràng. Hãy nhớ rằng theo mặc định, mọi system trong cùng một `Schedule` đều chạy song song, trừ khi bạn chỉ định rõ thứ tự.

## Input và output của System

System có thể nhận input và tạo output thông qua các generic [`In`](https://docs.rs/bevy/latest/bevy/prelude/trait.System.html#associatedtype.In) và [`Out`](https://docs.rs/bevy/latest/bevy/prelude/trait.System.html#associatedtype.Out) trên các system trait như [`System`](https://docs.rs/bevy/latest/bevy/ecs/prelude/trait.System.html). Cách dễ nhất để hiểu ứng dụng của cơ chế này là xem xét trường hợp one-shot system.

```rust
fn call_system(world: &mut World) {
    // Call the one-shot system with an input value of 42.
    let system_value: Result<usize, _> = world.run_system_once_with(one_shot_system_with_input, 42);
    // After going through the one-shot system, system_value will equal `Ok<44>`.
    println!("System value: {}", system_value);
}

fn one_shot_system_with_input(In(input): In<usize>) -> usize {
    // `input` is passed into the system as an `In` usize value.
    // Because this function returns a usize value, our `Out` value 
    // is inferred to be a usize.
    input + 2
}
```

Ta có thể gọi [`World::run_system_once_with`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html#method.run_system_once_with) như bình thường, chỉ khác là ta truyền vào một giá trị input và nhận về một giá trị output được bọc trong `Result`. Hãy nhớ rằng one-shot system có thể thất bại nếu các điều kiện của system parameter không được đáp ứng. Type của output luôn được suy luận tự động, nhưng khi dùng system input, parameter đầu tiên phải là [`In<T>`](https://docs.rs/bevy/latest/bevy/prelude/struct.In.html), trong đó `T` là bất kỳ type nào của input mà bạn muốn truyền vào.

### System Piping

Các input và output của system cũng có thể được sử dụng trong các system được schedule thông qua **system piping**. System piping sử dụng method [`IntoSystem::pipe`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoSystem.html#method.pipe) để lấy output của một system và cung cấp nó cho một system thứ hai.

```rust
fn main() {
    App::new()
        // Pipe the value that first_system returns into second_system.
        .add_systems(Update, first_system.pipe(second_system))
        .run();
}

// This system reads from a Resource and returns a usize value.
fn first_system(res: Res<Resource>) -> usize {
    res.value.clone()
}

// This system takes in a usize value.
fn second_system(In(input): In<usize>) {
    input * 2;
    println!("{}", input);
}
```

Để dùng method `IntoSystem::pipe`, parameter đầu tiên của system thứ hai phải có type `In<T>`. Dưới góc nhìn của scheduler, cả hai system được coi là một system duy nhất. Bạn có thể lặp lại thao tác này bao nhiêu lần tùy ý, nhưng cơ chế này không hỗ trợ phân nhánh.

Piping system chủ yếu hữu ích để tổ hợp các mảnh logic theo cách module và có thể tái sử dụng. Output của system cũng được sử dụng khi trả về lỗi từ các system, như được giải thích trong phần [Xử lý lỗi](06%20Xử%20lý%20lỗi.md) của chương này.

---

[← Control Flow](01%20Control%20Flow.md) · [Mục lục](../README.md) · [Bỏ qua một số System →](03%20Bỏ%20qua%20một%20số%20System.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/systems/)
