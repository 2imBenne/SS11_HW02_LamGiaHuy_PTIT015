### Phần 1: Phân tích lỗ hổng của Prompt thô sơ

Câu lệnh thô sơ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi..."* thường thất bại vì những lý do sau:
- **Vi phạm nguyên tắc "Garbage In, Garbage Out"**: Nếu đầu vào không rõ ràng, chung chung thì đầu ra của AI cũng sẽ hời hợt, không có giá trị thực tiễn.
- **Thiếu Ngữ cảnh (Context) dự án**: AI không biết hàm này nằm trong hệ thống nào (ví dụ: E-commerce, Banking, hay Quản lý nhân sự...), dẫn đến việc giải thích sai mục đích nghiệp vụ của hàm.
- **Không có Ràng buộc (Constraint) về ngôn ngữ nghiệp vụ**: Không có định nghĩa cho các biến tối nghĩa (`a`, `b`, `c`), AI không thể biết ý nghĩa thực sự của chúng.
- **Dẫn đến đoán mò/ảo giác (Hallucination)**: Vì thiếu thông tin, AI sẽ tự bịa ra ngữ cảnh hoặc chỉ sinh ra các comment vô nghĩa, giải thích theo kiểu "từ sang từ" đại loại như *"hàm này nhận biến a và b"*, *"nếu c là true thì làm hành động này"*, hoàn toàn không mang lại giá trị cho người đọc code.

### Phần 2: Nội dung Prompt tối ưu mới

```text
[Vai trò]: Đóng vai là một Senior Java Developer & Business Analyst.

[Mục tiêu]: Hãy dịch ngược logic và sinh Javadoc/Comment chi tiết cho hàm tính chiết khấu `cD` dưới đây.

[Ngữ cảnh]: Hàm này nằm trong module thanh toán của một hệ thống E-commerce. Đây là đoạn code do dev cũ (legacy code) để lại, hoàn toàn không có document và sử dụng các tên biến tối nghĩa.

[Ràng buộc]: 
- BẮT BUỘC ánh xạ các biến vô nghĩa thành ngôn ngữ nghiệp vụ như sau:
  + Biến `a` là tổng tiền đơn hàng (base price).
  + Biến `b` là hạng thành viên: `b = 1` là hạng Silver, `b = 2` là hạng Gold.
  + Biến `c` là cờ áp dụng thẻ miễn phí vận chuyển (freeship).
- Viết Javadoc chuẩn ở đầu hàm giải thích rõ mục đích, tham số (@param) và giá trị trả về (@return).
- Thêm comment inline ở các dòng tính toán để giải thích rõ logic nghiệp vụ.
- Yêu cầu Refactor lại tên hàm và tên biến theo chuẩn Clean Code để phản ánh đúng nghiệp vụ.

[Định dạng]: Chỉ trả về mã nguồn Java trong một khối code block, không kèm theo văn bản giải thích nào khác ngoài code.
```

### Phần 3: Minh chứng thực hành (Kết quả mã nguồn do AI sinh ra)

**1. Đoạn code giả định ban đầu (Legacy code do dev cũ để lại):**
```java
public double cD(double a, int b, boolean c) {
    double r = a;
    if (b == 1) {
        r = a * 0.95;
    } else if (b == 2) {
        r = a * 0.90;
    }
    if (c) {
        r = r - 25000;
        if (r < 0) r = 0;
    }
    return r;
}
```

**2. Kết quả mã nguồn sau khi áp dụng Prompt tối ưu (đã Refactor và sinh Docstring):**
```java
/**
 * Tính toán số tiền thanh toán cuối cùng của đơn hàng trên hệ thống E-commerce sau khi áp dụng chiết khấu 
 * theo hạng thành viên và giảm giá phí vận chuyển.
 * 
 * @param basePrice Tổng tiền nguyên giá của đơn hàng (VND).
 * @param memberTier Hạng thành viên của khách hàng (1: Hạng Silver, 2: Hạng Gold).
 * @param hasFreeship Cờ xác định khách hàng có áp dụng thẻ miễn phí vận chuyển hay không (true: áp dụng, false: không).
 * @return Số tiền cuối cùng mà khách hàng cần thanh toán sau khi trừ các khoản giảm giá.
 */
public double calculateDiscount(double basePrice, int memberTier, boolean hasFreeship) {
    double finalPrice = basePrice;
    
    // Áp dụng giảm giá theo hạng thành viên
    if (memberTier == 1) {
        // Hạng Silver: Giảm 5% tổng tiền đơn hàng
        finalPrice = basePrice * 0.95;
    } else if (memberTier == 2) {
        // Hạng Gold: Giảm 10% tổng tiền đơn hàng
        finalPrice = basePrice * 0.90;
    }
    
    // Áp dụng giảm giá phí vận chuyển nếu khách hàng có thẻ freeship
    if (hasFreeship) {
        // Trừ trực tiếp 25.000 VNĐ phí vận chuyển vào số tiền thanh toán
        finalPrice = finalPrice - 25000;
        
        // Đảm bảo số tiền thanh toán cuối cùng không bao giờ bị âm
        if (finalPrice < 0) {
            finalPrice = 0;
        }
    }
    
    return finalPrice;
}
```
