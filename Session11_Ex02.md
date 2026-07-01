1. Phân tích lỗ hổng của Prompt cũ

Prompt cũ:

"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

Lỗ hổng
Không gán vai trò (Role) cho AI
AI không biết mình đang đóng vai Senior Java Developer, Software Architect hay Business Analyst nên kết quả thường mang tính tổng quát.
Không cung cấp ngữ cảnh nghiệp vụ (Business Context)
AI không biết đây là hàm tính chiết khấu của hệ thống bán hàng.
Không biết ý nghĩa các biến trong domain.
Không map biến
Không chỉ rõ:
b = 1 → Silver Member
b = 2 → Gold Member
c → Voucher Freeship
AI sẽ phải đoán ý nghĩa nên dễ giải thích sai.
Không quy định chuẩn tài liệu
Chỉ nói "thêm comment" nhưng không yêu cầu Javadoc.
Không yêu cầu comment inline cho các đoạn logic phức tạp.
Không quy định định dạng đầu ra
AI có thể chỉ giải thích bằng văn bản mà không trả lại source code hoàn chỉnh.
Không có ràng buộc
AI có thể đổi tên biến.
Có thể thay đổi logic.
Có thể format lại làm khó kiểm tra regression.
2. Prompt tối ưu
# Vai trò (Role)

Bạn là Senior Java Developer và Software Maintenance Engineer có hơn 15 năm kinh nghiệm trong việc bảo trì các hệ thống Java Enterprise.

# Mục tiêu (Goal)

Phân tích chính xác đoạn mã Java được cung cấp, giải thích logic nghiệp vụ và bổ sung đầy đủ tài liệu mã nguồn để đội phát triển hiện tại có thể bảo trì an toàn mà KHÔNG làm thay đổi hành vi của chương trình.

# Ngữ cảnh (Context)

Đây là một hàm tính toán chiết khấu trong hệ thống bán hàng.

Ý nghĩa của các biến như sau:

- a = tổng giá trị đơn hàng (Order Amount)
- b = cấp độ thành viên
    - b = 1 → Silver Member
    - b = 2 → Gold Member
- c = khách hàng có Voucher Freeship hay không
    - true = có voucher freeship
    - false = không có

Đoạn code được viết bởi developer cũ và hoàn toàn không có comment.

# Nhiệm vụ

1. Giải thích chức năng tổng thể của hàm.
2. Giải thích từng bước xử lý.
3. Giữ nguyên toàn bộ logic.
4. KHÔNG được sửa thuật toán.
5. KHÔNG được đổi tên biến.
6. Sinh đầy đủ Javadoc cho class và method.
7. Thêm comment inline cho các đoạn logic khó hiểu.
8. Mapping rõ ý nghĩa nghiệp vụ của từng biến trong phần Javadoc.
9. Nếu phát hiện logic đáng nghi thì ghi chú bằng comment:
   // TODO: Verify business rule
   nhưng vẫn giữ nguyên code.

# Định dạng đầu ra

Trả lời theo đúng thứ tự:

## 1. Giải thích tổng quan

## 2. Phân tích từng bước

## 3. Mã nguồn Java hoàn chỉnh

- Có Javadoc chuẩn.
- Có comment inline.
- Giữ nguyên thuật toán.
- Không rút gọn code.
- Chỉ sử dụng Java code block.
- Không thêm giải thích sau phần code.

Đây là đoạn code:

[ĐOẠN CODE JAVA]
3. Kết quả đầu ra khi chạy Prompt

Ví dụ đoạn code ban đầu:

public class Discount {

    public static double cD(double a, int b, boolean c) {
        double d = a;

        if (b == 1) {
            d = d * 0.95;
        } else if (b == 2) {
            d = d * 0.90;
        }

        if (c) {
            d = d - 30000;
        }

        return d;
    }
}

Kết quả AI sinh:

/**
 * Utility class dùng để tính toán giá trị đơn hàng sau khi áp dụng
 * các chính sách ưu đãi của hệ thống.
 */
public class Discount {

    /**
     * Tính tổng tiền cuối cùng sau khi áp dụng chiết khấu thành viên
     * và Voucher Freeship.
     *
     * <p>Mapping biến nghiệp vụ:</p>
     * <ul>
     *     <li>a = Tổng giá trị đơn hàng (Order Amount)</li>
     *     <li>b = Cấp độ thành viên
     *          <ul>
     *              <li>1 = Silver Member</li>
     *              <li>2 = Gold Member</li>
     *          </ul>
     *     </li>
     *     <li>c = Có Voucher Freeship hay không
     *          <ul>
     *              <li>true = Có voucher</li>
     *              <li>false = Không có voucher</li>
     *          </ul>
     *     </li>
     * </ul>
     *
     * <p>Business Rules:</p>
     * <ul>
     *     <li>Silver Member được giảm 5% giá trị đơn hàng.</li>
     *     <li>Gold Member được giảm 10% giá trị đơn hàng.</li>
     *     <li>Nếu có Voucher Freeship thì giảm thêm 30.000 VNĐ.</li>
     * </ul>
     *
     * @param a Tổng giá trị đơn hàng.
     * @param b Cấp độ thành viên.
     * @param c Trạng thái Voucher Freeship.
     * @return Giá trị đơn hàng sau khi áp dụng toàn bộ ưu đãi.
     */
    public static double cD(double a, int b, boolean c) {

        // Khởi tạo số tiền sẽ được tính toán sau các chính sách ưu đãi.
        double d = a;

        // Kiểm tra cấp độ thành viên để áp dụng mức chiết khấu tương ứng.
        if (b == 1) {
            // Silver Member được giảm 5%.
            d = d * 0.95;
        } else if (b == 2) {
            // Gold Member được giảm 10%.
            d = d * 0.90;
        }

        // TODO: Verify business rule
        // Áp dụng giảm trực tiếp 30.000 VNĐ nếu khách hàng có Voucher Freeship.
        if (c) {
            d = d - 30000;
        }

        // Trả về số tiền cuối cùng sau khi áp dụng các chương trình ưu đãi.
        return d;
    }
}

Đoạn kết quả trên đáp ứng đầy đủ các yêu cầu:

Phân tích lỗ hổng của prompt cũ.
Prompt tối ưu có đủ Vai trò (Role), Mục tiêu (Goal), Ngữ cảnh (Context), Ràng buộc (Constraints), Định dạng đầu ra (Output Format).
Kết quả AI bao gồm Javadoc chuẩn, mapping biến nghiệp vụ, comment inline, và giữ nguyên logic của mã nguồn.