# 01 - 秒杀锁座与防外挂风控（1号位）

- **技术栈**：VS2019 + .NET Core 3.1 / .NET 5 + ASP.NET Core + StackExchange.Redis + Lua + `System.Threading.Channels` + SQL Server / MySQL
- **核心目标**：扛住早 7 点脉冲抢座流量，实现 **3000 并发零超卖**，并精准拦截 Python 抢座脚本。
- **详细开发流程**：见 [01_1号位_秒杀锁座与防外挂风控_开发流程.md](./docs/01_1号位_秒杀锁座与防外挂风控_开发流程.md)

## 目录结构

```text
01-seckill-lock-antibot/
├── docs/                                # 设计与开发流程文档
├── src/
│   ├── LibrarySeat.Core/                # BitmaskHelper 等核心领域逻辑
│   ├── LibrarySeat.Infrastructure/Lua/  # Redis 连接复用与 Lua 原子脚本
│   └── LibrarySeat.Api/                 # 抢座接口、限流与防重放签名中间件
└── tests/                               # 单元测试与并发验证
```

## GitHub 托管指引

```bash
git remote add origin https://github.com/<your-username>/01-seckill-lock-antibot.git
git push -u origin main
```
