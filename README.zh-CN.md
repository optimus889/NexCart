[English](README.md) | 简体中文

# NexCart

一个全栈电商演示项目，包含消费者、商家、管理员三种角色。前端用 React，后端是 Express + MongoDB，用 JWT 做鉴权，并为 AWS 服务预留了接入点。

## 功能概览

**消费者**（`customer` 角色）
- 浏览上架中的商品
- 购物车保存在服务端：加入商品、修改数量、删除商品
- 下单：校验库存、扣减库存，并固定加收 $2.99 平台服务费
- 查看历史订单和个人资料

**商家**（`merchant` 角色）
- 查看商品列表，切换商品的 `Active` / `Inactive` 状态
- 查看包含自己商品的订单，并按商家单独计算小计
- 修改订单状态（`Confirmed`、`Paid`、`Shipped`、`Delivered`、`Cancelled`）
- 钱包：查看余额、模拟收款、提现

**管理员**（`admin` 角色）
- 概览：用户数、商品数、订单数、未处理告警数、总营收
- 只读的用户、订单、商品列表
- 安全告警：查看列表并标记为已解决

**平台通用**
- 按角色注册和登录。同一个用户名在每个角色下各能注册一次。
- 密码用 bcryptjs 哈希。JWT 无状态鉴权，通过 `Bearer` token 传递。
- 所有受保护接口都做了基于角色的访问控制
- 提供健康检查和 AWS 状态接口
- AWS 集成桩代码（S3、SNS、CloudWatch、Cognito），由环境变量开关控制，详见 [可选的 AWS 集成](#可选的-aws-集成)

## 技术栈

| 层 | 技术 |
|----|------|
| 前端 | React 19、Vite 8、Tailwind CSS 4、shadcn/ui（Radix UI）、Framer Motion、lucide-react |
| 后端 | Node.js（ES modules）、Express 4、Mongoose 8 |
| 数据库 | MongoDB |
| 鉴权 | JWT（`jsonwebtoken`）、bcryptjs |
| 可选云服务 | AWS S3、SNS、CloudWatch、Cognito（目前只有占位实现，没有调用 AWS SDK） |

## 架构说明

```mermaid
flowchart LR
    Browser["React SPA<br/>(Vite, 5173 端口)"]
    API["Express API<br/>(4000 端口, /api/*)"]
    DB[("MongoDB<br/>nexcart_demo")]
    AWS["AWS 占位服务<br/>S3 · SNS · CloudWatch · Cognito"]

    Browser -- "fetch + JWT Bearer" --> API
    API -- "Mongoose" --> DB
    API -. "可选，由 AWS_USE_* 开关控制<br/>（目前只打日志）" .-> AWS
```

- 前端请求 `VITE_API_BASE_URL`。如果 `VITE_USE_AWS_API_GATEWAY=true`，就改为请求 `VITE_AWS_API_GATEWAY_URL`。
- JWT 存在 `localStorage` 里，键名是 `nexcart_token`。
- 后端先校验 token（`middleware/auth.js`），再校验角色（`middleware/role.js`）。

## 目录结构

```
NexCart/
├── LICENSE
├── README.md / README.zh-CN.md
└── nexcart-demo/
    ├── nexcart-backend/
    │   ├── .env.example            # 后端环境变量模板
    │   ├── scripts/                # 初始化数据脚本：用户、商品、订单、告警
    │   └── src/
    │       ├── server.js           # Express 入口：挂载路由、健康检查、错误处理
    │       ├── config/             # appConfig.js（读取环境变量）、db.js（连接 MongoDB）
    │       ├── middleware/         # auth.js（校验 JWT）、role.js（角色守卫）
    │       ├── models/             # Mongoose 模型：User、Product、Cart、Order、Alert
    │       ├── routes/             # auth、products、customer、merchant、admin、aws
    │       ├── services/           # authProvider、日志、通知、存储（AWS 占位实现）
    │       └── utils/jwt.js        # 签发和校验 token
    └── nexcart-frontend/
        ├── .env.example            # 前端环境变量模板
        ├── vite.config.js          # Vite + React + Tailwind，"@" 指向 src/
        └── src/
            ├── App.jsx             # 根据登录角色渲染对应页面
            ├── api/                # fetch 封装（client.js）和各模块接口
            ├── hooks/              # useAuth、useCustomerData、useMerchantData、useAdminData
            ├── pages/              # AuthPage、CustomerPage、MerchantPage、AdminPage
            ├── components/         # 按角色划分的组件：auth、customer、merchant、admin、common、ui
            └── utils/              # token 存取、路由守卫、格式化工具
```

## 本地运行

### 环境要求

- Node.js `^20.19.0` 或 `>=22.12.0`（Vite 8 的要求）
- npm（随 Node.js 一起安装）
- MongoDB：本地服务 `mongodb://127.0.0.1:27017`，或者 MongoDB Atlas 连接串

### 1. 后端

```bash
cd nexcart-demo/nexcart-backend
npm install
cp .env.example .env
```

编辑 `.env`，至少要填 `MONGODB_URI` 和 `JWT_SECRET`。然后启动：

```bash
npm start
```

后端地址是 `http://localhost:4000`，可以这样检查：

```bash
curl http://localhost:4000/api/health
```

`npm run dev` 和 `npm start` 执行的是同一条命令，不会监听文件变化自动重启。

### 2. 初始化数据（可选）

在 `nexcart-demo/nexcart-backend` 目录下按顺序执行。商品依赖已创建的商家账号，订单依赖消费者和商品。

```bash
npm run seed:users
```

```bash
npm run seed:products
```

```bash
npm run seed:orders
```

```bash
npm run seed:alerts
```

- `seed:users` 会创建三个演示账号，密码都是 `123456`：

  | 登录时选择的角色 | 用户名 | 密码 |
  |----------|--------|------|
  | Consumer | `consumer` | `123456` |
  | Merchant | `merchant` | `123456` |
  | Administrator | `admin` | `123456` |

- `seed:users`、`seed:products`、`seed:alerts` 可以重复执行，已存在的数据会被更新或跳过。
- `seed:orders` 每执行一次都会新增一批随机订单。

### 3. 前端

新开一个终端：

```bash
cd nexcart-demo/nexcart-frontend
npm install
cp .env.example .env
npm run dev
```

前端地址是 `http://localhost:5173`。

> [!WARNING]
> **已知的 CORS 问题。** 后端目前没有注册任何 CORS 中间件。前端（5173 端口）和 API（4000 端口）不同源，浏览器会拦截前端发出的 API 请求：页面能打开，但登录和数据请求都会失败。向 API 发预检请求时，返回 200，但没有任何 `Access-Control-Allow-*` 响应头。
>
> - API 本身是正常的。CORS 只在浏览器里生效，用 `curl` 或 Postman 请求不受影响。
> - 在中间件注册之前，设置 `FRONTEND_URL` 或 `CORS_ORIGIN` 都不会起作用。
> - 修复方法是在 `src/server.js` 里注册已经安装的 `cors` 包，并使用现有的 `allowedOrigins` 列表，详见 [后续可以改进的地方](#后续可以改进的地方)。

其他前端脚本：

```bash
npm run build
```

```bash
npm run preview
```

```bash
npm run lint
```

## 环境变量

前后端都带有 `.env.example`，复制成 `.env` 即可使用。`.env` 已被 git 忽略。

### 后端（`nexcart-demo/nexcart-backend/.env`）

| 变量名 | 用途 | 是否必填 | 示例值 |
|--------|------|----------|--------|
| `PORT` | API 端口 | 否（默认 `4000`） | `4000` |
| `MONGODB_URI` | MongoDB 连接串，缺失时服务直接退出 | 是 | `mongodb://127.0.0.1:27017/nexcart_demo` |
| `JWT_SECRET` | JWT 签名密钥 | 是 | `change_me_to_a_long_random_string` |
| `JWT_EXPIRES_IN` | token 有效期 | 否（默认 `1d`） | `1d` |
| `FRONTEND_URL` | 前端域名，可用逗号分隔多个，会被收集进 CORS 白名单（目前不生效，见上文 CORS 说明） | 否 | `http://localhost:5173` |
| `CORS_ORIGIN` | 额外允许的域名，可用逗号分隔。`.env.example` 里没有这一项，目前不生效。 | 否 | `https://example.com` |
| `APP_ENV` | 运行环境名。只有值为 `development` 时才会在响应里返回错误详情。 | 否（默认 `local`） | `local` |
| `AUTH_PROVIDER` | `local` 或 `cognito`。`cognito` 目前只打日志，签发的仍是本地 JWT。 | 否（默认 `local`） | `local` |
| `AWS_REGION` | AWS 区域 | 否（默认 `us-east-1`） | `us-east-1` |
| `AWS_USE_S3` | 开启 S3 存储占位实现 | 否（默认 `false`） | `false` |
| `AWS_USE_SNS` | 开启 SNS 通知占位实现 | 否（默认 `false`） | `false` |
| `AWS_USE_CLOUDWATCH` | 开启 CloudWatch 日志占位实现 | 否（默认 `false`） | `false` |
| `AWS_USE_COGNITO` | 开启 Cognito 鉴权占位实现 | 否（默认 `false`） | `false` |
| `AWS_S3_BUCKET` | 用来拼接 S3 地址的 bucket 名 | 仅 `AWS_USE_S3=true` 时需要 | `nexcart-assets` |
| `AWS_SNS_TOPIC_ARN` | SNS topic，目前只写进日志 | 否 | `arn:aws:sns:us-east-1:123456789012:nexcart-alerts` |
| `AWS_COGNITO_USER_POOL_ID` | Cognito 用户池，已读入配置但尚未使用 | 否 | `us-east-1_XXXXXXXXX` |
| `AWS_COGNITO_CLIENT_ID` | Cognito 应用客户端，已读入配置但尚未使用 | 否 | `xxxxxxxxxxxxxxxxxxxxxxxxxx` |

### 前端（`nexcart-demo/nexcart-frontend/.env`）

Vite 只会暴露以 `VITE_` 开头的变量。修改后需要重启 `npm run dev`。

| 变量名 | 用途 | 是否必填 | 示例值 |
|--------|------|----------|--------|
| `VITE_API_BASE_URL` | Express API 的基础地址 | 否（默认 `http://localhost:4000/api`） | `http://localhost:4000/api` |
| `VITE_USE_AWS_API_GATEWAY` | 为 `true` 时改用 API Gateway 地址 | 否（默认 `false`） | `false` |
| `VITE_AWS_API_GATEWAY_URL` | API Gateway 后面的 API 基础地址，需要包含 `/api` 这类路径前缀 | 仅 `VITE_USE_AWS_API_GATEWAY=true` 时需要 | `https://abc123.execute-api.us-east-1.amazonaws.com/api` |
| `VITE_AWS_REGION` | 预留，代码中尚未读取 | 否 | `us-east-1` |
| `VITE_USE_AWS_COGNITO` | 预留，代码中尚未读取 | 否 | `false` |
| `VITE_AWS_COGNITO_USER_POOL_ID` | 预留，代码中尚未读取 | 否 | `us-east-1_XXXXXXXXX` |
| `VITE_AWS_COGNITO_CLIENT_ID` | 预留，代码中尚未读取 | 否 | `xxxxxxxxxxxxxxxxxxxxxxxxxx` |
| `VITE_AWS_S3_PUBLIC_BASE_URL` | 预留，代码中尚未读取 | 否 | `https://nexcart-assets.s3.amazonaws.com` |

## 主要 API 接口

所有接口都在 `/api` 下。“需要鉴权”指请求头必须带有效的 `Authorization: Bearer <token>`，括号里是允许调用的角色。

### 健康检查与鉴权

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/health` | 服务状态和 AWS 开关 | 否 |
| POST | `/api/auth/register` | 注册（`fullName`、`email`、`username`、`password`、`role`） | 否 |
| POST | `/api/auth/login` | 登录（`username`、`password`、`role`），返回 JWT | 否 |
| POST | `/api/auth/logout` | 记录登出日志，token 由前端自行删除 | 是 |
| GET | `/api/auth/me` | 获取当前用户 | 是 |

### 商品

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/products` | 消费者只能看到上架商品，商家能看到全部商品，管理员返回 403 | 是（customer、merchant） |

### 消费者

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/customer/cart` | 获取购物车 | 是（customer） |
| POST | `/api/customer/cart/items` | 加入购物车 | 是（customer） |
| PATCH | `/api/customer/cart/items/:productId` | 修改商品数量 | 是（customer） |
| DELETE | `/api/customer/cart/items/:productId` | 移除商品 | 是（customer） |
| POST | `/api/customer/orders` | 下单：校验并扣减库存，然后清空购物车 | 是（customer） |
| GET | `/api/customer/orders` | 我的订单 | 是（customer） |

### 商家

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/merchant/wallet` | 钱包余额和结算信息 | 是（merchant） |
| POST | `/api/merchant/wallet/receive` | 模拟收款（默认金额 500） | 是（merchant） |
| POST | `/api/merchant/wallet/withdraw` | 提现（默认金额 200，最多提到余额为 0） | 是（merchant） |
| PATCH | `/api/merchant/products/:id/toggle` | 切换商品上架 / 下架状态 | 是（merchant） |
| GET | `/api/merchant/orders` | 包含本商家商品的订单 | 是（merchant） |
| PATCH | `/api/merchant/orders/:id/status` | 修改订单状态 | 是（merchant） |

### 管理员

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/admin/dashboard` | 平台汇总数据和营收 | 是（admin） |
| GET | `/api/admin/users` | 全部用户 | 是（admin） |
| GET | `/api/admin/orders` | 全部订单 | 是（admin） |
| GET | `/api/admin/products` | 全部商品 | 是（admin） |
| GET | `/api/admin/alerts` | 全部告警 | 是（admin） |
| PATCH | `/api/admin/alerts/:id/resolve` | 将告警标记为已解决 | 是（admin） |

### AWS 占位接口

| 方法 | 路径 | 说明 | 需要鉴权 |
|------|------|------|----------|
| GET | `/api/aws/status` | 区域和各 AWS 服务开关 | 否 |
| POST | `/api/aws/storage/upload-url` | 返回本地或 S3 格式的文件地址，不会真正上传 | 是（merchant、admin） |
| POST | `/api/aws/notifications/test` | 通过通知占位服务发送一条测试告警 | 是（admin） |
| POST | `/api/aws/metrics/event` | 记录一条自定义指标事件 | 是（任意角色） |

## 可选的 AWS 集成

后端在 `src/services/` 里预留了一层面向 AWS 的服务。目前它们都是占位实现：只记录请求并返回一个占位结果，项目里也没有引入 AWS SDK。

| 开关 | 服务文件 | 设为 `true` 时的实际行为 |
|------|----------|---------------------------|
| `AWS_USE_S3` | `storageService.js` | 返回 `https://<bucket>.s3.<region>.amazonaws.com/<file>`，不会上传文件 |
| `AWS_USE_SNS` | `notificationService.js` | 打一条 “SNS-ready” 日志，不会真正发布消息 |
| `AWS_USE_CLOUDWATCH` | `loggingService.js` | 在控制台日志前加上 `[CloudWatch-ready]` 前缀 |
| `AWS_USE_COGNITO` | `authProvider.js` | 打一条 “Cognito-ready” 日志，然后照常签发本地 JWT |

## 截图

![登录页](docs/screenshot-auth.png)
![消费者商城](docs/screenshot-customer.png)
![商家后台](docs/screenshot-merchant.png)
![管理员后台](docs/screenshot-admin.png)

## 后续可以改进的地方

以下都是从现有代码里能直接看出来的：

- **CORS：** `server.js` 会根据 `FRONTEND_URL` 和 `CORS_ORIGIN` 生成 `allowedOrigins` 列表，`cors` 依赖也装了，但没有注册 CORS 中间件，这个列表目前只是打印出来。
- **接入真实 AWS：** 把 S3、SNS、CloudWatch、Cognito 的占位实现换成 AWS SDK 调用，相关配置项都已经有了。
- **Cognito 登录：** `AUTH_PROVIDER`、`AWS_COGNITO_*` 和 `VITE_AWS_COGNITO_*` 都已定义，但还没用上。
- **登录安全加固：** `User` 模型里有 `failedLoginCount`、`captchaAnswer`、`captchaExpiresAt`。失败次数会累加，但还没有锁定账号或校验验证码的逻辑。
- **管理员注册：** `/api/auth/register` 允许任何人以 `role: "admin"` 注册。
- **商家商品管理：** 商家能看到所有商品，也能切换任意商品的状态。没有归属校验，也没有新建或编辑商品的接口。
- **管理员操作：** 用户列表只读。登录时会检查 `isActive`，但 API 里没有修改它的入口。
- **硬编码的值：** 商家收款账户和结算周期、$2.99 平台服务费，以及 CORS 列表里一个已部署的 Amplify 地址。
- **工程化：** 没有自动化测试，后端也没有 lint 或热重载脚本。

## License

本项目基于 [Apache License 2.0](LICENSE) 开源。
