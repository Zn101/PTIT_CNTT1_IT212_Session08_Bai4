**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

# BÀI 4: Thực hành Viết Unit Test

### 1. Phác thảo các kịch bản kiểm thử biên (Edge Cases)

Để đảm bảo hệ thống SecureBank hoạt động ổn định trên môi trường UAT, bộ unit test cần phải "bẻ gãy" (break) logic của code bằng các trường hợp khắc nghiệt nhất:

**Đối với `TransactionParser`:**
1.  **Dữ liệu rỗng:** Input chuỗi JSON là `null`, `""`, hoặc chuỗi toàn khoảng trắng. (Kỳ vọng: Trả về danh sách rỗng, không sập).
2.  **Lỗi cấu trúc (Malformed JSON):** JSON thiếu dấu ngoặc nhọn `}`, sai cú pháp. (Kỳ vọng: Catch được ngoại lệ `JsonProcessingException`, ghi log và trả về danh sách rỗng).
3.  **Vi phạm logic nghiệp vụ:** Chuỗi JSON đúng cú pháp nhưng `amount < 0`, hoặc `status` chứa chuỗi rác như `"PENDING"`. (Kỳ vọng: Bỏ qua các object lỗi đó, chỉ parse các object hợp lệ còn lại).
4.  **Dữ liệu hợp lệ (Happy Path):** JSON chuẩn. (Kỳ vọng: Parse thành công 100% ra `List<TransactionDTO>`).

**Đối với `LedgerBalanceCalculator`:**
1.  **Danh sách tài khoản Null/Rỗng:** Input `List<Account>` là `null` hoặc `new ArrayList<>()`. (Kỳ vọng: Trả về `0.0`).
2.  **Phần tử Null trong danh sách:** Danh sách có chứa object `null`. (Kỳ vọng: Hàm không bị `NullPointerException` mà tự động bỏ qua).
3.  **Số dư âm:** Các account hợp lệ nhưng có `balance = -5000`. (Kỳ vọng: Bỏ qua không cộng vào tổng).
4.  **Lọc theo trạng thái (activeOnly):** Kiểm tra cờ `activeOnly = true` (Kỳ vọng: Chỉ cộng các tài khoản "ACTIVE", bỏ qua "INACTIVE"). Kiểm tra cờ `activeOnly = false` (Kỳ vọng: Cộng tất cả bất chấp trạng thái).
5.  **Sai chi nhánh (Branch Mismatch):** Tài khoản không thuộc chi nhánh đang cần tính. (Kỳ vọng: Bỏ qua).

---

### 2. Nội dung Prompt kiểm thử logic do bạn thiết kế

**Prompt:**
> **[Role & Context]** Hãy đóng vai trò là một Senior QA Engineer. Nhóm Dev vừa bàn giao 2 class `TransactionParser` (parse JSON giao dịch) và `LedgerBalanceCalculator` (tính tổng số dư tài khoản). Tôi cần đưa chúng lên môi trường UAT.
> **[Goal]** Nhiệm vụ của bạn là viết bộ Unit Test toàn diện bằng JUnit 5 và Mockito cho 2 class này.
> **[Constraints - Test Cases]**
> - **Cho TransactionParserTest:** Viết test case bao phủ: JSON rỗng/null, JSON sai định dạng (malformed), JSON có chứa giao dịch số tiền âm (amount < 0), và JSON hợp lệ (Happy Path).
> - **Cho LedgerBalanceCalculatorTest:** Viết test case bao phủ: Danh sách tài khoản null/rỗng, danh sách chứa tài khoản có số dư âm hoặc account bị null, và kiểm tra tính chính xác của cờ `activeOnly` (true/false) cũng như bộ lọc theo chi nhánh (branch).
> **[Constraints - Technical]**
> - Code phải chuẩn Clean Code, sử dụng `@Mock`, `@InjectMocks` của thư viện Mockito để giả lập các object/dependency.
> - Sử dụng cấu trúc *Arrange - Act - Assert* (Chuẩn bị - Thực thi - Xác minh).
> - Có comment giải thích chi tiết bằng tiếng Việt.
> **[Format]** Cung cấp mã nguồn Java hoàn chỉnh chứa cả 2 Test Class trong khối code Markdown.

---

### 3. Minh chứng chạy thực tế (Phản hồi từ AI)

Chào bạn, dưới đây là bộ Unit Test hoàn chỉnh sử dụng JUnit 5 và Mockito, bao phủ toàn bộ các trường hợp biên khắc nghiệt nhất dựa theo bản phác thảo của bạn.

#### Mã nguồn Java: Bộ Unit Test cho SecureBank

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.when;

/**
 * LỚP KIỂM THỬ 1: TransactionParserTest
 */
