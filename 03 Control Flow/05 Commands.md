---
aliases:
  - "Commands"
source: "https://bevy.org/learn/book/control-flow/commands/"
---

# Commands

Để thay đổi cấu trúc của ứng dụng, chúng ta cần quyền truy cập mutable vào `World`. Mỗi thời điểm chỉ một system có thể truy cập `World` theo cách này, vì vậy ta cần tổ chức việc truy cập. **Commands** cho phép chúng ta làm đúng điều đó. Mỗi [`Command`](https://docs.rs/bevy/latest/bevy/prelude/trait.Command.html) biểu diễn một chỉ thị về những thao tác cần thực hiện trên world. Khi chúng ta gọi một `Command`, nó được đưa vào **Command Queue**. Sau đó, toàn bộ [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html) trong hàng đợi sẽ chạy vào một thời điểm cụ thể khi ta có thể truy cập mutable vào `World` một cách an toàn.

Nhiều thao tác trong ECS *chỉ* có thể thực hiện được khi có exclusive access vào world. Chẳng hạn như sau.

- Spawn và despawn Entities

```rust
// Spawn a new Entity with a `bundle` of Components.
commands.spawn(bundle);

// Despawn the `entity` Entity.
commands.entity(entity).despawn(); 
```

- Chèn và gỡ Resources

```rust
// Add `resource` to the World.
commands.init_resource::<resource>();

// Remove `resource` from the World.
commands.remove_resource::<resource>(); 
```

- Chạy One-Shot Systems và Schedules

```rust
// Run a System matching the ID in `system_id`.
commands.run_system(system_id); 

// Run all Systems that are in the `schedule` Schedule.
commands.run_schedule(schedule);
```

- Kích hoạt Observers

```rust
// Trigger the `event` Event for all Observers watching for events of a matching type.
commands.trigger(event); 
```

Để sử dụng `Commands` trong các system của bạn, cách dễ nhất là truyền nó vào như một system parameter. Điều này đảm bảo rằng mọi system cần truy cập `Commands` đều nhận được nó và tất cả các `Commands` được gọi đều được đưa vào hàng đợi `Command`.

```rust
fn my_system(mut commands: Commands) {
    // Add a new Resource to track scores with implicit values.
    commands.insert_resource(Scoreboard{
        current_score: 0,
        high_score: 0,
    });
}
```

Ngoài nhiều `Commands` định nghĩa sẵn, Bevy còn cung cấp method [`queue`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html#method.queue) để thực hiện những thay đổi chưa được hỗ trợ sẵn. `queue` cho chúng ta quyền truy cập mutable vào `World` để sử dụng tùy ý. Cách đơn giản nhất là xây dựng các thay đổi ngay trong method này như trong ví dụ dưới đây. Bạn còn có thể tạo command *tùy chỉnh* bằng cách implement trait `Command` cho một struct do bạn tạo, hoặc thậm chí mở rộng struct `Commands` bằng các trait và method do bạn tự định nghĩa và triển khai. Chúng ta sẽ tìm hiểu kỹ hơn về khía cạnh này trong mục [Commands tùy chỉnh](05%20Commands.md#Commands%20tùy%20chỉnh) ở phần dưới của trang.

```rust
// A custom Resource
#[derive(Resource, Default)]
struct Counter(u64);

fn add_twenty_five_to_counter_system(mut commands: Commands) {
    // A custom Command that accesses the Counter resource and adds a number to it.
    commands.queue(|world: &mut World| {
        let mut counter = world.get_resource_or_insert_with(Counter::default);
        counter.0 += 25;
    });
}
```

## Khi nào Commands có hiệu lực?

`Commands` cho phép người dùng đưa các thay đổi vào queue ngay trong system rồi hoãn thực hiện đến lúc sau, để không làm gián đoạn việc chạy song song các system cũng như cách truy cập `Components` theo hướng data-oriented. Cụ thể, theo mặc định, `Commands` được áp dụng mỗi khi một [`Schedule`](https://docs.rs/bevy/latest/bevy/prelude/struct.Schedule.html) hoàn tất. Thông thường, điều này diễn ra nhiều lần trong và sau mỗi frame. Vì vậy, các system luôn thấy được tác động của `Commands` mà các system ở schedule khác đã đưa vào queue.

```rust
// An Event we want to trigger.
#[derive(Event)]
struct UpdateEvent;

// Add our Systems to their Schedules.
app.add_systems(Startup, insert_observer_system);
app.add_systems(Update, update_system);

// This System will run in the `Startup` schedule.
fn insert_observer_system(mut commands: Commands) {
    commands.add_observer(|update: On<UpdateEvent>| {
        println!("This runs every Update!");
    });
}

// Meanwhile this System runs in the `Update` schedule.
fn update_system(mut commands: Commands) {
    commands.trigger(UpdateEvent);
}
```

Trong ví dụ trên, chúng ta có hai system: `insert_observer_system` chạy trong schedule `Startup`, và `update_system` chạy trong schedule `Update`. Vì schedule `Startup` chỉ chạy một lần, chỉ command `add_observer()` mới được thực thi khi app của chúng ta được khởi động. Tuy nhiên, mỗi lần schedule `Update` chạy, một command `trigger()` sẽ được xếp hàng, có nghĩa là command `trigger()` sẽ được thực thi mỗi lần schedule `Update` hoàn thành.

Ở trên, chúng ta đã đề cập rằng theo mặc định, `Commands` được áp dụng vào *cuối* một `Schedule`. Điều này đúng, nhưng điều thực sự diễn ra là tất cả `Commands` ta đưa vào hàng đợi đều được chuyển vào một `System` đặc biệt gọi là [`ApplyDeferred`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.ApplyDeferred.html). System này chạy ở cuối mỗi `Schedule` có system dùng `Commands` làm `SystemParameter`. Vì `ApplyDeferred` chạy sau tất cả system trong một schedule nhất định, các system trong những schedule khác có thể thấy mọi thay đổi mà system `ApplyDeferred` đã thực hiện.

Ngoài ra, nếu một system truy cập `Commands` được xếp chạy trước một system khác cũng truy cập `Commands` trong cùng `Schedule`, system thứ hai sẽ luôn thấy tác động của `Commands` đã chạy trong system thứ nhất. Bevy bảo đảm điều này bằng cách chèn linh hoạt các điểm đồng bộ, tại đó tất cả `Commands` được áp dụng. Mỗi system có thể giữ một bản `Commands` riêng trong state cục bộ của mình. Khi áp dụng `Commands`, các hàng đợi này được xử lý theo đúng thứ tự các system đã chạy. Trong từng system, `Commands` được áp dụng theo thứ tự vào trước, ra trước.

```rust
// Add our Systems in the same Schedule, but placed in a specific order.
app.add_systems(
    Update, (
        add_the_component, 
        remove_the_component.after(add_the_component)
        // `after` specifies that the `remove_the_component` system 
        // will only run after `add_the_component` has completed.
    )
);

// This System will add the TargetComponent to the `player` Entity.
fn add_the_component(mut commands: Commands, mut player: Single<Entity, Without<TargetComponent>>) {
    commands.entity(player).insert_if_new((TargetComponent));
    println!("TargetComponent added!");
}

// This System will remove the TargetComponent from the `player` Entity.
fn remove_the_component(mut commands: Commands, mut player: Single<Entity, With<TargetComponent>) {
    commands.entity(player).remove((TargetComponent));
    println!("TargetComponent removed!");
}

```

## Entity Commands

Ngoài việc thực hiện các thay đổi lên `World`, `Commands` còn được sử dụng để thực hiện các thay đổi cấu trúc lên `Entities`. Khi áp dụng các thay đổi lên một Entity duy nhất, type [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html) sẽ được chuyển đổi thành [`EntityCommands`](https://docs.rs/bevy/latest/bevy/prelude/struct.EntityCommands.html) thông qua [`Commands::entity`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html#method.entity). Trong khi `Command` trait có thể gây ra các tác động tùy ý lên `World`, thì [`EntityCommand`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityCommand.html) trait được thiết kế để sửa đổi một Entity duy nhất.

```rust
// Marker Component for a Player.
#[derive(Component)]
struct Player;

// Health Component for a Player.
#[derive(Component)]
struct Health(pub usize);

// Create a new Entity with the Player Component and save the Entity to the variable `player`.
let player = commands.spawn((Player));

// This accesses the EntityCommands for the Entity in `player`.
let player_commands = commands.entity(player);

// This adds a Health Component to the `player` Entity if it doesn't already exist.
player_commands.insert_if_new((Health(10)));
```

Giống như `Commands`, `EntityCommands` không được thực thi ngay lập tức. Điều này có nghĩa là có thể xảy ra trường hợp `Entity` mà bạn muốn sửa đã bị despawn trước khi `EntityCommand` có thể được thực thi. Tất cả các `EntityCommands` sẽ kiểm tra xem `Entity` có tồn tại khi `EntityCommand` được thực thi và sẽ trả về lỗi nếu nó không tồn tại.

## Parallel Commands

Ở trên, chúng ta đã nói tại mỗi thời điểm chỉ một system được quyền truy cập mutable vào `World`. Điều đó vẫn đúng, nhưng chúng ta vẫn có thể truy cập và thực hiện *nhiều* thay đổi cùng lúc. Miễn là các thay đổi không phụ thuộc lẫn nhau, ta có thể dùng [`ParallelCommands`](https://docs.rs/bevy/latest/bevy/prelude/struct.ParallelCommands.html) để làm việc này. Một ví dụ rất hay là khi làm việc với `Queries`. Cụ thể, ta có thể kết hợp [`Query::par_iter_mut`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Query.html#method.par_iter_mut) với `ParallelCommands` và method [`command_scope`](https://docs.rs/bevy/latest/bevy/prelude/struct.ParallelCommands.html#method.command_scope) của nó để thay đổi cấu trúc của từng `Entity` trong một `Query` nhất định.

```rust
// A marker Component that indicates an Entity is going very fast.
#[derive(Component)]
struct SuperSpeed;

// This System runs across multiple threads, and ensures that each Query entry is only iterated over once.
fn parallel_command_system(
    mut query: Query<(Entity, &Velocity)>,
    par_commands: ParallelCommands
) {
    query.par_iter_mut().for_each(|(entity, velocity)| {
        if velocity.magnitude() > 10.0 {
            par_commands.command_scope(|mut commands| {
                // command_scope gives us access to a unique Commands instance
                // for each parallel operation. 
                commands.entity(entity).insert_if_new((SuperSpeed));
            });
        }
    });
}
```

<a name="Commands tùy chỉnh"></a>

## Commands tùy chỉnh

Đến đây, có lẽ bạn đã thấy `Commands` chỉ là một chuỗi thay đổi được đưa vào queue để tác động đến một phần nào đó của `World`. Bevy cung cấp nhiều method của `Commands` mà bạn có thể dùng ngay, nhưng bạn cũng có thể tự xây dựng **Custom Commands** của mình (thậm chí còn khá đơn giản!). Nhờ tính linh hoạt, command tùy chỉnh là công cụ mạnh mẽ để triển khai các thao tác đặc thù của từng game. Dù có thể không nhanh hay dễ theo dõi bằng cách dùng [`Events` và `Observers`](08%20Events.md), khả năng tùy biến theo ý muốn rất hữu ích khi bạn cần nhanh chóng điều chỉnh logic game và thực hiện các thao tác một cách nguyên tử (atomic).

Viết command tùy chỉnh khá đơn giản. Bạn tạo một struct và implement `Command` cho struct đó. Nếu muốn truyền dữ liệu vào, hãy thêm các field vào struct. Để gửi một command tùy chỉnh, bạn chỉ cần gọi `commands.queue(CustomCommandStruct { my_data })`.

```rust
// A custom Resource
#[derive(Resource, Default)]
struct Counter(u64);

// Our custom Command
struct AddToCounter(u64);

// Implement the Command trait onto AddToCounter.
impl Command for AddToCounter {
    // `apply()` is a required method when implementing the Command trait. 
    fn apply(self, world: &mut World) {
        let mut counter = world.get_resource_or_insert_with(Counter::default);
        counter.0 += self.0;
    }
}

fn some_system(mut commands: Commands) {
    // Use our custom Command to add a number to the Counter Resource.
    commands.queue(AddToCounter(42));
}
```

Ở đầu trang, ta đã dùng method `queue` để thực hiện một số thay đổi trên `World`. Trong ví dụ trên, ta đã phát triển chính ý tưởng đó thành một command tùy chỉnh hoàn chỉnh. Tạo command tùy chỉnh có thể giúp bạn viết ít boilerplate code hơn, nhất là khi bạn biết mình phải lặp lại đoạn code ấy ở nhiều nơi.

Bạn có thể làm mẫu này còn thân thiện hơn bằng cách viết một extension trait cho type `Commands`, cho phép bạn gọi các method mới miễn là extension trait đó được nhập. Gọi `commands.custom_command(my_data)` ngắn gọn hơn và hòa hợp tốt hơn với tự động hoàn thành, tuy nhiên cách tiếp cận này không mang lại lợi ích chức năng hay chi phí; nó chỉ đơn thuần là vấn đề về phong cách. Những chiến lược tương tự cũng có thể được áp dụng cho `EntityCommand` trait và `EntityCommands` struct.

```rust
// A custom Resource
#[derive(Resource, Default)]
struct Counter(u64);

// A custom Trait to add a value to the Counter Resource.
pub trait CounterAdd {
    fn add_to_counter(&mut self, value: u64);
}

// Implement our custom Trait on Commands.
impl CounterAdd for Commands {
    fn add_to_counter(&mut self, value: u64) {
        self.queue(|world: &mut World| {
            let resource = world.get_resource_mut::<Counter>().unwrap();
            resource.0 += value;
        })
    }
}

fn some_system(mut commands: Commands) {
    // Use the implementation of ResourceAdd to add a number to the Counter Resource.
    commands.add_to_counter(42);
}
```

---

[← States](04%20States.md) · [Mục lục](../README.md) · [Xử lý lỗi →](06%20Xử%20lý%20lỗi.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/commands/)
