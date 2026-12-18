---
aliases:
  - "Change Detection"
source: "https://bevy.org/learn/book/control-flow/change-detection/"
---

# Change Detection

Phát hiện thay đổi được tích hợp sẵn trong system component entity (ECS) của Bevy. Mỗi khi một [`Component`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html) hoặc [`Resource`](https://docs.rs/bevy/latest/bevy/prelude/trait.Resource.html) được sửa đổi, Bevy đánh dấu mục đó là đã thay đổi. Cơ chế này giúp tối ưu hiệu suất bằng cách tránh các tính toán không cần thiết khi không có thay đổi liên quan. Phát hiện thay đổi cũng có thể được sử dụng để kích hoạt các hành động phản ứng với các thay đổi, chẳng hạn như đồng bộ hóa dữ liệu giữa hai ngữ cảnh.

Trong phần này, chúng ta sẽ khám phá cách Bevy theo dõi các thay đổi và cách bạn có thể tận dụng tính năng này trong quy trình phát triển game của bạn.

## Lọc

Bạn có thể cấu hình query để lọc các entity trừ khi một số component nhất định đã được thay đổi.

Query filter [`Added<T>`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Added.html) phát hiện các instance component mới, có thể là component được thêm vào một entity hiện có, hoặc một entity mới với component đó được spawn. Điều này cũng được kích hoạt nếu một component được reinsert vào một entity đã có nó.

Query filter [`Changed<T>`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Changed.html) phát hiện khi một component đã được thay đổi. Việc thêm một component mới cũng được coi là "đã thay đổi" – nói cách khác, đây là một tập con của [`Added<T>`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Added.html).

```rust
// Detecting added components
fn detect_added_position(query: Query<Entity, Added<Position>>) {
    for entity in query.iter() {
        println!("Entity {:?} was just given a Position component", entity);
    }
}

// Detecting changed components.
fn detect_changed_position(query: Query<(Entity, &Position), Changed<Position>>) {
    for (entity, position) in query.iter() {
        println!("Entity {:?} position changed to {:?}", entity, position);
    }
}
```

Việc loại bỏ các component hoạt động khác biệt, hãy xem phần bên dưới.

## Kiểm tra thay đổi

Trong một số trường hợp, bạn có thể muốn biết xem các component của một entity có thay đổi hay không, nhưng đồng thời vẫn muốn truy cập tất cả các entity, kể cả những entity _chưa_ thay đổi.

Để truy cập immutable, bạn có thể dùng query parameter đặc biệt [`Ref<T>`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.Ref.html) thay cho `&`. Parameter này cung cấp hai method [`.is_changed()`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/trait.DetectChanges.html#tymethod.is_changed) và [`.is_added()`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/trait.DetectChanges.html#tymethod.is_added), lần lượt trả về true nếu component đã thay đổi hoặc vừa được thêm vào.

Với quyền truy cập mutable, bạn không cần làm gì đặc biệt để dùng các method phát hiện thay đổi. Khi gặp `&mut` trong query parameter, Bevy sử dụng type đặc biệt [`Mut<T>`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.Mut.html). Type này cũng hỗ trợ phát hiện thay đổi.

```rust
// Using Ref<T> for change detection with immutable access
fn check_position_changes(query: Query<(Entity, Ref<Position>)>) {
    for (entity, position) in query.iter() {
        if position.is_changed() {
            println!("Entity {:?} position changed to {:?}", entity, position);
        } else {
            println!("Entity {:?} position remained {:?}", entity, position);
        }
    }
}

// Using Mut<T> for change detection with mutable access
fn check_and_update_position(mut query: Query<(Entity, Mut<Position>)>) {
    for (entity, mut position) in query.iter_mut() {
        if position.is_changed() {
            println!("Entity {:?} position changed to {:?} before update", entity, *position);
            position.x += 1.0; // This will mark the component as changed
        }
    }
}
```

> [!info]
> Về hiệu năng, dùng query filter hay các method phát hiện thay đổi không có khác biệt đáng kể. Các query filter [`Added<T>`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Added.html) và [`Changed<T>`](https://docs.rs/bevy/latest/bevy/ecs/query/struct.Changed.html) khiến iterator bỏ qua những entity không thay đổi, nhưng không làm giảm số entity mà query lấy về.

## Resources

[`Res<T>`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Res.html) và [`ResMut<T>`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.ResMut.html) cung cấp các method [`.is_added()`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/trait.DetectChanges.html#tymethod.is_added) và [`.is_changed()`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/trait.DetectChanges.html#tymethod.is_changed) giống hệt như các component:

```rust
fn detect_changed_score(score: Res<Score>) {
    if score.is_changed() {
        println!("The score changed to {}", score.0);
    }
}
```

## Components đã bị gỡ

Phát hiện thay đổi hoạt động khác nhau đối với các component đã bị xóa, vì component (và có thể cả entity) không còn tồn tại!

Để phát hiện khi các component bị xóa, bạn có thể sử dụng parameter [`RemovedComponents`](https://docs.rs/bevy/latest/bevy/ecs/lifecycle/struct.RemovedComponents.html):

```rust
fn detect_removed_position(mut removed: RemovedComponents<Position>) {
    for entity in removed.read() {
        println!("Entity {:?} just lost its Position component", entity);
    }
}
```

> [!warning]
> Thông thường, việc sử dụng một [`OnRemove`](https://docs.rs/bevy/latest/bevy/ecs/component/trait.Component.html#adding-components-hooks) observer hoặc một component hook để phát hiện các lần xóa bỏ là lựa chọn tốt hơn. Việc này mang lại nhiều ưu điểm so với việc sử dụng [`RemovedComponents`](https://docs.rs/bevy/latest/bevy/ecs/lifecycle/struct.RemovedComponents.html):
>
> - Bạn có thể truy cập các giá trị của component đang bị loại bỏ.
> - [`RemovedComponents`](https://docs.rs/bevy/latest/bevy/ecs/lifecycle/struct.RemovedComponents.html) có thể bỏ sót việc loại bỏ component khi được sử dụng trong [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.FixedUpdate.html).

Bevy không cung cấp bất kỳ API nào để phát hiện khi các resource bị loại bỏ.

## Những thay đổi nào được phát hiện?

Change detection được kích hoạt khi bạn dereference một component hoặc resource theo cách cho phép ghi (mutable dereference). Cả [`Mut<T>`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/struct.Mut.html) và [`ResMut<T>`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.ResMut.html) đều implement `DerefMut` theo cách đánh dấu item là đã thay đổi.

Chỉ đọc component qua một mutable query hoặc đọc resource qua [`ResMut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.ResMut.html) sẽ _không_ kích hoạt change detection. Nhưng dereference component hoặc thực hiện mutable borrow thì có.

```rust
fn update_player_health(mut query: Query<(Entity, &mut Health), With<Player>>) {
    // Calling `.iter_mut()` does not, by itself, trigger change detection.
    for (entity, mut health) in query.iter_mut() {
        // Players at zero health will *NOT* be marked as changed here.
        if health.0 > 0.0 {
            // This marks the component as changed.
            health.0 -= 10;
        }
    }
}
```

Thay đổi một component sẽ _luôn_ kích hoạt change detection. Bevy không kiểm tra xem giá trị cũ có thực sự khác giá trị mới hay không. Nếu muốn tránh điều đó, bạn cần tự kiểm tra như sau.

```rust
fn update_player_health(mut query: Query<(Entity, &mut Health), With<Player>>) {
    for (entity, mut health) in query.iter_mut() {
        let new_health = (health.0 - 10.0).max(0.0);
        if health.0 != new_health {
            // This marks the component as changed.
            health.0 = new_health;
        }
    }
}
```

Bạn cũng có thể sử dụng các method trợ giúp như [`set_if_neq()`](https://docs.rs/bevy/latest/bevy/ecs/change_detection/trait.DetectChangesMut.html#method.set_if_neq) và các method tương tự để đơn giản hóa nhiệm vụ này. Các method trợ giúp này chỉ cập nhật component nếu giá trị mới khác (điều này yêu cầu rằng component phải hỗ trợ `PartialEq`).

```rust
fn update_player_health(mut query: Query<(Entity, &mut Health), With<Player>>) {
    for (entity, mut health) in query.iter_mut() {
        let new_health = (health.0 - 10.0).max(0.0);
        // This marks the component as changed if `new_health` is different.
        health.set_if_neq(Health(new_health));
    }
}
```

Change detection được áp dụng riêng cho từng system trong ECS. Một system sẽ thấy mọi thay đổi kể từ lần chạy gần nhất của nó. Điều này đúng cả với các system chỉ thỉnh thoảng mới chạy (chẳng hạn khi dùng [states](04%20States.md) hoặc [run conditions](03%20Bỏ%20qua%20một%20số%20System.md#Run%20Conditions)), nên bạn không cần lo “bỏ lỡ” thay đổi.

> [!info]
> Trong nội bộ, Bevy lưu trữ "đếm số tick của engine" với mỗi component và resource, đánh dấu lần cuối nó được cập nhật. Khi một system gọi `.is_changed()`, nó so sánh đếm số tick của component với đếm số tick của lần system cuối cùng được chạy.

Một điều cần lưu ý là độ trễ tiềm năng 1 frame, nếu system gây ra sự thay đổi chạy sau system kiểm tra thay đổi. Bạn có thể cần chú ý cách bạn [chạy các schedule](../04%20The%20Game%20Loop/03%20Schedules.md) hoặc sử dụng [chỉ định tường minh thứ tự chạy system](../04%20The%20Game%20Loop/03%20Schedules.md) để ngăn chặn điều này.

---

[← Xử lý lỗi](06%20Xử%20lý%20lỗi.md) · [Mục lục](../README.md) · [Events →](08%20Events.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/change-detection/)
