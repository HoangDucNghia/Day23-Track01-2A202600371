# 02 - Bảng So Sánh Case Thành Công / Thất Bại

## Thông tin nhóm

| Trường | Nội dung |
|---|---|
| Nhóm | Cần bổ sung |
| Thành viên | Cần bổ sung |
| Case thành công | Morgan Stanley - AI @ Morgan Stanley Assistant |
| Case thất bại/cảnh báo | IBM Watson Health × MD Anderson Cancer Center |
| Mục tiêu bài làm | Rút bài học từ case Morgan Stanley để thiết kế dashboard đo adoption AI, tránh chỉ dựa vào vanity metrics như số lượt đăng nhập, số prompt hoặc tổng số người dùng. |

---

## Bảng so sánh case

| Trường | Case thành công | Case thất bại/cảnh báo |
|---|---|---|
| Case | Morgan Stanley - AI @ Morgan Stanley Assistant | IBM Watson Health × MD Anderson Cancer Center |
| AI được dùng trong quy trình nào? | Financial advisors dùng AI Assistant tra cứu tri thức nội bộ, chính sách, research để chuẩn bị tư vấn khách hàng. | Đọc hồ sơ bệnh án và đề xuất phác đồ điều trị ung thư cho bác sĩ. |
| Họ đo chỉ số gì? | 98% advisor teams adopt AI Assistant. Các cơ chế compliance controls, expert feedback. | Số paper ingest, số guideline đọc được, accuracy nội bộ/demo, số partnership với bệnh viện. |
| Chỉ số đó chứng minh được gì? | AI đã đi vào workflow thật ở quy mô lớn. Có sự chấp nhận của đội ngũ advisor và có khung quản trị rủi ro. | Năng lực technical (xử lý dữ liệu lớn), model chạy tốt trong lab/demo. |
| Chỉ số đó chưa chứng minh được gì? | ROI tài chính, chất lượng từng lời khuyên, mức độ hài lòng thực tế của khách hàng. | Hiệu quả lâm sàng thực tế, mức độ tin tưởng của bác sĩ, cải thiện thực sự kết quả bệnh nhân. |
| Thiếu chỉ số nào? | Time saved, answer accuracy per type, escalation rate, client satisfaction. | Doctor adoption rate, recommendation acceptance rate, patient outcome improvement, workflow interruption. |
| Bài học cho dashboard nhóm | Nối chuỗi: Usage -> Workflow Adoption -> Quality/Trust -> Value. Phải có trust metric trước khi scale. | Tránh Vanity Metrics (số lượng data/feature). Dashboard phải đo thứ tạo ra giá trị thật, không phải thứ nhìn impressive. |

---

## Phân tích case Morgan Stanley

### 1. Vì sao đây là case thành công?

Morgan Stanley không triển khai AI như một công cụ "wow" dùng thử cho vui, mà đưa AI Assistant vào công việc thật của financial advisors: tìm kiếm tri thức nội bộ, tra cứu tài liệu sản phẩm, chính sách, research và thông tin phục vụ tư vấn khách hàng.

Điểm mạnh của case này là AI nằm trong workflow có giá trị cao và rủi ro cao. Vì vậy, mức adoption lớn cho thấy công cụ đã có **task fit** và **workflow fit** rõ ràng, không chỉ là một thử nghiệm công nghệ.

### 2. Metric mạnh nhất

Metric nổi bật là **98% advisor teams adopt AI @ Morgan Stanley Assistant**.

Đây là chỉ số mạnh hơn login hoặc prompt count vì nó gắn với cấp độ team và workflow adoption. Nó cho thấy AI không chỉ có người dùng thử, mà đã được chấp nhận trong phần lớn đội ngũ advisor.

### 3. Metric này vẫn có điểm yếu gì?

Tỷ lệ adoption cao vẫn có thể trở thành vanity metric nếu dùng một mình. Nó chưa trả lời được các câu hỏi quan trọng:

- Advisor có tiết kiệm thời gian thật không?
- Output của AI có chính xác và đúng chính sách không?
- Advisor có tin tưởng và sử dụng output trong tư vấn khách hàng không?
- Khách hàng có hài lòng hơn, được phục vụ nhanh hơn, hoặc có retention cao hơn không?
- Lỗi sai của AI có được detect, review và escalate đúng cách không?

