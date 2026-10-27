# dsh-browser-lite

浏览器工具（原生 Playwright），源自 `dsh-tool-browser` 0.1.0，只放宽 peer 版本让它跑在当前的 dsh 上。

## 工具

`browser_navigate` / `browser_snapshot` / `browser_click` / `browser_type` / `browser_fill_form` / `browser_hover` / `browser_drag` / `browser_press_key` / `browser_select_option` / `browser_evaluate` / `browser_wait_for` / `browser_take_screenshot` / `browser_tabs` / `browser_open_tab` / `browser_switch_tab` / `browser_close_tab` / `browser_back` / `browser_console_messages`

## 配置（cordis.patch.yml）

| 键 | 说明 |
|---|---|
| `engine` | `chromium`（默认）或 `firefox`。实测 headless 单页 chromium 约 420MB，firefox 约 750MB，板子上选 chromium |
| `headless` | 默认 true |
| `idleCloseMs` | 空闲多久自动关浏览器（默认 5 分钟），省内存 |
| `outputDir` | 截图落盘目录 |
| `cookieFile` | 从 Firefox 配置文件导出的 cookies.json（登录态 + `cf_clearance`），只在需要登录的站点用 |
| `userAgent` | 覆盖 UA，跟导出 cookie 的浏览器的 UA 一致，否则 `cf_clearance` 会失效 |

## 内存提示

树莓派 8G 内存上同时开 chromium + 模型推理会抖，所以默认空闲 5 分钟自动关；
要长时间连续操作时把 `idleCloseMs` 调大，别让它在操作中间关掉。
