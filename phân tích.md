Nhiệm vụ

Hãy đóng vai Java Debugger chuyên nghiệp.

Thực hiện theo đúng thứ tự sau:

Phân tích Stack Trace.
Giải thích ý nghĩa của từng dòng quan trọng.
Xác định Root Cause.
Giải thích tại sao chương trình bị lỗi.
Đề xuất cách sửa.
Viết lại toàn bộ class TransactionRepository.
Ràng buộc kỹ thuật
Java 17
JDBC
Không dùng ORM
Trước khi INSERT phải kiểm tra userId có tồn tại trong bảng Users hay không.
Viết phương thức

private boolean existsUser(Long userId)

để kiểm tra.

Nếu user không tồn tại

throw new UserNotFoundException("User not found: " + userId);

KHÔNG để Database ném Foreign Key Exception.

Sử dụng PreparedStatement.

Đóng tài nguyên đúng cách bằng try-with-resources.

Comment ngắn cho từng bước.

Đầu ra

Trình bày theo thứ tự:

Phân tích Stack Trace
Root Cause
Thuật toán sửa lỗi
UserNotFoundException.java
TransactionRepository.java đã sửa
Giải thích tại sao phiên bản mới an toàn hơn.

---

# II. Minh chứng phản hồi điển hình của AI

## 1. Phân tích Stack Trace


Phân tích Stack Trace

Exception:

JdbcSQLIntegrityConstraintViolationException

=> Cơ sở dữ liệu từ chối thao tác INSERT vì vi phạm ràng buộc toàn vẹn dữ liệu.

Thông báo:

Referential integrity constraint violation

=> Vi phạm khóa ngoại (Foreign Key).

Constraint:

TRANSACTIONS.USER_ID

tham chiếu

USERS.ID

Giá trị lỗi:

(99)

=> user_id = 99 không tồn tại trong bảng USERS.

Vị trí phát sinh

TransactionRepository.java:13

=> Lỗi xảy ra tại câu lệnh

ps.executeUpdate();

Main.java:10

=> Hàm saveTransaction() được gọi từ Main.


---

## 2. Root Cause


Nguyên nhân gốc rễ

TransactionRepository không kiểm tra sự tồn tại của userId trước khi thực hiện INSERT.

Do đó Database phải kiểm tra Foreign Key.

Khi userId không tồn tại trong bảng USERS, H2 Database ném ra JdbcSQLIntegrityConstraintViolationException và làm chương trình dừng.


---

## 3. Thuật toán sửa lỗi


Bước 1

Kiểm tra userId.

↓

Bước 2

SELECT COUNT(*)
FROM users
WHERE id = ?

↓

Nếu COUNT = 0

↓

throw UserNotFoundException

↓

Nếu tồn tại

↓

INSERT transaction

↓

Trả về thành công.


---

## 4. UserNotFoundException.java

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }
}
5. TransactionRepository.java đã sửa
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount)
            throws Exception {

        // Kiểm tra User tồn tại
        if (!existsUser(userId)) {
            throw new UserNotFoundException(
                    "User not found: " + userId);
        }

        String sql =
                "INSERT INTO transactions(id,user_id,amount) VALUES(?,?,?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean existsUser(Long userId)
            throws Exception {

        String sql =
                "SELECT COUNT(*) FROM users WHERE id=?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {

                if (rs.next()) {
                    return rs.getInt(1) > 0;
                }
            }
        }

        return false;
    }
}
6. Giải thích
Phiên bản mới an toàn hơn vì:

• Kiểm tra dữ liệu trước khi INSERT.
• Không phụ thuộc vào Database để phát hiện lỗi nghiệp vụ.
• Ném ngoại lệ UserNotFoundException rõ ràng, dễ xử lý ở tầng Service hoặc Controller.
• Sử dụng try-with-resources để tự động đóng PreparedStatement và ResultSet, tránh rò rỉ tài nguyên.
• Giảm nguy cơ sập hệ thống do DataIntegrityViolationException hoặc JdbcSQLIntegrityConstraintVio