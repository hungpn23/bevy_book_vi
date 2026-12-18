---
aliases:
  - "Relations"
source: "https://bevy.org/learn/book/storing-data/relations/"
---

# Relations

Bản thân các entity tồn tại trong một cấu trúc dữ liệu phẳng. **Relations** cho phép tổ chức entity thành nhóm hoặc hierarchy. Cơ chế này có rất nhiều ứng dụng tiềm năng.

- Một scene 3D có thể được tạo thành từ nhiều hierarchy game object.
- Giao diện người dùng cho một game có thể bao gồm các phần tử 2D theo cấp bậc.
- Một container hoặc kho đồ vật của nhân vật có thể sử dụng các relation để liên kết một entity với các nội dung của nó.
- Có thể dùng relation để theo dõi những khái niệm trừu tượng như ownership.

Một loại relation được dùng rất nhiều trong Bevy là relation [`ChildOf`](https://docs.rs/bevy/latest/bevy/ecs/hierarchy/struct.ChildOf.html). Đây là một [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html) được thêm vào entity con và giữ một reference đến entity cha của nó. Entity cha có component [`Children`](https://docs.rs/bevy/latest/bevy/ecs/hierarchy/struct.Children.html) liên kết tương ứng, chứa reference đến tất cả entity con của nó.

Cũng như các relation khác, relation `ChildOf` / `Children` có hướng và có hai đầu. Mỗi đầu do một component riêng quản lý. Đây là relation “một-nhiều”, trong đó entity cha là phía “một” và các entity con là phía “nhiều”.

## Thêm Entity con

[`Commands`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Commands.html) có thể được sử dụng để thêm con vào một entity một cách trực tiếp:

```rs
fn spawn_entity_with_children(mut commands: Commands) {
    // Spawn a car
    let vehicle = commands.spawn((Camaro, Color::Red)).id();

    // Spawn 4 wheels and attach to the car
    let wheels: Vec<Entity> = [
        commands.spawn((Wheel, Color::Black)).id(),
        commands.spawn((Wheel, Color::Black)).id(),
        commands.spawn((Wheel, Color::Black)).id(),
        commands.spawn((Wheel, Color::Black)).id(),
    ];
    commands.entity(vehicle).add_children(&wheels);

    // You can also use `with_children`:
    commands.entity(vehicle).with_children(|parent| {
        parent.spawn((BumperSticker::new("I brake for Bevy")))
    });
}
```

Lưu ý rằng `add_children` và `with_children` chỉ thiết lập các component `ChildOf` và `Children`, và không có gì khác. Nếu bạn muốn thêm các component khác, bạn sẽ cần tự thêm chúng.

Relation `ChildOf` sử dụng tùy chọn [`linked_spawn`](https://docs.rs/bevy/latest/bevy/ecs/relationship/trait.Relationship.html#:~:text=linked%5Fspawn), điều này có nghĩa là khi một cha bị despawn, các con của nó (và các con của chúng, và cứ tiếp tục như vậy) cũng sẽ bị despawn tự động.

```rs
fn despawn_vehicle(mut commands: Commands, vehicle: Entity) {
    // Despawn the vehicle and all its children.
    commands.entity(vehicle).despawn();
}
```

Nếu chỉ muốn despawn các entity con và giữ lại entity cha, bạn có thể dùng `despawn_children`.

```rs
fn despawn_wheels(mut commands: Commands, vehicle: Entity) {
    // Despawn only the children of the vehicle
    commands.entity(vehicle).despawn_children();
}
```

Còn nhiều method khác để thêm và gỡ entity con. Bạn có thể xem chúng trong [tài liệu API](https://docs.rs/bevy/latest/bevy/prelude/struct.EntityCommands.html).

### Thêm Entity con theo cách khai báo

Còn một cách khác để thêm entity con vào một entity. Cách này cho phép bạn tạo cả một hierarchy chỉ bằng một lần gọi `spawn()`.

```rs
fn spawn_entity_with_children(mut commands: Commands) {
    // Spawn a car and its wheels
    commands.spawn((
        Camaro,
        Color::Red,
        Children::spawn((
            Spawn((Wheel, Color::Black)),
            Spawn((Wheel, Color::Black)),
            Spawn((Wheel, Color::Black)),
            Spawn((Wheel, Color::Black)),
            Spawn((BumperSticker::new("I brake for no one!"))),
        ))
    ));
}
```

> [!info]
> Lời gọi `Children::spawn` dùng một tính năng nâng cao gọi là “bundle effect”. Đây là một side effect bổ sung xảy ra sau khi component `Children` được thêm vào. Trong trường hợp này, các entity con chỉ thực sự được tạo sau khi component đó được thêm vào.
>
> Bundle effect hoạt động với cả `insert()` lẫn `spawn()`.

Macro [`children!`](https://docs.rs/bevy/latest/bevy/ecs/macro.children.html) có thể khiến đoạn code này còn ngắn gọn hơn:

```rs
fn spawn_entity_with_children(mut commands: Commands) {
    // Spawn a car and its wheels
    commands.spawn((
        Camaro,
        Color::Red,
        children!([
            (Wheel, Color::Black),
            (Wheel, Color::Black),
            (Wheel, Color::Black),
            (Wheel, Color::Black),
            (BumperSticker::new("I brake for no one!")),
        ])
    ));
}
```

> [!warning]
> **Cảnh báo**
>
> Với cú pháp ngắn gọn này, bạn rất dễ nhầm nếu không chú ý đến dấu ngoặc đơn bao quanh từng entity con. Biểu thức `(Wheel, Color::Black)` thêm một entity con duy nhất có hai component. Nếu viết `Wheel, Color::Black` (không có ngoặc đơn), bạn sẽ thêm hai entity riêng biệt, mỗi entity chỉ có một component.
>
> Cũng có một số tình huống nâng cao nơi việc sử dụng `children!` có thể không thích hợp, vì cú pháp dài hơn `Children::spawn()` mang lại cho bạn sự linh hoạt lớn hơn.

## Dùng query với Relations

Bạn có thể query cho `Children` giống như bất kỳ component nào khác:

```rust
// Query children
fn scan_children(mut query: Query<(&Color, &Children)>) {
    for (color, children) in query.iter() {
        // But...think of the children!
    }
}

// Query parents
fn scan_parents(mut query: Query<(&Color, &ChildOf)>) {
    for (color, parent) in query.iter() {
        // But...also think of the parents!
    }
}
```

## Duyệt hierarchy

Crate `bevy_ecs` cung cấp nhiều method hữu ích để duyệt hierarchy. Bạn có thể đi lên qua các entity tổ tiên (dùng [`Query::iter_ancestors`](https://docs.rs/bevy/latest/bevy/prelude/struct.Query.html#method.iter_ancestors)) hoặc đi xuống qua các entity hậu duệ (dùng [`Query::iter_descendants`](https://docs.rs/bevy/latest/bevy/prelude/struct.Query.html#method.iter_descendants)). Để bắt đầu, bạn chỉ cần một query có thể truy cập các component biểu diễn relation.

```rust
// Query descendants
fn scan_descendants(mut query: Query<&Children>, start: Entity) {
    for entity in query.iter_descendants(start) {
        // But...what about the descendants!
    }
}
```

## Định nghĩa các Relation khác

Bạn cũng có thể tạo các _loại_ relation mới. Giả sử chúng ta muốn định nghĩa một relation biểu diễn những thứ trong rương báu hoặc túi đồ của nhân vật. Vì không muốn vẽ những thứ bên trong vật chứa lên scene, ta không dùng relation `ChildOf` thông thường. Thay vào đó, ta định nghĩa một relation mới là `ContainedBy`. Đầu bên kia của relation (gọi là “relationship target”) sẽ có tên là `Contents`.

```rust
/// A relation representing the container of an item.
#[derive(Component, Clone, PartialEq, Eq, Debug)]
#[relationship(relationship_target = Contents)]
pub struct ContainedBy(pub Entity);

impl Default for ContainedBy {
    fn default() -> Self {
        ContainedBy(Entity::PLACEHOLDER)
    }
}

/// A collection representing the contents of a container.
#[derive(Component, Default)]
#[relationship_target(relationship = ContainedBy, linked_spawn)]
pub struct Contents(Vec<Entity>);
```

> [!info]
> **Lưu ý về đặt tên**: Khi nói về các relation, việc đặt tên là rất quan trọng vì nếu không thì ngôn ngữ dễ gây nhầm lẫn. Ví dụ, nếu một component được đặt tên là `Parent`, liệu điều đó có nghĩa là entity _là_ một cha mẹ, hay là nó _có_ một cha mẹ?
>
> Quy ước trong Bevy là cố gắng chọn những tên không gây nhầm lẫn. Ví dụ, `ChildOf` có nghĩa là entity này _chính là_ một con, chứ không phải là entity này _có_ một con. Tương tự, `ContainedBy` làm rõ rằng đây là một mục nằm trong một container, chứ không phải là một container.

Bây giờ khi chúng ta đã định nghĩa relation mới, chúng ta có thể bắt đầu sử dụng nó! Hãy nhớ lại các method để thêm con trong các phần trước? Ồ, các method đó chỉ là các trường hợp đặc biệt của những method tổng quát hơn. Thay vì `add_children()`, bạn có thể sử dụng `add_related::<ContainedBy>()`, và thay vì `Children::spawn()` thì bạn có thể gọi `Contents::spawn()`.

### Định nghĩa relation trỏ đến chính entity đó

Trong quá trình phát triển game, đôi khi bạn sẽ muốn thiết lập relation giữa một `Entity` và _chính nó_. Chẳng hạn, game của bạn lấy cảm hứng từ JRPG và bạn muốn đưa cả nhân vật của người chơi vào tập hợp relation `Party` tùy chỉnh, hoặc bạn muốn boss cũng có mặt trong tập hợp relation `EnemyCombatants` của chính nó. Dù triển khai theo cách nào, việc đưa một `Entity` vào tập hợp relation do chính `Entity` đó sở hữu có thể giúp đơn giản hóa logic cần thiết để xây dựng game.

Tuy nhiên, theo mặc định Bevy không cho phép điều này. Nếu bạn cố tạo một relation giữa một `Entity` và chính nó, Bevy sẽ gỡ component của relation đó khỏi `Entity` và log một cảnh báo. Để thay đổi hành vi mặc định này, ta phải thêm attribute `allow_self_referential` khi định nghĩa struct của relation.

```rust
#[derive(Component)]
#[relationship(relationship_target = PeopleILike, allow_self_referential)]
pub struct LikedBy(pub Entity);

#[derive(Component)]
#[relationship_target(relationship = LikedBy)]
pub struct PeopleILike(Vec<Entity>);
```

Attribute `allow_self_referential` đặt một giá trị bool nội bộ thành `true`, cho phép relation trỏ đến chính `Entity` chứa nó. Giờ đây, nếu muốn tạo một `Entity` mới với relation trỏ đến chính mình, ta chỉ cần thiết lập đơn giản như sau.

```rust
// Create an empty Entity.
let entity = world.spawn_empty().id();
// Insert a LikedBy relationship on the Entity pointing towards itself.
world.entity_mut(entity).insert(LikedBy(entity));
```

---

[← Resources](06%20Resources.md) · [Mục lục](../README.md) · [Lưu trữ dữ liệu cục bộ của System →](08%20Lưu%20trữ%20dữ%20liệu%20cục%20bộ%20của%20System.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/relations/)
