# BÀI TẬP 03: Sinh mã nguồn API Spring Boot từ tài liệu SRS

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Tình huống nghiệp vụ

Tài liệu SRS (Bài 02) đã được phê duyệt. Đội Backend cần xây dựng nhanh API endpoint cho chức năng **"Đăng ký mở tài khoản cơ bản"** (tương ứng FR-EKYC-001 trong SRS).

* **Input (Request):** `fullName`, `phone`, `email`, `citizenId` (Số CCCD).
* **Output (Response):** `accountId`, `accountNumber`, `status` (PENDING/ACTIVE).

---

## FILE 01 — Prompt sinh code

```text
[Vai trò - Role]
Hãy đóng vai một Senior Backend Developer chuyên về Java/Spring Boot, có kinh nghiệm triển khai API cho hệ thống ngân hàng số theo đúng tài liệu SRS được bàn giao từ đội BA.

[Mục tiêu - Goal]
Dựa trên đặc tả chức năng "Đăng ký mở tài khoản cơ bản" (tương ứng FR-EKYC-001 trong tài liệu SRS eKYC của ABC Bank), sinh đầy đủ mã nguồn Java Spring Boot theo kiến trúc 3 lớp (Controller - Service - Repository/Entity) cho endpoint đăng ký tài khoản cơ bản.

[Ngữ cảnh - Context]
- Dự án: ABC Bank — module eKYC, chức năng Đăng ký mở tài khoản cơ bản (bước đầu tiên trong luồng eKYC, trước khi upload CCCD và xác thực khuôn mặt).
- Request đầu vào gồm: fullName (họ tên), phone (số điện thoại), email, citizenId (số CCCD, đúng 12 số).
- Response trả về gồm: accountId, accountNumber, status (PENDING/ACTIVE) — tài khoản mới đăng ký luôn ở trạng thái PENDING cho tới khi hoàn tất các bước eKYC còn lại.
- Công nghệ: Spring Boot 3.x, Spring Data JPA, Jakarta Bean Validation, package gốc `com.abcbank.ekyc`.

[Ràng buộc - Constraints]
- Cấu trúc dự án bắt buộc sinh đủ các class theo chuẩn MVC: Entity (`Account`), DTO Request (`RegisterAccountRequest`), DTO Response (`RegisterAccountResponse`), Repository (`AccountRepository`), Service Interface + Impl (`AccountService`, `AccountServiceImpl`), Controller (`AccountController`), Enum trạng thái (`AccountStatus`).
- Mỗi class/method phải có JavaDoc tiếng Việt giải thích mục đích, kèm comment tiếng Việt ngay trong các đoạn logic xử lý quan trọng (sinh accountNumber, kiểm tra trùng citizenId...).
- Áp dụng Data Validation trên DTO Request: `@NotBlank` cho fullName/phone, `@Email` cho email, và một custom validation annotation `@CitizenId` để kiểm tra citizenId đúng định dạng 12 chữ số.
- Không cho phép đăng ký trùng `citizenId` đã tồn tại trong hệ thống — trả lỗi rõ ràng nếu vi phạm.
- Sinh kèm class xử lý ngoại lệ tối thiểu (custom exception + basic handler) để trả về lỗi validate/trùng dữ liệu theo chuẩn HTTP.

[Bonus Task]
Sinh thêm một sơ đồ kiến trúc hệ thống (Architecture Diagram) dạng Mermaid, mô tả luồng đi: Client → Controller → Service → Repository → Database.

[Định dạng - Format]
Trả về lần lượt từng file mã nguồn Java, mỗi file trong một code block Java riêng có ghi rõ đường dẫn file (dạng comment `// File: ...`) ở đầu mỗi block, và sơ đồ Mermaid trong một code block riêng ở cuối.
```

---

## FILE 02 — Mã nguồn Spring Boot do AI sinh ra

### 1. Enum trạng thái tài khoản

```java
// File: src/main/java/com/abcbank/ekyc/entity/AccountStatus.java
package com.abcbank.ekyc.entity;

/**
 * Trạng thái của tài khoản trong quy trình eKYC.
 * PENDING: tài khoản mới đăng ký thông tin cơ bản, chưa hoàn tất xác thực CCCD/khuôn mặt.
 * ACTIVE: tài khoản đã hoàn tất toàn bộ quy trình eKYC và được kích hoạt.
 */
