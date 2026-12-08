# 4 · Case study 2 — Amazon: thiên lệch trong công cụ xếp hạng CV thử nghiệm

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon; công cụ thử nghiệm dùng học máy để chấm điểm hồ sơ tuyển dụng.[2] |
| 2. Thời gian, địa điểm / bối cảnh | Nhóm kỹ thuật của Amazon tại Edinburgh phát triển công cụ từ năm 2014. Theo Reuters, đến năm 2015 Amazon nhận ra điểm cho các vị trí phát triển phần mềm và công việc kỹ thuật không trung lập về giới.[2] |
| 3. AI được dùng để làm gì | Đọc CV và cho điểm từ **1 đến 5 sao** để gợi ý ứng viên đáng xem xét. Nguồn của Reuters cho biết người tuyển dụng có xem gợi ý, nhưng không dựa duy nhất vào điểm xếp hạng.[2] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Reuters tường thuật công cụ hạ điểm CV có từ “women’s” và giảm xếp hạng người tốt nghiệp một số trường chỉ dành cho nữ. Nhóm sửa các tín hiệu đã phát hiện, nhưng việc sửa không bảo đảm các tín hiệu gián tiếp khác biến mất; dự án thử nghiệm bị dừng.[2] |
| 5. Số liệu có nguồn | Reuters mô tả công cụ hạ xếp hạng người tốt nghiệp **hai trường chỉ dành cho nữ**. Dữ liệu học lấy từ CV gửi đến Amazon trong **10 năm**, phần lớn đến từ nam giới. Hai số này mô tả quy tắc thiên lệch quan sát được và phạm vi dữ liệu học, không phải số ứng viên bị loại.[2] |
| 6. Nguồn | [2] *Amazon scraps a secret A.I. recruiting tool that showed bias against women* · Reuters, CNBC đăng lại · 10/10/2018 · [bài trên CNBC](https://www.cnbc.com/2018/10/10/amazon-scraps-a-secret-ai-recruiting-tool-that-showed-bias-against-women.html). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận ở mức tường thuật:** Reuters ghi nhận dấu hiệu hạ điểm gắn với giới dựa trên nguồn tin biết về dự án.[2] **Nhận định của tôi:** Dù người tuyển dụng có quyền quyết định, thứ tự hiển thị vẫn có thể quyết định họ đọc hồ sơ nào trước. Kiểm thử nên so thứ hạng của hai CV tương đương về năng lực nhưng khác từ ngữ gợi giới. **Chưa có bằng chứng:** Ứng viên cụ thể bị mất phỏng vấn do điểm, chênh lệch tỷ lệ được mời phỏng vấn, hay mức độ triển khai thực tế. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi công cụ gán điểm cho CV kỹ thuật và điểm đó được xem như một gợi ý trước lúc người tuyển dụng quyết định đọc hồ sơ nào.[2] |
| 2. Stakeholder bị ảnh hưởng | Người nộp CV có tín hiệu gợi giới nữ, kể cả người không truy cập công cụ; người đọc CV trong bộ phận tuyển dụng; Amazon và nhóm phát triển công cụ. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Công cụ được Reuters mô tả là làm giảm điểm theo từ ngữ hoặc trường học liên quan đến giới, không phải dựa riêng trên năng lực phù hợp yêu cầu công việc.[2] |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: model** — đầu vào học từ CV lịch sử chủ yếu của nam và Reuters ghi nhận công cụ dùng tín hiệu gợi giới khi xếp hạng. Nguồn không công bố đủ chi tiết để tách tác động của dữ liệu, cách chọn đặc trưng và mục tiêu huấn luyện.[2] |
| 5. Harm xảy ra là gì? | **Ứng viên:** bị hạ điểm theo tường thuật; mất cơ hội phỏng vấn là **nguy cơ**, chưa có ví dụ được xác nhận.[2] **Người tuyển dụng:** nguy cơ bỏ sót CV phù hợp dù vẫn có quyền xem hồ sơ. **Amazon:** nhóm dự án bị giải tán theo nguồn tin của Reuters; thiệt hại tài chính hoặc pháp lý cụ thể không được nguồn định lượng.[2] |
| 6. Harm lens | **Mất cơ hội việc làm (opportunity loss)** — nguy cơ do CV bị đẩy xuống trong thứ tự xem xét. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | **Phạm vi quan sát được:** công cụ cho vị trí kỹ thuật; Reuters nêu tín hiệu từ CV người tốt nghiệp hai trường chỉ dành cho nữ. **Chưa đủ dữ liệu để đánh giá** số người bị hạ điểm hoặc mất phỏng vấn.[2] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Bài báo mô tả dấu hiệu hạ điểm nhưng không đo mức thay đổi cơ hội tuyển dụng của từng người. Hai trường và 10 năm dữ liệu học không phải số người chịu hại hay số lần lỗi. Thiếu tổng số CV mà công cụ đã chấm, tỷ lệ chấm lệch và số lần lỗi theo kỳ.[2] |
