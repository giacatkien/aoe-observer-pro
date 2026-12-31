# AOE Observer Pro

Tự ghi, xem lại và làm overlay livestream cho **Age of Empires: Rise of Rome**.

By **Gia Cát Kiên** · v1.10

**[⬇ Tải AOE-Observer-Pro.exe](https://github.com/giacatkien/aoe-observer-pro/releases/latest/download/AOE-Observer-Pro.exe)** · [Cài đặt từng bước](#cài-đặt-từng-bước) · [Gắn overlay vào OBS](#gắn-overlay-vào-obs) · [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)

> **Chỉ dùng cho Windows 10 và 11 bản 64-bit.** Không chạy trên Windows 32-bit, Windows 7 và Windows 8.

![Màn xem lại](xem-lai.jpg)

## Hình ảnh

| Launcher | Đang ghi trận |
|:---:|:---:|
| ![Launcher](hinh/launcher.jpg) | ![Đang ghi trận](hinh/dang-ghi.jpg) |
| **Màn POV: xem như người đang chơi** | **Timeline hiện dần theo trận** |
| ![Màn POV](hinh/pov.jpg) | ![Timeline](hinh/timeline.jpg) |
| **Giới thiệu trận trước khi xem** | **Chi tiết trận** |
| ![Giới thiệu trận](hinh/gioi-thieu-tran.jpg) | ![Chi tiết trận](hinh/chi-tiet.jpg) |
| **Cả team trên một màn** | **Chọn độ phân giải màn POV** |
| ![Cả team trên một màn](hinh/ca-team.jpg) | ![Chọn độ phân giải](hinh/do-phan-giai.jpg) |

**Overlay cho OBS**

![Overlay cho OBS](hinh/overlay-obs.jpg)

Hình chụp từ tool với các trận chơi với máy. Hình overlay ghép từ trận mẫu có sẵn trong tool. Bấm vào hình để xem lớn.

## Cài đặt từng bước

Cần **Windows 10 hoặc 11 bản 64-bit** và một bản Rise of Rome đã cài sẵn trên máy. Muốn biết máy mình là loại nào, mở **Cài đặt → Hệ thống → Giới thiệu** và xem dòng **Loại hệ thống**. Tool không kèm game và không cần cài thêm .NET.

### Bước 1. Tải file

Mở mục [Releases](https://github.com/giacatkien/aoe-observer-pro/releases/latest), kéo xuống phần **Assets**, bấm `AOE-Observer-Pro.exe`. Hai file "Source code" là do GitHub tự thêm, bạn không cần tải.

![Chỗ bấm để tải file](hinh/buoc-1-tai-file.jpg)

### Bước 2. Mở file

Bấm đúp vào file vừa tải. File chưa có chữ ký số nên Windows có thể hiện bảng xanh **"Windows protected your PC"**. Nếu bạn tải từ đúng trang này thì bấm **More info**, rồi **Run anyway**.

Muốn chắc file không bị thay đổi, mở PowerShell ở thư mục chứa file, chạy lệnh dưới rồi so với mã SHA-256 ghi ở Releases:

```powershell
Get-FileHash .\AOE-Observer-Pro.exe
```

### Bước 3. Chờ tool tự cài

Lần đầu tool tự chép chương trình vào máy trong vài giây, rồi launcher tự mở và hỏi **lưu trận ở đâu**. Chọn một ổ trong danh sách, hoặc bấm **Thư mục khác** để chỉ tới thư mục của bạn.

![Chọn chỗ lưu trận](hinh/cho-luu.jpg)

Khi launcher mở, Windows hỏi quyền quản trị cho bộ ghi. Bấm **Yes** để ghi được cả các game chạy bằng quyền quản trị, ví dụ game mở qua XArena. Windows hỏi lại mỗi lần bạn mở tool, trừ khi bạn bật **Không hỏi quyền quản trị** ở bước 4.

![Màn khởi động](hinh/khoi-dong.jpg)

### Bước 4. Xem các công tắc

Lần đầu mở, launcher tự chỉ từng phần cho bạn. Bấm **Tiếp** để xem, **Bỏ qua** để thôi, bấm dấu **?** ở góc trên để mở lại.

![Hướng dẫn từng bước trong launcher](hinh/huong-dan.jpg)

Khi launcher hiện **SẴN SÀNG GHI** là dùng được. Năm trong sáu công tắc bên phải bật sẵn:

- **Tự ghi trận**: vào trận là ghi, hết trận tự lưu.
- **Khởi động cùng Windows**: tool chạy ẩn ở khay đồng hồ mỗi khi bật máy.
- **Tự xóa trận quá 7 ngày**: chuyển vào Thùng rác. Bấm hình cái ghim ở trận nào thì trận đó được giữ lại.
- **Mở xem lại khi hết trận**: trận vừa ghi tự bật lên.
- **Cảnh báo can thiệp**: đọc to và hiện thẻ ngay trong game khi phát hiện dấu hiệu sửa game.

Công tắc thứ sáu, **Không hỏi quyền quản trị**, tắt sẵn. Bật lên thì Windows hỏi một lần, từ đó bộ ghi chạy bằng quyền quản trị mà không hỏi lại. Tool làm việc này bằng cách đặt bộ ghi trong `C:\Program Files\AOE Observer Pro` và tạo một tác vụ của Windows chỉ chạy đúng bộ ghi đó. Máy đã nhiễm mã độc thì mã độc có thể lợi dụng tác vụ này, nên chỉ bật trên máy bạn tin tưởng. Windows hỏi lại một lần khi bạn đổi chỗ lưu hoặc cài phiên bản có bộ ghi mới.

![Launcher sẵn sàng ghi](hinh/launcher.jpg)

### Bước 5. Vào trận

Mở game và vào một trận như bình thường. Launcher chuyển sang **ĐANG GHI** kèm đồng hồ. Hết trận, ở bảng điểm bấm **Close** để lưu.

![Launcher đang ghi](hinh/dang-ghi.jpg)

Nếu launcher báo **CẦN CHO PHÉP** thì lúc mở tool bạn đã chọn No. Bấm **CHO PHÉP GHI GAME NÀY**, rồi chọn **Yes**. Không cần thoát game.

### Bước 6. Xem lại

Trận vừa ghi nằm đầu danh sách:

- **XEM LẠI**: xem cả bản đồ.
- **POV**: xem như đang ngồi ở máy của từng người chơi. Lần đầu vào, tool hỏi bạn muốn xem ở độ phân giải nào; đổi lại bằng phím **S**.
- **Cả team**: khi đang xem trận đánh team, bấm phím **D** để thấy màn hình của mọi người cùng phe.
- **Chi tiết**: đội hình hai bên, các loại quân đã dùng và giờ kích đời 2, 3, 4 của từng người.

Trong lúc xem, bấm **F1** để hiện bảng phím tắt, bấm **E** để hiện Timeline. Xem xong thì bấm nút **X** màu đỏ ở cuối thanh dưới để đóng.

## Gắn overlay vào OBS

Lần đầu mở bảng **Streamer**, tool tự chỉ từng bước. Muốn xem lại thì bấm **Hướng dẫn gắn vào OBS** ở góc trên của bảng.

![Hướng dẫn gắn overlay vào OBS](hinh/huong-dan-obs.jpg)

Tóm tắt các bước:

1. Trong launcher bấm **Streamer**, bật **Overlay cho livestream**, rồi bấm **SAO CHÉP**.
2. Trong OBS, ở khung **Nguồn** (Sources) bấm dấu **+**, chọn **Browser** (Trình duyệt), rồi bấm **Tạo mới** (Create New).
3. Dán đường dẫn vừa chép vào ô URL, đặt chiều rộng **1920** và chiều cao **1080**, bấm **Đồng ý** (OK).
4. Kéo nguồn này lên trên nguồn quay game và nguồn camera.
5. Bấm **Hiện trận mẫu 30 giây** để xem thử khi chưa vào trận. Muốn dời khối nào thì bấm **Chỉnh vị trí các khối**.
6. Biểu đồ Timeline tắt sẵn. Muốn hiện thì đánh dấu ô **Biểu đồ Timeline** trong bảng Streamer.
7. Tỷ số tự cộng khi một bên đầu hàng trước, chỉ tính trận toàn người thật. Muốn sửa trong OBS thì bấm chuột phải vào overlay, chọn **Tương tác** (Interact), bấm vào tên để gõ, bấm vào số để cộng 1, bấm chuột phải vào số để trừ 1.

![Bảng Streamer](hinh/streamer.jpg)

## Cập nhật và gỡ

- **Cập nhật**: có bản mới thì nút vàng **CẬP NHẬT** hiện cạnh số phiên bản trong launcher, bấm một lần là xong. Đang ghi trận thì chơi xong rồi bấm. Bản v1.8 trở về trước chưa có nút này: tải file ở Releases rồi mở. Trận đã ghi và lựa chọn của bạn được giữ nguyên.
- **Tắt hẳn**: bấm chuột phải vào biểu tượng ở khay đồng hồ, chọn **Thoát hẳn**. Dấu X chỉ ẩn launcher xuống khay.
- **Gỡ**: tắt hai công tắc **Không hỏi quyền quản trị** và **Khởi động cùng Windows**, chọn **Thoát hẳn**, rồi xóa thư mục `%LOCALAPPDATA%\AOE Observer Pro`. Các trận đã ghi nằm ở thư mục riêng, không bị xóa theo.

## Câu hỏi thường gặp

**Các trận được lưu ở đâu?** Ở chỗ bạn chọn khi mở tool lần đầu. Muốn đổi thì bấm **Đổi chỗ lưu** phía trên danh sách trận; các trận cũ có thể chuyển theo. Bấm **Mở thư mục** để tới thẳng đó.

**Ghi được bản game nào?** Age of Empires bản gốc, Rise of Rome, AOE1R và AoE-HD, chơi một mình hoặc qua mạng. Không ghi được Definitive Edition.

**Windows 32-bit có dùng được không?** Không. Tool chỉ có bản 64-bit. Game là chương trình 32-bit thì vẫn ghi được bình thường, miễn là Windows bản 64-bit.

**Tool có gửi gì lên mạng không?** Lúc mở và cứ 6 giờ một lần, launcher hỏi trang GitHub này bản mới nhất là số mấy. Tool không gửi thông tin về máy hay trận của bạn. File cập nhật chỉ được tải khi bạn bấm nút, và chỉ chạy khi khớp mã SHA-256 ghi trên GitHub.

**Tool không tìm thấy game?** Mở game một lần là tool tự nhận ra.

**Báo lỗi ở đâu?** Mở mục [Issues](https://github.com/giacatkien/aoe-observer-pro/issues), ghi bạn dùng bản game nào và lỗi xảy ra lúc nào. Trang này công khai, nên xóa thông tin riêng trước khi gửi hình.

Hướng dẫn đầy đủ nằm trong [HUONG-DAN.txt](HUONG-DAN.txt).

## Có gì mới ở v1.10

- **Xem mượt hơn**: hết khựng ở trận đông quân, cả Xem lại lẫn POV.
- **POV giống người chơi thật hơn**: chuột diễn lại nhiều thao tác hơn hẳn, đi liền mạch. POP và bảng điểm luôn hiện trên màn hình.
- **Thẻ báo hack hiện ngay trong game**: góc phải trên, không cản chuột, tự tắt sau 10 giây.
- **Ít báo hack nhầm hơn**: khi mở cùng UniKey, EVKey, Discord, OBS, Steam và phần mềm của card NVIDIA.
- **Bảng chuyển tài nguyên**: phím **N** ở Xem lại và POV, xem ai chuyển cho ai bao nhiêu.
- **Chat trong trận ở màn Xem lại**: phím **Enter**.

Đang dùng v1.9 thì bấm nút vàng **CẬP NHẬT** trong launcher. Bản cũ hơn thì tải file ở [Releases](https://github.com/giacatkien/aoe-observer-pro/releases/latest).

<details><summary>v1.9</summary>

- **Nút Cập nhật trong launcher**: khi có bản mới, nút vàng **CẬP NHẬT** hiện cạnh số phiên bản. Bấm một lần là tool tự tải, tự đóng rồi mở bản mới. Trận đã ghi và lựa chọn của bạn được giữ nguyên.

</details>

<details><summary>v1.8</summary>

- **Timeline hiện dần theo trận**: biểu đồ chỉ có từ đầu trận tới lúc đang xem, trận chạy tới đâu thì dài thêm tới đó, giống trong game. Vạch lên đời hiện ra đúng lúc người chơi lên đời, nên không còn lộ trước diễn biến.
- **Tua bằng Timeline**: bấm hoặc kéo trên biểu đồ để quay lại lúc đã qua. Muốn tua tới phía trước thì dùng thanh thời gian ở dưới.

</details>

<details><summary>v1.7</summary>

- **Timeline giống trong game**: biểu đồ dân số chia theo màu từng người chơi, có vạch lên đời, hiện thành khung lớn giữa màn hình. Có ở cả màn xem lại, POV và Cả team. Bật tắt bằng phím **E**.
- **Tua bằng Timeline**: bấm hoặc kéo trên biểu đồ để tới đúng lúc muốn xem.
- **Luôn toàn màn hình khi xem lại**: phím **Esc** không còn thu về cửa sổ.
- **Nút X màu đỏ** ở cuối thanh dưới để đóng trận đang xem.

</details>

<details><summary>v1.6</summary>

- **Xem cả team trên một màn**: trận đánh team có thêm nút **Cả team** (phím **D**), hiện màn hình của mọi người cùng phe cạnh nhau. Có ở cả màn xem lại và POV.
- **Chọn độ phân giải khi xem POV**: bấm nút cạnh tên người chơi hoặc phím **S**. Trận chơi bản HD xem được theo khung 1024×768 như bản thường, và ngược lại.
- **Tốc độ giống trong game**: 2× khi xem lại chạy bằng 2.0 lúc chơi, kể cả trận qua mạng.
- **Sửa bản đồ nhỏ** bị mất khi xem POV trận chơi bản HD.
- **Sửa lỗi POV có thể tự tắt** khi xem lâu.

</details>

<details><summary>v1.5</summary>

- **Hướng dẫn từng bước trong launcher**: lần đầu mở, chỗ cần xem sáng lên kèm lời chỉ dẫn. Bấm dấu **?** ở góc trên để xem lại.
- **Hướng dẫn gắn overlay vào OBS**: 10 bước có hình, tự báo khi OBS đã nhận overlay. Mở bảng **Streamer** là thấy.
- **Bảng Streamer gọn hơn**: bỏ phần giá đỡ tỷ số. Tỷ số vẫn sửa được ngay trong OBS bằng cách bấm chuột phải vào overlay, chọn **Tương tác** (Interact).

</details>

<details><summary>v1.4</summary>

- **Không phải bấm Yes mỗi lần mở máy**: bật công tắc **Không hỏi quyền quản trị**, Windows hỏi một lần rồi thôi. Công tắc này tắt sẵn.
- **Hình nền mới** ở màn khởi động và launcher, do Gia Cát Kiên thiết kế.

</details>

<details><summary>v1.3</summary>

- **Vào xem là trận chạy luôn**, cả ở màn xem lại lẫn POV, không phải bấm phát.
- **Đoạn đầu trận mượt hơn**: sửa lỗi hình bị giật và quân đứng rồi nhảy trong những giây đầu.
- **Chọn chỗ lưu trận**: tool hỏi trong lần mở đầu tiên, sau đó đổi được bằng nút **Đổi chỗ lưu**.
- Màn chi tiết trận gọn hơn.

Những chỗ mà lúc ghi bị thiếu hình thì khi xem quân vẫn nhảy.

</details>

<details><summary>v1.2</summary>

- **Ghi đều hơn**: 25 hình cho mỗi giây trong trận, kể cả khi chơi ở tốc độ nhanh hoặc ổ đĩa đang bận. Bản trước có thể mất hình ở những lúc này.
- **Mở trận**: trang giới thiệu có đủ người chơi, quân và bản đồ ngay từ đầu. Trận mở lần đầu có thể phải chờ khoảng 2 giây.
- **Chi tiết trận**: thêm giờ kích đời 2, 3, 4.
- **Màu người chơi** khớp với màu quân trong game.
- Bảng quân đang chọn ở màn xem lại nhỏ gọn hơn, đỡ che bản đồ.

Trận đã ghi bằng bản cũ mà thiếu hình thì không khôi phục được.

</details>

## Tool làm gì với game

- Tool **chỉ đọc** dữ liệu của game đang chạy. Tool không sửa bộ nhớ, không chèn mã và không điều khiển game.
- Trận chơi qua mạng được khóa tới khi trận kết thúc. Trong lúc chơi, tool không cho xem bản đồ hay tài nguyên của đối thủ. Overlay có biểu đồ Timeline của mọi người chơi, giống Timeline trong menu Achievements của game.
- Mỗi nền tảng chơi mạng có quy định riêng về phần mềm chạy kèm. Hãy xem quy định trước khi dùng.

## Đây là bản thử nghiệm

Tool chưa được kiểm tra trên đủ nhiều máy và nhiều trận, nên có thể còn lỗi. Không báo can thiệp không có nghĩa là trận đó chắc chắn không có hack.

## Ghi nhận

Đây là dự án của người hâm mộ, không thuộc và không được Microsoft bảo trợ. Age of Empires là nhãn hiệu của Microsoft. Tên và logo của các nền tảng chơi mạng thuộc về chủ sở hữu của chúng.

Chữ Space Grotesk, Oswald, Inter và Roboto Condensed theo giấy phép SIL OFL. Giọng đọc tạo bằng VieNeu-TTS, giấy phép Apache-2.0. Chương trình dùng .NET của Microsoft, giấy phép MIT.

## Bản quyền

Bản quyền © 2026 **Gia Cát Kiên**. Các phần của bên thứ ba nêu ở mục Ghi nhận thuộc về chủ sở hữu của chúng.
