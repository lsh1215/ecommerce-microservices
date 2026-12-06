# 데이터 설계

**범위** : 아래 ERD는 재고와 기본 배송지의 스키마 변경안을 포함한다. 각 BC는 독립된 MySQL 스키마를 사용한다. 다른 BC의 데이터는 식별자 또는 주문 시점의 스냅샷으로 보관한다.

## Product · 상품과 재고

![Product BC의 Inventory·Product·Brand 애그리거트와 재고 예약, 샤드, 유닛, 상품 옵션, 이미지 엔티티](diagrams/product-erd.png)

- **BC** : Product
- **Schema** : `ecommerce_product`
- **Aggregate Root** : `InventoryStock`
  - **Domain Entity** : `StockReservation`, `StockShard`, `StockUnit`
- **Aggregate Root** : `Product`
  - **Domain Entity** : `ProductVariant`, `ProductImage`
- **Aggregate Root** : `Brand`
- **재고 정합성** : 예약 상태와 실재고를 한 트랜잭션에서 변경한다. 확정·취소에는 예약 당시의 `strategy_at_reserve`를 사용한다.

**데이터 키 및 제약 조건**

- **옵션별 재고** : `inventory_stock.variant_id`를 PK이자 `product_variant.id`의 FK로 사용해 옵션당 재고 행을 한 건으로 제한한다. `stock_reservation`, `stock_shard`, `stock_unit`은 모두 이 재고 행을 참조한다.
- **주문별 예약** : `stock_reservation`의 `(order_id, variant_id)`에 고유 제약을 둔다. 같은 주문·옵션의 재시도가 재고를 다시 차감하지 않게 하는 키다.
- **샤드·유닛 식별** : `stock_shard`는 `(variant_id, shard_no)`로 옵션 내 샤드를 구분한다. `stock_unit` 한 행은 재고 한 개이며, `(holder_type, holder_id)`로 일반 주문과 선착순 확보의 소유자를 구분한다.
- **카탈로그 식별** : `brand.name`과 `product_variant.sku`는 각각 고유하다. 옵션에 가격을 지정하면 `product_variant.price`를 적용하고, 비어 있으면 `product.price`를 적용한다.

**등급별 판매 가능 수량**

- **`NORMAL`**
  - 판매 가능 수량 : `inventory_stock.stock_quantity`
  - 취소 시 복구 대상 : 해당 옵션의 수량
- **`POPULAR`**
  - 판매 가능 수량 : 해당 옵션의 `stock_shard.quantity` 합계
  - 취소 시 복구 대상 : 해당 옵션의 샤드
- **`HOT`**
  - 판매 가능 수량 : 해당 옵션의 `AVAILABLE` 유닛 수
  - 취소 시 복구 대상 : 해당 주문이 확보한 유닛

주문 ID가 없는 직접 차감·반납은 `NORMAL`에서만 허용한다.

## Order · 주문과 선착순 접수

![Order BC의 Order·FlashReservation 애그리거트, OrderItem 엔티티와 SagaInstance 처리 상태](diagrams/order-erd.png)

- **BC** : Order
- **Schema** : `ecommerce_order`
- **Aggregate Root** : `Order`
  - **Domain Entity** : `OrderItem`
- **Aggregate Root** : `FlashReservation`
- **Value Object** :
  - `Order` → `ShippingAddress`
  - `OrderItem` → `VariantSnapshot`
- **처리 상태** : `SagaInstance`에 주문별 재고 예약·결제·보상 단계를 기록한다.

**데이터 키 및 제약 조건**

- **주문과 항목** : `orders.order_number`는 고유하며, `order_item.order_id`는 `orders.id`를 참조한다. `orders.total_amount`는 항목별 `total_price`의 합이다.
- **주문 스냅샷** : `order_item`에 주문 시점의 상품명·옵션·`unit_price`를, `orders`에 배송지 값을 저장한다. 상품이나 고객 주소가 바뀌어도 주문 당시 값이 보존된다.
- **선착순 요청과 Saga** : `flash_reservation`은 `(partition_no, record_offset)` 조합을 고유하게 유지한다. `saga_instance.order_number`는 고유하며, 주문별 처리 상태를 한 건으로 관리한다.

## Payment · 결제와 승인 시도

![Payment BC의 Payment 루트와 결제 승인 시도 및 처리 이력 레코드](diagrams/payment-erd.png)

- **BC** : Payment
- **Schema** : `ecommerce_payment`
- **Aggregate Root** : `Payment`
  - **Domain Entity** : 별도 하위 엔티티 없음
- **처리 기록** : `PaymentAttempt`는 PG 승인 시도, `PaymentAttemptHistory`는 시도별 처리 이력이다.
- **트랜잭션 경계** : 승인 완료 시 결제 상태, 승인 시도 상태, 처리 이력을 함께 반영한다.

**데이터 키 및 제약 조건**

- **주문별 결제** : `payment.order_id`에 고유 제약을 둬 주문당 결제를 최대 한 건으로 제한한다. 주문 ID는 Order BC에서 발급한다.
- **승인 재시도** : `payment_attempt.idempotency_key`에 주문번호를 저장하고 고유 제약을 둔다. 재시도 시 기존 승인 시도의 `status`와 `retry_count`를 갱신한다.
- **승인 이력** : `payment_attempt_history.attempt_id`로 시도를 식별한다. 처리 단계가 바뀔 때마다 `type`과 `occurred_at`을 담은 이력을 추가한다.

## Customer · 회원과 주소록

![Customer BC의 Customer 루트, CustomerAddress 엔티티와 기본 배송지 참조](diagrams/customer-erd.png)

- **BC** : Customer
- **Schema** : `ecommerce_customer`
- **Aggregate Root** : `Customer`
  - **Domain Entity** : `CustomerAddress`
- **Value Object** : `Email`
- **기본 배송지** : 회원은 본인 주소 중 최대 한 개를 선택할 수 있다. 선택한 주소를 삭제하면 같은 트랜잭션에서 선택을 해제한다.

**데이터 키 및 제약 조건**

- **회원 식별** : `customer.id`가 PK이며, `customer.email`은 고유하다.
- **주소 소유권** : `customer_address.customer_id`는 `customer.id`를 참조한다. 복합 고유 키 `(customer_id, id)`는 기본 배송지 FK의 참조 대상이다.
- **기본 배송지 참조** : `customer(id, default_address_id)`가 `customer_address(customer_id, id)`를 참조하므로 본인 주소만 선택할 수 있다. 미지정 상태는 `default_address_id`에 `NULL`로 저장한다.
