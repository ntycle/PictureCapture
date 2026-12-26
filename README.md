<div align="center">

<img src="icon.png" width="96" alt="Biểu tượng UniCap">

# UniCap

**Chụp màn hình, đánh dấu, dán vào chat.**<br>
Miễn phí, nhỏ gọn, không cần cài đặt.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.3.1-1E88E5)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![macOS](https://img.shields.io/badge/macOS-beta-555555)
![Ubuntu](https://img.shields.io/badge/Ubuntu-beta-E95420)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-beta-69A84F)

[Tải về](#tải-về) · [Cách dùng](#cách-dùng) · [Phím tắt](#phím-tắt-khi-đang-chụp) · [Hỏi đáp](#hỏi-đáp) · [English](#english)

<img src="gioi-thieu.png" alt="UniCap đang chụp: vùng chọn có khung đỏ, mũi tên, ghi chú, số thứ tự và cột số điện thoại đã làm mờ">

<sub>Giao diện khi đang chụp. Số liệu trong ảnh là dữ liệu mẫu.</sub>

</div>

## Tải về

| Hệ điều hành | File tải | Dung lượng |
|---|---|---|
| **Windows** 10, 11 (64-bit) | [**UniCap.zip**](https://github.com/ntycle/UniCap/raw/main/UniCap.zip) | 0,2 MB |
| **macOS** 11 trở lên, Apple Silicon và Intel *(beta)* | [**UniCap-macOS.zip**](https://github.com/ntycle/UniCap/raw/main/UniCap-macOS.zip) | 1,5 MB |
| **Ubuntu** 22.04, 24.04, 26.04 *(beta)* | [**UniCap-Ubuntu.tar.gz**](https://github.com/ntycle/UniCap/raw/main/UniCap-Ubuntu.tar.gz) | 0,9 MB |
| **Linux Mint** 21.3, 22, 27 *(beta)* | [**UniCap-LinuxMint.tar.gz**](https://github.com/ntycle/UniCap/raw/main/UniCap-LinuxMint.tar.gz) | 0,9 MB |

Bản macOS và Linux đang thử nghiệm. Bản macOS đã chạy thử trên macOS 15 và 26. Bản Linux dành cho máy Intel/AMD 64-bit. Gặp lỗi, bạn báo giúp tại [Issues](https://github.com/ntycle/UniCap/issues).

## Cách dùng

1. **Mở ứng dụng.** Giải nén file tải về, rồi mở `UniCap.exe` (Windows) hoặc nhấp đúp `UniCap` (macOS, Linux). Trên macOS, xem [cách mở lần đầu](#mở-lần-đầu-trên-macos).
2. **Chụp.** Nhấn `Ctrl+Shift+Z`, kéo chuột chọn vùng, hoặc nhấp vào một cửa sổ để chụp cả cửa sổ đó.
3. **Đánh dấu.** Thêm mũi tên, khung, chữ, số thứ tự...
4. **Gửi.** Nhấn `Enter` để chép, rồi `Ctrl+V` vào ô chat (macOS: `Cmd+V`).

### Mở lần đầu trên macOS

macOS chặn ứng dụng chưa đăng ký với Apple và yêu cầu cấp quyền chụp màn hình. Bạn chỉ cần làm một lần:

1. Kéo `UniCap` vào thư mục **Applications** rồi nhấp đúp. Khi macOS báo chặn, bấm **Done**.
2. Mở **System Settings > Privacy & Security**, kéo xuống dưới, bấm **Open Anyway**.
3. Trong cửa sổ UniCap, bấm **Mở trang cấp quyền**, bật UniCap trong danh sách, rồi quay lại bấm **Mở lại UniCap**.

## Tính năng

- **Chụp một vùng, một cửa sổ** hoặc cả màn hình
- **Đánh dấu:** mũi tên, đường thẳng, khung, elip, bút vẽ, bút dạ quang, chữ
- **Đánh số tự động** 1, 2, 3 để hướng dẫn từng bước
- **Làm mờ** số điện thoại, email, địa chỉ
- **Sửa lại được:** dời, sửa, xoá, hoàn tác hình đã vẽ
- **Lưu ảnh PNG** khi cần giữ lại
- **Đổi phím tắt** theo ý bạn
- **Tiếng Việt và tiếng Anh**
- **Gọn nhẹ:** viết bằng Rust, bản Windows chỉ khoảng 0,4 MB sau khi giải nén. Chép cả thư mục sang máy khác, cài đặt vẫn giữ nguyên

## Phím tắt khi đang chụp

| Phím | Chức năng |
|---|---|
| `Enter` hoặc `Ctrl+C` | Chép ảnh và đóng |
| `Ctrl+S` | Lưu file PNG |
| `Ctrl+Z` / `Ctrl+Y` | Hoàn tác / làm lại |
| `Ctrl+A` | Chọn cả màn hình |
| `1` đến `9`, `0` | Đổi công cụ |
| Mũi tên, `Home`, `End` khi gõ chữ | Dời con trỏ; giữ `Shift` để bôi đen |
| Giữ `Shift` khi vẽ | Hình vuông, hình tròn, đường thẳng ngay ngắn |
| Lăn chuột | Đổi độ dày nét, cỡ chữ |
| `Esc` | Thoát |

Trên macOS, dùng `Cmd` thay cho `Ctrl` trong bảng này. Phím bắt đầu chụp vẫn là `Ctrl+Shift+Z`.

Hướng dẫn đầy đủ nằm trong file `HUONG-DAN.txt` của mỗi bản tải về.

## Hỏi đáp

<details>
<summary><b>Windows hiện cảnh báo SmartScreen?</b></summary>
<br>

Ứng dụng chưa có chữ ký số nên Windows có thể cảnh báo ở lần mở đầu. Chỉ nên chạy file tải từ trang này.
</details>

<details>
<summary><b>Ubuntu hoặc Linux Mint hỏi quyền chụp màn hình?</b></summary>
<br>

Bấm **Allow** ở lần chụp đầu tiên. Riêng Ubuntu 22.04 hỏi **Share** ở mỗi lần chụp. Muốn bỏ, hãy đăng xuất, chọn phiên **Ubuntu on Xorg** rồi đăng nhập lại.
</details>

<details>
<summary><b>Trên Linux, nhấp vào cửa sổ mà không chọn được?</b></summary>
<br>

Phiên Wayland không cho ứng dụng biết vị trí các cửa sổ, nên bạn kéo chuột để chọn vùng. Tính năng này dùng được ở phiên Xorg: khi đăng nhập, trên Linux Mint chọn phiên không có chữ "Wayland", trên Ubuntu 22.04 và 24.04 chọn **Ubuntu on Xorg**. Ubuntu 26.04 chỉ có Wayland.
</details>

<details>
<summary><b>Ảnh lưu ở đâu?</b></summary>
<br>

Trong thư mục `Screenshots` cạnh ứng dụng; trên macOS là `Pictures/UniCap`. Bạn đổi được trong Cài đặt.
</details>

<details>
<summary><b>Xem số phiên bản ở đâu?</b></summary>
<br>

Trên thanh tiêu đề của cửa sổ Cài đặt.
</details>

<details>
<summary><b>Gỡ ứng dụng thế nào?</b></summary>
<br>

- **Windows:** tắt "Khởi động cùng Windows" nếu đã bật, thoát ứng dụng rồi xoá thư mục.
- **macOS:** tắt "Khởi động cùng máy" nếu đã bật, thoát UniCap từ thanh menu rồi xoá ứng dụng.
- **Linux:** chạy `./UniCap --uninstall` rồi xoá thư mục.
</details>

## Có gì mới

**1.3.1** (26/12/2026)

- Sửa chữ ở giữa câu: nhấp vào chỗ cần sửa, kéo để bôi đen, nhấp đúp để bôi cả từ, dùng được phím mũi tên, Home, End và Delete
- Chữ trên nền tối sạch và nét hơn: viền quanh chữ chỉ hiện khi màu chữ gần giống màu nền
- File Windows nhẹ hơn, còn khoảng 0,4 MB

**1.3.0** (26/12/2026)

- Chụp cả một cửa sổ: rê chuột cho cửa sổ sáng lên rồi nhấp một cái (trên Linux cần phiên Xorg)
- Chữ ghi chú sắc nét hơn, viền quanh chữ mỏng hơn
- Khung, đường thẳng và mũi tên ngang dọc có mép rõ, không còn viền mờ
- Vẽ mượt hơn trên màn hình lớn, tốn ít bộ nhớ hơn khi chụp
- Bản Windows hiện màn hình chụp nhanh hơn ở lần chụp đầu tiên

**1.1.0** (25/12/2026)

- Thêm bản cho macOS, Ubuntu và Linux Mint (beta)
- Hiện số phiên bản trên cửa sổ Cài đặt và trong thuộc tính file

**1.0**

- Bản đầu tiên cho Windows

## English

UniCap is a small, free screenshot tool for Windows 10/11, with beta versions for macOS, Ubuntu and Linux Mint. Press `Ctrl+Shift+Z`, select an area or click a window, add arrows, boxes, text or numbers, press `Enter` to copy, then paste it into your chat. On macOS, open **System Settings > Privacy & Security** and click **Open Anyway** the first time, then allow Screen Recording. No installation needed. Click **English** in Settings to switch the language.

---

<div align="center">

Tài trợ bởi [quanlytro.net](https://quanlytro.net) - Quản Lý Phòng Trọ Miễn Phí

</div>