public enum AccountStatus {
    PENDING,
    ACTIVE
}
```

### 2. Entity

```java
// File: src/main/java/com/abcbank/ekyc/entity/Account.java
package com.abcbank.ekyc.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

/**
 * Entity đại diện cho bản ghi tài khoản khách hàng trong quá trình đăng ký eKYC.
 * Ứng với dữ liệu được lưu ở bước "Đăng ký mở tài khoản cơ bản" (FR-EKYC-001).
 */
@Entity
@Table(name = "accounts")
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    /** Họ tên đầy đủ của khách hàng. */
    @Column(name = "full_name", nullable = false)
    private String fullName;

    /** Số điện thoại đăng ký, dùng để xác thực OTP ở bước tiếp theo. */
    @Column(name = "phone", nullable = false, unique = true)
    private String phone;

    /** Địa chỉ email đăng ký. */
    @Column(name = "email", nullable = false)
    private String email;

    /** Số CCCD, phải là duy nhất trong hệ thống (mỗi CCCD chỉ gắn 1 tài khoản đang hoạt động). */
    @Column(name = "citizen_id", nullable = false, unique = true)
    private String citizenId;

    /** Số tài khoản ngân hàng được hệ thống tự sinh. */
    @Column(name = "account_number", unique = true)
    private String accountNumber;

    /** Trạng thái hiện tại của tài khoản trong luồng eKYC. */
    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private AccountStatus status;

    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;

    protected Account() {
        // JPA yêu cầu constructor rỗng
    }

    public Account(String fullName, String phone, String email, String citizenId) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.citizenId = citizenId;
        // Tài khoản mới đăng ký luôn khởi tạo ở trạng thái PENDING theo Business Rule FR-EKYC-001
        this.status = AccountStatus.PENDING;
        this.createdAt = LocalDateTime.now();
    }

    // ----- Getters & Setters -----

    public Long getId() { return id; }

    public String getFullName() { return fullName; }

    public String getPhone() { return phone; }

    public String getEmail() { return email; }

    public String getCitizenId() { return citizenId; }

    public String getAccountNumber() { return accountNumber; }
    public void setAccountNumber(String accountNumber) { this.accountNumber = accountNumber; }

    public AccountStatus getStatus() { return status; }
    public void setStatus(AccountStatus status) { this.status = status; }

    public LocalDateTime getCreatedAt() { return createdAt; }
}
```

### 3. Custom Validation cho citizenId

```java
// File: src/main/java/com/abcbank/ekyc/validation/CitizenId.java
package com.abcbank.ekyc.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

/**
 * Annotation validate định dạng số CCCD: bắt buộc đúng 12 chữ số.
 */
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = CitizenIdValidator.class)
public @interface CitizenId {
    String message() default "Số CCCD phải gồm đúng 12 chữ số";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
// File: src/main/java/com/abcbank/ekyc/validation/CitizenIdValidator.java
package com.abcbank.ekyc.validation;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

/**
 * Logic kiểm tra định dạng số CCCD: chuỗi không rỗng và gồm đúng 12 chữ số (0-9).
 */
public class CitizenIdValidator implements ConstraintValidator<CitizenId, String> {

    // Regex: đúng 12 ký tự số, không chấp nhận chữ hoặc ký tự đặc biệt
    private static final String CITIZEN_ID_REGEX = "^\\d{12}$";

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) {
            return false;
        }
        return value.matches(CITIZEN_ID_REGEX);
    }
}
```

### 4. DTO Request

```java
// File: src/main/java/com/abcbank/ekyc/dto/RegisterAccountRequest.java
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.validation.CitizenId;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

/**
 * DTO chứa dữ liệu đầu vào cho API đăng ký mở tài khoản cơ bản (FR-EKYC-001).
 */
public class RegisterAccountRequest {

    @NotBlank(message = "Họ tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Email không đúng định dạng")
    private String email;

    @CitizenId
    private String citizenId;

    public RegisterAccountRequest() {
    }

    public String getFullName() { return fullName; }
    public void setFullName(String fullName) { this.fullName = fullName; }

