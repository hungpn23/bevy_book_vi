---
aliases:
  - "States"
source: "https://bevy.org/learn/book/control-flow/states/"
---

# States

Hầu hết các game đều được trình bày dưới dạng một chuỗi các "chế độ" tương tác. Hãy lấy ví dụ về một game arcade kinh điển như _Space Invaders_ hay _Pac-Man_:

- Đầu tiên, bạn có một chế độ "mở đầu", thu hút sự chú ý của người chơi và hướng dẫn họ về cách hoạt động của game.
- Sau đó chúng ta chuyển sang chế độ "play", nơi game thực sự bắt đầu và người dùng được trình bày với nhiều thử thách tương tác khác nhau.
- Cuối cùng, đến một thời điểm nào đó, chúng ta sẽ có chế độ “kết thúc game”. Khi đó, màn chơi kết thúc và người chơi sẽ thấy màn hình “Chúc mừng, bạn đã thắng!” hoặc “Rất tiếc, bạn đã thua!”.

Mỗi chế độ này đều đi kèm với một bộ đồ họa khác nhau cũng như một cấu hình điều khiển input khác nhau. Ví dụ, trong chế độ giới thiệu (intro mode), bạn chỉ có thể bắt đầu game, có lẽ là nhận trợ giúp, hoặc thậm chí xem màn hình danh sách thành viên của game. Bạn không thể điều khiển tàu vũ trụ hoặc nhân vật cho đến khi rời khỏi chế độ "intro" và chuyển sang chế độ "play".

Chúng ta nên tổ chức tất cả các state modal khác nhau này trong code như thế nào? Chúng ta có thể có các biến riêng cho mỗi chế độ và viết một loạt logic cho tất cả các entity liên quan, nhưng có một cách dễ dàng hơn: **game states**.

