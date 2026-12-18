---
aliases:
  - "Resources, Queries, and Commands"
source: "https://bevy.org/learn/book/intro/the-next-three-letters/"
---

# Resources, Queries và Commands

Nếu Entities, Components và Systems là ba khái niệm đầu tiên thì **Resources**, **Queries** và **Commands** là ba khái niệm tiếp theo.

Đây là những khái niệm cốt lõi trong ECS của _Bevy_, nhưng bản thân kiến trúc ECS không mặc nhiên bao hàm chúng. Có một điểm quan trọng cần lưu ý ở đây. Xét như một khái niệm chung, ECS là một tập hợp tối thiểu các nguyên tắc nền tảng. Chúng tôi không xem những nguyên tắc ấy là giới hạn của Bevy ECS. Chúng tôi ưu tiên xây dựng một công cụ mạnh mẽ, dễ hiểu và thú vị khi sử dụng. Điều đó có nghĩa là phải vượt ra ngoài khuôn khổ của ECS truyền thống!

<a name="Resources"></a>

## Resources

**Resources** là các singleton lưu trữ global state. Trong khi bạn có thể dùng lại một loại [component](02%20Ba%20chữ%20E,%20C%20và%20S.md#Chữ%20C%20—%20Components) cho nhiều entity, mỗi resource lại có tính duy nhất. Với mỗi resource type (như `Score` trong ví dụ dưới đây), tại một thời điểm chỉ có thể có một instance trong game world của bạn.

Cũng như component, resource trong Bevy “chỉ là những type của Rust”.

```rs
#[derive(Resource)]
struct Score {
    points: i32
}
```

Trong các system, bạn có thể truy cập và cập nhật resource tương tự như cách bạn làm với component trên entity.

```rs
fn update_score(mut score: ResMut<Score>) {
    // ResMut gets the resource mutably, so we can update it
    score.points += 1;
}
```

<a name="Queries"></a>

## Queries

Bạn dùng **Queries** để lấy dữ liệu từ ECS ở chế độ read-only (như [`&`](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#references-and-borrowing) trong Rust) hoặc ở chế độ mutable (như [`&mut`](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#mutable-references)). Khi viết query, bạn chỉ định một tập hợp các component và Bevy sẽ lấy tất cả entity có đủ mọi component mà bạn yêu cầu. Các entity này cũng có thể có những component khác, nhưng Bevy chỉ trả về những component có type khớp với yêu cầu để bạn đọc hoặc ghi.

Bất kỳ system nào trong ECS cũng có thể thực hiện query bằng cách thêm một argument có type `Query` phù hợp vào function signature.

```rs
#[derive(Component)]
struct Poison {
    stacks: u32,
}

#[derive(Component)]
struct Health {
    current: u32,
    max: u32,
}

fn tick_down_poison(mut query: Query<&mut Poison>) {
    for mut poison in query.iter_mut() {
        if poison.stacks > 0 {
            poison.stacks -= 1;
        }
    }
}

fn apply_poison(mut query: Query<(&Poison, &mut Health)>) {
    for (poison, mut health) in query.iter_mut() {
        health.current = health.current.saturating_sub(poison.stacks);
    }
}
```

Sau đó, khi các system chạy trong một [app](../04%20The%20Game%20Loop/02%20App.md) Bevy, engine sẽ tự động lấy dữ liệu được yêu cầu và cho các system thực hiện công việc song song bất cứ khi nào có thể.

```rs
fn main() {
    App::new()
        .add_systems(Update, (apply_poison, tick_down_poison).chain())
        .run();
}
```

> [!info]
> Queries trong Bevy cho phép bạn cập nhật một lượng dữ liệu game khổng lồ trong một vòng lặp gọn, tận dụng tốt cache.
>
> Quay lại phép so sánh với database, một query rất giống [câu lệnh SELECT trong SQL](https://www.w3schools.com/sql/sql_select.asp). Xét ví dụ trước đó, ta có hai trường hợp sau.
>
> - `Query<&mut Poison>` tương tự như `SELECT Poison FROM World`.
> - `Query<(&Poison, &mut Health)>` tương tự như `SELECT Poison, Health FROM World`.

Queries còn có nhiều chức năng hơn những gì được trình bày ở đây. Bạn có thể yêu cầu các component tùy chọn, lấy [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) tương ứng với từng phần tử, thêm query filter và làm nhiều việc khác nữa! Chương [Queries](../02%20Storing%20Data/05%20Queries.md) sẽ trình bày chi tiết hơn về Queries.

## Commands

**Commands** cho phép bạn thực hiện bất kỳ thay đổi nào đối với [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html) của ECS và hoãn việc áp dụng các thay đổi đó đến một thời điểm sau. Commands chủ yếu được dùng cho các thao tác ghi phức tạp, chẳng hạn như spawn entity (như chúng ta đã thấy trong chương trước). Bất kỳ system nào cũng có thể truy cập command queue bằng cách thêm `mut commands: Commands` vào function signature.

```rs
fn spawn_entities(mut commands: Commands) {
    // Spawn an entity with all our components
    commands.spawn((Location::zero(), Color::Red, Player));
    // Spawn an entity with only one component
    commands.spawn(Color::Heliotrope);
}
```

Bevy cung cấp sẵn rất nhiều command, nhưng bạn cũng có thể tự viết command để đưa bất kỳ logic ECS nào mình muốn vào hàng đợi. Bạn có thể đọc thêm về chúng trong chương [Commands](../03%20Control%20Flow/05%20Commands.md).

---

[← Ba chữ E, C và S](02%20Ba%20chữ%20E,%20C%20và%20S.md) · [Mục lục](../README.md) · [Apps và Worlds →](04%20Apps%20và%20Worlds.md) · [Bản gốc](https://bevy.org/learn/book/intro/the-next-three-letters/)
