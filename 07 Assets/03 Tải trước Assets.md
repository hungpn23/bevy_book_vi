---
aliases:
  - "Loading Assets in Advance"
source: "https://bevy.org/learn/book/assets/lifetimes/"
---

# Tải trước Assets

Asset sẽ tự động bị gỡ khi tất cả handle của nó đã bị drop. Để làm được việc này, Bevy theo dõi mọi reference được tạo cho từng asset cụ thể. Mỗi lần tạo hoặc clone một handle, reference count của asset tăng lên. Mỗi lần drop một handle, reference count giảm đi. Khi reference count về không, asset bị gỡ (còn gọi là unload). Cơ chế này tuy đơn giản nhưng có thể gây vấn đề nếu bạn drop handle khi chưa dùng xong.

Để hình dung điều này, hãy tưởng tượng chúng ta có một system `enemy_spawner` sẽ tạo ra một enemy mỗi khi một timer kết thúc. Timer được đặt ở chế độ [`TimerMode::Repeating`](https://docs.rs/bevy/latest/bevy/prelude/enum.TimerMode.html#variant.Repeating), có nghĩa là một enemy sẽ được tạo ra ở một khoảng thời gian đều đặn. Điều này có thể trông như thế này:

```rust
#[derive(Component)]
struct EnemySpawner(Timer);

fn enemy_spawner(
    time: Res<Time>,
    mut spawner: Query<&mut EnemySpawner>,
    asset_server: Res<AssetServer>,
    mut commands: Commands,
) {
    for mut spawner in spawner.iter_mut() {
        // Tick every spawner. We only want to spawn the enemy if the timer has finished
        // this frame. We are assuming that the Timer uses `TimerMode::Repeating`.
        if !spawner.tick(time.delta()).just_finished() {
            continue;
        }
        commands.spawn((
            Enemy,
            Sprite::from_image(asset_server.load("enemy.png")),
        ));
    }
}
```

Giờ hãy hình dung người chơi tiêu diệt hết kẻ địch, khiến chúng bị despawn. Khi tất cả kẻ địch đã bị despawn, các component [`Sprite`](https://docs.rs/bevy/latest/bevy/prelude/struct.Sprite.html) của chúng sẽ bị drop, kéo theo các handle `"enemy.png"` cũng bị drop. Vì không còn handle `"enemy.png"` nào tồn tại nên ảnh tương ứng với `"enemy.png"` sẽ bị gỡ do không còn được dùng.

Lần tới khi spawner cố spawn một kẻ địch mới, **nó sẽ kích hoạt việc load lại asset**. Trong lúc chờ load lại, kẻ địch có thể tạm thời biến mất vì rendering system sẽ bỏ qua các asset còn thiếu mà không báo lỗi. Tuy nhiên, những system kém linh hoạt hơn (chẳng hạn như plugin của bên thứ ba) có thể không xử lý được tình huống thiếu dữ liệu một cách êm thấm như vậy. Một số system thậm chí có thể **panic** nếu chưa có dữ liệu asset. Ngoài ra, bạn còn phải chịu chi phí load lại asset từ ổ đĩa.

Điều này chưa hẳn đã sai. Game của bạn có thể chấp nhận được hành vi ấy. Hơn nữa, khả năng load và unload dữ liệu linh hoạt theo nhu cầu còn có thể giúp giảm lượng bộ nhớ sử dụng!

Tuy nhiên, trong nhiều trường hợp, việc phải chờ vài frame để load dữ liệu asset có thể làm giảm chất lượng trải nghiệm. Với spawner tạo kẻ địch trong ví dụ này, có thể ta muốn phát một animation cụ thể ngay khi spawn kẻ địch. Nếu phải load dữ liệu _sau khi_ kẻ địch đã được spawn, ta có thể bỏ lỡ một phần animation hoặc phải hoãn phát animation trong lúc chờ load kẻ địch. Trong cả hai trường hợp, hành vi gameplay sẽ khác nhau tùy vào việc asset đã được load hay chưa.

## Tải trước

Preloading là cách tải trước dữ liệu mà bạn dự đoán sẽ cần rồi lưu các handle vừa tạo vào cache. Vì handle vẫn được giữ trong cache nên dữ liệu sẽ không bị dỡ khỏi bộ nhớ. Chúng ta có thể sửa ví dụ trước để dùng preloading, giúp spawner kẻ địch truy cập ngay handle của hình ảnh khi spawn một kẻ địch mới.

```rust
#[derive(Resource)]
struct EnemyAssets {
    sprite: Handle<Image>,
}

fn load_enemy_assets_in_startup(
    asset_server: Res<AssetServer>,
    mut commands: Commands
) {
    commands.insert_resource(EnemyAssets {
        sprite: asset_server.load("enemy.png"),
    });
}

#[derive(Component)]
struct EnemySpawner(Timer);

fn enemy_spawner(
    time: Res<Time>,
    mut spawner: Query<&mut EnemySpawner>,
    enemy_assets: Res<EnemyAssets>,
    mut commands: Commands,
) {
    for mut spawner in spawner.iter_mut() {
        if !spawner.tick(time.delta()).just_finished() {
            continue;
        }
        commands.spawn((
            Enemy,
            Sprite::from_image(enemy_assets.sprite.clone()),
        ));
    }
}
```

Giờ chúng ta gọi [`AssetServer::load`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.load) lần đầu và lưu handle đó vào một resource trong system `load_enemy_assets_in_startup`. System `enemy_spawner` về cơ bản vẫn như cũ, chỉ khác là bây giờ chúng ta dùng handle lưu trong resource `EnemyAssets` thay vì trực tiếp gọi `load`.

Vậy điều gì xảy ra trong tình huống trước đó, khi người chơi tiêu diệt hết kẻ địch? Sprite của kẻ địch sẽ không bị unload vì handle vẫn được lưu trong `EnemyAssets`. Lần tới khi spawn kẻ địch, ta chỉ cần clone lại handle từ `EnemyAssets` là có thể truy cập ngay dữ liệu asset!

Tất nhiên, nhược điểm là hình ảnh sprite sẽ luôn nằm trong bộ nhớ. Nó chiếm bộ nhớ ngay cả khi không được sử dụng (ví dụ, khi không có spawner kẻ địch nào). Dù vậy, **nhìn chung chúng tôi khuyên bạn nên tải trước asset**. Cách này giúp logic gameplay đơn giản và đáng tin cậy hơn.

<a name="Chờ tải Assets"></a>

## Chờ tải Assets

Dù gọi là “tải trước”, game của bạn sẽ không chờ asset tải xong. Điều đó có nghĩa là các system sẽ không tạm dừng để đợi tải asset. Hoàn toàn có khả năng game vẫn còn thiếu asset trong vài frame đầu tiên. Trong ví dụ trước, dù đã gọi [`AssetServer::load`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.load) và lưu handle của asset vào một resource, chúng ta vẫn không được bảo đảm rằng asset đã tải xong.

Để giải quyết vấn đề này, chúng ta cần chờ các asset của chúng ta được tải **trước** khi bắt đầu game. Về cơ bản, chúng ta cần một màn hình tải - hoặc ít nhất là một cách để biết khi nào các asset của chúng ta đã được tải.

> [!info]
>
> Có đủ cách triển khai màn hình chờ tải (thậm chí có những cách mà việc gọi đó là màn hình chờ cũng gây tranh cãi, chẳng hạn như animation “lách qua một khe hẹp” khét tiếng). Những cách này thường phụ thuộc vào từng game nên không thể trình bày hết mọi tình huống. Vì vậy, chúng ta sẽ tập trung vào cách nhận biết khi nào asset đã tải xong.
>

Các công cụ cơ bản để làm việc này là [`AssetServer::is_loaded`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded), [`AssetServer::is_loaded_with_dependencies`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded_with_dependencies) và [`AssetServer::is_loaded_with_direct_dependencies`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded_with_direct_dependencies). Chúng cho phép bạn kiểm tra load state hiện tại của một handle. Cụ thể, [`AssetServer::is_loaded`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded) kiểm tra xem bản thân asset đã load xong chưa. Method [`AssetServer::is_loaded_with_direct_dependencies`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded_with_direct_dependencies) kiểm tra xem asset và các dependency trực tiếp của nó đã load xong chưa. Method [`AssetServer::is_loaded_with_dependencies`](https://docs.rs/bevy/latest/bevy/prelude/struct.AssetServer.html#method.is_loaded_with_dependencies) kiểm tra xem asset và **tất cả** dependency của nó đã load xong chưa, kể cả những dependency được tìm thấy khi duyệt đệ quy. Để áp dụng vào ví dụ trước, ta có thể implement method `is_loaded` cho struct `EnemyAssets` như sau.

```rust
impl EnemyAssets {
    fn is_loaded(&self, asset_server: &AssetServer) -> bool {
        // In general, we recommend using `is_loaded_with_dependencies`, since other
        // asset types may have more complex requirements to be usable.
        asset_server.is_loaded_with_dependencies(&self.sprite)
        // If we had more handles here, we could just `&&` them all together.
    }
}
```

Bây giờ, tất cả chúng ta cần làm là ngăn system `enemy_spawner` chạy cho đến khi `EnemyAssets` được tải. Một cách tiếp cận trực tiếp là sử dụng một [state](../03%20Control%20Flow/04%20States.md) để kiểm tra xem các system gameplay có nên chạy hay không.

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .init_state::<AssetsState>()
        .add_systems(Startup, load_enemy_assets_in_startup)
        .add_systems(Update,
            wait_until_enemy_assets_loaded
                .run_if(in_state(AssetsState::Loading))
        )
        .add_systems(FixedUpdate,
            enemy_spawner
                .run_if(in_state(AssetsState::Loaded))
        )
        .run()
}

#[derive(States, Clone, Copy, PartialEq, Eq, Hash, Debug, Default)]
enum AssetsState {
    #[default]
    Loading,
    Loaded,
}

fn wait_until_enemy_assets_loaded(
    enemy_assets: Res<EnemyAssets>,
    asset_server: Res<AssetServer>,
    mut next_state: ResMut<NextState<AssetsState>>
) {
    if !enemy_assets.is_loaded(&asset_server) {
        return;
    }
    next_state.set(AssetsState::Loaded);
}
```

### Tự động kiểm tra trạng thái tải

Tự viết method `EnemyAssets::is_loaded` có thể khá rườm rà (và dễ xảy ra lỗi). Ví dụ, khi thêm một field vào `EnemyAssets`, ta có thể quên cập nhật function `EnemyAssets::is_loaded`. May thay, Bevy cung cấp một số công cụ có thể thay thế hoàn toàn `EnemyAssets::is_loaded` của chúng ta. Cụ thể, [`VisitAssetDependencies`](https://docs.rs/bevy/latest/bevy/asset/trait.VisitAssetDependencies.html) là một trait (đồng thời là derive macro) cho phép định nghĩa những type có thể liệt kê tất cả asset mà chúng tham chiếu tới. Ví dụ, ta có thể làm như sau với `EnemyAssets` của mình.

```rust
#[derive(Resource, VisitAssetDependencies)]
struct EnemyAssets {
    #[dependency]
    sprite: Handle<Image>,
    #[dependency]
    weapon: Handle<Image>,
}
```

Bây giờ chúng ta có thể xóa `EnemyAssets::is_loaded` và thay vì đó gọi `asset_server.are_dependencies_loaded(&enemy_assets)`. Miễn là chúng ta đánh dấu tất cả các handle (và các field chứa handle) với `#[dependency]`, function này sẽ ngay lập tức cho chúng ta biết liệu tất cả asset của chúng ta đã được tải hay chưa.

> [!warning]
>
> Attribute `#[dependency]` hỗ trợ mọi type implement [`VisitAssetDependencies`](https://docs.rs/bevy/latest/bevy/asset/trait.VisitAssetDependencies.html), dù là một handle đơn lẻ hay cả một struct. Bạn có thể dùng nó để tạo các cấu trúc phức tạp. Chẳng hạn như sau.
>
> ```rust
> #[derive(Resource, VisitAssetDependencies)]
> struct EnemyAssets {
>     #[dependency]
>     sprite: Handle<Image>,
>     #[dependency]
>     weapon: Handle<Image>,
>     #[dependency]
>     sounds: CharacterSounds,
> }
>
> #[derive(VisitAssetDependencies)]
> struct CharacterSounds {
>     #[dependency]
>     state_to_sound: HashMap<String, Handle<AudioSource>>,
> }
> ```
>

---

[← Asset Framework của Bevy](02%20Asset%20Framework%20của%20Bevy.md) · [Mục lục](../README.md) · [Assets tùy chỉnh →](04%20Assets%20tùy%20chỉnh.md) · [Bản gốc](https://bevy.org/learn/book/assets/lifetimes/)