@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    // Giả lập ObjectMapper nếu class TransactionParser nhận nó qua constructor injection
    @Mock
    private ObjectMapper objectMapper;

    // Inject các mock vào parser
    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    @DisplayName("Nên trả về danh sách rỗng khi chuỗi JSON là null hoặc rỗng")
    void parseTransactions_NullOrEmptyJson_ReturnsEmptyList() {
        // Arrange
        String nullJson = null;
        String emptyJson = "   ";

        // Act
        List<TransactionDTO> resultFromNull = transactionParser.parseTransactions(nullJson);
        List<TransactionDTO> resultFromEmpty = transactionParser.parseTransactions(emptyJson);

        // Assert
        assertTrue(resultFromNull.isEmpty(), "JSON null phải trả về danh sách rỗng");
        assertTrue(resultFromEmpty.isEmpty(), "JSON rỗng phải trả về danh sách rỗng");
    }

    @Test
    @DisplayName("Nên trả về danh sách rỗng khi JSON sai định dạng cấu trúc (Malformed JSON)")
    void parseTransactions_MalformedJson_ReturnsEmptyList() {
        // Arrange (JSON thiếu ngoặc)
        String malformedJson = "[{\"id\":\"TX01\", \"amount\": 1000"; 
        // TransactionParser thực tế tự khởi tạo ObjectMapper nội bộ, ta test thẳng logic thật của nó
        TransactionParser realParser = new TransactionParser();

        // Act
        List<TransactionDTO> result = realParser.parseTransactions(malformedJson);

        // Assert
        assertTrue(result.isEmpty(), "JSON hỏng cấu trúc phải được catch lỗi và trả về list rỗng");
    }

    @Test
    @DisplayName("Nên bỏ qua các giao dịch lỗi (amount âm, sai status) và parse các giao dịch hợp lệ")
    void parseTransactions_MixedValidAndInvalidData_ReturnsOnlyValid() {
        // Arrange
        String mixedJson = """
            [
                {"id":"TX01", "amount": 5000, "status": "SUCCESS", "transactionDate": "2026-06-25T10:00:00"},
                {"id":"TX02", "amount": -100, "status": "SUCCESS", "transactionDate": "2026-06-25T10:05:00"}, 
                {"id":"TX03", "amount": 2000, "status": "PENDING", "transactionDate": "2026-06-25T10:10:00"}
            ]
            """;
        TransactionParser realParser = new TransactionParser();

        // Act
        List<TransactionDTO> result = realParser.parseTransactions(mixedJson);

        // Assert
        assertEquals(1, result.size(), "Chỉ parse được 1 giao dịch hợp lệ");
        assertEquals("TX01", result.get(0).id(), "Giao dịch hợp lệ phải là TX01");
        assertEquals(5000, result.get(0).amount());
    }
}


/**
 * LỚP KIỂM THỬ 2: LedgerBalanceCalculatorTest
 */
@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    @DisplayName("Nên trả về 0 khi danh sách tài khoản là null hoặc rỗng")
    void calculateTotalBalance_NullOrEmptyList_ReturnsZero() {
        // Arrange
        List<Account> nullList = null;
        List<Account> emptyList = new ArrayList<>();

        // Act
        double resultNull = calculator.calculateTotalBalance(nullList, "HN", true);
        double resultEmpty = calculator.calculateTotalBalance(emptyList, "HN", true);

        // Assert
        assertEquals(0.0, resultNull);
        assertEquals(0.0, resultEmpty);
    }

    @Test
    @DisplayName("Tính tổng chính xác, tự động bỏ qua phần tử null và bỏ qua số dư âm")
    void calculateTotalBalance_WithNullElementsAndNegativeBalances_SkipsInvalid() {
        // Arrange: Sử dụng Mockito để mock các đối tượng Account
        Account validAcc = org.mockito.Mockito.mock(Account.class);
        when(validAcc.getBranch()).thenReturn("HN");
        when(validAcc.getStatus()).thenReturn("ACTIVE");
        when(validAcc.getBalance()).thenReturn(5000.0);

        Account negativeAcc = org.mockito.Mockito.mock(Account.class);
        when(negativeAcc.getBranch()).thenReturn("HN");
        when(negativeAcc.getStatus()).thenReturn("ACTIVE");
        when(negativeAcc.getBalance()).thenReturn(-2000.0); // Số dư âm

        List<Account> accounts = List.of(validAcc, negativeAcc);
        
        // Tạo một list copy cho phép chứa null (List.of() của Java 9 không cho chứa null)
        List<Account> testList = new ArrayList<>(accounts);
        testList.add(null); 

        // Act
        double result = calculator.calculateTotalBalance(testList, "HN", true);

        // Assert
        assertEquals(5000.0, result, "Tổng phải là 5000, đã bỏ qua null và số dư âm");
    }

    @Test
    @DisplayName("Lọc đúng theo cờ activeOnly và kiểm tra đúng chi nhánh")
    void calculateTotalBalance_ActiveOnlyAndBranchFilter_CalculatesCorrectly() {
        // Arrange
        Account activeHN = org.mockito.Mockito.mock(Account.class);
        when(activeHN.getBranch()).thenReturn("HN");
        when(activeHN.getStatus()).thenReturn("ACTIVE");
        when(activeHN.getBalance()).thenReturn(1000.0);

        Account inactiveHN = org.mockito.Mockito.mock(Account.class);
        when(inactiveHN.getBranch()).thenReturn("HN");
        // Nếu cờ activeOnly = true, mock này sẽ được gọi đến getStatus()
        // Dùng leniency để tránh lỗi UnnecessaryStubbingException nếu activeOnly = false
        org.mockito.Mockito.lenient().when(inactiveHN.getStatus()).thenReturn("INACTIVE");
        when(inactiveHN.getBalance()).thenReturn(2000.0);

        Account activeHCM = org.mockito.Mockito.mock(Account.class);
        when(activeHCM.getBranch()).thenReturn("HCM");
        // Không stub số dư vì bị loại ngay vòng lọc chi nhánh

        List<Account> accounts = List.of(activeHN, inactiveHN, activeHCM);

        // Act & Assert 1: activeOnly = true -> Chỉ tính activeHN (1000)
        double resultActiveOnly = calculator.calculateTotalBalance(accounts, "HN", true);
        assertEquals(1000.0, resultActiveOnly);

        // Act & Assert 2: activeOnly = false -> Tính cả activeHN và inactiveHN (1000 + 2000)
        double resultAllStatus = calculator.calculateTotalBalance(accounts, "HN", false);
        assertEquals(3000.0, resultAllStatus);
    }
}