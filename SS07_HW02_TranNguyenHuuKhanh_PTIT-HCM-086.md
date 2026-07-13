# SS05 - HOMEWORK 02

# BÀI 2: Tối ưu prompt giải nghĩa Stack Trace và gỡ lỗi Java

## 1. Prompt sau khi tối ưu

Prompt được xây dựng theo năm thành phần:

1. Vai trò.
2. Bối cảnh.
3. Dữ liệu đầu vào.
4. Nhiệm vụ và ràng buộc.
5. Định dạng đầu ra.

```text
Bạn hãy đóng vai trò là một Java Debugger có kinh nghiệm với Java 17,
lập trình hướng đối tượng và ứng dụng Spring Boot.

[Bối cảnh]
Tôi đang kiểm thử lớp PaymentProcessor. Chương trình bị dừng bởi
NullPointerException khi gọi phương thức processPayment.

[Mã nguồn hiện tại]

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

[Stack Trace]

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

[Nhiệm vụ]
1. Đọc Stack Trace và xác định chính xác dòng phát sinh lỗi.
2. Giải thích nguyên nhân gốc rễ của NullPointerException.
3. Sửa code theo Java 17.
4. Khởi tạo dữ liệu tỷ giá bằng ConcurrentHashMap để hỗ trợ truy cập an toàn
   trong môi trường có nhiều luồng.
5. Không khai báo exchangeRates là public và không cho phép lớp bên ngoài
   thay thế trực tiếp Map nội bộ, nhằm bảo toàn tính đóng gói.
6. Dùng constructor injection hoặc sao chép dữ liệu đầu vào vào
   ConcurrentHashMap.
7. Kiểm tra currency null/rỗng, amount không hợp lệ và trường hợp không tìm
   thấy tỷ giá.
8. Không dùng try-catch để che giấu NullPointerException.
9. Không trả về giá trị mặc định sai như 0 khi không tìm thấy tỷ giá.

[Đầu ra]
- Phần giải thích Root Cause bằng tiếng Việt.
- Mã nguồn Java hoàn chỉnh trong một khối code markdown.
- Giải thích tại sao cách sửa không phá vỡ Encapsulation.
```

---

## 2. Phân tích nguyên nhân gốc rễ

Stack Trace chỉ ra lỗi xảy ra tại:

```text
PaymentProcessor.processPayment(PaymentProcessor.java:7)
```

Biến thành viên `exchangeRates` mới chỉ được khai báo:

```java
private Map<String, Double> exchangeRates;
```

nhưng chưa được gán một đối tượng `Map`. Giá trị mặc định của một biến tham chiếu trong Java là `null`.

Khi chương trình thực thi:

```java
exchangeRates.get(currency);
```

Java cố gọi phương thức `get` trên một tham chiếu null nên phát sinh `NullPointerException`.

Không nên sửa bằng cách bắt `NullPointerException`, vì cách đó chỉ che giấu lỗi thiết kế. Giải pháp đúng là bảo đảm đối tượng luôn được khởi tạo hợp lệ ngay từ constructor.

---

## 3. Mã nguồn Java đã sửa

```java
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public final class PaymentProcessor {

    private final ConcurrentHashMap<String, Double> exchangeRates;

    public PaymentProcessor(Map<String, Double> initialExchangeRates) {
        Objects.requireNonNull(
                initialExchangeRates,
                "Initial exchange rates must not be null."
        );

        this.exchangeRates = new ConcurrentHashMap<>();

        initialExchangeRates.forEach((currency, rate) -> {
            validateCurrency(currency);
            validateRate(rate);
            this.exchangeRates.put(normalizeCurrency(currency), rate);
        });
    }

    public double processPayment(String currency, double amount) {
        validateCurrency(currency);

        if (!Double.isFinite(amount) || amount <= 0) {
            throw new IllegalArgumentException(
                    "Payment amount must be a finite number greater than 0."
            );
        }

        String normalizedCurrency = normalizeCurrency(currency);
        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate was not found for currency: "
                            + normalizedCurrency
            );
        }

        return amount * rate;
    }

    public void updateExchangeRate(String currency, double rate) {
        validateCurrency(currency);
        validateRate(rate);

        exchangeRates.put(normalizeCurrency(currency), rate);
    }

    public Map<String, Double> getExchangeRatesSnapshot() {
        return Map.copyOf(exchangeRates);
    }

    private static void validateCurrency(String currency) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException(
                    "Currency must not be null or blank."
            );
        }
    }

    private static void validateRate(Double rate) {
        if (rate == null || !Double.isFinite(rate) || rate <= 0) {
            throw new IllegalArgumentException(
                    "Exchange rate must be a finite number greater than 0."
            );
        }
    }

    private static String normalizeCurrency(String currency) {
        return currency.trim().toUpperCase();
    }
}
```

Ví dụ sử dụng:

```java
import java.util.Map;

public class Main {

    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor(
                Map.of(
                        "USD", 25_500.0,
                        "EUR", 27_800.0
                )
        );

        double result = processor.processPayment("usd", 10);
        System.out.println(result);
    }
}
```

---

## 4. Tại sao cách sửa an toàn

### 4.1. Khởi tạo bắt buộc qua constructor

`exchangeRates` được khai báo `final` và luôn được khởi tạo trong constructor. Vì vậy, một đối tượng `PaymentProcessor` hợp lệ không thể tồn tại với `exchangeRates == null`.

### 4.2. Dùng ConcurrentHashMap

`ConcurrentHashMap` phù hợp hơn `HashMap` khi nhiều luồng có thể đồng thời đọc hoặc cập nhật tỷ giá.

### 4.3. Bảo toàn tính đóng gói

Map nội bộ là `private final`, nên lớp bên ngoài không thể thay thế tham chiếu của nó.

Constructor không lưu trực tiếp Map được truyền vào mà sao chép từng phần tử sang `ConcurrentHashMap`. Do đó, việc bên ngoài sửa Map ban đầu không làm thay đổi trạng thái nội bộ.

Phương thức `getExchangeRatesSnapshot()` trả về một bản sao không sửa được thông qua `Map.copyOf`, thay vì làm lộ Map thật.

### 4.4. Không che giấu lỗi

Code không bắt `NullPointerException` để tiếp tục chạy. Thay vào đó, nó ngăn lỗi ngay từ nguồn bằng cách:

- Kiểm tra constructor input.
- Kiểm tra currency.
- Kiểm tra amount.
- Kiểm tra rate.
- Báo lỗi rõ ràng khi không có tỷ giá.
