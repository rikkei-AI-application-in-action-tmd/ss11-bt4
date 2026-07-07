# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## Nội dung Mega-Prompt đã sử dụng

```markdown
Đóng vai trò là một Senior QA Automation Engineer và Java Developer.
Bạn đang cần kiểm thử phương thức `login(String username, String password)` thuộc class `UserAuthentication`. Do hệ thống chưa có sẵn Database, bạn phải tự sinh Mock Data và viết mã nguồn Unit Test để kiểm chứng.

Thực hiện đồng thời chuỗi tác vụ sau:

Nhiệm vụ 1: Sinh bộ dữ liệu giả lập (Mock Data).
Tạo một file JSON định dạng chuẩn mô tả một mảng chứa 5 đối tượng người dùng giả lập đại diện cho 5 kịch bản sau:
(1) Thông tin đúng (username và password hợp lệ).
(2) Sai mật khẩu.
(3) Tài khoản bị khóa (locked).
(4) Chứa mã độc SQL Injection ở trường username.
(5) Mật khẩu rỗng (empty password).
Trả về nội dung của file JSON này trong một khối code block JSON.

Nhiệm vụ 2: Sinh mã nguồn Unit Test (JUnit 5).
Viết một class `UserAuthenticationTest` sử dụng JUnit 5.
Hãy giả định logic của hàm `login()` sẽ ném ra ngoại lệ `IllegalArgumentException` nếu input rỗng, ném ra `SecurityException` nếu có SQL injection, ném `AccountLockedException` (tự định nghĩa) nếu bị khóa, trả về `false` nếu sai mật khẩu và trả về `true` nếu hợp lệ.
Viết 5 test cases riêng biệt bằng Java để đọc/sử dụng mock data đã sinh ở Nhiệm vụ 1 và kiểm tra hàm `login()`.
Sử dụng các Assertion của JUnit 5 (`assertTrue`, `assertFalse`, `assertThrows`) phù hợp cho từng trường hợp.
Trả về mã nguồn Java trong một khối code block Java.

Lưu ý: Chỉ in ra khối mã JSON và khối mã Java, không cần giải thích gì thêm.
```

## Mock Data (định dạng JSON)

```json
[
  {
    "scenario": "Valid credentials",
    "username": "user_valid",
    "password": "Password123!",
    "status": "active"
  },
  {
    "scenario": "Incorrect password",
    "username": "user_wrong_pass",
    "password": "WrongPassword456",
    "status": "active"
  },
  {
    "scenario": "Account locked",
    "username": "user_locked",
    "password": "Password123!",
    "status": "locked"
  },
  {
    "scenario": "SQL Injection attempt",
    "username": "admin' OR '1'='1",
    "password": "Password123!",
    "status": "active"
  },
  {
    "scenario": "Empty password",
    "username": "user_empty_pass",
    "password": "",
    "status": "active"
  }
]
```

## Mã nguồn JUnit 5 Test Case

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class AccountLockedException extends RuntimeException {
    public AccountLockedException(String message) {
        super(message);
    }
}

class UserAuthentication {
    public boolean login(String username, String password, String status) {
        if (username == null || username.isEmpty() || password == null || password.isEmpty()) {
            throw new IllegalArgumentException("Username or password cannot be empty");
        }
        if (username.contains("'") || username.contains("OR")) {
            throw new SecurityException("Potential SQL Injection detected");
        }
        if ("locked".equals(status)) {
            throw new AccountLockedException("Account is locked");
        }
        if ("user_valid".equals(username) && "Password123!".equals(password)) {
            return true;
        }
        return false;
    }
}

public class UserAuthenticationTest {

    private UserAuthentication auth;

    @BeforeEach
    void setUp() {
        auth = new UserAuthentication();
    }

    @Test
    void testLogin_ValidCredentials() {
        // Scenario 1: Thông tin đúng
        assertTrue(auth.login("user_valid", "Password123!", "active"));
    }

    @Test
    void testLogin_IncorrectPassword() {
        // Scenario 2: Sai mật khẩu
        assertFalse(auth.login("user_wrong_pass", "WrongPassword456", "active"));
    }

    @Test
    void testLogin_AccountLocked() {
        // Scenario 3: Tài khoản bị khóa
        assertThrows(AccountLockedException.class, () -> {
            auth.login("user_locked", "Password123!", "locked");
        });
    }

    @Test
    void testLogin_SqlInjectionAttempt() {
        // Scenario 4: Chứa mã độc SQL Injection
        assertThrows(SecurityException.class, () -> {
            auth.login("admin' OR '1'='1", "Password123!", "active");
        });
    }

    @Test
    void testLogin_EmptyPassword() {
        // Scenario 5: Mật khẩu rỗng
        assertThrows(IllegalArgumentException.class, () -> {
            auth.login("user_empty_pass", "", "active");
        });
    }
}
```
