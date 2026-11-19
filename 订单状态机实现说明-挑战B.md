# 订单状态机与库存扣点实现说明（挑战 B）

> 对应需求 14231～14233。本页说明订单状态怎么流转、取消权限怎么判、库存什么时候扣，以及代码落在哪。

## 一、状态定义

```java
public enum OrderStatus {
    PENDING("客户下单"),
    CONFIRMED("商家确认"),
    PREPARED("备货完成"),
    SHIPPED("开始发货"),
    COMPLETED("交易完成"),
    CANCELED("已取消");
}
```

前五个是课程发布的挑战需求 B 原文里的业务状态，「已取消」是取消后的终态，单独存在。

## 二、合法流转

| 当前状态 | 动作 | 目标状态 | 谁能做 |
| --- | --- | --- | --- |
| PENDING 客户下单 | 确认 | CONFIRMED 商家确认 | 商家 |
| CONFIRMED 商家确认 | 备货完成 | PREPARED 备货完成 | 商家 |
| PREPARED 备货完成 | 开始发货 | SHIPPED 开始发货 | 商家 |
| SHIPPED 开始发货 | 交易完成 | COMPLETED 交易完成 | 商家 |
| 前四个状态 | 取消 | CANCELED 已取消 | 见下方规则 |

实现方式：`OrderStatus.canTransitTo()` 用 switch 写死合法路径，`OrderStateMachine.transit()` 统一校验，任何非法流转抛业务异常。

## 三、取消规则

课程原文两句话直接落成两个方法：

```java
public boolean cancelableByCustomer() {
    return this == PENDING || this == CONFIRMED || this == PREPARED;
}

public boolean cancelableBySeller() {
    return this == PENDING || this == CONFIRMED || this == PREPARED || this == SHIPPED;
}
```

- 「开始发货之前」= 前三个状态，对应客户
- 「交易完成之前」= 前四个状态，对应商家
- 已发货后客户不可取消，交易完成后商家也不可取消

越权与非法状态统一在 `OrderStateMachine.cancel(order, byCustomer)` 里判断，客户侧还会额外校验订单归属，别人的订单按 404 处理。

## 四、库存两个时点

### 开始发货：只校验

```java
int shipped = itemMapper.shippedQuantity(item.getProductId()); // 已发货未完成的数量
if (shipped + item.getQuantity() > available) {
    throw new BizException("商品「" + item.getProductName() + "」库存不足，无法发货");
}
```

`shippedQuantity` 是一条 JOIN 统计：同商品处于「开始发货」状态的订单明细数量之和。这样多笔订单并发发货时，不会出现累计超发。

### 交易完成：原子扣减

```java
UPDATE product SET stock = stock - #{quantity} WHERE id = #{id} AND stock >= #{quantity}
```

检查和扣减在同一条 UPDATE 完成，扣不动就说明库存不足，整单拦截。扣完如果库存为 0，经商品状态机转为售罄；卖家补货后恢复在售。

## 五、并发与事务

- 状态推进方法统一 `@Transactional`，先用 `SELECT … FOR UPDATE` 锁订单行，同一笔订单的确认、发货、取消串行执行
- 购物车结算在另一个模块，但下单会调用同一个 `OrderService.place()`；结算事务里先锁客户行再锁购物车条目
- 订单明细与状态变更在同一事务，任何一步失败整体回滚

## 六、测试覆盖

| 测试类 | 用例数 | 覆盖点 |
| --- | --- | --- |
| `OrderStateMachineTest` | 12 | 正常推进、跳步拦截、客户/商家取消边界、终态不可流转 |
| `OrderLifecycleTest` | 10 | 下单校验、发货库存不足拦截、交易完成扣减与转售罄、越权查看、未登录 |

真实环境验证：本地 MySQL 8 启动前后端，页面完成 10 → 8 的库存扣减，订单状态逐步推进到交易完成。

## 七、代码位置

| 内容 | 文件 |
| --- | --- |
| 状态枚举 | `backend/src/main/java/com/onlineshop/enums/OrderStatus.java` |
| 状态机 | `backend/src/main/java/com/onlineshop/statemachine/OrderStateMachine.java` |
| 订单服务 | `backend/src/main/java/com/onlineshop/service/OrderService.java` |
| 客户接口 | `backend/src/main/java/com/onlineshop/controller/CustomerOrderController.java` |
| 卖家接口 | `backend/src/main/java/com/onlineshop/controller/SellerOrderController.java` |
| 表结构 | `backend/src/main/resources/db/migration/V5__add_order_tables.sql` |
