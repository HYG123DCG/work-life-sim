# 打工人生模拟器 · 实时更新部署包

这个文件夹里的 3 个文件就是「永远打开就是最新版」的完整站点：

| 文件 | 作用 |
|---|---|
| `index.html` | 入口页（加载器）。每次访问都用 `no-store` 拉取 `game.html`，绕过浏览器缓存 |
| `game.html` | 游戏本体（当前 v2.1.4） |
| `version.json` | 版本号清单。游戏内会读它，发现新版本会弹出更新提示，更新前自动存档 |

打开 `index.html` 的链接即可开始游戏；`localStorage` 存档按域名保存，只要链接域名不变，更新游戏不会丢档。

---

## 方式一：GitHub Pages（推荐，免费、固定链接）

1. 注册/登录 GitHub，点 **New repository**，填个名字（例如 `work-life-sim`），选 **Public**，创建。
2. 在仓库页点 **Add file → Upload files**，把本文件夹的 `index.html`、`game.html`、`version.json` 三个文件拖进去，**Commit changes**。
3. 仓库 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/(root)**，点 **Save**
4. 等 1～2 分钟，页面顶部会出现地址：`https://<你的用户名>.github.io/work-life-sim/`
   这个链接发给任何人，打开就是最新版。

**以后更新只需要两步**：
1. 用新版 `game.html` 覆盖仓库里的 `game.html`
2. 把 `version.json` 里的 `"version"` 改成新版本号（例如 `"2.1.5"`）一起提交

浏览器可能还缓存着旧页面，但 `index.html` 每次都会重新拉 `game.html`，所以点开即最新。
旧存档在同一个域名下，不会因为覆盖文件而丢失（游戏内还会自动做存档迁移）。

---

## 方式二：Netlify Drop（最快，拖拽即上线）

1. 打开 <https://app.netlify.com/drop>
2. 把整个 `web` 文件夹拖进页面
3. 几秒后得到一个 `https://xxxx.netlify.app/` 链接，直接可分享
4. 以后要更新：登录 Netlify，进入该站点 → **Deploys → Drag and drop** 重新上传一次

不需要命令行，也不需要账号（未登录也能临时部署，登录后可长期保存）。

---

## 方式三：本机 / 局域网预览

双击 `本地开服.ps1`，会启动一个静态服务器并打印：

```
本机:   http://127.0.0.1:8080/
局域网: http://192.168.x.x:8080/
```

同一 WiFi 下的手机/电脑用局域网地址即可访问；关掉窗口即停止。
（这个方式只有同一网络能访问，不适合发给外网的人。）

---

## 自动更新是怎么工作的

1. `index.html` 用 `fetch('game.html?t=时间戳', {cache:'no-store'})` 取最新文件，再 `document.write` 出来 —— 浏览器缓存拦不住它。
2. 游戏启动时以及每 5 分钟会请求同目录的 `version.json`：
   - 若 `version` 与当前不一致 → 右下角弹出「🔄 发现新版本 vX」→ 点「立即更新」
   - 更新前会先 `saveGame()`，然后带时间戳刷新页面，存档完整保留
3. `game.html` 里也带了 `Cache-Control: no-store` 等 meta，进一步减少缓存问题。

> 注意：存档存在浏览器本地（localStorage），**换域名、换浏览器、清理浏览器数据、无痕模式都会丢档**。
> 想长期保存，请固定使用同一个链接，并定期备份（浏览器控制台执行
> `copy(localStorage.getItem('workLifeSave_v214'))` 可复制存档文本）。
