# 接口契约 · 挑战需求 C

- 版本：v1
- 日期：2026-11-30
- 维护：高佳豪
- 说明：本页是迭代 5 前后端联调的唯一依据，接口有变动先改这里再改代码。状态与流程依据课程「挑战需求 C」原文和《需求池 · 挑战需求 C》。

## 一、通用约定

- 统一前缀 `/api`
- 返回体固定为 `{ code, message, data }`，`code = 200` 表示成功，其余按业务异常处理
- 客户登录走 `@RequireCustomerLogin`，卖家登录走 `@RequireLogin`；未登录返回 `401`
- 分页返回 `{ records, total }`
- 金额字段为数字，两位小数；时间字段为 `yyyy-MM-dd HH:mm:ss`
- 支付方式取值：`BANK_CARD`（银行卡）、`CREDIT_CARD`（信用卡）、`ALIPAY`（支付宝）、`WECHAT`（微信）

## 二、订单状态机（7 个流转状态 + 已取消）

在挑战需求 B 的 5 个业务状态基础上，按课程原文增加「待支付」「已支付」，形成 7 个流转状态；「已取消」是取消后的终态标记，不计入流转状态：

| 状态值 | 中文 | 说明 |
| --- | --- | --- |
| `PENDING` | 客户下单 | 下单成功，进入收银台前 |
| `UNPAID` | 待支付 | 已进入收银台，等待支付完成 |
| `PAID` | 已支付 | 支付成功 |
| `CONFIRMED` | 商家确认 | 商家确认订单 |
| `PREPARED` | 备货完成 | 商家备货完成 |
| `SHIPPED` | 开始发货 | 商家已填写物流信息并发货 |
| `COMPLETED` | 交易完成 | 客户确认收货，终态 |
| `CANCELED` | 已取消 | 客户/商家取消或支付超时，终态 |

合法流转：

| 当前状态 | 动作 | 目标状态 | 角色 | 校验 |
| --- | --- | --- | --- | --- |
| `PENDING` | 发起支付 | `UNPAID` | 客户 | 只能操作本人订单；创建支付单 |
| `UNPAID` | 确认支付成功 | `PAID` | 客户 | 支付单属于本订单且状态为待支付 |
| `PAID` | 确认 | `CONFIRMED` | 商家 | 未支付订单不可确认 |
| `CONFIRMED` | 备货完成 | `PREPARED` | 商家 | — |
| `PREPARED` | 开始发货 | `SHIPPED` | 商家 | 必填物流公司与运单号；库存校验规则同挑战 B |
| `SHIPPED` | 确认收货 | `COMPLETED` | 客户 | 只能操作本人订单；按明细扣减库存 |
| `PENDING` / `UNPAID` / `PAID` / `CONFIRMED` / `PREPARED` | 取消 | `CANCELED` | 客户 | 开始发货前可取消；已支付订单记录模拟退款 |
| `PENDING` ～ `SHIPPED` | 取消 | `CANCELED` | 商家 | 交易完成前可取消；已支付订单记录模拟退款 |
| `PENDING` / `UNPAID` | 支付超时 | `CANCELED` | 系统 | 下单满 24 小时未支付，自动取消 |

要点：

1. **下单即客户下单**，进入收银台时转「待支付」；两种未支付状态共用 24 小时超时。
2. **未支付不能确认与发货**：商家确认只接受 `PAID`。
3. **交易完成由客户确认收货触发**：原卖家 `complete` 接口下线，库存改在确认收货时原子扣减。
4. **库存采用预占方案**：下单时按明细数量预占库存，可用库存不足整单拦截；取消、支付超时、售后退货均释放或回补库存；交易完成时把预占转为实际扣减，保证取消能正确回补且不超卖。
5. 非法流转返回 `code = 400`，`message` 说明原因（如「当前状态不可确认」）。
6. 超时任务每分钟扫描一次；测试环境可通过配置调整超时时长。

## 三、支付（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/customer/order/{id}/payment` | JSON：`method` | 发起支付：`PENDING` → `UNPAID`，创建支付单，返回 `paymentNo`、应付金额与支付方式 |
| POST | `/api/customer/order/{id}/payment/confirm` | JSON：`paymentNo`、`success`（布尔） | 模拟支付结果：成功转 `PAID`；失败时支付单置为失败，订单保持 `UNPAID`，可重新发起 |
| GET | `/api/customer/order/{id}/payment` | — | 查询当前支付单，无支付单返回 `null` |

支付单返回字段：`paymentNo`、`orderId`、`method`、`amount`、`status`（`INIT` / `SUCCESS` / `FAILED`）、`payTime`。

退款：已支付订单取消或售后结果为退款时，生成退款记录（`refundNo`、`orderId`、`afterSaleId`、`amount`、`status`、`refundTime`），按原路退回（模拟），供对账使用。

> 本迭代不接真实支付渠道，按课程允许的沙箱方式实现；确认接口由收银台页面调用，用于模拟渠道回调。

