<h1 align="center">yomihime / 如月怜</h1>

<p align="center">
  软件工程师，业余虚拟主播。<br />
  コードを書いたり、エオルゼアに住んだり。ホラゲも大好きです。
</p>

<p align="center">
  <a href="https://blog.evenia.moe"><img src="https://img.shields.io/badge/Blog-f3a6c8?style=flat-square&logo=wordpress&logoColor=white" alt="Blog" /></a>
  <a href="https://space.bilibili.com/230632"><img src="https://img.shields.io/badge/Bilibili-00aeec?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili" /></a>
  <a href="https://live.bilibili.com/7013636"><img src="assets/live-status.svg" alt="Bilibili Live 状态" height="20" /></a>
  <a href="https://twitter.com/yomihime_cc"><img src="https://img.shields.io/badge/%40yomihime__cc-11131f?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
</p>

<p align="center">
  喜欢的话欢迎关注我的 <a href="https://space.bilibili.com/230632">Bilibili</a>，也来<a href="https://live.bilibili.com/7013636">直播间</a>找我玩呀～<br />
  よかったら <a href="https://space.bilibili.com/230632">Bilibili</a> をフォローして、<a href="https://live.bilibili.com/7013636">配信</a>にも遊びに来てね！
</p>

## 你好呀 / こんにちは

这里是如月怜～平时是一名软件工程师，主要和 **BSP、底层系统软件**打交道。工作内容有点杂，如果简单概括一下，大概就是想办法让软件和各种硬件好好相处。常用的语言是 **C、C++ 和 Python**。

こんにちは、如月怜です！ 普段は **BSP や低レイヤー寄りのシステムソフトウェア**を触っています。お仕事の範囲はちょっと広めですが、ざっくり言うと、ソフトウェアといろいろなハードウェアを仲良くさせる仕事です。よく使う言語は **C、C++、Python** です。

下班以后嘛，要么写点自己想用的小工具，要么就开播打游戏～我是重度 **FF14** 玩家，平时基本都泡在艾欧泽亚；恐怖游戏也超喜欢。胆子超大，完全不会被吓到，纯爱玩 w

仕事が終わったら、自分用の小さなツールを作るか、配信でゲームしてます。**FFXIV** をかなりやり込んでいて、普段はほとんどエオルゼアにいます。ホラゲも大好き。全然怖くないし、純粋に好きで遊んでるだけです w

中文和日文都可以，英文也能进行简单交流。中国語と日本語がメインで、英語も少し使えます。

## 最近在做什么 / 最近やっていること

