# BITLINE

**Kiểm chứng chất lượng âm thanh thật (Lossless / Hi-Res) & bật Bit-Perfect toàn máy cho Windows 10 / 11.**

> **[Tải xuống BITLINE v6.15.0 cho Windows 64-bit (.exe — 48.58 MB)](https://github.com/nguyengiabao100624/bitline-releases/releases/latest/download/BITLINE-Setup-6.15.0.exe)**
> Cài đặt 1 chạm · Không cần cài thêm .NET · Không đòi quyền Admin · Tự động cập nhật bản mới
> SHA-256 (`BITLINE-Setup-6.15.0.exe`): `FAE5D52E0800A253048BD832A7A2346FB88940184CC1C6BD455B688FA2A8C23A`

---

## BITLINE giúp bạn làm gì?

Windows mặc định trộn lại toàn bộ âm thanh qua bộ xử lý hệ thống (Mixer, hiệu ứng APO, bộ nén `-0.14 dB`), làm giảm chi tiết hoặc khiến bạn không biết bản nhạc mình đang nghe có thật sự đạt chuẩn Lossless / Hi-Res hay không. **BITLINE giải quyết gọn trong một ứng dụng duy nhất:**

1. **Phát hiện nhạc Hi-Res / Lossless thật hay giả (upsample / nén lại):** Tự động phân tích trực tiếp tệp nhạc (`FLAC`, `WAV`, `AIFF`, `ALAC`, `MP3`, `AAC`) và đo phổ tần thời gian thực (FFT 30 Hz + mạch 24-bit hoạt động) để biết bản thu có thật sự giữ đủ dải tần & độ sâu bit hay chỉ là file nâng khống.
2. **Đối chiếu 5 lớp: Nguồn gốc vs Thực tế tới tai nghe:** Tự nhận diện ứng dụng đang phát (YouTube/Chrome/Brave, Spotify, Tidal, foobar2000, game...) và báo rõ tiếng có đang bị Windows can thiệp, hạ tần số lấy mẫu, cắt xuống 16-bit hay bị nén Bluetooth A2DP hay không, hiển thị trọn vẹn thông số nguồn nhạc trên mọi kích thước cửa sổ.
3. **Bật Bit-Perfect toàn máy bằng 1 nút bấm:** Gom âm thanh từ mọi trình duyệt, game và ứng dụng nghe nhạc truyền thẳng qua **WASAPI Exclusive** tới tai nghe dây / USB DAC — bỏ qua hoàn toàn hiệu ứng Windows mà vẫn chỉnh được âm lượng bằng thanh loa Windows bình thường.
4. **An toàn, mượt mà cho Tai nghe Bluetooth & Loa Laptop:** Tự động dùng **Cầu nối sạch Bluetooth (Shared)** với bộ đệm chống lách tách/giật tiếng khi xem YouTube & mở nhiều app (`60 ms` / `70–115 ms`), đo Loopback hậu APO trung thực, giữ đúng tốc độ phát `1x / 2x / 3x` và bảo vệ loa SmartAmp OEM trên loa laptop.
5. **Trình phát nhạc Lossless gọn đẹp, đa giao diện (v6.15.0):** Quản lý danh sách phát (lưu lịch sử tự động, tìm kiếm không dấu, trộn bài, lặp 1 bài / cả danh sách, nghe song song với chuyển nóng tức thì nút **Cùng app** ngay giữa bài hát giữa `WASAPI Exclusive` và `Windows Shared`, tự động nhả khóa DAC và chống nhấp nháy thông số), **6 bảng màu × 3 bố cục** (`Studio`, `Chia đôi 2 cột`, `Tối giản`), khởi chạy mặc định toàn màn hình kèm Splash Screen native theo theme, logo 5 cột đồng bộ toàn hệ thống, nút chỉnh nhanh đệm cầu nối (`15ms / 25ms / 40ms`) và thang đo **Đỉnh True-Peak L/R** chống cắt xén ở mọi tỷ lệ thu phóng (`85%–130%`).
6. **Thư viện nhạc đa nguồn & chỉnh sửa thông tin toàn diện:** Tự động đồng bộ các bài hát đã thêm vào Thư viện kèm thẻ thông tin và ảnh bìa nhúng; quét kho nhạc Google Drive / OneDrive / ổ mạng nhiều tầng không tải trước (0 byte); thêm, xóa và chỉnh sửa tên bài hát, nghệ sĩ, album, năm phát hành, thể loại cùng ảnh bìa bài hát/album/nghệ sĩ trực tiếp.
7. **Đồng bộ & phát hiện trung thực Peace Equalizer / Equalizer APO (64-bit):** Tự động quét Registry Windows APO, đọc trạng thái mở, nút nguồn, tắt tiếng và preset của Peace; giữ nguyên EQ trong **WASAPI Exclusive**, chống nhân đôi EQ trên cả Exclusive lẫn Bluetooth Shared, kèm nút tắt APO 1 chạm và biểu đồ đáp tuyến `10 Hz – 20 kHz (-30 đến +30 dB)`.

---

## Giao diện thực tế

![Giao diện chính BITLINE Studio](preview-studio.png)

![6 bảng màu và 3 bố cục giao diện trong Cài đặt BITLINE](preview-themes.png)

---

## Phù hợp với ai?

- **Người dùng USB DAC / tai nghe dây:** Muốn chắc chắn Windows không làm méo tiếng và muốn bật Bit-Perfect cho cả Spotify, YouTube, game lẫn file nhạc cục bộ.
- **Người sưu tầm nhạc FLAC / Hi-Res:** Muốn kiểm tra nhanh file tải về có phải Hi-Res thật hay chỉ bị upsample từ CD/MP3.
- **Người nghe nhạc hàng ngày trên Windows:** Cần một trình phát & đo âm thanh gọn gàng, đẹp mắt, tương thích tốt cả tai nghe Bluetooth lẫn loa laptop.

---

## Cài đặt & sử dụng nhanh

1. Tải tệp **[BITLINE-Setup-6.15.0.exe](https://github.com/nguyengiabao100624/bitline-releases/releases/latest/download/BITLINE-Setup-6.15.0.exe)** tại mục **[Releases](https://github.com/nguyengiabao100624/bitline-releases/releases/latest)**.
2. Nhấp đúp để cài đặt (chỉ mất vài giây, không đòi quyền Administrator).
3. Mở BITLINE: ứng dụng tự nhận thiết bị âm thanh & app đang phát.
   - *Mẹo:* Cài thêm **VB-Cable** (miễn phí) nếu muốn bật cầu nối gom âm thanh toàn bộ ứng dụng.
   - *Phím tắt toàn cục:* `Ctrl + Shift + B` để khóa / nhả nhanh thiết bị âm thanh bất cứ lúc nào.

---

## Yêu cầu hệ thống & Bản quyền

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit).
- **Quyền sở hữu:** BITLINE là phần mềm độc quyền (closed-source). Kho lưu trữ này chỉ phát hành các bản cài đặt chính thức (`.exe`), mã kiểm chứng SHA-256 và ghi chú cập nhật — không công khai mã nguồn.
- **Toàn bộ lịch sử phiên bản:** [Xem tại Releases](https://github.com/nguyengiabao100624/bitline-releases/releases).