## 四、收货地址（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/customer/address/list` | — | 我的地址列表，默认地址排在最前 |
| POST | `/api/customer/address` | JSON：`receiverName`、`phone`、`region`、`detail`、`isDefault`（可选） | 新增地址；首个地址自动设为默认 |
| PUT | `/api/customer/address/{id}` | 同上 | 编辑本人地址 |
| DELETE | `/api/customer/address/{id}` | — | 删除本人地址；删除默认地址后自动顺延一个默认 |
| POST | `/api/customer/address/{id}/default` | — | 设为默认，其余地址取消默认 |

字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `receiverName` | 是 | 收货人 |
| `phone` | 是 | 联系电话 |
| `region` | 是 | 省市区，前端可拆分为三级选择后拼接 |
| `detail` | 是 | 详细地址 |
| `isDefault` | 否 | 是否默认；同一客户最多一个默认地址 |

## 五、订单（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/customer/order` | JSON：`productId`、`quantity`、`addressId`（可选） | 直接下单；不传 `addressId` 时使用默认地址，没有地址返回「请先添加收货地址」 |
| GET | `/api/customer/order/list` | `page`、`size`、`status`（可选） | 我的订单，状态支持 8 个新值 |
| GET | `/api/customer/order/{id}` | — | 订单详情，新增收货地址快照、支付信息、物流信息 |
| POST | `/api/customer/order/{id}/cancel` | — | 开始发货前可取消；已支付订单记录模拟退款 |
| POST | `/api/customer/order/{id}/confirm-receipt` | — | 确认收货：`SHIPPED` → `COMPLETED`，把该订单的预占库存转为实际扣减 |
| GET | `/api/customer/order/{id}/logistics` | — | 物流信息与节点列表，未发货返回空节点 |

订单详情新增字段：

| 字段 | 说明 |
| --- | --- |
| `receiverName` / `receiverPhone` / `receiverAddress` | 下单时的收货信息快照 |
| `payMethod` / `payTime` | 支付方式与支付时间，未支付为空 |
| `logisticsCompany` / `trackingNo` | 物流公司与运单号，未发货为空 |
| `afterSaleItems` | 该订单可发起售后的明细 id 列表，前端据此显示「申请售后」 |

购物车结算接口 `POST /api/customer/cart/checkout` 同步增加可选 `addressId`，规则与直接下单一致。

下单库存：创建订单时按明细数量预占库存（`reserved_stock`），可用库存不足整单拦截；取消、支付超时释放预占，交易完成时把预占转为实际扣减。

## 六、订单（卖家登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/seller/order/list` | `page`、`size`、`status`（可选） | 订单列表，状态支持 8 个新值 |
| GET | `/api/seller/order/{id}` | — | 订单详情，含客户信息、收货地址快照、支付信息与物流信息 |
| POST | `/api/seller/order/{id}/confirm` | — | 确认：仅 `PAID` → `CONFIRMED` |
| POST | `/api/seller/order/{id}/prepare` | — | 备货完成：`CONFIRMED` → `PREPARED` |
| POST | `/api/seller/order/{id}/ship` | JSON：`logisticsCompany`、`trackingNo` | 发货：`PREPARED` → `SHIPPED`，物流信息必填，校验本单预占库存仍然有效 |
| POST | `/api/seller/order/{id}/cancel` | — | 交易完成前可取消；已支付订单记录模拟退款 |
| POST | `/api/seller/order/{id}/logistics` | JSON：`status`、`description`、`time`（可选） | 追加一条物流节点，仅 `SHIPPED` / `COMPLETED` 可操作 |
| GET | `/api/seller/order/{id}/logistics` | — | 查看该订单物流信息与节点 |

原 `POST /api/seller/order/{id}/complete` 下线，交易完成统一由客户确认收货触发。

## 七、售后（客户登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/customer/after-sale/image` | 表单：`file` | 上传问题图片，JPG / PNG，单张不超过 5MB，返回图片地址 |
| POST | `/api/customer/after-sale` | JSON：`orderItemId`、`title`、`description`、`images`（数组） | 发起售后申请 |
| GET | `/api/customer/after-sale/list` | `page`、`size`、`status`（可选） | 我的售后列表，按申请时间倒序 |
| GET | `/api/customer/after-sale/{id}` | — | 售后详情，只能看本人申请 |

售后申请规则：

1. 只能对本人订单内的单件商品发起，多件商品分别申请。
2. 可发起状态：`PAID`、`CONFIRMED`、`PREPARED`、`SHIPPED`、`COMPLETED`；`PENDING` / `UNPAID` 直接取消，`CANCELED` 不可申请。（待确认）
3. 同一订单明细存在未完成的申请时不可重复发起。
4. `title`、`description` 必填；`images` 最多 5 张，可为空。
5. 申请状态：`SUBMITTED`（已提交，待商家处理）、`FINISHED`（已录入结果）。

