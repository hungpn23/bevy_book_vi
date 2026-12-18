---
aliases:
  - "Queries"
source: "https://bevy.org/learn/book/storing-data/queries/"
---

# Queries

Queries là công cụ chính để bạn tương tác với world của Bevy, giúp bạn đọc và ghi dữ liệu component trên các entity một cách hiệu quả. Nếu hình dung ECS là một database, query sẽ tạo một “view” đã lọc trên database ấy. Qua view đó, bạn có thể duyệt các component đã yêu cầu, tìm số “hàng” (`Entity`) tương ứng với từng phần tử hoặc lấy các component khớp với một giá trị `Entity` cụ thể.

Chúng ta đã nói sơ qua về query trong [phần giới thiệu](../01%20Introduction/01%20Giới%20thiệu.md) về Bevy. Nếu chưa đọc, bạn hãy xem lại phần đó. Nếu hoàn toàn mới làm quen với Bevy hoặc ECS, chúng tôi khuyên bạn nên bắt đầu từ đó trước khi đọc tiếp trang này.

## Cấu trúc của một Query

Để hiểu kỹ hơn cách query hoạt động, hãy xem cấu tạo của một `Query`. Type [`Query<D, F>`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html) có hai [generic type parameters](https://doc.rust-lang.org/book/ch10-01-syntax.html).

- `D`, phải thực hiện trait [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html), và
- `F`, phải thực hiện trait [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html).

`D` mô tả _“tôi cần truy cập dữ liệu nào”_, còn `F` mô tả _“tôi cần giới hạn các entity được trả về như thế nào”_. Query chỉ bao gồm những entity khớp với _tất cả_ điều kiện trong `D` _và_ `F`.

Khi chúng ta viết `Query<&Life, With<Player>>`, chúng ta đang cung cấp các generic này, đặt `D` thành `&Life` và `F` thành `With<Player>`, được ngăn cách bởi dấu phẩy. Bevy sử dụng thông tin trong các trait [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) và [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html) (cùng với super-trait [`WorldQuery`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.WorldQuery.html)) để tra cứu các component có type đúng trong world và cung cấp chúng cho system của bạn thông qua [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection).

Nếu không muốn lấy dữ liệu hoặc không muốn lọc, chúng ta có thể dùng `()`, tức ["unit type"](https://doc.rust-lang.org/core/primitive.unit.html) của Rust, thay cho `D` hoặc `F`.

Trong type `Query`, generic parameter `F: QueryFilter` mặc định là `()`. Thay vì viết rõ `Query<&Life, ()>` khi chúng ta không muốn lọc, chúng ta có thể bỏ qua parameter này và type `Query` của chúng ta vẫn hoạt động. Dạng query đơn giản này không có filter trông như `Query<&Life>`, và nó sẽ lấy tất cả các instance của component `Life` trong world.

Để truy cập nhiều hơn một component cùng lúc (hoặc thêm nhiều filter cùng lúc), chúng ta có thể kết hợp các type [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) hoặc [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html) bằng cách đặt chúng bên trong một [tuple](https://doc.rust-lang.org/rust-by-example/primitives/tuples.html) (chỉ cần nhúng chúng vào ngoặc đơn).

### Truy cập nhiều Component cùng lúc

Giả sử chúng ta có ba component: `Energy`, `Life`, và `Mana`.

Như đã trình bày ở trên, chúng ta có thể lấy danh sách tất cả các entity có component `Life` bằng `Query<&Life>`. Nhưng nếu chúng ta muốn xem cả `Life` và `Mana` của các entity cùng lúc thì sao?

Ta cần diễn đạt sao cho Bevy hiểu rằng generic `D` của `Query` phải bao gồm cả `&Life` lẫn `&Mana`. Bevy dùng cú pháp tuple cho việc này. Ta đặt tất cả các type muốn kết hợp vào trong ngoặc đơn. `&Life` trở thành `(&Life, &Mana)`. Thay tuple này vào generic `D`, ta được `Query<(&Life, &Mana)>`.

Chúng ta có thể lặp qua query này như sau:

```rust
#[derive(Component)]
struct Life {
    value: u32
}

#[derive(Component)]
struct Mana {
    value: u32
}

fn life_and_mana_system(query: Query<(&Life, &Mana)>){
    // This pattern is called "destructuring",
    // and is very convenient when working with queries.
    // Here, `life` has type `&Life` and `mana` has type `&Mana`.
    for (life, mana) in query.iter() {
        todo!();
    }
}
```

Khi dùng query có nhiều điều kiện như vậy, điểm mấu chốt là ở mỗi lượt duyệt query, ta truy cập component `Life` và `Mana` trên cùng một entity. Nhờ vậy, bạn có thể thao tác với từng entity như một thể thống nhất và liên hệ các thuộc tính của nó một cách linh hoạt mà vẫn hiệu quả.

Chúng ta có thể thêm nhiều component hơn vào tuple này để yêu cầu nhiều component cùng lúc, chẳng hạn như `Query<(&Life, &Mana, &Energy)>`. Tối đa 16 phần tử có thể được kết hợp theo cách này. Mặc dù điều này có vẻ đủ, nhưng Bevy hiện tại bị giới hạn bởi việc Rust chưa có [variadic generics](https://poignardazur.github.io/2025/06/07/report-on-variadics-rustweek/).

Cách này cũng áp dụng cho các điều kiện `QueryFilter`. Nếu đặt `F` là `(With<Life>, Without<Mana>)`, ta có thể viết `Query<&Energy, (With<Life>, Without<Mana>)>`. Nghĩa là “hãy lấy component energy của mọi entity có component life nhưng không có component mana”.

Kết hợp nhiều thuật ngữ trong các query của bạn như vậy nên là công cụ đầu tiên bạn tìm đến khi cố gắng triển khai các logic phức tạp hơn trong Bevy.

### Component tùy chọn

Đôi khi, bạn muốn chuyển từ logic mặc định "và", trong đó tất cả các component đều phải có mặt, sang logic "hoặc", trong đó bất kỳ component nào cũng có thể có mặt. Để làm điều này, bạn có thể sử dụng [`Option`](https://doc.rust-lang.org/core/option/enum.Option.html) và một vài type đặc biệt:

- `Query<Option<&Life>>`, cho một `Option` chứa giá trị component nếu có và không có gì nếu nó vắng mặt.
- `Query<AnyOf<(&Life, &Mana)>>` đóng vai trò wrapper cho nhiều type `QueryData` dạng `Option`.
- `Query<Has<Life>>`, trong đó chứa `true` nếu component có mặt, và `false` nếu component không có mặt.
- `Query<(), Or<(With<Life>, With<Mana>)>>` kết hợp các query filter bằng phép [`Or`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Or.html).
  - Dùng `()` ở field `QueryData` có nghĩa là query sẽ không lấy dữ liệu nào. Thông tin duy nhất bạn nhận được là query có chứa một entity cụ thể hay không.

Như bạn thấy, cách query dựa trên type của Bevy cho phép bạn diễn đạt những yêu cầu rất chi tiết và phức tạp! Nhưng đừng lo, hầu hết query của bạn sẽ khá đơn giản. Thông thường, bạn chỉ cần lấy vài phần dữ liệu với một filter đơn giản.

## Query Data dạng mutable và immutable

Chỉ đọc giá trị của các component của chúng ta thì không thực sự hữu ích; để thực sự triển khai gameplay, chúng ta cần thay đổi các giá trị đó!

Chúng ta có thể chuyển từ yêu cầu dữ liệu dạng “immutable” (chỉ đọc) sang “mutable” (đọc và ghi) bằng cách đổi `Query<&Life>` thành `Query<&mut Life>` (lần lượt đọc là “ref Life” và “ref mute Life”). Trong Rust, dấu và đứng một mình (`&`) biểu thị [reference](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) chỉ đọc, còn `&mut` dành cho mutable reference, nên khi đã quen với Rust bạn sẽ dễ nhớ cú pháp này.

Hãy cùng xem xét cách nó có thể trông như thế nào trong thực tế:

```rust
#[derive(Component)]
struct Poisoned;

#[derive(Component)]
struct Life {
    value: u32,
}

fn apply_poison(mut poisoned: Query<&mut Life, With<Poisoned>>) {
    // The `mut life` tells Rust that we want to mutate the Rust variable
    // and `.iter_mut` tells Bevy that we want to access the query data mutably,
    // rather than downgrading it to a read-only `&Life`
    for mut life in poisoned.iter_mut() {
        // Simply calling life.value -= 1 will underflow!
        life.value = life.value.saturating_sub(1);
    }
}
```

> [!info]
>
> Bạn có thể đưa nhiều query vào cùng một system để truy cập dữ liệu component linh hoạt hơn. Nhưng khi Bevy cung cấp các mutable reference đến dữ liệu component trong safe Rust, làm cách nào nó bảo đảm người dùng không gây ra hành vi không xác định do vi phạm quy tắc cấm [mutable aliasing](https://doc.rust-lang.org/rust-by-example/scope/borrow/alias.html)?
>
> Để ngăn tình huống này, Bevy kiểm tra [`Access`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Access.html) của từng system parameter trong mỗi system và sẽ panic nếu phát hiện khả năng xung đột.
>
> Các system parameter xung đột khi chúng truy cập những phần dữ liệu có giao nhau và ít nhất một lượt truy cập là mutable. Để tránh xung đột, hãy bảo đảm có thể chứng minh các phần dữ liệu được truy cập không giao nhau. [`Without`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Without.html) rất hữu ích trong trường hợp này.
>
> Nếu bạn gặp vấn đề này, bạn sẽ được chuyển đến trang lỗi [B0002](https://bevy.org/learn/errors/b0002/), nơi có lời khuyên về cách khắc phục và tránh vấn đề này.
>

Khi đổi các phần tử [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) từ `&Life` sang `&mut Life`, ta thay đổi type của [query item](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html#associatedtype.Item) được trả về. Type của object chúng ta nhận được khi duyệt query cũng thay đổi theo. `Query<&Life>` tương ứng với `&Life`, cho phép ta trực tiếp đọc dữ liệu trong world mà không được sửa. Tuy nhiên, có thể bạn đã nhận thấy `Query<&mut Life>` trả về một [`Mut<Life>`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.Mut.html). Vì sao vậy?

[smart pointer](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html) này bọc một `&mut T` và cho phép Bevy tự động phát hiện thay đổi. Chúng ta sẽ tìm hiểu sâu hơn trong chương về [change detection](../03%20Control%20Flow/07%20Change%20Detection.md), nhưng có một điều hữu ích bạn nên biết ngay là cả [`Changed`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Changed.html) và [`Added`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Added.html) đều là query filter.

## Truy cập dữ liệu trên các Entity cụ thể

Trong khi nhiều system sẽ hoạt động bằng cách chỉ lặp qua từng entity trong một query, thì việc tra cứu (và có thể biến đổi) dữ liệu của một entity cụ thể thường hữu ích.

Bạn có thể làm việc này nhanh chóng và dễ dàng bằng [`Query::get`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.get) và phiên bản mutable tương ứng là [`Query::get_mut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.get_mut). Cả hai đều tuân theo query data và query filter của query mà bạn gọi chúng trên đó, nên chúng là những công cụ rất mạnh.

Đương nhiên, điều này đặt ra câu hỏi: chúng ta lấy [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) identifier ở đâu? Cách đơn giản nhất là ghi lại nó khi spawn một entity.

```rust
#[derive(Resource)]
struct SelectedEntity(Entity);

fn spawn_selected_entity(mut commands: Commands, mut selected_entity: ResMut<SelectedEntity>) {
    // .id() records the allocated identifier of the entity that is about to be spawned
    let selected_entity_id = commands.spawn(Name::new("Throckmorton")).id();
    selected_entity.0 = selected_entity_id;
}

fn print_selected_entity_name(query: Query<&Name>, selected_entity: Res<SelectedEntity>) {
    if let Ok(name) = query.get(selected_entity.0){
        info!("{name} is selected.");
    } else {
        warn!(
            "Selected entity {} has been despawned, or does not have a Name component",
            selected_entity.0
        );
    }
}
```

Như ví dụ này cho thấy, bạn có thể lưu các `Entity` identifier đã lấy được vào bên trong các component hoặc resources, tạo ra các kết nối linh hoạt giữa các entities và các bảng tra cứu. Bên trong Bevy, mẫu này được kết hợp với [hooks](../03%20Control%20Flow/09%20Vòng%20đời%20của%20Component.md) để trở nên vững chắc hơn và được cung cấp cho người dùng dưới dạng [relations](07%20Relations.md).

Một cách phổ biến khác để lấy [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) là tận dụng việc type này implement [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html). Nhờ vậy, bạn có thể xác định identifier của từng entity trong các query mà bạn đang duyệt.

```rust
#[derive(Component)]
struct Enemy;

// Note: `Entity` is the correct form of QueryData: no `&`!
fn despawn_all_enemies(enemies: Query<Entity, With<Enemy>>, mut commands: Commands) {
    for enemy_entity in enemies.iter() {
        commands.entity(enemy_entity).despawn();
    }
}
```

## Làm việc với Singleton Entities

Đôi khi, bạn có thể cần các query chỉ khớp với một entity duy nhất. Điều này có thể là một player, mặt trời, hoặc một thứ trừu tượng hơn như camera của bạn.

Mặc dù bạn có thể lặp qua một query có độ dài một, điều này có thể gây khó hiểu khi đọc và cảm thấy hơi ngớ ngẩn. Để làm việc với các mẫu này thoải mái hơn, Bevy cung cấp hai công cụ: [`Query::single`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.single) và system parameter [`Single`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Single.html). Hãy thử viết cùng một system đơn giản theo cả ba cách.

```rust
#[derive(Component)]
struct Life {
    value: u32
}

fn kill_player_when_dead_query_iter(player_query: Query<(Entity, &Life), With<Player>>, mut commands: Commands) {
    for (player_entity, player_life) in player_query.iter() {
        if player_life.value == 0 {
            commands.entity(player_entity).despawn();
        }
    }
}

fn kill_player_when_dead_query_single(player_query: Query<(Entity, &Life), With<Player>>, mut commands: Commands) {
    let Ok((player_entity, player_life)) = player_query.single() else {
        // We could instead use the ? operator and return an error;
        // see the error handling chapter
        return;
    };

    if player_life.value == 0 {
        commands.entity(player_entity).despawn();
    }
}

// This system will be skipped unless there is exactly one matching player entity
// so there's no need to handle the error case in the system
fn kill_player_when_dead_query_single(player: Single<(Entity, &Life), With<Player>>, mut commands: Commands) {
    // We have to dereference out of the Single smart pointer
    // before we can use destructuring assignment to access the individual components
    let (player_entity, player_life): (Entity, &Life) = *player;

    if player_life.value == 0 {
        commands.entity(player_entity).despawn();
    }
}
```

[`Query::single`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.single) trả về một [`QuerySingleError`](https://docs.rs/bevy/latest/bevy/ecs/query/enum.QuerySingleError.html), cho phép bạn kiểm tra xem có bao nhiêu entity khớp với query — không có, đúng một hay nhiều hơn một.

Để thảo luận thêm về [`Single`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Single.html) và cách nó hoạt động, vui lòng xem chương [xử lý lỗi](../03%20Control%20Flow/06%20Xử%20lý%20lỗi.md). Tương tự, hãy xem chương [resources](06%20Resources.md) trong cuốn sách này để thảo luận về việc lựa chọn giữa sử dụng một entity đơn lẻ hoặc một resource.

## Truy cập nhiều phần tử từ cùng một Query

Ngược lại, đôi khi bạn có một query và cần truy cập nhiều phần tử của nó cùng lúc. Cách dễ nghĩ đến nhất là gọi [`Query::get`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.get) nhiều lần trên cùng query đó. Cách này hoạt động với quyền chỉ đọc, nhưng khi dùng [`Query::get_mut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.get_mut) thì borrow checker sẽ báo lỗi. Xét cho cùng, chỉ dựa vào type signature, nó không thể biết được bạn có đang truy cập dữ liệu của cùng một entity hai lần hay không!

Để hỗ trợ việc này, Bevy cung cấp hai method đặc biệt hữu ích trên [`Query`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html).

- [`Query::get_many_mut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.get_many_mut): Lấy nhiều entity theo [`Entity`](https://docs.rs/bevy/latest/bevy/ecs/entity/struct.Entity.html) id của chúng, các id này phải là duy nhất.
  - Có ích cho các việc như va chạm.
- [`Query::iter_combinations_mut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Query.html#method.iter_combinations_mut): Lặp qua từng cặp, bộ ba, hoặc các tổ hợp khác của các mục query.
  - Tuyệt vời cho các mô phỏng trọng lực!

## Vô hiệu hóa Entities

Đôi khi, bạn có thể muốn ẩn hoặc vô hiệu hóa một entity mà không cần gọi despawn cho nó. Mặc dù việc chỉ đặt [`Visibility`](https://docs.rs/bevy/latest/bevy/camera/visibility/enum.Visibility.html) có thể hoạt động tốt, nhưng nó sẽ không ngăn các hiệu ứng gameplay.

Bevy cung cấp component [`Disabled`](https://docs.rs/bevy/latest/bevy/ecs/entity_disabling/struct.Disabled.html) hoạt động bằng cách ẩn các entity có component này khỏi các query trừ khi component [`Disabled`](https://docs.rs/bevy/latest/bevy/ecs/entity_disabling/struct.Disabled.html) được cho phép một cách tường minh (như thông qua [`With`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.With.html), [`Has`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Has.html) hoặc [`Allow`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Allow.html)).

Cơ chế này đóng vai trò như một [default query filter](https://docs.rs/bevy/latest/bevy/ecs/entity_disabling/struct.DefaultQueryFilters.html), thêm vào mỗi query một filter mà bạn có thể ghi đè. Bạn thậm chí có thể thêm component riêng để vô hiệu hóa entity. Cách này hữu ích khi bạn muốn thể hiện rõ _lý do_ vô hiệu hóa các entity đó.

## Làm việc với các Query phức tạp

Trong các dự án thực tế, các query có thể trở nên khá phức tạp! Do đó, người dùng Bevy thường tắt [lint `type_complexity` của `clippy`](https://rust-lang.github.io/rust-clippy/master/index.html#type_complexity) hoàn toàn. Tuy nhiên, ngay cả khi không còn các đường nét đỏ, việc làm việc với các type phức tạp có thể gây khó chịu và khó tái sử dụng.

Bevy cung cấp ba công cụ tốt cho việc này, mỗi cái có một ngách riêng:

- [Type Aliases](https://doc.rust-lang.org/reference/items/type-aliases.html)
  - Giảm thiểu việc gõ phím và độ phức tạp nhận thức.
  - Nhanh chóng và dễ dàng để định nghĩa.
  - Đơn giản và linh hoạt.
  - Không có chức năng bổ sung.
- Các type [`QueryData`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryData.html) / [`QueryFilter`](https://docs.rs/bevy/latest/bevy/ecs/query/trait.QueryFilter.html) tùy chỉnh
  - Macro derive giúp điều này trở nên dễ dàng!
  - Định nghĩa các method tùy chỉnh trên struct hoặc trên item type được sinh ra.
  - Bỏ qua giới hạn tiêu chuẩn 16 phần tử của các thuật ngữ mà không cần lồng tuple.
  - Nổi bật hơn về khả năng kết hợp so với một [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html).
- Các type [`SystemParam`](https://docs.rs/bevy/latest/bevy/ecs/system/trait.SystemParam.html) tùy chỉnh
  - Macro derive rất tuyệt cho các trường hợp đơn giản.
  - Kết hợp dữ liệu từ nhiều query, hoặc từ các query cùng với các resource khác.
  - Các method tùy chỉnh có thể được sử dụng để đóng gói các logic phức tạp.
  - Đôi khi được cung cấp bởi các thư viện bên thứ ba để thuận tiện hơn.

---

[← World](04%20World.md) · [Mục lục](../README.md) · [Resources →](06%20Resources.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/queries/)
