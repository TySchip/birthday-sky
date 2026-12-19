<div align="center">

# Birthday Sky

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=26&amp;pause=1200&amp;color=38BDF8&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Birthday%20Sky;A%20birthday%20wish%20in%20one%20HTML%20file" alt="Birthday Sky · A birthday wish in one HTML file" />

<p>🌙 单文件生日贺卡 · 零点倒计时 · 爱心烟花 · 手机与电脑</p>

[![在线体验](https://img.shields.io/badge/Live%20Demo-38BDF8?style=flat-square)](https://birthday.schip.site/)
[![查看单文件源码](https://img.shields.io/badge/index.html-181717?style=flat-square&logo=github&logoColor=white)](index.html)
[![MIT 许可证](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

![桌面生日画面，Gabrielle Yao 的名字、烛光蛋糕与爱心烟花映在星空下](assets/desktop.jpg)

## 🌠 一份准时出现的祝福

这张贺卡是为 **Gabrielle Yao** 做的。马来西亚时间 **2026 年 12 月 20 日零点**，倒计时会变成一场 18 秒的烟花秀，三行祝福随之浮现。过了这个时间再打开，烟花也会从头播放。

在[在线示例](https://birthday.schip.site/)里点一下夜空，放一朵爱心烟花。点一下蛋糕吹灭蜡烛，再点一次就能重新点亮。

## 🚀 做一张自己的贺卡

1. 打开 [index.html](index.html)，点击文件右上方的 **Download raw file** 下载。双击文件即可离线预览，无需安装依赖或启动服务。
2. 用记事本或 VS Code 打开文件，按下表搜索并修改。保存时使用 UTF-8，保留 `.html` 扩展名。
3. 刷新浏览器，检查名字、时间和祝福语。网页运行只需 `index.html`，`assets/` 里的图片只用于这份说明。分发副本时请保留许可声明。

| 想改什么 | 在文件中搜索 | 怎么改 |
| --- | --- | --- |
| 收件人 | `Gabrielle Yao` | 替换 3 处全名，分别对应浏览器标题、倒计时和生日标题。 |
| 祝福语 | `class="wish"` | 分别改写 3 行文字，记得替换末行单独出现的 `Gabrielle`。 |
| 生日零点 | `const target=` | 设置具体年份、日期和时区。马来西亚和中国都用 `+08:00`。 |
| 烟花时长 | `now-showStart<18000` | 数字以毫秒为单位，例如 `30000` 为 30 秒。 |

**想马上看到倒计时？** 把 `const target=` 所在的整行临时替换成下面这行，保存并刷新。每次打开都会从 10 秒开始。

```js
const target = Date.now() + 10_000;
```

发给对方前，换回固定日期。例如，想在 2027 年 5 月 18 日马来西亚时间零点送出祝福，就写成这样。

```js
const target = Date.parse('2027-05-18T00:00:00+08:00');
```

页面按设备时钟计算时间。目标日期固定，不会每年自动顺延。内嵌花体字覆盖拉丁字母，中文名会使用设备上的后备字体。

## 📱 手机预览

<div align="center">
  <img src="assets/countdown.jpg" width="40%" alt="手机竖屏倒计时，显示天、小时、分钟和秒" />
  <img src="assets/birthday.jpg" width="40%" alt="手机竖屏生日祝福，显示爱心烟花和点亮的蛋糕" />
</div>

两张图均来自 Chrome 手机尺寸模拟。左图用模拟时钟展示生日前的状态，右图是归零后的画面。

## 🔗 分享一个免登录链接

可以用 GitHub Pages 发布自己的副本。公开前先确认姓名和祝福语适合公开，倒计时期间也能从源码读到这些内容。

1. 在自己的 GitHub 账号下新建一个公开仓库，把改好的 `index.html` 上传到 `main` 分支根目录。
2. 进入 **Settings → Pages**，将 **Source** 设为 **Deploy from a branch**。
3. 选择 **main** 和 **/ (root)**，点击 **Save**。部署完成后，复制 Pages 显示的网址，用手机无痕窗口打开一次再分享。

配置细节见 [GitHub Pages 发布源说明](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 🛠️ 画面是怎么做的

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

- **倒计时** · `tick()` 每次都用目标时间减去 `Date.now()`。从后台回到页面时立刻重算，避免定时器暂停造成误差。到点后隐藏 `#waiting`，显示 `#party`。
- **星空** · `landscape()` 在底层 Canvas 画出月亮、山脊和湖面，只在加载和调整窗口时重画。上层 Canvas 用 `requestAnimationFrame` 更新闪星、爱心和烟花，CSS 渐变负责流动的极光。
- **爱心烟花** · `burst()` 把一圈角度均分给粒子，用下面的参数方程确定飞行方向。Canvas 的纵轴向下，所以纵坐标取负。粒子从点击处向外扩散，逐渐减速、下坠、淡出。

```js
const x = Math.sin(a) ** 3;
const y = -(13 * Math.cos(a) - 5 * Math.cos(2*a)
          - 2 * Math.cos(3*a) - Math.cos(4*a)) / 16;
```

- **烛光** · CSS 渐变和圆角画出蛋糕，`flicker` 让火焰摇曳。点击蛋糕时切换 `out` 类，控制三支蜡烛的明灭。

## 📄 验证与许可

已在 Chrome 桌面窗口和手机模拟视口中离线验证倒计时、归零切换、烟花和蜡烛交互。图片为浏览器截图，未做手机真机测试。

项目源码和文档采用 [MIT 许可证](LICENSE)。内嵌的 [Great Vibes](https://github.com/googlefonts/great-vibes) 字体遵循 SIL Open Font License 1.1，版权声明及许可全文保留在 `index.html` 末尾。
