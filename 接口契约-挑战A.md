# 接口契约 · 挑战需求 A

- 版本：v1
- 日期：2026-11-03
- 维护：高佳豪
- 说明：本页是前后端联调的唯一依据，接口有变动先改这里再改代码。

## 一、通用约定

- 统一前缀 `/api`
- 返回体固定为 `{ code, message, data }`，`code = 200` 表示成功，其余按业务异常处理
- 需要登录的接口未登录返回 `401`，前端统一跳登录页
- 分页返回 `{ items, total, page, size }`

## 二、商品（公开，免登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/product/list` | `categoryId`（可选）、`page`、`size` | 商品列表，按发布时间倒序，可按二级类别筛选 |
| GET | `/api/product/{id}` | 路径参数 | 商品详情，含多图与描述 |
| GET | `/api/product/on-sale` | — | 兼容旧首页：返回最新一件在售或交易中商品 |

## 三、商品（卖家后台，需登录）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/product/publish` | JSON：name、description、price、stock、categoryId、images | 发布商品 |
| POST | `/api/product/image` | multipart `file` | 上传单张图片，返回可访问 URL |
| GET | `/api/seller/product/list` | `page`、`size`、`status`（可选） | 卖家自己的商品列表 |
| GET | `/api/seller/product/{id}` | 路径参数 | 商品详情（含库存、类别） |
| PUT | `/api/seller/product/{id}/stock` | JSON：`stock` | 修改库存；售罄商品补货后自动恢复在售 |
| GET | `/api/seller/product/{id}/intents` | 路径参数 | 该商品的意向购买人列表（先到先得） |
| GET | `/api/seller/product/history` | `page`、`size` | 历史商品（已下架） |
| GET | `/api/seller/product/current` | — | 当前在售或交易中商品（兼容旧后台首页） |

## 四、买家意向（免登录，凭口令码）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/buyer/intent` | JSON：productId、name、phone | 提交意向，返回口令码 `code` 与位次 `position` |
| GET | `/api/buyer/intent/{code}` | 路径参数 | 凭口令码查位次、状态、商品名、打码电话、提交时间 |
| POST | `/api/buyer/intent/{code}/cancel` | 路径参数 | 凭口令码撤销意向 |

## 五、客户（挑战 A 新增）

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/customer/register` | JSON：username、password、phone、defaultAddress | 客户注册 |
| POST | `/api/customer/login` | JSON：username、password | 客户登录 |
| GET | `/api/customer/me` | — | 当前客户信息 |
| GET | `/api/customer/orders` | `page`、`size` | 当前客户的我的订单（需客户登录） |
| POST | `/api/customer/logout` | — | 退出登录 |
| GET | `/api/seller/customer/list` | `page`、`size` | 卖家查看注册客户（需卖家登录） |
| GET | `/api/seller/customer/{id}/orders` | 路径参数 | 某客户的购买历史（需卖家登录） |

## 六、卖家账号

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| POST | `/api/seller/login` | JSON：username、password | 卖家登录 |
| PUT | `/api/seller/password` | JSON：newPassword | 修改密码 |
| GET | `/api/seller/me` | — | 当前卖家信息 |
| POST | `/api/seller/logout` | — | 退出登录 |

## 七、本迭代新增的类别与搜索接口

| 方法 | 路径 | 参数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/category/tree` | — | 两级类别树，买家筛选与卖家发布页共用 |
| GET | `/api/product/list` | 增加 `keyword` | 关键词搜索，匹配商品名称或描述，可与 categoryId 叠加 |
| POST | `/api/seller/category` | JSON：name、parentId、sort | 新增类别，parentId 为 0 或一级类别 id |
| PUT | `/api/seller/category/{id}` | JSON：name、sort | 类别改名、调整顺序 |
| DELETE | `/api/seller/category/{id}` | 路径参数 | 删除类别，有子类别或下面还有商品时拒绝 |

## 八、状态取值

- 商品状态：`ON_SALE` 在售 / `FROZEN` 已冻结（交易中）/ `SALES_OUT` 售罄 / `DELISTED` 已下架（成交终态）
- 意向状态：`QUEUING` 排队中 / `TRADING` 交易中 / `SUCCESS` 成功 / `FAILED` 失败 / `CANCELED` 已撤销

## 九、前端对接约定

1. 所有请求走 `/api`，开发期由 Vite 代理到 8000，部署期由 nginx 转发
2. 响应拦截器统一处理：`code != 200` toast 提示，`401` 跳登录
3. 商品多图的 `images` 为字符串数组，顺序即展示顺序
4. 金额字段 `price` 为数字，两位小数
