BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch
Refinement Process - Robustness & Logging
1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu
Đoạn code ban đầu:

public class OrderPlacementService {

    private InventoryRepository inventoryRepository;

    private PaymentGateway paymentGateway;

    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
Đoạn code trên có thể “chạy được” trong trường hợp đơn giản, nhưng rất nguy hiểm nếu đưa vào môi trường Production vì chứa nhiều lỗi nghiêm trọng về an toàn dữ liệu, kiểm soát giao dịch và khả năng bảo trì.

1.1. Không kiểm tra dữ liệu đầu vào
Hàm placeOrder(Order order) không kiểm tra order có bị null hay không. Nếu order == null, chương trình sẽ phát sinh NullPointerException khi gọi order.getItems().

Ngoài ra, code cũng không kiểm tra:

Danh sách sản phẩm trong đơn hàng có rỗng hay không.
productId có hợp lệ hay không.
quantity có lớn hơn 0 hay không.
customerId có tồn tại hay không.
totalAmount có hợp lệ hay không.
Trong hệ thống thương mại điện tử, dữ liệu đầu vào sai có thể gây lỗi runtime, sai lệch tồn kho hoặc tạo đơn hàng không hợp lệ.

1.2. Không kiểm tra sản phẩm có tồn tại hay không
Dòng code:

Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
Nếu không tìm thấy sản phẩm, biến product sẽ bằng null. Sau đó dòng:

product.setStock(product.getStock() - item.getQuantity());
sẽ gây NullPointerException.

Lỗi này không có thông báo nghiệp vụ rõ ràng, khiến việc debug và xử lý phía client rất khó khăn.

1.3. Không kiểm tra số lượng tồn kho
Code hiện tại trừ kho trực tiếp:

product.setStock(product.getStock() - item.getQuantity());
Nhưng không kiểm tra:

Sản phẩm còn hàng hay không.
Số lượng mua có vượt quá số lượng tồn kho hay không.
Nếu khách mua 10 sản phẩm nhưng kho chỉ còn 3, hệ thống vẫn cho trừ và tạo ra tồn kho âm. Đây là lỗi rất nghiêm trọng trong các hệ thống bán hàng.

1.4. Không có quản lý giao dịch @Transactional
Quy trình đặt hàng gồm nhiều thao tác liên quan đến dữ liệu:

Kiểm tra và trừ tồn kho.
Gọi cổng thanh toán.
Lưu đơn hàng.
Các thao tác này phải được xử lý như một giao dịch thống nhất. Nếu một bước thất bại, toàn bộ thay đổi trước đó phải được rollback.

Ví dụ: nếu hệ thống đã trừ kho xong nhưng cổng thanh toán thất bại, số lượng tồn kho phải được khôi phục. Code hiện tại không có @Transactional, nên có nguy cơ dữ liệu bị sai lệch.

1.5. Không xử lý lỗi từ Payment Gateway
Dòng code:

paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
có thể thất bại vì nhiều lý do:

Thẻ không đủ tiền.
Cổng thanh toán timeout.
Lỗi kết nối mạng.
Gateway trả về trạng thái thất bại.
Code hiện tại không bắt lỗi và không chuyển lỗi thành exception nghiệp vụ như PaymentFailedException. Điều này làm cho tầng Controller hoặc client không biết chính xác nguyên nhân đặt hàng thất bại.

1.6. Không có logging
Code không ghi log bất kỳ bước nào. Trong môi trường Production, nếu lỗi xảy ra, đội kỹ thuật sẽ rất khó truy vết:

Đơn hàng nào bị lỗi?
Khách hàng nào thực hiện giao dịch?
Sản phẩm nào bị thiếu hàng?
Thanh toán thất bại ở bước nào?
Với nghiệp vụ đặt hàng và thanh toán, logging là yêu cầu bắt buộc để hỗ trợ giám sát, debug và audit.

1.7. Khó bảo trì và mở rộng
Code hiện tại gộp quá nhiều logic trong một phương thức:

Validate đơn hàng.
Kiểm tra tồn kho.
Trừ kho.
Gọi thanh toán.
Lưu đơn hàng.
Việc thiếu chia nhỏ logic khiến code khó đọc, khó test và khó mở rộng khi cần thêm các tính năng như voucher, hoàn tiền, giữ hàng tạm thời hoặc retry payment.

2. Chuỗi Prompt Cải tiến đầu ra gồm 3 vòng
Vòng 1 - Robustness
Prompt vòng 1
Bạn là một Senior Java Backend Developer chuyên xây dựng hệ thống thương mại điện tử bằng Spring Boot.

Tôi có đoạn code xử lý đặt hàng như sau:

[Đặt đoạn code OrderPlacementService ban đầu vào đây]

Nhiệm vụ của bạn ở vòng 1 là cải thiện độ an toàn dữ liệu và khả năng chống lỗi của đoạn code.

Yêu cầu cụ thể:
1. Kiểm tra dữ liệu đầu vào:
   - Order không được null.
   - Danh sách OrderItem không được null hoặc rỗng.
   - CustomerId không được null.
   - TotalAmount không được null và không được âm.
   - ProductId trong từng OrderItem không được null.
   - Quantity phải lớn hơn 0.
2. Khi không tìm thấy sản phẩm, hãy ném ProductNotFoundException.
3. Kiểm tra số lượng tồn kho:
   - Nếu sản phẩm hết hàng hoặc số lượng mua vượt quá tồn kho, hãy ném OutOfStockException.
4. Bắt lỗi phát sinh từ PaymentGateway:
   - Nếu thanh toán thất bại, hãy ném PaymentFailedException.
5. Không cần thêm @Transactional hoặc logging ở vòng này.
6. Viết lại class OrderPlacementService rõ ràng, dễ hiểu.
7. Tạo các custom exception cần thiết.

Đầu ra mong muốn:
- Phân tích ngắn các lỗi đã sửa.
- Mã nguồn Java đã cải thiện ở vòng Robustness.
Ý nghĩa của vòng 1
Vòng 1 tập trung vào khả năng chống lỗi. Mục tiêu là không để hệ thống xử lý dữ liệu sai, không để tồn kho âm và không để lỗi runtime mơ hồ như NullPointerException xảy ra trong nghiệp vụ đặt hàng.

Vòng 2 - Maintainability & Clean Code
Prompt vòng 2
Dựa trên phiên bản OrderPlacementService đã cải thiện ở vòng 1, hãy tiếp tục refactor để đạt chuẩn Production-ready trong Spring Boot.

Yêu cầu cải tiến ở vòng 2:
1. Thêm annotation @Service cho class service.
2. Thêm @Transactional cho phương thức placeOrder để đảm bảo tính ACID, đặc biệt là Atomicity:
   - Nếu thanh toán thất bại, toàn bộ thay đổi liên quan đến tồn kho và đơn hàng phải được rollback.
   - Nếu lưu đơn hàng thất bại, các thay đổi trước đó cũng phải rollback.
3. Tích hợp Lombok:
   - Dùng @RequiredArgsConstructor để inject dependency qua constructor.
   - Dùng @Slf4j để ghi log.
4. Ghi log chuyên nghiệp:
   - INFO khi bắt đầu xử lý đơn hàng.
   - INFO khi kiểm tra từng sản phẩm.
   - INFO khi thanh toán thành công.
   - INFO khi lưu đơn hàng thành công.
   - ERROR khi xảy ra lỗi thiếu hàng, lỗi thanh toán hoặc lỗi hệ thống.
5. Tách logic thành các private method nhỏ:
   - validateOrder(order)
   - validateAndGetProducts(order)
   - chargePayment(order)
   - reduceInventory(order, products)
6. Code phải rõ ràng, dễ đọc, dễ bảo trì.

Đầu ra mong muốn:
- Giải thích ngắn vì sao @Transactional quan trọng trong nghiệp vụ đặt hàng.
- Mã nguồn Java OrderPlacementService đã refactor với Lombok, @Slf4j và @Transactional.
Ý nghĩa của vòng 2
Vòng 2 tập trung vào khả năng bảo trì và chuẩn hóa code. Việc dùng @Transactional giúp đảm bảo nếu một bước trong quy trình thất bại thì dữ liệu không bị cập nhật một nửa. Logging giúp đội kỹ thuật theo dõi được toàn bộ luồng xử lý trong Production.

Vòng 3 - Context-specific Tuning
Prompt vòng 3
Dựa trên phiên bản OrderPlacementService đã refactor ở vòng 2, hãy tiếp tục tinh chỉnh theo ngữ cảnh nghiệp vụ thực tế của hệ thống SpeedyCart.

Yêu cầu ở vòng 3:
1. Phương thức placeOrder không trả về void nữa, mà phải trả về OrderPlacementResult.
2. OrderPlacementResult cần chứa các thông tin:
   - orderId
   - customerId
   - status
   - message
   - totalAmount
3. Nếu đặt hàng thành công, status là SUCCESS.
4. Nếu thất bại do thiếu hàng, ném OutOfStockException.
5. Nếu thất bại do thanh toán, ném PaymentFailedException.
6. Viết JUnit Test sử dụng JUnit 5 và Mockito.
7. Test case bắt buộc:
   - Kịch bản thanh toán thất bại.
   - Mock InventoryRepository trả về sản phẩm còn đủ hàng.
   - Mock PaymentGateway ném lỗi khi charge.
   - Kiểm tra PaymentFailedException được ném ra.
   - Kiểm tra OrderRepository không được gọi save.
   - Kiểm tra InventoryRepository không lưu thay đổi tồn kho khi thanh toán thất bại.
   - Kiểm tra stock của product không bị thay đổi trong unit test.
8. Ghi rõ trong comment rằng Mockito unit test kiểm tra luồng service không mutate dữ liệu khi payment thất bại; còn rollback transaction thật sự nên được kiểm thử thêm bằng integration test.

Đầu ra mong muốn:
- Toàn bộ mã nguồn Java hoàn chỉnh gồm:
  - OrderPlacementService
  - OrderPlacementResult
  - Custom exceptions
  - Các interface repository/gateway tối thiểu để code dễ hiểu
  - JUnit Test class dùng Mockito
- Mã nguồn đặt trong khối code markdown.
Ý nghĩa của vòng 3
Vòng 3 điều chỉnh code theo bối cảnh thực tế của hệ thống. Thay vì chỉ xử lý xong rồi không trả về gì, service cần trả về kết quả chuẩn để các tầng Controller hoặc API có thể phản hồi cho client. Ngoài ra, test case giúp chứng minh luồng xử lý thanh toán thất bại được kiểm soát đúng.

3. Minh chứng chạy thực tế - Text log phản hồi của AI ở lượt cuối cùng
Dưới đây là phần phản hồi giả lập của AI sau khi nhận Prompt vòng 3.

AI Response Log
Phân tích logic cải tiến cuối cùng
Để xử lý đặt hàng an toàn hơn, ta cần đảm bảo quy trình đặt hàng không làm thay đổi tồn kho nếu thanh toán thất bại. Trong hệ thống thực tế, @Transactional giúp rollback toàn bộ các thay đổi trong database nếu exception xảy ra trong transaction.

Tuy nhiên, với unit test dùng Mockito, transaction thật không được kích hoạt như khi chạy trong Spring Container. Vì vậy, để test dễ kiểm chứng hơn, service sẽ được thiết kế theo hướng:

Validate dữ liệu đơn hàng.
Lấy và kiểm tra sản phẩm trong kho.
Gọi Payment Gateway trước khi trừ kho.
Nếu thanh toán thành công, mới trừ kho và lưu đơn hàng.
Nếu thanh toán thất bại, ném PaymentFailedException, không lưu đơn hàng và không mutate stock trong unit test.
Cách thiết kế này vừa phù hợp với kiểm thử unit test bằng Mockito, vừa vẫn có @Transactional để bảo vệ dữ liệu trong môi trường Spring Boot thực tế.

Mã nguồn Java hoàn chỉnh
package com.speedycart.order;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import lombok.Setter;
import lombok.extern.slf4j.Slf4j;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        try {
            validateOrder(order);

            log.info("Start placing order. customerId={}, totalAmount={}",
                    order.getCustomerId(), order.getTotalAmount());

            Map<Long, Product> productMap = validateAndGetProducts(order);

            chargePayment(order);

            reduceInventory(order, productMap);

            Order savedOrder = orderRepository.save(order);

            log.info("Order placed successfully. orderId={}, customerId={}",
                    savedOrder.getId(), savedOrder.getCustomerId());

            return new OrderPlacementResult(
                    savedOrder.getId(),
                    savedOrder.getCustomerId(),
                    "SUCCESS",
                    "Order placed successfully",
                    savedOrder.getTotalAmount()
            );
        } catch (OutOfStockException | PaymentFailedException ex) {
            log.error("Failed to place order. reason={}", ex.getMessage(), ex);
            throw ex;
        } catch (Exception ex) {
            log.error("Unexpected error while placing order", ex);
            throw new OrderPlacementException("Unexpected error while placing order", ex);
        }
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new InvalidOrderException("Order must not be null");
        }

        if (order.getCustomerId() == null) {
            throw new InvalidOrderException("Customer ID must not be null");
        }

        if (order.getTotalAmount() == null || order.getTotalAmount().compareTo(BigDecimal.ZERO) < 0) {
            throw new InvalidOrderException("Total amount must not be null or negative");
        }

        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new InvalidOrderException("Order items must not be null or empty");
        }

        for (OrderItem item : order.getItems()) {
            if (item == null) {
                throw new InvalidOrderException("Order item must not be null");
            }

            if (item.getProductId() == null) {
                throw new InvalidOrderException("Product ID must not be null");
            }

            if (item.getQuantity() <= 0) {
                throw new InvalidOrderException("Quantity must be greater than zero");
            }
        }
    }

    private Map<Long, Product> validateAndGetProducts(Order order) {
        Map<Long, Product> productMap = new HashMap<>();

        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new ProductNotFoundException(
                            "Product not found. productId=" + item.getProductId()
                    ));

            log.info("Checking inventory. productId={}, requestedQuantity={}, currentStock={}",
                    item.getProductId(), item.getQuantity(), product.getStock());

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException(
                        "Not enough stock for productId=" + item.getProductId()
                                + ", requested=" + item.getQuantity()
                                + ", available=" + product.getStock()
                );
            }

            productMap.put(item.getProductId(), product);
        }

        return productMap;
    }

    private void chargePayment(Order order) {
        try {
            log.info("Charging payment. customerId={}, amount={}",
                    order.getCustomerId(), order.getTotalAmount());

            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

            log.info("Payment charged successfully. customerId={}", order.getCustomerId());
        } catch (Exception ex) {
            throw new PaymentFailedException("Payment failed for customerId=" + order.getCustomerId(), ex);
        }
    }

    private void reduceInventory(Order order, Map<Long, Product> productMap) {
        for (OrderItem item : order.getItems()) {
            Product product = productMap.get(item.getProductId());
            int newStock = product.getStock() - item.getQuantity();

            product.setStock(newStock);
            inventoryRepository.save(product);

            log.info("Inventory reduced. productId={}, newStock={}",
                    product.getId(), product.getStock());
        }
    }
}

