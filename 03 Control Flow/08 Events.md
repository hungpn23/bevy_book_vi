---
aliases:
  - "Events"
source: "https://bevy.org/learn/book/control-flow/events/"
---

# Events

System rất phù hợp để chạy logic theo các lần cập nhật đã lên lịch, nhưng nhiều tính năng cần phản ứng ngay khi có điều gì đó xảy ra. Nhặt vật phẩm, thực hiện đòn tấn công hay thậm chí đưa con trỏ lên một object đều là những hành động khó hoạt động tốt nếu _buộc_ phải chạy mỗi lần schedule cập nhật. Thay vì dùng System, ta có thể dùng **Events** để kích hoạt một phần logic hoặc chức năng vào thời điểm cụ thể hay để phản ứng với một việc vừa xảy ra.

Có ba phần bắt buộc khi sử dụng một Event: một **Trigger**, một **Observer**, và chính `Event` đó.

- Một **Trigger** là điều kiện sẽ xác định khi một `Event` sẽ xảy ra trong `World`.
- Các Entity sẽ phản ứng với `Event` của chúng ta được gọi là **Observer**. Các Entity này "quan sát" `World` và sẽ thực thi một số chức năng khi `Event` của chúng ta xảy ra.
- Cuối cùng, `Event` là một type Rust implement trait [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html).

Một cách sử dụng cơ bản của một `Event` sẽ giống như thế này:

1. Implement trait [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html) trên một type:

```rust
#[derive(Event)]
struct Speak {
    message: String,
}
```

