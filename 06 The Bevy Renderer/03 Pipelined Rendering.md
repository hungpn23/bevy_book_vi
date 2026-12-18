---
aliases:
  - "Pipelined Rendering"
source: "https://bevy.org/learn/book/the-renderer/render-pipelines/"
---

# Pipelined Rendering

Các phương pháp rendering truyền thống thường tính toán logic “mô phỏng” (game state, tìm đường, physics, v.v.) trước rồi mới “render” kết quả lên màn hình. Quy trình tuyến tính này có thể gây hạn chế vì mô phỏng phải đợi render xong mới được tiếp tục, còn rendering phải đợi mô phỏng xong mới được bắt đầu. Cách này vẫn hiệu quả với các game cũ hoặc ít đòi hỏi tài nguyên, nhưng phần cứng máy tính hiện đại đã có thể làm được nhiều hơn thế. Trong những năm gần đây, cả logic mô phỏng lẫn logic rendering đều trở nên phức tạp hơn, nên việc để bên này đợi bên kia hoàn tất làm giảm hiệu năng.

**Pipeline Rendering** là một cách tiếp cận khác, trong đó logic mô phỏng chính được tách khỏi logic render. Hai phần không phải chờ nhau. Logic mô phỏng chạy trên một CPU thread, còn logic render được sao chép sang một thread riêng trước khi chuyển đến GPU để render. Nhờ vậy, mô phỏng có thể chạy đồng thời với quá trình render, giúp cả hai giảm thời gian “nhàn rỗi”.

Bevy triển khai một dạng pipelined rendering bằng hai `SubApp` riêng biệt để theo dõi riêng logic tính toán và logic render. Cả hai `SubApp` đều tuân theo nguyên tắc ECS và có `World`, schedule và system riêng để điều khiển cách thực thi phần logic tương ứng. Cụ thể, Main `SubApp` (nơi đặt Main `World` của chúng ta) tính toán logic mô phỏng. Thông tin vừa tính trong Main `SubApp` sau đó được trích xuất sang Render `SubApp`. Quá trình trích xuất diễn ra một lần mỗi frame và có thể khiến game bị trễ nếu logic game trong Main `SubApp` hoặc quá trình render trong Render `SubApp` mất nhiều thời gian hơn phần còn lại.

> [!info]
>
> #### So sánh rendering do GPU và CPU điều khiển
>
> Xác định những phần nào của scene cần được render cũng quan trọng như việc render chính scene đó. Một số vật thể có thể che khuất hoặc chồng lên nhau và việc xác định cách hiển thị chúng trên màn hình có thể tốn nhiều tài nguyên tính toán. Tuy nhiên, như đã đề cập ở trên, kỹ thuật rendering đã phát triển để khai thác sức mạnh của GPU hiện đại. Những hệ thống rendering ngày nay đang chuyển dần các công việc nặng sang chính GPU thay vì dựa vào CPU như trước đây.
>
> Điều này có thể được hiểu là việc render do CPU điều khiển so với việc render do GPU điều khiển. Trong trường hợp render do CPU điều khiển, các command vẽ xác định cách các object được render sẽ được tạo ra trên CPU và chỉ được truyền đến GPU để cuối cùng được render. Trong khi đó, trong trường hợp render do GPU điều khiển, GPU sẽ tự thực hiện các phép tính đó; CPU chỉ có trách nhiệm truyền dữ liệu đến GPU.
>
> Mặc định, Bevy sử dụng chế độ hiển thị được điều khiển bởi GPU, tuy nhiên CPU vẫn có sẵn để sử dụng nếu bạn mong muốn.
>

## Quy trình rendering

Render `SubApp` thực hiện quá trình rendering qua một chuỗi các bước. Mỗi bước có một mục đích cụ thể trong việc sắp xếp và chuyển đổi dữ liệu game thành các frame đã render. Tuy nhiên, bạn cũng có thể bỏ qua một số bước nếu không thực sự cần chức năng của chúng.

Hãy cùng xem xét bốn bước chính xảy ra trong quá trình rendering:

### Extract

Để render hình ảnh lên màn hình, trước hết chúng ta phải xác định điều gì đang diễn ra trong game! Bước Extract sao chép thông tin từ Main `SubApp` rồi gửi sang Render `SubApp`. Vì bước này diễn ra ở mỗi frame nên giảm lượng dữ liệu cần sao chép có thể giúp cải thiện hiệu năng game.

