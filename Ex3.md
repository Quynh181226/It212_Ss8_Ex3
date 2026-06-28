# BÀI 3: THỰC HÀNH REFACTOR CLEAN CODE

---

## Phần 1: Phân tích các điểm vi phạm Clean Code của đoạn mã nguồn gốc

Mã nguồn ban đầu của class `LedgerBalanceCalculator` mắc phải nhiều lỗi thiết kế (Code Smells) nghiêm trọng, làm giảm đáng kể khả năng bảo trì và mở rộng:

1. **Cấu trúc "Kim tự tháp" (Arrow Anti-pattern):** Có quá nhiều câu lệnh `if` lồng nhau (lên tới 6 tầng lồng nhau). Điều này làm code cực kỳ rối mắt, khó đọc và khó theo dõi luồng logic.
2. **Đặt tên biến vô nghĩa, viết tắt:** Các tên biến như `calc`, `list`, `a`, `total` quá chung chung, không thể hiện rõ bản chất nghiệp vụ tài chính (ví dụ: `list` nên là `accounts`, `a` nên là `account`, `calc` nên là `calculateTotalBalance`).
3. **Mã nguồn bị lặp lại (Code Duplication):** Đoạn logic cộng dồn số dư `total += a.getBalance();` và kiểm tra điều kiện `a.getBalance() > 0` bị lặp lại ở cả hai nhánh `if (activeOnly)` và `else`.
4. **Thiếu cơ chế Giám sát (Ghi log):** Hệ thống tính toán tài chính nhưng hoàn toàn không ghi nhận log về số lượng tài khoản được xử lý hay kết quả đầu ra, gây khó khăn cho việc kiểm toán (Auditing) và gỡ lỗi (Debugging).
5. **Tiềm ẩn lỗi NullPointerException:** Lệnh `a.getBranch().equals(branch)` và `a.getStatus().equals("ACTIVE")` có thể gây crash hệ thống nếu `getBranch()` hoặc `getStatus()` trả về giá trị `null` (Nên đảo hằng số hoặc biến chắc chắn khác null lên trước).

---

## Phần 2: Chi tiết nội dung Chuỗi Prompt Cải tiến (Refinement Chain)

### Vòng 1: Tối ưu tính ổn định và cấu trúc (Robustness & Clean Code)
> **Prompt Vòng 1:**
> Bạn hãy đóng vai trò là một chuyên gia Refactor Code. Hãy tối ưu lại phương thức `calc` trong đoạn code Java dưới đây bằng cách áp dụng kỹ thuật **Guard Clauses (Return Early)** để loại bỏ hoàn toàn các tầng `if-else` lồng nhau sâu.
> Đồng thời, hãy đổi tên class, tên phương thức và tên các biến viết tắt thành tên tiếng Anh rõ nghĩa, tuân thủ quy ước Clean Code của ngành tài chính ngân hàng. Thay thế kiểu dữ liệu số thực `double` bằng một kiểu dữ liệu chính xác hơn để tránh sai số khi tính toán tiền tệ.
> *(Đính kèm mã nguồn gốc)*

### Vòng 2: Nâng cao khả năng bảo trì và cấu trúc OOP (Maintainability & OOP)
> **Prompt Vòng 2:**
> Dựa trên mã nguồn đã sạch ở Vòng 1, hãy tiếp tục tối ưu hóa thuật toán bằng cách sử dụng **Java 17 Stream API** để mã nguồn ngắn gọn, mang phong cách khai báo (declarative) và dễ đọc hơn.
> Giả định class này sẽ chạy trong môi trường Spring Boot Eco-system, hãy bổ sung annotation thích hợp như `@Transactional(readOnly = true)` ở cấp độ class hoặc method và giải thích lý do tại sao nó cần thiết cho một dịch vụ tính toán số dư.

