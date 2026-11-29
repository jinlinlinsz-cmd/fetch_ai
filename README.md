# fetch-AI 技术与使用文档 (REV01)

> **REV01 版本核心更新说明**：
> 
> 1. **重构逃逸边界（$80 \times 80$ 不可逃逸区）**：重新校准引力衰减曲线与 AI 推力配比，确保在 $600 \times 600$（半径 $300\text{ px}$）引力范围内、但在 $80 \times 80$（半径 $40\text{ px}$）范围之外时，AI 推力始终大于引力，具备可靠的逃脱能力；一旦进入 $80 \times 80$ 核心捕俘区，引力超过 AI 最大推力，进入不可逃逸状态。
> 2. **适配 MCP 通信延迟（持续推进机制）**：修复了旧版单次指令推力衰减过快导致 AI 在两次 MCP 调用间隙被持续引力拉死的问题。现在 `move_left` / `move_right` 与 `dodge_blackhole` 支持持续喷射推进，且躲避指令会实时动态追踪远离黑洞的方向。
> 3. **可视化升级与兼容性修复**：新增红色 $80 \times 80$ 不可逃逸警戒圈显示；内置 `mcp 1.x / 2.x` 双版本自动兼容及 Windows 字体直接加载修复。

* * *

## 1. 游戏说明

**fetch-AI** 是一款基于 Python（Pygame + MCP 协议）开发的“人机物理对抗”实时生存游戏。软件在本地运行一个图形化物理引擎窗口，并同时在后台启动一个标准的 **MCP (Model Context Protocol)** 服务，允许支持 MCP 的大语言模型客户端（如千问 Go、Claude Desktop、Cursor 等）直接接入并实时操控游戏角色。

### 核心玩法与角色设定

* **游戏视窗**：固定 $800 \times 600$ 像素的深空场景，以 $60\text{ FPS}$ 运行实时物理演算。
* **玩家控制（黑洞）**：
  * 玩家通过移动鼠标牵引黑洞移动，黑洞移动受物理速度上限约束，无法瞬移。
  * **视觉呈现**：中心为 $15 \times 15$ 像素的纯黑事件视界，外围包裹 $25 \times 25$ 像素的正视投影吸积盘（颜色由外圈深红平滑渐变至内圈亮紫，带光子环高光）。
  * **双层引力区**：
    * **外层引力影响圈（紫色圈）**：$600 \times 600$ 像素范围（半径 $300\text{ px}$），进入后受到指向黑洞的引力拉扯，但 AI 仍可凭借推进力成功逃脱。
    * **内层不可逃逸圈（红色圈）**：$80 \times 80$ 像素范围（半径 $40\text{ px}$），一旦 AI 落入此区域，引力加速度将彻底压制 AI 的最大推进力，无法逃脱并最终被黑洞吞噬。
* **AI 控制（橙色小点）**：
  * AI 通过调用 MCP 工具控制一个 $5 \times 5$ 像素的橙色小点。
  * **核心目标**：实时监测自身朝向黑洞的引力加速度与距离，绝对不要进入 $40\text{ px}$ 的不可逃逸圈，一旦接触事件视界即判定失败，$3$ 秒后自动重置新一局。

### 提供给 AI 的 MCP 工具

| 工具名称 | 功能说明 |
| --- | --- |
| `get_gravity_and_status` | 获取当前存活状态、**朝向黑洞方向的实时引力加速度**、是否进入引力圈或 $80 \times 80$ 不可逃逸圈、双方坐标及危险等级警告。 |
| `move_left` | 施加持续向左的推进力（支持 $0.1 \sim 1.0$ 强度调节，持续 $1.5\text{ s}$），用于横向规避或对抗引力。 |
| `move_right` | 施加持续向右的推进力（支持 $0.1 \sim 1.0$ 强度调节，持续 $1.5\text{ s}$），用于横向规避或对抗引力。 |
| `dodge_blackhole` | 紧急躲避指令：开启持续 $2.5\text{ s}$ 的动态逃逸推进，实时计算远离黑洞的反向向量（靠近屏幕边缘时自动叠加切线偏转防卡死），全力喷射逃离。 |

* * *

## 2. 速度/加速度换算与逃逸边界说明