    public String getPhone() { return phone; }
    public void setPhone(String phone) { this.phone = phone; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getCitizenId() { return citizenId; }
    public void setCitizenId(String citizenId) { this.citizenId = citizenId; }
}
```

### 5. DTO Response

```java
// File: src/main/java/com/abcbank/ekyc/dto/RegisterAccountResponse.java
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.entity.AccountStatus;

/**
 * DTO trả về kết quả sau khi đăng ký tài khoản cơ bản thành công.
 */
public class RegisterAccountResponse {

    private Long accountId;
    private String accountNumber;
    private AccountStatus status;

    public RegisterAccountResponse(Long accountId, String accountNumber, AccountStatus status) {
        this.accountId = accountId;
        this.accountNumber = accountNumber;
        this.status = status;
    }

    public Long getAccountId() { return accountId; }

    public String getAccountNumber() { return accountNumber; }

    public AccountStatus getStatus() { return status; }
}
```

### 6. Repository

```java
// File: src/main/java/com/abcbank/ekyc/repository/AccountRepository.java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

/**
 * Repository thao tác dữ liệu bảng accounts.
 */
public interface AccountRepository extends JpaRepository<Account, Long> {

    /** Tìm tài khoản theo số CCCD — dùng để kiểm tra trùng lặp trước khi đăng ký mới. */
    Optional<Account> findByCitizenId(String citizenId);

    /** Kiểm tra nhanh số CCCD đã tồn tại hay chưa. */
    boolean existsByCitizenId(String citizenId);
}
```

### 7. Custom Exception

```java
// File: src/main/java/com/abcbank/ekyc/exception/DuplicateCitizenIdException.java
package com.abcbank.ekyc.exception;

/**
 * Exception ném ra khi khách hàng đăng ký với số CCCD đã tồn tại trong hệ thống.
 */
public class DuplicateCitizenIdException extends RuntimeException {
    public DuplicateCitizenIdException(String citizenId) {
        super("Số CCCD " + citizenId + " đã được đăng ký tài khoản trước đó");
    }
}
```

```java
// File: src/main/java/com/abcbank/ekyc/exception/GlobalExceptionHandler.java
package com.abcbank.ekyc.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.HashMap;
import java.util.Map;

/**
 * Bắt và xử lý tập trung các exception phát sinh trong luồng đăng ký tài khoản,
 * trả về response lỗi có cấu trúc rõ ràng cho client.
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    /** Bắt lỗi trùng số CCCD, trả về 409 Conflict. */
    @ExceptionHandler(DuplicateCitizenIdException.class)
    public ResponseEntity<Map<String, String>> handleDuplicateCitizenId(DuplicateCitizenIdException ex) {
        Map<String, String> body = new HashMap<>();
        body.put("errorCode", "DUPLICATE_CITIZEN_ID");
        body.put("message", ex.getMessage());
        return ResponseEntity.status(HttpStatus.CONFLICT).body(body);
    }

    /** Bắt lỗi validate dữ liệu đầu vào (ví dụ citizenId sai định dạng, email sai...), trả về 400 Bad Request. */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationError(MethodArgumentNotValidException ex) {
        Map<String, String> body = new HashMap<>();
        // Gom toàn bộ thông điệp lỗi validate từng field thành 1 chuỗi để trả về client
        ex.getBindingResult().getFieldErrors().forEach(err ->
                body.put(err.getField(), err.getDefaultMessage())
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(body);
    }
}
```

### 8. Service Interface & Impl

```java
// File: src/main/java/com/abcbank/ekyc/service/AccountService.java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;

/**
 * Service xử lý nghiệp vụ đăng ký mở tài khoản cơ bản.
 */
public interface AccountService {