### 4. Metric cần thêm vào dashboard

| Layer | Metric đề xuất | Vì sao cần đo |
|---|---|---|
| Activation | % advisor teams enabled and onboarded | Đo mức sẵn sàng ban đầu của người dùng/team |
| Engagement | % advisor teams dùng Assistant hằng tuần trong workflow tư vấn | Đo việc sử dụng lặp lại, không chỉ onboarding |
| Workflow adoption | % client-prep tasks có sử dụng AI Assistant | Kiểm tra AI có nằm trong công việc thật không |
| Productivity | Avg. time saved per client-prep task | Đo giá trị về thời gian/năng suất |
| Quality | % AI answers passing expert review | Đo độ đúng và độ an toàn của output |
| Trust | Override/escalation rate khi AI không chắc | Đo niềm tin và khả năng xử lý khi AI sai |
| Value | Advisor satisfaction, client-response speed, retention/revenue signal | Nối adoption với kết quả kinh doanh |

---

## Phân tích case IBM Watson Health (Thất bại/Cảnh báo)

### 1. Vì sao đây là case thất bại?
IBM quá tập trung vào việc "phô diễn" năng lực công nghệ và khối lượng dữ liệu khổng lồ (papers, guidelines) mà quên mất quy trình làm việc thực tế của bác sĩ. AI được huấn luyện trên dữ liệu sạch/giả định, dẫn đến khi áp dụng thực tế bị bác sĩ từ chối vì không tin tưởng và làm chậm workflow.

### 2. Metric sai lầm (Vanity Metrics)
IBM dùng các chỉ số như: số lượng tài liệu đã đọc, số lượng đối tác, độ chính xác trong lab. Những con số này nhìn rất "đẹp" trên báo cáo nhưng không chứng minh được giá trị lâm sàng hay sự chấp nhận của bác sĩ.

### 3. Bài học rút ra
- **Workflow Fit > Technical Capability**: AI thông minh đến đâu cũng vô dụng nếu nó phá hỏng workflow của chuyên gia.
- **Trust is a Metric**: Phải đo được tỷ lệ chấp nhận gợi ý (acceptance rate) để biết AI có thực sự hữu ích.
- **Real-world Evidence**: Chỉ số lab không đại diện cho giá trị thực tế.

---

## So sánh Dashboard: Morgan Stanley vs IBM Watson

| Thành phần | Morgan Stanley (Actionable) | IBM Watson (Vanity) |
|---|---|---|
| Tập trung vào | Adoption theo Team & Trust | Volume & Technical Capability |
| Cách đo chất lượng | Expert feedback & Compliance | Internal test accuracy |
| Kết quả | 98% teams sử dụng thật | Dừng dự án sau khi tốn hàng chục triệu USD |

---

## Bài học nhóm sẽ áp dụng ngay

1. Không dùng adoption một mình để kết luận AI thành công.
2. Dashboard phải có cả product-level metrics và workflow-level metrics.
3. Mỗi metric cần có baseline, target, data source và owner.
4. Ít nhất một metric phải đo quality, trust hoặc outcome, không chỉ đo usage.
5. Nếu sản phẩm AI nằm trong workflow có rủi ro cao, phải có human review, escalation path và compliance/control metric trước khi scale.

---

## Kết luận ngắn để trình bày

Sự khác biệt giữa Morgan Stanley và IBM Watson nằm ở việc đo lường **giá trị thực tế (Outcome)** thay vì **năng lực kỹ thuật (Activity)**. Morgan Stanley thành công nhờ đo mức độ chấp nhận của Team và xây dựng hệ thống tin cậy (Trust Architecture). IBM thất bại vì lạc vào "bẫy" chỉ số ảo (Vanity Metrics) và bỏ qua sự phức tạp của workflow thực tế.

**Bài học cốt lõi:** Dashboard phải trả lời được câu hỏi: *"Chỉ số này chứng minh được outcome gì?"* chứ không phải *"Nó nhìn có ấn tượng không?"*.