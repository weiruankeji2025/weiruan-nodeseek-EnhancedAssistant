> 🌐 **中文** | [English](README.en.md)

# NodeSeek 增强助手

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant)](https://github.com/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)

简洁高效的 NodeSeek 论坛增强油猴脚本，提供自动签到、关键字监控、交易追踪等实用功能。

## 功能亮点

| 功能 | 说明 |
|------|------|
| **自动签到** | 每日自动签到，支持随机/固定鸡腿模式 |
| **关键字监控** | 自定义关键字监控（3分钟轮询），支持精准/模糊匹配 |
| **关键字设置** | 可视化设置面板，无需编辑代码即可修改关键字 |
| **消息弹窗** | 关键字匹配时弹窗提醒，点击可跳转帖子 |
| **自动翻页** | 自动翻页浏览，可自定义翻页间隔（10-300秒） |
| **最新交易** | 侧边栏显示5个正在进行的交易（出售/求购） |
| **最新抽奖** | 侧边栏显示5个正在进行的抽奖帖，含开奖时间 |
| **已浏览标记** | 浏览过的帖子标红显示"[已浏览]"，避免重复查看 |
| **中奖提醒** | 自动检测参与的抽奖，中奖时弹窗通知 |
| **全页面显示** | 侧边栏在所有页面显示，随时查看信息 |
| **深色模式** | 自动适配系统深色主题 |

## 安装 / 使用

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 浏览器扩展
2. 点击安装脚本：[nodeseek-auto-checkin.user.js](./nodeseek-auto-checkin.user.js)
3. 访问 NodeSeek 论坛即可自动生效

安装后，页面右侧会显示侧边栏（屏幕宽度 > 800px 时），包含自动翻页、关键字设置、关键字监控、最新交易、最新抽奖等卡片。

### 自动翻页

1. 在侧边栏 **间隔(秒)** 输入框中设置翻页间隔（10-300秒）
2. 点击 **启动** 按钮开始自动翻页，倒计时显示距离下次翻页的时间
3. 点击 **停止** 暂停，点击 **下一页** 手动翻页

### 关键字设置（可视化）

1. 点击侧边栏 **⚙️ 关键字设置** 展开设置面板
2. 在输入框中编辑关键字，多个关键字用逗号分隔
3. 点击 **保存设置** 按钮保存，设置会自动持久化，刷新页面后依然有效

| 模式 | 说明 | 示例 |
|------|------|------|
| **精准匹配** | 标题必须包含完整关键词 | VPS, CN2, GIA |
| **模糊匹配** | 标题包含关键词即可 | 优惠, 特价, 免费 |

### 高级配置

如需修改默认配置，在 Tampermonkey 中编辑脚本，找到 `CONFIG` 对象：

```javascript
const CONFIG = {
    // 签到模式：true=随机鸡腿(0-10), false=固定5鸡腿
    RANDOM_MODE: true,
    TRADE_COUNT: 5,        // 交易显示数量
    LOTTERY_COUNT: 5,      // 抽奖显示数量
    // 默认关键字（首次使用时生效，之后以设置面板为准）
    KEYWORDS_EXACT: ['VPS', 'CN2', 'GIA'],
    KEYWORDS_FUZZY: ['优惠', '特价', '免费', '白嫖', '羊毛'],
    KEYWORD_MONITOR_INTERVAL: 180 * 1000, // 监控间隔（毫秒），默认3分钟，后台标签暂停
    KEYWORD_MONITOR_ENABLED: true,
    AUTO_PAGE_ENABLED: false,  // 是否自动启动
    AUTO_PAGE_INTERVAL: 60,    // 默认翻页间隔（秒）
    WIN_CHECK_INTERVAL: 10 * 60 * 1000  // 中奖检测间隔（毫秒）
};
```

签到模式：`RANDOM_MODE: true` 随机获得 0-10 个鸡腿（默认）；`false` 固定获得 5 个鸡腿。

### 常见问题

**Q: 侧边栏没有显示？** A: 侧边栏在屏幕宽度不大于 800px 时默认隐藏，可点「📌 助手」按钮强制显示，请调整浏览器窗口大小。

**Q: 关键字设置保存后没有生效？** A: 保存后会自动刷新关键字监控卡片，如果没有匹配结果会显示"暂无匹配"。

**Q: 如何关闭关键字监控？** A: 在脚本配置中将 `KEYWORD_MONITOR_ENABLED` 设置为 `false`。

### 更新日志（节选）

- **v2.7.0**：稳定版。签到/通知改北京时间；首页请求合并缓存、关键字监控降频至3分钟+抖动、后台暂停、失败退避（含429/403）；签到多标签锁+失败冷却；中奖检测轮换队列/过期清理/用户名正则转义/精确用户识别；设置与关键字校验；自动翻页间隔钳制10-300秒并校验下一页按钮；支持裸域名 nodeseek.com，补更新地址。登录态真机未测，欢迎反馈

- **v2.5.0**：新增自动翻页间隔自定义设置（10-300秒）；优化侧边栏布局与内存占用；已浏览记录保留时间优化为14天
- **v2.4.0**：侧边栏在所有页面显示；新增关键字可视化设置面板并持久化
- **v2.3.0**：新增自定义关键字监控、消息弹窗提醒、自动翻页
- **v2.0.0**：新增已浏览标记、中奖提醒、开奖时间显示
- **v1.0.0**：自动签到功能

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [weiruan-web](https://github.com/weiruankeji2025/weiruan-web) — 智能网页分析油猴脚本
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — 全网音乐下载油猴脚本

## License

[MIT](LICENSE)
