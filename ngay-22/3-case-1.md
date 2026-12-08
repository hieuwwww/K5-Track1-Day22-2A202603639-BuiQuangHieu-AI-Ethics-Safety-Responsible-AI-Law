# 3 · Case study 1 — iTutorGroup: tự động sàng lọc ứng viên theo tuổi

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup và các công ty đồng bị đơn; phần mềm tiếp nhận và sàng lọc hồ sơ tuyển gia sư. Đây là case **HR / tuyển dụng** vì hệ thống xử lý đơn xin việc, không phải dạy học.[1] |
| 2. Thời gian, địa điểm / bối cảnh | Đầu năm 2020, ứng viên ở Hoa Kỳ nộp hồ sơ làm gia sư tiếng Anh trực tuyến cho học viên tại Trung Quốc. EEOC khởi kiện năm 2022; văn bản thỏa thuận được nộp lên tòa năm 2023.[1] |
| 3. AI được dùng để làm gì | Theo cáo buộc của EEOC, phần mềm áp dụng ngưỡng tuổi khác nhau theo giới để tự động từ chối đơn. Đây là sàng lọc bằng thuật toán; tài liệu không xác nhận có dùng học máy.[1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | EEOC cáo buộc ứng viên đủ tiêu chuẩn bị mất cơ hội được tuyển vì tuổi. Các bị đơn phủ nhận cáo buộc; văn bản thỏa thuận quy định khoản chi trả và nêu rõ không phải sự thừa nhận vi phạm.[1] |
| 5. Số liệu có nguồn | **Hơn 200 ứng viên đủ tiêu chuẩn khác** ở Hoa Kỳ, từ 55 tuổi trở lên, bị cáo buộc không được tuyển vì tuổi vào đầu năm 2020, ngoài người đứng đơn (tr. 1).[1] **365.000 USD** là tổng khoản dàn xếp quy định trong văn bản, không phải tổng thu nhập ứng viên đã mất (mục 301.A).[1] |
| 6. Nguồn | [1] *EEOC v. iTutorGroup et al. — Consent Decree* · hồ sơ Tòa án Liên bang khu vực Đông New York, bản nộp ngày 09/08/2023 · [PDF trên CourtListener](https://storage.courtlistener.com/recap/gov.uscourts.nyed.479565/gov.uscourts.nyed.479565.24.1.pdf). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Hồ sơ ghi nội dung cáo buộc, việc bị đơn phủ nhận và số tiền dàn xếp.[1] **Nhận định của tôi:** Một quy tắc lọc chặn hồ sơ theo tuổi ở cửa vào có thể biến một tiêu chí không gắn với năng lực dạy thành quyết định từ chối hàng loạt. **Chưa có bằng chứng:** Hệ thống có dùng học máy hay không, bao nhiêu quyết định đã được người tuyển dụng xem lại và bao nhiêu ứng viên lẽ ra sẽ được tuyển. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi phần mềm tiếp nhận đơn áp dụng ngưỡng tuổi theo giới và trả kết quả loại hồ sơ, theo cơ chế EEOC cáo buộc.[1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên gia sư lớn tuổi không vận hành công cụ lọc; người phụ trách tuyển gia sư; các công ty bị kiện. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Cáo buộc mô tả kết quả sàng lọc thay đổi theo tuổi và quy tắc khác nhau giữa ứng viên nam và nữ; đây là căn cứ phân loại kiểu lỗi, không phải kết luận trách nhiệm pháp lý.[1] |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: safety system** — kiểm soát quy tắc sàng lọc không ngăn được tiêu chí tuổi dẫn đến từ chối tự động như EEOC mô tả. Đây là giả thuyết về điểm kiểm soát; hồ sơ không chỉ ra tầng triển khai hay chứng minh lỗi nằm ở một model.[1] |
| 5. Harm xảy ra là gì? | **Ứng viên:** bị chặn cơ hội được tuyển theo cáo buộc của EEOC; không suy ra tất cả chắc chắn sẽ nhận việc.[1] **Người tuyển dụng:** nguy cơ không nhìn thấy những ứng viên đủ tiêu chuẩn. **Doanh nghiệp:** vụ kiện và nghĩa vụ chi trả trong văn bản dàn xếp là hậu quả có tài liệu.[1] |
| 6. Harm lens | **Mất cơ hội việc làm (opportunity loss)** — tác hại chính đối với ứng viên. |
| 7. Severity | **Cao đối với cơ hội việc làm trong tình huống bị cáo buộc.** Hồ sơ mô tả ứng viên đủ tiêu chuẩn bị từ chối ở bước tuyển dụng vì tuổi (tr. 1); không dùng số tiền dàn xếp để suy ra mức hại cá nhân.[1] |
| 8. Scale | **Hơn 200 ứng viên đủ tiêu chuẩn khác** ngoài người đứng đơn, theo nhóm EEOC nêu trong cáo buộc; không coi đây là số người nhận tiền hay số đã được tòa xác nhận bị phân biệt đối xử.[1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Mức độ dựa trên cơ hội xin việc bị chặn và phạm vi dựa trên số người EEOC nêu ở tr. 1.[1] Không có tổng số hồ sơ chịu bộ lọc để tính tỷ lệ, hoặc số trường hợp theo từng kỳ để xác định tần suất. Các bị đơn phủ nhận cáo buộc; dàn xếp không phải thừa nhận vi phạm (tr. 2 và mục 101.E).[1] |
