# 0002 · Dùng dữ liệu chuyến đi cho SMS khuyến mãi

**Quyết định:** Chấp thuận có điều kiện. Chỉ sử dụng dữ liệu chuyến đi lặp lại (dạng cờ 0-1) để gửi SMS khuyến mãi nội bộ trên tệp khách hàng đã xác nhận đồng ý (opt-in) và làm sạch số điện thoại, áp dụng từ ngày 15/12/2027.

**Tầng quyết định:** Owner

**Người quyết (A):** Trưởng khối Vận hành

**Hỏi ý kiến trước (C):** Steward dữ liệu chuyến đi; DPO (nhân sự bảo vệ dữ liệu cá nhân); Trưởng Data Engineering

**Báo sau (I):** Chủ tịch hội đồng dữ liệu; Trưởng Marketing

**Ngày:** 2026-12-01

**Bối cảnh:** Hồ sơ MKT-07 do Trưởng Marketing đề xuất nhằm tăng 10% tuyến cố định trong Q1/2027. Hội đồng đã cân nhắc giữa mục tiêu tăng trưởng doanh thu với các rủi ro: hiện có 7% SĐT sai định dạng, chỉ ~55% khách hàng đồng ý nhận tin quảng cáo, công ty đang nhận ~40 khiếu nại SMS/tháng, và nguy cơ lộ thông tin đời tư nếu dùng chi tiết tuyến đi lặp lại. (Hồ sơ MKT-07, Phần A.)

**Điều kiện:**
- Trưởng Data Engineering hoàn thành lọc bỏ 7% số điện thoại sai định dạng và chỉ lấy tệp khách hàng đã xác nhận đồng ý (~55%) trực tiếp trên công cụ SMS (không xuất file thô), hoàn tất trong 3 ngày trước 15/12/2027.
- Steward dữ liệu chuyến đi kiểm tra đảm bảo dữ liệu chỉ dùng dưới dạng biến nhị phân 0-1 (có/không đi tuyến lặp lại), không trích xuất tọa độ vị trí chi tiết của khách hàng trước ngày 15/12/2027.
- Trưởng khối Vận hành phối hợp với DPO hoàn tất Đánh giá tác động xử lý dữ liệu cá nhân (DPIA) và rà soát danh mục dữ liệu nhạy cảm theo Nghị định 356/2025 trước ngày 15/12/2027.
- Trưởng Marketing giám sát tỷ lệ khiếu nại tin nhắn rác hàng tháng đảm bảo không vượt ngưỡng hiện tại (40 khiếu nại/tháng); nếu vượt ngưỡng sẽ tạm dừng chiến dịch và mở lại hồ sơ.

**Căn cứ pháp lý:** Nghị định 356/2025 (rà soát danh mục dữ liệu cá nhân nhạy cảm đối với lịch sử chuyến đi và thực hiện đánh giá tác động xử lý dữ liệu cá nhân DPIA).

**Bằng chứng:** Hồ sơ MKT-07; ghi chép phiên họp trong ngay-02/lab-hoi-dong.md

**Xem lại khi nào:** 2027-03-31

**Thay thế quyết định:** không
