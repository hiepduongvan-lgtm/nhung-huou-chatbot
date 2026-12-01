# HiHa Vitality – Mô hình hệ sinh thái sản xuất nhung hươu

| File | Nội dung |
|---|---|
| `HiHa_HeSinhThai_MoPhong.mp4` | Video mô phỏng động, 74 giây, 1920×1080, không có tiếng |
| `HiHa_TongMatBang.png` | Ảnh tổng mặt bằng 4K (3840×2160), có mũi tên dòng chảy |
| `hiha-he-sinh-thai.html` | Bản tương tác: mở bằng trình duyệt, có nút phát/dừng, tua, nhảy cảnh |

## Phân khu (4 góc, trục đường nội bộ chữ thập)

1. **Đồng cỏ voi (~3 ha)**: vùng nguyên liệu thức ăn xanh. Có máy băm cỏ tại chỗ và khu ủ phân hữu cơ bên cạnh.
2. **Trang trại hươu sao**: chuồng dài, mái tôn có lắp pin mặt trời. Tách đàn hươu cái/hươu con và hươu đực lấy nhung. Máng ăn, máng uống dọc chuồng, kho thức ăn xanh sát đường.
3. **Khu thu hoạch nhung – trạm thú y**: chuồng ép (crate), thùng bảo quản lạnh. Bên cạnh là ô cách ly/theo dõi sức khỏe. Có lối riêng cho xe lạnh xuống nhà máy.
4. **Nhà máy chế biến (định hướng GMP)**: dây chuyền chữ U gồm 8 công đoạn: tiếp nhận & kiểm định → làm sạch, cạo lông → hấp, sấy lạnh → thái lát, nghiền bột → chiết xuất cao, ngâm rượu → chiết rót, đóng gói → kiểm nghiệm QC → kho thành phẩm → bến xuất hàng.
5. **Văn phòng điều hành**: dựng theo ảnh hiện trạng (nhà trắng 2 tầng, hàng cột tròn, sân gạch đỏ, cây cổ thụ). Đây là nơi điều phối sản xuất, quản lý đơn hàng, CRM, chatbot, kế toán và tồn kho.

## Vòng tuần hoàn

Cỏ voi → Hươu → Nhung (chuỗi lạnh) → Nhà máy → Thành phẩm → Khách hàng.
Phân hươu → Ủ vi sinh → Bón lại đồng cỏ. Dữ liệu từ mọi khâu đổ về văn phòng điều hành (truy xuất theo mã lô và từng cá thể hươu).

> Số liệu trên bảng điều hành trong video (đơn hàng, tồn kho, 120 con...) chỉ là **minh họa**.

## Xuất lại video sau khi sửa HTML

Cần Node + Playwright + ffmpeg. Trang có hàm `window.renderAt(t)` (khi mở với `?render=1`) để vẽ từng khung hình. Hàm `window.renderPlan()` vẽ ảnh mặt bằng 4K.
