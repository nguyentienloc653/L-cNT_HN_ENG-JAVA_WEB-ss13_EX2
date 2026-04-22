# Phần 1 - Phân tích

## 1. Tại sao Hibernate bắt buộc phải có @Id?

Hibernate bắt buộc mỗi Entity phải có một thuộc tính được đánh dấu @Id vì:

- Đây là khóa chính (Primary Key) để định danh duy nhất mỗi bản ghi trong database
- Giúp Hibernate phân biệt các object khác nhau
- Dùng để thực hiện các thao tác update, delete chính xác
- Quản lý trạng thái object trong Session

Nếu không có @Id, Hibernate sẽ không biết đâu là khóa chính → gây lỗi:

No identifier specified for entity

---

## 2. Cách cấu hình để tên bảng khác với tên Class

Sử dụng annotation @Table:

@Entity
@Table(name = "medicines")
public class Medicine {
}

- @Entity: đánh dấu class là entity
- @Table(name = "medicines"): đặt tên bảng trong DB

→ Class: Medicine  
→ Table: medicines