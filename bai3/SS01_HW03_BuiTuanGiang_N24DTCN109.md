# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Prompt mới

```text
Hãy đóng vai trò là một lập trình viên Java có kinh nghiệm và kiểm tra đoạn code dưới đây theo góc độ logic nghiệp vụ, không chỉ kiểm tra lỗi cú pháp.

Đoạn code dùng để tính thuế VAT 10% cho hóa đơn. Hãy kiểm tra trường hợp giá trị amount nhỏ hơn hoặc bằng 0 vì đây là dữ liệu không hợp lệ. Giải thích lỗi logic nếu có và sửa lại code Java để chỉ tính VAT khi amount > 0. Nếu amount <= 0, hãy ném IllegalArgumentException với thông báo phù hợp.

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}
```

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0.");
        }

        return amount * 0.1;
    }

}
```