### Vòng 3: Tích hợp Giám sát và Hoàn thiện (Logging & Context Tuning)
> **Prompt Vòng 3:**
> Đây là bước hoàn thiện cuối cùng để mã nguồn sẵn sàng đưa lên môi trường Production. Hãy sử dụng thư viện **Lombok** để tích hợp annotation `@Slf4j` vào class.
> Thực hiện ghi log ở cấp độ `log.info` để ghi nhận các thông tin quan trọng bao gồm: tổng số lượng tài khoản nhận vào, số lượng tài khoản thực tế được đưa vào tính toán sau khi lọc theo chi nhánh, và tổng số dư tài chính cuối cùng tính được. Đảm bảo mã nguồn hoàn chỉnh, không lỗi cú pháp.

---

## Phần 3: Minh chứng chạy thực tế (Text Log Phản hồi ở lượt chat cuối cùng)

```text
[User]: (Nội dung Prompt Vòng 3)

[AI]: 

Dưới đây là mã nguồn hoàn chỉnh của class `LedgerBalanceCalculator` sau khi đã trải qua 3 vòng refactor nghiêm ngặt, đạt chuẩn Production-ready trong các dự án Enterprise Spring Boot sử dụng Java 17.

### Mã nguồn Java đã tối ưu hoàn chỉnh: `LedgerBalanceCalculator.java`

```java
package com.securebank.ledger.service;

import com.securebank.ledger.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    /**
     * Tính tổng số dư tài khoản của một chi nhánh ngân hàng cụ thể.
     * Áp dụng Java 17 Stream API, tối ưu hóa hiệu năng và độ chính xác tài chính.
     *
     * @param accounts       Danh sách tài khoản đầu vào từ hệ thống Ledger
     * @param targetBranch   Mã chi nhánh cần lọc và tính toán số dư
     * @param isActiveOnly   Cờ thiết lập: nếu true chỉ tính các tài khoản có trạng thái ACTIVE
     * @return Tổng số dư tài khoản dưới dạng BigDecimal (Tránh sai số dấu phẩy động)
     */
    @Transactional(readOnly = true)
    public BigDecimal calculateTotalBranchBalance(final List<Account> accounts, 
                                                   final String targetBranch, 
                                                   final boolean isActiveOnly) {
        
        // Vòng 1 & 3: Guard Clause kiểm tra dữ liệu đầu vào và log cảnh báo
        if (accounts == null || accounts.isEmpty()) {
            log.info("Danh sách tài khoản đầu vào rỗng hoặc null. Trả về số dư bằng 0.");
            return BigDecimal.ZERO;
        }

        if (targetBranch == null || targetBranch.isBlank()) {
            log.warn("Mã chi nhánh mục tiêu không hợp lệ (null hoặc trống).");
            return BigDecimal.ZERO;
        }

        log.info("Bắt đầu tính tổng số dư chi nhánh [{}]. Tổng số tài khoản tiếp nhận: {} bản ghi.", 
                targetBranch, accounts.size());

        // Vòng 2: Sử dụng Java 17 Stream API thay thế hoàn toàn các vòng lặp if-else lồng nhau
        List<Account> filteredAccounts = accounts.stream()
                .filter(Objects::nonNull) // Loại bỏ phần tử null trong list
                .filter(account -> targetBranch.equals(account.getBranch())) // Lọc đúng chi nhánh an toàn
                .filter(account -> !isActiveOnly || "ACTIVE".equals(account.getStatus())) // Lọc trạng thái nếu cờ active được bật
                .filter(account -> account.getBalance() != null && account.getBalance().compareTo(BigDecimal.ZERO) > 0) // Chỉ tính số dư > 0
                .toList();

        // Tiến hành cộng dồn số dư sử dụng BigDecimal::add
        BigDecimal totalBalance = filteredAccounts.stream()
                .map(Account::getBalance)
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        // Vòng 3: Log thông tin chi tiết tiến trình phục vụ cho việc vận hành hệ thống
        log.info("Xử lý hoàn tất chi nhánh [{}]. Số tài khoản thỏa mãn điều kiện: {}/{}. Tổng số dư: {}", 
                targetBranch, filteredAccounts.size(), accounts.size(), totalBalance);

        return totalBalance;
    }
}