@Getter
@AllArgsConstructor
class OrderPlacementResult {
    private Long orderId;
    private Long customerId;
    private String status;
    private String message;
    private BigDecimal totalAmount;
}

interface InventoryRepository {
    Optional<Product> findById(Long id);
    Product save(Product product);
}

interface OrderRepository {
    Order save(Order order);
}

interface PaymentGateway {
    void charge(Long customerId, BigDecimal amount);
}

@Getter
@Setter
@AllArgsConstructor
class Product {
    private Long id;
    private int stock;
}

@Getter
@Setter
@AllArgsConstructor
class OrderItem {
    private Long productId;
    private int quantity;
}

@Getter
@Setter
@AllArgsConstructor
class Order {
    private Long id;
    private Long customerId;
    private List<OrderItem> items;
    private BigDecimal totalAmount;
}

class InvalidOrderException extends RuntimeException {
    public InvalidOrderException(String message) {
        super(message);
    }
}

class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message);
    }
}

class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}

class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

class OrderPlacementException extends RuntimeException {
    public OrderPlacementException(String message, Throwable cause) {
        super(message, cause);
    }
}

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Product product;
    private Order order;

    @BeforeEach
    void setUp() {
        product = new Product(1001L, 10);

        OrderItem item = new OrderItem(1001L, 2);

        order = new Order(
                5001L,
                2001L,
                List.of(item),
                new BigDecimal("350000")
        );
    }

    @Test
    void placeOrder_ShouldThrowPaymentFailedException_AndNotReduceInventory_WhenPaymentFails() {
        // Arrange
        when(inventoryRepository.findById(1001L)).thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Payment gateway timeout"))
                .when(paymentGateway)
                .charge(order.getCustomerId(), order.getTotalAmount());

        int originalStock = product.getStock();

        // Act & Assert
        assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        // Vì payment thất bại trước khi reduceInventory được gọi,
        // stock trong unit test không bị mutate.
        assertEquals(originalStock, product.getStock());

        // Không lưu thay đổi tồn kho khi thanh toán thất bại.
        verify(inventoryRepository, never()).save(any(Product.class));

        // Không lưu đơn hàng khi thanh toán thất bại.
        verify(orderRepository, never()).save(any(Order.class));
    }
}
4. Kết luận
Chuỗi Refinement Chain gồm 3 vòng giúp cải tiến đoạn code theo từng lớp chất lượng:

Vòng 1 giúp code an toàn hơn bằng cách bổ sung validation và custom exception.
Vòng 2 giúp code đạt chuẩn Spring Boot Production-ready với @Transactional, Lombok và logging.
Vòng 3 tinh chỉnh theo ngữ cảnh thực tế bằng cách trả về OrderPlacementResult và bổ sung test case Mockito cho kịch bản thanh toán thất bại.
Cách làm này hiệu quả hơn việc yêu cầu AI “viết lại code tốt hơn” trong một lần, vì mỗi vòng prompt có mục tiêu rõ ràng, giúp đầu ra được gọt giũa dần và giảm nguy cơ bỏ sót yêu cầu quan trọng.