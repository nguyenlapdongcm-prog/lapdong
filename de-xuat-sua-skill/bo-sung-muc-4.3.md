# Đoạn bổ sung cho mục 4.3 của skill `soan-khbg-vat-li`

Dán ngay sau gạch đầu dòng "**Mô phỏng:** canvas có thanh trượt…".

- **Chuẩn trình bày của mô phỏng (bắt buộc):**
  1. *Một mục tiêu:* trước khi viết mã, ghi một câu "HS sẽ … bằng cách …" cho mô phỏng. Không viết được trong một câu thì thu hẹp phạm vi.
  2. *Ít điều khiển:* tối đa 1–3 thanh trượt, 0–3 nút (không tính nút Chạy/Dừng), tổng không quá 6. Điều khiển nào không phục vụ mục tiêu thì bỏ. Nhãn có đơn vị, ví dụ "V (mL)", không viết tắt.
  3. *Mở lên ở trạng thái dừng:* nút "▶ Chạy / ⏸ Dừng" chỉ điều khiển chuyển động của hạt hoặc vật. Các đại lượng vẫn đổi ngay khi kéo thanh trượt. Hint đầu trang nhắc bấm "Chạy".
  4. *Chữ tối thiểu 16px* ở mọi nơi, cả trong canvas và đồ thị, để đọc được từ cuối lớp.
  5. *Canvas sắc nét:* dùng hàm `crisp()` trong mẫu (nhân kích thước thật với `devicePixelRatio`). Mã vẽ chỉ dùng toạ độ lô-gic `cv.lw`, `cv.lh`, không dùng `cv.width`.
  6. *Trợ năng:* mỗi canvas có `role="img"` và `aria-label` mô tả bằng một câu. Với canvas hiển thị số đo, cập nhật `aria-label` theo giá trị hiện tại. Khung số đọc có `aria-live="polite"`. Không chỉ dùng đỏ/xanh lục để phân biệt hai trạng thái.
  7. *Không vẽ khi tab ẩn:* vòng `draw()` thoát sớm khi `!cv.offsetParent`.
- Khi viết lại mô phỏng cho bài mới, giữ nguyên các hàm `crisp`, `playBtn`, biến `running` và `clock` của mẫu; chỉ đổi phần vẽ và dữ liệu.

## Bổ sung cho mục 5 (kiểm tra)

- Mở file HTML bằng trình duyệt, xác nhận: (a) mới mở thì hạt đứng yên, bấm "Chạy" thì chuyển động, bấm lại thì dừng; (b) kéo thanh trượt thì số đọc đổi; (c) không có lỗi trong console; (d) không có chữ nhỏ hơn 16px trong phần mô phỏng.
