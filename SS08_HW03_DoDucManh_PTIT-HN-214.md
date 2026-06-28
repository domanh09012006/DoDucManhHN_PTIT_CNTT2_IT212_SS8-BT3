# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

### 1.1. Tên biến không có ý nghĩa

```java
public double calc(List<Account> list, String branch, boolean activeOnly)
```

```java
for (Account a : list)
```

Các tên:

* `calc`
* `list`
* `a`

quá ngắn, không thể hiện rõ ý nghĩa nghiệp vụ.

Nên đổi thành:

* `calculateTotalBalance`
* `accounts`
* `account`

---

### 1.2. Quá nhiều if lồng nhau (Arrow Code)

```java
if (list != null)
    if (a != null)
        if (a.getBranch().equals(branch))
            if (activeOnly)
                if (...)
```

Đây là lỗi Clean Code phổ biến.

Hậu quả:

* Khó đọc.
* Khó debug.
* Khó mở rộng.

Nên dùng Guard Clauses hoặc Stream API.

---

### 1.3. Có nguy cơ NullPointerException

```java
a.getBranch().equals(branch)
```

Nếu:

```java
a.getBranch() == null
```

sẽ gây:

```java
NullPointerException
```

---

### 1.4. Logic lặp lại

```java
if (a.getBalance() > 0)
```

xuất hiện ở nhiều nhánh khác nhau.

Vi phạm nguyên tắc DRY (Don't Repeat Yourself).

---

### 1.5. Không có Logging

Nếu:

```java
total = 0
```

hoặc

```java
không tìm thấy tài khoản hợp lệ
```

thì hoàn toàn không có log để theo dõi.

---

### 1.6. Chưa tận dụng Java hiện đại

Code đang sử dụng:

```java
for (...)
```

truyền thống.

Trong Java 17 nên dùng:

```java
Stream API
```

để tăng tính biểu đạt.

---

## 2. Chuỗi Prompt cải tiến (Refinement Chain)

### Vòng 1 - Robustness & Clean Code

Bạn là Senior Java Developer chuyên về Clean Code.

Hãy refactor đoạn code LedgerBalanceCalculator sau theo các yêu cầu:

1. Loại bỏ toàn bộ cấu trúc if-else lồng nhau sâu.
2. Áp dụng kỹ thuật Guard Clauses hoặc Return Early.
3. Đổi tên tất cả biến, tham số và phương thức theo chuẩn Clean Code.
4. Tránh nguy cơ NullPointerException.
5. Giữ nguyên nghiệp vụ hiện tại.

Chỉ trả về mã nguồn Java đã refactor và giải thích ngắn gọn các thay đổi.

---

### Vòng 2 - Maintainability & OOP

Tiếp tục cải tiến đoạn code đã refactor ở vòng trước.

Yêu cầu:

1. Sử dụng Java 17 Stream API thay cho vòng lặp truyền thống.
2. Giữ nguyên toàn bộ nghiệp vụ.
3. Viết code ngắn gọn và dễ đọc.
4. Nếu đây là service trong Spring Boot:

   * bổ sung @Transactional(readOnly = true)
5. Tuân thủ SOLID và Clean Code.

Giải thích lý do lựa chọn Stream API.

---

### Vòng 3 - Logging & Context Tuning

Tiếp tục cải tiến đoạn code ở vòng 2.

Yêu cầu:

1. Tích hợp Lombok @Slf4j.
2. Ghi log.info:

   * số lượng tài khoản được duyệt
   * tổng số dư tính được
3. Ghi log.warn nếu danh sách tài khoản rỗng hoặc null.
4. Giữ nguyên toàn bộ nghiệp vụ.
5. Trả về mã nguồn Java production-ready hoàn chỉnh.

Chỉ xuất mã nguồn cuối cùng và giải thích ngắn gọn.

---

# 3. Minh chứng chạy thực tế (Text Log)

## User (Vòng 3)

```text
Tiếp tục cải tiến đoạn code ở vòng 2.

Yêu cầu:

1. Tích hợp Lombok @Slf4j.
2. Ghi log.info:
   - số lượng tài khoản được duyệt
   - tổng số dư tính được
3. Ghi log.warn nếu danh sách tài khoản rỗng hoặc null.
4. Giữ nguyên toàn bộ nghiệp vụ.
5. Trả về mã nguồn Java production-ready hoàn chỉnh.
```

---

## AI Response

### LedgerBalanceCalculator.java

```java
package com.securebank.service;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    public double calculateTotalBalance(
            List<Account> accounts,
            String branchCode,
            boolean activeOnly
    ) {

        if (accounts == null || accounts.isEmpty()) {

            log.warn(
                    "Account list is null or empty. Branch={}",
                    branchCode
            );

            return 0D;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()

                .filter(Objects::nonNull)

                .filter(account ->
                        Objects.equals(
                                account.getBranch(),
                                branchCode
                        )
                )

                .filter(account ->
                        account.getBalance() > 0
                )

                .filter(account ->
                        !activeOnly
                                || "ACTIVE".equals(
                                        account.getStatus()
                                )
                )

                .mapToDouble(Account::getBalance)

                .sum();

        log.info(
                "Processed accounts: {}, Branch: {}, ActiveOnly: {}",
                processedAccounts,
                branchCode,
                activeOnly
        );

        log.info(
                "Calculated total balance: {}",
                totalBalance
        );

        return totalBalance;
    }
}
```

---

### Giải thích

```text
1. Đổi tên phương thức:
   calc()
   -> calculateTotalBalance()

2. Đổi tên biến:
   list -> accounts
   a -> account
   total -> totalBalance

3. Loại bỏ toàn bộ if lồng nhau bằng Stream API.

4. Sử dụng:
   Objects.equals(...)
để tránh NullPointerException.

5. Thêm:
   @Transactional(readOnly = true)

6. Thêm:
   @Slf4j

7. Ghi log:
   - warn khi danh sách rỗng
   - info số lượng tài khoản xử lý
   - info tổng số dư tính được

8. Giữ nguyên hoàn toàn nghiệp vụ ban đầu nhưng mã nguồn dễ đọc, dễ bảo trì và phù hợp môi trường Production.
```

## Kết quả cuối cùng

Sau 3 vòng Refinement:

* Loại bỏ hoàn toàn if-else lồng nhau.
* Đổi tên biến theo chuẩn Clean Code.
* Sử dụng Java 17 Stream API.
* Bổ sung `@Transactional(readOnly = true)`.
* Tích hợp Lombok `@Slf4j`.
* Thêm logging phục vụ vận hành Production.
* Giữ nguyên nghiệp vụ tính tổng số dư của chi nhánh ngân hàng.
