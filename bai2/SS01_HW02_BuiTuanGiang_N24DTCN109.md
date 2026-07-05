# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Mã nguồn

```java
public class MemberCheck {

    public static String checkLevel(int points) {

        if (points >= 1000) {
            return "VIP";
        }

        return "Standard";
    }

}
```

## Prompt sau khi tối ưu

```text
Hãy giải thích ngắn gọn logic của hàm Java dưới đây. Mô tả rõ điều kiện rẽ nhánh trong câu lệnh if, ý nghĩa giá trị trả về "VIP" và "Standard", đồng thời cho biết kết quả của hàm khi điểm tích lũy nhỏ hơn 1000 và từ 1000 trở lên.
```

## Phản hồi của AI

```text
Hàm checkLevel(int points) dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

- Nếu points lớn hơn hoặc bằng 1000, điều kiện trong câu lệnh if đúng và hàm trả về chuỗi "VIP", nghĩa là khách hàng đạt hạng VIP.
- Nếu points nhỏ hơn 1000, điều kiện if không thỏa mãn nên chương trình bỏ qua khối lệnh trong if và thực hiện câu lệnh return "Standard", nghĩa là khách hàng thuộc hạng tiêu chuẩn.

Ví dụ:
- checkLevel(1200) → "VIP"
- checkLevel(1000) → "VIP"
- checkLevel(999) → "Standard"
- checkLevel(500) → "Standard"
```