2. Thêm một [`Observer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Observer.html) vào `World` để theo dõi event của chúng ta:

```rust
// To add the observer immediately:
world.add_observer(|speak: On<Speak>| {
    println!("{}", speak.message);
});

// To add the observer once the Command Queue is ran:
commands.add_observer(|speak: On<Speak>| {
    println!("{}", speak.message);
});
```

3. Kích hoạt event `Speak`:

```rust
// To trigger the event immediately:
world.trigger(Speak {
    message: "Hello!".to_string(),
});

// To trigger the event once the Command Queue is ran:
commands.trigger(Speak {
    message: "Hello!".to_string(),
});
```

Vì mỗi type [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html) chỉ là một type Rust thông thường, ta có thể thêm các field để lưu dữ liệu dùng khi trigger event. Trong ví dụ trên, type event `Speak` có field `message` chứa một giá trị `String`. Khi thêm `Observer` để theo dõi thời điểm event `Speak` được trigger, ta đã chỉ định rằng observer sẽ dùng macro `println!` để in giá trị trong field `message` ra console. Nhờ vậy, ta có thể trigger nhiều event `Speak` và truyền vào các giá trị `String` khác nhau.

```rust
// Triggers `Speak` immediately.
world.trigger(Speak {
    message: "This event runs immediately!".to_string(),
});

// Triggers `Speak` after being placed in the command queue.
commands.trigger(Speak {
    message: "This event runs in the queue!".to_string(),
});

// We can define a variable with its type as
// `Speak` to make the code look cleaner:
let custom_message: Speak = Speak {
    message: "And this is defined before-hand to make everything look nicer!".to_string(),
};
commands.trigger(custom_message);
```

## Event Observers

Sau khi đã định nghĩa `Event` của chúng ta, chúng ta cần tạo một [`Observer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Observer.html) sẽ thực hiện một số việc khi `Event` của chúng ta được kích hoạt. Điều này có thể đơn giản như là gọi method `add_observer` trên [`World`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html) hoặc [`Commands`](https://docs.rs/bevy/latest/bevy/prelude/struct.Commands.html), nhưng đây không phải là cách duy nhất để tạo một `Observer`.

Về bản chất, `Observer` là một [`Component`](https://docs.rs/bevy/latest/bevy/prelude/trait.Component.html) được thêm vào một `Entity`. Khi gọi `World::add_observer`, thực ra ta chỉ yêu cầu `World` spawn một `Entity` mới có component `Observer`. Trong component `Observer` này, ta chỉ định `Event` mà `Entity` cần phản ứng và việc cần làm khi `Event` xảy ra. Như ta sẽ thấy ở phần `EntityEvent`, cách này rất tiện khi ta muốn một `Observer` chỉ chạy nếu đích của event là một `Entity` _cụ thể_.

```rust
// `world` creates a new `Entity` with an `Observer` component, watching for a `Speak` event.
world.add_observer(|speak: On<Speak>| {
    // When `Speak` is triggered, print out the message to the console.
    println!("{}", speak.message);
});
```

### Observer Systems

Như bạn đã thấy, một `Observer` sẽ chạy một chức năng nào đó khi `Event` mà nó theo dõi được kích hoạt. Chúng ta làm được điều này vì `Observer` có thể chạy một loại `System` đặc biệt gọi là `ObserverSystem`. Parameter đầu tiên trong `ObserverSystem` phải là `On`, cho phép truy cập `Event` đang được theo dõi. Ngoài ra, ta còn có thể truy cập thêm dữ liệu từ `World`.

```rust
world.add_observer(|event: On<DespawnEnemyUnits>, commands: Commands, enemy_units: Query<Entity, With<Enemy>>|{
    for enemy in &enemy_units {
        commands.get_entity(enemy).despawn();
    }
})
```

Trong ví dụ trên, chúng ta đã tạo một `Observer` sẽ chạy `ObserverSystem` của nó khi event `DespawnEnemyUnits` được kích hoạt. Ngoài ra, chúng ta đã truy cập `Commands` và `Query` như các parameter để lấy dữ liệu cần thiết. Trong `ObserverSystem`, chúng ta sử dụng vòng lặp `for` để loại bỏ (despawn) mỗi `Enemy` entity được cung cấp bởi query `enemy_units`.

Cũng cần lưu ý rằng ta có thể trigger một `Event` trong `ObserverSystem`. Khi dùng `World::trigger`, observer chạy ngay lập tức. Còn khi dùng `Commands::trigger` để trigger một `Event` bên trong `Observer`, Bevy sẽ đưa `ObserverSystem` vừa được kích hoạt vào cuối queue `Command`. Sau khi mọi command `Observer` khác đang có trong queue chạy xong, `ObserverSystem` mới sẽ chạy. Hãy nhớ rằng các event này được xử lý _đệ quy_ cho đến khi không còn event nào.

```rust
// When Event `A` is triggered, it in turn will trigger Event `B`.
world.add_observer(|event: On<A>, mut commands: Commands| {
    commands.trigger(B);
});
```

### Kích hoạt Observers theo điều kiện

Trong [trang Bỏ qua một số System](03%20Bỏ%20qua%20một%20số%20System.md), chúng ta đã làm quen với run condition để kiểm soát thời điểm chạy một system. Bạn cũng có thể dùng chúng cho observer! Khi tạo observer, bạn có thể dùng `.run_if` như trong ví dụ dưới đây.

```rust
#[derive(Resource)]
struct GameActive(bool);

// Global Observer
app.add_observer(
    on_damage.run_if(|paused: Res<GameActive>| !paused.0)
);

// Entity Observer
commands.spawn(Enemy).observe(
    on_hit.run_if(|paused: Res<GameActive>| !paused.0)
);

// Builder Pattern
world.spawn(
    Observer::new(DamageEvent)
        .with_entity(Enemy)
        .run_if(|paused: Res<GameActive>| !paused.0)
);
```

Chúng ta cũng có khả năng nối nhiều điều kiện `.run_if` lại với nhau, nhưng hãy lưu ý rằng chỉ có logic `AND` mới có thể được thiết lập bằng cách sử dụng nhiều điều kiện `.run_if`.

```rust
// Multiple conditions can be chained (AND semantics)
world.add_observer(
    on_damage
        .run_if(|paused: Res<GameActive>| !paused.0)
        .run_if(resource_exists::<Player>)
);
```

## Event Triggers

Mỗi `Event` đều yêu cầu một [`Trigger`](https://docs.rs/bevy/latest/bevy/ecs/event/trait.Trigger.html), được biểu diễn theo mặc định bằng cú pháp `On<Event>`. Hãy tưởng tượng một `Trigger` là lời gọi kích hoạt `Event`, đó là lý do chúng ta sử dụng `On`: code của chúng ta sẽ chạy `On` `Event` của chúng ta.

Một [`Trigger`](https://docs.rs/bevy/latest/bevy/ecs/event/trait.Trigger.html) có thể được gọi bằng cách truy cập `World` (qua [`World::trigger`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html#method.trigger)) để chạy `Event` ngay lập tức, hoặc bằng cách sử dụng `Commands` (qua [`Commands::trigger`](https://docs.rs/bevy/latest/bevy/prelude/struct.Commands.html#method.trigger)) để thêm `Event` vào `Command` Queue.

```rust
// An event that deals damage to the player.
#[derive(Event)]
struct PlayerDamage {
    amount: i32,
    taken_by: String,
}

fn setup(mut commands: Commands) {
    // Add an observer that watches for a PlayerDamage event, and subtracts the player's health by the damage amount.
    commands.add_observer(|damage_event: On<PlayerDamage>, player: Single<(Entity, &mut Health), With<Player>>| {
        // Print out the values passed in when PlayerDamage is triggered.
        println!("{} damage dealt to {}", damage_event.amount, damage_event.taken_by);
        // Dereference out of the `player` Single query.
        let (player_entity, mut player_health): (Entity, &mut Health) = *player;
        // Subtract the damage value from player_health.
        player_health -= damage_event.amount;
    });
}

fn player_damage(mut commands: Commands, player: Single<(Entity, Name), With<Player>>) {
    // Damage value.
    let damage_value: i32 = 4;
    // Get the player's name.
    let (player_entity, player_name): (Entity, Name) = *player;
    // Trigger a PlayerDamage event and pass the event the required values.
    commands.trigger(PlayerDamage {
        amount: damage_value,
        taken_by: player_name.to_string(),
    });
}
```

Một `Trigger` xác định những `Observer` nào sẽ được kích hoạt. Khi chúng ta gọi `commands.add_observer()` trong ví dụ trên, `damage_event: On<PlayerDamage>` chính là `Trigger` sẽ khiến Observer chạy code của nó. Nếu có thêm các observer khác được thêm vào cũng có Trigger là `On<PlayerDamage>`, các observer đó cũng sẽ chạy code của chúng khi chúng ta kích hoạt event `PlayerDamage`.

Như đã đề cập ở trên, ta cũng có thể dùng `Trigger` để truyền giá trị từ `Event` đến `Observer`. Khi trigger event `PlayerDamage` trong `fn player_damage()`, ta đã gán `damage_value` và `player_name` lần lượt cho hai field `amount` và `taken_by`. Sau đó, `Observer` mà ta tạo trong `fn setup()` dùng các giá trị này để vừa in ra console vừa điều chỉnh Health của Player mà ta lấy được qua một Single query.

## Entity Events

Từ đầu đến giờ, ta dùng event trong ngữ cảnh _global_, nghĩa là các observer chạy code mà không xét đến entity cụ thể nào.

Nếu ta muốn chạy một chức năng riêng trên một số entity nhất định thì sao? Ta có thể sửa các type `Event` của mình để chúng implement [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) thay cho [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html).

```rust
// Global Event
#[derive(Event)]
struct Speak {
    message: String,
}

// Entity Event
#[derive(EntityEvent)]
struct Explode {
    entity: Entity,
}
```

Với [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html), chúng ta đang chọn một `Entity` duy nhất sẽ là mục tiêu của event. Để xác định `Entity` được chọn, chúng ta cần cung cấp một `event_target` cho `EntityEvent`. Mặc định, `event_target` sẽ được đặt thành giá trị nằm trong field `entity` của một struct (nếu field này tồn tại). Ngược lại, chúng ta có thể chỉ định `event_target` một cách thủ công bằng cách sử dụng thuộc tính field `#[event_target]`.

```rust
// A simple EntityEvent:
#[derive(EntityEvent)]
struct Explode {
    entity: Entity, // `event_target` is automatically applied to this field.
}

// An EntityEvent using a tuple:
#[derive(EntityEvent)]
struct Explode(Entity); // A tuple struct with only an Entity field will also set `event_target` automatically.

// An EntityEvent with multiple fields:
#[derive(EntityEvent)]
struct Explode {
    #[event_target] // Using the #[event_target] field attribute,
    target: Entity, // `event_target` is applied to this field.
    damage: i32,
    radius: f32,
}

// An EntityEvent using a tuple struct with multiple fields:
#[derive(EntityEvent)]
struct Explode(#[event_target] Entity, i32, f32); // Using #[event_target] inside a tuple struct with multiple fields.

```

Cũng giống như [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html) toàn cục, [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) cần có một [`Trigger`](https://docs.rs/bevy/latest/bevy/ecs/event/trait.Trigger.html). Chúng ta kích hoạt `EntityEvent` giống như cách kích hoạt một `Event` thông thường, nhưng lần này cần nhớ chỉ định entity `event_target` (cùng các field khác của `EntityEvent`, nếu có).

```rust
// Trigger an Explode `EntityEvent`, passing in a tuple consisting of
// an Entity (`some_entity`), an i32 (`4`), and a f32 (`2.5`).
world.trigger(Explode(some_entity, 4, 2.5));
```

Tuy nhiên, [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) khác với [`Event`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html) khi sử dụng một `Observer`. Để tạo một `Observer` cho một `EntityEvent`, chúng ta phải chọn mục tiêu `Entity` bằng [`World::entity_mut`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html#method.entity_mut) và sau đó tạo Observer thông qua [`EntityCommands::observe`](https://docs.rs/bevy/latest/bevy/prelude/struct.EntityCommands.html#method.observe):

```rust
// This observer will only run for Explode events triggered for `some_entity`
world.entity_mut(some_entity).observe(|explode: On<Explode>| {});

// Alternatively, `Commands::entity` also works.
commands.entity(some_entity).observe(|explode: On<Explode>| {});
```

Một `EntityEvent` vẫn là một `Event`; chúng ta có thể tạo các global observer sẽ chạy code không liên quan đến entity khi một `EntityEvent` được kích hoạt:

```rust
world.add_observer(|explode: On<Explode>| {}); // Global observer that will run when the Explode event is triggered.

world.entity_mut(some_entity).observe(|explode: On<Explode>| {}); // Entity observer that will only run when the Explode event is triggered for `some_entity`.
```

### Lan truyền EntityEvent

Vì [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) được kích hoạt trên từng entity cụ thể chứ không phải trên tất cả các entity observer độc lập, ta có thể tận dụng mọi [Relations](../02%20Storing%20Data/07%20Relations.md) có trên một `Entity` khi `EntityEvent` được kích hoạt. Cơ chế này gọi là Propagation, hay “Event Bubbling”. Nó cho phép một `EntityEvent` đi dọc một chuỗi phân cấp và kích hoạt trên từng `Entity` trong chuỗi đó.

Bạn phải bật propagation một cách tường minh trên `EntityEvent`, đồng thời mỗi `Observer` muốn tham gia đều phải chủ động cho phép. Để làm vậy, hãy đặt attribute `#[entity_event(propagate)]` trên `EntityEvent` và cho phép propagation trong `Observer` mong muốn.

```rust
// Set the `entity_event(propagate)` attribute.
#[derive(EntityEvent)]
#[entity_event(propagate)]
struct Click {
    entity: Entity,
}

// Let the observer event propagate.
world.add_observer(|mut click: On<Click>| {
    click.propagate(true);
});
```

Tương tự, nếu một `EntityEvent` đang được một `Observer` toàn cục theo dõi, ta có thể chủ động tắt propagation như sau.

```rust
// Disable event propagation on an observer.
world.add_observer(|mut click: On<Click>| {
    click.propagate(false);
});
```

Hoặc, nếu chúng ta không muốn bật tự động lan truyền cho từng observer một cách tường minh, chúng ta cũng có thể chỉ định một thuộc tính `auto_propagate` cùng với `propagate`:

```rust
// Enable `auto_propagate` on an EntityEvent.
#[derive(EntityEvent)]
#[entity_event(propagate, auto_propagate)]
struct Click {
    entity: Entity,
}
```

Theo mặc định, `EntityEvent` lan truyền theo relation [`ChildOf`](https://docs.rs/bevy/latest/bevy/prelude/struct.ChildOf.html), bắt đầu từ entity ban đầu (“con”) mà [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) được trigger trên đó. Sau đó, event lần lượt được trigger trên từng `Entity` mà component `ChildOf` trỏ tới (“cha”). Tuy nhiên, ta cũng có thể chỉ định một implementation riêng cho thao tác duyệt để event lan truyền theo một relation tùy chỉnh.

```rust
// "ChildOf" equivalent.
#[derive(Component)]
#[relationship(relationship_target = ClickableBy)]
struct Clickable(Entity);

// "Children" equivalent.
#[derive(Component)]
#[relationship_target(relationship = Clickable)]
struct ClickableBy(Vec<Entity>);

// `EntityEvent` Click will target the Clickable/ClickableBy relation when propagating.
#[derive(EntityEvent)]
#[entity_event(propagate = &'static Clickable)]
struct Click {
    entity: Entity,
}
```

Để thấy [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) lan truyền trong thực tế, [trang ví dụ của Bevy](https://bevy.org/examples) có một ví dụ [Observer Propagation](https://bevy.org/examples/ecs-entity-component-system/observer-propagation/) minh họa một `Attack` [`EntityEvent`](https://docs.rs/bevy/latest/bevy/prelude/trait.EntityEvent.html) lan truyền từ một bộ giáp lên entity đang mặc bộ giáp.

---

[← Change Detection](07%20Change%20Detection.md) · [Mục lục](../README.md) · [Vòng đời của Component →](09%20Vòng%20đời%20của%20Component.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/events/)
