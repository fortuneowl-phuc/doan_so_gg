# 🎯 Đoán Số Bí Mật

Game đoán dãy số viết bằng **Python** với giao diện **Tkinter** và lưu lịch sử bằng **SQLite**.
Đây là dự án cá nhân môn *Nhập môn tin học và lập trình* (Chương 5 – Ứng dụng Python), PTIT.

## Luật chơi
Máy chọn một dãy số bí mật. Mỗi lần bạn đoán, game trả về hai thông tin:
- **Số chữ số trúng:** có bao nhiêu chữ số của lượt đoán xuất hiện trong dãy bí mật (kể cả sai vị trí).
- **Số chữ số đúng vị trí:** có bao nhiêu chữ số nằm đúng vị trí.

Ví dụ: bí mật `4719`, đoán `4170` → trúng 3, đúng vị trí 1.

Không giới hạn số lượt đoán, chơi lại bao nhiêu lần tùy ý.

## Tính năng
- 4 chế độ có sẵn (Dễ, Thường, Khó, Cực khó) và chế độ tùy chỉnh: 3–10 chữ số, cho phép hoặc không cho phép chữ số trùng.
- Gợi ý: tiết lộ một chữ số đúng vị trí, tối đa `n // 3` lần mỗi ván (n là số chữ số).
- Đồng hồ bấm giờ, kiểm tra dữ liệu nhập (đúng độ dài, chỉ nhập số, không trùng nếu chế độ cấm).
- Lưu mọi ván chơi và từng lượt đoán vào SQLite, xem lại lịch sử và chi tiết từng ván, xóa ván.
- Bảng xếp hạng theo từng chế độ.

## Cách tính điểm xếp hạng
```
điểm = số lượt đoán + 5 × số lần dùng gợi ý
```
Điểm càng thấp càng tốt. Nếu bằng điểm thì ai nhanh hơn xếp trên.

## Giao diện
| Menu chọn chế độ | Đang chơi |
|---|---|
| ![menu](anh/menu.png) | ![dang choi](anh/dang_choi.png) |

| Thắng | Lịch sử | Xếp hạng |
|---|---|---|
| ![thang](anh/thang.png) | ![lich su](anh/lich_su.png) | ![xep hang](anh/xep_hang.png) |

## Cách chạy
Yêu cầu: Python 3.8 trở lên (Tkinter và sqlite3 đã có sẵn trong bản Python cài từ python.org).

```bash
python app.py
```
File cơ sở dữ liệu `doan_so.db` sẽ được tạo tự động ở lần chạy đầu tiên.

## Cấu trúc thư mục
| File | Vai trò |
|---|---|
| `app.py` | Cửa sổ chính, màn hình menu, chuyển màn hình |
| `logic.py` | Sinh số bí mật, tính kết quả, tính điểm (không phụ thuộc giao diện) |
| `csdl.py` | Lớp `CoSoDuLieu`: tạo bảng, lưu ván, truy vấn lịch sử và xếp hạng |
| `man_choi.py` | Màn hình chơi game |
| `man_ho_so.py` | Màn hình hồ sơ: bảng tổng hợp, lịch sử, xếp hạng |
| `widgets.py` | Các thành phần giao diện dùng chung (nút, thẻ, bảng, màu sắc) |

## Công nghệ
Python 3 · Tkinter/ttk · SQLite (`sqlite3`)

## Tác giả
Nguyễn Trọng Phúc – Sinh viên năm nhất, Khoa học máy tính, PTIT.
