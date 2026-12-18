---
aliases:
  - "Resources"
source: "https://bevy.org/learn/book/storing-data/resources/"
---

# Resources

Resources biểu diễn dữ liệu toàn cục được dùng chung, tồn tại độc lập với từng entity cụ thể và có thể được bất kỳ system nào trong ứng dụng truy cập. Trong khi component gắn với từng entity, resource cho phép lưu dữ liệu dạng singleton như thiết lập game, asset handle, thông tin thời gian hay bất kỳ state nào cần được nhiều system truy cập.

Để tạo một resource type mới, bạn chỉ cần tạo một `struct` hoặc `enum` trong Rust rồi dùng derive cho trait [`Resource`](https://docs.rs/bevy/latest/bevy/prelude/trait.Resource.html).

```rs
#[derive(Resource)]
struct AudioSettings {
    music_volume: f32,
    speech_volume: f32,
    effects_volume: f32,
}
```

Với mỗi resource type `T` riêng biệt, chỉ có thể có một instance của type đó trong [`World`](https://docs.rs/bevy/latest/bevy/ecs/world/struct.World.html) của Bevy. Nếu có thể cần đến nhiều instance, bạn hãy cân nhắc dùng [entities và components](02%20Entities%20có%20Components.md) thay cho resource.

Bevy sử dụng resource cho nhiều tính năng tích hợp sẵn của engine. Ví dụ, [`AssetServer`](https://docs.rs/bevy/latest/bevy/asset/struct.AssetServer.html) của Bevy là một resource.

## Truy cập Resources

Để truy cập giá trị của một resource trong system, hãy dùng [`Res`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Res.html) nếu cần truy cập immutable và [`ResMut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.ResMut.html) nếu cần truy cập mutable.

```rs
fn audio_settings_system(settings: Res<AudioSettings>) {
    println!("Music volume: {}", settings.music_volume);
    println!("Speech volume: {}", settings.speech_volume);
    println!("Effects volume: {}", settings.effects_volume);
}

fn update_music_volume(mut settings: ResMut<AudioSettings>) {
    // Adjust the music volume
    settings.music_volume = 0.8;
}
```

## Khởi tạo Resources

Thông thường, các resource được tạo ra trong quá trình khởi tạo app và tồn tại cho đến khi [`App`](https://docs.rs/bevy/latest/bevy/prelude/struct.App.html) kết thúc. Để chèn một resource với giá trị cụ thể, hãy gọi `.insert_resource()`:

```rs
App::new()
    .add_plugins(DefaultPlugins)
    .insert_resource(AudioSettings {
        music_volume: 0.7,
        speech_volume: 0.7,
        effects_volume: 0.6,
    });
```

Ngoài ra, bạn cũng có thể chèn giá trị mặc định của một resource bằng `.init_resource<T>`:

```rs
App::new()
    .add_plugins(DefaultPlugins)
    .init_resource::<AudioSettings>();
```

Để làm được điều này, resource phải implement [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html) hoặc [`FromWorld`](https://docs.rs/bevy/latest/bevy/prelude/trait.FromWorld.html). Trait thứ hai cho phép bạn tạo một instance mới của type đó bằng dữ liệu đã có trong world của Bevy.

## Resources động

Bạn cũng có thể chèn và loại bỏ resource ở thời gian thực:

```rs
fn setup_audio_settings(mut commands: Commands) {
    // add (or overwrite if existing) a resource, with the given value
    commands.insert_resource(AudioSettings {
        music_volume: 0.7,
        speech_volume: 0.7,
        effects_volume: 0.6,
    });
    // ensure resource exists (create it with its default value if necessary)
    commands.init_resource::<AudioSettings>();
    // remove a resource (if it exists)
    commands.remove_resource::<AudioSettings>();
}
```

Bạn cũng có thể làm điều tương tự thông qua truy cập world trực tiếp:

```rs
fn setup_audio_settings(world: &mut World) {
    // The same methods as used with Commands are also available here, but
    // we can do more elaborate things:

    // Check if resource exists:
    if !world.contains_resource::<AudioSettings>() {
        // Get access to a resource, inserting if unavailable
        let music_volume = world.get_resource_or_insert_with(
            || AudioSettings {
                music_volume: 0.7,
                speech_volume: 0.7,
                effects_volume: 0.6,
            }).music_volume;
    }
}
```

> [!warning]
> **Cảnh báo**
>
> Hãy cẩn thận khi truy cập các resource có thể không tồn tại. Việc cố gắng tiêm một resource không tồn tại bằng [`Res`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.Res.html) hoặc [`ResMut`](https://docs.rs/bevy/latest/bevy/ecs/system/struct.ResMut.html) sẽ gây ra panic. Bạn có thể tránh điều này bằng cách bọc resource trong `Option`:
>
> ```rs
> fn audio_settings_system(settings_res: Option<Res<AudioSettings>>) {
>     if let Some(settings) = settings_res {
>         // Do stuff with audio settings
>     }
> }
> ```
>

## So sánh Resources và Singleton Entities

Không phải singleton object nào cũng cần được lưu dưới dạng resource. Trong một số trường hợp, có thể bạn cũng không muốn làm vậy. Bất kỳ dữ liệu nào lưu được trong resource đều có thể lưu dưới dạng component trên một singleton entity. Chọn cách nào tốt hơn là một quyết định thiết kế đòi hỏi bạn cân nhắc một số yếu tố đánh đổi.

Ưu điểm của resource là đơn giản và dễ dùng. Bạn chỉ cần rất ít code để đọc hoặc ghi dữ liệu lưu trong resource. Truy cập dữ liệu trong component phức tạp hơn và đòi hỏi nhiều bước. Đầu tiên, bạn phải truy cập được entity, sau đó mới đến các component của nó. Thường thì bạn sẽ cần viết một query.

Resource phù hợp khi dữ liệu _thực sự_ là duy nhất và _sẽ luôn_ là duy nhất. Ví dụ, trên một thiết bị chỉ có thể có một mức âm lượng tổng, nên việc cho phép nhiều instance là không hợp lý.

Tuy nhiên, đôi khi thứ mà thoạt nhìn có vẻ là singleton lại không phải singleton.

Ví dụ, hiện tại có thể chỉ có một instance của một type, nhưng có lẽ trong tương lai sẽ có nhiều hơn. Game single-player của bạn chỉ hỗ trợ một game controller _hiện tại_, nhưng nếu bạn quyết định biến nó thành game co-op chia màn hình _sau này_ thì sao? Lúc đó bạn sẽ cần nhiều hơn một gamepad.

Một object cũng không thể là resource nếu vào bất kỳ thời điểm nào nó sẽ thuộc về một collection lớn hơn. Chẳng hạn, giả sử game có struct `PlayerAvatar` biểu diễn object mà người chơi điều khiển và di chuyển. Nếu phải render và mô phỏng `PlayerAvatar` bằng các system ECS dùng chung, ta không thể dùng nó làm resource vì nó thuộc một collection lớn hơn nên không còn là duy nhất.

Cuối cùng, một resource chỉ có thể là một `struct` hoặc `enum` duy nhất. Nếu object được ghép từ nhiều struct thì bạn nên dùng component.

---

[← Queries](05%20Queries.md) · [Mục lục](../README.md) · [Relations →](07%20Relations.md) · [Bản gốc](https://bevy.org/learn/book/storing-data/resources/)
