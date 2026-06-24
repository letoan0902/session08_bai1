# Bài 1: Thực hành Tích hợp và Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống cũ

Khi nhận dữ liệu giao dịch từ hệ thống Core Banking cũ dưới dạng Raw JSON string, lớp `TransactionParser` cần xử lý nhiều trường hợp lỗi để tiến trình import không bị sập toàn bộ. Các trường hợp biên quan trọng gồm:

- Chuỗi JSON đầu vào bị `null`, rỗng hoặc chỉ chứa khoảng trắng.
- JSON sai định dạng cú pháp, ví dụ thiếu dấu ngoặc, thiếu dấu phẩy hoặc không phải JSON array.
- Phần tử trong danh sách bị `null` hoặc không phải object JSON hợp lệ.
- Trường `id` bị thiếu, rỗng hoặc chỉ chứa khoảng trắng.
- Trường `amount` bị thiếu, bằng `null`, nhỏ hơn hoặc bằng 0.
- Trường `amount` có kiểu không hợp lệ, ví dụ là chuỗi chữ `"abc"` hoặc chứa ký tự đặc biệt như `"1,000$"`.
- Trường `status` bị thiếu hoặc không nằm trong hai giá trị hợp lệ là `"SUCCESS"` và `"FAILED"`.
- Trường `transactionDate` bị thiếu, rỗng hoặc sai định dạng ngày giờ.
- Một vài dòng dữ liệu lỗi nằm xen kẽ với dữ liệu đúng. Parser phải bỏ qua dòng lỗi, ghi log, nhưng vẫn tiếp tục xử lý các dòng còn lại.
- Dữ liệu ngày giờ có thể phát sinh khác biệt định dạng giữa hệ thống cũ và hệ thống mới. Vì vậy cần quy định rõ định dạng được chấp nhận, ví dụ ISO-8601.

## 2. Nội dung Prompt tối ưu

```text
Bạn là Senior Java Developer trong dự án Spring Boot của SecureBank.

Hãy sinh mã nguồn Java 17 cho class TransactionParser dùng để parse danh sách giao dịch từ một Raw JSON string do hệ thống Core Banking cũ gửi sang.

Bối cảnh dữ liệu:
- Input là một chuỗi JSON thô đại diện cho danh sách giao dịch.
- Mỗi phần tử có các trường: id, amount, status, transactionDate.
- Dữ liệu có thể chứa lỗi biên như thiếu id, id rỗng, amount là chuỗi "abc", amount âm, amount bằng 0, status không hợp lệ, transactionDate sai định dạng hoặc phần tử null.

Yêu cầu đầu ra:
- Method chính trả về List<TransactionDTO>.
- TransactionDTO là Java record gồm các trường:
  - String id
  - BigDecimal amount
  - String status
  - LocalDateTime localDateTime

Ràng buộc kỹ thuật:
- Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
- Không được làm sập toàn bộ tiến trình nếu một dòng dữ liệu lỗi.
- Với từng dòng không hợp lệ, hãy bỏ qua dòng đó và ghi log lỗi bằng SLF4J.
- amount phải lớn hơn 0.
- status chỉ hợp lệ nếu là "SUCCESS" hoặc "FAILED".
- transactionDate phải parse được sang LocalDateTime theo định dạng ISO-8601.
- Code cần phù hợp Java 17, dễ đọc, có guard clause, hạn chế if-else lồng nhau.

Yêu cầu dry-run:
- Trước khi xuất code, hãy trình bày dry-run CoT dạng tóm tắt cấp cao: các bước kiểm tra dữ liệu, cách bỏ qua dòng lỗi và thuật toán tổng quát.
- Sau đó xuất mã nguồn hoàn chỉnh cho TransactionParser và TransactionDTO.
```

## 3. Minh chứng chạy thực tế với AI

````text
User:
Bạn là Senior Java Developer trong dự án Spring Boot của SecureBank.

