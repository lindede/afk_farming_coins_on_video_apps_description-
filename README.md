# afk_farming_coins_on_video_apps_pro

基于 `scrcpy` + 视觉识别 + 自动化点击/滑动的多应用挂机刷金币工具。  
项目会按配置轮询多个短视频/资讯类 App，在设定时长内执行看视频、看广告、领奖励等动作。

## 功能概览

- 多 App 串行刷金（避免并行冲突）
- 支持按配置启用/禁用应用
- 支持通过环境变量临时覆盖本次要刷的应用列表
- 可配置每个 App 的刷金时长、视频/广告时长、金币阈值、冷却时间
- 支持页面异常截图与去重上报（`page_error`）

## 流程说明

整体数据流：

**scrcpy（手机投屏窗口）→ afk_farming（截图与调度）→ YOLO 分析服务（路由）→ 各 App 专用 YOLO 模型**

1. **scrcpy**：将手机屏幕镜像到 PC，形成固定标题的窗口；`afk_farming` 按 `config.yaml` 中的 `scrcpy.window_name` 捕获该窗口画面。
2. **afk_farming**：`FarmingScheduler` 按启用列表串行刷各 App；对每个 App 截屏后调用 `APIClient.analyze2`，请求体里带上当前应用的 `app_id`（对应字段 `video_app`）。
3. **YOLO 服务路由**：识别服务（默认 `network_service` 地址）收到请求后，根据 `video_app` / `app_id` 将推理分发到对应业务的 YOLO 流水线。
4. **各业务 YOLO**：典型路由如下（与 `config.yaml` 中 `app_id` 一致）：

   | `app_id` | 说明 |
   |----------|------|
   | `douyin_lite` | YOLO 抖音 |
   | `kuaishou_lite` | YOLO 快手 |
   | `hongguo` | YOLO 红果 |
   | `jinritoutiao_lite` | YOLO 头条 |
   | `wukong` | YOLO 悟空 |

识别结果（页面类别、元素框等）返回给 `afk_farming`，再由 `handlers` 决策点击或滑动；坐标会从服务侧的缩放尺寸映射回截图原图尺寸（见 `APIClient.analyze2`）。

```mermaid
flowchart LR
    A[scrcpy 投屏窗口] --> B["afk_farming（截图与调度）"]
    B --> C["YOLO 分析服务（video_app 路由）"]
    C --> D1["YOLO 抖音（douyin_lite）"]
    C --> D2["YOLO 快手（kuaishou_lite）"]
    C --> D3["YOLO 红果（hongguo）"]
    C --> D4["YOLO 头条（jinritoutiao_lite）"]
    C --> D5["YOLO 悟空（wukong）"]
    D1 --> B
    D2 --> B
    D3 --> B
    D4 --> B
    D5 --> B
```

## 项目结构

- `afk_farming/main.py`：程序入口
- `afk_farming/scheduler/farming_scheduler.py`：核心调度循环
- `afk_farming/apps/`：各 App 适配逻辑
- `afk_farming/handlers/`：页面识别后的行为策略
- `afk_farming/config/`：配置模型和加载逻辑
- `config.yaml`：运行配置
- `start_afk_farming.bat`：Windows 启动脚本示例

## 运行环境

- Windows（项目依赖 `pywin32`）
- Python `>=3.11`
- 已安装并可正常使用 `scrcpy`
- 可访问页面分析服务（默认 `localhost:8000`）

## 安装

```bash
pip install -r requirements.txt
```

或安装为可执行脚本：

```bash
pip install -e .
```

安装后可使用命令：

```bash
afk-farming --config config.yaml
```

## 配置说明（config.yaml）

常用顶层字段：

- `scrcpy.window_name`：目标窗口名（需与实际窗口一致）
- `scrcpy.window_size`：运行时强制窗口尺寸
- `network_service.host/port`：页面识别服务地址
- `network_service.image_size`：发送给识别服务的尺寸
- `scheduling.*`：轮询间隔、切换 App 等全局调度参数
- `default_cooldowns`：全局点击冷却
- `apps`：每个 App 的刷金参数（`enabled`、`farming_duration` 等）
- `page_error`：页面异常上报开关及去重参数

`apps` 中每项常见字段：

- `name`：应用显示名
- `app_id`：应用唯一标识（代码内用于路由）
- `enabled`：是否默认启用
- `farming_duration`：本轮刷金时长（秒）
- `ad_duration` / `video_duration`：广告/视频任务预估时长（秒）
- `coins_threshold`：触发某些策略的阈值
- `cooldowns`：覆盖全局冷却（可选）

## 启动方式

### 方式 1：直接运行模块

```bash
python -m afk_farming.main --config config.yaml --log-level INFO
```

### 方式 2：使用批处理脚本（Windows）

```bat
start_afk_farming.bat
```

脚本中示例：

- 激活 `conda` 环境 `farming`
- 设置 `ENABLED_APP_IDS`
- 执行 `python -m afk_farming.main`

## 临时指定本次刷哪些 App

通过环境变量 `ENABLED_APP_IDS` 控制，逗号分隔，示例：

```bat
set ENABLED_APP_IDS=douyin_lite,kuaishou_lite,hongguo
python -m afk_farming.main
```

仅会运行在 `config.yaml` 中已定义且匹配到的 `app_id`。

## 测试

```bash
pytest
```

## 常见问题

- 窗口名不匹配：检查 `scrcpy.window_name` 是否与实际窗口标题一致
- 坐标/点击偏移：确认 `scrcpy.window_size` 与当前窗口实际尺寸一致
- 识别服务调用失败：检查 `network_service.host/port` 与服务进程状态
- 无应用运行：检查 `apps[].enabled` 与 `ENABLED_APP_IDS` 是否为空或拼写错误

## 说明

本项目用于自动化技术研究与个人学习，请在遵守平台规则与当地法律法规前提下使用。
