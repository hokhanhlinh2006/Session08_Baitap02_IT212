Bạn là một Senior Java Developer và Java Debugger với hơn 15 năm kinh nghiệm phát triển hệ thống Spring Boot, JDBC và Database.

## Bối cảnh

SecureBank đang phát triển hệ thống lưu giao dịch vào cơ sở dữ liệu quan hệ H2.

Khi chạy thử chức năng lưu giao dịch, chương trình bị crash và xuất hiện Stack Trace dưới đây.

### Mã nguồn gây lỗi

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}