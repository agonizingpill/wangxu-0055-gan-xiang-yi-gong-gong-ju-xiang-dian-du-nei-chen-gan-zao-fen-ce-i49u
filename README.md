# 干箱 · 义工工具箱电镀内衬干燥分层

河湾义修招募点在两个服务点周转工具箱。外层织物干了以后，箱底仍可能留有水分；泡棉和毡条曲线不可混用，临时称重不留签条又会遗漏。服务登记工具箱与物理衬盒，按同材台架参考解耦三通道干燥曲线，并结合现场双次复重和宽度复核签重新装箱。数据为合成演示。

| 角色 | 职责 |
|---|---|
| operator | 开干燥工单、收传感器包、提交分层和实重复秤 |
| admin | 录入衬盒与参考批、独立签复配 |
| viewer | 查看箱、参考批和装箱证据 |

1. 08:20 处理 `RIVER-BOX-04` 的 176 mm 毡衬槽。
2. 08:23 从 `LINER-CAB-12` 取 92.40 g 干态皮重的 `RIVER-F12`。
3. 08:30 称 105 g，建干燥工单，核对传感器包材质参数。
4. 08:48 运行 ICA，内芯尾段仍有湿度残余，继续干燥并另存曲线。
5. 09:04 新一轮内层估计合格，取天平两次复重。
6. 09:07 复重 92.80 g 和 92.96 g，保留秤单与传感器包编号。
7. 09:09 另一名主管核对闩签，恢复工具箱出借。

## 启动与调用

```sh
cp .env.example .env
docker compose config --quiet
docker compose up -d --build --wait
docker compose exec -T backend python -m scripts.seed_demo
```

`docker compose port gateway 80` 得到网关地址，`GET /health` 和 `GET /openapi.json` 查看服务。 `POST /auth/login` 收 `username`、`password` 并发 Bearer Token。演示 `admin`、`operator`、`viewer` 的密码依次为 `admin-wangxu-demo`、`operator-wangxu-demo`、`viewer-wangxu-demo`。

`GET /toolbox-inventory`、`GET /drying-references/felt` 查看库存及初始参考。 `POST /lining-runs` 开工，在子路径 `/sensor-packets` 上传、`/separation` 计算、`/reweighs` 复称，`/refit` 发回配。用 `GET /jobs/{id}` 看模型，`GET /lining-runs/{code}` 查随工案卷。

| 组件 | 职责 |
|---|---|
| Python 3.12 / FastAPI | 内衬、复重和夹装放行 |
| NumPy / scikit-learn | FastICA、深层信号校准 |
| PostgreSQL | 箱、衬、参考、传感包和复配 |
| Redis / Nginx | 心跳和网关 |
| Docker Compose | 五服务运行 |

`.env.example` 定义端口、DB、JWT、数据开关，首次可覆盖 `DEMO_ADMIN_PASSWORD`、`DEMO_OPERATOR_PASSWORD`、`DEMO_VIEWER_PASSWORD`。关闭演示 seed 用 `SEED_DEMO=false`。本机在 `backend/` 安装依赖后用 `DATABASE_URL`、`REDIS_URL`、`JWT_SECRET`、`PROJECT_ID` 运行 `uvicorn main:app` 和 `python -m core.queue_worker`。

## 模型

在同一材质的参考批上对白化三通道做 FastICA，取与独立内芯参考称量绝对相关最大的成分，并将其线性映射到残水克数。参考不足、秩不够、内芯成分相关过低时拒绝推算。目标包最后三点最大残水预估不超过 1.2 g 才建议通过。复重要求两次差距不超过 0.3 g 且高读数减干皮重不超过 1.5 g。当前曲线、分层和秤单同包，另签闩号。旧包保留追溯。材质和秤复核枚举见 `backend/domain/contracts.py` 与迁移 010/030。MIT License，见 [LICENSE](LICENSE)。
