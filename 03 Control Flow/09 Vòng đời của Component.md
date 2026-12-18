---
aliases:
  - "Component Lifecycles"
source: "https://bevy.org/learn/book/control-flow/lifecycle-events/"
---

# Vòng đời của Component

Trong chương trước, ta đã tìm hiểu về `Events` và cách chúng cho phép chạy code trong `World` hoặc trên một `Entity` cụ thể khi thỏa mãn điều kiện kích hoạt. Ta có thể mở rộng ý tưởng này bằng cách dùng **Lifecycle Events** để chạy code khi có thay đổi đối với một `Component` của một `Entity`. Lifecycle event vẫn là `Events`, cụ thể hơn là `EntityEvents`. Điều này có nghĩa là chúng có một `event_target` xác định `Entity` đích.

Trong Bevy, chúng ta hiện có năm lifecycle event khác nhau: `Add`, `Insert`, `Discard`, `Remove`, và `Despawn`. Chúng ta có thể chia chúng thành hai nhóm: các lifecycle event được kích hoạt khi một `Component` được *thêm* vào một `Entity`, và các lifecycle event được kích hoạt khi một `Component` được *loại bỏ* khỏi một `Entity`.

Khi thêm một `Component`:

- [`Add`](https://docs.rs/bevy/latest/bevy/prelude/struct.Add.html) được kích hoạt khi thêm một component vào `Entity` *vốn chưa có component đó*.
- [`Insert`](https://docs.rs/bevy/latest/bevy/prelude/struct.Insert.html) được kích hoạt khi thêm một component vào `Entity`, *bất kể entity đã có component đó hay chưa*.

Khi xóa hoặc thay đổi một `Component`:

- [`Discard`](https://docs.rs/bevy/latest/bevy/prelude/struct.Discard.html) được kích hoạt khi gỡ một component khỏi `Entity`, *bất kể có thay thế nó bằng một giá trị mới hay không*.
- [`Remove`](https://docs.rs/bevy/latest/bevy/prelude/struct.Remove.html) được kích hoạt khi một component bị xóa khỏi một `Entity` *và không được thay thế*. (Điều này cũng xảy ra trước khi component thực sự bị xóa.)
- [`Despawn`](https://docs.rs/bevy/latest/bevy/prelude/struct.Despawn.html) được kích hoạt cho *mỗi* component trên một `Entity` khi `Entity` đó được *despawn*.

Một điểm quan trọng khác cần biết là các lifecycle event được xét theo thứ tự. Khi cả `Add` và `Insert` cùng xảy ra, các hook `Add` được xét trước các hook `Insert`. Các hook `Discard` được xét trước các hook `Remove` và các hook `Despawn` được xét sau cùng.

## Component Hooks

Cách phổ biến nhất để tương tác với các lifecycle event là thông qua [`ComponentHooks`](https://docs.rs/bevy/latest/bevy/ecs/lifecycle/struct.ComponentHooks.html). Chúng ta có một vài cách để sử dụng `ComponentHooks`, cách đầu tiên là thông qua method [`World::register_component_hooks`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html#method.register_component_hooks).

```rust
// Create a ComponentHook with the `World` method:
#[derive(Component)]
pub struct MyComponent;

// This method adds the ComponentHook to `MyComponent`, and will
// run its code whenever `MyComponent` is added to an Entity.
world.register_component_hooks::<MyComponent>().on_add(|add| {
    println!("MyComponent added to {}", add.entity);
});
```

Method này cho phép chúng ta bật `ComponentHook` bên trong system vào bất kỳ lúc nào. Cách này đặc biệt hữu ích nếu ta chỉ cần thêm `ComponentHook` vào một `Component` sau một thời điểm nhất định hoặc khi thỏa mãn những điều kiện cụ thể. Tuy nhiên, nếu biết rằng cứ mỗi lần `Component` thay đổi là ta muốn chạy `ComponentHook`, ta có thể dùng attribute `component` như sau.

```rust
// Create a ComponentHook with an attribute:
#[derive(Component)]
#[component(on_add = hook_function)] // Attribute that enables the ComponentHook.
pub struct MyComponent;

// Function that will run when `MyComponent` is added to an Entity.
fn hook_function(world: DeferredWorld, component_hook: HookContext) {
    println!("MyComponent added to {}", component_hook.entity);
}
```

Bằng cách dùng attribute `component` trên `MyComponent` khi derive và chỉ định function cần chạy khi `MyComponent` thay đổi, ta có thể đảm bảo lifecycle event của mình chạy mỗi khi có thêm `MyComponent`. Nếu muốn tránh lặp lại những đoạn code tương tự nhau, ta có thể kết hợp attribute với closure như sau.

```rust
// Multiple ComponentHooks with a closure:
#[derive(Component)]
#[component(on_add = hook_closure("add"))]
#[component(on_remove = hook_closure("remove"))]
pub struct MyComponent;

// One function is provided for both `on_add` and `on_remove` to use with the value they both provide.
fn hook_closure(action: &'static str) -> impl Fn(DeferredWorld, HookContext) {
    move |_world, ctx| {
        // Prints out the string slice passed in to the closure along 
        // with the Entity that the ComponentHook is triggered on.
        println!("{action} on {}", ctx.entity);
    }
}
```

Cuối cùng, chúng ta cũng có thể bỏ qua đường dẫn function `ComponentHook` nếu nó khớp với event lifecycle:

```rust
// Elide the `on_remove` lifecycle event for `MyComponent`.
#[derive(Component)]
#[component(on_remove)] // Note there is no function path given.
pub struct MyComponent;

impl MyComponent {
    // Instead of a separate function, we implement an `on_remove` method to run our 
    // code in response to `MyComponent` being removed.
    fn on_remove(world: DeferredWorld, context: HookContext) {
        println!("MyComponent was removed from {}", context.entity);
    }
}
```

## Lifecycle Observers

Chúng ta cũng có thể dùng `Observers` thông thường để phản hồi các lifecycle event. Như đã đề cập ở trên, lifecycle event là `EntityEvents`, nên chúng mang theo một `event_target` để xác định `Entity` đích. Tuy nhiên, ta không cần chỉ định đích như với `EntityEvents` thông thường. Thay vào đó, khi đưa `Component` cần theo dõi vào `Trigger`, ta yêu cầu `Observer` chạy mỗi khi `Component` này thay đổi trên bất kỳ `Entity` nào. Khi đó, trường `event_target` của `EntityEvent` nhận giá trị là `Entity` có `Component` đang thay đổi.

```rust
#[derive(Component)]
pub struct MyComponent;

// This observer will trigger whenever `MyComponent` is added to any Entity. 
world.add_observer(|add: On<Add<MyComponent>>| {
    println!("MyComponent added to {}", add.entity);
});
```

### So sánh Observers và ComponentHooks

Dù có thể tương tác với lifecycle event qua `Observers`, cách này không phải lúc nào cũng thuận tiện nhất. Vì lifecycle event chỉ liên quan đến `Components`, dùng `ComponentHooks` thường trực quan hơn.

Hãy xem xét trường hợp sử dụng sau. Chúng ta muốn tạo một `Entity` có component `PlayerName` và in giá trị bên trong `PlayerName` ra console khi nó được tạo. Sử dụng `Observers`, chúng ta sẽ phải cấu trúc code như sau:

```rust
// First we create our Component.
#[derive(Component)]
struct PlayerName(pub String);

// Then we add an Observer that will watch for `PlayerName` being added.
commands.add_observer(|print_name: On<Add<PlayerName>>, player_query: Query<&PlayerName>| {
    let new_name = player_query.get(print_name.entity).unwrap().0;
    println!("Spawned: {}", new_name);
});

commands.spawn((
    PlayerName("Player1".to_string()),
    Transform::from_xyz(0.0, 0.0, 0.0),
    Visibility::Visible,
));
```

Lưu ý rằng chúng ta phải thêm `Observer` một cách tường minh trước khi có thể in giá trị bên trong `PlayerName`. Điều này có vẻ hiển nhiên trong ngữ cảnh trên nhưng lại rất dễ bị bỏ sót nếu chúng ta không thêm `Observer` trong cùng `System` nơi spawn component `PlayerName`. Nếu chưa thêm `Observer` vào `World` hoặc nếu observer đã bị despawn vì lý do nào đó, giá trị `PlayerName` sẽ không được in ra như mong muốn.

`ComponentHooks` có thể khắc phục vấn đề này bằng cách liên kết `PlayerName` với lifecycle event `Add` (hoặc bất kỳ lifecycle event nào khác). Thay vì phụ thuộc vào việc có một `Observer` để tồn tại và phản ứng với lifecycle event của chúng ta, `World` sẽ tự động phản ứng thay vì chúng ta mỗi khi nó phát hiện thấy `Component` được chỉ định của chúng ta bị thay đổi theo một cách nào đó.

```rust
// First we create our Component.
#[derive(Component)]
// Note the lifecycle event we attach to a specific function in this attribute:
#[component(on_add = print_player_name)]
struct PlayerName(pub String);

// Whenever a `PlayerName` component is added to an Entity, this function will trigger.
fn print_player_name(mut world: DeferredWorld, player_name: HookContext) {
    // Retrieve the PlayerName component on the ComponentHook entity.
    let new_name = world.get::<PlayerName>(player_name.entity).unwrap().0;
    println!("Spawned: {}", new_name);
}

// Now we can spawn in our Entity with the `PlayerName` without needing an Observer.
commands.spawn((
    PlayerName("Player1".to_string()),
    Transform::from_xyz(0.0, 0.0, 0.0),
    Visibility::Visible,
));
```

Ngoài ra, chúng ta có thể sử dụng method `World::register_component_hook` để thực hiện điều tương tự mà không cần định nghĩa một function riêng biệt.

```rust
// Create our Component like normal.
#[derive(Component)]
struct PlayerName(pub String);

// Tell the `World` to run this code whenever a `PlayerName` component is added to an Entity.
world.register_component_hooks::<PlayerName>().on_add(|mut world, context| {
    // Find the PlayerName component on the ComponentHook entity.
    let new_name = world.get::<PlayerName>(context.entity).unwrap().0;
    println!("Spawned: {}", new_name);
});
```

## Các tương tác khác trong vòng đời

Ở các chương trước, chúng ta đã tìm hiểu một số cách tương tác với lifecycle event mà không gọi đích danh chúng là lifecycle event. Lý do là cách dùng chúng khác với những gì ta vừa làm trong chương này. Tuy nhiên, đó vẫn là các tương tác với lifecycle event nên ta sẽ điểm lại để xem chúng khác gì với những công cụ vừa được giới thiệu.

### Parameter Removed Components

Bạn có thể dùng system parameter [`RemovedComponents`](https://docs.rs/bevy/latest/bevy/prelude/struct.RemovedComponents.html) để truy cập danh sách `Entities` vừa bị gỡ một `Component` cụ thể. Đáng chú ý là danh sách này bao gồm cả những `Entities` đã bị *despawn* khi còn mang `Component` đó. Vì vậy, bất kỳ `Entity` nào trong `RemovedComponents` cũng có thể không còn tồn tại trong `World` lúc bạn truy cập.

Điểm khác biệt lớn nhất khi dùng `RemovedComponents` là bạn không thể truy cập hay xem bất kỳ dữ liệu nào đã bị gỡ. System parameter này hoạt động như một [`MessageReader`](https://docs.rs/bevy/latest/bevy/prelude/struct.MessageReader.html), cho biết những `Entities` nào đã bị despawn khi còn mang `Component` cần theo dõi hoặc đã bị gỡ component đó.

```rust
// This system can print out each Entity in `removed`, but we can't access the 
// data within `MyComponent` because it's already been removed.
fn react_on_removal(mut removed: RemovedComponents<MyComponent>) {
    removed.read().for_each(|removed_entity| println!("{}", removed_entity));
}

// Meanwhile, this ComponentHook can see both the Entity and the data within 
// `MyComponent` (if it exists). This is because the `on_remove` ComponentHook 
// runs *before* `MyComponent` is actually removed from the `Entity`. 
world.register_component_hooks::<MyComponent>().on_remove(|mut world, remove| {
    // Access the value within `MyComponent` before it's removed.
    let value = world.get::<MyComponent>(remove.entity).unwrap();
    println!("MyComponent with value {} removed from {}", value, remove.entity);
});
```

Theo mặc định, `RemovedComponents` sẽ tự động được xóa bỏ ở mỗi lần cập nhật `World`. Chúng ta cũng có thể tự động xóa `RemovedComponents` bằng cách sử dụng method [`World::clear_trackers`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html#method.clear_trackers).

### Query Filter Added

Bạn có thể dùng query filter [`Added`](https://docs.rs/bevy/latest/bevy/prelude/struct.Added.html) để tìm những `Entities` lần đầu được thêm một instance mới của một `Component` cụ thể. Tuy nhiên, cũng như `RemovedComponents`, bạn chỉ có thể truy cập `Added` sau khi lifecycle event xảy ra. Ngoài ra, `Added` kém chính xác hơn vì nó trả về cả những `Entities` được thêm `Component` cần theo dõi lần đầu lẫn những `Entities` được chèn lại `Component` đó, ngay cả khi component đã tồn tại. Trên thực tế, cách này kết hợp cả hai lifecycle event `Add` và `Insert`. Tùy vào chức năng bạn muốn thực thi, sự khác biệt này có thể rất quan trọng.

Để minh họa sự khác biệt, hãy tưởng tượng chúng ta đang xây dựng một game đa người chơi có mạng, trong đó chúng ta muốn theo dõi những điều sau:

- Tạo một `Entity` mới cho mỗi người chơi khi một trận đấu mới bắt đầu.
- Cho phép người chơi kết nối lại với trận đấu bằng một `Entity` đã có sẵn nếu họ rời trận vì lý do nào đó.
- Hãy giữ một nhật ký tổng quát cho mỗi lần một Player kết nối hoặc kết nối lại với trận đấu.

Chúng ta có thể sử dụng cả query filter `Added` và `ComponentHooks` để đạt được mỗi trường hợp sử dụng.

```rust
// Use the `on_add` and `on_insert` ComponentHooks to provide specific event handling.
#[derive(Component)]
#[component(on_add = player_new_connection)]
#[component(on_insert = player_reconnect)]
pub struct PlayerConnection{
    // Fields containing relevant information about the PlayerConnection
}

// This function will run when a PlayerConnection component is added to an Entity for the first time.
fn player_new_connection(world: DeferredWorld, new_player: HookContext) {
    // Some functionality that will run when a new Player connects to the match for the 
    // first time.
}

// This function will run when a PlayerConnection component is inserted into an Entity, 
// even if it already existed.
fn player_reconnect(world: DeferredWorld, reconnection: HookContext) {
    // Some functionality that will run when an existing Player reconnects to the match.
}

// This system will log whenever a PlayerConnection component is added to an Entity.
// In effect, this will log all connections to the match.
fn log_player_connections(query: Query<&Name, Added<PlayerConnection>>) {
    for player in &query {
        println!("Player Connection Log: {} Joined The Match", player);
    }
}
```

Rõ ràng đây là một ví dụ cực kỳ đơn giản (và có lẽ không nên được sử dụng trong một game multiplayer thực tế), nhưng bạn có thể thấy cách `Added` và `ComponentHooks` đều có thể hữu ích khi được áp dụng trong các tình huống phù hợp.

---

[← Events](08%20Events.md) · [Mục lục](../README.md) · [Messages →](10%20Messages.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/lifecycle-events/)
