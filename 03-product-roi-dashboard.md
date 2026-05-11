# 03 — Worksheet Product ROI Dashboard


---

## 0. Thông tin nhóm

| Trường | Trả lời |
|---|---|
| Nhóm | |
| Thành viên + phần phụ trách | |
| Product chọn phân tích | |
| Người dùng chính | |
| Link repo / file nộp cuối | |

---

## 1. Case Comparison

Tóm tắt bài học từ case study để dùng cho dashboard.

| Trường | Case thành công | Case thất bại/cảnh báo |
|---|---|---|
| Case | Morgan Stanley - AI @ Morgan Stanley Assistant | IBM Watson Health × MD Anderson Cancer Center |
| AI được dùng trong quy trình nào? | Financial advisors dùng AI Assistant tra cứu tri thức nội bộ, chính sách, research để chuẩn bị tư vấn khách hàng. | Đọc hồ sơ bệnh án và đề xuất phác đồ điều trị ung thư cho bác sĩ. |
| Họ đo chỉ số gì? | 98% advisor teams adopt AI Assistant. Các cơ chế compliance controls, expert feedback. | Số paper ingest, số guideline đọc được, accuracy nội bộ/demo, số partnership với bệnh viện. |
| Chỉ số đó chứng minh được gì? | AI đã đi vào workflow thật ở quy mô lớn. Có sự chấp nhận của đội ngũ advisor và có khung quản trị rủi ro. | Năng lực technical (xử lý dữ liệu lớn), model chạy tốt trong lab/demo. |
| Chỉ số đó chưa chứng minh được gì? | ROI tài chính, chất lượng từng lời khuyên, mức độ hài lòng thực tế của khách hàng. | Hiệu quả lâm sàng thực tế, mức độ tin tưởng của bác sĩ, cải thiện thực sự kết quả bệnh nhân. |
| Thiếu chỉ số nào? | Time saved, answer accuracy per type, escalation rate, client satisfaction. | Doctor adoption rate, recommendation acceptance rate, patient outcome improvement, workflow interruption. |
| Bài học cho dashboard nhóm | Nối chuỗi: Usage -> Workflow Adoption -> Quality/Trust -> Value. Phải có trust metric trước khi scale. | Tránh Vanity Metrics (số lượng data/feature). Dashboard phải đo thứ tạo ra giá trị thật, không phải thứ nhìn impressive. |

**Bài học nhóm sẽ áp dụng vào dashboard:**
1. Không dùng adoption một mình để kết luận AI thành công.
2. Dashboard phải có cả product-level metrics và workflow-level metrics.
3. Mỗi metric cần có baseline, target, data source và owner.
4. Ít nhất một metric phải đo quality, trust hoặc outcome, không chỉ đo usage.
5. Nếu sản phẩm AI nằm trong workflow có rủi ro cao, phải có human review, escalation path và compliance/control metric trước khi scale.

```markdown
...
```

---

## 2. Part A — Adoption Context

| Trường       | Trả lời             |
| ------------ | ------------------- |
| Product      | Hệ thống tuyển sinh thông minh cho trường đại học mới mở              |
| Người dùng chính        | Học sinh       |
| Bối cảnh sử dụng       | Trong mùa tuyển sinh thì số lượng học sinh tìm hiểu về trường rất nhiều nhưng phòng tuyển sinh của trường mới mở không có đủ resource để phản hồi tất cả các câu hỏi của học sinh. Vậy nên sử dụng hệ thống tuyển sinh thông minh để có thể trả lời nhanh chóng các câu hỏi của học sinh 24/7 |
| Mục tiêu kinh doanh / học tập / vận hành | Tăng số lượng hồ sơ đăng ký tuyển sinh, giảm tải cho đội ngũ tư vấn tuyển sinh, phản hồi học sinh nhanh hơn và tăng tỷ lệ học sinh hoàn thành quy trình đăng ký.           |
| Rào cản ADKAR chính     | Trust / Ability — học sinh lo AI trả lời sai hoặc không rõ ràng; nhân viên tuyển sinh chưa tin tưởng hoàn toàn vào AI.          |