- 今年给大家准备的圣诞礼物是 [Voice Changer 1.0.0](https://github.com/yomihime/voice-changer/releases/tag/v1.0.0)，终于发出来啦～最近还在琢磨怎么让声音更自然，又能少占点显卡资源。
- 把变声背后的原理写成了 36 篇可以边看边玩的笔记，放在 [RVC 声音实验室](https://yomihime.github.io/rvc-sound-lab/zh-CN.html)。戴上耳机，先听听两声「啊」有什么不一样吧～
- 还在给 **AstrBot** 写插件。从查 FF14 的市场价，到决定今晚吃什么，能在聊天里解决的事情越来越多了 w

## 现在最想做好的项目 / いちばん育てたいもの

### [Voice Changer](https://github.com/yomihime/voice-changer)

打游戏、开播，或者只是和朋友挂着语音闲聊，都可以换个自己喜欢的声音。这是我在 VCClient 基础上独立开发和维护的 Windows 实时变声器，支持 **RVC v2** 和 **Beatrice V2**。可以一边听一边调，游戏吃显卡的话，还能把变声交给局域网里的另一台电脑～

ゲーム中も、配信中も、友達とだらだら通話するときも、好きな声で。VCClient をベースに、個人で開発・保守している Windows 用リアルタイムボイスチェンジャーです。**RVC v2** と **Beatrice V2** に対応しています。自分の声を聴きながら調整できて、ゲームが重い日は同じ LAN の別の PC に変声を任せることもできます。

现在用的是原生 C++ 客户端和自己写的 Hybrid 推理引擎。Intel NPU 也有了实验模式，不过还没在真机上跑过，等换上带 NPU 的 CPU 再接着折腾 w

クライアントは C++ 製で、推論には自作の Hybrid エンジンを使っています。Intel NPU 向けの実験モードも作りましたが、実機での確認は NPU 搭載の CPU に買い替えてからのお楽しみです w

[下载 / ダウンロード](https://github.com/yomihime/voice-changer/releases/latest) ・ [Client](https://github.com/yomihime/voice-changer-client) ・ [Hybrid](https://github.com/yomihime/voice-changer-hybrid) ・ [声音实验室 / RVC Sound Lab](https://yomihime.github.io/rvc-sound-lab/)

### [CharaPicker / 拾卡姬](https://github.com/yomihime/CharaPicker)

因为很想把本命从番剧、漫画里好好提取出来，再做成 **AstrBot** 里可以聊天的人格，于是就有了拾卡姬～它是一个使用 **PyQt6 + AI** 制作的桌面工具，可以从视频、图片、音频、文本和聊天记录里整理角色信息，保留可追溯的素材依据，慢慢积累成知识库，再导出成角色卡和 AstrBot 人格。

アニメや漫画に登場する推しの情報をきちんと拾い集めて、**AstrBot** で会話できるペルソナにしたくて作り始めました。動画・画像・音声・テキスト・チャット履歴から情報を整理し、出典をたどれるナレッジベースに蓄積して、キャラクターカードや AstrBot ペルソナとして出力するデスクトップツールです。

目前已经发布到 **v1.2.0**，可以下载来玩啦。文字部分看起来还有点 bug，不过优先级暂时不高，之后再慢慢修 w

**v1.2.0** を公開しているので、よかったら遊んでみてね。テキストまわりにはまだ少し不具合がありそうですが、優先度は低めなので、修正はもう少し先になりそうです w

[看看源码 / ソースコード](https://github.com/yomihime/CharaPicker) ・ [下载 / ダウンロード](https://github.com/yomihime/CharaPicker/releases/latest) ・ [更新记录 / 変更履歴](https://github.com/yomihime/CharaPicker/blob/main/CHANGELOG.md)

### AstrBot 插件 / AstrBot プラグイン

给 **AstrBot** 写了几个自己想用的插件。**都还在早期开发**，除了早柚插件加载器，其他几个已经可以装来玩啦～

自分で使いたくて作った **AstrBot** のプラグインたちです。**どれもまだ開発初期**ですが、Sayu Loader 以外はもうインストールして遊べます！

| Project | 正在折腾的方向 / 作っているもの |
| --- | --- |
| [游戏连结 / Game Link](https://github.com/yomihime/astrbot_plugin_yomihime_game_link) | 查 FF14 物品、市场价和公开战绩，订阅每日活动日历。<br />FFXIV のアイテムや相場、公開ログを検索。毎日のイベント情報も受け取れます。 |
| [游戏连结 · Steam DLC](https://github.com/yomihime/astrbot_plugin_yomihime_game_link_steam_dlc) | 查 Steam 游戏库、做游戏生涯拼图、订阅 Dota 2 比赛，也能查 CS2 和 Deadlock。<br />Steam ライブラリの検索やプレイ履歴のコラージュ作り、Dota 2 の試合通知、CS2・Deadlock の情報検索に。 |
| [游戏连结 · Sayu Loader](https://github.com/yomihime/astrbot_plugin_yomihime_game_link_sayu_loader_dlc) | 正在试着让游戏连结加载部分早柚插件，还没发布。<br />GsCore 向けのプラグインの一部を Game Link で動かす実験中。まだリリース前です。 |
| [额度连结 / Quota Link](https://github.com/yomihime/astrbot_plugin_yomihime_quota_link) | 查多个 AI 服务的余额和用量，快用完了就提醒我。<br />複数の AI サービスの残高や使用量を確認。残りが少なくなると通知してくれます。 |
| [美食连结 / Food Link](https://github.com/yomihime/astrbot_plugin_yomihime_food_link) | 「今天吃什么？」按你的口味挑道菜，不会做还可以接着问菜谱。<br />「今日、何食べよう？」好みに合わせて一品選んでくれます。作り方もそのまま聞けます。 |

## 还会一点什么 / できること

- **工作这边：** BSP、底层系统、设备适配、平台启用、生产与验证工具
- **自己折腾：** 桌面应用、自动化、多媒体处理、AI 工具
- **常用语言：** C、C++、Python
- **交流语言：** 中文、日本語、English

具体平台和项目不太方便展开，就在这里留一点点关键词啦。

## 其他小东西 / そのほか

| Project | 里面装了什么 |
| --- | --- |
| [yomihime-pouch](https://github.com/yomihime/yomihime-pouch) | 零零碎碎的脚本、小工具，还有突然冒出来的点子。 |
| [mk_vsmeta](https://github.com/yomihime/mk_vsmeta) | 给 Synology Video Station 写入 `.vsmeta` 视频标注信息的小工具。可惜 Video Station 从 DSM 7.2.2 起就不再提供了，时代的眼泪…… |
| [yomihime-stream-assets](https://github.com/yomihime/yomihime-stream-assets) | 直播时会用到的资源和样式。 |

## 去哪里找我 / リンク

- [Evenia's Blog](https://blog.evenia.moe) — 偶尔写一点技术记录和随笔
- [Bilibili](https://space.bilibili.com/230632) — 视频、动态，还有直播通知
- [Live Room](https://live.bilibili.com/7013636) — 如果亮着的话，欢迎进来玩～
- [X / Twitter](https://twitter.com/yomihime_cc) — 日常碎碎念
