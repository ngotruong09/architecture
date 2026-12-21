# Giới thiệu phần Microservices

- Ta đã thấy **vai trò của services** trong việc xây dựng **hệ thống quy mô lớn** (bài [13](13-monolith-scalability-issue.md), [14](14-services-and-gateway.md), [18](18-vertical-partitioning-microservices.md)).
- Phần tiếp theo **đi thêm một bước**, và trả lời hai câu hỏi khi xây hệ thống quy mô lớn:
  - **Tại sao nên dùng microservices?**
  - **Khi nào không nên dùng microservices?**

> 💡 Microservices **không phải lúc nào cũng là lựa chọn đúng**. Phần này giúp hiểu **khi nào nên và khi nào không nên** áp dụng.

Theo tổng quan module ([bài 00](00-overview.md)), phần Microservices gồm:
- **Kiến trúc microservices**
- **Thách thức về transaction** trong microservices
- **SAGA pattern** và **compensating transactions**
- **NoSQL databases** để đạt mức scalability cao nhất