### 2-4 workflow chính

| # | Workflow                     | AI làm gì?                                                | Con người kiểm tra ở đâu?         | Khi AI sai thì xử lý thế nào?                                  |
| - | -------- | ------------------- | ------------------ | -------------- |
| 1 | Trả lời FAQ tuyển sinh       | Trả lời tự động về học phí, ngành học, học bổng, deadline | Nhân viên tuyển sinh review các câu trả lời flagged | Escalate sang nhân viên thật và log lỗi để retrain             |
| 2 | Tư vấn chọn ngành            | Gợi ý ngành học phù hợp theo sở thích và điểm số          | Nhân viên tư vấn kiểm tra recommendation mẫu        | Hiển thị disclaimer + cho phép học sinh yêu cầu tư vấn viên    |
| 3 | Hỗ trợ điền hồ sơ            | Hướng dẫn học sinh upload giấy tờ và điền form            | Nhân viên kiểm tra hồ sơ trước submit cuối          | AI cảnh báo lỗi + chuyển sang human support                    |
| 4 | Follow-up học sinh tiềm năng | Gửi reminder/email nhắc hoàn thành hồ sơ                  | Marketing/tuyển sinh kiểm tra campaign              | Nếu spam hoặc sai đối tượng thì dừng automation và review rule |


### 3 tactic tăng adoption

| Tactic         | Nhắm vào rào cản nào? | Áp dụng cho workflow nào? | Người phụ trách |
| ---------------------- | --------------------- | ------------------------- | --------------- |
| Demo chatbot trên landing page tuyển sinh      | Awareness      | Workflow 1   | Team Marketing  |
| Human fallback rõ ràng (“Nói chuyện với tư vấn viên”) | Trust      | Workflow 1, 2, 3    | Team Tuyển sinh |
| Training nội bộ cho staff về cách review AI     | Ability     | Workflow 2, 3, 4     | Product Owner   |


---

## 3. Part B — ROI Dashboard

### B.1 Metric toàn product

| Layer      | Metric      | Baseline | Target | Data source       | Owner     | Red-team risk         | Fix          |
| ------- | ---------- | -------: | -----: | ------- | -------- | ------- | -------- |
| Activation      | % học sinh bắt đầu chat với AI sau khi vào landing page |   15% |  40% | Chat logs + web analytics | Product Team    | Click nhầm vẫn tính activation | Chỉ tính session > 3 messages   |
| Engagement / Retention  | % học sinh quay lại dùng AI trong 7 ngày       |   10% |  35% | Chat logs       | Product Team    | Spam traffic làm tăng số liệu  | Filter bot/spam session     |
| Trust / Quality / Value | % câu trả lời được human review là đúng      |   70% |  95% | QA review dashboard     | QA + Tuyển sinh | Reviewer bias      | Random audit chéo giữa reviewer |


### B.2 Metric theo workflow

Sao chép block dưới cho mỗi workflow đã chọn. Mỗi workflow cần ít nhất 4 layer, ưu tiên Productivity + Quality + Trust hoặc Value.

#### Workflow 1 — Trả lời FAQ tuyển sinh

| Layer    | Metric    |  Baseline |   Target | Data source   | Owner    | Red-team risk     | Fix     |
| ------------ | -------- | --------: | -------: | ------- | ------- | ------- | ----------- |
| Activation   | % user dùng FAQ chatbot    |   20% |    50% | Chat logs   | Product Team | User thử 1 lần rồi bỏ    | Combine với retention   |
| Engagement   | Avg. số câu hỏi / session    |     2 |    6 | Chat logs   | Product Team | Spam prompts      | Remove abnormal sessions   |
| Productivity | Avg. response time     | 10 phút (human) | <10 giây | System logs   | Engineering  | Latency thấp nhưng answer sai | Kết hợp quality metric    |
| Quality    | % câu trả lời đúng theo policy  |   75% |   95% | QA review   | QA Team    | Reviewer inconsistency    | Guideline review chuẩn   |
| Trust      | % user tiếp tục hỏi sau câu đầu |   40% |   80% | Chat logs   | Product Team | User tò mò chứ không tin    | Kết hợp satisfaction survey |
| Value     | % giảm workload cho staff     |   0% |   50% | Ticket volume | Tuyển sinh   | Staff bypass AI    | Theo dõi escalation path   |


