## 1. Bối cảnh & ý đồ thiết kế quy trình 2 bước

Mục tiêu của quy trình là tách biệt rõ hai vai trò:

* **Bước 1 (Generator)**: AI chỉ tập trung sinh code theo đúng nghiệp vụ.
* **Bước 2 (Auditor/Verifier)**: AI đóng vai kỹ sư kiểm thử độc lập, chuyên phát hiện lỗi logic, edge cases, và rủi ro runtime.

Ý đồ chính:

* Giảm “niềm tin mù quáng” vào code sinh ra lần đầu.
* Bắt buộc có bước phản biện độc lập (second-pass reasoning).
* Tăng khả năng phát hiện lỗi logic (date parsing, boundary cases, null safety, timezone).

---

## 2. Prompt Bước 1 — Sinh mã nguồn (Code Generation Prompt)

Bạn là một Java Backend Engineer.

Hãy xây dựng lớp `TicketValidator` để kiểm tra tính hợp lệ của mã vé xe khách theo quy tắc sau:

### 1. Định dạng mã vé hợp lệ:

* Bắt đầu bằng: `"BUS-"`
* Tiếp theo là mã tỉnh/thành gồm đúng 2 ký tự chữ in hoa (A-Z)
* Tiếp theo là dấu `-`
* Tiếp theo là 6 chữ số theo định dạng `YYMMDD` (năm, tháng, ngày)

Ví dụ hợp lệ:

* BUS-HN-260615

---

### 2. Quy tắc nghiệp vụ:

* Ngày trong mã vé phải được parse sang ngày thực tế.
* Ngày đi xe phải **lớn hơn hoặc bằng ngày hiện tại của hệ thống**.

---

### 3. Ràng buộc kỹ thuật:

* Không dùng thư viện bên ngoài, chỉ dùng Java Standard Library.
* Bắt buộc validate null, chuỗi rỗng.
* Bắt buộc kiểm tra lỗi định dạng ngày không hợp lệ (ví dụ 32/13/26 phải bị reject).
* Phải xử lý an toàn khi tách chuỗi (tránh StringIndexOutOfBoundsException).
* Ưu tiên sử dụng `java.time.LocalDate`.

---

### 4. Output:

* Trả về class `TicketValidator`
* Có method:

```java
public boolean isValid(String ticketCode)
```

* Code phải dễ đọc, có comment rõ ràng.

---

## 3. Prompt Bước 2 — AI Auditing (Kiểm toán độc lập)

Bạn là một Senior Java QA Engineer kiêm Security Reviewer.

Bạn được cung cấp mã nguồn Java bên dưới. Hãy thực hiện kiểm toán độc lập:

### Nhiệm vụ:

1. Phân tích logic nghiệp vụ của code.
2. Phát hiện lỗi tiềm ẩn (logic bug, edge case, runtime exception).
3. Kiểm tra các vấn đề sau:

   * NullPointerException
   * Sai logic parse ngày (YYMMDD → LocalDate)
   * Lỗi chuyển giao năm (year boundary issue)
   * Sai múi giờ hệ thống (timezone dependency)
   * Input injection hoặc format breaking
4. Đánh giá xem logic so sánh ngày hiện tại có chính xác không.
5. Kiểm tra độ an toàn khi tách chuỗi (String.split, substring).
6. Đề xuất phiên bản cải tiến nếu phát hiện lỗi.

---

### Output bắt buộc:

* Danh sách lỗi phát hiện (bullet points)
* Mức độ nghiêm trọng (Critical / Medium / Low)
* Giải thích nguyên nhân kỹ thuật
* Đề xuất code sửa

---

### Code cần kiểm toán:

```java
[PASTE CODE FROM STEP 1 HERE]
```

---

## 4. Minh chứng quy trình (Simulation đầy đủ)

### 🔹 BƯỚC 1 — Code AI sinh ra (phiên bản đầu)

```java
import java.time.LocalDate;

public class TicketValidator {

    public boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        if (!ticketCode.startsWith("BUS-")) {
            return false;
        }

        String[] parts = ticketCode.split("-");

        if (parts.length != 3) {
            return false;
        }

        String province = parts[1];
        String dateStr = parts[2];

        if (province.length() != 2 || !province.equals(province.toUpperCase())) {
            return false;
        }

        try {
            int year = Integer.parseInt(dateStr.substring(0, 2));
            int month = Integer.parseInt(dateStr.substring(2, 4));
            int day = Integer.parseInt(dateStr.substring(4, 6));

            year += 2000;

            LocalDate ticketDate = LocalDate.of(year, month, day);
            LocalDate today = LocalDate.now();

            return !ticketDate.isBefore(today);

        } catch (Exception e) {
            return false;
        }
    }
}
```

---

### 🔹 BƯỚC 2 — AI Auditor phát hiện lỗi

#### ❌ Lỗi 1: Sai logic year mapping (CRITICAL)

* `year += 2000` → không đúng cho mọi hệ thống
* Không xử lý thế kỷ 19xx/21xx

#### ❌ Lỗi 2: Phụ thuộc LocalDate.now() (MEDIUM)

* Không kiểm soát timezone → sai lệch giữa server

#### ❌ Lỗi 3: split("-") không an toàn (MEDIUM)

* Nếu input có format bất thường → dễ sai parsing

#### ❌ Lỗi 4: không validate numeric input trước parse (MEDIUM)

* substring + parseInt có thể throw runtime exception

#### ❌ Lỗi 5: logic ngày hợp lệ chưa robust (LOW)

* Không validate range tháng/ngày trước khi tạo LocalDate

---

### 🔹 BƯỚC 3 — Code sau khi sửa (Final Optimized Version)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    private static final String PREFIX = "BUS-";

    public boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isBlank()) {
            return false;
        }

        if (!ticketCode.startsWith(PREFIX)) {
            return false;
        }

        String[] parts = ticketCode.split("-");

        if (parts.length != 3) {
            return false;
        }

        String province = parts[1];
        String dateStr = parts[2];

        if (!province.matches("[A-Z]{2}")) {
            return false;
        }

        if (!dateStr.matches("\\d{6}")) {
            return false;
        }

        try {
            DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyMMdd");

            LocalDate ticketDate = LocalDate.parse(dateStr, formatter);
            LocalDate today = LocalDate.now();

            return !ticketDate.isBefore(today);

        } catch (DateTimeParseException e) {
            return false;
        }
    }
}
```

---

## Kết luận

Quy trình 2 bước này tạo ra một cơ chế:

* **Generator AI**: tạo giải pháp nhanh
* **Auditor AI**: đóng vai phản biện độc lập
* **Final step**: hợp nhất + sửa lỗi logic

=> Đây chính là mô hình **AI-assisted secure development pipeline**, giúp giảm hallucination logic và tăng độ tin cậy trước khi production.