Chúng ta thực tế gửi dữ liệu đến Render `SubApp` như thế nào? Một cách là derive trait [`ExtractComponent`](https://docs.rs/bevy/latest/bevy/render/extract_component/trait.ExtractComponent.html) trên một component mà chúng ta muốn chuyển. Điều này sẽ tự động chèn component [`SyncToRenderWorld`](https://docs.rs/bevy/latest/bevy/render/sync_world/struct.SyncToRenderWorld.html) vào một entity nhận được component được chỉ định. Trong quá trình [`ExtractSchedule`](https://docs.rs/bevy/latest/bevy/prelude/struct.ExtractSchedule.html), các entity có component `SyncToRenderWorld` sẽ được sao chép vào Render `World`.

```rust
// Derive `ExtractComponent` on a component.
#[derive(Component, ExtractComponent)]
struct ImageHandle {
    handle: Handle<Image>,
}

// Or, manually insert `SyncToRenderWorld` on an entity.
fn transfer_to_render_world(
    mut commands: Commands, 
    mut entity_query: Query<Entity, With<ImageHandle>>
) {
    for entity in entity_query.iter_mut() {
        commands.entity(entity).insert((SyncToRenderWorld));
    }
}
```

Sau khi sao chép, một kết nối giữa entity Render `SubApp` và entity chính `SubApp` tương ứng của chúng được tạo ra bằng cách lưu một component chứa ID của entity tương ứng. [`RenderEntity`](https://docs.rs/bevy/latest/bevy/render/sync_world/struct.RenderEntity.html) được chèn vào entity cư trú trong Main `SubApp` và chứa ID của entity Render `SubApp`, trong khi [`MainEntity`](https://docs.rs/bevy/latest/bevy/render/sync_world/struct.MainEntity.html) được chèn vào entity cư trú trong Render `SubApp` và chứa ID của entity Main `SubApp`.

Một cách khác, nếu chỉ cần một asset type cụ thể (như texture hoặc mesh), bạn có thể tải một [`Asset`](https://docs.rs/bevy/latest/bevy/asset/trait.Asset.html). Các `Asset` được tải trong Main `SubApp` sẽ tự động được sao chép sang trong `ExtractSchedule`. Bevy làm được điều này bằng cách đọc những message [`AssetEvent`](https://docs.rs/bevy/latest/bevy/asset/enum.AssetEvent.html) tương ứng mà type `Asset` phát ra khi được đăng ký và tải. Bạn có thể tìm hiểu thêm về cách Bevy tải và xử lý các `Asset` trong [chương dành riêng cho Assets](../07%20Assets/01%20Assets.md).

### Prepare và Queue

Tất cả dữ liệu mà chúng ta vừa sao chép chỉ là dữ liệu. Chúng ta cần chuẩn bị dữ liệu bằng cách tổ chức nó vào các [`BindGroup`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.BindGroup.html), là các tập hợp trỏ đến dữ liệu của các object được lưu trữ trong các [`Buffer`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.Buffer.html). Bevy có thể thực hiện điều này cho chúng ta, thiết lập từng `BindGroup` bằng cách sử dụng một [`BindGroupLayout`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.BindGroupLayout.html) để việc truy cập dữ liệu trở nên thuận tiện hơn.

Sau khi sắp xếp dữ liệu ban đầu, chúng ta tạo các công việc mà renderer thực sự phải làm. Nghĩ đến mọi thứ cần đưa vào hàng đợi có thể khiến bạn choáng ngợp, nhưng bạn có thể hình dung việc này như dùng những “chỉ dẫn” để sắp xếp một nhóm object vào các lớp khác nhau (gọi là các “phase” render). Dữ liệu đã sao chép chứa mô tả của từng object trong scene (chẳng hạn như component `Transform` cho biết vị trí của object trong scene). Mỗi render phase mà ta thiết lập chứa các “chỉ dẫn” về cách hiển thị một phần trong số những object đó khi nhìn từ một camera cụ thể. Ví dụ, opaque phase mô tả cách các object được sắp xếp tương đối với nhau từ góc nhìn của camera, còn transparency phase mô tả liệu có thể nhìn thấy một số object xuyên qua những object khác hay không.

Bạn còn nhớ dữ liệu đã được đưa vào các [`BindGroup`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.BindGroup.html) chứ? Ta dùng các nhóm này để biểu diễn từng object mà camera nhìn thấy (xem thêm ở [trang Cameras](04%20Cameras.md)) trong mỗi render phase. Các object này có tên rất thích hợp là [`PhaseItem`](https://docs.rs/bevy/latest/bevy/render/render_phase/trait.PhaseItem.html). Mỗi `PhaseItem` được gán một function [`Draw`](https://docs.rs/bevy/latest/bevy/render/render_phase/trait.Draw.html) tập hợp các chỉ thị cuối cùng về cách hiển thị item đó trên màn hình. Cuối cùng, với mỗi function `Draw`, một draw call được tạo ra để cho GPU biết cần hiển thị gì trên màn hình.

### Render

Đây là nơi phép màu cuối cùng xảy ra! Tất cả các function [`Draw`](https://docs.rs/bevy/latest/bevy/render/render_phase/trait.Draw.html) đã được xếp hàng cho mỗi [`PhaseItem`](https://docs.rs/bevy/latest/bevy/render/render_phase/trait.PhaseItem.html) đều được thực thi, tích hợp các [`RenderPipeline`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.RenderPipeline.html) và [`BindGroup`](https://docs.rs/bevy/latest/bevy/render/render_resource/struct.BindGroup.html) đã chỉ định giúp chúng ta đạt được hình ảnh mong muốn.

Vì Render `SubApp` tuân theo các nguyên tắc ECS, ta có thể tận dụng các system để thực hiện việc rendering. Mỗi system truy cập system parameter [`RenderContext`](https://docs.rs/bevy/latest/bevy/render/renderer/struct.RenderContext.html) đều có thể tạo các command gửi đến GPU để render game. Việc dùng system cho phép ta tổ chức thứ tự thực thi từng system bằng một [`Schedule`](https://docs.rs/bevy/latest/bevy/ecs/prelude/struct.Schedule.html). Ta có thể dùng các schedule mặc định của Bevy ([`Core2d`](https://docs.rs/bevy/latest/bevy/core_pipeline/schedule/struct.Core2d.html) và [`Core3d`](https://docs.rs/bevy/latest/bevy/core_pipeline/schedule/struct.Core3d.html)) hoặc tự tạo render schedule. Bạn có thể đọc thêm về render schedule tùy chỉnh trong [trang Cameras](04%20Cameras.md).

### Cleanup

Dữ liệu có thể được sao chép vào Render `SubApp`, và nếu không được quản lý tốt, điều này có thể nhanh chóng trở nên khó kiểm soát. Để hỗ trợ chúng ta, Render `SubApp` thực hiện một chút dọn dẹp sau khi một frame hoàn thành việc hiển thị.

Chúng ta không muốn dữ liệu không cần thiết tồn đọng khi có thể tận dụng không gian đó cho các texture hoặc mesh mới. Tuy nhiên, chúng ta cũng không muốn xóa bỏ hoàn toàn Render `SubApp`. Nếu có các entity và asset tồn tại trong Main `SubApp`, việc tiếp tục sao chép chúng mỗi frame là không hợp lý. Do đó, Bevy đồng bộ hóa Render `SubApp` với state hiện tại của Main `SubApp`.

Bạn còn nhớ [`RenderEntity`](https://docs.rs/bevy/latest/bevy/render/sync_world/struct.RenderEntity.html) và [`MainEntity`](https://docs.rs/bevy/latest/bevy/render/sync_world/struct.MainEntity.html) chứ? Hai component này là chìa khóa giúp duy trì quá trình đồng bộ. Nếu một entity bị despawn trong Main `SubApp`, nó sẽ được gỡ khỏi Render `SubApp` sau đó nhờ ID entity lưu trong các component này. Bevy cũng làm tương tự với asset đã tải, nhưng một lần nữa, Bevy đọc các [`AssetEvent`](https://docs.rs/bevy/latest/bevy/asset/enum.AssetEvent.html) để xác định có nên dỡ asset khỏi Render `SubApp` hay không. Tuy vậy, nếu cần dữ liệu tồn tại lâu dài trong Render `SubApp`, bạn có thể tạo và sử dụng một [`Resource`](https://docs.rs/bevy/latest/bevy/ecs/prelude/trait.Resource.html) để lưu dữ liệu đó trong Render `SubApp`.

---

[← Kiến trúc rendering của Bevy](02%20Kiến%20trúc%20rendering%20của%20Bevy.md) · [Mục lục](../README.md) · [Cameras →](04%20Cameras.md) · [Bản gốc](https://bevy.org/learn/book/the-renderer/render-pipelines/)
