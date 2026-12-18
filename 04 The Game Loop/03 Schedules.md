---
aliases:
  - "Schedules"
source: "https://bevy.org/learn/book/the-game-loop/schedules/"
---

# Schedules

Cốt lõi của một game Bevy là “game loop”, một vòng lặp for chạy liên tục để đọc input, gọi logic và cập nhật renderer. Vì Bevy tổ chức logic game thành các [systems](../03%20Control%20Flow/02%20Systems.md), game loop về cơ bản là việc chạy lặp đi lặp lại một tập hợp system cụ thể theo trình tự. Để dễ quản lý thứ tự thực thi của các system này, chúng ta nhóm chúng thành các **schedules**.

Một [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/schedule/struct.Schedule.html) chỉ là một tập hợp các system sẽ được thực thi cùng nhau. Bạn thêm các system vào một schedule như một phần của việc thiết lập app.

```rust
// Add the `move_players` system to the `Update` schedule.
app.add_systems(Update, move_players)
```

Giờ đây, mỗi khi Bevy chạy schedule `Update`, `move_players` sẽ được thực thi.

Schedule `Update` được thực thi như một phần của schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) lớn hơn, chạy ở mỗi frame, và là một trong nhiều schedule có sẵn được tích hợp sẵn bởi Bevy. Mỗi schedule chạy vào một thời điểm khác nhau trong vòng đời của một app Bevy, vì vậy bằng cách kiểm soát nơi system của bạn được đăng ký, bạn cũng có thể kiểm soát cách nó được thực thi.

## Các Schedule tiêu chuẩn của Bevy

Hãy cùng xem các schedule còn lại trong [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) mà Bevy cung cấp sẵn. Khi một [app](02%20App.md) Bevy khởi động, nó thường thực thi lần lượt các schedule sau.

