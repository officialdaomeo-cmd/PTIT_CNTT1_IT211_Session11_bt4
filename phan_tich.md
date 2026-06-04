# PHÂN TÍCH: TÁC ĐỘNG CỦA CÁC LOẠI ĐỘ PHỦ MÃ NGUỒN

## PHẦN 1 - PHÂN TÍCH LOGIC

## 1. Vì sao Line Coverage cao nhưng vẫn có nhiều bug logic?

Line Coverage là chỉ số cho biết có bao nhiêu dòng code đã được chạy trong quá trình kiểm thử. Ví dụ, nếu dự án có 1000 dòng code và test đã chạy qua 900 dòng, hệ thống báo Line Coverage là 90%.

Tuy nhiên, Line Coverage cao không có nghĩa là logic đã được kiểm thử đầy đủ. Một dòng code có thể được chạy, nhưng các trường hợp khác nhau trong dòng đó hoặc các nhánh logic khác nhau vẫn chưa được kiểm thử.

Ví dụ, một hàm có câu lệnh `if`:

```java
if (orderTotal >= 1000000) {
    discount = 10;
}
```

Nếu test chỉ kiểm tra trường hợp `orderTotal = 1500000`, thì dòng `if` đã được chạy và Line Coverage có thể tăng. Nhưng trường hợp `orderTotal < 1000000` chưa được kiểm tra. Khi đó, hệ thống chưa biết logic khi không được giảm giá có đúng hay không.

Vì vậy, Line Coverage cao vẫn có thể bỏ sót nhiều lỗi như:

* Chưa kiểm thử nhánh `else`.
* Chưa kiểm thử trường hợp dữ liệu không hợp lệ.
* Chưa kiểm thử giá trị biên như `0`, `null`, số âm, giá trị đúng bằng ngưỡng.
* Chưa kiểm thử trường hợp exception.
* Chưa kiểm thử đầy đủ các nhánh trong `switch-case`.
* Chưa kiểm thử vòng lặp khi danh sách rỗng, một phần tử hoặc nhiều phần tử.

Do đó, một dự án có 90% Line Coverage vẫn có thể có bug logic nếu các test chỉ chạy qua dòng code mà không kiểm tra đầy đủ các đường đi nghiệp vụ.

---

## 2. Phân biệt Line Coverage và Branch Coverage

## 2.1. Line Coverage là gì?

Line Coverage đo tỷ lệ dòng code đã được thực thi khi chạy test.

Công thức đơn giản:

```text
Line Coverage = Số dòng đã chạy / Tổng số dòng có thể chạy
```

Ví dụ:

```java
public int calculateDiscount(int total) {
    int discount = 0;
    if (total >= 1000000) {
        discount = 10;
    }
    return discount;
}
```

Nếu test chạy với `total = 1500000`, các dòng trong hàm đều được chạy. Line Coverage có thể rất cao.

Nhưng test chưa kiểm tra trường hợp `total < 1000000`.

---

## 2.2. Branch Coverage là gì?

Branch Coverage đo tỷ lệ các nhánh logic đã được kiểm thử.

Các nhánh thường xuất hiện trong:

* `if / else`
* `switch / case`
* toán tử điều kiện `? :`
* vòng lặp `for`, `while`
* khối `try / catch`
* điều kiện logic phức tạp như `&&`, `||`

Công thức đơn giản:

```text
Branch Coverage = Số nhánh đã kiểm thử / Tổng số nhánh có thể xảy ra
```

Với ví dụ:

```java
if (total >= 1000000) {
    discount = 10;
}
```

Có ít nhất 2 nhánh:

```text
Nhánh 1: total >= 1000000 là true
Nhánh 2: total >= 1000000 là false
```

Nếu test chỉ kiểm tra `total = 1500000`, mới chỉ kiểm thử nhánh `true`. Nhánh `false` chưa được kiểm thử.

---

## 3. Vì sao Branch Coverage quan trọng hơn trong việc tìm bug logic?

