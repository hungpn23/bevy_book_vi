---
aliases:
  - "Time"
source: "https://bevy.org/learn/book/the-game-loop/game-time/"
---

# Time

Phản ứng với sự trôi qua của thời gian là yếu tố thiết yếu cho gameplay, animation và âm thanh. Nhưng việc thực hiện điều này một cách chính xác lại có phần tinh tế hơn bạn tưởng.

Resource [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) trong Bevy là nguồn dữ liệu chuẩn cho “thời gian hiện tại trong game”. Khác với [`Instant::now()`](https://doc.rust-lang.org/std/time/struct.Instant.html#method.now), [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) giữ nguyên trong suốt frame nên không phản ánh chính xác thời gian trên đồng hồ thực lúc runtime từng system. Giá trị thời gian được lấy từ một đồng hồ có giá trị cố định trong cả frame. Giá trị này được đặt vào đầu frame dựa trên thời gian do renderer cung cấp khi chạy system set [`TimeSystem`](https://docs.rs/bevy/latest/bevy/time/struct.TimeSystem.html) trong schedule [`First`](https://docs.rs/bevy/latest/bevy/app/struct.First.html).

Điều này hữu ích về mặt hiệu suất, nhưng quan trọng hơn, nó đảm bảo tính nhất quán của hành vi giữa tất cả các phần của logic game.

> [!info]
>
> ## Phân biệt Time và các công cụ điều khiển thời gian
>
> Trang này giải thích cách Bevy thiết lập và tương tác với thời gian trong toàn bộ engine. Tuy nhiên, nó không đề cập đến các công cụ được cung cấp để hỗ trợ bạn sử dụng thời gian trong các game của mình. Các công cụ này bao gồm timer, stopwatch, điều kiện system và thậm chí là một số tùy chọn command đều phụ thuộc vào thời gian.
>
> Nếu bạn muốn đọc về các công cụ này, vui lòng xem [trang Điều khiển theo thời gian](../03%20Control%20Flow/11%20Điều%20khiển%20theo%20thời%20gian.md) nằm trong chương Control Flow.
>

<a name="Tính độc lập với frame rate và delta time"></a>

## Tính độc lập với frame rate và delta time

Giả sử chúng ta muốn di chuyển người chơi sang bên phải:

```rust
use bevy::prelude::*;

#[derive(Component)]
struct Player;

fn move_player(mut player_transform: Single<&mut Transform, With<Player>>){
    // With Bevy's default camera setup and a 60 fps framerate,
    // this will move the player 60 pixels per second in 2D (reasonable),
    // or 60 meters per second in 3D (wheee!)
    const PLAYER_MOVEMENT: f32 = 1.;

    player_transform.translation.x += PLAYER_MOVEMENT;
}
```

Mỗi frame, nhân vật của chúng ta sẽ di chuyển 1 đơn vị sang phải. Tuyệt vời! Nhưng thì sao khi game của chúng ta bị giật, và tốc độ frame giảm? Bất ngờ thay, thay vì di chuyển 60 đơn vị mỗi giây ở mục tiêu 60 frame mỗi giây, nhân vật của chúng ta lại di chuyển với tốc độ không ổn định từ 20–30 đơn vị mỗi giây. Ồ không!

Thay vào đó, để bù cho hiệu ứng này, ta có thể giữ cố định _tốc độ_ (hoặc các đại lượng biểu thị mức thay đổi mỗi giây khác) rồi nhân với thời gian đã trôi qua.

```rust
fn move_player(mut player_transform: Single<&mut Transform, With<Player>>, time: Res<Time>){
    // At 60 FPS, this will be the same as before
    const PLAYER_SPEED: f32 = 60.;

    player_transform.translation.x += PLAYER_SPEED * time.delta_secs();
}
```

Kỹ thuật này thường được gọi là ["delta time"](https://en.wikipedia.org/wiki/Delta_timing) trong giới game dev, bởi vì các nhà vật lý dùng từ "delta" để chỉ "một sự thay đổi trong một đại lượng".

## Tạm dừng và điều khiển thời gian

Với tất cả logic phụ thuộc thời gian của chúng ta được điều khiển bởi delta time, chúng ta có thể bắt đầu chơi trò với giá trị [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) để triển khai các tính năng như tạm dừng và làm chậm lại game. Để làm điều này, chúng ta cần thay đổi cách chúng ta tính toán thời gian [`Virtual`](https://docs.rs/bevy/latest/bevy/prelude/struct.Virtual.html) (trong game):

```rust
use bevy::prelude::*;

fn toggle_pause(mut time: ResMut<Time<Virtual>>) {
    if time.is_paused() {
        time.unpause();
    } else {
        time.pause();
    }
}

#[derive(Event)]
struct SetGameSpeed(f32);

fn set_game_speed(new_speed: On<SetGameSpeed>, mut time: ResMut<Time<Virtual>>) {
    time.set_relative_speed(new_speed.0);
}
```

Nếu tất cả system của bạn đều dựa vào [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html), thay đổi này sẽ tác động đến toàn bộ game, khiến animation, chuyển động, đạn đang bay, physics, v.v. dừng lại, chậm đi hoặc nhanh lên. Bạn cũng có thể dùng [states](../03%20Control%20Flow/04%20States.md) và [run conditions](../03%20Control%20Flow/03%20Bỏ%20qua%20một%20số%20System.md) để bỏ qua các system khi game tạm dừng.

<a name="Cố định timestep"></a>

## Cố định timestep

Dùng delta time để bù cho sự dao động của thời gian mỗi frame là một khởi đầu rất tốt. Tuy nhiên, như Glenn Fiedler giải thích trong bài viết kinh điển [*Fix Your Timestep!*](https://gafferongames.com/post/fix_your_timestep/), với những dự án đòi hỏi độ ổn định và khả năng tái lập cao hơn, tốt nhất là luôn cho thời gian tiến thêm một khoảng cố định. Điều này đặc biệt quan trọng đối với mô phỏng vật lý và lập trình mạng.

Để hiểu cách làm việc với fixed time trong Bevy, chúng ta cần trước hết tìm hiểu một chút về cách [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) hoạt động ở cấp độ cơ bản. Như các tài liệu về [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) đã giải thích, thực tế có _ba_ loại thời gian khác nhau đang được đo lường:

- Real time là thời gian thực trôi qua theo đồng hồ (wall clock time).
  - Hãy sử dụng điều này cho các thứ như UI animations mà bạn không muốn bị ảnh hưởng bởi việc tạm dừng.
- Virtual time là “thời gian trong game”.
  - Nếu bạn đang sử dụng fixed time, điều này hữu ích cho các hiệu ứng đồ họa.
  - Ngược lại, điều này còn được sử dụng cho toàn bộ logic game của bạn.
- Fixed time
  - Tất cả logic gameplay của bạn nên được đặt ở đây nếu bạn sử dụng phương pháp bước cố định.

Khi nói về fixed time, điều quan trọng là phải phân biệt rõ **frame** và **tick**. Một “frame” là một lượt chạy schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) và tương ứng với một frame được render. Một “tick” là một lượt chạy schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) và tương ứng với một vòng lặp logic gameplay. Tỉ lệ giữa số frame và số tick đã trôi qua không cố định. Tùy vào hiệu năng rendering và nhu cầu mô phỏng của game, nhịp này có thể nhanh hoặc chậm hơn nhịp kia.

> [!info]
> Trong 90% trường hợp, chỉ cần yêu cầu [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) trong system là bạn sẽ nhận đúng loại thời gian mình cần, tức thời gian ảo trong schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) và fixed time trong schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html). Để yêu cầu một loại cụ thể, hãy đổi generic parameter ngầm định trong [`Time`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html) từ `()` thành [`Real`](https://docs.rs/bevy/latest/bevy/prelude/struct.Real.html), [`Virtual`](https://docs.rs/bevy/latest/bevy/prelude/struct.Virtual.html) hoặc [`Fixed`](https://docs.rs/bevy/latest/bevy/prelude/struct.Fixed.html).
>

Bây giờ khi chúng ta đã có từ vựng cần thiết, hãy cùng xem chính xác cách logic fixed timestep hoạt động trong Bevy:

- Mỗi frame, trong schedule [`RunFixedMainLoop`](https://docs.rs/bevy/latest/bevy/app/struct.RunFixedMainLoop.html), chúng ta xác định bao nhiêu lần chúng ta nên chạy schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html).
  - Ta cộng lượng thời gian ảo đã trôi qua trong frame vào một buffer tích lũy thời gian.
  - Nếu buffer thời gian này lớn hơn hoặc bằng [`Time<Fixed>::timestep`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html#method.timestep), chúng ta sẽ chạy schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) một lần và trừ khoảng thời gian đó khỏi buffer.
- Khi schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) được đánh giá, các schedule con sẽ được lặp qua, thực thi [`FixedPreUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.FixedPreUpdate.html), [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.FixedUpdate.html) và các phần khác theo thứ tự.
- Trong các system fixed time của bạn, hãy sử dụng các kỹ thuật delta time chính xác như nhau để tính toán đúng các thay đổi trong timestep mong muốn của bạn trong quá trình phát triển.

Điều đó có nghĩa là mỗi frame có thể có 0, 1, 2 hoặc nhiều tick hơn. Logic với timestep cố định sẽ chạy lặp lại cho đến khi bắt kịp. Để biết thêm chi tiết, hãy xem tài liệu của [`Fixed`](https://docs.rs/bevy/latest/bevy/prelude/struct.Fixed.html).

Lưu ý rằng "fixed timesteps" của Bevy không phải là cơ chế phù hợp để sử dụng cho logic gameplay như "cập nhật tòa nhà này mỗi 5 giây". Trong hầu hết các trường hợp, các component [`Timer`](https://docs.rs/bevy/latest/bevy/prelude/struct.Timer.html) và run condition [`on_timer`](https://docs.rs/bevy/latest/bevy/time/common_conditions/fn.on_timer.html) phù hợp hơn.

Bevy chỉ hỗ trợ một fixed timestep duy nhất cho toàn bộ dự án. Việc dùng nó hoàn toàn tùy bạn. Hãy xem [trang Điều khiển theo thời gian](../03%20Control%20Flow/11%20Điều%20khiển%20theo%20thời%20gian.md) để biết các công cụ có thể giúp mô hình hóa kiểu hành vi này.

### Nội suy giữa các tick (interpolation)

Một vấn đề lớn khi dùng fixed timestep là số lần cập nhật logic game (kể cả physics!) giữa các frame không đều nhau. Hệ quả là bạn sẽ thấy hình ảnh bị giật, có độ trễ và đôi lúc game tăng tốc nhẹ.

Để xử lý vấn đề này, ta cần phân biệt vị trí dùng trong logic với vị trí dùng để render game object. Điều này cũng áp dụng cho rotation và đôi khi cả scale. Đây là vấn đề và pattern thường gặp ở game multiplayer, nhưng khi dùng fixed timestep thì ngay cả game single-player cũng phải xử lý.

Chiến lược cốt lõi khá đơn giản. Bạn cần theo dõi riêng vị trí “logic” và vị trí “hiển thị”, đồng thời làm mượt vị trí hiển thị sao cho nó bám theo vị trí logic mỗi khi vị trí logic được cập nhật. Tiếc là phần khó lại nằm ở các chi tiết triển khai.

1. Tạo một type `GameTransform` riêng chứa thông tin về translation, rotation và scale mà dự án của bạn cần.
2. Dùng type `GameTransform` này cho mọi thao tác đọc và thay đổi transform trong logic game và physics.
3. Nội suy (interpolate) giữa [`GlobalTransform`](https://docs.rs/bevy/latest/bevy/prelude/struct.GlobalTransform.html) trước đó và `GameTransform` dựa trên khoảng thời gian [`Fixed`](https://docs.rs/bevy/latest/bevy/prelude/struct.Fixed.html) đã trôi qua.
   1. Điều này nên xảy ra sau khi cập nhật cố định cuối cùng cho frame đã chạy, nhưng trước khi thực hiện việc hiển thị.
   2. Vị trí được khuyến nghị cho điều này là [`RunFixedMainLoopSystems::AfterFixedMainLoop`](https://docs.rs/bevy/latest/bevy/prelude/enum.RunFixedMainLoopSystems.html#variant.AfterFixedMainLoop) trong schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html).
   3. Mục tiêu cuối cùng là đặt giá trị cho [`GlobalTransform`](https://docs.rs/bevy/latest/bevy/prelude/struct.GlobalTransform.html), nhưng khi có hierarchy thì rất khó làm điều này cho đúng.
   4. Vì vậy, giải pháp ít bất lợi nhất có thể là sửa [`Transform`](https://docs.rs/bevy/latest/bevy/prelude/struct.Transform.html) cục bộ và dựa vào cơ chế transform propagation.

Hiện Bevy chưa tích hợp sẵn chức năng nào cho kiểu nội suy (interpolation) này, nhưng có các [các crate trong hệ sinh thái](https://bevy.org/assets/) mã nguồn mở để bạn sử dụng và học hỏi.

Lưu ý rằng việc nội suy camera (camera interpolation) sao cho vừa mượt vừa phản hồi nhanh là chuyện đặc biệt khó! Hãy xem ví dụ [`physics_in_fixed_timestep`](https://github.com/bevyengine/bevy/blob/latest/examples/movement/physics_in_fixed_timestep.rs) để tìm hiểu chi tiết cách thực hiện cho đúng.

---

[← Schedules](03%20Schedules.md) · [Mục lục](../README.md) · [Kiến trúc module →](../05%20Modular%20Architecture/01%20Kiến%20trúc%20module.md) · [Bản gốc](https://bevy.org/learn/book/the-game-loop/game-time/)
