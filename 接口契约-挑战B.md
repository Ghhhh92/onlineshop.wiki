# 接口契约 · 挑战需求 B

- 版本：v2
- 日期：2026-11-17
- 维护：高佳豪
- 说明：本页是迭代 4 前后端联调的唯一依据，接口有变动先改这里再改代码。订单状态与取消规则依据课程「课程需求」页挑战需求 B 的原文。

## 一、通用约定

- 统一前缀 `/api`
- 返回体固定为 `{ code, message, data }`，`code = 200` 表示成功，其余按业务异常处理
- 需要登录的接口未登录返回 `401`，前端统一跳登录页（客户登录走 `@RequireCustomerLogin`，卖家登录走会话）
- 分页返回 `{ records, total }`，与项目其它分页接口一致
- 金额字段 `price` 为数字，两位小数；时间字段为 `yyyy-MM-dd HH:mm:ss`

## 二、订单状态机（14231 的核心）

课程原文规定订单含 **5 个业务状态**：客户下单、商家确认、备货完成、开始发货、交易完成；取消后进入「已取消」。因此状态值共 **6 个**：

| 状态值 | 中文 | 说明 |
| --- | --- | --- |
| `PENDING` | 客户下单 | 客户下单后的初始状态 |
| `CONFIRMED` | 商家确认 | 商家确认订单 |
| `PREPARED` | 备货完成 | 商家备货完成，尚未发货 |
| `SHIPPED` | 开始发货 | 商家已发货 |
| `COMPLETED` | 交易完成 | 商家标记交易完成，终态 |
| `CANCELED` | 已取消 | 客户或商家取消，终态 |

合法流转：

| 当前状态 | 动作 | 目标状态 | 可执行角色 | 校验 |
| --- | --- | --- | --- | --- |
| `PENDING` | 确认 | `CONFIRMED` | 商家 | 仅本店订单 |
| `CONFIRMED` | 备货完成 | `PREPARED` | 商家 | 仅本店订单 |
| `PREPARED` | 开始发货 | `SHIPPED` | 商家 | 校验「本商品已发货量 + 本单数量 ≤ 当前库存」，不足则拒绝发货，订单停在备货完成 |
| `SHIPPED` | 交易完成 | `COMPLETED` | 商家 | 逐商品二次校验库存，通过后按明细数量原子扣减；库存减到 0 的商品自动转为售罄 |
| `PENDING` / `CONFIRMED` / `PREPARED` | 取消 | `CANCELED` | 客户 / 商家 | 客户取消仅限「开始发货前」的三种状态，且只能取消本人订单 |
| `PENDING` / `CONFIRMED` / `PREPARED` / `SHIPPED` | 取消 | `CANCELED` | 商家 | 商家可取消至「交易完成前」，即四种状态均可取消 |
| `COMPLETED` / `CANCELED` | — | — | — | 终态，不可再流转 |

要点：

1. **客户取消截止到「开始发货」之前**，即客户下单、商家确认、备货完成三态；一旦进入开始发货，客户不可取消。
2. **商家取消截止到「交易完成」之前**，即客户下单、商家确认、备货完成、开始发货四态；交易完成后不可取消。
3. **库存扣减发生在「交易完成」时**：开始发货只做库存校验不扣减，交易完成时原子扣减，扣到 0 自动售罄。
4. 非法流转一律拦截，返回 `code = 400`，`message` 说明原因（如「当前状态不可取消」）。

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
| POST | `/api/customer/order/{id}/cancel` | 路径参数 | 客户取消订单，仅 `PENDING`、`CONFIRMED`、`PREPARED` 可取消 |

## 六、订单（卖家登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/seller/order/list` | `page`、`size`、`status`（可选） | 订单列表，按下单时间倒序；每条带下单客户的 `customerUsername`、`customerPhone` |
| GET | `/api/seller/order/{id}` | 路径参数 | 订单详情，含客户信息与明细；客户侧查看时这两个字段为空 |
| POST | `/api/seller/order/{id}/confirm` | 路径参数 | 商家确认，`PENDING` → `CONFIRMED` |
| POST | `/api/seller/order/{id}/prepare` | 路径参数 | 备货完成，`CONFIRMED` → `PREPARED` |
| POST | `/api/seller/order/{id}/ship` | 路径参数 | 开始发货，`PREPARED` → `SHIPPED`，校验库存但不扣减 |
| POST | `/api/seller/order/{id}/complete` | 路径参数 | 交易完成，`SHIPPED` → `COMPLETED`，校验并原子扣减库存 |
| POST | `/api/seller/order/{id}/cancel` | 路径参数 | 商家取消，`PENDING`、`CONFIRMED`、`PREPARED`、`SHIPPED` → `CANCELED` |

## 七、数据表（Flyway 迁移）

订单两张表在 **V5**（已完成）；购物车与收藏两张表在 **V6**（由后端购物车任务负责，避免两人同时改同一个迁移脚本）。

| 迁移 | 表 | 主要字段 |
| --- | --- | --- |
| V5 | `customer_order` | id、order_no、customer_id、status、total_amount、create_time、update_time |
| V5 | `customer_order_item` | id、order_id、product_id、product_name（快照）、price（快照）、quantity |
| V6 | `customer_cart` | id、customer_id、product_id、quantity、create_time、update_time，`customer_id + product_id` 唯一 |
| V6 | `customer_favorite` | id、customer_id、product_id、create_time，`customer_id + product_id` 唯一 |

订单明细中的商品名与单价为**下单时快照**，商品后续改名改价不影响历史订单。

## 八、前端对接约定

1. 订单状态统一映射：客户下单 / 商家确认 / 备货完成 / 开始发货 / 交易完成 / 已取消
2. 按钮可见性按状态与角色控制：
   - 卖家：`PENDING` 显示「确认」「取消」；`CONFIRMED` 显示「备货完成」「取消」；`PREPARED` 显示「开始发货」「取消」；`SHIPPED` 显示「交易完成」「取消」
   - 客户：`PENDING`、`CONFIRMED`、`PREPARED` 显示「取消订单」；`SHIPPED` 起不再显示取消
3. 已下架商品在购物车、收藏列表中置灰不可勾选，下单时整单拦截
4. 所有请求走 `/api`，响应拦截器统一处理错误提示与 401 跳转
