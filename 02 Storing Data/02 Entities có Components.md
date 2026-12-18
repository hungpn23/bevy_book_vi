---
aliases:
  - "Entities Have Components"
source: "https://bevy.org/learn/book/storing-data/entities-components/"
---

# Entities có Components

**Entities** là những object cơ bản trong thế giới game của bạn. Người chơi, camera, màn chơi, giao diện người dùng… tất cả đều là entity!

Bản thân type [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) chỉ là một identifier đơn giản, không có hành vi hay dữ liệu. Các component lưu trữ dữ liệu này và xác định những nhóm mà entity thuộc về. Các nhóm này có thể giao nhau.

Trong cách nói thông thường, chúng ta dùng từ “entity” để chỉ một mục riêng biệt về mặt khái niệm trong [world](04%20World.md). Một “entity” được tạo thành từ toàn bộ dữ liệu component có cùng identifier tương ứng, dù rất hiếm khi ta dùng tất cả dữ liệu của một entity cùng lúc. Nếu đã có kinh nghiệm lập trình, bạn có thể hình dung [world](04%20World.md) như một [`HashMap`](https://doc.rust-lang.org/std/collections/struct.HashMap.html) (rất nhanh) ánh xạ identifier [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) tới một tập hợp các component.

Bên trong, [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) có cấu trúc gần giống một `u64` với một dãy bit tùy ý (duy nhất). Dù có thể làm việc trực tiếp với type [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html), bạn nên xem nó như một khóa dạng hộp đen, không dựa vào cấu trúc bên trong. Bevy không đảm bảo cách cấp ID cụ thể cho entity hay cách lưu trữ chúng sẽ giữ nguyên khi chuyển từ phiên bản này sang phiên bản khác.

## Một góc nhìn khác về Entities

Có một cách khác để hình dung về entity và component. Thế giới game của Bevy vận hành khá giống một ứng dụng database truyền thống, trong đó các “entity” đại diện cho các hàng trong bảng, còn các “component” tương ứng với các cột. Một “query” cho phép bạn đọc và thao tác trên nội dung của database bằng cách cho bạn truy cập một tập con các hàng và cột của bảng.

Bạn có thể cần một thời gian để làm quen với cách tiếp cận của ECS, đặc biệt nếu trước đây bạn lập trình theo OOP (Object-Oriented Programming) truyền thống. Ưu điểm của cách tiếp cận này là khả năng thực hiện hiệu quả các thao tác hàng loạt với quy mô rất lớn trong những thế giới game cực kỳ rộng và phức tạp.

## Spawn và despawn Entities

Trước khi làm được nhiều việc trong Bevy, bạn cần **spawn** entity đầu tiên bằng cách thêm nó vào [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html) của app. Tương tự, khi entity đã tồn tại, bạn có thể despawn nó. Thao tác này xóa toàn bộ dữ liệu lưu trong các component của entity và loại entity đó khỏi world.

Việc spawn và despawn entity có thể tác động đến nhiều nơi, vì thế bạn không thể thực hiện ngay các thao tác này (trừ khi đang dùng một [exclusive system](../03%20Control%20Flow/02%20Systems.md#Exclusive%20Systems)). Do đó, chúng ta phải dùng [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Commands.html) để đưa công việc vào hàng đợi và thực hiện sau.

```rust
// The `Commands` system parameter allows us to issue commands
// which operate on the `World` once all of the current systems have finished running
fn spawning_system(mut commands: Commands){
    // Spawning a single entity with no components
    commands.spawn(());
    // Getting the `Entity` identifier of a new entity
    let my_entity = commands.spawn(()).id();
    // Selecting and then despawning the just-spawned second entity
    commands.entity(my_entity).despawn();
}
```

## Làm việc với Components

Như đã đề cập trong [phần giới thiệu về component](../01%20Introduction/02%20Ba%20chữ%20E,%20C%20và%20S.md#Chữ%20C%20—%20Components), **Component** là một phần dữ liệu nhỏ, có tính module, có thể tái sử dụng và gắn vào một entity. Mỗi entity cần có component để trở nên hữu ích. Nếu không, entity chỉ là những identifier chẳng trỏ đến đâu cả!

Việc spawn một entity không tự thêm hành vi hay tạo ra một “vật thể vật lý” trong game như ở một số engine khác. Để tạo một hình lập phương cơ bản, có lẽ bạn cần thêm những thứ sau.

- Một component [`Transform`](https://docs.rs/bevy/latest/bevy/prelude/struct.Transform.html) để lưu vị trí của vật thể
- Một component [`Mesh`](https://docs.rs/bevy/latest/bevy/prelude/struct.Mesh.html) để lưu hình dạng hình học của vật thể (trên thực tế là một [`Handle`](https://docs.rs/bevy/latest/bevy/asset/enum.Handle.html) trỏ đến một [`Mesh`](https://docs.rs/bevy/latest/bevy/prelude/struct.Mesh.html))
- Một [`StandardMaterial`](https://docs.rs/bevy/latest/bevy/pbr/struct.StandardMaterial.html) để xác định cách render mesh đó (trên thực tế là một [`Handle`](https://docs.rs/bevy/latest/bevy/asset/enum.Handle.html) trỏ đến một [`StandardMaterial`](https://docs.rs/bevy/latest/bevy/pbr/struct.StandardMaterial.html))
- V.v.

### Định nghĩa Components

Để định nghĩa một component type, ta chỉ cần implement [trait](https://doc.rust-lang.org/book/ch10-02-traits.html) [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html) cho một type Rust mà ta chọn. Hầu như lúc nào bạn cũng nên dùng macro [`#[derive(Component)]`](https://doc.rust-lang.org/reference/attributes/derive.html) để làm thay mình. Macro này sinh ra phần implementation chính xác của trait một cách nhanh chóng và đáng tin cậy.

Component có thể có nhiều dạng khác nhau.

```rust
// This is a "unit struct", which holds no data of its own.
// However, it can still be used in queries as a filter!
#[derive(Component)]
struct Combatant;

// This simple component wraps a u8 in a tuple struct
#[derive(Component)]
struct Life(u8);

// Naming your components' fields makes them easier to refer to
#[derive(Component)]
struct Stats {
    strength: u8,
    dexterity: u8,
    intelligence: u8,
}

// Enum components are great for storing mutually exclusive states
#[derive(Component)]
enum Allegiance {
    Friendly,
    Hostile
}
```

### Spawn Entities kèm theo Components

Giờ chúng ta đã định nghĩa một số component, hãy thử thêm chúng vào các entity bằng [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Commands.html).

```rust
fn spawn_combatants_system(mut commands: Commands) {
    commands.spawn((
        // This inserts a data-less `Combatant` component into the entity we're spawning
        Combatant,
        // We configure starting component values by passing in concrete instances of our types
        Life(10),
        // Instances of named structs are constructed with {field_name: value}
        Stats {
            strength: 15,
            dexterity: 10,
            intelligence: 8,
        },
        // Instances of enums are created by picking one of their variants
        Allegiance::Friendly,
    ));

    // We've ended our Commands method chain using a ;,
    // and so now we can create a second entity
    // by calling .spawn() again
    commands.spawn((
        Combatant,
        Life(10),
        Stats {
            strength: 17,
            dexterity: 8,
            intelligence: 6,
        },
        Allegiance::Hostile,
    ));
}
```

### Thêm và gỡ Components

Sau khi spawn một entity, bạn có thể dùng [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Commands.html) để thêm và gỡ component của entity đó ngay trong lúc chạy.

```rust
#[derive(Component)]
struct InCombat;

// This query returns the `Entity` identifier of all entities
// that have the `Combatant` component but do not yet have the `InCombat` component
fn start_combat_system(query: Query<Entity, (With<Combatant>, Without<InCombat>)>, mut commands: Commands){
    for entity in query.iter() {
        // The component will be inserted once the command is run.
        commands.entity(entity).insert(InCombat);
    }
}

// Now to undo our hard work
fn end_combat_system(query: Query<Entity, (With<Combatant>, With<InCombat>)>, mut commands: Commands){
    for entity in query.iter() {
        // The component will be removed once the command is run.
        // It is provided as a type parameter,
        // as we do not need to know a specific value in order to remove a component of the correct type
        commands.entity(entity).remove::<InCombat>();
    }
}
```

Mỗi entity chỉ có thể lưu một component thuộc mỗi type. Nếu chèn thêm một component cùng type, bạn sẽ ghi đè dữ liệu hiện có.

---

[← Lưu trữ dữ liệu](01%20Lưu%20trữ%20dữ%20liệu.md) · [Mục lục](../README.md) · [Thiết kế Components →](03%20Thiết%20kế%20Components.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/entities-components/)
