---
aliases:
  - "Messages"
source: "https://bevy.org/learn/book/control-flow/messages/"
---

# Messages

Khi thiết kế ứng dụng Bevy, bạn có thể gặp những tình huống mà `Events` được xử lý _quá_ nhanh. Hoặc có thể bạn không cần thực thi _ngay lập tức_ một đoạn logic mà `Observer` theo dõi. Thậm chí có những thao tác lặp lại mà bạn muốn _trì hoãn_ và gom lại để xử lý sau. Trong những tình huống này, **Messages** là công cụ thích hợp hơn. [`Messages`](https://docs.rs/bevy/latest/bevy/prelude/trait.Message.html) cung cấp một kênh giao tiếp để gom và xử lý hiệu quả nhiều hành động tương tự nhau. Bạn có thể tạo và đọc chúng qua system parameter. Chúng được lưu trong một resource [`Messages<M>`](https://docs.rs/bevy/latest/bevy/prelude/struct.Messages.html).

Bạn có thể dùng `Messages` cho nhiều chức năng khác nhau. Một số message có thể lặp lại trong thời gian dài, chẳng hạn như liên tục áp dụng hiệu ứng gây sát thương hoặc định kỳ cập nhật bảng xếp hạng. Một số khác chỉ tồn tại trong thời gian ngắn, như khi kiểm tra xem người chơi có thể tương tác với một vật thể hay không hoặc một phần tử UI có nên xuất hiện hay không. Điểm quan trọng cần nhớ là `Message` phù hợp nhất với logic có thể _trì hoãn_ và không đòi hỏi hành động tức thì.

Để bắt đầu dùng message, trước hết chúng ta dùng derive để implement trait `Message` cho một struct, sau đó thêm các system parameter [`MessageWriter`](https://docs.rs/bevy/latest/bevy/prelude/struct.MessageWriter.html) và [`MessageReader`](https://docs.rs/bevy/latest/bevy/prelude/struct.MessageReader.html) vào một số system.

```rust
// Derive the `Message` trait on our Greeting struct.
#[derive(Message)]
struct Greeting(String);

// A system that writes a greeting message.
fn write_hello(mut writer: MessageWriter<Greeting>) {
    writer.write(Greeting("Hello!".to_string()));
}

// A system that will print out all Greeting messages.
fn read_messages(mut reader: MessageReader<Greeting>) {
    // Process all messages of type `Greeting`.
    for Greeting(greeting) in reader.read() {
        println!("{greeting}");
    }
}
```

Sau đó, chúng ta phải chỉ cho app của chúng ta bắt đầu xử lý các `Greeting` message. Mặc dù chúng ta đã derive `Message` trait cho `Greeting`, app của chúng ta vẫn cần một số cấu hình bổ sung để mọi thứ hoạt động.

Nếu muốn app tự động xử lý tất cả các type `Message`, ta có thể dùng method [`App::add_message<M>`](https://docs.rs/bevy/latest/bevy/prelude/struct.App.html#method.add_message). Method này tự động thêm resource `Messages<M>` làm queue cho message type `M` mà ta chỉ định (`Greeting` trong ví dụ trên), đồng thời lên lịch chạy [`message_update_system`](https://docs.rs/bevy/latest/bevy/ecs/message/fn.message_update_system.html) trong schedule [`First`](https://docs.rs/bevy/latest/bevy/prelude/struct.First.html). System `message_update_system` sẽ gọi method [`Messages::update`](https://docs.rs/bevy/latest/bevy/prelude/struct.Messages.html#method.update) cho tất cả các type `Message` mà ta đã đăng ký trong `World`.

```rust
fn main() {
    App::new()
        .add_plugins(...)
        // Register our message type.
        .add_message::<Greeting>()
        // Run our two systems with MessageWriter and MessageReader in order.
        .add_systems(
            // `chain` ensures that our systems run in the specified order.
            Update, (write_hello, read_messages).chain(),
        );
}
```

Nếu bạn muốn tự thực hiện việc xử lý `Message`, bạn hoàn toàn có thể bỏ qua `App::add_message` và xử lý tất cả các chức năng một cách thủ công. Việc thiết lập xử lý `Message` một cách thủ công tuân theo cùng quy trình được sử dụng bởi `App::add_message<M>`, tuy nhiên chúng ta có thể lựa chọn thời điểm `Messages::update` được gọi.

```rust
// Our message type.
#[derive(Message)]
struct Greeting(String);

// Initialize and insert our message resource into the World.
fn setup_greeting(mut commands: Commands) {
    // Create a new instance of Messages<Greeting>.
    let greeting_messages = Messages::<Greeting>::default();
    // Insert the Messages<Greeting> into the World as a resource.
    commands.insert_resource(greeting_messages);
}

// Update Messages<Greeting> to collect new messages.
fn update_greeting_messages(greeting_res: ResMut<Messages<Greeting>>) {
    greeting_res.update();
}

fn main() {
    App::new()
        .add_plugins(...)
        // Insert our message resource in the Startup schedule.
        .add_systems(Startup, setup_greeting)
        // Update our message resource in the PreUpdate schedule.
        .add_systems(PreUpdate, update_greeting_messages)
}
```

## Đọc và ghi Messages

Cơ chế của message là _ghi_ message để phản hồi một việc vừa xảy ra rồi _đọc_ nó sau đó để thực hiện một chức năng nào đó. Hãy cùng xem một ví dụ để hiểu cách dùng message trong ứng dụng và lý do nên dùng chúng. Chúng ta sẽ xây dựng một cơ chế cập nhật bảng điểm rất đơn giản cho chế độ chơi kiểu King of the Hill. Trước khi đi vào code, hãy xem chúng ta muốn đạt được những gì khi cập nhật bảng điểm.

- Cập nhật điểm số của mỗi người chơi dựa trên việc họ có kiểm soát ngọn đồi hay không.
- Kết thúc game khi điểm số của người chơi đạt 500.

Để đơn giản hóa, hãy giả sử chúng ta đã thiết lập các system sẽ xác định người chơi nào đang điều khiển ngọn đồi và cơ chế kết thúc game khi điểm số của người chơi đạt 500. Chúng ta có thể bắt đầu bằng việc định nghĩa `Message`, trong trường hợp này được đặt tên là `ScoreboardUpdate` và chứa một tuple theo dõi người chơi (`Entity`) và giá trị cập nhật (`i32`). Chúng ta sẽ khởi tạo và cập nhật nó bằng `App::add_message` để giữ cho mọi thứ đơn giản.

```rust
// Our ScoreboardUpdate message which will tell our ScoreboardUpdate to update the score
// for a player.
#[derive(Message)]
struct ScoreboardUpdate((Entity, i32));

fn main() {
    App::new()
        // A plugin containing our gamemode logic.
        .add_plugins(king_of_the_hill_plugin)
        // Initialize our ScoreboardUpdate message and update it in the First schedule.
        .add_message::<ScoreboardUpdate>();
}
```

Bây giờ hãy _viết_ message của chúng ta sẽ cập nhật bảng điểm. Chúng ta sẽ làm điều này bằng cách tạo một query `Single` cho mục tiêu đồi mà những người chơi đang tranh giành quyền kiểm soát. Cụ thể, chúng ta sẽ tìm giá trị `Entity` người chơi được lưu trong component `CurrentHillKing`, đây là một phần của một `Entity` có component marker `HillObjective`. Sau khi có `Entity` người chơi của chúng ta, chúng ta sẽ viết một message `ScoreboardUpdate` mới chứa người chơi và giá trị cần cập nhật điểm của họ (5 trong trường hợp này).

```rust
// A system that will create a ScoreboardUpdate message.
fn write_scoreboard_update(
    // A MessageWriter to create a new message.
    mut update_writer: MessageWriter<ScoreboardUpdate>,
    // Our hill which contains the player in control of the hill.
    hill_query: Single<&CurrentHillKing, With<HillObjective>>,
) {
    // Read the Entity stored in the CurrentHillKing component on
    // the HillObjective entity.
    let current_king = hill_query.0;
    // Create a new ScoreboardUpdate message with the Entity in
    // control and a point value of 5.
    update_writer.write(ScoreboardUpdate(current_king, 5));
}
```

Tiếp theo, chúng ta cần một system để _đọc_ message của chúng ta và thực hiện một số thao tác với các giá trị được truyền vào. Với ví dụ của chúng ta, vì `ScoreboardUpdate` chứa một `Entity` của người chơi và một giá trị `i32` cho điểm số, chúng ta sẽ truy cập một `Scoreboard` resource và gọi một method để cập nhật các điểm số được chứa bên trong. Ngoài ra, chúng ta cũng có thể kiểm tra xem điểm số của bất kỳ người chơi nào có vượt quá 500 hay không, đây chính là điều kiện để trận đấu kết thúc.

```rust
// A system that will read all of the ScoreboardUpdate messages and
// update the Scoreboard resource in response.
fn read_scoreboard_update(
    mut update_reader: MessageReader<ScoreboardUpdate>,
    mut scoreboard_res: ResMut<Scoreboard>,
) {
    // Read all of the ScoreboardUpdate messages in `update_reader`.
    for score_update in update_reader.read() {
        scoreboard_res.update_score(score_update.0, score_update.1);
    }

    if scoreboard_res.highest_player_score() >= 500 {
        // If a player's score is above 500, end the game.
        println!("Game Over!");
    } else {
        // Otherwise clear the reader to prepare for the next update.
        update_reader.clear();
    }
}
```

Cuối cùng, chúng ta có thể thêm các system của mình vào các schedule tương ứng. Hãy nhớ rằng system cập nhật resource `ScoreboardUpdate` message sẽ được chạy trong schedule `First`, tức là thứ được chạy đầu tiên ở mỗi frame mới. Do đó, chúng ta sẽ muốn schedule `read_scoreboard_update` _trước_ `write_scoreboard_update`, nhưng sau khi schedule `First` hoàn tất. Schedule `PreUpdate` phù hợp cho `read_scoreboard_update`, chạy trước `Update` và tốt hơn nhiều so với `PostUpdate`, nơi chúng ta sẽ đặt `write_scoreboard_update`. Điều này ngăn chặn việc đọc nhiều message `ScoreboardUpdate` cùng lúc và cho phép các system gameplay chạy với resource `Scoreboard` đã được cập nhật mới.

```rust
fn main() {
    App::new()
        .add_plugins(king_of_the_hill_plugin)
        .add_message::<ScoreboardUpdate>()
        // The `First` schedule runs before PreUpdate, which allows our messages to be
        // updated.
        .add_systems(PreUpdate, read_scoreboard_update)
        // Once all of our gameplay systems run in Update, then we can accurately write
        // a new ScoreboardUpdate message, which will be updated in the next frame.
        .add_systems(PostUpdate, write_scoreboard_update)
    ;
}
```

Trong thực tế, cấu hình này quá đơn giản để sử dụng mà không cần thêm các chỉnh sửa. Ví dụ, vì tất cả các schedule của chúng ta đều được chạy _mỗi frame_, việc cập nhật một bảng điểm thực tế như vậy sẽ không thực tế. Tuy nhiên, bạn giờ đây có thể thấy một cách mà `Messages` có thể được sử dụng và cách chúng cần được sắp xếp để hoạt động như ý bạn muốn.

## Thay đổi Messages

Tuy nhiên, chúng ta có thể làm nhiều hơn là chỉ viết và đọc message. Một trong những ưu điểm tốt nhất của message là chúng có thể được _thay đổi_ sau khi chúng ta đã viết chúng. [`MessageMutator`](https://docs.rs/bevy/latest/bevy/ecs/message/struct.MessageMutator.html) cung cấp khả năng đọc và chỉnh sửa message của một type cụ thể. Chúng ta có thể sử dụng nó bằng cách khai báo nó như một system parameter theo cách tương tự như khi sử dụng `MessageWriter` và `MessageReader`.

```rust
// Custom message type.
#[derive(Message, Debug)]
pub struct MyMessage(pub u32);

// A system which reads and mutates all MyMessage messages.
fn my_system(mut mutator: MessageMutator<MyMessage>) {
    for message in mutator.read() {
        message.0 += 1;
        println!("received message: {:?}", message);
    }
}
```

Có một điểm cần lưu ý là `MessageMutator` không chạy song song. Đó là vì `MessageMutator` truy cập ở chế độ mutable vào resource `Messages<M>` chứa mọi message thuộc một type nhất định. Điều này cũng đúng với `MessageWriter`. Các system truy cập một trong hai chỉ có thể chạy tuần tự với nhau. Ngược lại, nhiều system _có thể_ truy cập đồng thời `MessageReader` nếu chúng chỉ truy cập `MessageReader`. Tuy nhiên, các system này vẫn không thể chạy đồng thời với những system truy cập `MessageMutator` hoặc `MessageWriter`.

Cuối cùng, `MessageWriter`, `MessageReader`, và `MessageMutator` đều truy cập resource `Messages<M>` cho một type `Message` cụ thể. Nếu bạn phát hiện rằng có một số chức năng mà ba system parameter này không thể thực hiện được với các method đã cung cấp, bạn luôn có tùy chọn truy cập trực tiếp resource `Messages<M>` bằng `Res` hoặc `ResMut`. Hãy xem nó như một system parameter giống như bất kỳ `Resource` nào khác.

```rust
// Custom message type.
#[derive(Message, Debug)]
pub struct MyMessage(pub u32);

fn message_resource(mut messages: ResMut<Messages<MyMessage>>) {
    // Drain all of the messages out of the resource,
    // and remove any message with a value of 2.
    let filtered_messages = messages.drain().filter(|message| message.0 != 2).collect();

    // Add the filtered messages back into the resource.
    messages.write_batch(filtered_messages);
}
```

## So sánh Messages và Events

Thoạt nhìn, `Messages` và [`Events`](https://docs.rs/bevy/latest/bevy/prelude/trait.Event.html) có vẻ trùng lặp về chức năng, nhưng có một số điểm khác biệt quan trọng. `Messages` không được xử lý ngay mà chỉ được xử lý vào một thời điểm cụ thể trong mỗi frame. Ta có thể ghi và đọc message bất cứ lúc nào, nhưng chỉ truy cập được các giá trị mới sau khi resource `Messages<M>` tương ứng đã được cập nhật.

Điều này mang lại cho chúng ta một khoảng thở so với `Events` và `Observers`. `Events` được thực thi theo trình tự, hoặc ngay lập tức nếu được kích hoạt bởi `World`, hoặc ở cuối của `Schedule` nếu được kích hoạt bằng `Commands`. Nếu chúng ta kích hoạt nhiều `Events` trong một frame, tất cả các event đó sẽ được đánh giá trong frame đó.

Với điều này trong tâm trí, hãy xem xét một tình huống mà `Messages` có thể hiệu quả hơn khi sử dụng `Events`.

```rust
#[derive(Message, Debug)]
pub struct TickDamage {
    entity: Entity,
    damage: i32,
}

fn deal_tick_damage(mut tick_damage_reader: MessageReader<TickDamage>, mut health_query: Query<&mut Health>) {
    tick_damage_reader.par_read().for_each(|damage_message| {
        if let Ok(mut health) = health_query.get_mut(damage_message.entity) {
            health.value -= damage_message.damage;
        }
    });
    tick_damage_reader.clear();
}
```

Trong ví dụ trên, chúng ta có một message `TickDamage` theo dõi một `Entity` và một lượng sát thương (`i32`). Trong suốt các schedule của chúng ta, chúng ta có thể sử dụng một `MessageWriter` để tích lũy các message `TickDamage`. Khi `Messages<TickDamage>` được cập nhật, chúng ta có thể sau đó áp dụng tất cả các message `TickDamage` cùng một lúc, tận dụng khả năng truy cập song song mà `MessageReader` mang lại.

Để tái hiện hành vi tương tự bằng `Events`, chúng ta sẽ phải thực hiện thêm vài bước. Trước tiên, ta phải theo dõi riêng từng entity vì chỉ muốn áp dụng `TickDamage` lên các entity tại một thời điểm duy nhất. Sau đó, ta phải đưa từng `Event` vào hàng đợi để xử lý tuần tự. Số entity chịu tác động của `TickDamage` càng lớn thì thời gian thực thi các `Events` đó càng dài.

Bằng cách sử dụng message, chúng ta tránh được sự phiền toái khi đảm bảo các entity được theo dõi riêng biệt và đạt được sự ổn định bằng cách tránh việc thực thi `Event` theo trình tự.

## Thời gian tồn tại của Message

Chúng ta đã đề cập rằng một trong những lợi ích của việc sử dụng message là chúng ta có thể _defer_ việc xử lý chúng cho đến một thời điểm sau. Điều này có thể đặt ra nhiều câu hỏi. Các message tồn tại trong bao lâu? Chúng ta có thể defer việc xử lý chúng vô hạn không? Khi nào các message bị drop hoặc xóa?

Câu trả lời ngắn gọn là mỗi `Message` được lưu trong resource `Messages<M>` có thể truy cập được cho đến hai lần gọi method `Messages::update`.

- Bạn có thể truy cập một `Message` sau khi nó được tạo, trước khi `Messages::update` được gọi.
- Các `Messages` ban đầu sau đó được di chuyển vào một phần khác của bộ nhớ (nhưng vẫn có thể truy cập được) sau khi lần đầu tiên gọi `Messages::update`.
- Sau lần gọi `Messages::update` thứ hai, app sẽ drop tập `Messages` ban đầu.

Đây là một biến thể của chiến lược double buffering. Message mới được đặt vào một buffer để các system có thể đọc. Mỗi lần gọi method `Messages::update`, buffer này đổi chỗ với buffer thứ hai. Sau lần gọi `Messages::update` thứ hai, các message bị drop, qua đó làm trống buffer và giải phóng bộ nhớ cho một tập message mới. Nếu bạn không bao giờ gọi `Messages::update`, các buffer này sẽ tiếp tục lớn dần và có thể ảnh hưởng đến hiệu năng của app.

### Messages trong FixedUpdate

Khi bạn dùng `App:add_message<M>()` để đăng ký `Message`, `Messages::update` sẽ chạy _ở mỗi frame_. Như đã đề cập ở đầu trang, nguyên nhân là `message_update_system` nằm trong schedule `First`, nghĩa là nó sẽ được cập nhật đầu tiên ở mỗi frame. Tuy nhiên, chúng ta không bị ràng buộc vào hành vi này. Nếu muốn cập nhật `Messages` trong schedule [`FixedUpdate`](https://docs.rs/bevy/latest/bevy/prelude/struct.FixedUpdate.html) để không phụ thuộc vào frame, chúng ta có thể làm theo một số cách.

Cách đầu tiên là đặt `message_update_system` thủ công vào schedule `FixedUpdate` (hoặc một schedule khác trong tập [`FixedMain`](https://docs.rs/bevy/latest/bevy/app/struct.FixedMain.html)).

```rust
fn main() {
    App::new()
        // The message_update_system will update all Messages
        // registered in your application.
        .add_systems(FixedUpdate, message_update_system);
}
```

Tuy nhiên, điều này mang tính phổ biến và sẽ cập nhật _mọi_ type `Message` trong app của bạn. Thay vào đó, có lẽ bạn sẽ muốn kiểm soát chính xác hơn những `Messages` nào được cập nhật trong `FixedUpdate` và những Messages nào được cập nhật ở mỗi frame. Chúng ta sẽ phải truy cập từng resource `Messages<M>` riêng lẻ để thực hiện điều này.

```rust
// This Message will update in the FixedUpdate schedule (every update).
#[derive(Message, Debug)]
pub struct TickDamage {
    entity: Entity,
    damage: i32,
}

// This message will update in the Update schedule (every frame).
#[derive(Message, Debug)]
pub struct WarnTickDamage {
    entity: Entity,
}

// This system will update the Message<TickDamage> resource.
fn deal_tick_damage_update(mut tick_damage_messages: ResMut<Messages<TickDamage>>) {
    tick_damage_messages.update();
}

// This system will read from the Message<TickDamage> resource
// and apply damage to entities.
fn deal_tick_damage(mut tick_damage_reader: MessageReader<TickDamage>, mut health_query: Query<&mut Health>) {
    tick_damage_reader.par_read().for_each(|damage_message| {
        if let Ok(mut health) = health_query.get_mut(damage_message.entity) {
            health.value -= damage_message.damage;
        }
    });
    tick_damage_reader.clear();
}

// This system will update the Message<WarnTickDamage> resource.
fn warn_tick_damage_update(mut warn_messages: ResMut<Messages<WarnTickDamage>>) {
    warn_messages.update();
}

// This system will read from the Message<WarnTickDamage> resource
// and print a warning message.
fn warn_tick_damage(warn_tick_damage_reader: MessageReader<WarnTickDamage>) {
    warn_tick_damage_reader.par_read().for_each(|message| {
        println!("{} will take Tick Damage!", message.entity);
    });
}

// This system will add the Message<TickDamage> and Message<WarnTickDamage>
// resources to the world.
fn add_messages(mut commands: Commands) {
    let warn_message = Messages::<WarnTickDamage>::default();
    let tick_damage_message = Messages::<TickDamage>::default();

    commands.insert_resource(warn_message);
    commands.insert_resource(tick_damage_message);
}

fn main() {
    App::new()
        .add_systems(Startup, add_messages)
        // Manually update TickDamage messages in the FixedUpdate schedule.
        .add_systems(FixedUpdate, (deal_tick_damage_update, deal_tick_damage).chain())
        // Manually update WarnTickDamage messages in the Update schedule.
        .add_systems(Update, (warn_tick_damage_update, warn_tick_damage).chain());
}
```

Bằng cách đặt `warn_tick_damage_update` trong `Update`, nó sẽ được thực thi ở mỗi frame. Trong khi đó, `deal_tick_damage_update` được đặt trong `FixedUpdate`, có nghĩa là nó sẽ chạy ở khoảng thời gian đều đặn thay vì mỗi frame.

---

[← Vòng đời của Component](09%20Vòng%20đời%20của%20Component.md) · [Mục lục](../README.md) · [Điều khiển theo thời gian →](11%20Điều%20khiển%20theo%20thời%20gian.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/messages/)
