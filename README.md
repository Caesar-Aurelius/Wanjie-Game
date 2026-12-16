<div align="center">

# 万界密令

**御剑过青云，落子定万界。**

简体中文　·　Windows x64　·　单机离线　·　五种玩法

<a href="https://github.com/Caesar-Aurelius/Wanjie-Game/releases/latest/download/Wanjie-Setup-x64.exe"><img src="media/download.svg" width="420" alt="下载万界密令 Windows 试玩版，约 539 MiB"></a>

[直接下载安装程序](https://github.com/Caesar-Aurelius/Wanjie-Game/releases/latest/download/Wanjie-Setup-x64.exe)　 · 　[版本记录与校验文件](https://github.com/Caesar-Aurelius/Wanjie-Game/releases)　 · 　[反馈问题](https://github.com/Caesar-Aurelius/Wanjie-Game/issues/new)

<img src="media/home.png" width="100%" alt="游戏主界面，选择万界行旅、万界试炼、万界仙途、万界自走棋或卡牌对战">

</div>

## 初入万界，先去哪里？

想自在探索，选 **万界仙途**。从青云仙宗出发，找医师青禾打听灵泉异象。沿山路采药、炼丹，也可以驾起祥云越过山石，等脚下出现一块平地再落下。十种修行流派，从炼气到化神，你来决定这一路修什么、与谁同行。

<table>
<tr>
<td width="50%"><img src="media/cloud.png" alt="乘五彩祥云飞过青云山的荷塘"><br><strong>踏云过山</strong><br>驾驭飞行法宝越过山石，落地后再与妖兽交手。</td>
<td width="50%"><img src="media/atlas.png" alt="青云仙宗舆图和可采集地点"><br><strong>循图访仙</strong><br>打开舆图，寻找药谷、矿脉和藏在瀑布后的线索。</td>
</tr>
<tr>
<td><img src="media/doctor.png" alt="与医师青禾交谈并查看每日心愿"><br><strong>结识故人</strong><br>青禾今天想收到一份礼物。备两株灵草，或留下来与她论道。</td>
<td><img src="media/chess.png" alt="万界自走棋竹林初试战斗"><br><strong>排兵布阵</strong><br>换到万界自走棋，把主将与同伴摆上棋盘，看阵形如何改变战局。</td>
</tr>
</table>

### 还有三种开局

| 玩法 | 这一局你来决定 |
| --- | --- |
| **万界行旅** | 召集武将，安排前后排与出招顺序，沿着故事逐关挑战。 |
| **万界试炼** | 进入裂界，在一轮轮随机选择中改变招式组合，迎战首领。 |
| **卡牌对战** | 在 3 至 6 人的身份局里观察出牌，判断谁是你能信任的同伴。 |

## 安装与第一次游玩

1. 下载 **[Wanjie-Setup-x64.exe](https://github.com/Caesar-Aurelius/Wanjie-Game/releases/latest/download/Wanjie-Setup-x64.exe)**。页面下方的 Source code 压缩包只含发行页资料。
2. 运行中文安装程序，选择安装位置。游戏已包含运行所需的引擎，无需另装 Godot。
3. 从开始菜单启动 **万界密令**。第一次玩仙途时，按 **F1** 打开任务日志，选中任务并设为追踪。

> 试玩版安装程序未进行数字签名。请从本仓库的 Releases 下载，并核对下方 SHA-256。已有存档的玩家建议先备份再更新。

<details>
<summary><strong>查看校验方法与本地存档位置</strong></summary>

在保存安装包的文件夹打开 PowerShell，执行

~~~powershell
Get-FileHash .\Wanjie-Setup-x64.exe -Algorithm SHA256
~~~

v1.0.517 安装包的 SHA-256 为

~~~text
dfff1388b76cd9495682e91c8166f000d203da2534b40508e808a46b6e047a16
~~~

也可以下载[校验文件](https://github.com/Caesar-Aurelius/Wanjie-Game/releases/latest/download/SHA256SUMS.txt)比对。校验不一致时请勿运行。

退出游戏后，在资源管理器地址栏输入 <code>%APPDATA%\Godot\app_userdata\万界密令 Godot</code>，将整个文件夹复制到其他位置即可备份。

</details>

### 万界仙途 · 默认按键

| 探索 | 操作 | 战斗与养成 | 操作 |
| --- | --- | --- | --- |
| 移动 / 疾跑 | WASD / Shift | 四门功法 / 神通 | 1–4 / R |
| 交互 / 飞行法宝 | F | 身法 / 切换目标 | 空格 / Tab |
| 任务日志 / 地图 | F1 / M | 功法阁 / 炼丹炼器 | J / K |
| 角色 / 背包 | C / B | 宗门 / 服回血丹 | G / H |

---

**试玩反馈**　遇到问题，请在 [Issues](https://github.com/Caesar-Aurelius/Wanjie-Game/issues/new) 写下游戏版本、玩法、发生位置和复现步骤。截图请遮挡个人信息。

本仓库用于发布试玩包与收集反馈。游戏源码未公开。　[引擎及第三方声明](Godot-NOTICES.txt) · [字体许可](OFL-Wanjie-Web-SC.txt)