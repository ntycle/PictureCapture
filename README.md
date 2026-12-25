<div align="center">

<img src="icon.png" width="96" alt="Biểu tượng UniCap">

# UniCap

**Chụp màn hình, đánh dấu, dán vào chat.**<br>
Miễn phí, nhỏ gọn, không cần cài đặt.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.1.0-1E88E5)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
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
| **Ubuntu** 22.04, 24.04, 26.04 *(beta)* | [**UniCap-Ubuntu.tar.gz**](https://github.com/ntycle/UniCap/raw/main/UniCap-Ubuntu.tar.gz) | 0,9 MB |
| **Linux Mint** 21.3, 22, 27 *(beta)* | [**UniCap-LinuxMint.tar.gz**](https://github.com/ntycle/UniCap/raw/main/UniCap-LinuxMint.tar.gz) | 0,9 MB |

Bản Linux dành cho máy Intel/AMD 64-bit và đang thử nghiệm. Gặp lỗi, bạn báo giúp tại [Issues](https://github.com/ntycle/UniCap/issues).

## Cách dùng

1. **Mở ứng dụng.** Giải nén file tải về, rồi mở `UniCap.exe` (Windows) hoặc nhấp đúp file `UniCap` (Linux).
2. **Chụp.** Nhấn `Ctrl+Shift+Z`, kéo chuột chọn vùng.
3. **Đánh dấu.** Thêm mũi tên, khung, chữ, số thứ tự...
4. **Gửi.** Nhấn `Enter` để chép, rồi `Ctrl+V` vào ô chat.

## Tính năng

- **Đánh dấu:** mũi tên, đường thẳng, khung, elip, bút vẽ, bút dạ quang, chữ
- **Đánh số tự động** 1, 2, 3 để hướng dẫn từng bước
- **Làm mờ** số điện thoại, email, địa chỉ
- **Sửa lại được:** dời, sửa, xoá, hoàn tác hình đã vẽ
- **Lưu ảnh PNG** khi cần giữ lại
- **Đổi phím tắt** theo ý bạn
- **Tiếng Việt và tiếng Anh**
- **Gọn nhẹ:** viết bằng Rust, bản Windows chỉ khoảng 0,5 MB sau khi giải nén. Chép cả thư mục sang máy khác, cài đặt vẫn giữ nguyên

## Phím tắt khi đang chụp

| Phím | Chức năng |
|---|---|
| `Enter` hoặc `Ctrl+C` | Chép ảnh và đóng |
| `Ctrl+S` | Lưu file PNG |
| `Ctrl+Z` / `Ctrl+Y` | Hoàn tác / làm lại |
| `Ctrl+A` | Chọn cả màn hình |
| `1` đến `9`, `0` | Đổi công cụ |
| Giữ `Shift` khi vẽ | Hình vuông, hình tròn, đường thẳng ngay ngắn |
| Lăn chuột | Đổi độ dày nét, cỡ chữ |
| `Esc` | Thoát |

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
<summary><b>Ảnh lưu ở đâu?</b></summary>
<br>

Trong thư mục `Screenshots` cạnh ứng dụng. Bạn đổi được trong Cài đặt.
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
- **Linux:** chạy `./UniCap --uninstall` rồi xoá thư mục.
</details>

## Có gì mới

**1.1.0** (25/12/2026)

- Thêm bản cho Ubuntu và Linux Mint (beta)
- Hiện số phiên bản trên cửa sổ Cài đặt và trong thuộc tính file

**1.0**

- Bản đầu tiên cho Windows

## English

UniCap is a small, free screenshot tool for Windows 10/11, with beta versions for Ubuntu and Linux Mint. Press `Ctrl+Shift+Z`, select an area, add arrows, boxes, text or numbers, press `Enter` to copy, then paste it into your chat. No installation needed. Click **English** in Settings to switch the language.

---

<div align="center">

Tài trợ bởi [quanlytro.net](https://quanlytro.net) - Quản Lý Phòng Trọ Miễn Phí

</div>
