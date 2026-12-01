# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm Nhóm số 1 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | @Dpduc |
| Trưởng Marketing | @Vox304 |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | @congcoderht |
| Steward dữ liệu chuyến đi | @thangdktd |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | @vinhnk2753-blip |
| Trưởng Data Engineering (custodian) | @rollingthunder02 |
| Quan sát viên | @DuyNoNguyen |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Phiên họp hôm nay (01/12/27): hồ sơ xét là MKT-07 của trưởng Marketing, xin duyệt hai phần để triển khai từ 15/12:
- Phần A: gửi SMS khuyến mãi theo tuyến hay đi. Dữ liệu dùng trong công ty.
- Phần B: gửi danh sách khách đi sân bay cho đối tác bảo hiểm. Dữ liệu đưa ra ngoài công ty.
- **Trưởng Marketing** (trình bày hai phần của đề xuất): - Trong Q1/2027 tăng 10% các tuyến cố định (chuyến đi lặp lại), triển khai 15/12:
A. Dùng nội bộ: Gửi SMS khuyến mãi theo tuyến lặp lại dựa điểm đón - trả và sđt
B. Chia sẻ danh sách khách đi sân bay từ 2 lần/tháng (tên, SĐT, ngày đón) cho đối tác để cung cấp dv bảo hiểm, đối tác trả 15k/1 khách
- **Steward** (dữ liệu có dùng được không): - Dữ liệu hiện tại: 7% sđt sai định dạng, Dữ liệu chưa sẵn sàng để đưa trực tiếp vào chiến dịch Marketing.
- Khách hàng xác nhận khuyến mại ~55% -> không được mặc định những khách hàng còn lại đã đồng ý.
- Khi sử dụng dữ liệu chuyến đi lặp lại sẽ gây lộ thông tin cá nhân quan trọng của khách hàng
- Phê duyệt có điều kiện chỉ sử dụng dữ liệu khách hàng có sự đồng ý từ khách hàng, chỉ xác định 0-1 có chuyến đi lặp lại hay không, không xác nhận vị trí chính xác của khách hàng
- Không duyệt kế hoạch bán dữ liệu lộ trình của khách hàng cho bên bảo hiểm
- **DPO** (căn cứ pháp lý cho từng phần): - Đồng ý 2 đề xuất
- Cần đánh giá mức độ tác động sau khi xử lý dữ liệu cá nhân (Owner)
- Chưa kiếm tra lịch sử chuyến đi có thuộc danh mục dữ liệu nhạy cảm theo nghị định 356/2025 hay không
- **Data Engineering** (phương án kỹ thuật): - Kỹ thuật: Tạo được phân khúc ngay trong công cụ sms (Không cần xuất bản thô) - Mất 3 ngày để triển khai (Có thể tự động lọc khách đồng ý/không đồng ý)
- Sửa/lọc các sđt bị sai định dạng
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): - Ủng hộ mục tiêu tăng 10% nhưng cần xử lý vấn đề khiếu nại quảng cáo qua sms (dễ gây mất khách hàng) - rủi ro thuộc team marketing.
- Hiện trạng: Nhận khoảng 40 khiếu nại tin nhắn không mong muốn/tháng -> Chỉ chấp nhận khi có sự đồng thuận của khách
- Từ chối đưa thông tin khách hàng (Đồng ý với quyết định của DPO)
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): - Chốt phương án kế hoạch A theo đúng định hướng đề xuất
- Đưa phương án B lên xin ý kiến vào đại hội cổ đông (Tạm thời không duyệt)
- **Chủ tịch chốt:** Phần A: Owner ký
Phần B: Chủ tịch ký

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  |  | A | C | I | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | C |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C |  |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | C | I | C | I | R | C | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Đã phân tách đúng thẩm quyền: Phần A (dùng nội bộ) thuộc tầng Owner, Phần B (đưa ra ngoài) thuộc tầng Hội đồng dữ liệu. |
| Mỗi quyết định một người ký | 2 | Cả hai biên bản đều ghi duy nhất một chức danh ở dòng A (Phần A: Trưởng khối Vận hành; Phần B: Chủ tịch hội đồng dữ liệu). |
| Căn cứ pháp lý cho Phần B | 2 | Đã viện dẫn Nghị định 356/2025 và từ chối việc bán danh sách dữ liệu hành trình cho đối tác bảo hiểm (Lưu ý: nếu trong Biên bản 0003 mới chỉ ghi chung về điều kiện chia sẻ mà chưa nhấn mạnh từ khóa "cấm mua bán dữ liệu cá nhân", bạn nên bổ sung cụm từ "nghiêm cấm mua bán dữ liệu cá nhân" vào ô Căn cứ pháp lý của Biên bản 0003 để đạt trọn vẹn 2 điểm). |
| Điều kiện cho Phần A | 2 | Đã đưa ra 4 điều kiện cụ thể, đo lường được (lọc 7% SĐT lỗi, chỉ dùng tệp ~55% opt-in, biến nhị phân 0-1, hoàn tất DPIA trước 15/12/2027) và có ngày xem lại rõ ràng (2028-01-15). |
| RACI 5 quyết định | 2 | Cả 5/5 dòng đều xác định duy nhất một vai trò A và phân bổ đúng người thực hiện (R), tham vấn (C), thông báo (I) theo đúng thẩm quyền từng khối. |
| Tổng | 10/10 | |