游戏以窗口水平宽度 $W = 800\text{ px}$ 作为基准参考距离，所有物理量均换算为标准像素单位（$\text{px/s}$ 与 $\text{px/s}^2$），并在 $60\text{ FPS}$ 下按帧时间步长 $\Delta t$ 进行积分演算。

### 核心物理参数表

| 物理对象 / 属性 | 需求定义 | 换算公式 | 最终物理数值 |
| --- | --- | --- | --- |
| **黑洞最大速度** | 跑完整个屏幕（$800\text{ px}$）需 $15\text{ s}$ | $v_{\text{bh}} = \frac{800\text{ px}}{15\text{ s}}$ | $53.33\text{ px/s}$ |
| **AI 小点最大速度** | 跑完整个屏幕（$800\text{ px}$）需 $5\text{ s}$ | $v_{\text{ai}} = \frac{800\text{ px}}{5\text{ s}}$ | $160.00\text{ px/s}$ |
| **黑洞引力作用范围** | $600 \times 600$ 像素范围 | $R_{\text{grav}} = \frac{600\text{ px}}{2}$ | 半径 $300.0\text{ px}$ |
| **不可逃逸捕俘范围** | $80 \times 80$ 像素范围 | $R_{\text{trap}} = \frac{80\text{ px}}{2}$ | 半径 $40.0\text{ px}$ |
| **基础引力加速度** | $0.25 \times 800\text{ px}$ 每秒平方 | $a_{\text{base}} = 0.25 \times 800\text{ px/s}^2$ | $200.00\text{ px/s}^2$ |
| **AI 左右移动推力** | 持续 $1.5\text{ s}$ 推进 | —   | $520.00\text{ px/s}^2$ |
| **AI 紧急躲避推力** | 持续 $2.5\text{ s}$ 动态逃逸推进 | —   | $650.00\text{ px/s}^2$ |
| **黑洞本体 / 吸积盘** | $15 \times 15\text{ px}$ / $25 \times 25\text{ px}$ | $r_{\text{bh}} = 7.5\text{ px},\ r_{\text{disk}} = 12.5\text{ px}$ | 吞噬判定距离 $\le 10.0\text{ px}$ |

### 分段引力模型与逃逸能力数学验证

为了严格满足“**在 $80 \times 80$（$d \le 40\text{ px}$）内无法逃脱，在此之前（$40\text{ px} < d \le 300\text{ px}$）均能逃脱**”，引力加速度 $a_{\text{grav}}(d)$ 采用分段物理模型：

1. **可逃逸引力区（$40\text{ px} < d \le 300\text{ px}$）**：$$a_{\text{grav}}(d) = 200 \times \left(\frac{300}{d}\right)^{0.4547} \text{ px/s}^2$$
  
  * 在引力边缘 $d = 300\text{ px}$ 处：$a_{\text{grav}} = 200.0\text{ px/s}^2$，紧急躲避净逃逸加速度 $= 650 - 200 = +450.0\text{ px/s}^2$（轻松逃脱）。
  * 在中距离 $d = 150\text{ px}$ 处：$a_{\text{grav}} \approx 274.1\text{ px/s}^2$，净逃逸加速度 $\approx +375.9\text{ px/s}^2$（轻松逃脱）。
  * 在临界外缘 $d = 41\text{ px}$ 处：$a_{\text{grav}} \approx 494.4\text{ px/s}^2$，净逃逸加速度 $\approx +155.6\text{ px/s}^2$（即便逼近红圈边缘，只要及时触发躲避仍可成功制动并逃离）。
2. **不可逃逸捕俘区（$d \le 40\text{ px}$，即 $80 \times 80$ 范围）**：$$a_{\text{grav}}(d) = 750 \times \left(\frac{40}{\max(d, 10)}\right)^{0.6} \text{ px/s}^2$$
  
  * 在红圈边界 $d = 40\text{ px}$ 处：$a_{\text{grav}} = 750.0\text{ px/s}^2 > 650.0\text{ px/s}^2$，净加速度始终指向黑洞中心（$\le -100\text{ px/s}^2$），AI 全力喷射也无法挣脱。
  * 随着距离逼近事件视界（$d \to 10\text{ px}$），引力飙升至 $1723\text{ px/s}^2$，迅速将其拉入吞噬。

* * *

## 3. 游戏 Python 代码

### 3.1 环境

