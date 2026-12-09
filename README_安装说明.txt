# 贪吃蛇 iPhone 版

## 文件
- `index.html`：游戏本体
- `manifest.webmanifest`、`sw.js`、`icons/`：添加到主屏幕及离线缓存所需文件

## iPhone 安装方式（推荐：免费 GitHub Pages）
iOS 的“添加到主屏幕”需要一个 HTTPS 网页地址；仅把 HTML 下载到“文件”App 通常不能完整安装成独立网页 App。

1. 在电脑上解压 `iphone_snake_game.zip`。
2. 登录 https://github.com/ 并创建一个公开仓库，例如 `my-snake-game`。
3. 在仓库中选择 **Add file → Upload files**，上传解压后的全部内容（上传 `index.html`、`manifest.webmanifest`、`sw.js` 和 `icons` 文件夹，不要只上传 ZIP）。
4. 选择 **Commit changes**。
5. 打开仓库 **Settings → Pages**；在 **Build and deployment** 中选择 **Deploy from a branch**，Branch 选 `main`，文件夹选 `/(root)`，保存。
6. 等待 Pages 发布完成，网址通常是 `https://你的GitHub用户名.github.io/my-snake-game/`。
7. 用 iPhone 的 **Safari** 打开这个网址。点底部“分享”按钮 → **添加到主屏幕** → 确认“打开为网页 App”（若出现）→ 添加。
8. 首次打开时保持联网片刻，让游戏资源缓存完成；之后可离线启动。

## 直接试玩
电脑或手机浏览器打开 `index.html` 也可试玩（部分浏览器会限制本地文件的 PWA 功能）。iPhone 推荐用上面的 HTTPS 安装方式。
