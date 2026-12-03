# 高考冲刺 600 分

面向高三学生的单用户学习工作台。可以录入模拟考试成绩、整理错题、生成百日学习计划并查看周复盘。作文批改和拍照识别需要另接模型。「600 分」是项目名称，不是提分承诺。界面的目标分、诊断和建议不能替代实际考试或教师判断。

## 本地试用

不需要账号或模型密钥。后端部署配置使用 Python 3.11，前端可用 Node.js 24 和 npm。从干净检出开始，不配置外部数据库或模型。先在一个终端启动后端：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ALLOWED_ORIGINS=http://127.0.0.1:3000 python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

后端启动时创建 SQLite 表，默认文件是 `backend/gaokao.db`。另开终端，从仓库根目录启动前端：

```bash
cd frontend
npm ci --ignore-scripts
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 npm run dev -- --hostname 127.0.0.1
```

访问 `http://127.0.0.1:3000/`，首页会转到工作台。可以录一条合成错题，例如数学题「1+1 等于多少」，再回到错题列表确认记录。后端 API 说明在 `http://127.0.0.1:8000/docs`。仅启动前端时，界面能加载，但不能完成数据读写。

不接模型也能试用成绩、手动错题、计划和周统计。AI 批改、拍照识别和类似题生成不是离线功能。若前端浏览器请求外部字体，字体加载失败时会使用系统字体。

## 验证与维护

| 文件或目录 | 用途 |
| --- | --- |
| [`frontend/src/app/`](frontend/src/app) | Next.js 页面与工作台入口。 |
| [`backend/app/main.py`](backend/app/main.py) | FastAPI 入口、路由和 CORS 配置。 |
| [`backend/app/services/`](backend/app/services) | 计划、分数诊断、错题复习、周统计和模型适配。 |
| [`backend/tests/`](backend/tests) 与 [`frontend/tests/`](frontend/tests) | 后端输入边界和前端日期回归。 |
| [`Dockerfile`](Dockerfile) 和 [`backend/`](backend) | 有容器和平台启动配置，不代表已验证上线。 |

装好上述依赖后，从仓库根目录运行：

```bash
(cd backend && .venv/bin/python -m unittest discover -s tests -v)
(cd frontend && npm test && npm run lint && NEXT_TELEMETRY_DISABLED=1 npm run build)
```

后端测试用内存 SQLite 和模拟模型响应。前端测试核对本地日期和界面代码约定。通过这些检查不代表浏览器交互、真实模型、部署或学习成效已经验证。

## 安全说明 / Security

- **单用户、无认证。** 所有请求共享一个默认用户（`DEFAULT_USER_ID` 默认是 `1`）。CORS 不是登录机制。不要把这一版本作为公开的多用户服务部署，也不要使用真实学生信息试用。
- **本地数据。** 默认使用 SQLite。可通过 `DATABASE_URL` 指定其他数据库。使用 PostgreSQL 时还需按 [依赖清单](backend/requirements.txt) 安装对应驱动。
- **外部模型。** 只有需要 AI 功能时才配置后端的 `GEMINI_API_KEY`（[获取密钥](https://aistudio.google.com/apikey)）。`GEMINI_MODEL` 可覆盖代码中的默认模型。批改、识别等操作会向 Gemini 发送必要的文字或图片，启用后的周复盘也会发送统计摘要。不要提交含姓名、学号等信息的素材或把密钥写进仓库。
- **本地地址。** `NEXT_PUBLIC_API_URL` 是前端 API 地址，不用于存放密钥。`ALLOWED_ORIGINS` 控制浏览器允许的来源。使用其他本地端口时，两端的配置应与实际地址一致。

安全问题按 [SECURITY.md](SECURITY.md) 私下报告。

## 关于作者

作者是中文培训师 **Tony（盛）**。欢迎 [关注作者](https://github.com/shengdabai) 或 [为本仓库点 Star](https://github.com/shengdabai/gaokao-600)。

- [gaokao-study-materials](https://github.com/shengdabai/gaokao-study-materials) — 高考备考资料
- [gaokao-review](https://github.com/shengdabai/gaokao-review) — 高考复习工具
- [gaokao-assistant](https://github.com/shengdabai/gaokao-assistant) — 高考备考助手

## License

本项目采用 [MIT License](./LICENSE) 开源。
