<div align="center">
  <img src="screenshots/mark.png" width="80" alt="Uh Hum">
  <h1>Uh Hum 嗯哼编曲</h1>
  <p>哼出一段旋律，给它配上鼓点和贝斯，再把整首歌写成谱。</p>
  <a href="https://github.com/lugevena-cyber/UhHum/releases/download/v162/UhHum-v162-Windows-x64-Public.zip"><img src="screenshots/download.svg" width="380" alt="直接下载 Uh Hum v162 · Windows x64"></a>
  <p>Windows 10 / 11 · 约 212 MB · 解压即用</p>
  <p><a href="https://melohum.com">在线使用</a>　·　<a href="https://github.com/lugevena-cyber/UhHum/releases/tag/v162">发行说明</a>　·　<a href="#安装与校验">安装与校验</a></p>
</div>

[![编曲台全景，Afterglow Drive 的多轨时间线和钢琴卷帘](screenshots/arrangement.png)](screenshots/arrangement.png)

**编曲台**　上方时间线安排整首歌，下方钢琴卷帘修改单个音符。想先听听各轨怎么配合？打开「示范曲」，载入 Afterglow Drive，单独听贝斯，再把鼓组加回来。

## 从哼唱到成曲

### 哼唱台 · 把声音变成音符

录下一句哼唱，对照音高曲线检查识别结果。拖动音符修正跑调的地方，换一种乐器试听，再把旋律或人声原声送进编曲台。

[![哼唱台中的音高曲线、彩色音符和调内和弦](screenshots/studio.png)](screenshots/studio.png)

### 乐器台 · 给旋律挑一个声音

用电脑键盘、屏幕指板或 MIDI 键盘演奏。选一把木吉他试试扫弦，再调短释音，听听相邻和弦之间的余音有什么变化。

[![乐器台的木吉他指板、和弦指法和声音塑形控件](screenshots/lab.png)](screenshots/lab.png)

| 节奏鼓机 | 开放采样库 |
| :--- | :--- |
| [![909 鼓机的十六步节奏](screenshots/drums.png)](screenshots/drums.png) | [![采样库中的音色、来源与许可](screenshots/sounds.png)](screenshots/sounds.png) |
| 分行编排底鼓、军鼓和镲。循环播放时点亮或取消格子，边听边改节奏。 | 按乐器浏览可用采样，试听音色，查看来源和使用许可。 |

### 混音台 · 让声部彼此听得清

在时间线下方切换到混音台。先调各轨音量和左右声像，再用均衡器处理频段重叠。可以单独听一轨，也可以回到整首歌里比较。

[![编曲台下方展开的混音通道和均衡器](screenshots/mixer.png)](screenshots/mixer.png)

### 制谱台 · 把编曲带到谱架上

导入 MIDI 或 MusicXML，切换五线谱与简谱。练习时放慢播放速度，循环听难弹的几小节，也可以打开跟弹钢琴查看落键位置。

[![Midnight Groove 的多声部五线谱](screenshots/score.png)](screenshots/score.png)

### 我的作品 · 接着上次的灵感写

按名称搜索，按调性筛选。看旋律缩略图或直接试听，找到想继续写的版本，再打开编曲台。需要保留原稿时，先从更多菜单复制一份。

[![我的作品中的示例工程、旋律预览和试听入口](screenshots/works.png)](screenshots/works.png)

*截图取自 Windows v162 公开版，使用示范曲和临时样例数据。点击图片可查看大图。*

## 安装与校验

**[下载 UhHum-v162-Windows-x64-Public.zip](https://github.com/lugevena-cyber/UhHum/releases/download/v162/UhHum-v162-Windows-x64-Public.zip)**

1. 下载上方 ZIP。GitHub 自动生成的 **Source code** 压缩包不包含桌面程序。
2. 右键选择「全部解压」，保留目录结构，运行 **Uh Hum.exe**。
3. 首次录音时允许麦克风访问。在线 AI 和云同步需要联网，请使用自己的账号登录。

<details>
<summary>文件校验与版本说明</summary>

本版本未进行数字签名。可在下载目录打开 PowerShell，运行以下命令核对 SHA-256。

```powershell
Get-FileHash .\UhHum-v162-Windows-x64-Public.zip -Algorithm SHA256
```

预期结果

```text
cc6c0e4e5a1e9c4c4c26f32cf6852f95645d0c6f08e5d8a0fa57d1a50c79b22b
```

公开版不含 Hong Kong 素材及相关入口。

</details>
