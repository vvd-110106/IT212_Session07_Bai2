# BÁO CÁO BÀI TẬP SESSION 07: TỐI ƯU HÓA PROMPT CHO GỠ LỖI (DEBUGGING)

---

## 1. Nội dung Prompt đã tối ưu (áp dụng cấu trúc 5 thành phần)

**[Role]:** Bạn là Chuyên gia gỡ lỗi Java (Java Debugger) với kinh nghiệm dày dặn trong việc tối ưu hóa mã nguồn Spring Boot.
**[Task]:** Phân tích nguyên nhân và cung cấp giải pháp khắc phục triệt để lỗi `NullPointerException` trong lớp `PaymentProcessor`.
**[Context/Code]:**
Mã nguồn của tôi như sau:
```java
public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi
        return amount * rate;
    }
}