[`States`](https://docs.rs/bevy/latest/bevy/state/state/trait.States.html) trait của Bevy cho phép bạn định nghĩa một hoặc nhiều [finite-state machines](https://en.wikipedia.org/wiki/Finite-state_machine) (FSMs) có thể được sử dụng để điều phối các thay đổi đối với Bevy world. Bạn có thể cấu hình các ECS system của mình để chỉ chạy trong một số state nhất định, hoặc chỉ khi chuyển đổi giữa các state nhất định. Bạn cũng có thể tạo các entity chỉ tồn tại trong các state cụ thể. Ví dụ, bạn có thể có một entity HUD (heads-up display) chỉ tồn tại trong chế độ "play".

## Thiết lập States

Giả sử chúng ta đang xây dựng một game arcade retro giống như [Galaga](https://en.wikipedia.org/wiki/Galaga). Chúng ta sẽ cần ít nhất ba state:

```rust
#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug, Default, States)]
pub enum GameState {
    /// The introductory screen
    #[default]
    Intro,
    /// The main play mode
    Playing,
    /// Finished a level; display the accumulated score
    LevelComplete,
}
```

Ở đây, chúng ta kế thừa từ trait `States` để định nghĩa một enum với ba variant, đại diện cho ba state của chúng ta. `Default` xác định state khởi đầu.

> [!info]
> `States` trait được sử dụng để định nghĩa các state _toàn cầu_: tức là các state có ảnh hưởng đến toàn bộ Bevy `World`. Tuy nhiên, trong khi `States` mô hình hóa một máy state hữu hạn, nó không phải là cách sử dụng duy nhất cho FSMs trong các game. Animation và hành vi của nhân vật cũng thường được mô hình hóa dưới dạng FSM, nhưng vì chúng chỉ kiểm soát một entity duy nhất, chúng nằm ngoài phạm vi của những gì `States` trait được định nghĩa.

Để sử dụng `GameState`, trước hết chúng ta cần đăng ký nó với `App`:

```rust
app.init_state::<GameState>();
```

Bạn có thể định nghĩa nhiều tập state và cho nhiều tập cùng hoạt động trong app tại một thời điểm. Các tập state này độc lập với nhau. Tuy nhiên, ta cũng có thể chỉ định một tập state chỉ tồn tại bên trong một tập state khác. Đó là các sub-state mà ta sẽ tìm hiểu kỹ ngay sau đây.

## Chuyển đổi giữa các State

Để kích hoạt chuyển đổi giữa các state, hãy cập nhật resource [`NextState<T>`](https://docs.rs/bevy/latest/bevy/state/state/enum.NextState.html) với state mà bạn muốn chuyển đến.

Trong ví dụ game arcade của chúng ta, chúng ta bắt đầu ở state `Intro`. Khi người chơi chỉ ra rằng họ đã sẵn sàng để bắt đầu, chúng ta chuyển sang state `Playing`. Nếu người chơi hoàn thành cấp độ, chúng ta chuyển sang state `LevelComplete`. State này chỉ tồn tại trong vài giây, tại thời điểm đó cấp độ tiếp theo bắt đầu (có nghĩa là chúng ta quay lại state `Playing`). Chúng ta tiếp tục luân phiên giữa các state `Playing` và `LevelComplete` cho đến khi người chơi hết số lần sống.

## Dùng States để kiểm soát thời điểm chạy Systems

Trong khi bạn có thể kiểm tra giá trị của resource [`State<T>`](https://docs.rs/bevy/latest/bevy/state/state/struct.State.html) trong một system, giá trị chính của chúng nằm ở việc kiểm soát khi nào và có nên chạy system hay không.

Ví dụ, giả sử chúng ta chỉ muốn các đơn vị địch di chuyển và tấn công khi ở state `Playing`:

```rs
// Only run the enemy behavior while playing
app.add_systems(Update, update_enemies.run_if(in_state(GameState::Playing)));
```

Function [`in_state`](https://docs.rs/bevy/latest/bevy/prelude/fn.in_state.html) là run condition, đánh giá là `true` nếu chúng ta đang ở state đó.

Chúng ta cũng có thể cấu hình các system để chạy khi chuyển vào hoặc rời khỏi một state, bằng cách sử dụng các schedule [`OnEnter`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnEnter.html) và [`OnExit`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnExit.html). Ví dụ, chúng ta có thể muốn phát âm thanh khi bắt đầu một level mới:

```rs
// Runs the `start_level_sound` system when we enter the `Playing` state.
app.add_systems(OnEnter(GameState::Playing), start_level_sound);
```

## Tìm hiểu sâu hơn về State Transitions

Tất cả các chuyển state đều diễn ra trong schedule [`StateTransition`](https://docs.rs/bevy/latest/bevy/state/state/struct.StateTransition.html). Các schedule [`OnExit`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnExit.html) sẽ chạy khi state được rời đi, và các schedule [`OnEnter`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnEnter.html) sẽ chạy ngay khi chúng được nhập vào.

Schedule `StateTransition` tự nó chạy ở hai điểm:

1. **Trong quá trình khởi động app**, trước [`PreStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PreStartup.html). Đây là thời điểm các system [`OnEnter`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnEnter.html) của các state ban đầu của bạn chạy.
2. **Ở mỗi tick của game loop**, sau [`PreUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.PreUpdate.html) nhưng trước update loop cố định và [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html).

Khi bạn đặt một state mới bằng [`NextState<T>`](https://docs.rs/bevy/latest/bevy/state/state/enum.NextState.html), việc chuyển state không diễn ra ngay lập tức. Thay đổi được đưa vào hàng đợi và áp dụng ở lần chạy `StateTransition` tiếp theo. Như vậy, những system chạy sau đó trong _cùng_ tick vẫn thấy state _cũ_.

Khi một chuyển tiếp xảy ra, các schedule sẽ chạy theo thứ tự sau:

1. [`OnExit`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnExit.html) cho state cũ
2. [`OnTransition`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnTransition.html) cho chuyển tiếp
3. [`OnEnter`](https://docs.rs/bevy/latest/bevy/prelude/struct.OnEnter.html) cho state mới

Mỗi transition cũng phát ra một [`StateTransitionEvent<S>`](https://docs.rs/bevy/latest/bevy/state/state/struct.StateTransitionEvent.html). Bạn có thể đọc event này qua [`MessageReader`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.MessageReader.html) để phản ứng khi có sự chuyển đổi giữa hai state cụ thể.

Để biết thêm chi tiết về cách `StateTransition` nằm trong game loop rộng hơn, hãy xem chương [schedules](../04%20The%20Game%20Loop/03%20Schedules.md).

## Dọn dẹp khi chuyển State

Một trong những pattern phổ biến nhất khi làm việc với state là chạy logic thiết lập khi vào một state và logic tháo dỡ hoặc dọn dẹp khi thoát khỏi state đó. Hình thức dọn dẹp phổ biến nhất là despawn các entity khi state gắn với chúng kết thúc.

Để làm điều này dễ dàng hơn, chúng ta có thể thêm component [`DespawnOnExit`](https://docs.rs/bevy/latest/bevy/prelude/struct.DespawnOnExit.html) vào một entity để chỉ rằng entity này chỉ tồn tại trong một state cụ thể. Khi chúng ta rời khỏi state đó, entity sẽ tự động bị despawn.

Ví dụ, nếu muốn despawn tất cả kẻ địch còn lại khi kết thúc một màn chơi, ta có thể làm như sau.

```rs
fn spawn_enemy(mut commands: Commands) {
    commands.spawn((
        Enemy,
        DespawnOnExit(GameState::Playing),
    ));
}
```

Cùng một mẫu này cũng rất hữu ích cho UI. Chúng ta có thể tự động đóng các menu bằng cách despawn chúng khi state liên kết của chúng kết thúc. Điều này cho phép chúng ta tự động liên kết logic "nhớ để dọn dẹp" với việc tạo ra các object, thay vì cần phải nhớ tất cả những thứ chúng ta có thể đã spawn trong một system dọn dẹp đơn khối.

Ngoài ra còn có các helper component tương tự như [`DespawnOnEnter`](https://docs.rs/bevy/latest/bevy/prelude/struct.DespawnOnEnter.html), dùng để dọn dẹp khi vào một state cụ thể, và [`DespawnWhen`](https://docs.rs/bevy/latest/bevy/prelude/struct.DespawnWhen.html), dùng khi cần logic so khớp state phức tạp hơn.

## Substates — State bên trong State

Đối với game arcade của chúng ta, state `GameState::Playing` thực tế phức tạp hơn vẻ ngoài. Khi một cấp độ bắt đầu, hành động không ngay lập tức bắt đầu - thay vào đó, có một khoảng thời gian ngắn chúng ta hiển thị một animation của tàu vũ trụ đến, hay "warping in". Tương tự, khi tàu vũ trụ của người chơi bị phá hủy, chúng ta hiển thị một animation của tàu vũ trụ nổ tung một cách tráng lệ. Trong những khoảng thời gian này, người chơi không thể di chuyển tàu vũ trụ hay bắn, nhưng các entity khác, chẳng hạn như kẻ thù, địa hình, hay HUD vẫn có thể hoạt động bình thường. Chúng ta cũng có thể muốn có một state đặc biệt "pause" đóng băng cả người chơi và kẻ thù, nhưng không gián đoạn các khía cạnh khác của game như nhạc nền.

Chúng ta có thể mô hình hóa điều này như một **sub-state** của `GameState::Playing`, nghĩa là các state này chỉ tồn tại khi chúng ta đang ở state "playing".

```rust
#[derive(SubStates, Clone, Copy, PartialEq, Eq, Hash, Debug, Default)]
#[source(GameState = GameState::Playing)]
pub enum ActionState {
    /// Player ship is warping in (also happens after respawn).
    #[default]
    Arriving,
    /// Player ship is under player control
    Running,
    /// User has paused the game
    Paused,
    /// Death animation, followed by either respawn or game over.
    Dying,
}
```

Các sub-state được khởi tạo cùng các state cấp cao nhất, nhưng với một lời gọi method riêng:

```rust
app
    .init_state::<GameState>()
    .add_sub_state::<ActionState>();
```

Khi có state transition, các sub-state và computed state được tính lại tương ứng, khiến các transition diễn ra dây chuyền. Nếu ta thay đổi `GameState` khiến `ActionState` bị gỡ, schedule `OnExit` cho giá trị cũ của `ActionState` cũng sẽ chạy.

> [!info]
> Có lẽ bạn sẽ thắc mắc vì sao ta lại mô hình hóa các chế độ này thành sub-state. Sao không dùng một danh sách phẳng duy nhất chứa tất cả state? Một lý do là các state hành động này có nhiều điểm chung. Chúng đều có HUD, đều cần spawn kẻ địch, v.v. Khi tổ chức chúng thành sub-state, ta có thể gắn sự tồn tại của HUD chẳng hạn với state cấp cao nhất, đồng thời dùng các sub-state để điều khiển những việc như chuyển động của kẻ địch và người chơi.

## Computed States — State được suy ra tự động

Đôi khi, bạn cần một state mà không thể thay đổi trực tiếp, nhưng thay vào đó được *suy ra* từ một hoặc nhiều state khác.

Trong game arcade của chúng ta, nhiều system — như HUD, bảng điểm, thậm chí cả di chuyển của người chơi — cần chạy trong *cả* `Playing` và `LevelComplete`, nhưng không phải trong `Intro`. Chúng ta có thể thêm `.run_if(in_state(GameState::Playing).or(in_state(GameState::LevelComplete)))` cho từng system đó, nhưng điều đó lại lặp lại và dễ vỡ: mỗi lần chúng ta thêm một variant `GameState` mới, chúng ta sẽ phải cập nhật mọi run condition.

Thay vào đó, ta có thể định nghĩa một **computed state** tên là `InGame`. State này tự động tồn tại mỗi khi game ở bất kỳ state “đang hoạt động” nào. Để làm vậy, chúng ta phải implement trait [`ComputedStates`](https://docs.rs/bevy/latest/bevy/state/state/trait.ComputedStates.html).

```rust

#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug, Default, States)]
pub enum GameState { 
    #[default]
    Intro,
    Playing,
    LevelComplete
}

#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug)]
pub struct InGame;

impl ComputedStates for InGame {
    type SourceStates = GameState;

    fn compute(sources: GameState) -> Option<Self> {
        match sources {
            GameState::Intro => None,
            _ => Some(InGame),
        }
    }
}
```

Function `compute` nhận giá trị hiện tại của state nguồn và trả về `Option<Self>`:

- Trả về `Some` có nghĩa là computed state phải hoạt động với giá trị đó.
- Trả về `None` nghĩa là computed state hoàn toàn không tồn tại.

Điều này có nghĩa là computed state có thể tự động xuất hiện và biến mất. `InGame` tồn tại trong `Playing` và `LevelComplete`, nhưng trong `Intro` thì resource [`State<InGame>`](https://docs.rs/bevy/latest/bevy/state/state/struct.State.html) hoàn toàn không có trong world.

Các computed state được đăng ký với [`add_computed_state`](https://docs.rs/bevy/latest/bevy/app/struct.SubApp.html#method.add_computed_state):

```rust
app
    .init_state::<GameState>()
    .add_computed_state::<InGame>();
```

Bây giờ, tất cả các system trong game chia sẻ của chúng ta đều có thể sử dụng một run condition duy nhất, rõ ràng:

```rs
app.add_systems(Update, (update_hud, update_score, spawn_enemies).run_if(in_state(InGame)));
```

Nếu sau này chúng ta thêm các variant `GameState` mới như `Cutscene` hay `Tutorial`, chúng ta chỉ cần cập nhật function `compute` ở một nơi duy nhất.

> [!info]
>
> Khác với sub-state, computed state ở chế độ **read-only**. Bạn không thể đặt giá trị của nó qua [`NextState<T>`](https://docs.rs/bevy/latest/bevy/state/state/enum.NextState.html). Giá trị này hoàn toàn do function `compute` quyết định. Nếu cần một state được suy ra mà bạn cũng có thể tự ghi đè, hãy dùng sub-state.
>

---

[← Bỏ qua một số System](03%20Bỏ%20qua%20một%20số%20System.md) · [Mục lục](../README.md) · [Commands →](05%20Commands.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/states/)
