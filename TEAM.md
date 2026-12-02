# TEAM · Track 5 · Day 02

- **Tên nhóm:** NhomFirstTable
- **Lớp:** K5 · L3 · Track 5

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai đã thống nhất trong [hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md#bảy-vai-trong-phiên-hội-đồng).

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Vai trong phiên họp | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @Dpduc | | | Chủ tịch hội đồng (trưởng văn phòng governance) | |
| 2 | @Vox304 | | | Trưởng Marketing | |
| 3 | @congcoderht | | | Trưởng khối Vận hành (owner dữ liệu chuyến đi) | |
| 4 | @thangdktd |Nguyễn Hồng Thắng |2A202603829 | Steward dữ liệu chuyến đi | Đánh giá chất lượng, ý nghĩa và mức độ phù hợp của dữ liệu chuyến đi đối với đề xuất MKT-07; cung cấp thông tin về chất lượng số điện thoại, trạng thái consent và rủi ro tiết lộ địa chỉ cá nhân; đề xuất các điều kiện kiểm soát dữ liệu trước khi sử dụng.|
| 5 | @vinhnk2753-blip | | | DPO (nhân sự bảo vệ dữ liệu cá nhân) | Rà soát khía cạnh bảo vệ dữ liệu cá nhân (DPIA, danh mục dữ liệu nhạy cảm theo Nghị định 356/2025) trong phiên hội đồng MKT-07 |
| 6 | @rollingthunder02 | | | Trưởng Data Engineering (custodian) | Trả lời câu hỏi kỹ thuật về tạo được phân khúc ngay trong công cụ SMS, không cần xuất bảng thô. Lọc được những khách đã bật đồng ý. Mất khoảng 3 ngày và triển khai được, không quyết thay.|
| 7 | @DuyNoNguyen | | | Quan sát viên | Quan sát toàn bộ phiên hội đồng MKT-07, ghi chép diễn biến và hoàn thiện phiếu chấm quan sát viên (5 tiêu chí/10 điểm) để nhóm tự soát biên bản và RACI; rà soát hình thức nộp bài (sửa định dạng ngày xem lại) và cập nhật 3 tệp biên bản/phiên họp lên repo. |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài reflection cá nhân nộp riêng trên LMS.

### @vinhnk2753-blip

- **Phần tôi đã đóng góp:** Giữ vai DPO trong phiên hội đồng MKT-07; góp ý về bảo vệ dữ liệu cá nhân (nhắc yêu cầu đánh giá tác động DPIA và kiểm tra lịch sử chuyến đi theo danh mục dữ liệu nhạy cảm của Nghị định 356/2025) và rà soát điểm còn thiếu về căn cứ pháp lý trong biên bản.
- **Điều tôi học được:** Một bộ chính sách dữ liệu tốt là chưa đủ cho governance; cần gắn rõ tầng quyết định, đúng một chức danh người ký (A), căn cứ pháp lý cụ thể và cơ chế thực thi, giám sát có chỉ số đo.

### @rollingthunder02

- **Phần tôi đã đóng góp:** Giữ vai Trưởng Data Engineering (custodian) trong phiên hội đồng MKT-07; trình bày phương án kỹ thuật an toàn (tạo phân khúc trực tiếp trên công cụ SMS không cần xuất bảng thô, lọc đúng hành khách đã bật đồng ý, ước tính triển khai khoảng 3 ngày), đồng thời góp ý các điều kiện kỹ thuật kiểm tra được cho biên bản và rà soát vai trò của DE trong bảng RACI.
- **Điều tôi học được:** Đội kỹ thuật (custodian) có trách nhiệm cung cấp phương án thực thi an toàn và thiết kế rào chắn kỹ thuật, không quyết định thay chủ sở hữu dữ liệu (Owner) hay Hội đồng; chỉ triển khai hệ thống khi đã có đúng một chức danh người ký (A), căn cứ rõ ràng và chỉ số giám sát đo được.

### @thangdktd

- **Phần tôi đã đóng góp** Cung cấp ba bằng chứng: 7% số điện thoại sai định dạng, trường consent chỉ có từ tháng 3/2026 với khoảng 55% khách đã bật, nguy cơ lộ địa chỉ nhà và nơi làm việc. Đề xuất phê duyệt có điều kiện đối với phần A và không chấp thuận phần B theo phương án hiện tại.
- **Điều tôi học được** Dữ liệu có sẵn và đúng định dạng không đồng nghĩa với dữ liệu được phép sử dụng. Steward có quyền quyết định quy tắc chất lượng và định nghĩa dữ liệu trong phạm vi tiêu chuẩn đã được phê duyệt, nhưng không quyết định thay Owner về mục đích sử dụng. Các yêu cầu về chất lượng và quyền riêng tư cần được chuyển thành những control có thể kiểm tra, đo lường và giám sát.

### @DuyNoNguyen

- **Phần tôi đã đóng góp:** Giữ vai Quan sát viên trong phiên hội đồng MKT-07; theo dõi diễn biến, hoàn thiện phiếu chấm quan sát viên để nhóm tự rà soát 5 tiêu chí (tách hai tầng, đúng một chức danh ký A, căn cứ pháp lý Phần B, điều kiện đo lường được Phần A và RACI 5 quyết định); rà soát lỗi hình thức theo bộ kiểm tra tự động và đưa 3 tệp (`0002`, `0003`, `ngay-02/lab-hoi-dong.md`) lên repo nhóm.
- **Điều tôi học được:** Quan sát phiên họp từ bên ngoài cho thấy rõ ranh giới giữa các tầng quyết định và tín hiệu leo thang; một quyết định governance chỉ vận hành được khi có đúng một chức danh ký (A), căn cứ pháp lý trích rõ ràng, điều kiện đo được và ngày xem lại cụ thể thay vì đồng thuận chung chung.

### @ten-github

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

PR của bài nhóm hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản gửi qua PR. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