#### Workflow 2 — Tư vấn chọn ngành

| Layer     | Metric       | Baseline | Target | Data source    | Owner      | Red-team risk   | Fix    |
| ------------ | --------- | -------: | -----: | ----- | ------ | ----------- | ----------- |
| Activation   | % học sinh thử feature tư vấn ngành    |       5% |    30% | Feature logs     | Product Team | User click thử cho vui           | Chỉ tính completed flow      |
| Engagement   | Avg. completion rate questionnaire     |      30% |    80% | Form logs        | Product Team | User random answers              | Add validation questions     |
| Productivity | Thời gian tư vấn trung bình            |  30 phút | 5 phút | CRM logs         | Tuyển sinh   | Faster nhưng low quality         | Check recommendation quality |
| Quality      | % recommendation được advisor approve  |      60% |    90% | Human review     | Advisor Team | Advisor bias                     | Double-review sample         |
| Trust        | % học sinh accept recommendation       |      25% |    70% | Follow-up survey | Product Team | Accept không đồng nghĩa hài lòng | Add satisfaction survey      |
| Value        | % học sinh apply đúng ngành được gợi ý |      10% |    40% | Admission CRM    | Tuyển sinh   | Correlation ≠ causation          | Interview sample users       |





---

## 4. Part C — Dashboard Mock

Vẽ 4-6 ô. Ô đầu tiên là tình trạng toàn product, các ô sau là tín hiệu theo workflow hoặc quyết định.

```text
┌──────────────────────────────┐ ┌──────────────────────────────┐
│ PRODUCT HEALTH               │ │ WORKFLOW 1                   │
│ Metric: Weekly Retention     │ │ Metric: FAQ Accuracy         │
│ Current: 28% Target: 35%     │ │ Current: 92% Target: 95%     │
│ Status: Amber                │ │ Status: Amber                │
│ Action if red: improve UX    │ │ Action if red: retrain FAQ   │
└──────────────────────────────┘ └──────────────────────────────┘

┌──────────────────────────────┐ ┌──────────────────────────────┐
│ WORKFLOW 2                   │ │ QUALITY / TRUST              │
│ Metric: Advisor Approval     │ │ Metric: Escalation Rate      │
│ Current: 88% Target: 90%     │ │ Current: 25% Target: <15%    │
│ Status: Amber                │ │ Status: Red                  │
│ Action if red: review model  │ │ Action if red: human review  │
└──────────────────────────────┘ └──────────────────────────────┘

┌──────────────────────────────┐ ┌──────────────────────────────┐
│ VALUE                        │ │ DECISION                     │
│ Metric: Completed Apps       │ │ Continue / Pivot / Kill      │
│ Current: +18% Target: +30%   │ │ Continue                     │
│ Status: Amber                │ │ Metric mạnh nhất: retention  │
│ Action if red: optimize flow │ │ Before scale: improve trust  │
└──────────────────────────────┘ └──────────────────────────────┘
```

---

## 5. Part D — Decision Memo

```markdown
# Decision Memo — Hệ thống tuyển sinh thông minh

1. Nhóm khuyến nghị: Continue.

2. Metric mạnh nhất để bảo vệ quyết định là:
   % học sinh hoàn thành hồ sơ sau khi dùng AI hỗ trợ.

3. Metric hoặc giả định nhóm đã sửa sau red-team là:
   V1: Đo số lượng prompt/chat.
   V2: Đo % workflow thật sự dùng AI và completed applications.
   
   Vì sao sửa này tốt hơn:
   Vì prompt count chỉ là vanity metric, còn completed applications chứng minh outcome thực cho trường.

4. Trước khi scale, nhóm phải:
   1. Tăng độ chính xác FAQ lên >95%.
   2. Xây escalation path rõ ràng cho human support.
   3. Audit định kỳ recommendation của AI để tránh tư vấn sai ngành.
```

---
