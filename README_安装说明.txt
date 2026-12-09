贪吃蛇 V2（修正版）

本版改进：
- iPhone 方向键改为 click/touch 兼容事件，解决触屏方向输入可能不响应的问题
- 开始前有明确准备界面，不会自动开始
- 蛇从棋盘中间出发，速度放慢
- 支持方向键、棋盘滑动、暂停、继续、重新开始
- 处理蛇尾格碰撞判定；得分与最高纪录保存
- 更新离线缓存版本为 snake-game-v2

更新到已有 GitHub 仓库：
1. 解压 ZIP。
2. 打开 https://github.com/beavernuc/my-snake-game
3. 逐个打开 index.html、manifest.webmanifest、sw.js，点击铅笔 Edit，再全选替换为新版对应文件内容，Commit changes。
   或者更简单：Code 页面 → Add file → Upload files，把新版全部文件拖入；GitHub 会提示同名文件更新，提交即可。
4. 保持 Settings → Pages 为 main / (root)。
5. iPhone Safari 重新打开 https://beavernuc.github.io/my-snake-game/ 。如果仍显示旧版，关闭桌面网页 App，从 Safari 打开并刷新；必要时删除旧桌面图标后重新“添加到主屏幕”。
