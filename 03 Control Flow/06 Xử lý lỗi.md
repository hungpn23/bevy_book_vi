---
aliases:
  - "Handling Errors"
source: "https://bevy.org/learn/book/control-flow/handling-errors/"
---

# Xử lý lỗi

Trong phần mềm chạy ở môi trường production, lỗi xảy ra thường xuyên, từ những lỗi có thể phục hồi như không tìm thấy file lưu game của người dùng ở lần chạy đầu tiên đến những lỗi không thể phục hồi báo hiệu bug nghiêm trọng. Xử lý lỗi hiệu quả giúp game và app đáng tin cậy hơn. Trong Bevy, dữ liệu như Entities, Components và Resources được thêm và thao tác ngay lúc runtime. Vì vậy, bạn sẽ thường gặp trường hợp một Resource chưa tồn tại lúc bạn truy cập, một index cần được cập nhật hoặc một Component không có dữ liệu bạn đang tìm. Ta cần xử lý các trường hợp này và cố gắng phục hồi một cách êm thấm.

## Có nên phục hồi sau lỗi?

Nhìn chung, trong Rust có hai loại lỗi.

- Panic (làm sập app, và được gọi là "Không thể phục hồi")
- Mọi thứ khác (không gây sập app nên được gọi là "Khôi phục được")

Thường thì chẳng ai muốn gặp panic, vì việc game hoặc app bị crash là một trải nghiệm tồi tệ đối với người chơi hay người dùng! Panic xảy ra ngay lập tức, khiến chúng ta không có cơ hội dọn dẹp hoặc kết thúc chương trình một cách an toàn. Ta không thể lưu tiến trình chơi hiện tại và toàn bộ state của app sẽ bị loại bỏ.

