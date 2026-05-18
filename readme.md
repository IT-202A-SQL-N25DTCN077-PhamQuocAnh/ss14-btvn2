# Nội dung phân tích và giải thích bài tập vận dụng cơ bản 2 - Session 14

## Giải thích ngắn gọn (1-2 dòng): Việc để một bệnh nhân lơ lửng không có giường như trên đang vi phạm tính chất nào trong 4 nguyên lý ACID?

### Việc để một bệnh nhân lơ lửng không có giường như trên đang vi phạm tính chất atomicity và cả consistency:

- Atomicity: Vì hệ thống bị đứt quãng làm cho bệnh nhân không có giường đồng thời phát sinh lỗi lúc này khi không dùng Transaction thì sẽ để bệnh nhân lơ lửng không có giường bệnh.
- Consistency: Vì khi thao tác xong thì bệnh nhân đang ở trạng thái không có giường bệnh chính vì thế nó khiến cho dữ liệu ban đầu với dữ liệu hiện tại không nhất quán gây lỗi vi phạm nguyên tắc.
