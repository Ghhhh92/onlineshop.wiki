# 接口契约 · 挑战需求 B

- 版本：v1
- 日期：2026-11-17
- 维护：高佳豪
- 说明：本页是迭代 4 前后端联调的唯一依据，接口有变动先改这里再改代码。

## 一、通用约定

- 统一前缀 `/api`
- 返回体固定为 `{ code, message, data }`，`code = 200` 表示成功，其余按业务异常处理
- 需要登录的接口未登录返回 `401`，前端统一跳登录页（客户登录走 `@RequireCustomerLogin`，卖家登录走会话）
- 分页返回 `{ items, total, page, size }`
- 金额字段 `price` 为数字，两位小数；时间字段为 `yyyy-MM-dd HH:mm:ss`

## 二、订单状态机（14231 的核心）

订单状态共 **5 个**：

| 状态值 | 中文 | 说明 |
| --- | --- | --- |
| `PENDING` | 待确认 | 客户下单后的初始状态 |
| `CONFIRMED` | 已确认 | 卖家确认订单 |
| `SHIPPED` | 已发货 | 卖家发货 |
| `COMPLETED` | 已完成 | 买家确认收货 / 卖家标记完成，终态 |
| `CANCELED` | 已取消 | 客户或卖家取消，终态 |

合法流转：

| 当前状态 | 动作 | 目标状态 | 可执行角色 | 校验 |
| --- | --- | --- | --- | --- |
| `PENDING` | 确认 | `CONFIRMED` | 卖家 | 仅本人商品相关订单 |
| `PENDING` | 取消 | `CANCELED` | 客户 / 卖家 | 客户只能取消自己的订单 |
| `CONFIRMED` | 发货 | `SHIPPED` | 卖家 | 校验库存充足，不足则拒绝并提示缺货 |
| `CONFIRMED` | 取消 | `CANCELED` | 客户 / 卖家 | 同上 |
| `SHIPPED` | 完成 | `COMPLETED` | 客户 | 仅本人订单 |
| `COMPLETED` | — | — | — | 终态，不可流转 |
| `CANCELED` | — | — | — | 终态，不可流转 |

非法流转一律拦截，返回 `code = 400`，`message` 说明原因（如「当前状态不可取消」）。发货时才扣减库存：扣减后库存为 0 的商品按挑战 A 的四态规则转为售罄。

## 三、购物车（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/customer/cart` | — | 购物车列表，含商品名、单价、图片、数量、库存、是否下架 |
| POST | `/api/customer/cart` | JSON：`productId`、`quantity`（默认 1） | 加入购物车；同商品重复加购累加数量，不新增条目 |
| PUT | `/api/customer/cart/{id}` | JSON：`quantity` | 修改数量，最小 1（传 0 等同删除），上限 999 |
| DELETE | `/api/customer/cart/{id}` | 路径参数 | 移出购物车 |
| POST | `/api/customer/cart/to-favorite` | JSON：`cartItemIds`（数组） | 多选转收藏，转后从购物车移除，已收藏的跳过 |
| POST | `/api/customer/cart/checkout` | JSON：`cartItemIds`（数组） | 多选下单，返回订单 id 与订单号 |

下单规则：逐商品校验「在售 + 库存 ≥ 数量」，任一不满足则整单拦截并提示缺货商品；下单成功后已结算条目移出购物车。

## 四、收藏（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/customer/favorite` | `page`、`size` | 收藏列表，按收藏时间倒序，含是否已下架 |
| POST | `/api/customer/favorite` | JSON：`productId` | 收藏商品，幂等去重 |
| DELETE | `/api/customer/favorite/{productId}` | 路径参数 | 取消收藏 |

## 五、订单（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/customer/order` | JSON：`productId`、`quantity` | 直接下单（不经过购物车），返回订单 id 与订单号 |
| GET | `/api/customer/order/list` | `page`、`size`、`status`（可选） | 我的订单，按下单时间倒序 |
| GET | `/api/customer/order/{id}` | 路径参数 | 订单详情，含明细快照（商品名、单价、数量） |
| POST | `/api/customer/order/{id}/cancel` | 路径参数 | 客户取消订单，仅 `PENDING`、`CONFIRMED` 可取消 |
| POST | `/api/customer/order/{id}/complete` | 路径参数 | 客户确认收货，仅 `SHIPPED` 可完成 |

## 六、订单（卖家登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/seller/order/list` | `page`、`size`、`status`（可选） | 订单列表，按下单时间倒序 |
| GET | `/api/seller/order/{id}` | 路径参数 | 订单详情，含客户信息与明细 |
| POST | `/api/seller/order/{id}/confirm` | 路径参数 | 确认订单，`PENDING` → `CONFIRMED` |
| POST | `/api/seller/order/{id}/ship` | 路径参数 | 发货，`CONFIRMED` → `SHIPPED`，校验并扣减库存 |
| POST | `/api/seller/order/{id}/cancel` | 路径参数 | 商家取消，`PENDING`、`CONFIRMED` → `CANCELED` |

## 七、数据表（Flyway V5 新增）

| 表 | 主要字段 |
| --- | --- |
| `customer_order` | id、order_no、customer_id、status、total_amount、created_at、updated_at |
| `customer_order_item` | id、order_id、product_id、product_name（快照）、price（快照）、quantity |
| `customer_cart` | id、customer_id、product_id、quantity、created_at、updated_at，`customer_id + product_id` 唯一 |
| `customer_favorite` | id、customer_id、product_id、created_at，`customer_id + product_id` 唯一 |

订单明细中的商品名与单价为**下单时快照**，商品后续改名改价不影响历史订单。

## 八、前端对接约定

1. 订单状态在前端统一映射：待确认 / 已确认 / 已发货 / 已完成 / 已取消
2. 按钮可见性按状态控制：`PENDING` 显示「确认」「取消」，`CONFIRMED` 显示「发货」「取消」，`SHIPPED` 显示「确认收货」
3. 已下架商品在购物车、收藏列表中置灰不可勾选，下单时整单拦截
4. 所有请求走 `/api`，响应拦截器统一处理错误提示与 401 跳转
