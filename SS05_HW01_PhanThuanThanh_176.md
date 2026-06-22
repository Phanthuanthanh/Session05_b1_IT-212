# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

**Đáp án lựa chọn:** Phương án B

---

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B là một prompt xuất sắc vì nó kết hợp hoàn hảo giữa **Cấu trúc 5 thành phần** và kỹ thuật **Chain-of-thought (CoT - Suy luận theo các bước)** để giải quyết một bài toán nghiệp vụ phức tạp:

* **Áp dụng Chain-of-thought (CoT):** Việc tính thuế lũy tiến rất dễ sai sót ở các điểm giao cắt giữa các bậc. Bằng cách ép AI "Đừng viết code ngay" mà phải đi qua 4 bước: (1) Phân tích công thức -> (2) Liệt kê các bậc -> (3) Dry-run (chạy thử bằng tay nghiệm thu kết quả) -> (4) Viết code, chúng ta buộc mô hình phải thiết lập một luồng tư duy logic mạch lạc. Các con số được nháp ra trước sẽ làm căn cứ để sinh ra mã nguồn chính xác tuyệt đối.
* **Role (Vai trò):** *"Java Developer chuyên nghiệp kiêm chuyên gia tài chính"* - Kích hoạt tư duy cẩn trọng với các bài toán liên quan đến tiền tệ.
* **Context & Constraint (Ngữ cảnh & Ràng buộc):** Cung cấp sẵn các con số cụ thể (11M, 4.4M, biểu thuế 7 bậc). Điều này triệt tiêu hoàn toàn rủi ro AI bị "ảo giác" (hallucination) và tự bịa ra các mức thuế cũ hoặc sai lệch. Ràng buộc sử dụng `BigDecimal` là một quyết định kỹ thuật sống còn để tránh sai số dấu phẩy động (`double/float`) trong lập trình tài chính.
* **Format (Định dạng):** Quy định rõ ràng quy trình xuất kết quả (phân tích trước, code sau).

---

### 2. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Quá mơ hồ - Zero-shot):** Prompt này phó mặc hoàn toàn cho AI. AI có thể sử dụng các mức thuế cũ đã hết hiệu lực, sử dụng kiểu dữ liệu `double` (gây sai số làm tròn), và trả về một đoạn code khó kiểm chứng do không có phần giải thích logic các bậc thuế.
* **Phương án C (Lạm dụng công nghệ / Định hướng sai lệch):** Thuế lũy tiến là một bài toán tính toán **tuần tự** (phần thu nhập vượt bậc dưới mới bị tính thuế ở bậc trên). Việc ép AI sử dụng "Java Stream API song song" (Parallel Streams) cho một phép tính có tính phụ thuộc tuần tự là hoàn toàn vô lý về mặt toán học và kiến trúc. Điều này sẽ khiến AI bị bối rối, sinh ra mã nguồn cồng kềnh, sai logic và thậm chí chạy chậm hơn do chi phí overhead của việc tạo luồng ảo (Thread).

---

### 3. Mã nguồn Java sinh ra từ Phương án B (Áp dụng BigDecimal)

Dưới đây là mã nguồn Java chuẩn mực được sinh ra sau khi AI đã thực hiện phân tích CoT:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    // Các hằng số giảm trừ (VND)
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    // Các mốc thuế lũy tiến (VND)
    private static final BigDecimal BRACKET_1 = new BigDecimal("5000000");
    private static final BigDecimal BRACKET_2 = new BigDecimal("10000000");
    private static final BigDecimal BRACKET_3 = new BigDecimal("18000000");
    private static final BigDecimal BRACKET_4 = new BigDecimal("32000000");
    private static final BigDecimal BRACKET_5 = new BigDecimal("52000000");
    private static final BigDecimal BRACKET_6 = new BigDecimal("80000000");

    // Các mức thuế suất tương ứng
    private static final BigDecimal RATE_1 = new BigDecimal("0.05");
    private static final BigDecimal RATE_2 = new BigDecimal("0.10");
    private static final BigDecimal RATE_3 = new BigDecimal("0.15");
    private static final BigDecimal RATE_4 = new BigDecimal("0.20");
    private static final BigDecimal RATE_5 = new BigDecimal("0.25");
    private static final BigDecimal RATE_6 = new BigDecimal("0.30");
    private static final BigDecimal RATE_7 = new BigDecimal("0.35");

    /**
     * Tính thuế TNCN lũy tiến
     *
     * @param grossIncome Tổng thu nhập (VND)
     * @param dependents  Số người phụ thuộc
     * @param hasInsurance Có trừ bảo hiểm bắt buộc (10.5%) hay không
     * @return Số tiền thuế phải nộp (VND)
     */
    public static BigDecimal calculateTax(BigDecimal grossIncome, int dependents, boolean hasInsurance) {
        // 1. Tính các khoản giảm trừ
        BigDecimal totalDeductions = PERSONAL_DEDUCTION;
        
        BigDecimal dependentsTotal = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));
        totalDeductions = totalDeductions.add(dependentsTotal);

        if (hasInsurance) {
            BigDecimal insuranceAmount = grossIncome.multiply(INSURANCE_RATE);
            totalDeductions = totalDeductions.add(insuranceAmount);
        }

        // 2. Tính thu nhập tính thuế (Taxable Income)
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);

        // Nếu thu nhập tính thuế <= 0 thì không phải nộp thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // 3. Tính thuế theo biểu lũy tiến từng phần
        BigDecimal totalTax = BigDecimal.ZERO;

        // Bậc 1: Từ 0 đến 5M (5%)
        BigDecimal b1 = taxableIncome.min(BRACKET_1);
        totalTax = totalTax.add(b1.multiply(RATE_1));

        // Bậc 2: Trên 5M đến 10M (10%)
        if (taxableIncome.compareTo(BRACKET_1) > 0) {
            BigDecimal b2 = taxableIncome.min(BRACKET_2).subtract(BRACKET_1);
            totalTax = totalTax.add(b2.multiply(RATE_2));
        }

        // Bậc 3: Trên 10M đến 18M (15%)
        if (taxableIncome.compareTo(BRACKET_2) > 0) {
            BigDecimal b3 = taxableIncome.min(BRACKET_3).subtract(BRACKET_2);
            totalTax = totalTax.add(b3.multiply(RATE_3));
        }

        // Bậc 4: Trên 18M đến 32M (20%)
        if (taxableIncome.compareTo(BRACKET_3) > 0) {
            BigDecimal b4 = taxableIncome.min(BRACKET_4).subtract(BRACKET_3);
            totalTax = totalTax.add(b4.multiply(RATE_4));
        }

        // Bậc 5: Trên 32M đến 52M (25%)
        if (taxableIncome.compareTo(BRACKET_4) > 0) {
            BigDecimal b5 = taxableIncome.min(BRACKET_5).subtract(BRACKET_4);
            totalTax = totalTax.add(b5.multiply(RATE_5));
        }

        // Bậc 6: Trên 52M đến 80M (30%)
        if (taxableIncome.compareTo(BRACKET_5) > 0) {
            BigDecimal b6 = taxableIncome.min(BRACKET_6).subtract(BRACKET_5);
            totalTax = totalTax.add(b6.multiply(RATE_6));
        }

        // Bậc 7: Trên 80M (35%)
        if (taxableIncome.compareTo(BRACKET_6) > 0) {
            BigDecimal b7 = taxableIncome.subtract(BRACKET_6);
            totalTax = totalTax.add(b7.multiply(RATE_7));
        }

        // Làm tròn kết quả
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }
}