Branch Coverage quan trọng vì lỗi logic thường nằm ở các tình huống rẽ nhánh.

Trong hệ thống quản lý đơn hàng, các nghiệp vụ thường có nhiều điều kiện:

* Nếu đơn hàng đã thanh toán thì không cho thanh toán lại.
* Nếu tồn kho không đủ thì không cho đặt hàng.
* Nếu mã giảm giá hết hạn thì báo lỗi.
* Nếu người dùng không có quyền thì từ chối thao tác.
* Nếu phương thức thanh toán lỗi thì rollback đơn hàng.

Nếu test chỉ chạy qua các dòng code trong trường hợp thành công, Line Coverage vẫn có thể cao. Nhưng các nhánh lỗi lại chưa được kiểm tra.

Branch Coverage giúp phát hiện những lỗ hổng như:

* Chỉ test đơn hàng hợp lệ, chưa test đơn hàng không tồn tại.
* Chỉ test thanh toán thành công, chưa test thanh toán thất bại.
* Chỉ test người dùng đủ tiền, chưa test người dùng không đủ tiền.
* Chỉ test mã giảm giá hợp lệ, chưa test mã hết hạn.
* Chỉ test danh sách có dữ liệu, chưa test danh sách rỗng.

Vì vậy, để giảm số lỗi nghiêm trọng trên staging, nhóm QA không nên chỉ nhìn vào Line Coverage. Cần theo dõi thêm Branch Coverage để đảm bảo các đường đi logic quan trọng đều được kiểm thử.

---

## 4. Ví dụ 1: Line Coverage cao nhưng Branch Coverage thấp với if không có else

### Mã nguồn minh họa

```java
public class DiscountService {

    public double calculateFinalPrice(double totalAmount) {
        double discount = 0;

        if (totalAmount >= 1_000_000) {
            discount = totalAmount * 0.1;
        }

        return totalAmount - discount;
    }
}
```

### Test hiện tại

```java
@Test
void shouldApplyDiscountWhenTotalAmountGreaterThanOneMillion() {
    DiscountService service = new DiscountService();

    double result = service.calculateFinalPrice(1_500_000);

    assertEquals(1_350_000, result);
}
```

### Vì sao Line Coverage cao?

Test với `totalAmount = 1_500_000` làm cho các dòng sau đều được chạy:

```java
double discount = 0;
if (totalAmount >= 1_000_000) {
    discount = totalAmount * 0.1;
}
return totalAmount - discount;
```

Vì vậy, công cụ đo coverage có thể báo Line Coverage rất cao, thậm chí 100% cho hàm này.

### Thiếu sót của Line Coverage

Line Coverage không cho biết rằng nhánh `false` của điều kiện chưa được kiểm thử:

```java
totalAmount < 1_000_000
```

Nếu code có lỗi ở trường hợp không được giảm giá, test hiện tại không phát hiện được.

Ví dụ, nếu lập trình viên viết sai điều kiện thành:

```java
if (totalAmount > 1_000_000)
```

thì đơn hàng đúng bằng `1_000_000` sẽ không được giảm giá, trong khi nghiệp vụ có thể yêu cầu từ `1_000_000` trở lên được giảm.

### Branch Coverage sẽ phát hiện thế nào?

Branch Coverage sẽ báo rằng mới chỉ kiểm thử nhánh `true`:

```text
totalAmount >= 1_000_000 là true
```

Nhưng chưa kiểm thử nhánh `false`:

```text
totalAmount >= 1_000_000 là false
```

Cần bổ sung test:

```java
@Test
void shouldNotApplyDiscountWhenTotalAmountLessThanOneMillion() {
    DiscountService service = new DiscountService();

    double result = service.calculateFinalPrice(900_000);

    assertEquals(900_000, result);
}
```

Và nên thêm test biên:

