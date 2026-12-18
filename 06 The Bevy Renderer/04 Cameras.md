---
aliases:
  - "Cameras"
source: "https://bevy.org/learn/book/the-renderer/camera-driven/"
---

# Cameras

**Cameras** quyết định những gì renderer của Bevy có thể hiển thị. Nếu không có [`Camera`](https://docs.rs/bevy/latest/bevy/camera/struct.Camera.html) nào nhìn thấy một thứ, renderer sẽ không cố hiển thị nó. Bạn có thể hình dung mỗi `Camera` là một góc nhìn cụ thể vào những gì đang diễn ra trong game. Camera có thể nhìn qua vai nhân vật, lơ lửng phía trên scene hoặc thậm chí được đặt ngang tầm mắt để thể hiện góc nhìn thứ nhất.

Trong nội bộ, camera được sử dụng ở nhiều nơi trong quá trình hiển thị. Như chúng ta đã thấy ở [trang Pipelined Rendering](03%20Pipelined%20Rendering.md), Bevy sao chép dữ liệu từ Main `World` sang Render `World` trước khi gửi nó đến GPU để hiển thị. Mỗi `Camera` đóng vai trò là filter cho dữ liệu đó, cho phép renderer biết dữ liệu nào nên được hiển thị và dữ liệu nào có thể bị bỏ qua dựa trên những gì `Camera` có thể nhìn thấy.

Camera cũng quy định các render system nào sẽ chạy dựa trên component [`CameraRenderGraph`](https://docs.rs/bevy/latest/bevy/render/camera/struct.CameraRenderGraph.html). Component này chứa một [`Schedule`](https://docs.rs/bevy/latest/bevy/prelude/struct.Schedule.html), và các system được đặt trong `Schedule` này chỉ chạy nếu có một camera entity chứa component `CameraRenderGraph` được chỉ định tồn tại trong một scene. Bevy cung cấp các schedule [`Core2d`](https://docs.rs/bevy/latest/bevy/core_pipeline/struct.Core2d.html) và [`Core3d`](https://docs.rs/bevy/latest/bevy/core_pipeline/struct.Core3d.html) mặc định, chúng được kích hoạt bằng cách thêm component [`Camera2d`](https://docs.rs/bevy/latest/bevy/prelude/struct.Camera2d.html) hoặc [`Camera3d`](https://docs.rs/bevy/latest/bevy/prelude/struct.Camera3d.html) vào một camera entity. Ngược lại, bạn có thể tạo một render `Schedule` tùy chỉnh và cung cấp nó cho một camera entity thông qua `CameraRenderGraph`.

## Component Camera

Bevy cung cấp một component [`Camera`](https://docs.rs/bevy/latest/bevy/camera/struct.Camera.html) có thể được thêm vào một entity. Mỗi struct `Camera` chứa nhiều field để điều chỉnh các thuộc tính của camera, như sub views, thứ tự, và thậm chí là một nút bật/tắt để kích hoạt hoặc vô hiệu hóa camera.

```rust
// A basic, default camera entity.
commands.spawn(Camera::default());
```

Tuy nhiên, một component `Camera` không chứa đủ thông tin về nó một mình. Như chúng ta đã đề cập ở trên, một component [`CameraRenderGraph`](https://docs.rs/bevy/latest/bevy/render/camera/struct.CameraRenderGraph.html) cũng cần được có mặt để camera thực sự tạo ra một hình ảnh được hiển thị. Nếu bạn quên bao gồm một component `CameraRenderGraph`, game của bạn sẽ phát ra một lỗi ở runtime.

```rust
// Create a new camera entity that uses the `Core3D` render graph.
commands.spawn((
   Camera::default(),
   CameraRenderGraph::set(Core3d), 
));
```

Ngoài ra, nếu bạn biết rằng mình chỉ cần một camera cơ bản, bạn có thể sử dụng component [`Camera3d`](https://docs.rs/bevy/latest/bevy/prelude/struct.Camera3d.html) (hoặc [`Camera2d`](https://docs.rs/bevy/latest/bevy/prelude/struct.Camera2d.html) cho camera 2D), nó sẽ tự động thực hiện mọi thứ cho bạn.

```rust
// Create a new 2D camera.
commands.spawn(Camera2d::default());

// Create a new 3D camera.
commands.spawn(Camera3d::default());
```

Camera cũng cần có vị trí trong `World`. Ta có thể đặt vị trí này bằng component [`Transform`](https://docs.rs/bevy/latest/bevy/prelude/struct.Transform.html). Nếu bạn không chỉ định, Bevy sẽ tự chèn một component `Transform`, đặt entity camera tại `0, 0, 0` trong `World` và không xoay nó.

```rust
// Create a new 3D camera entity at location `0.0, 0.0, 5.0`.
commands.spawn((
    Camera3d::default(),
    Transform::from_xyz(0.0, 0.0, 5.0),
));
```

### Các projection của camera

Sau khi thiết lập `Camera` cơ bản, có thể bạn muốn điều chỉnh hình dạng của ảnh được render. Một yếu tố quyết định hình dạng đó là type [`Projection`](https://docs.rs/bevy/latest/bevy/prelude/enum.Projection.html) của camera. Một `Projection` mô tả cách chuyển các object trong scene ảo thành ảnh phẳng. Cụ thể, mỗi projection là một ma trận 4x4 biến đổi các điểm từ world space (những gì `Camera` đang nhìn) sang screen space (ảnh phẳng mà `Camera` render ra).

> [!info]
> #### Frustum Culling
>
> Bạn còn nhớ chúng ta đã nói mỗi `Camera` giúp lọc dữ liệu được sao chép vào Render `World` chứ? Bevy thực hiện [frustum culling](https://en.wikipedia.org/wiki/Hidden-surface_determination#Viewing-frustum_culling) trên phần dữ liệu đã sao chép để xác định những gì từng `Camera` thực sự nhìn thấy. “Frustum” được xác định từ vị trí (`Transform`) và `Projection` của mỗi `Camera`.
>
> Dữ liệu nằm trong frustum đó được render, còn dữ liệu nằm ngoài thì được bỏ qua. Cách này giúp tiết kiệm tài nguyên. Nếu không có `Camera` nào nhìn thấy một thứ thì liệu có cần tốn tài nguyên để render nó không?
>

Component [`Projection`](https://docs.rs/bevy/latest/bevy/prelude/enum.Projection.html) là một enum có các variant `Perspective`, `Orthographic` và `Custom`. Mỗi variant là một wrapper bọc một struct chứa các giá trị mà projection tương ứng thực sự dùng, lần lượt là [`PerspectiveProjection`](https://docs.rs/bevy/latest/bevy/prelude/struct.PerspectiveProjection.html), [`OrthographicProjection`](https://docs.rs/bevy/latest/bevy/prelude/struct.OrthographicProjection.html) và [`CustomProjection`](https://docs.rs/bevy/latest/bevy/camera/struct.CustomProjection.html). Trang này chỉ đề cập đến hai projection `Perspective` và `Orthographic`, nhưng bạn có thể tìm ví dụ về `CustomProjection` trong [thư mục Camera trong các ví dụ của Bevy Engine](https://github.com/bevyengine/bevy/blob/main/examples/camera/custom_projection.rs).

```rust
// Create a new 3D camera with a Perspective projection.
commands.spawn((
    Camera3d::default(),
    Transform::from_xyz(0.0, 0.0, 5.0),
    Projection::Perspective(
        PerspectiveProjection::default(),
    ),
))
```

#### Perspective Projection

[`PerspectiveProjection`](https://docs.rs/bevy/latest/bevy/prelude/struct.PerspectiveProjection.html) là chế độ quan sát mặc định của game 3D. Khi chuyển sang clip space, object ở xa trông nhỏ hơn object ở gần. Để điều chỉnh cách projection hoạt động, bạn có thể thay đổi giá trị của các field như `fov` (field of view), `near` (near clipping plane) và `far` (far clipping plane), cùng nhiều field khác.

```rust
// Create a new 3D camera with a custom Perspective projection.
commands.spawn((
    Camera3d::default(),
    Transform::from_xyz(0.0, 0.0, 5.0),
    Projection::Perspective(
        PerspectiveProjection {
            fov: 70.0,
            near: 0.1,
            far: 1000.0,
            ..default()
        },
    ),
))
```

#### Orthographic Projection

[`OrthographicProjection`](https://docs.rs/bevy/latest/bevy/prelude/struct.OrthographicProjection.html) là lựa chọn mặc định cho game 2D. Các object giữ nguyên kích thước dù ở cách camera bao xa. Cũng như với `PerspectiveProjection`, hai field `near` và `far` điều chỉnh khoảng cách giới hạn vùng render các object. Tuy nhiên, vì đang dùng `OrthographicProjection` nên ta không có các field như `fov` để điều chỉnh. Thay vào đó, ta dùng các field như `viewport_origin` (tâm của `RenderTarget`) và `scale` (điều chỉnh kích thước các object trong tầm nhìn) để kiểm soát hình dạng của ảnh 2D.

```rust
// Create a new 2D camera with a custom Orthographic projection.
commands.spawn((
    Camera2d::default(),
    Transform::from_xyz(0.0, 0.0, 5.0),
    Projection::Orthographic(
        OrthographicProjection {
            viewport_origin: Vec2(0.5, 0.5),
            scaling_mode: ScalingMode::Fixed {
                width: 200.0,
                height: 100.0,
            },
            scale: 1.0,
            near: 0.1,
            far: 1000.0,
            ..default()
        },
    ),
))
```

> [!info]
> ##### Orthographic Scaling Mode
>
> Có nhiều cách thay đổi kích thước object trong chế độ xem Orthographic. Dù field `scale` kiểm soát hệ số phóng to hoặc thu nhỏ chung của projection, ta vẫn phải xác định cách quan sát chính game world. Bạn có thể chọn một trong các variant của enum [`ScalingMode`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html) để quyết định cách các object trong tầm nhìn của camera thay đổi kích thước.
>
> Variant đơn giản nhất là [`WindowSize`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.WindowSize). Với variant này, số pixel của cửa sổ tương ứng theo tỉ lệ 1:1 với độ dài tính bằng world unit mà projection hiển thị. Điều này có nghĩa là một sprite có ảnh 64x64 sẽ hiển thị với chiều rộng 64 pixel và chiều cao 64 pixel. Tuy nhiên, cách này không thích ứng với các kích thước màn hình khác nhau. Người chơi dùng màn hình có độ phân giải khác nhau sẽ nhìn thấy những vùng rất khác nhau trong game của bạn.
>
> Một lựa chọn khác là variant [`Fixed`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.Fixed), cho phép bạn tự chỉ định kích thước của projection. Khi bạn cung cấp giá trị `f32` cho cả hai field `width` và `height`, projection sẽ luôn hiển thị cùng một vùng của game world dù cửa sổ có thay đổi kích thước thế nào. Tuy nhiên, hãy lưu ý rằng cách này sẽ làm ảnh bị kéo giãn, thường là điều bạn không mong muốn.
>
> Các variant [`AutoMin`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.AutoMin) và [`AutoMax`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.AutoMax) hoạt động tương tự như variant `WindowSize`, ngoại trừ việc các trục không thể nhỏ hơn một giá trị tối thiểu hoặc tối đa đã cho.
>
> Cuối cùng, [`FixedVertical`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.FixedVertical) và [`FixedHorizontal`](https://docs.rs/bevy/latest/bevy/camera/enum.ScalingMode.html#variant.FixedHorizontal) sẽ duy trì một giá trị dọc hoặc ngang cố định trong khi giá trị còn lại sẽ khớp với tỷ lệ.
>

## Sử dụng nhiều Camera

Thoạt đầu, việc dùng nhiều camera cùng lúc có vẻ trái với trực giác. Người chơi mỗi lúc chỉ nhìn vào một thứ, vậy tại sao lại cần nhiều camera? Dùng nhiều camera cho phép bạn render `World` từ những góc nhìn khác nhau. Chuyển qua lại giữa các góc nhìn (hoặc hiển thị chúng cùng lúc) có thể tiện hơn rất nhiều so với việc phải thực sự di chuyển camera giữa các vị trí.

Lấy ví dụ các game co-op chơi cùng máy. Trừ khi bạn giới hạn người chơi trong một khu vực nhỏ mà một camera có thể bao quát đầy đủ, có lẽ bạn sẽ muốn mỗi người chơi có một camera riêng. Như vậy, mỗi người có thể nhìn theo góc nhìn của mình mà không bị góc nhìn của người khác cản trở.

Hoặc có thể bạn muốn người chơi xem hình ảnh trực tiếp từ một khu vực mà họ không có mặt hoặc không nhìn thấy. Bạn có thể đặt một camera hướng về khu vực muốn hiển thị rồi render góc nhìn của camera đó vào một `Image` để cho người chơi xem.

Bạn làm được những việc này vì mỗi `Camera` hoạt động độc lập. Thay đổi thuộc tính hoặc thiết lập của một `Camera` không ảnh hưởng đến các `Camera` khác trong `World`. Bạn có thể dùng một `Camera` với `PerspectiveProjection` để biểu diễn góc nhìn của người chơi, trong khi một `Camera` khác dùng `OrthographicProjection` để hiển thị bản đồ hoặc hình ảnh phủ lên trên.

Việc sử dụng nhiều `Camera` không phải là miễn phí về mặt tính toán. Mỗi `Camera` mà bạn đặt trong `World` sẽ chạy một bản sao của `CameraRenderGraph` được gán cho nó. Ví dụ, điều này có nghĩa là mỗi render system mà bạn đặt trong `Core3d` schedule sẽ chạy cho mỗi `Camera` có component `CameraRenderGraph` chứa `Core3d`. Hãy cố gắng suy nghĩ kỹ về những render system thực sự cần thiết mà mỗi `Camera` phải sử dụng, và tránh việc lặp lại nhiều system phức tạp giữa các `Camera` khi có thể.

### Render Targets

Ta dùng `Camera` để quan sát `World` từ một góc cụ thể, nhưng sau khi thu được hình ảnh đã render thì ta đưa nó đi đâu? [`RenderTarget`](https://docs.rs/bevy/latest/bevy/camera/enum.RenderTarget.html) là nơi camera render hình ảnh mà nó nhìn thấy. `RenderTarget` có thể chuyển hình ảnh của camera đến một số đích khác nhau, phổ biến nhất là [`Window`](https://docs.rs/bevy/latest/bevy/prelude/struct.Window.html) (người chơi nhìn thấy trên màn hình) hoặc asset [`Image`](https://docs.rs/bevy/latest/bevy/image/struct.Image.html) (có thể lưu trữ hoặc hiển thị lại cho người chơi). Ví dụ, variant [`RenderTarget::Image`](https://docs.rs/bevy/latest/bevy/camera/enum.RenderTarget.html#variant.Image) chứa một struct [`ImageRenderTarget`](https://docs.rs/bevy/latest/bevy/camera/struct.ImageRenderTarget.html), cho phép bạn ghi hình ảnh của camera vào một asset [`Image`](https://docs.rs/bevy/latest/bevy/image/struct.Image.html).

Tuy nhiên, có lẽ bạn sẽ dùng variant [`RenderTarget::Window`](https://docs.rs/bevy/latest/bevy/camera/enum.RenderTarget.html#variant.Window) nhiều nhất vì nó render góc nhìn của camera lên màn hình người chơi thông qua một [`Window`](https://docs.rs/bevy/latest/bevy/prelude/struct.Window.html). Đây là `RenderTarget` mặc định của mọi `Camera`, trừ khi bạn chỉ định khác đi.

Theo mặc định, `RenderTarget::Window` render góc nhìn của mỗi camera trên toàn bộ kích thước của `Window`. Tuy nhiên, chúng ta không nhất thiết phải dùng hết cửa sổ. Struct `Camera` có field `viewport` chứa giá trị `Option<Viewport>`. Struct [`Viewport`](https://docs.rs/bevy/latest/bevy/camera/struct.Viewport.html) xác định vùng thực tế trong `RenderTarget` mà `Camera` có thể render lên. Bạn có thể tạo một struct `Viewport` rồi gán cho `Camera` để chỉ render góc nhìn của camera đó vào một vùng cụ thể của `Window` trong game.

Đây là cách bạn có thể dễ dàng tạo các game chia màn hình trong Bevy. Sử dụng hai camera, chúng ta gán cho mỗi camera một [`Viewport`](https://docs.rs/bevy/latest/bevy/camera/struct.Viewport.html) chiếm một nửa kích thước tổng của [`Window`](https://docs.rs/bevy/latest/bevy/prelude/struct.Window.html). Các camera bổ sung sẽ chia kích thước `Viewport` tiếp theo, với bốn camera thì mỗi cái nhận được một phần tư kích thước tổng của `Window`.

Thay vì chỉ đặt chúng cạnh nhau, các camera cũng có thể được xếp chồng lên nhau. Trường `order` trên struct `Camera` xác định thứ tự các hình ảnh được hiển thị. Các `Camera` có số `order` thấp hơn sẽ được hiển thị trước và nằm phía sau các `Camera` có số `order` cao hơn.

### Render Layers

Thêm nhiều camera vào game của bạn có thể mang lại nhiều lợi ích, nhưng cũng có thể giới thiệu một số thách thức. Hai camera có thể hướng về cùng một hướng hoặc nhìn vào cùng một khu vực, nhưng bạn có thể không muốn chúng nhìn thấy những thứ giống nhau.

Đối với các trường hợp như vậy, chúng ta có thể sử dụng **render layers** để tách biệt các entity mà mỗi `Camera` có thể nhìn thấy. Việc chèn một component [`RenderLayers`](https://docs.rs/bevy/latest/bevy/camera/visibility/struct.RenderLayers.html) với số layer được chỉ định vào một entity camera có nghĩa là `Camera` đó có thể nhìn thấy bất kỳ entity nào nằm ở layer render đó. Chúng ta cũng có thể làm điều tương tự cho một entity không phải là camera, bằng cách thêm một component `RenderLayers` với số cụ thể để đảm bảo rằng nó chỉ sẽ được nhìn thấy bởi các entity camera có component `RenderLayers` với số layer khớp.

```rust
// All environment entities are on layer 1.
const ENVIRONMENT_LAYER: usize = 1;

// Create a new entity with a `RenderLayers` component on layer 1.
fn spawn_environment(mut commands: Commands) {
    commands.spawn((
        Transform::default(),
        RenderLayers::layer(ENVIRONMENT_LAYER),
        ...
    ));
}

fn spawn_player(mut commands: Commands) {
    // Entities without a specified `RenderLayers` component will
    // be placed on layer 0.
    commands.spawn((
        Transform::default(),
        ...
    ));
}
```

Render layer là một giá trị bitmask, nên bạn không bị giới hạn ở một render layer duy nhất. Để thêm `Camera` hoặc entity khác vào nhiều render layer, bạn có thể gọi method [`RenderLayers::from_layers()`](https://docs.rs/bevy/latest/bevy/camera/visibility/struct.RenderLayers.html#method.from_layers) và truyền vào một reference đến mảng các giá trị `usize`. Ngoài ra, `RenderLayers` còn cung cấp một số method tương ứng với các phép toán bitwise khác nhau để bạn so sánh các render layer của từng entity.

```rust
// This function spawns a new light on layers 0 and 1.
fn add_light_to_render_layer(
    mut commands: Commands,
) {
    commands.spawn((
        PointLight::default(),
        Transform::from_translation(Vec3::new(0.0, 0.0, 10.0)),
        RenderLayers::layer(0).with(1),
    ));
}
```

Một trường hợp sử dụng phổ biến của [`RenderLayers`](https://docs.rs/bevy/latest/bevy/camera/visibility/struct.RenderLayers.html) là thiết lập camera góc nhìn thứ nhất cho phép người chơi chọn field of view. Người chơi có thể quyết định xem họ muốn nhìn bao quát xung quanh hay chỉ tập trung vào những gì trước mặt. Lựa chọn này không nên ảnh hưởng đến công cụ hay vũ khí họ đang cầm. Đây là lúc các render layer riêng biệt phát huy tác dụng.

Bạn có thể đặt công cụ hoặc vũ khí trên một render layer với field of view cố định. Môi trường xung quanh người chơi nằm trên một render layer khác, chịu ảnh hưởng của giá trị field of view mà người chơi chọn. Nhờ đó, người chơi có thể trải nghiệm game theo ý muốn mà vật phẩm đang sử dụng vẫn giữ nguyên hình dáng và vẫn dễ nhìn.

Một ví dụ về cấu hình camera góc nhìn đầu tiên sử dụng [`RenderLayers`](https://docs.rs/bevy/latest/bevy/camera/visibility/struct.RenderLayers.html) có sẵn trong [thư mục Camera trong các ví dụ của Bevy Engine](https://github.com/bevyengine/bevy/blob/main/examples/camera/first_person_view_model.rs).

### ClearColor

Hãy tưởng tượng bạn render một scene chỉ có một khối lập phương (tất nhiên là còn có camera và ánh sáng để nhìn thấy nó). Khi compile và chạy thử chương trình, bạn sẽ thấy khối lập phương và khoảng không xung quanh nó. Nhưng nếu bạn di chuyển camera để xem khối lập phương từ các góc khác nhau, điều gì sẽ lấp đầy vùng trong `Viewport` mà khối lập phương từng chiếm chỗ nhưng giờ không còn ở đó nữa?

Nếu không thiết lập hay điều chỉnh gì, bạn vẫn thấy khối lập phương. Chính xác hơn, bạn thấy phần khối lập phương từng nằm trong vùng đó của `Viewport` ở frame trước. Hiện tượng này gọi là hiệu ứng “hall of mirrors”, xuất hiện khi một vùng của `Viewport` không có gì để render. Nếu không có gì để render thì `Viewport` đâu cần cập nhật! May thay, Bevy có sẵn cách xử lý hiện tượng hình ảnh gây chóng mặt này.

Bevy sẽ tự động xóa `Viewport` của frame trước và sau đó hiển thị một màu đơn, đồng nhất. Bạn có thể nghĩ đến nó giống như một màu "nền" nằm phía sau các frame đã được render. Chúng ta gọi đây là [`ClearColor`](https://docs.rs/bevy/latest/bevy/camera/struct.ClearColor.html), và nó được lưu trong một [`Resource`](https://docs.rs/bevy/latest/bevy/prelude/trait.Resource.html) có thể truy cập toàn cục để mỗi `Camera` trong một scene có thể sử dụng nó. Bên trong `ClearColor` là một giá trị [`Color`](https://docs.rs/bevy/latest/bevy/prelude/enum.Color.html) mà tất cả các camera sẽ sử dụng theo mặc định.

Tuy nhiên, nếu muốn, bạn có thể đặt `ClearColor` riêng cho mỗi `Camera`. Field `clear_color` chứa một enum [`ClearColorConfig`](https://docs.rs/bevy/latest/bevy/prelude/enum.ClearColorConfig.html) cho phép bạn chọn resource [`ClearColor`](https://docs.rs/bevy/latest/bevy/camera/struct.ClearColor.html) mặc định, một giá trị [`Color`](https://docs.rs/bevy/latest/bevy/prelude/enum.Color.html) tùy chỉnh hoặc `None` nếu muốn camera vẽ chồng lên nội dung đã có trong `Viewport`.

Vậy khi nào bạn nên chọn `None`? Đôi khi bạn muốn hiển thị hiệu ứng “hall of mirrors” (phòng gương). Hoặc có thể bạn đang đặt một `Camera` trong suốt một phần lên trên một `Camera` khác. Vì camera ở lớp trên không hoàn toàn che kín lớp dưới, bạn sẽ thấy màu `ClearColor` thay vì hình ảnh của `Camera` ở lớp dưới. Điều quan trọng là bạn muốn `Camera` không trong suốt (opaque) và che mọi thứ bên dưới, hay trong suốt (transparent) và chỉ vẽ chồng lên những gì đã có bên dưới.

## UI trong Camera

Tính độc lập của mỗi `Camera` cũng áp dụng cho các phần tử UI. Mỗi camera có thể có UI root riêng, được render theo thiết lập của camera đó. Nếu chỉ có một `Camera` trong `World`, bạn không cần cấu hình gì thêm. Chỉ cần spawn `Camera2d` hoặc `Camera3d` là các phần tử UI sẽ được hiển thị trong [`Viewport`](https://docs.rs/bevy/latest/bevy/camera/struct.Viewport.html) của camera.

Nếu bạn bắt đầu sử dụng nhiều camera, bạn có thể sử dụng component [`UiTargetCamera`](https://docs.rs/bevy/latest/bevy/prelude/struct.UiTargetCamera.html) để chỉ định camera cụ thể để render UI. `UiTargetCamera` là một wrapper xung quanh giá trị id `Entity` cho một `Camera` entity. Thêm nó vào entity chứa các phần tử UI và UI của bạn sẽ được render vào [`RenderTarget`](https://docs.rs/bevy/latest/bevy/camera/enum.RenderTarget.html) của `Camera` trong khi vẫn tôn trọng `Viewport` và scale của `Camera`.

Nếu bạn không chỉ định [`UiTargetCamera`](https://docs.rs/bevy/latest/bevy/prelude/struct.UiTargetCamera.html), thì UI `Node` sẽ được render vào `Camera` mặc định, được đánh dấu bởi marker component [`IsDefaultUiCamera`](https://docs.rs/bevy/latest/bevy/prelude/struct.IsDefaultUiCamera.html). Bạn có thể chỉ định `Camera` mặc định bằng cách chèn marker component [`IsDefaultUiCamera`](https://docs.rs/bevy/latest/bevy/prelude/struct.IsDefaultUiCamera.html) vào một entity camera.

---

[← Pipelined Rendering](03%20Pipelined%20Rendering.md) · [Mục lục](../README.md) · [Assets →](../07%20Assets/01%20Assets.md) · [Bản gốc](https://bevy.org/learn/book/the-renderer/camera-driven/)
