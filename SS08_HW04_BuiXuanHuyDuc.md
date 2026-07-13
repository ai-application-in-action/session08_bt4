1. Phác thảo các kịch bản kiểm thử biên cần thiết cho cả 2 class

Đối với TransactionParser:
* Test case 1 (JSON rỗng/blank): Kiểm thử với chuỗi JSON rỗng `""` hoặc chỉ có dấu cách. Kỳ vọng kết quả trả về một danh sách rỗng (size = 0) và không gây crash hệ thống.
* Test case 2 (JSON lỗi định dạng cấu trúc): Kiểm thử với chuỗi JSON thiếu dấu đóng/mở ngoặc hoặc sai cú pháp JSON. Kỳ vọng trả về danh sách rỗng và log lỗi nghiêm trọng.
* Test case 3 (JSON chứa số tiền âm hoặc bằng 0): Kiểm thử mảng JSON có một dòng giao dịch mang số tiền hợp lệ và một dòng mang số tiền `-100` hoặc `0`. Kỳ vọng chỉ parse thành công dòng hợp lệ, dòng lỗi bị bỏ qua.
* Test case 4 (JSON đúng định dạng): Kiểm thử chuỗi JSON chứa đầy đủ thông tin chuẩn hóa. Kỳ vọng danh sách trả về ánh xạ chính xác các trường sang `TransactionDTO` record.

Đối với LedgerBalanceCalculator:
* Test case 5 (Danh sách Account null): Truyền tham số `accountList` là `null`. Kỳ vọng hàm trả về sớm giá trị `0.0` và ghi log cảnh báo (Guard Clause).
* Test case 6 (Danh sách Account rỗng): Truyền vào một `ArrayList` rỗng. Kỳ vọng hàm trả về ngay giá trị `0.0`.
* Test case 7 (Danh sách chứa tài khoản null hoặc số dư âm): Một danh sách gồm các tài khoản hợp lệ đan xen tài khoản bị `null` hoặc tài khoản có số dư `<= 0`. Kỳ vọng hàm tự động bỏ qua các phần tử lỗi và chỉ cộng dồn số dư dương.
* Test case 8 (Kiểm thử bộ lọc trạng thái activeOnly): Truyền danh sách có cả tài khoản `ACTIVE` và `INACTIVE` với tham số `filterActiveOnly = true`. Kỳ vọng hệ thống chỉ tính tổng số dư của các tài khoản có trạng thái `ACTIVE`.

---

2. Nội dung Prompt kiểm thử logic do bạn thiết kế