    /**
     * Đăng ký một tài khoản mới với thông tin cơ bản của khách hàng.
     *
     * @param request thông tin đăng ký (fullName, phone, email, citizenId)
     * @return thông tin tài khoản vừa tạo (accountId, accountNumber, status)
     */
    RegisterAccountResponse registerAccount(RegisterAccountRequest request);
}
```

```java
// File: src/main/java/com/abcbank/ekyc/service/impl/AccountServiceImpl.java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.exception.DuplicateCitizenIdException;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import org.springframework.stereotype.Service;

import java.util.UUID;

/**
 * Triển khai nghiệp vụ đăng ký mở tài khoản cơ bản (FR-EKYC-001).
 */
@Service
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    public AccountServiceImpl(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Override
    public RegisterAccountResponse registerAccount(RegisterAccountRequest request) {

        // Bước 1: Kiểm tra số CCCD đã tồn tại tài khoản trong hệ thống hay chưa
        // (Business Rule: mỗi CCCD chỉ liên kết với duy nhất 1 tài khoản đang hoạt động)
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new DuplicateCitizenIdException(request.getCitizenId());
        }

        // Bước 2: Khởi tạo entity Account mới, trạng thái mặc định PENDING
        Account account = new Account(
                request.getFullName(),
                request.getPhone(),
                request.getEmail(),
                request.getCitizenId()
        );

        // Bước 3: Sinh số tài khoản tạm thời (demo) — thực tế sẽ gọi Core Banking System sinh số chuẩn
        account.setAccountNumber(generateAccountNumber());

        // Bước 4: Lưu tài khoản vào cơ sở dữ liệu
        Account saved = accountRepository.save(account);

        // Bước 5: Trả về response cho client
        return new RegisterAccountResponse(saved.getId(), saved.getAccountNumber(), saved.getStatus());
    }

    /**
     * Sinh số tài khoản dạng demo (10 chữ số), dùng UUID để đảm bảo tính duy nhất tạm thời.
     * Ở môi trường production, việc sinh số tài khoản thật sẽ do Core Banking System đảm nhiệm.
     */
    private String generateAccountNumber() {
        long numeric = Math.abs(UUID.randomUUID().getMostSignificantBits()) % 10_000_000_000L;
        return String.format("%010d", numeric);
    }
}
```

### 9. Controller

```java
// File: src/main/java/com/abcbank/ekyc/controller/AccountController.java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Controller cung cấp API đăng ký mở tài khoản cơ bản cho luồng eKYC.
 */
@RestController
@RequestMapping("/api/v1/accounts")
public class AccountController {

    private final AccountService accountService;

    public AccountController(AccountService accountService) {
        this.accountService = accountService;
    }

    /**
     * Endpoint đăng ký mở tài khoản cơ bản (bước đầu tiên trong luồng eKYC).
     *
     * @param request thông tin đăng ký của khách hàng, đã được validate tự động
     * @return HTTP 201 Created cùng thông tin tài khoản vừa tạo
     */
    @PostMapping("/register")
    public ResponseEntity<RegisterAccountResponse> register(@Valid @RequestBody RegisterAccountRequest request) {
        // Toàn bộ logic nghiệp vụ (kiểm tra trùng CCCD, sinh số tài khoản) được ủy quyền cho Service
        RegisterAccountResponse response = accountService.registerAccount(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```

### 10. Sơ đồ kiến trúc hệ thống (Bonus Task)

```mermaid
flowchart LR
    Client["Client (Mobile App)"] -->|"POST /api/v1/accounts/register"| Controller["AccountController"]
    Controller -->|"gọi registerAccount(request)"| Service["AccountServiceImpl"]
    Service -->|"kiểm tra trùng citizenId, lưu bản ghi"| Repository["AccountRepository (Spring Data JPA)"]
    Repository -->|"SQL Insert/Select"| DB[("Database - accounts table")]
    DB -->|"trả về bản ghi đã lưu"| Repository
    Repository -->|"trả Account entity"| Service
    Service -->|"trả RegisterAccountResponse"| Controller
    Controller -->|"HTTP 201 Created"| Client
```

---

## FILE 03 — Ảnh chụp màn hình quá trình ép AI sửa code/thêm tính năng

*Phần này cần ảnh chụp màn hình thực tế quá trình chỉnh sửa qua lại với Antigravity (ví dụ: yêu cầu AI thêm custom validation citizenId, sửa lại exception handler...) — mình chưa có ảnh nào trong cuộc trò chuyện này để đính kèm. Bạn upload ảnh chụp màn hình thực tế của bạn vào đây để hoàn thiện File 03 khi nộp bài.*