## 八、售后（卖家登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/seller/after-sale/list` | `page`、`size`、`status`（可选） | 售后列表，按申请时间倒序 |
| GET | `/api/seller/after-sale/{id}` | — | 售后详情，含订单、商品与客户信息 |
| POST | `/api/seller/after-sale/{id}/result` | JSON：`resultType`、`remark`、`refundAmount`（可选）、`returnTrackingNo`（可选） | 录入处理结果，申请转 `FINISHED` |

结果类型：`RETURN`（退货）、`REFUND`（退款）、`EXCHANGE`（换货）、`OTHER`（其他）。

处理规则：

1. 仅 `SUBMITTED` 状态可录入结果，录入后不可修改。
2. `RETURN`：按该明细数量回补库存；商品为售罄时恢复在售。
3. `REFUND`：仅已支付订单可退款，生成退款记录并按原路退回（模拟），供对账；`refundAmount` 为空时按明细金额。
4. `EXCHANGE` / `OTHER`：只记录结果与备注，不改变库存。
5. 系统只保留申请单与最终结果，不记录线下协商过程。

## 九、数据表（Flyway 迁移）

按负责人拆分迁移脚本，避免多人同时修改同一个文件：

| 迁移 | 负责人 | 表 / 变更 | 主要字段 |
| --- | --- | --- | --- |
| V7 | 高佳豪 | `customer_order` 扩展 | `pay_method`、`pay_time`、`receiver_name`、`receiver_phone`、`receiver_address` |
| V7 | 高佳豪 | `product` 扩展 | `reserved_stock`（下单预占量，可用库存 = `stock - reserved_stock`） |
| V7 | 高佳豪 | `order_payment` | id、payment_no、order_id、method、amount、status、pay_time、create_time |
| V7 | 高佳豪 | `order_refund` | id、refund_no、order_id、after_sale_id、amount、status、refund_time、create_time |
| V8 | 范与恒 | `customer_address` | id、customer_id、receiver_name、phone、region、detail、is_default、create_time、update_time |
| V9 | 范与恒 | `customer_order` 扩展 | `logistics_company`、`tracking_no` |
| V9 | 范与恒 | `order_logistics_node` | id、order_id、status、description、node_time、create_time |
| V9 | 范与恒 | `after_sale` | id、after_sale_no、order_id、order_item_id、customer_id、product_id、title、description、images、status、result_type、result_remark、refund_amount、return_tracking_no、create_time、finish_time |

说明：

- 收货信息在下单时写入订单表作为快照，地址后续修改不影响历史订单。
- `images` 存 JSON 数组字符串，保存图片访问地址。
- 存量订单保留原状态与空支付/地址字段，不做数据回填；演示与回归使用新流程创建的数据。

## 十、前端对接约定

1. 状态显示统一映射：客户下单 / 待支付 / 已支付 / 商家确认 / 备货完成 / 开始发货 / 交易完成 / 已取消。
2. 按钮可见性按状态与角色控制：
   - 客户：`PENDING` / `UNPAID` 显示「去支付」「取消订单」；`PAID`、`CONFIRMED`、`PREPARED` 显示「取消订单」；`SHIPPED` 显示「确认收货」「查看物流」；符合条件的订单明细显示「申请售后」。
   - 卖家：`PAID` 显示「确认」；`CONFIRMED` 显示「备货完成」；`PREPARED` 显示「发货」；`SHIPPED` 显示「更新物流」「取消」；所有未完成状态显示「取消」。
3. 收银台：下单成功后进入收银台，选择支付方式并确认，支付成功后跳转订单详情。
4. 地址：下单页默认选中默认地址，可切换或新增；没有地址时引导先添加。
5. 物流：订单详情展示物流公司与运单号，点击「查看物流」展示节点时间线。
6. 售后：申请页支持上传图片并预览；商家售后列表可录入结果类型与备注。
7. 所有请求走 `/api`，响应拦截器统一处理错误提示与 401 跳转。
8. 商品接口返回 `stock`（库存总量）、`reservedStock`（已预占）、`availableStock`（可用库存）；买家端展示与加购、下单判断统一使用 `availableStock`。

## 十一、已确认事项（2026-11-30 助教答复）

| 事项 | 结论 |
| --- | --- |
| 订单状态数量 | 7 个流转状态；「已取消」是终态标记，不计入流转状态 |
| 库存规则 | 取消、超时、售后退货都要回补；下单或支付时预占库存，交易完成时才实际扣减，由团队选择「取消能正确回补、不超卖」的方案 |
| 售后发起状态 | 已支付及之后各状态；待支付订单直接取消，不走售后 |
| 售后结果字段 | 结果类型（退货 / 退款 / 换货）必填；退款金额、退货单号可选，但必须保留退款记录用于对账 |
| 线下交易方式 | 线上支付已覆盖银行卡、信用卡、支付宝、微信，不再需要线下「一手交钱一手交货」 |
