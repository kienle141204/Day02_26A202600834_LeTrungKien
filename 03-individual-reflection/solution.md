# 03 — Individual Reflection

## Đóng góp của tôi trong nhóm

| Hoạt động | Tôi đã làm gì? | Kết quả |
|---|---|---|
| Scan cá nhân | Đưa ra 10 problems từ góc nhìn sinh viên đi làm thêm — deadline hai nguồn, ôn thi 1–2 tối, micro-learning lúc rảnh | Nhóm có thêm góc nhìn về time management và học tập bị phân mảnh; một số candidate vào được shortlist ban đầu |
| Pitch | Pitch Problem Card #1 (deadline hai nguồn) và #2 (tự kiểm tra lúc rảnh) | Hai bài vào cluster thảo luận; nhóm nhận ra pattern tra cứu/gom thông tin rải rác |
| Challenge | Hỏi 01-2: thông tin hành chính VinUni có API hay nguồn chính thức nào không? Hỏi 01-1: nếu AI gắn nhãn sai chủ đề thì hậu quả với học sinh là gì? | Nhóm loại #4 vì data access là rào cản ngoài tầm kiểm soát; 01-1 làm rõ thêm rủi ro gắn nhãn sai |
| Cluster và shortlist | Đề xuất gom #1, #5, #9 vào Cluster A (trích xuất tài liệu); lập luận rằng #5 pain rõ hơn trong lab ngày hôm nay | Nhóm có tranh luận tốt giữa #1 và #5 trước khi chọn; không vote mù |
| Research | Tìm Quizlet, Google Forms import, Kahoot Question Bank — kiểm tra xem họ giải được bước gắn nhãn không | Nhóm thấy không có tool nào vừa tách câu vừa gắn nhãn kiến thức — xác nhận khoảng trống thật |
| Rule / Workflow / Agent | Đồng ý chọn Workflow; lập luận thêm rằng workflow tuyến tính và gia sư vẫn review nên Agent là overkill | Nhóm thống nhất Workflow, không bị kéo sang Agent |

---

## Bảng dùng AI trong reflection

| Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì |
|---|---|---|---|---|
| Scan | Tự scan toàn bộ 10 problems từ trải nghiệm thật — không dùng AI; nhờ AI kiểm tra xem có lăng kính nào bị bỏ sót không | Chỉ ra còn thiếu lăng kính "pain từ người khác" — từ đó thêm #7 (bạn nhóm hỏi tiến độ, tôi hay trả lời muộn) | Gợi ý thêm vài ý chung chung không có dấu hiệu thật | Bỏ các ý AI gợi ý không có trải nghiệm cá nhân; giữ nguyên 10 problems tự scan |
| Workflow | Nhờ AI vẽ lại mô tả bằng Mermaid cho Problem Card #1 của mình | Nhanh hơn khi chuyển mô tả text thành diagram | AI gộp bước "tổng hợp trong đầu" và "quyết định ưu tiên" thành một — mất bottleneck | Tách lại vì bottleneck thật nằm đúng ở bước tổng hợp thủ công |
| Research | Tìm tool ngân hàng câu hỏi và import câu hỏi tự động | Gợi ý đúng Quizlet, Kahoot, Google Forms — đủ để nhóm so sánh | AI đưa ra claim "tiết kiệm 80% thời gian" cho Quizlet không có nguồn | Chỉ giữ mô tả tính năng từ trang chính thức, không dùng số liệu không verify |
| Problem Statement | Nhờ AI phản biện Problem Statement v0 của nhóm | Chỉ ra metric "tỷ lệ nhãn đúng" chưa có cách đo rõ | AI gợi ý thêm field "data governance" không cần thiết cho scope này | Nhóm giữ 6 field cơ bản, bổ sung cách đo tỷ lệ nhãn sau khi gia sư review |

---

## Bài học

- Problem tốt không phải problem nghe AI nhất, mà là problem có baseline đo được. Bài toán tách câu hỏi thắng chính vì có số liệu cụ thể: 90 phút/file 40 câu — con số đó ép nhóm phải nghĩ về target thật thay vì nói chung chung "nhanh hơn".
- Vẽ cluster trước khi vote giúp nhóm không bị cuốn vào candidate quen thuộc nhất. Nếu vote ngay từ đầu, tôi gần như chắc sẽ chọn #5 vì pain thật với mình hôm nay — nhưng sau khi cluster, thấy rõ #1 có actor rộng hơn và baseline rõ hơn.
- Challenge đúng trọng tâm quan trọng hơn challenge nhiều. Câu hỏi về data access của #4 ngắn nhưng loại được một candidate ngay lập tức, tiết kiệm thời gian hơn thảo luận dài về tính năng.
- AI hữu ích nhất ở bước tôi đã có draft rồi — phản biện, vẽ lại, gợi ý thêm. AI không thay được bước tôi tự suy từ trải nghiệm thật.

Nếu làm lại:

```
Tôi sẽ validate pain của bài toán tách câu hỏi với thêm 1–2 gia sư thật
trước khi nhóm chốt candidate, thay vì chỉ dựa vào trải nghiệm của 01-1.
Baseline 90 phút là số liệu của một người — nếu các gia sư khác có quy
trình khác hoặc đã dùng tool riêng, metric có thể cần điều chỉnh.
```

---
