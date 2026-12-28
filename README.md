## iptv-list
自用 IPTV 直播源，同时提供 **TXT** 和 **M3U** 两种格式列表，按需选择使用。
## 测试地是中国四川，其它地方不知道能不能用
## 📡 订阅地址
> 优先使用 gh‑proxy 加速地址，国内网络访问更稳定

### ✅ M3U格式（适合：TiviMate、IPTV Smarters、Kodi、nPlayer、PotPlayer等标准M3U播放器）
加速订阅：

https://gh-proxy.com/https://raw.githubusercontent.com/guangzhongliou/iptv-list/refs/heads/main/IPTV-list.m3u


### ✅ TXT格式（适合：影视仓 / TVBox 系列播放器，`频道名,url` 逗号分隔格式）
加速订阅：

https://gh-proxy.com/https://raw.githubusercontent.com/guangzhongliou/iptv-list/refs/heads/main/IPTV-list.txt


## 📖 使用说明
1. 根据你的播放器类型，复制对应的订阅链接：
   - TiviMate、Kodi、nPlayer → 复制 **M3U** 链接
   - 影视仓、TVBox → 复制 **TXT** 链接
2. 打开播放器，选择「添加远程播放列表 / 网络订阅」，粘贴上面复制好的链接
3. 保存，加载频道；播放器内手动刷新列表即可获取仓库最新更新
4. ⚠️不要下载本地文件导入，本地文件不会自动同步更新源

> 小提示：**不要混用链接**，M3U播放器填txt链接会分类失效；TVBox填m3u也可能识别异常，务必选对对应格式链接。

## ⚠️ 免责声明
- 本列表仅用于个人学习、家庭本地测试使用。
- 所有直播源均搜集自互联网公开资源，**不保证稳定性、有效性，随时会失效，存在地域网络限制**。
- 禁止商用、二次分发。若源存在版权问题，请联系仓库进行删除。

## ❓ 常见问题
1. 加载失败：gh‑proxy公共代理偶尔临时失效，可以切换网络，尝试原始raw链接；浏览器访问链接，确认文件开头是否正常。
2. 列表加载出来，但频道黑屏/403：对应源已经失效或者有IP访问限制，等待仓库更新，或者换备选线路。
3. 播放卡顿：优先有线网络，播放器适当调大缓存；部分源对运营商网络有限制，可以切换手机流量测试。
4. 中文乱码：文件保存编码为UTF‑8，远程订阅一般不会出现乱码。