```java
@Test
void shouldApplyDiscountWhenTotalAmountExactlyOneMillion() {
    DiscountService service = new DiscountService();

    double result = service.calculateFinalPrice(1_000_000);

    assertEquals(900_000, result);
}
```

---

## 5. Ví dụ 2: Line Coverage cao nhưng chưa kiểm thử đầy đủ nhánh lỗi

### Mã nguồn minh họa

```java
public class OrderService {

    public String payOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order must not be null");
        }

        if ("PAID".equals(order.getStatus())) {
            return "Order already paid";
        }

        order.setStatus("PAID");
        return "Payment successful";
    }
}
```

### Test hiện tại

```java
@Test
void shouldPayPendingOrderSuccessfully() {
    OrderService service = new OrderService();
    Order order = new Order("PENDING");

    String result = service.payOrder(order);

    assertEquals("Payment successful", result);
    assertEquals("PAID", order.getStatus());
}
```

### Vì sao Line Coverage có thể cao?

Test này chạy qua các dòng chính của hàm:

```java
if (order == null) { ... }
if ("PAID".equals(order.getStatus())) { ... }
order.setStatus("PAID");
return "Payment successful";
```

Các dòng điều kiện `if` được chạm tới, nên Line Coverage có thể tăng.

### Thiếu sót của Line Coverage

Mặc dù dòng `if (order == null)` đã được chạy, nhưng nhánh ném exception chưa được kiểm thử.

Mặc dù dòng `if ("PAID".equals(order.getStatus()))` đã được chạy, nhưng nhánh đơn hàng đã thanh toán cũng chưa được kiểm thử.

Như vậy, test hiện tại chỉ kiểm tra happy path:

```text
Order PENDING → thanh toán thành công
```

Nhưng chưa kiểm tra unhappy path:

```text
Order null → phải ném lỗi
Order PAID → không được thanh toán lại
```

Nếu hệ thống không xử lý đúng các nhánh này, lỗi vẫn có thể lọt lên staging.

### Branch Coverage sẽ phát hiện thế nào?

Branch Coverage sẽ báo còn thiếu các nhánh:

```text
order == null là true
order.getStatus() == "PAID" là true
```

Cần bổ sung test:

```java
@Test
void shouldThrowExceptionWhenOrderIsNull() {
    OrderService service = new OrderService();

    assertThrows(IllegalArgumentException.class, () -> {
        service.payOrder(null);
    });
}
```

Và:

```java
@Test
void shouldNotPayAgainWhenOrderAlreadyPaid() {
    OrderService service = new OrderService();
    Order order = new Order("PAID");

    String result = service.payOrder(order);

    assertEquals("Order already paid", result);
    assertEquals("PAID", order.getStatus());
}
```

Nhờ các test này, bộ test không chỉ chạy qua dòng code mà còn kiểm tra đầy đủ các nhánh nghiệp vụ.

---

## 6. Kết luận

Line Coverage là chỉ số hữu ích, nhưng không đủ để đánh giá chất lượng kiểm thử. Một dự án có 90% Line Coverage vẫn có thể chứa nhiều bug logic nếu các test chỉ tập trung vào happy path.

Branch Coverage quan trọng hơn trong việc phát hiện lỗi logic vì nó buộc đội phát triển phải kiểm thử đầy đủ các nhánh xử lý như:

* Điều kiện đúng và sai.
* Trường hợp thành công và thất bại.
* Dữ liệu hợp lệ và không hợp lệ.
* Các nhánh `if / else`.
* Các nhánh `switch-case`.
* Các khối `try / catch`.

Để đạt mục tiêu ít hơn 2 lỗi nghiêm trọng mỗi tháng trên staging, dự án nên kết hợp nhiều chỉ số:

```text
Line Coverage + Branch Coverage + Test case nghiệp vụ + Test giá trị biên
```

Trong đó, Branch Coverage cần được theo dõi chặt chẽ hơn đối với các chức năng quan trọng như quản lý đơn hàng, thanh toán, tồn kho, mã giảm giá và phân quyền.