Hãy sinh mã nguồn Java 17 cho class TransactionParser dùng để parse danh sách giao dịch từ một Raw JSON string do hệ thống Core Banking cũ gửi sang.

Bối cảnh dữ liệu:
- Input là một chuỗi JSON thô đại diện cho danh sách giao dịch.
- Mỗi phần tử có các trường: id, amount, status, transactionDate.
- Dữ liệu có thể chứa lỗi biên như thiếu id, id rỗng, amount là chuỗi "abc", amount âm, amount bằng 0, status không hợp lệ, transactionDate sai định dạng hoặc phần tử null.

Yêu cầu đầu ra:
- Method chính trả về List<TransactionDTO>.
- TransactionDTO là Java record gồm các trường:
  - String id
  - BigDecimal amount
  - String status
  - LocalDateTime localDateTime

Ràng buộc kỹ thuật:
- Sử dụng Jackson ObjectMapper của Spring Boot để parse JSON.
- Không được làm sập toàn bộ tiến trình nếu một dòng dữ liệu lỗi.
- Với từng dòng không hợp lệ, hãy bỏ qua dòng đó và ghi log lỗi bằng SLF4J.
- amount phải lớn hơn 0.
- status chỉ hợp lệ nếu là "SUCCESS" hoặc "FAILED".
- transactionDate phải parse được sang LocalDateTime theo định dạng ISO-8601.
- Code cần phù hợp Java 17, dễ đọc, có guard clause, hạn chế if-else lồng nhau.

Yêu cầu dry-run:
- Trước khi xuất code, hãy trình bày dry-run CoT dạng tóm tắt cấp cao: các bước kiểm tra dữ liệu, cách bỏ qua dòng lỗi và thuật toán tổng quát.
- Sau đó xuất mã nguồn hoàn chỉnh cho TransactionParser và TransactionDTO.

AI:
Phác thảo dry-run CoT dạng tóm tắt cấp cao:

1. Kiểm tra chuỗi đầu vào:
   - Nếu rawJson null, rỗng hoặc chỉ chứa khoảng trắng thì trả về danh sách rỗng và ghi log cảnh báo.

2. Parse JSON bằng ObjectMapper:
   - Dùng ObjectMapper.readTree(rawJson) để đọc dữ liệu thành JsonNode.
   - Nếu JSON không hợp lệ hoặc root không phải mảng, ghi log lỗi và trả về danh sách rỗng.

3. Duyệt từng phần tử giao dịch:
   - Nếu phần tử null hoặc không phải object, bỏ qua và ghi log.
   - Đọc id, amount, status, transactionDate.

4. Kiểm tra dữ liệu biên:
   - id không được rỗng.
   - amount phải parse được sang BigDecimal và lớn hơn 0.
   - status chỉ được là SUCCESS hoặc FAILED.
   - transactionDate phải parse được sang LocalDateTime theo ISO-8601.

5. Chuẩn hóa dữ liệu:
   - Trim id và status.
   - Chuyển status về uppercase để tránh lỗi do khác biệt chữ hoa chữ thường.
   - Tạo TransactionDTO nếu tất cả dữ liệu hợp lệ.

6. Xử lý lỗi từng dòng:
   - Nếu một dòng lỗi, ghi log kèm index dòng và lý do.
   - Không ném lỗi ra ngoài làm dừng toàn bộ tiến trình.

Mã nguồn Java 17:

```java
package com.securebank.transaction;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import java.util.Optional;
import java.util.Set;

@Slf4j
@Component
@RequiredArgsConstructor
public class TransactionParser {

    private static final Set<String> VALID_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public List<TransactionDTO> parse(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Raw transaction JSON is null or blank");
            return List.of();
        }

        JsonNode rootNode;
        try {
            rootNode = objectMapper.readTree(rawJson);
        } catch (JsonProcessingException ex) {
            log.error("Invalid transaction JSON format", ex);
            return List.of();
        }

        if (!rootNode.isArray()) {
            log.error("Invalid transaction JSON: root node must be an array");
            return List.of();
        }

        List<TransactionDTO> transactions = new ArrayList<>();

        for (int i = 0; i < rootNode.size(); i++) {
            JsonNode transactionNode = rootNode.get(i);
            parseTransaction(transactionNode, i).ifPresent(transactions::add);
        }

        log.info("Parsed {} valid transactions from {} raw records", transactions.size(), rootNode.size());
        return transactions;
    }

    private Optional<TransactionDTO> parseTransaction(JsonNode node, int index) {
        if (node == null || node.isNull() || !node.isObject()) {
            log.warn("Skip transaction at index {} because record is null or not an object", index);
            return Optional.empty();
        }

        String id = readText(node, "id");
        if (id == null || id.isBlank()) {
            log.warn("Skip transaction at index {} because id is blank", index);
            return Optional.empty();
        }

        Optional<BigDecimal> amount = readPositiveAmount(node, index);
        if (amount.isEmpty()) {
            return Optional.empty();
        }

        String status = readText(node, "status");
        if (status == null || status.isBlank()) {
            log.warn("Skip transaction at index {} because status is blank", index);
            return Optional.empty();
        }

        String normalizedStatus = status.trim().toUpperCase(Locale.ROOT);
        if (!VALID_STATUSES.contains(normalizedStatus)) {
            log.warn("Skip transaction at index {} because status '{}' is invalid", index, status);
            return Optional.empty();
        }

        String transactionDate = readText(node, "transactionDate");
        if (transactionDate == null || transactionDate.isBlank()) {
            log.warn("Skip transaction at index {} because transactionDate is blank", index);
            return Optional.empty();
        }

        LocalDateTime localDateTime;
        try {
            localDateTime = LocalDateTime.parse(transactionDate.trim());
        } catch (DateTimeParseException ex) {
            log.warn("Skip transaction at index {} because transactionDate '{}' is invalid", index, transactionDate);
            return Optional.empty();
        }

        return Optional.of(new TransactionDTO(
                id.trim(),
                amount.get(),
                normalizedStatus,
                localDateTime
        ));
    }

    private String readText(JsonNode node, String fieldName) {
        JsonNode value = node.get(fieldName);
        if (value == null || value.isNull()) {
            return null;
        }
        return value.asText();
    }

    private Optional<BigDecimal> readPositiveAmount(JsonNode node, int index) {
        JsonNode amountNode = node.get("amount");
        if (amountNode == null || amountNode.isNull()) {
            log.warn("Skip transaction at index {} because amount is missing", index);
            return Optional.empty();
        }

        BigDecimal amount;
        try {
            if (amountNode.isNumber()) {
                amount = amountNode.decimalValue();
            } else if (amountNode.isTextual()) {
                amount = new BigDecimal(amountNode.asText().trim());
            } else {
                log.warn("Skip transaction at index {} because amount has unsupported type", index);
                return Optional.empty();
            }
        } catch (NumberFormatException ex) {
            log.warn("Skip transaction at index {} because amount '{}' is not a valid number", index, amountNode.asText());
            return Optional.empty();
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Skip transaction at index {} because amount {} is not greater than zero", index, amount);
            return Optional.empty();
        }

        return Optional.of(amount);
    }
}
```

```java
package com.securebank.transaction;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

Ví dụ dữ liệu lỗi có thể dùng để chạy thử:

```json
[
  {
    "id": "TXN001",
    "amount": 1500000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:30:00"
  },
  {
    "id": "",
    "amount": 50000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:31:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "FAILED",
    "transactionDate": "2026-06-24T10:32:00"
  },
  {
    "id": "TXN004",
    "amount": -1000,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:33:00"
  },
  {
    "id": "TXN005",
    "amount": 200000,
    "status": "PENDING",
    "transactionDate": "2026-06-24T10:34:00"
  },
  {
    "id": "TXN006",
    "amount": 300000,
    "status": "FAILED",
    "transactionDate": "24/06/2026"
  }
]
```
````