```text
Role: Senior QA Engineer expert in Java testing frameworks.
Task: Write comprehensive, clean JUnit 5 unit tests using Mockito for two classes: `TransactionParser` and `LedgerBalanceCalculator`.

Testing Requirements:
1. For `TransactionParserTest`: Test edge cases including an empty/blank JSON string, a malformed JSON structure, a JSON array containing zero/negative amounts, and a fully valid JSON array. Verify that row-level failures are skipped and logged properly without breaking the execution.
2. For `LedgerBalanceCalculatorTest`: Test edge cases including a null account list, an empty account list, a list containing null accounts or accounts with negative balances, and correct filtering when `filterActiveOnly` is set to true.
3. Code Constraints: Use standard JUnit 5 annotations (`@Test`, `@BeforeEach`) and Mockito framework utilities (`@Mock`, `@InjectMocks`, `MockitoAnnotations.openMocks`). Write clear method names and include detailed Vietnamese comments for each test case explaining the scenario.
Minh chứng chạy thực tế (Mã nguồn JUnit 5 test class hoàn chỉnh do AI sinh ra)

Java
package com.securebank.test;

import com.securebank.parser.TransactionParser;
import com.securebank.parser.TransactionDTO;
import com.securebank.calculator.LedgerBalanceCalculator;
import com.securebank.calculator.Account;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.MockitoAnnotations;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

public class BankSystemUnitTest {

    @InjectMocks
    private TransactionParser transactionParser;

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @BeforeEach
    public void setUp() {
        // Khởi tạo các đối tượng Mockito annotations
        MockitoAnnotations.openMocks(this);
    }

    // ==========================================
    // KIỂM THỬ CLASS TRANSACTIONPARSER
    // ==========================================

    @Test
    public void testParseTransactions_JsonEmpty_ShouldReturnEmptyList() {
        // Kịch bản 1: Chuỗi JSON đầu vào bị trống rỗng
        String rawJson = "   ";
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);
        
        assertNotNull(result, "Kết quả trả về không được phép null");
        assertEquals(0, result.size(), "Chuỗi trống phải trả về danh sách size bằng 0");
    }

    @Test
    public void testParseTransactions_JsonMalformed_ShouldReturnEmptyList() {
        // Kịch bản 2: Chuỗi JSON bị lỗi cú pháp cấu trúc (thiếu dấu đóng ngoặc)
        String rawJson = "[{\"id\":\"T1\", \"amount\":500, \"status\":\"SUCCESS\"";
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);
        
        assertEquals(0, result.size(), "JSON vỡ cấu trúc phải kích hoạt try-catch tổng và trả về list rỗng");
    }

    @Test
    public void testParseTransactions_JsonContainsNegativeAmount_ShouldSkipCorruptedRow() {
        // Kịch bản 3: Gồm 1 dòng đúng và 1 dòng lỗi biên (số tiền bị âm)
        String rawJson = "["
                + "{\"id\":\"TX01\",\"amount\":\"250.50\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-13T10:00:00\"},"
                + "{\"id\":\"TX02\",\"amount\":\"-100.00\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-13T11:00:00\"}"
                + "]";
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);
        
        assertEquals(1, result.size(), "Phải bỏ qua dòng giao dịch âm và chỉ giữ lại 1 dòng hợp lệ");
        assertEquals("TX01", result.get(0).id());
        assertEquals(new BigDecimal("250.50"), result.get(0).amount());
    }

    @Test
    public void testParseTransactions_ValidJson_ShouldParseSuccessfully() {
        // Kịch bản 4: Dữ liệu JSON hoàn toàn chuẩn hóa
        String rawJson = "[{\"id\":\"TX001\",\"amount\":\"1500.00\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-13T09:30:00\"}]";
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);
        
        assertEquals(1, result.size());
        assertEquals("TX001", result.get(0).id());
        assertEquals("SUCCESS", result.get(0).status());
    }

    // ==========================================
    // KIỂM THỬ CLASS LEDGERBALANCECALCULATOR
    // ==========================================

    @Test
    public void testCalculateBalance_NullList_ShouldReturnZero() {
        // Kịch bản 5: Danh sách tài khoản đầu vào bị null hoàn toàn
        double balance = ledgerBalanceCalculator.calculateTotalBranchBalance(null, "HANOI", true);
        assertEquals(0.0, balance, 0.001, "Danh sách null phải kích hoạt Guard Clause trả về số dư bằng 0");
    }

    @Test
    public void testCalculateBalance_EmptyList_ShouldReturnZero() {
        // Kịch bản 6: Danh sách tài khoản trống rỗng
        List<Account> emptyList = new ArrayList<>();
        double balance = ledgerBalanceCalculator.calculateTotalBranchBalance(emptyList, "HANOI", true);
        assertEquals(0.0, balance, 0.001);
    }

    @Test
    public void testCalculateBalance_ContainsNullOrNegativeBalances_ShouldIgnoreThem() {
        // Kịch bản 7: Danh sách chứa tài khoản bị null, số dư âm hoặc bằng 0
        Account accValid = new Account("HANOI", "ACTIVE", 500.0);
        Account accNegative = new Account("HANOI", "ACTIVE", -200.0);
        Account accZero = new Account("HANOI", "ACTIVE", 0.0);
        
        List<Account> mixedList = Arrays.asList(accValid, null, accNegative, accZero);
        
        double balance = ledgerBalanceCalculator.calculateTotalBranchBalance(mixedList, "HANOI", false);
        assertEquals(500.0, balance, 0.001, "Hàm chỉ được phép cộng dồn các tài khoản có số dư lớn hơn 0");
    }

    @Test
    public void testCalculateBalance_FilterActiveOnlyTrue_ShouldFilterCorrectly() {
        // Kịch bản 8: Kiểm tra cờ lọc trạng thái hoạt động (activeOnly = true)
        Account activeAcc = new Account("HCM", "ACTIVE", 1000.0);
        Account inactiveAcc = new Account("HCM", "INACTIVE", 2500.0);
        List<Account> accounts = Arrays.asList(activeAcc, inactiveAcc);
        
        double balance = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, "HCM", true);
        assertEquals(1000.0, balance, 0.001, "Khi chọn activeOnly = true, số dư của tài khoản INACTIVE phải bị loại bỏ");
    }
}