1. [`StateTransition`](https://docs.rs/bevy/latest/bevy/state/state/struct.StateTransition.html): Một phần của [state machine abstraction](../03%20Control%20Flow/04%20States.md) trong Bevy.
2. [`PreStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PreStartup.html) — Thiết lập thư viện trước khi thiết lập ứng dụng.
3. [`Startup`](https://docs.rs/bevy/latest/bevy/app/struct.Startup.html): Thiết lập cho chính app.
4. [`PostStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PostStartup.html): Những thứ phải thực hiện sau khi thiết lập app.

Các schedule này chỉ chạy một lần, sau khi khởi tạo [plugins](../05%20Modular%20Architecture/02%20Plugins.md) và trước khi game loop bắt đầu. Đúng như tên gọi, chúng dành cho các công việc thiết lập ban đầu. Thông thường, bạn nên thiết lập logic ứng dụng trong schedule `Startup`. Các thư viện nên dùng [`PreStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PreStartup.html) để chuẩn bị ECS cho quá trình khởi tạo của người dùng. Tương tự, nên dùng [`PostStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PostStartup.html) để phản hồi những gì người dùng đã làm trong quá trình thiết lập.

Sau khi schedule [`PostStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PostStartup.html) hoàn tất, app bước vào game loop chính. Trong vòng lặp này, ứng dụng liên tục gọi [`App::update()`](https://docs.rs/bevy/latest/bevy/prelude/struct.App.html#method.update). Mỗi lần gọi sẽ xử lý một “frame” của game. Ở mỗi “frame”, các schedule sau được thực thi lần lượt theo thứ tự.

1. [`First`](https://docs.rs/bevy/latest/bevy/app/struct.First.html): Các system cần chạy trước mọi thứ khác mỗi frame.
2. [`PreUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.PreUpdate.html): Các cập nhật thư viện phải diễn ra trước các cập nhật app.
3. [`StateTransition`](https://docs.rs/bevy/latest/bevy/state/state/struct.StateTransition.html): Một phần của [state machine abstraction](../03%20Control%20Flow/04%20States.md) trong Bevy.
4. [`RunFixedMainLoop`](https://docs.rs/bevy/latest/bevy/prelude/struct.RunFixedMainLoop.html) — Có thể chạy schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) từ không đến nhiều lần trước khi tiếp tục.
5. [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html) — Các bước cập nhật của chính ứng dụng.
6. [`PostUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.PostUpdate.html): Các cập nhật thư viện phải thực hiện sau các cập nhật app.
7. [`Last`](https://docs.rs/bevy/latest/bevy/app/struct.Last.html): Các system cần chạy sau mọi thứ khác ở mỗi frame.

[`PreUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.PreUpdate.html) và [`PostUpdate`](https://docs.rs/bevy/latest/bevy/app/struct.PostUpdate.html) (cũng như [`PreStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PreStartup.html) và [`PostStartup`](https://docs.rs/bevy/latest/bevy/app/struct.PostStartup.html)) cho phép code thư viện chạy ở hai phía, “kẹp” code người dùng vào giữa. [`First`](https://docs.rs/bevy/latest/bevy/app/struct.First.html) và [`Last`](https://docs.rs/bevy/latest/bevy/app/struct.Last.html) mở rộng khả năng này, cho phép code chạy trước và sau phần lớn logic khác. Nhìn chung, thư viện nên ưu tiên các schedule cập nhật, trừ khi có lý do thật thuyết phục để dùng `First` hoặc `Last`.

### Fixed Schedules

Các schedule chạy trong [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) chỉ được đánh giá một lần mỗi frame. Điều này rất tuyệt nếu game của chúng ta được khóa ở tốc độ frame không đổi, nhưng thường thì điều này không đúng. Các game thường chạy ở tốc độ frame biến đổi để tính toán sự khác biệt giữa các màn hình và thiết bị hiển thị mà người chơi có thể sở hữu. Vậy chúng ta làm gì nếu cần các cập nhật đáng tin cậy, nhất quán và xác định?

Bevy cung cấp một bộ "fixed" schedules thông qua [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html). Chúng ta gọi chúng là "fixed" vì các schedules này sẽ được chạy ở mỗi game "tick" với tốc độ nhất quán. Điều này trái ngược với các "frame"-based schedules được chạy trong [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html), những schedule này được đánh giá mỗi lần một frame được tạo ra.

Như trong [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html), [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) cung cấp nhiều schedule được thực thi theo thứ tự:

1. [`FixedFirst`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedFirst.html): Các system cần chạy trước mọi thứ khác trong [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html).
2. [`FixedPreUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedPreUpdate.html): Các system chạy trước [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html).
3. [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html): Cập nhật cho các system gameplay chạy ở tốc độ cố định thay vì mỗi frame.
4. [`FixedPostUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedPostUpdate.html): Các system cần chạy sau [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html).
5. [`FixedLast`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedLast.html): Các system cần chạy sau tất cả các system khác trong [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html).

Mỗi khi schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) chạy, schedule [`RunFixedMainLoop`](https://docs.rs/bevy/latest/bevy/prelude/struct.RunFixedMainLoop.html) sẽ kiểm tra xem đã có bao nhiêu “tick” kể từ lần chạy `Main` trước đó. Để làm vậy, nó truy cập resource [`Time<Fixed>`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html#impl-Time%3CFixed%3E) chứa tần suất chạy các schedule “fixed” (mặc định là 64 lần mỗi giây). Nếu đã trôi qua đủ thời gian (Bevy tính bằng cách gọi method [`Time<Fixed>::overstep()`](https://docs.rs/bevy/latest/bevy/prelude/struct.Time.html#method.overstep)), schedule [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) sẽ chạy. Với cách kiểm tra này, nếu đã qua nhiều “tick” thì [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) có thể chạy nhiều lần trong cùng một lượt chạy [`RunFixedMainLoop`](https://docs.rs/bevy/latest/bevy/prelude/struct.RunFixedMainLoop.html). Tương tự, nếu tốc độ tạo frame cao hơn tần suất “tick”, có thể trong một frame nào đó [`RunFixedMainLoop`](https://docs.rs/bevy/latest/bevy/prelude/struct.RunFixedMainLoop.html) sẽ không chạy [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html) lần nào.

> [!info]
> #### Khi nào nên dùng Fixed Schedules?
>
> Việc đặt một system bên trong một "fixed" schedule (như [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html)) có nghĩa là nó sẽ được đánh giá ở một tốc độ nhất quán (64 lần mỗi giây theo mặc định, chính xác). Tuy nhiên, việc quyết định system nào nên đặt trong [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html) thay vì [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html) đôi khi không phải là một lựa chọn hiển nhiên. Bạn muốn chạy logic nào trên một "fixed" timestep (một cơ sở hoàn toàn nhất quán)? Những gì chỉ nên được cập nhật trên cơ sở "frame-by-frame" (chỉ được cập nhật khi có một frame mới được hiển thị)? Về cơ bản, nó phụ thuộc vào những lựa chọn cá nhân về game bạn đang tạo.
>
> Hãy lấy việc xử lý input làm ví dụ. Nếu cập nhật game dựa trên dữ liệu input trong schedule [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html), bạn sẽ cập nhật với tần suất ổn định. Thoạt nghe có vẻ rất hay, nhưng nếu game bắt đầu lag đến mức người chơi nhận ra thì sao? Nếu dữ liệu input vẫn được gửi đi, người chơi có thể tiếp tục di chuyển hoặc thực hiện hành động mà không thấy hành động ấy diễn ra trong game. Một số game có thể thích hợp với cách này, nhưng nhiều khả năng đây là hành vi ngoài ý muốn. Đặt logic xử lý input trong schedule [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html) sẽ tránh được tình trạng đó vì dữ liệu input chỉ được gửi theo từng frame được render.
>
> Để hiểu rõ hơn cách các "fixed" schedules được đánh giá, bạn có thể đọc phần [mục Cố định timestep](04%20Time.md#Cố%20định%20timestep) của [trang Time](04%20Time.md). Ngoài ra, chúng ta có thể cung cấp một khuyến nghị chung rằng các system liên quan đến UI, xử lý input và âm thanh nên được đặt trong schedule [`Update`](https://docs.rs/bevy/latest/bevy/app/struct.Update.html). Đối với các system game cần chạy ở tốc độ cố định (như vật lý, hành vi AI, mạng và quy tắc game), chúng ta khuyến nghị đặt chúng vào schedule [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html).
>

## Thêm Schedule tùy chỉnh

Game loop lặp lại của Bevy được cấu hình bởi [`ScheduleRunnerPlugin`](https://docs.rs/bevy/latest/bevy/app/struct.ScheduleRunnerPlugin.html), được bao gồm trong cả [`MinimalPlugins`](https://docs.rs/bevy/latest/bevy/struct.MinimalPlugins.html) và [`DefaultPlugins`](https://docs.rs/bevy/latest/bevy/struct.DefaultPlugins.html).

Plugin này khiến app của bạn chạy schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) lặp đi lặp lại, đây là một schedule duyệt qua một vector các schedule. Mặc dù nó hiếm khi hữu ích, bạn có thể thêm schedule riêng của mình vào game loop này bằng cách sửa [`MainScheduleOrder`](https://docs.rs/bevy/latest/bevy/app/struct.MainScheduleOrder.html). Để tạo schedule riêng, chỉ cần định nghĩa một [`ScheduleLabel`](https://docs.rs/bevy/latest/bevy/ecs/schedule/trait.ScheduleLabel.html) và thêm các system của bạn vào app dưới nhãn schedule đó.

```rust
#[derive(ScheduleLabel)]
struct MySchedule;

App::new()
  .add_systems(MySchedule, my_system);
```

Tuy nhiên, trong hầu hết các trường hợp, các schedule hiện có đã đủ, và bạn nên sử dụng thứ tự của các system để kiểm soát chính xác thời điểm các system của bạn được thực thi tương đối với nhau.

Một pattern hữu ích hơn là tự gọi [`World::run_schedule`](https://docs.rs/bevy/latest/bevy/prelude/struct.World.html#method.run_schedule). Bạn có thể tổ chức các system thành những nhóm phức tạp với thứ tự rõ ràng giữa các nhóm, rồi kiểm tra một điều kiện phức tạp bên trong một system để quyết định có chạy schedule này hay không và chạy khi nào. Cách này rất hữu ích cho game theo lượt, mô phỏng, server mạng và nhiều trường hợp khác. Chính Bevy cũng dùng pattern này cho cả schedule [`Main`](https://docs.rs/bevy/latest/bevy/app/struct.Main.html) lẫn giải pháp [fixed time](04%20Time.md#Tính%20độc%20lập%20với%20frame%20rate%20và%20delta%20time) tích hợp sẵn.

## Sắp xếp Systems trong Schedules

Như chúng ta đã học trong [phần giới thiệu](../01%20Introduction/02%20Ba%20chữ%20E,%20C%20và%20S.md#Chữ%20S%20—%20Systems), Bevy sẽ tự động chạy các system song song. Do đó, việc đặt một system bên trong một schedule có nghĩa là nó sẽ được đánh giá cùng lúc (nếu có thể) với các system khác được đặt trong cùng một schedule. Tuy nhiên, chúng ta không bị giới hạn bởi hành vi này. Nếu chúng ta muốn một system luôn chạy sau một system khác, Bevy cung cấp các công cụ để tạo ra sự sắp xếp này.

Tất cả các system Bevy đều thực thi trait [`IntoScheduleConfigs`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoScheduleConfigs.html), điều này cho phép chúng ta truy cập một số method để sắp xếp các system trong một schedule. Ví dụ, method [`IntoScheduleConfigs::chain()`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoScheduleConfigs.html#method.chain) cho phép chúng ta "liên kết" nhiều system với nhau theo thứ tự chúng được liệt kê. Việc sử dụng `chain()` cho Bevy hiểu rằng một tập hợp các system được xem như một trình tự cần được đánh giá theo thứ tự đó.

```rust
// The `read_input`, `move_players`, `perform_hitscan` systems will
// be evaluated in that order.
app.add_systems(
    Update, (
        read_input,
        move_players,
        perform_hitscan,
    ).chain()
)
```

Tương tự như `chain()`, hai method [`IntoScheduleConfigs::before()`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoScheduleConfigs.html#method.before) và [`IntoScheduleConfigs::after()`](https://docs.rs/bevy/latest/bevy/prelude/trait.IntoScheduleConfigs.html#method.after) cho phép ta sắp xếp để một system chạy trước hoặc sau các system khác.

```rust
// The `move_players` and `perform_hitscan` system will always be evaluated
// after the `read_input` system.
app.add_systems(
    Update, (
        move_players,
        perform_hitscan,
    ).after(read_input)
)
```

---

[← App](02%20App.md) · [Mục lục](../README.md) · [Time →](04%20Time.md) · [Bản gốc](https://bevy.org/learn/book/the-game-loop/schedules/)
