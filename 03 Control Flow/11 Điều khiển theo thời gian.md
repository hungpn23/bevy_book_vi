---
aliases:
  - "Time-based Controls"
source: "https://bevy.org/learn/book/control-flow/time-controls/"
---

# Điều khiển theo thời gian

Thời gian là công cụ cốt lõi mà hầu hết game đều sử dụng theo cách này hay cách khác. Nó hữu ích trong gần như mọi tình huống. Hệ thống kỹ năng ư? Có thời gian hồi chiêu và thời gian thi triển. Các trận đấu trực tuyến ư? Thường có thời lượng cố định để trận đấu cuối cùng cũng kết thúc. Lượt của người chơi hoặc NPC ư? Có thể cần giới hạn thời gian mỗi lượt để những người khác không phải chờ mãi.

Hầu hết các trường hợp này liên quan đến việc đếm ngược một khoảng thời gian nhất định hoặc kiểm tra lượng thời gian đã trôi qua tại một thời điểm cụ thể. Bevy cung cấp các công cụ cho cả hai mục đích này, cụ thể là [`Timer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Timer.html) và [`Stopwatch`](https://docs.rs/bevy/latest/bevy/time/struct.Stopwatch.html). Một `Timer` sẽ chuyển sang state "hoàn thành" khi độ dài thời gian của nó đã kết thúc. Trong khi đó, một `Stopwatch` sẽ đơn giản theo dõi lượng thời gian đã trôi qua kể từ khi nó được tạo ra.

Đây là hai công cụ đơn giản nhưng vô cùng hữu ích; tuy nhiên, Bevy cung cấp nhiều tính năng hơn nữa để cấu trúc các system của bạn và thậm chí tương tác với `Commands`. Chúng ta sẽ đi sâu vào chi tiết những tính năng đó ở phần dưới của trang này, nhưng hiện tại hãy cùng làm quen một chút với `Timer` và `Stopwatch`.

> [!info]
>
> ## Phân biệt Time và các công cụ điều khiển thời gian
>
> Trang này mô tả các công cụ mà Bevy cung cấp để tương tác với thời gian. Tuy nhiên, trang này không quy định cách thiết lập thời gian trong Bevy hay cách bạn nên sử dụng thời gian. Chúng tôi cũng sẽ không đi sâu vào chi tiết khi sử dụng các công cụ này bên trong các schedule khác nhau, cũng như cách kết quả của các công cụ này thay đổi dựa trên phiên bản thời gian mà chúng tuân theo.
>
> Để tìm hiểu cách Bevy thiết lập thời gian và các biến thể của nó, hãy xem [trang Time](../04%20The%20Game%20Loop/04%20Time.md) trong chương Game Loop. Để biết thêm về schedule, hãy xem [trang Schedules](../04%20The%20Game%20Loop/03%20Schedules.md) cũng trong chương Game Loop. Bạn cũng nên đọc lại các trang [Systems](02%20Systems.md) và [Bỏ qua một số System](03%20Bỏ%20qua%20một%20số%20System.md) ở phần trên của chương này vì [mục Điều kiện chạy System dựa trên Timer](11%20Điều%20khiển%20theo%20thời%20gian.md#Điều%20kiện%20chạy%20System%20dựa%20trên%20Timer) có liên hệ chặt chẽ với nội dung hai trang đó.
>

## Timers

Công cụ dựa trên thời gian đơn giản nhất mà Bevy cung cấp là [`Timer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Timer.html). Chúng cho phép bạn theo dõi một khoảng thời gian và xác định khi nào nó kết thúc. Tuy nhiên, `Timer` không phải là một component: bạn không thể trực tiếp thêm một `Timer` vào một entity. Thay vào đó, `Timer` được thiết kế để được gói bên trong các component đơn giản.

```rust
// A simple component that holds a `Timer` for the
// cool-down of an ability.
#[derive(Component)]
struct AbilityTimer {
    timer: Timer,
}
```