Vậy thì panic có xấu không? Ừ, phần nào đúng. Việc sử dụng các macro gây panic như [`todo!`](https://doc.rust-lang.org/std/macro.todo.html) có thể cực kỳ hữu ích trong quá trình phát triển mẫu. Chỉ cần cố gắng loại bỏ chúng trước khi cho bất kỳ ai chạy code của bạn.

## Tránh crash

Trong Rust, các trường hợp lỗi không thể phục hồi được thể hiện tường minh trong source code. Những function sau đây là một số dấu hiệu cho thấy chương trình có thể crash.

- Các macro gây panic rõ ràng, chẳng hạn như [`panic!`](https://doc.rust-lang.org/std/macro.panic.html)
- `unwrap` hoặc `expect` trên `Result` và `Option`
- Truy cập theo index vào một `Vec` khi `Vec` không có đủ phần tử.

  ```rust
  let my_data = vec![1,2,3];
  // this panics because there is no item at index 10!
  let tenth_item = my_data[10];
  ```

  > thread 'main' (19237675) panicked at src/main.rs:4:29:
  > index out of bounds: the len is 3 but the index is 10

Bạn có thể kiểm tra code của chính mình để tìm các function gây ra panic và loại bỏ chúng, nhưng một số function nằm ngoài code chương trình của bạn, chẳng hạn như từ các crate bên thứ ba, cũng có thể chứa chúng. Cách duy nhất để đảm bảo một function không gây ra panic là đọc và hiểu source code. Các crate như Bevy ghi lại những function nào chúng cung cấp có thể gọi panic bên trong và trong các tình huống nào chúng sẽ gây ra panic.

> [!info]
>
> Ngoài ra, còn có một số lint của clippy có thể giúp phát hiện _một số_ panic, nhưng không phải tất cả. Dưới đây là một vài ví dụ và cách cấu hình chúng trong một workspace. Bạn có thể tra cứu chức năng của từng lint tại [trên trang web của Clippy](https://rust-lang.github.io/rust-clippy/master/).
>
> ```toml
> [workspace.lints.clippy]
> unwrap_used = "warn"
> expect_used = "warn"
> arithmetic-side-effects = "warn"
> indexing_slicing = "warn"
> panic = "warn"
> todo = "warn"
> ```
>

## Những lỗi có thể phục hồi

Các type [`Result`](https://doc.rust-lang.org/std/result/enum.Result.html) và [`Option`](https://doc.rust-lang.org/std/option/enum.Option.html) là các enum thông thường được sử dụng phổ biến để đại diện cho các loại lỗi khác nhau. Các variant của `Option`, `None` và `Some`, cho biết xem một giá trị có tồn tại hay không, trong khi các variant của `Result`, `Ok` và `Err`, lưu trữ một giá trị thành công hoặc một giá trị lỗi tương ứng.

```rust
fn main() {
    let some_value: Option<u32> = Some(10);
    let no_value: Option<u32> = None;
    let success: Result<u32, String> = Ok(20);
    let error: Result<u32, String> = Err("couldn't find it!".to_string());
}
```

Với các function có thể thất bại, return type sẽ được bọc trong `Result`, `Option` hoặc một type tương tự. Method [`Srgba::hex`](https://docs.rs/bevy/latest/bevy/prelude/struct.Srgba.html#method.hex) trong crate `bevy_color` là một ví dụ. Việc parse màu dưới dạng hex có thể thất bại vì không phải ký tự nào cũng là chữ số hex hợp lệ. Để biểu thị điều này, `Srgba::hex` trả về một giá trị `Result<Srgba, HexColorError>`.

Dưới đây là hai lần thử parse màu hex. Lần thử với `FF00FF` thành công, còn lần kia thất bại vì `M` không phải chữ số hex hợp lệ.

```rust
use bevy::prelude::*;

fn main() {
    let color = Srgba::hex("FF00FF");
    dbg!(color);

    let failed_color = Srgba::hex("M00M00");
    dbg!(failed_color);
}
```

Output cho thấy các giá trị nhận được khi parse thành công và khi parse thất bại.

```rust
[src/main.rs:5:5] color = Ok(
    Srgba {
        red: 1.0,
        green: 0.0,
        blue: 1.0,
        alpha: 1.0,
    },
)
[src/main.rs:8:5] failed_color = Err(
    Parse(
        ParseIntError {
            kind: InvalidDigit,
        },
    ),
)
```

### Xử lý giá trị lỗi

Kết quả mỗi lần parse màu hex được bọc trong `Result::Ok` hoặc `Result::Err`. Một cách phổ biến để lấy giá trị bên trong là gọi [`unwrap`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap) trên `Result`, nhưng hãy nhớ rằng nếu gặp `Err` thì `unwrap` sẽ làm chương trình crash! Vì thế, tốt nhất bạn chỉ nên dùng `unwrap` khi biết chắc thao tác sẽ thành công và nếu nhận được `Err` thì điều đó cho thấy app có bug.

Điều này đặc biệt đúng khi [viết test](../08%20Development%20Practices/04%20Kiểm%20thử%20ứng%20dụng%20Bevy.md). Bạn có thể dùng các macro gây panic như `assert_eq!` để làm test thất bại!

#### Giá trị mặc định

Nếu có giá trị mặc định phù hợp để dùng khi parse thất bại, bạn có thể dùng [`unwrap_or`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or) và [`unwrap_or_default`](https://doc.rust-lang.org/std/result/enum.Result.html#method.unwrap_or_default) thay cho `unwrap`. Cả hai đều trả về giá trị đã parse nếu thành công hoặc một giá trị khác nếu thất bại, và cả hai đều không gây panic.

```rust
use bevy::prelude::*;

fn main() {
    let color = Srgba::hex("FF00FF").unwrap();
    dbg!(color);

    let failed_color_1 = Srgba::hex("M00M00").unwrap_or(Srgba {
        red: 0.,
        green: 1.,
        blue: 1.,
        alpha: 1.,
    });
    dbg!(failed_color_1);

    let failed_color_2 = Srgba::hex("M00M00").unwrap_or_default();
    dbg!(failed_color_2);
}
```

Output của chương trình trên cho thấy những giá trị thay thế trong các trường hợp thất bại.

```rust
[src/main.rs:5:5] color = Srgba {
    red: 1.0,
    green: 0.0,
    blue: 1.0,
    alpha: 1.0,
}
[src/main.rs:13:5] failed_color_1 = Srgba {
    red: 0.0,
    green: 1.0,
    blue: 1.0,
    alpha: 1.0,
}
[src/main.rs:16:5] failed_color_2 = Srgba {
    red: 1.0,
    green: 1.0,
    blue: 1.0,
    alpha: 1.0,
}
```

## Control Flow

Khi đã có một `Result`, `Option` hay enum khác, bạn có nhiều lựa chọn về control flow để xử lý tốt hơn những variant quan trọng đối với app.

### `match`

Ở đây, ta có một app Bevy với một system duy nhất chạy mỗi frame. System này query tất cả component `Camera` đã được spawn và dùng [`Query::single`](https://docs.rs/bevy/latest/bevy/prelude/struct.Query.html#method.single) để kiểm tra xem có đúng một `Entity` khớp với `Query` hay không. Nếu có 0 hoặc 2+ entity khớp, giá trị trả về là variant `Err` của `Result`, bên trong chứa [một enum](https://docs.rs/bevy/latest/bevy/ecs/query/enum.QuerySingleError.html) cho biết nguyên nhân lỗi. Dùng `match` cho phép chạy các nhánh logic khác nhau tùy theo pattern nào khớp.

```rust
use bevy::{ecs::query::QuerySingleError, prelude::*};

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update)
        .run()
}

fn update(query: Query<&Camera>, mut commands: Commands) {
    match query.single() {
        Ok(camera) => {
            info_once!(?camera);
        }
        Err(QuerySingleError::NoEntities(debug_name)) => {
            commands.spawn(Camera2d);
            info!(?debug_name);
        }
        _ => {}
    }
}
```

Trong trường hợp này, nếu gặp lỗi `NoEntities`, ta dùng `Commands` để spawn một entity có `Camera2d`. Component này yêu cầu có `Camera`. Ở frame tiếp theo, system chạy lại và khớp với giá trị `Ok`, cho phép ta truy cập giá trị `Camera`.

### `let else`

Một lựa chọn khác ngoài `match` là let-else. Với `let-else`, bạn có thể so khớp một pattern cụ thể và xử lý mọi trường hợp còn lại trong khối else. Sau đó, bạn có thể dùng giá trị đã khớp trong phần còn lại của function. Điểm cần lưu ý là khối else _phải_ chuyển luồng thực thi ra khỏi đoạn code hiện tại (diverge), chẳng hạn bằng `return`, `break` hoặc `continue`. Khối này không thể cung cấp giá trị thay thế cho phần so khớp.

```rust
use bevy::prelude::*;

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update)
        .run()
}

fn update(query: Query<&Camera>, mut commands: Commands) {
    let Ok(camera) = query.single() else {
        commands.spawn(Camera2d);
        return;
    };
    let Some(target_info) = &camera.computed.target_info else {
        return;
    };

    info!(?target_info);
}
```

### `if let`

`if let` có ý tưởng tương tự `let else`, nhưng không bắt buộc khối else phải chuyển luồng thực thi ra khỏi đoạn code hiện tại (diverge) và có thể có thêm nhiều điều kiện. Đổi lại, _nếu_ một nhánh không diverge thì các nhánh của `if let` phải trả về cùng một type.

Trong ví dụ này, khối else đầu tiên kiểm tra xem có camera nào khác được spawn trước khi spawn một camera mới thay vì trả về giá trị từ `if let`. Các giá trị _được_ trả về từ `if let` được lưu trong biến `computed_target_info` và có thể được sử dụng trong phần còn lại của chương trình.

```rust
use bevy::prelude::*;

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update)
        .run()
}

fn update(query: Query<&Camera>, mut commands: Commands) {
    let computed_target_info = if let Ok(camera) = query.single()
        && let Some(target_info) = &camera.computed.target_info
    {
        target_info
    } else if query.count() == 0 {
        commands.spawn(Camera2d);
        return;
    } else {
        return;
    };

    info!(?computed_target_info);
}
```

`if-let` cho phép dùng một cơ chế gọi là “let chaining”. Trong chương trình ví dụ, ta nối nhiều `let` bằng `&&`, dùng lại các giá trị đã khớp ở bước trước để tiếp tục so khớp. Nếu tất cả pattern của các `let` đều khớp, nhánh tương ứng sẽ được thực thi.

## Các điều kiện cần để chạy System

Nãy giờ ta đã dùng `Query::single` để kiểm tra dữ liệu query và quyết định chạy phần logic tương ứng. Vì system đòi hỏi phải có sẵn một số dữ liệu nhất định để hoạt động, ta có hai cách kiểm tra dữ liệu đó trước khi system chạy.

- Kiểm tra tính hợp lệ của `SystemParam`
- Run conditions

Phần [run conditions](03%20Bỏ%20qua%20một%20số%20System.md) trình bày về run condition và fallible system parameter.

## Lỗi trong ứng dụng Bevy

Rust chia lỗi thành hai nhóm lớn là “recoverable” và “unrecoverable”. Bevy còn phân biệt chi tiết hơn một chút.

- Khi viết unsafe code, bạn dùng lỗi không thể phục hồi, hay panic, để đảm bảo các safety invariant được duy trì. Đừng chủ động gọi các function gây panic vì bất kỳ mục đích nào khác.
- Với những lỗi thường gây panic, chẳng hạn như lỗi báo hiệu có bug trong logic, bạn có thể trả lỗi trực tiếp từ system.
- Với những lỗi _tuyệt đối không_ được gây panic, bạn có thể ghi log hoặc xử lý tại chỗ bằng `match`, `if-let` và các cách khác.

Ta làm được điều này nhờ global error handler có thể cấu hình của Bevy.

### Trả về lỗi từ Systems

Prelude của Bevy có một type alias [`Result`](https://docs.rs/bevy/latest/bevy/ecs/error/type.Result.html) tùy chỉnh, mặc định tương đương với `Result<(), BevyError>`. Bạn có thể dùng nó làm return type của system.

> [!info]
>
> Error type có sẵn của Bevy là [`BevyError`](https://docs.rs/bevy/latest/bevy/ecs/error/struct.BevyError.html) có một blanket impl của `From` cho mọi type implement trait [`Error`](https://doc.rust-lang.org/std/error/trait.Error.html) của Rust. Nhờ đó, bạn có thể tự định nghĩa lỗi của mình bằng tay hoặc dùng một crate cấp cao hơn như [`thiserror`](https://docs.rs/thiserror/latest/thiserror/), rồi dùng các lỗi tùy chỉnh ấy cùng với `?` để trả lỗi về từ một system có return type là `Result` của Bevy. Ta sẽ tìm hiểu cách làm ngay sau đây.
>

Xét trường hợp `Query::single`, nó trả về một `Result`. Trong một system trả về `Result`, chúng ta có thể trả về lỗi bằng cách trả về `Err` một cách tường minh hoặc sử dụng `?` trên các `Result`. `?` sẽ giải nén giá trị nếu nó là `Ok`, và trả về giá trị nếu nó là một `Err`.

Lưu ý rằng system phải trả về `Ok(())` ở cuối, thay vì `()`.

```rust
use bevy::prelude::*;

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update)
        .run()
}

fn update(query: Query<&Camera>) -> Result {
    let camera = query.single()?;

    info!(?camera);

    Ok(())
}
```

Vì Bevy kiểm soát việc thực thi system nên nó cũng quyết định cách xử lý `Result` mà ta trả về. Khi một system trả về `Result::Err`, Bevy chuyển giá trị đó cho global error handler. Handler đọc mức [`Severity`](https://docs.rs/bevy/latest/bevy/prelude/struct.Severity.html) của lỗi rồi tùy theo mức đó mà bỏ qua, ghi log hoặc panic.

```
Encountered an error in system `test_programs::update`: No entities fit the query bevy_ecs::system::query::Query<'_, '_, &bevy_camera::camera::Camera>
```

Bạn có thể đặt mức độ nghiêm trọng của bất kỳ `Result` nào bằng cách gọi [`with_severity`](https://docs.rs/bevy/latest/bevy/prelude/trait.ResultSeverityExt.html#tymethod.with_severity) hoặc [`map_severity`](https://docs.rs/bevy/latest/bevy/prelude/trait.ResultSeverityExt.html#tymethod.map_severity) trên nó:

```rust
fn update_with_severity(query: Query<&Camera>) -> Result {
    // Handle all the error variants with the same severity
    let camera = query.single().with_severity(Severity::Debug)?;

    info!(?camera);

    Ok(())
}

fn update_map_severity(query: Query<&Camera>) -> Result {
    // Vary severity by error contents
    let camera = query.single().map_severity(|e| match e {
        QuerySingleError::NoEntities(_) => Severity::Ignore,
        QuerySingleError::MultipleEntities(_) => Severity::Error,
    })?;

    info!(?camera);

    Ok(())
}
```

Đây là một pattern phổ biến và hữu ích. Dựa vào ngữ cảnh cụ thể, bạn có thể nhanh chóng hạ mức độ nghiêm trọng của lỗi cho phù hợp với ảnh hưởng thực tế của nó.

#### Cấu hình Global Error Handler

Chính sách chủ động panic này có thể giúp phát hiện vấn đề nhanh chóng trong quá trình phát triển. Tuy nhiên, bạn có thể muốn chọn cách xử lý lỗi khác ở cấp toàn cục, đặc biệt trong môi trường production. Nhiệm vụ của global error handler là quyết định cách ghi log lỗi toàn cục. Vì thế, Bevy cung cấp [một loạt handler có sẵn](https://docs.rs/bevy/latest/bevy/ecs/error/index.html), từ panic đến bỏ qua lỗi hoàn toàn, bao gồm mọi cấp độ log ở giữa.

Dưới đây là ví dụ đổi global error handler mặc định thành `warn`, một trong những handler có sẵn.

```rust
use bevy::{ecs::error::warn, prelude::*};

fn main() -> AppExit {
    let mut app = App::new();

    app.set_error_handler(warn);

    app.add_plugins(DefaultPlugins)
        .add_systems(Update, update)
        .run()
}

fn update(query: Query<&Camera>) -> Result {
    let camera = query.single()?;

    info!(?camera);

    Ok(())
}
```

Lưu ý rằng nội dung lỗi hiển thị vẫn như cũ, nhưng lỗi không còn gây panic và làm app crash nữa. Giờ đây nó là một dòng log ở mức warn.

```
WARN bevy_ecs::error::handler: Encountered an error in system `test_programs::update`: No entities fit the query bevy_ecs::system::query::Query<'_, '_, &bevy_camera::camera::Camera>
```

Nhờ vậy, bạn có thể xử lý lỗi ngắn gọn bằng `?` mà không phải thay đổi mức độ nghiêm trọng ở từng nơi gọi hay khiến app crash.

Đổi cách xử lý lỗi mặc định của app rất tiện, nhưng tác động của thay đổi này rất rộng. Bạn nên ưu tiên xử lý lỗi ngay tại nơi xảy ra bằng một phương án dự phòng (fallback) phù hợp và có thể ghi log nếu cần. Nếu không làm được như vậy và system phải dừng hẳn, bạn nên hạ mức độ nghiêm trọng của lỗi bằng `with_severity` rồi trả lỗi về bằng `?`. Điều này đặc biệt quan trọng khi viết library. Bạn *tuyệt đối không* nên ghi đè global error handler trong plugin của library.

Thay vào đó, chúng tôi khuyên bạn nên thay đổi global error handler khi chuẩn bị đưa game vào production, để những trường hợp crash chưa được xử lý trở thành lỗi. Hãy dùng một feature flag cho việc này để bạn có thể chọn chính sách xử lý lỗi riêng cho môi trường phát triển và production.

### Xử lý lỗi riêng cho từng System

Nếu bạn muốn xử lý lỗi được trả về từ một system theo cách phức tạp hơn, system piping có thể truyền giá trị trả về của một system sang system khác. Thêm thông tin về system piping có thể tìm thấy trong [systems](02%20Systems.md).

Trong trường hợp này, chương trình có thể sử dụng error handler toàn cục mặc định và xử lý lỗi bằng một system thứ hai. System thứ hai trong trường hợp này nhận `Result` của Bevy làm input system thông qua [`In`](https://docs.rs/bevy/latest/bevy/prelude/struct.In.html), và giá trị có thể được dẫn từ `update` sang `handle_error`.

```rust
use bevy::prelude::*;

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update.pipe(handle_error))
        .run()
}

fn update(query: Query<&Camera>) -> Result {
    let camera = query.single()?;

    info!(?camera);

    Ok(())
}

fn handle_error(In(input): In<Result>) {
    let Err(err) = input else { return };
    info_once!(?err);
}
```

Input có thể thuộc bất cứ type nào. Vì vậy, bạn có thể thay `BevyError` dùng chung bằng một error type tùy chỉnh hoặc một type có sẵn như `QuerySingleError` do các thao tác trong chương trình trả về.

Điều này cho phép khớp chính xác các lỗi trong system được nối tiếp.

```rust
use bevy::{ecs::query::QuerySingleError, prelude::*};

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Update, update.pipe(handle_error))
        .run()
}

fn update(query: Query<&Camera>) -> Result<(), QuerySingleError> {
    let camera = query.single()?;

    info!(?camera);

    Ok(())
}

fn handle_error(In(input): In<Result<(), QuerySingleError>>) {
    let Err(err) = input else { return };
    match err {
        QuerySingleError::NoEntities(debug_name) => todo!(),
        QuerySingleError::MultipleEntities(debug_name) => todo!(),
    }
}
```

## Lỗi trong Commands

Command cũng có thể trả về lỗi. Bạn có thể xử lý lỗi bằng [`queue_handled`](https://docs.rs/bevy/latest/bevy/prelude/struct.Commands.html#method.queue_handled) hoặc bỏ qua lỗi mà không báo gì bằng [`queue_silenced`](https://docs.rs/bevy/latest/bevy/prelude/struct.Commands.html#method.queue_silenced).

Cho một command trả về một `Result`, `queue_handled` cho phép bạn đưa vào một handler sẽ nhận được `BevyError` kết quả cũng như [`ErrorContext`](https://docs.rs/bevy/latest/bevy/ecs/error/enum.ErrorContext.html) enum.

```rust
use bevy::{ecs::error::ErrorContext, prelude::*};

fn main() -> AppExit {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Startup, startup)
        .run()
}

#[derive(Resource)]
struct SomeData(u32);

fn startup(mut commands: Commands) {
    commands.queue_handled(
        |world: &mut World| -> Result {
            world
                .get_resource::<SomeData>()
                .ok_or("it wasn't inserted!".to_string())?;
            Ok(())
        },
        |error: BevyError, context: ErrorContext| {
            error!(?error, ?context);
        },
    );
}
```

---

[← Commands](05%20Commands.md) · [Mục lục](../README.md) · [Change Detection →](07%20Change%20Detection.md) · [Bản gốc](https://bevy.org/learn/book/control-flow/handling-errors/)