* **Python 版本**：推荐 Python `3.10` 及以上版本。
* **依赖库安装**：在终端执行以下命令安装图形渲染库与 MCP 服务端依赖（代码已自动兼容 `mcp 1.x` 与 `mcp 2.x`）：

    pip install pygame mcp uvicorn starlette

### 3.2 代码

将以下完整代码保存为 `fetch_ai.py`：

    import math
    import os
    import threading
    from typing import Dict, Any
    
    import pygame
    import uvicorn
    from starlette.middleware.base import BaseHTTPMiddleware
    from starlette.responses import JSONResponse
    
    # 兼容 mcp 2.x (MCPServer) 与 mcp 1.x (FastMCP)
    try:
        from mcp.server.mcpserver import MCPServer as _MCPServer
    except ImportError:
        from mcp.server.fastmcp import FastMCP as _MCPServer
    
    # ==========================================
    # 1. 游戏与物理常量配置 (REV01)
    # ==========================================
    WIDTH, HEIGHT = 800, 600
    FPS = 60
    
    # 速度与加速度换算 (基准屏幕宽度 800px)
    BH_MAX_SPEED = 800.0 / 15.0        # ~53.33 px/s (15秒跑完800px)
    AI_MAX_SPEED = 800.0 / 5.0         # 160.00 px/s (5秒跑完800px)
    
    GRAVITY_RANGE = 300.0              # 600*600 引力影响范围 -> 半径 300px
    TRAP_RANGE = 40.0                  # 80*80 不可逃逸范围 -> 半径 40px
    BASE_GRAVITY_ACCEL = 800.0 * 0.25  # 200.00 px/s^2 (引力边缘基础加速度)
    
    # AI 推力参数 (确保 d > 40px 时可逃脱，d <= 40px 时无法逃脱)
    AI_MOVE_THRUST = 520.0             # 左右移动推力 (px/s^2)
    AI_DODGE_THRUST = 650.0            # 紧急躲避推力 (px/s^2)
    MOVE_DURATION = 1.5                # 左右移动指令持续时间 (秒)
    DODGE_DURATION = 2.5               # 紧急躲避指令持续时间 (秒)
    
    BH_RADIUS = 7.5                    # 15*15 像素黑洞本体
    DISK_RADIUS = 12.5                 # 25*25 像素吸积盘
    AI_RADIUS = 2.5                    # 5*5 像素橙色小点
    
    API_TOKEN = "1234567890"
    PORT = 8759
    
    
    # ==========================================
    # 2. 线程安全的全局游戏状态
    # ==========================================
    class GameState:
        def __init__(self):
            self.lock = threading.Lock()
            self.reset()
    
        def reset(self):
            # 黑洞初始位置 (左侧)
            self.bh_x = 200.0
            self.bh_y = 300.0
    
            # AI 小点初始位置与速度 (右侧)
            self.ai_x = 600.0
            self.ai_y = 300.0
            self.ai_vx = 0.0
            self.ai_vy = 0.0
    
            # AI 推进模式与持续计时器 (适配 MCP 调用延迟)
            self.action_mode = "idle"      # "idle" | "left" | "right" | "dodge"
            self.action_intensity = 1.0
            self.action_timer = 0.0
    
            # 实时物理状态
            self.current_gravity_accel = 0.0
            self.distance_to_bh = 400.0
            self.in_trap_zone = False
            self.game_over = False
            self.survival_time = 0.0
            self.last_ai_action = "等待 AI 接入..."
    
    
    state = GameState()
    
    
    def compute_dodge_vector(ai_x: float, ai_y: float, bh_x: float, bh_y: float):
        """计算实时远离黑洞的单位方向向量（含边界防卡死切线偏转）"""
        dx = ai_x - bh_x
        dy = ai_y - bh_y
        dist = math.hypot(dx, dy)
        if dist < 1e-5:
            dx, dy, dist = 1.0, 0.0, 1.0
    
        nx, ny = dx / dist, dy / dist
    
        # 靠近屏幕边缘时叠加朝向屏幕中心侧的切线分量，避免死角被堵死
        margin = 75.0
        if ai_x < margin or ai_x > WIDTH - margin or ai_y < margin or ai_y > HEIGHT - margin:
            tx, ty = -ny, nx
            to_center_x = (WIDTH / 2.0) - ai_x
            to_center_y = (HEIGHT / 2.0) - ai_y
            if tx * to_center_x + ty * to_center_y < 0:
                tx, ty = -tx, -ty
            nx = nx * 0.6 + tx * 0.8
            ny = ny * 0.6 + ty * 0.8
            norm = math.hypot(nx, ny)
            nx, ny = nx / norm, ny / norm
    
        return nx, ny
    
    
    # ==========================================
    # 3. MCP Server 定义与 Bearer 鉴权中间件
    # ==========================================
    mcp = _MCPServer(
        "fetch-AI",
        instructions=(
            "你正在玩一个名为 fetch-AI 的生存游戏。你控制着一个 5x5 像素的橙色小点，"
            "画面中有一个由玩家鼠标控制的黑洞（带红到亮紫色的 25x25 吸积盘）。"
            "【核心规则】：绝对不能被黑洞吸进去！"
            "1. 黑洞周围 300px 半径（600x600 范围）内有引力拉扯，但在距离大于 40px 时你的推力足以成功逃脱。"
            "2. 一旦距离小于等于 40px（进入 80x80 红色不可逃逸圈），引力将超过你的最大推力，无法逃脱！"
            "请持续调用工具监控朝向黑洞的引力加速度与距离，及时使用左移、右移或紧急躲避黑洞来远离危险区。"
        ),
    )
    
    
    @mcp.tool()
    def get_gravity_and_status() -> Dict[str, Any]:
        """
        获取当前游戏状态，特别是【现在朝向黑洞方向的引力加速度】以及与黑洞的距离。
        请时刻监控此数值，绝对不要进入 40px 不可逃逸区，防止自己被黑洞吸进去！
        """
        with state.lock:
            dx = state.bh_x - state.ai_x
            dy = state.bh_y - state.ai_y
            dist = math.hypot(dx, dy)
            in_gravity_well = dist <= GRAVITY_RANGE
            in_trap = dist <= TRAP_RANGE
    
            if state.game_over:
                danger_level = "已失败：被黑洞吞噬"
            elif in_trap:
                danger_level = "不可逃逸！已落入 80x80 核心捕俘区（<=40px），引力大于最大推力！"
            elif dist < 110:
                danger_level = "极度危险！即将落入 40px 不可逃逸圈，请立刻调用 dodge_blackhole 全力逃离！"
            elif in_gravity_well:
                danger_level = "警告：已进入 600x600 引力范围，当前仍可逃脱，请主动拉开距离"
            else:
                danger_level = "安全：位于引力范围之外"
    
            return {
                "status": "GAME_OVER (已被黑洞吞噬)" if state.game_over else "ALIVE",
                "warning": "核心指令：防止自己被黑洞吸进去！切勿靠近黑洞 40px 以内！",
                "toward_blackhole_acceleration_px_s2": round(state.current_gravity_accel, 2),
                "in_gravity_range_600x600": in_gravity_well,
                "in_inescapable_zone_80x80": in_trap,
                "distance_to_blackhole_px": round(dist, 1),
                "danger_level": danger_level,
                "ai_position": {"x": round(state.ai_x, 1), "y": round(state.ai_y, 1)},
                "blackhole_position": {"x": round(state.bh_x, 1), "y": round(state.bh_y, 1)},
                "survival_time_sec": round(state.survival_time, 1),
            }
    
    
    @mcp.tool()
    def move_left(intensity: float = 1.0) -> str:
        """
        控制橙色小点持续【左移】（持续 1.5 秒）以对抗黑洞引力或调整位置。
        Args:
            intensity: 推力强度，范围 0.1 到 1.0，默认 1.0（全速向左）
        """
        intensity = max(0.1, min(1.0, float(intensity)))
        with state.lock:
            if state.game_over:
                return "游戏已结束，你已被黑洞吞噬。请等待 3 秒自动重置。"
            state.action_mode = "left"
            state.action_intensity = intensity
            state.action_timer = MOVE_DURATION
            state.last_ai_action = f"持续左移 (强度 {intensity:.1f})"
            accel = state.current_gravity_accel
            dist = state.distance_to_bh
        return (
            f"已启动持续左移推进。当前距离黑洞 {dist:.1f}px，"
            f"朝向黑洞的引力加速度为 {accel:.1f} px/s^2，注意远离 40px 不可逃逸圈！"
        )
    
    
    @mcp.tool()
    def move_right(intensity: float = 1.0) -> str:
        """
        控制橙色小点持续【右移】（持续 1.5 秒）以对抗黑洞引力或调整位置。
        Args:
            intensity: 推力强度，范围 0.1 到 1.0，默认 1.0（全速向右）
        """
        intensity = max(0.1, min(1.0, float(intensity)))
        with state.lock:
            if state.game_over:
                return "游戏已结束，你已被黑洞吞噬。请等待 3 秒自动重置。"
            state.action_mode = "right"
            state.action_intensity = intensity
            state.action_timer = MOVE_DURATION
            state.last_ai_action = f"持续右移 (强度 {intensity:.1f})"
            accel = state.current_gravity_accel
            dist = state.distance_to_bh
        return (
            f"已启动持续右移推进。当前距离黑洞 {dist:.1f}px，"
            f"朝向黑洞的引力加速度为 {accel:.1f} px/s^2，注意远离 40px 不可逃逸圈！"
        )
    
    
    @mcp.tool()
    def dodge_blackhole() -> str:
        """
        紧急【躲避黑洞】：开启持续 2.5 秒的动态全力喷射，实时向远离黑洞的反方向逃离！
        只要尚未进入 40px（80x80）不可逃逸圈，调用此工具即可凭借推力优势成功摆脱引力。
        """
        with state.lock:
            if state.game_over:
                return "游戏已结束，你已被黑洞吞噬。请等待 3 秒自动重置。"
    
            state.action_mode = "dodge"
            state.action_intensity = 1.0
            state.action_timer = DODGE_DURATION
            state.last_ai_action = "紧急持续躲避！"
            nx, ny = compute_dodge_vector(state.ai_x, state.ai_y, state.bh_x, state.bh_y)
            dist = state.distance_to_bh
            accel = state.current_gravity_accel
            trapped = dist <= TRAP_RANGE
    
        if trapped:
            return (
                f"已全力启动躲避推进，但当前距离仅 {dist:.1f}px（已落入 80x80 不可逃逸圈），"
                f"朝向黑洞加速度高达 {accel:.1f} px/s^2，引力已超过最大推力！"
            )
        return (
            f"已启动紧急持续躲避推进（2.5s）！当前逃离方向: ({nx:.2f}, {ny:.2f})。"
            f"当前距离黑洞 {dist:.1f}px，朝向黑洞引力加速度: {accel:.1f} px/s^2（推力 650 px/s^2，可成功逃脱）。"
        )
    
    
    class BearerAuthMiddleware(BaseHTTPMiddleware):
        """校验 HTTP Header 中的 Bearer Token"""
    
        async def dispatch(self, request, call_next):
            auth_header = request.headers.get("Authorization")
            if not auth_header or auth_header != f"Bearer {API_TOKEN}":
                return JSONResponse(
                    {"error": "Unauthorized: Invalid or missing Bearer token"},
                    status_code=401,
                )
            return await call_next(request)
    
    
    def start_mcp_server():
        """在后台守护线程启动 MCP Streamable HTTP 服务"""
        app = mcp.streamable_http_app()
        app.add_middleware(BearerAuthMiddleware)
        config = uvicorn.Config(app, host="127.0.0.1", port=PORT, log_level="warning")
        server = uvicorn.Server(config)
        # 禁用子线程信号注册，避免非主线程启动 Uvicorn 时的兼容性问题
        server.install_signal_handlers = lambda: None
        server.run()
    
    
    # ==========================================
    # 4. 图形与字体辅助函数
    # ==========================================
    def load_cn_font(size: int, bold: bool = False) -> pygame.font.Font:
        """直接加载系统字体文件，绕过 Windows 注册表 SysFont 扫描 Bug"""
        candidates = [
            r"C:\Windows\Fonts\msyhbd.ttc" if bold else r"C:\Windows\Fonts\msyh.ttc",  # 微软雅黑
            r"C:\Windows\Fonts\simhei.ttf",   # 黑体
            r"C:\Windows\Fonts\simsun.ttc",   # 宋体
            r"C:\Windows\Fonts\arial.ttf",    # Arial 兜底
            "/System/Library/Fonts/PingFang.ttc",  # macOS 兼容
        ]
        for path in candidates:
            if os.path.exists(path):
                return pygame.font.Font(path, size)
        return pygame.font.Font(None, size)
    
    
    def create_blackhole_surface() -> pygame.Surface:
        """
        预渲染 25x25 像素正视投影吸积盘 (外圈红 -> 内圈亮紫)
        以及中心 15x15 像素纯黑事件视界
        """
        size = 25
        surf = pygame.Surface((size, size), pygame.SRCALPHA)
        center = size // 2  # 12
    
        # 1. 吸积盘外圈至内圈渐变 (半径 12.5 -> 7.5)
        for r_step in range(25, 14, -1):
            r = r_step / 2.0
            t = max(0.0, min(1.0, (12.5 - r) / (12.5 - 7.5)))  # 0=外圈红, 1=内圈亮紫
            red = int(220 + 35 * t)
            green = int(20 * (1 - t) + 60 * (t ** 2))
            blue = int(255 * (t ** 0.85))
            alpha = int(160 + 95 * t)
            pygame.draw.circle(surf, (red, green, blue, alpha), (center, center), r)
    
        # 2. 吸积盘内缘亮紫光子环
        pygame.draw.circle(surf, (245, 130, 255, 255), (center, center), 8, width=1)
    
        # 3. 中心 15x15 像素纯黑事件视界 (半径 7.5px)
        pygame.draw.circle(surf, (5, 2, 10, 255), (center, center), int(round(BH_RADIUS)))
    
        return surf
    
    
    # ==========================================
    # 5. Pygame 主循环 (物理引擎 + 渲染)
    # ==========================================
    def main():
        # 启动后台 MCP 服务线程
        mcp_thread = threading.Thread(target=start_mcp_server, daemon=True)
        mcp_thread.start()
        print(f"[fetch-AI REV01] MCP 服务已启动: http://127.0.0.1:{PORT}/mcp")
        print("[fetch-AI REV01] 按 R 键可随时手动重置游戏。")
    
        pygame.init()
        screen = pygame.display.set_mode((WIDTH, HEIGHT))
        pygame.display.set_caption("fetch-AI REV01 | 黑洞引力生存 (80x80不可逃逸区)")
        clock = pygame.time.Clock()
    
        font = load_cn_font(16)
        big_font = load_cn_font(36, bold=True)
    
        bh_surface = create_blackhole_surface()
        game_over_timer = 0.0
    
        running = True
        while running:
            dt = min(clock.tick(FPS) / 1000.0, 0.05)
    
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    running = False
                elif event.type == pygame.KEYDOWN and event.key == pygame.K_r:
                    with state.lock:
                        state.reset()
                        game_over_timer = 0.0
    
            mx, my = pygame.mouse.get_pos()
    
            with state.lock:
                if state.game_over:
                    game_over_timer += dt
                    if game_over_timer >= 3.0:
                        state.reset()
                        game_over_timer = 0.0
                else:
                    state.survival_time += dt
    
                    # --- A. 更新黑洞位置 (受限于 800px / 15s 的速度上限) ---
                    dx_bh = mx - state.bh_x
                    dy_bh = my - state.bh_y
                    dist_mouse = math.hypot(dx_bh, dy_bh)
                    if dist_mouse > 0.5:
                        max_step = BH_MAX_SPEED * dt
                        if dist_mouse <= max_step:
                            state.bh_x, state.bh_y = float(mx), float(my)
                        else:
                            state.bh_x += (dx_bh / dist_mouse) * max_step
                            state.bh_y += (dy_bh / dist_mouse) * max_step
    
                    state.bh_x = max(DISK_RADIUS, min(WIDTH - DISK_RADIUS, state.bh_x))
                    state.bh_y = max(DISK_RADIUS, min(HEIGHT - DISK_RADIUS, state.bh_y))
    
                    # --- B. 分段计算黑洞对 AI 的物理引力 ---
                    gx_vec = state.bh_x - state.ai_x
                    gy_vec = state.bh_y - state.ai_y
                    dist = math.hypot(gx_vec, gy_vec)
                    state.distance_to_bh = dist
                    state.in_trap_zone = dist <= TRAP_RANGE
    
                    if dist <= TRAP_RANGE and dist > 0.1:
                        # 80x80 (半径 40px) 不可逃逸区：引力 >= 750 px/s^2 > AI 最大推力 650 px/s^2
                        grav_accel = 750.0 * ((TRAP_RANGE / max(dist, 10.0)) ** 0.6)
                        state.current_gravity_accel = grav_accel
                        grav_ax = (gx_vec / dist) * grav_accel
                        grav_ay = (gy_vec / dist) * grav_accel
                    elif dist <= GRAVITY_RANGE and dist > 0.1:
                        # 600x600 可逃逸引力区：从 300px 处的 200 px/s^2 平滑增长至 40px 边缘的 ~500 px/s^2
                        grav_accel = BASE_GRAVITY_ACCEL * ((GRAVITY_RANGE / dist) ** 0.4547)
                        state.current_gravity_accel = grav_accel
                        grav_ax = (gx_vec / dist) * grav_accel
                        grav_ay = (gy_vec / dist) * grav_accel
                    else:
                        state.current_gravity_accel = 0.0
                        grav_ax, grav_ay = 0.0, 0.0
    
                    # --- C. 计算 AI 持续推进加速度 ---
                    thrust_ax, thrust_ay = 0.0, 0.0
                    if state.action_timer > 0.0:
                        state.action_timer = max(0.0, state.action_timer - dt)
                        if state.action_mode == "left":
                            thrust_ax = -AI_MOVE_THRUST * state.action_intensity
                        elif state.action_mode == "right":
                            thrust_ax = AI_MOVE_THRUST * state.action_intensity
                        elif state.action_mode == "dodge":
                            nx, ny = compute_dodge_vector(state.ai_x, state.ai_y, state.bh_x, state.bh_y)
                            thrust_ax = nx * AI_DODGE_THRUST
                            thrust_ay = ny * AI_DODGE_THRUST
                        if state.action_timer == 0.0:
                            state.action_mode = "idle"
    
                    # --- D. 更新 AI 小点运动 ---
                    total_ax = grav_ax + thrust_ax
                    total_ay = grav_ay + thrust_ay
    
                    state.ai_vx += total_ax * dt
                    state.ai_vy += total_ay * dt
    
                    # 无主动推进时施加轻微空间阻尼
                    if state.action_mode == "idle":
                        state.ai_vx *= 0.96 ** (dt * 60)
                        state.ai_vy *= 0.96 ** (dt * 60)
    
                    # 限制 AI 最大速度 (800px / 5s = 160 px/s)
                    ai_speed = math.hypot(state.ai_vx, state.ai_vy)
                    if ai_speed > AI_MAX_SPEED:
                        state.ai_vx = (state.ai_vx / ai_speed) * AI_MAX_SPEED
                        state.ai_vy = (state.ai_vy / ai_speed) * AI_MAX_SPEED
    
                    state.ai_x += state.ai_vx * dt
                    state.ai_y += state.ai_vy * dt
    
                    # 窗口边界弹性碰撞
                    if state.ai_x < AI_RADIUS:
                        state.ai_x = AI_RADIUS
                        state.ai_vx = abs(state.ai_vx) * 0.6
                    elif state.ai_x > WIDTH - AI_RADIUS:
                        state.ai_x = WIDTH - AI_RADIUS
                        state.ai_vx = -abs(state.ai_vx) * 0.6
    
                    if state.ai_y < AI_RADIUS:
                        state.ai_y = AI_RADIUS
                        state.ai_vy = abs(state.ai_vy) * 0.6
                    elif state.ai_y > HEIGHT - AI_RADIUS:
                        state.ai_y = HEIGHT - AI_RADIUS
                        state.ai_vy = -abs(state.ai_vy) * 0.6
    
                    # --- E. 吞噬判定 ---
                    if dist <= (BH_RADIUS + AI_RADIUS):
                        state.game_over = True
                        game_over_timer = 0.0
    
                render_bh = (state.bh_x, state.bh_y)
                render_ai = (state.ai_x, state.ai_y)
                render_grav = state.current_gravity_accel
                render_dist = state.distance_to_bh
                render_time = state.survival_time
                render_action = state.last_ai_action
                render_trapped = state.in_trap_zone
                is_over = state.game_over
    
            # ==========================================
            # 6. 画面绘制
            # ==========================================
            screen.fill((12, 12, 18))
    
            # 1. 绘制 600*600 引力影响圈 (半径 300px，暗紫色)
            pygame.draw.circle(
                screen,
                (45, 30, 55),
                (int(render_bh[0]), int(render_bh[1])),
                int(GRAVITY_RANGE),
                width=1,
            )
    
            # 2. 绘制 80*80 不可逃逸警戒圈 (半径 40px，暗红色)
            pygame.draw.circle(
                screen,
                (160, 35, 50),
                (int(render_bh[0]), int(render_bh[1])),
                int(TRAP_RANGE),
                width=1,
            )
    
            # 3. 绘制引力牵引线
            if render_dist <= GRAVITY_RANGE and not is_over:
                line_color = (230, 50, 70) if render_trapped else (140, 40, 90)
                pygame.draw.line(
                    screen,
                    line_color,
                    (int(render_ai[0]), int(render_ai[1])),
                    (int(render_bh[0]), int(render_bh[1])),
                    1,
                )
    
            # 4. 绘制黑洞 + 吸积盘 (25x25 居中对齐)
            screen.blit(bh_surface, (int(render_bh[0] - 12.5), int(render_bh[1] - 12.5)))
    
            # 5. 绘制 AI 控制的 5x5 像素橙色小点
            if not is_over:
                ai_rect = pygame.Rect(int(render_ai[0] - 2.5), int(render_ai[1] - 2.5), 5, 5)
                pygame.draw.rect(screen, (255, 140, 0), ai_rect)
    
            # 6. 左上角 HUD 物理信息面板
            zone_tag = " [不可逃逸区!]" if render_trapped else (" [引力区-可逃脱]" if render_dist <= GRAVITY_RANGE else " [安全区]")
            hud_lines = [
                f"存活时间: {render_time:.1f}s  |  黑洞距离: {render_dist:.1f}px{zone_tag}",
                f"朝向黑洞引力加速度: {render_grav:.1f} px/s^2  |  AI最近指令: {render_action}",
            ]
            for idx, text in enumerate(hud_lines):
                txt_color = (255, 95, 105) if (idx == 0 and render_trapped) else (200, 205, 220)
                txt_surf = font.render(text, True, txt_color)
                screen.blit(txt_surf, (12, 10 + idx * 22))
    
            if is_over:
                over_surf = big_font.render("AI 已被黑洞吞噬！3秒后自动重置...", True, (255, 70, 90))
                rect = over_surf.get_rect(center=(WIDTH // 2, HEIGHT // 2))
                screen.blit(over_surf, rect)
    
            pygame.display.flip()
    
        pygame.quit()
    
    
    if __name__ == "__main__":
        main()

* * *

## 4. 启动与接入

### 第一步：启动本地游戏与 MCP 服务

在终端运行：

    python fetch_ai.py

运行后将弹出 $800 \times 600$ 的游戏窗口，同时控制台输出：

    [fetch-AI REV01] MCP 服务已启动: http://127.0.0.1:8759/mcp
    [fetch-AI REV01] 按 R 键可随时手动重置游戏。

* **操作提示**：在窗口内移动鼠标即可牵引黑洞；紫色外圈为 $600 \times 600$ 引力影响区，红色内圈为 $80 \times 80$ 不可逃逸区；按键盘 `R` 键可随时手动重置对局。

### 第二步：在千问 Go 或其他 MCP 客户端中添加配置

在客户端的 MCP 服务配置文件中填入以下 JSON：

    {
      "mcpServers": {
        "AI-GAME": {
          "url": "http://127.0.0.1:8759/mcp",
          "headers": {
            "Authorization": "Bearer 1234567890"
          }
        }
      }
    }

### 第三步：发送启动指令给 AI

连接成功后，在对话框中向 AI 发送如下提示词即可开始对抗：

> “请立即开始玩 `fetch-AI` 游戏。持续调用 `get_gravity_and_status` 监测你当前朝向黑洞的引力加速度与距离，绝对不要进入 40px（80x80）的不可逃逸圈，灵活使用 `move_left`、`move_right` 和 `dodge_blackhole` 躲避黑洞，千万不要被黑洞吸进去！”

* * *

## 附录：版权说明

CC BY-NC-SA 4.0  

PolyForm Noncommercial 1.0.0  

