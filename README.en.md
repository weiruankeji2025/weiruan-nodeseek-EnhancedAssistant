> 🌐 [中文](README.md) | **English**

# NodeSeek Enhanced Assistant

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant)](https://github.com/weiruankeji2025/weiruan-nodeseek-EnhancedAssistant)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-weiruan.org-blue)](https://weiruan.org)

A clean, efficient userscript that enhances the NodeSeek forum with automatic check-in, keyword monitoring, trade tracking and more.

## Features

| Feature | Description |
|------|------|
| **Automatic check-in** | Daily automatic check-in, with random or fixed "chicken leg" (points) mode |
| **Keyword monitoring** | Real-time monitoring of custom keywords, exact or fuzzy matching |
| **Keyword settings** | Visual settings panel — change keywords without editing code |
| **Popup alerts** | A popup appears when a keyword matches; click to jump to the post |
| **Auto page-turning** | Automatically browse page by page, with a configurable interval (10–300 seconds) |
| **Latest trades** | Sidebar shows 5 ongoing trades (selling / buying) |
| **Latest giveaways** | Sidebar shows 5 ongoing giveaway posts, including draw times |
| **Viewed markers** | Posts you have viewed are shown in red with a "[已浏览]" (viewed) marker |
| **Win alerts** | Automatically checks giveaways you entered and pops up a notification if you win |
| **Shown on all pages** | The sidebar appears on every page |
| **Dark mode** | Automatically follows the system dark theme |

## Installation / Usage

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Click to install the script: [nodeseek-auto-checkin.user.js](./nodeseek-auto-checkin.user.js)
3. Visit the NodeSeek forum and it takes effect automatically

After installation, a sidebar appears on the right side of the page (when the screen is wider than 800px) with cards for auto page-turning, keyword settings, keyword monitoring, latest trades and latest giveaways.

### Auto page-turning

1. Set the interval (10–300 seconds) in the sidebar's **间隔(秒)** (interval in seconds) input
2. Click **启动** (Start); a countdown shows the time until the next page
3. Click **停止** (Stop) to pause, or **下一页** (Next page) to turn manually

### Keyword settings (visual)

1. Click **⚙️ 关键字设置** (Keyword settings) in the sidebar to expand the panel
2. Edit keywords in the input box, separated by commas
3. Click **保存设置** (Save settings); settings persist across page reloads

| Mode | Description | Examples |
|------|------|------|
| **Exact match** | The title must contain the full keyword | VPS, CN2, GIA |
| **Fuzzy match** | The title containing the keyword is enough | 优惠 (discount), 特价 (special price), 免费 (free) |

### Advanced configuration

To change defaults, edit the script in Tampermonkey and find the `CONFIG` object:

```javascript
const CONFIG = {
    // Check-in mode: true = random points (0-10), false = fixed 5 points
    RANDOM_MODE: true,
    TRADE_COUNT: 5,        // Number of trades shown
    LOTTERY_COUNT: 5,      // Number of giveaways shown
    // Default keywords (first run only; afterwards the settings panel wins)
    KEYWORDS_EXACT: ['VPS', 'CN2', 'GIA'],
    KEYWORDS_FUZZY: ['优惠', '特价', '免费', '白嫖', '羊毛'],
    KEYWORD_MONITOR_INTERVAL: 30 * 1000,  // Monitor interval (ms), default 30s
    KEYWORD_MONITOR_ENABLED: true,
    AUTO_PAGE_ENABLED: false,  // Auto-start page turning
    AUTO_PAGE_INTERVAL: 60,    // Default page-turn interval (seconds)
    WIN_CHECK_INTERVAL: 10 * 60 * 1000  // Win-check interval (ms)
};
```

Check-in mode: `RANDOM_MODE: true` gives a random 0–10 points (default); `false` gives a fixed 5 points.

### FAQ

**Q: The sidebar doesn't show?** A: It only appears when the screen is wider than 800px. Resize the browser window.

**Q: Saved keyword settings didn't take effect?** A: Saving refreshes the keyword-monitoring card automatically; if nothing matches it shows "暂无匹配" (no matches).

**Q: How do I turn off keyword monitoring?** A: Set `KEYWORD_MONITOR_ENABLED` to `false` in the script configuration.

### Changelog (excerpt)

- **v2.5.0**: Customizable auto page-turn interval (10–300 seconds); sidebar layout and memory usage optimized; viewed-post records kept for 14 days
- **v2.4.0**: Sidebar shown on all pages; visual keyword settings panel with persistence
- **v2.3.0**: Custom keyword monitoring, popup alerts, auto page-turning
- **v2.0.0**: Viewed markers, win alerts, giveaway draw times
- **v1.0.0**: Automatic check-in

## Related projects

- [WeiRuan Toolbox (all tools)](https://weiruan.org/index.php/tools/)
- [weiruan-web](https://github.com/weiruankeji2025/weiruan-web) — AI web page analysis userscript
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — music download userscript

## License

[MIT](LICENSE)


## v2.7.0

Stability release: Beijing-time dates, merged/cached homepage requests, 3-minute keyword polling with jitter, background-tab pause and failure backoff, check-in lock and cooldown, win-detection queue rotation/expiry/username escaping, settings validation, auto-page interval clamping, bare-domain support and update URLs. Not yet tested with a real logged-in session.
