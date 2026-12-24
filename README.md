# AOE Observer Pro

Tự ghi, xem lại và làm overlay livestream cho **Age of Empires: Rise of Rome**.

![Màn xem lại](xem-lai.jpg)

## Tải và cài

1. Vào mục **Releases**, tải `AOE-Observer-Pro.exe`.
2. Bấm đúp để mở. Lần đầu tool tự chép chương trình vào máy trong vài giây. Không cần cài thêm .NET.
3. Mở game và vào trận. Tool tự ghi, hết trận tự lưu.

Cần Windows 10 hoặc 11 bản 64-bit và một bản Rise of Rome đã cài sẵn trên máy. Tool không kèm game.

File chưa có chữ ký số nên Windows có thể hiện bảng xanh "Windows protected your PC". Nếu bạn tải từ đúng trang này và mã SHA-256 khớp với mã ghi ở Releases thì bấm **More info**, rồi **Run anyway**.

## Tính năng

- **Tự ghi trận** từ 1vs1 đến 4vs4, chơi một mình hoặc qua mạng.
- **Xem lại**: tua, đổi tốc độ, camera tự động, bấm tên game thủ để tới nhà người đó, bật tắt sương mù, timeline cả trận.
- **Màn POV**: xem như đang ngồi ở máy của từng người chơi.
- **Chi tiết trận**: đội hình hai bên và các loại quân đã dùng.
- **Cảnh báo can thiệp**: báo khi phát hiện dấu hiệu sửa game, đọc bằng giọng tiếng Việt.
- **Overlay cho OBS**: bảng tên, tỷ số, timeline, khung camera và khung bản đồ.

Hướng dẫn đầy đủ nằm trong `HUONG-DAN.txt`.

## Tool làm gì với game

- Tool **chỉ đọc** dữ liệu của game đang chạy. Tool không sửa bộ nhớ, không chèn mã và không điều khiển game.
- Trận chơi qua mạng được khóa tới khi trận kết thúc. Trong lúc chơi, tool không cho xem bản đồ hay dân số của đối thủ.
- Mỗi nền tảng chơi mạng có quy định riêng về phần mềm chạy kèm. Hãy xem quy định trước khi dùng.

## Đây là bản thử nghiệm

Tool chưa được kiểm tra trên đủ nhiều máy và nhiều trận, nên có thể còn lỗi. Không báo can thiệp không có nghĩa là trận đó chắc chắn không có hack.

## Ghi nhận

Đây là dự án của người hâm mộ, không thuộc và không được Microsoft bảo trợ. Age of Empires là nhãn hiệu của Microsoft. Tên và logo của các nền tảng chơi mạng thuộc về chủ sở hữu của chúng.

Chữ Space Grotesk, Oswald, Inter và Roboto Condensed theo giấy phép SIL OFL. Giọng đọc tạo bằng VieNeu-TTS, giấy phép Apache-2.0. Chương trình dùng .NET của Microsoft, giấy phép MIT.
