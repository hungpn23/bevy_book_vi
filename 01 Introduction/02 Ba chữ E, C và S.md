---
aliases:
  - "The E, the C, and the S"
source: "https://bevy.org/learn/book/intro/the-three-letters/"
---

# Ba chữ E, C và S

Kiến trúc của Bevy xoay quanh [ECS](https://en.wikipedia.org/wiki/Entity_component_system). E là **Entity**, C là **Component** và S là **System**. ECS là một cách tổ chức dữ liệu của chương trình và kiểm soát việc truy cập, cập nhật dữ liệu đó với hiệu năng cao. Nhiều game engine thương mại đã sử dụng ECS và trong vài thập kỷ qua, ECS ngày càng trở nên phổ biến. Điểm khá đặc biệt ở Bevy là phạm vi áp dụng các pattern này. Bevy dùng ECS ở _khắp mọi nơi_, kể cả ngoài những phần code có yêu cầu khắt khe về hiệu năng.

## Chữ E — Entities

**Entities là các object** trong game world của chúng ta. Chẳng hạn như người chơi, kẻ địch, túi đồ, buff, cây cối, công trình, camera, skybox, particle effect, v.v.

Bản thân một entity chỉ là một identifier và không chứa dữ liệu nào bên trong. Để có ích, entity cần được gắn với một hoặc nhiều [component](#Chữ%20C%20—%20Components). [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) là type dùng làm “identifier của entity”.

Bạn có thể spawn các entity “rỗng” như sau.

```rust
let entity: Entity = commands.spawn_empty().id();
```

Về mặt khái niệm, entity tương tự như “object” trong lập trình hướng đối tượng (object-oriented programming). Điểm khác biệt rõ rệt là bạn có thể _kết hợp nhiều phần để tạo nên một entity_ (composable). Bạn có thể thêm dữ liệu và hành vi mới cho entity bằng [component](#Chữ%20C%20—%20Components) và [system](#Chữ%20S%20—%20Systems).

> [!info]
> **Lưu ý về thuật ngữ** — Đôi khi, từ “entity” đứng riêng có thể gây mơ hồ. Nó có thể chỉ identifier (type `Entity`) hoặc chỉ toàn bộ “object” entity, bao gồm tất cả component và hành vi của nó. Theo quy ước, `Entity` thường chỉ ID, còn khi viết thường, “entity” thường chỉ “toàn bộ” game object.

<a name="Chữ C — Components"></a>

## Chữ C — Components

Một **component** là một phần dữ liệu có tính module mà bạn có thể tái sử dụng cho nhiều entity trong world. Trong Bevy, component chỉ là những type Rust thông thường implement trait [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html).

```rs
/// The grid-based location of a player, creature, or object in our game.
#[derive(Component)]
struct Location {
    x: u32,
    y: u32,
}

/// The color of an object in our game.
#[derive(Component)]
enum Color {
    Red,
    Green,
    Blue,
}

/// A "marker" component for entities that represents a player. This contains no data.
/// It behaves like a "tag" in the ECS / stores no data on the entity.
#[derive(Component)]
struct Player;
```

Bạn có thể thêm bao nhiêu component tùy ý vào một entity và kết hợp chúng theo bất kỳ cách nào. Mỗi entity có giá trị riêng cho từng component đó.

Bạn spawn các entity có sẵn component như sau.

```rs
fn spawn_entities(mut commands: Commands) {
    // Spawn an entity with only one component
    commands.spawn(Player);
    // Spawn an entity with multiple components
    commands.spawn((Player, Color::Red, Location { x: 0, y: 0 }));
}
```

Thông thường, bạn spawn entity bằng [Commands](../03%20Control%20Flow/05%20Commands.md). Commands đưa công việc vào hàng đợi để thực hiện sau. Bạn cũng có thể spawn entity ngay lập tức bằng [`World`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.World.html) (chúng ta sẽ tìm hiểu kỹ hơn về sự khác biệt này ở phần sau!).

<a name="Chữ S — Systems"></a>

## Chữ S — Systems

Các system tương tác với dữ liệu trong ECS và cập nhật dữ liệu đó. Theo mặc định, mỗi system chạy ở từng frame và cứ thế lặp lại trong một vòng lặp (cụ thể là trong một [Schedule](../04%20The%20Game%20Loop/03%20Schedules.md)). Trong Bevy, system là những function Rust thông thường. Chúng có thể lấy dữ liệu từ ECS, cập nhật dữ liệu, gọi API bên ngoài và làm bất cứ điều gì khác mà một function có thể làm.

```rs
fn my_system(mut entities: Query<&mut Location>) {
    for location in entities.iter_mut() {
        location.x += 1;
    }
}
```

> [!info]
> Các system trong Bevy dùng một kỹ thuật gọi là [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) để truy cập dữ liệu ECS. Bevy sẽ tự động điền dữ liệu cho các function parameter như [Query](03%20Resources,%20Queries%20và%20Commands.md#Queries) và [Res](03%20Resources,%20Queries%20và%20Commands.md#Resources) giúp bạn!

Các system thường truy cập entity và các component của chúng thông qua [Queries](03%20Resources,%20Queries%20và%20Commands.md#Queries). Chúng ta sẽ tìm hiểu về Queries trong chương tiếp theo.

Bevy thường tự động chạy các system song song. Bằng cách xem xét type của các function parameter, Bevy có thể tự xác định liệu việc chạy đồng thời hai system có an toàn hay không. Điều này đặc biệt quan trọng để tận dụng tối đa nhiều nhân CPU.

Ví dụ, giả sử bạn có một system hồi máu cho nhân vật bằng cách thay đổi component `Health` và một system khác quản lý lượng mana của nhân vật (chẳng hạn qua component `Mana`). Khi đó, Bevy biết rằng hai tập dữ liệu này _không giao nhau_ và có thể được cập nhật cùng lúc.

## So sánh ECS với database

ECS rất giống một “[in-memory database](https://en.wikipedia.org/wiki/In-memory_database)”, xét cả về cách triển khai lẫn mô hình logic. Các entity giống như những “row” trong database. ID [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) giống như một “primary key”. Các component giống như những “column”. Chúng ta có thể chạy query trên dữ liệu trong các “table” này. Nếu đã có kinh nghiệm làm việc với database, bạn có thể thấy cách so sánh này hữu ích. Dù vậy, bạn hoàn toàn có thể tận dụng tối đa Bevy ngay cả khi chưa từng làm việc với database!

## Vì sao dùng ECS?

Đến đây, có lẽ bạn đang tự hỏi tại sao phải mất công dùng cả một loạt cơ chế và khái niệm mới này? Game loop truyền thống có gì không ổn? Chẳng phải các mô hình game object đơn giản hơn sao?

Chúng tôi công nhận rằng những cách tiếp cận này có hiệu quả. Người ta có thể làm ra những game tuyệt vời bằng các cách đó và thực tế đã làm được rồi. Tuy nhiên, khi đặt ECS ở vị trí trung tâm của engine thay vì chỉ gắn thêm nó như một tính năng phụ, chúng ta có được những lợi ích đáng kể sau đây.

- **Ngay từ đầu, code bạn viết đã chạy nhanh và có khả năng mở rộng**
  - Hầu hết thao tác trong game đều có dạng “xét lần lượt từng object trong số này và thực hiện cùng một việc với chúng”. Nhờ [data locality](https://en.wikipedia.org/wiki/Locality_of_reference) tốt hơn, các kiến trúc ECS duyệt qua các object nhanh hơn nhiều khi thực hiện những thao tác này.
  - Với những engine không dùng ECS làm mặc định, bạn sẽ không được hưởng những lợi ích này hoặc phải refactor dữ liệu để dùng những API “fast path” dành riêng cho từng trường hợp. Trong Bevy, mọi thứ mặc định đều chạy nhanh với một API chung duy nhất.
- **Code của engine, game và thư viện đều trông giống nhau**
  - Vì Bevy dùng cùng một ECS API ở gần như mọi nơi (kể cả trong chính engine), ranh giới giữa “engine developer” và “app developer” không còn nữa. Bạn muốn biết một phần nào đó trong engine hoạt động ra sao? Hãy xem source code! Bạn sẽ thấy những pattern mà mình đã quen dùng trong code của app.
  - Nhờ vậy, việc [đóng góp](https://bevy.org/learn/contribute/) các bản sửa lỗi và tính năng cho Bevy trở nên dễ dàng hơn nhiều.
  - Điều này cũng giúp [hệ sinh thái thư viện bên thứ ba](https://bevy.org/assets/) phát triển mạnh mẽ, với khả năng phối hợp rất tốt giữa các thư viện. Điểm khác biệt duy nhất giữa một plugin bên thứ ba và một tính năng tích hợp sẵn của engine là chúng nằm trong repository nào!
- **Một mô hình dữ liệu nhất quán**
  - Tổ chức ứng dụng bằng một [kiến trúc module](../05%20Modular%20Architecture/01%20Kiến%20trúc%20module.md) thống nhất và linh hoạt.
  - Dùng cùng một bộ [dev tools](../08%20Development%20Practices/01%20Thực%20hành%20phát%20triển.md) để debug và kiểm tra mọi phần của game (kể cả bên trong engine).
  - Nhờ dùng chung cấu trúc dữ liệu, mọi phần sử dụng chúng đều tự động hưởng lợi từ các cải tiến và bản sửa lỗi.
  - Áp dụng cùng những pattern mạnh mẽ cho [control flow](../03%20Control%20Flow/01%20Control%20Flow.md) ở mọi nơi.

Bạn sẽ cần thời gian để học cách tận dụng _tất cả_ những gì một ECS hiện đại mang lại, nhưng ECS của Bevy thực sự rất dễ tiếp cận! Hãy bắt đầu thật đơn giản và chỉ đưa thêm khái niệm hay pattern mới vào khi có vấn đề cần giải quyết. Những kiến thức cơ bản rất dễ hiểu. Nếu từng dùng một engine “truyền thống”, bạn có thể bắt đầu bằng các pattern và cấu trúc phổ biến mà bạn đã quen dùng.

---

[← Giới thiệu](01%20Giới%20thiệu.md) · [Mục lục](../README.md) · [Resources, Queries và Commands →](03%20Resources,%20Queries%20và%20Commands.md) · [Bản gốc](https://bevy.org/learn/book/intro/the-three-letters/)