Hơn nữa, `Timer` không có logic nội tại: chúng không tự cập nhật, cũng không có cách nào nội tại để thêm các callback như "khi hoàn thành". Bạn phải chỉ định rằng một `Timer` nên được cập nhật bằng method [`Timer::tick`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.tick). method `tick` cũng yêu cầu chỉ định một khoảng thời gian (một giá trị [`Duration`](https://doc.rust-lang.org/std/time/struct.Duration.html)) sẽ được sử dụng để tiến triển `Timer`.

```rust
fn update_ability_timer(mut query: Query<&mut AbilityTimer>) {
    for mut ability_timer in query.iter_mut() {
        ability_timer.timer.tick(Duration::from_secs(1));
    }
}
```

> [!warning]
>
> ### Cập nhật Timer đều đặn
>
> Tùy vào nơi bạn gọi `tick` cho `Timer`, bạn có thể thấy timer chạy không đều hoặc không đúng như mong đợi. Điều này có thể phụ thuộc vào [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Schedule.html) chứa system gọi `tick`. Các system trong schedule [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html) chạy mỗi frame. Vì vậy, nếu mỗi lần tick bạn truyền cho `Timer` một giá trị `Duration` là 1 giây thì timer có thể tiến tới 60 giây trong một giây thực khi game chạy ở tốc độ 60 frame mỗi giây.
>
> Điều này được gọi là "bước thời" (time-step), và tùy thuộc vào cách bạn sử dụng `Timer`, nó có thể làm thay đổi nghiêm trọng game của bạn. Giải pháp nhanh chóng là sử dụng khoảng thời gian giữa các frame (còn được gọi là [delta time](https://en.wikipedia.org/wiki/Delta_timing)) làm lượng cần thiết để tiến triển một `Timer` cho mỗi `tick`. Điều này có thể thực hiện bằng cách truy cập resource [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) như một system parameter và sử dụng method [`Time::delta`](https://docs.rs/bevy/latest/bevy/time/struct.Time.html#method.delta) để lấy giá trị `tick`.
>
> Tuy nhiên, đôi khi cách giải quyết không đơn giản như vậy. Nếu muốn tìm hiểu thêm về “time-step” và cách Bevy xử lý thời gian, chúng tôi khuyên bạn nên đọc [trang Time](../04%20The%20Game%20Loop/04%20Time.md) trong chương Game Loop.
>

### Tạo Timers

Khi tạo một `Timer`, bạn phải chỉ định hai giá trị là khoảng thời gian (dưới dạng [`Duration`](https://doc.rust-lang.org/std/time/struct.Duration.html) hoặc số giây kiểu `f32`) và một [`TimerMode`](https://docs.rs/bevy/latest/bevy/time/enum.TimerMode.html). Khoảng thời gian cho biết `Timer` hoạt động trong bao lâu, còn `TimerMode` quyết định `Timer` chỉ chạy một lần ([`TimerMode::Once`](https://docs.rs/bevy/latest/bevy/time/enum.TimerMode.html#variant.Once)) hay sẽ lặp lại khi chạy xong ([`TimerMode::Repeating`](https://docs.rs/bevy/latest/bevy/time/enum.TimerMode.html#variant.Repeating)).

```rust
// A new timer that will expire after 5 seconds
Timer::new(Duration::from_secs(5), TimerMode::Once);

// A new timer specifying a duration in seconds
Timer::from_seconds(3.0, TimerMode::Once);
```

Hai `Duration` được lưu trữ khi một `Timer` được tạo lần đầu. `Duration` đầu tiên lưu độ dài của `Timer` (tức là giá trị chúng ta đã truyền khi tạo Timer), trong khi `Duration` thứ hai lưu lượng thời gian đã trôi qua kể từ khi Timer bắt đầu. Chúng ta có thể truy cập cả hai giá trị Duration này bằng các method [`Timer::remaining`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.remaining) và [`Timer::elapsed`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.elapsed). Nếu chúng ta chỉ cần các giá trị thời gian thực tế từ những thứ này, chúng ta có thể sử dụng [`Timer::remaining_secs`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.remaining_secs) và [`Timer::elapsed_secs`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.elapsed_secs) để nhận các giá trị `f32` thay vì một giá trị Duration.

```rust
fn ability_timer(ability_query: Query<(&Ability, &AbilityTimer)>) {
    for (ability, timer) in ability_query.iter() {
        let remaining_time = timer.remaining_secs();
        if remaining_time == 0.0 {
            // Indicate an ability is ready!
            println!("Ability {} is ready!", ability);
        } else {
            // Display the time remaining until the ability is ready.
            println!("Ability {} will be ready in {} seconds.", ability, remaining_time);
        }
    }
}
```

### Thay đổi thuộc tính của Timer

Sau khi tạo `Timer`, bạn vẫn có thể thay đổi các giá trị của nó, thậm chí tạm dừng nếu có việc cần ngắt timer. Mỗi `Timer` cung cấp một số method cho phép thay đổi cách nó hoạt động.

Ví dụ, khi người chơi tạm dừng game, bạn có thể muốn tạm dừng mọi `Timer` đang chạy. Bạn có thể gọi [`Timer::pause`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.pause) bằng cách truy cập mutable vào component chứa `Timer`. Khi người chơi tiếp tục game, chỉ cần gọi [`Timer::unpause`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.unpause) để timer chạy tiếp từ lúc tạm dừng.

```rust
fn pause_ability_timers(mut timer_query: Query<&mut AbilityTimer>) {
    for mut ability_timer in timer_query.iter_mut() {
        ability_timer.timer.pause();
    }
}

fn unpause_ability_timers(mut timer_query: Query<&mut AbilityTimer>) {
    for mut ability_timer in timer_query.iter_mut() {
        ability_timer.timer.unpause();
    }
}
```

Khi bạn gọi `pause` trên một `Timer`, giá trị `Duration` biểu thị thời gian đã trôi qua sẽ không tăng trong lúc `Timer` tạm dừng. Ta cũng có thể kiểm tra xem một `Timer` có đang tạm dừng hay không. Method [`Timer::is_paused`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.is_paused) trả về một giá trị `bool` cho biết `Timer` có đang tạm dừng hay không.

```rust
fn check_ability_timer(
    mut timer_query: Query<&mut AbilityTimer>,
    pause_state: Res<GamePauseState>,
) {
    for mut ability_timer in timer_query.iter_mut() {
        if ability_timer.timer.is_paused() && pause_state == false {
            ability_timer.timer.unpause();
        }
    }
}
```

Chúng ta cũng có thể thay đổi cách hoạt động của một `Timer`. Giả sử người chơi đã mở khóa một power up và khả năng của họ bắt đầu tự động tái tạo sau mỗi lần sử dụng. Thay vì phải tạo một timer riêng cho khả năng, chỉ cần thay đổi `TimerMode` thành chế độ lặp lại bằng [`Timer::set_mode`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.set_mode).

```rust
fn on_ability_upgrade(
    mut ability_upgrade: Single<&mut AbilityTimer, With<AbilityUpgrade>>
) {
    *ability_upgrade.timer.set_mode(TimerMode::Repeating);
}
```

Bạn có thể tự ghi đè từng giá trị `Duration` mà `Timer` theo dõi. Method [`Timer::set_elapsed`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.set_elapsed) điều chỉnh thời gian đã trôi qua về giá trị mong muốn, còn [`Timer::set_duration`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.set_duration) cho phép thay đổi tổng khoảng thời gian mà `Timer` sẽ theo dõi. Các method này có thể hữu ích khi bạn muốn thêm buff hoặc debuff cho người chơi hay kẻ địch tùy vào tình huống họ gặp hoặc hành động họ thực hiện.

```rust
fn alter_ability(mut ability_timer: Single<&mut AbilityTimer, With<Ability>>) {
    // Reward the player with nearly unlimited ability use!
    *ability_timer.timer.set_duration(Duration::from_secs(1));
    // Or punish them by effectively taking the ability away.
    *ability_timer.timer.set_duration(Duration::from_secs(10000));
}
```

### Khi Timer chạy hết thời gian

Một khi `Timer` đạt đến thời gian của nó, nó sẽ được đặt vào state "hoàn thành" và sẽ duy trì state "hoàn thành" trừ khi nó được reset hoặc thay thế bằng một `Timer` mới. Chúng ta có thể kiểm tra xem một `Timer` có "hoàn thành" hay không bằng method [`Timer::is_finished`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.is_finished). method này sẽ trả về một giá trị `bool` đơn giản chỉ ra xem `Timer` có hoàn thành hay không.

Lấy một ví dụ, hãy xem xét một kịch bản lấy cảm hứng từ Cookie Clicker. Chúng ta muốn tự động nhấp vào một chiếc bánh quy ở khoảng thời gian được thiết lập, điều này sẽ làm tăng tổng số lượng chiếc bánh quy mà người chơi sở hữu. Chúng ta sẽ tạo một component `AutomaticCookieClick` chứa một `Timer` để theo dõi tần suất tự động nhấp cần thiết.

```rust
// A resource to track how many cookies the player has
#[derive(Resource)]
struct Cookies(u64);

// A source of automatic cookie clicks
#[derive(Component)]
struct AutomaticCookieClick {
    // This should be initialized as a repeating timer
    // ensuring it automatically resets
    timer: Timer,
    resources_gained: u64,
}

// A system that automatically clicks cookies based
// on the `AutomaticCookieClick` timer
fn automatically_click_cookies(
    mut cookies: ResMut<Cookies>,
    mut query: Query<&mut AutomaticCookieClick>,
    time: Res<Time>,
) {
    let delta_time = time.delta();

    for mut cookie_clicker in query.iter_mut() {
        cookie_clicker.timer.tick(delta_time);
        if cookie_clicker.timer.just_finished() {
            cookies.0 += cookie_clicker.resources_gained;
        }
    }
}
```

Có thể còn những trường hợp bạn muốn kết thúc `Timer` ngay lập tức. Tiếp tục ví dụ của chúng ta, có lẽ người chơi muốn tự mình nhấp vào chiếc bánh quy? Nếu chúng ta muốn liên kết các cú nhấp chuột của người chơi vào `Timer`, chúng ta có thể sử dụng method [`Timer::finish`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.finish) để kết thúc `Timer` và thêm một chiếc bánh quy.

```rust
// See if the player has manually clicked a cookie
fn player_click(
    mut query: Query<&mut AutomaticCookieClick>,
    player_input: Res<ButtonInput<MouseButton>>,
) {
    if player_input.just_pressed(MouseButton::Left) {
        for mut cookie_clicker in query.iter_mut() {
            cookie_clicker.timer.finish();
        }
    }
}
```

Tuy nhiên, còn hai method nữa có thể hữu ích tùy từng tình huống. [`Timer::almost_finish`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.almost_finish) sẽ cho `Timer` tiến đến khi chỉ còn 1 nano giây. Điều này hữu ích khi bạn cần một hành động dựa trên `Timer` diễn ra ngay mà không phải chờ hết khoảng thời gian `set_duration` của timer trong tick đầu tiên.

Chúng ta có thể dùng method này trong ví dụ trên để bảo đảm input của người chơi tương tác đúng với `Timer`. Nếu không chủ động sắp xếp system `player_click` chạy trước system `automatically_click_cookies`, có thể input của người chơi sẽ làm `Timer` kết thúc sau khi system `automatically_click_cookies` đã chạy xong. Một cách tránh tình huống này là dùng [`Timer::almost_finish`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.almost_finish) để cho `Timer` tiến lên nhưng chưa kết thúc hẳn. Nhờ vậy, system `automatically_click_cookies` luôn phát hiện được thời điểm `Timer` kết thúc.

```rust
fn player_click(
    mut query: Query<&mut AutomaticCookieClick>,
    player_input: Res<ButtonInput<MouseButton>>,
) {
    if player_input.just_pressed(MouseButton::Left) {
        for mut cookie_clicker in query.iter_mut() {
            // Change `finish` to `almost_finish`
            cookie_clicker.timer.almost_finish();
        }
    }
}
```

Hơn nữa, method [`Timer::times_finished_this_tick`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.times_finished_this_tick) sẽ trả về một giá trị `u32` đại diện cho số lần một `Timer` hoàn thành trong `tick` vừa qua. Hãy nhớ rằng mỗi [`Timer::tick`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.tick) đều phải được tiến triển bằng một giá trị `Duration`, có nghĩa là một `tick` có thể tiến triển một `Timer` vượt quá tổng thời gian dài của nó. Tuy nhiên, các `Timer` không lặp lại sẽ chỉ trả về 0 hoặc 1 từ method này.

Để tổng kết ví dụ Cookie Clicker của chúng ta, hãy tạo một boost tăng số lượng cookie nhận được mỗi lần click và sử dụng [`Timer::times_finished_this_tick`](https://docs.rs/bevy/latest/bevy/time/struct.Timer.html#method.times_finished_this_tick) để in ra thông tin này cho người chơi.

```rust
// A bool value that indicates whether the cookie boost is active
#[derive(Resource)]
struct CookieBoost(pub bool);

fn automatically_click_cookies(
    mut cookies: ResMut<Cookies>,
    mut query: Query<&mut AutomaticCookieClick>,
    time: Res<Time>,
    boost: Res<CookieBoost>,
) {
    let delta_time = time.delta();

    for mut cookie_clicker in query.iter_mut() {
        if boost.0 {
            let cookie_boost = 10;
            cookie_clicker.timer.tick(Duration::from_secs(cookie_boost) * delta_time);
            if cookie_clicker.timer.just_finished() {
                cookies.0 += cookie_clicker.resources_gained * cookie_clicker.timer.times_finished_this_tick();
                println!(
                    "Cookie Explosion! {}x Multiplier!",
                    cookie_clicker.timer.times_finished_this_tick()
                );
            }
        } else {
            cookie_clicker.timer.tick(delta_time);
            if cookie_clicker.timer.just_finished() {
                cookies.0 += cookie_clicker.resources_gained;
            }
        }
    }
}
```

## Stopwatches

Có thể có vẻ như [`Timer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Timer.html) và [`Stopwatch`](https://docs.rs/bevy/latest/bevy/time/struct.Stopwatch.html) là hai công cụ riêng biệt, tuy nhiên chúng thực chất lại có mối liên hệ chặt chẽ. Điều này là vì một `Timer` chứa một `Stopwatch` và `Stopwatch` này sẽ tự động dừng hoặc được đặt lại sau một khoảng thời gian cụ thể đã qua. `Duration` mà chúng ta truyền vào khi tạo ra một `Timer` chỉ là khoảng thời gian mà Stopwatch sẽ chạy.

Với những gì vừa tìm hiểu, bạn sẽ thấy cách dùng `Stopwatch` khá giống `Timer`. Ta vẫn cần tick `Stopwatch` theo một khoảng thời gian `Duration`, vẫn có thể gọi `pause` trên `Stopwatch` và vẫn có thể thay đổi các giá trị của `Stopwatch`. Tuy nhiên, ta không thể lấy khoảng thời gian “còn lại” hay cho một `Stopwatch` “chạy xong”, vì `Stopwatch` không bị giới hạn bởi một khoảng thời gian định trước. Do đó, hãy cẩn thận khi dùng `Stopwatch`. Nó sẽ không tự dừng trừ khi component chứa `Stopwatch` bị gỡ hoặc entity chứa component ấy bị despawn.

```rust
#[derive(Resource)]
struct MatchTimeCounter {
    stopwatch: Stopwatch,
    ...
}

// System to create the match timer
fn create_match_timer(mut commands: Commands) {
    commands.insert_resource(MatchTimeCounter {
        stopwatch: Stopwatch::new(),
        ...
    });
}

// System to tick the match timer
fn tick_match_timer(
    mut match_time: ResMut<MatchTimeCounter>,
    time: Res<Time>,
) {
    match_time.stopwatch.tick(time.delta());
}

// System to pause the match timer
fn pause_match(mut match_time: ResMut<MatchTimeCounter>) {
    match_time.stopwatch.pause();
}

// System to end the match after 5 minutes
fn end_match(
    mut commands: Commands,
    mut match_time: ResMut<MatchTimeCounter>
) {
    let match_time_length = match_time.stopwatch.elapsed();
    if match_time_length > Duration::from_mins(5) {
        commands.remove_resource::<MatchTimeCounter>();
    }
}
```

<a name="Điều kiện chạy System dựa trên Timer"></a>

## Điều kiện chạy System dựa trên Timer

Bạn còn có thể dùng timer ở nhiều nơi ngoài component. Bevy có sẵn một số [system conditions](https://docs.rs/bevy/latest/bevy/time/common_conditions/index.html) dùng thời gian và timer để kiểm soát thời điểm chạy system. Ví dụ, run condition [`on_timer`](https://docs.rs/bevy/latest/bevy/time/common_conditions/fn.on_timer.html) sẽ kích hoạt system định kỳ theo khoảng thời gian [`Duration`](https://doc.rust-lang.org/std/time/struct.Duration.html) đã chỉ định.

```rust
#[derive(Component)]
struct Building {
    building_timer: Timer,
    ...
}

fn tick_buildings(query: Query<&mut Building>){
   for mut building in query.iter_mut(){
      building.timer.tick();
   }
}

App::new()
  .add_systems(Update, tick_buildings.run_if(on_timer(Duration::from_secs(5))));
```

Timer dùng làm điều kiện chạy system sẽ tự động tick theo một khoảng thời gian nhất định, thường theo tốc độ [`Time::relative_speed`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html#method.relative_speed). Tùy vào [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Schedule.html) chứa các run condition này, Bevy có thể dùng những giá trị [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) khác nhau để tính mức tăng ở mỗi tick. Ví dụ, khi dùng trong schedule có fixed time, Bevy sẽ tự động dùng delta time của [`Time<Fixed>`](https://docs.rs/bevy/latest/bevy/prelude/struct.Fixed.html). Để tìm hiểu các giá trị `Time` khác nhau, hãy xem [trang Time](../04%20The%20Game%20Loop/04%20Time.md) trong chương Game Loop.

Lưu ý rằng các system chạy định kỳ theo run condition `on_timer` vẫn có tính blocking! Bạn có thể muốn dùng chúng cho các tác vụ rất nặng nhưng ít khi thực hiện (chẳng hạn như cập nhật chunk hay tìm đường). Tuy nhiên, nếu cứ làm như vậy mà không tính toán thêm, game sẽ bị khựng lại vài giây một lần.

Thay vào đó, bạn nên chia công việc thành từng phần đủ nhỏ để có thể hoàn thành an toàn trong một frame, hoặc spawn một async task rồi định kỳ poll để xem nó đã hoàn tất chưa.

## Trì hoãn Commands

Trong lúc phát triển game, đôi khi bạn muốn một chức năng chạy vào thời điểm muộn hơn. Bạn có thể dùng [`Commands`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Commands.html) để trì hoãn đến sau khi system chạy xong, nhưng nếu cần đợi lâu hơn thì sao? May thay, ta có [`DelayedCommands`](https://docs.rs/bevy/latest/bevy/time/struct.DelayedCommands.html), một wrapper cho struct `Commands` thông thường. Nó lưu một queue gồm các command sẽ được áp dụng sau khoảng thời gian trì hoãn đã chỉ định.

Cách dùng `DelayedCommands` rất giống cách dùng `Commands` thông thường, chỉ cần gọi thêm method [`Commands::delayed`](https://docs.rs/bevy/latest/bevy/prelude/trait.DelayedCommandsExt.html#tymethod.delayed) để chuyển struct `Commands` thành wrapper `DelayedCommands`. Ngoài ra, ta phải chỉ định khoảng thời gian cần đợi trước khi thực thi command mong muốn.

```rust
fn delayed_spawn(mut commands: Commands) {
    commands.delayed().secs(1.0).spawn(DummyComponent);
}
```

`DelayedCommands` có thể được cấu hình bằng cách sử dụng giây (sử dụng [`DelayedCommands::secs`](https://docs.rs/bevy/latest/bevy/time/struct.DelayedCommands.html#method.secs)) hoặc một khoảng thời gian (sử dụng [`DelayedCommands::duration`](https://docs.rs/bevy/latest/bevy/time/struct.DelayedCommands.html#method.duration)), tương tự như một `Timer`. Tuy nhiên, thay vì cần phải tự động tick `DelayedCommands` của chúng ta, Bevy sẽ tự động tick chúng trong một system chạy trong schedule `PreUpdate`. Tất cả chúng ta cần làm là cung cấp lượng thời gian để trì hoãn command của chúng ta, và Bevy sẽ xử lý phần còn lại.

---

[← Messages](10%20Messages.md) · [Mục lục](../README.md) · [Game Loop →](../04%20The%20Game%20Loop/01%20Game%20Loop.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/time-controls/)
