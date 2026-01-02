 <div align="center"> 
     <h1 align="center">字幕格式转换工具</h1>
     <img src="https://img.shields.io/badge/Language-Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> 
     <img src="https://img.shields.io/badge/Frontend-Vue.js-4FC08D?style=flat-square&logo=vue.js&logoColor=white" alt="Vue" /> 
     <img src="https://img.shields.io/badge/Downloads-1000%2B-orange?style=flat-square" alt="Downloads" /> 
     <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=flat-square" alt="Platform" /> 
</div>

你是否在寻找能将 txt 文件转为 srt、ass 等字幕格式的工具？你是否需要将字幕从一种格式转换为另一种格式？你是否担心在线字幕格式转换工具会泄露你的数据？

本文将介绍常见字幕格式以及自制字幕格式转换工具。自制字幕格式转换工具不仅实现了常见字幕格式的相互转换，还可以将 TXT 文本转为常见字幕格式文件，免去手动将字幕一句一句复制到剪辑软件中的繁琐过程。

## 👋 前言

字幕格式转换工具累计下载量已达 1000+，感谢大家的喜爱与支持！同时衷心感谢各位用户在使用过程中提出的宝贵建议——每一条反馈，都是我们改进的动力。

## 🚀 版本更新说明

相较于 1.0 版本，2.0 版本不再使用命令行、配置文件指定参数。2.0 版本增加了可视化界面，用户可在可视化界面设置参数，简化了使用步骤，增加了易用性。

## 🎞️ 常见字幕格式

#### SRT

SRT格式字幕包含四部分：序号、起始和终止时间、字幕内容、空行。其中，时间格式为如下一种

- `hour:minute:second.millisecond --> hour:minute:second.millisecond`
- `hour:minute:second,millisecond --> hour:minute:second,millisecond`

两种时间格式仅秒与毫秒之间的分隔符不同。

SRT 格式文件以 `srt` 为后缀，以下为文件内容样例

```
1
00:00:00,000 --> 00:00:10,000
我是第一句字幕

2
00:00:10,000 --> 00:00:20,000
我是第二句字幕

3
00:00:30,000 --> 00:00:40,000
我是第三句字幕
```

#### ASS

ASS 格式字幕包含三部分：Script Info、V4+ Styles、Events。

- Script Info 部分记录标题、作者、注释等信息；
- V4+ Styles 部分记录字幕样式；
- Events：字幕主体，Format 行表示字幕格式。

```
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:01.24,0:00:01.99,Default,,0,0,0,,我是可以显示的字幕
Comment: 0,0:00:00.00,0:00:00.00,Default,,0,0,0,,我是注释，不会显示出来
```

Format 的内容是固定的，Dialogue/Comment 的各列与之对应

- Layer：层，若两条字幕重叠时，层数大的在上，若层数相同，后面的在上，默认层数为 0；
- Start/End：开始时间/结束时间，精度为 0.01s；
- Style：样式名称，对应 [V4+ Styles] 中的 Name 项；
- Name：说话人，只做参考，一般省略；
- MarginL/MarginR/MarginV：左边距/右边距/垂直边距。默认为零，表示使用原值，不为 0 则用此值覆盖原值；
- Effect：动态效果；Scroll up, Scroll down, Banner, Karaoke；
- Text：字幕内容。

ASS 格式文件以 `ass` 为后缀，以下为文件内容样例

```
[Script Info]
; This is an Advanced Sub Station Alpha v4+ script.
Title: subtitles
ScriptType: v4.00+
Collisions: Normal
PlayDepth: 0

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Default,Arial,20,&H00FFFFFF,&H0300FFFF,&H00000000,&H02000000,0,0,0,0,100,100,0,0,1,2,1,2,10,10,10,1

[Events]
Format: Layer, Start, End, Style, Actor, MarginL, MarginR, MarginV, Effect, Text;
Dialogue: 0,0:00:00.00,0:00:20.00,Default,,0,0,0,,我是第一句字幕
Dialogue: 0,0:00:00.00,0:00:20.00,Default,,0,0,0,,我是第二句字幕
```

#### LRC

LRC 格式字幕（歌词）包含两部分：歌曲信息（歌名、作者等）、歌词内容。

```
[al:专辑名]
[ar:歌手名]
[au:歌词作者-作曲家]
[by:LRC文件创建者]
[offset:+/- 时间补偿值，以毫秒为单位，正值表示加快，负值表示延后] 
[re:创建此LRC文件的播放器或编辑器]
[ti:歌词(歌曲)的标题]
[ve:程序的版本]

[00:10.00]我是第一句字幕
[00:20.00]我是第二句字幕
```

## 🛠️ 使用说明

#### 功能说明

目前支持 `txt`、`srt`、`ass`、`lrc` 格式相互转换，免安装、本地运行、不用联网。

由于不同格式表示信息的能力存在差异，所以格式转换可能会丢失部分信息。

对于 `TXT` 文件：会按照以下符号对文本进分割，划分为一个个句子。

```txt
， 。 ！ ？ ；: , . ; :
```

对于 `TXT` 文件：空行会被忽略，单条字幕长度和持续时间可通过参数控制。

对于 `SRT` 格式文件：时间格式中，秒与毫秒的分隔符可以手动指定。

对于 `ASS` 格式文件：Script Info、V4+ Styles 以及 Events 的 Format 行和 Comment 行会被忽略。

对于 `LRC` 格式文件：歌曲信息（歌名、作者等）会被忽略。

#### 参数说明

![001](assets/001.png)

<center>图1 参数设置</center>

`txtSplitMode`：txt 分割模式

- 目前仅支持值 1，表示，在对 `txt` 文本进行分割时，按照前述分隔符将文本分割为若干条句子。

`txtSplitMinLen`：`txt` 分割得到的句子的最小长度

- 当碰到 `，,` 分隔符时，若当前句子长度小于 txtSplitMinLen，则不会进行分割。
- txtSplitMinLen 的值必须为正数。

`txtSplitDuration`：将 `txt` 转为其他字幕格式时，所得到的每条字幕的持续时间。

- 由于 `txt` 不包含字幕时间信息，为防止生成的字幕重叠在一起，需要手动设置时间信息；
- 第一条字幕的起止时间为 0~txtSplitDuration，第二条字幕的起止时间为 txtSplitDuration~2×txtSplitDuration，以此类推；
- `txtSplitTimeStep` 的值必须为正数。

`srtSecMsSeparator`：srt 字幕的时间格式中，秒和毫秒之间的分隔符。

- srtSecMsSeparator 的值仅支持英文的 `,` 和 `.`。

#### TXT 文件转字幕格式文件

程序会将下列字符视为分隔符对 txt 文本进行分割，并将得到单条字幕的结尾与开头的标点符号去除：

```
， 。 ！ ？ ；: , . ; :
```

即便上述字符出现在括号、双引号等符号中间，仍然会被视为分隔符。通常情况下，会使得结果不太符合预期，所以，转换前请先清理文本，确保文本中不包含括号/引号，或者括号/引号中不包含分隔符。

例句：

```
"你好，我是001"。天气不错！去不去钓鱼？
```

例句会被切分成以下四条字幕，显然不是很符合要求。

```
"你好
我是001"
天气不错
去不去钓鱼
```

通过 `txtSplitMinLen` 参数可设置转换后得到的单条字幕的最短长度，仅对分隔符 `,` 与 `，` 有效。假设值设置为 5，对于前面的例句切分结果，由于第一条字幕长度为 3 ，所以会和第二条字幕合并，对于第三条字幕，尽管长度小于 5，但其后的分隔符为 `！`，所以仍会被切割。所以，设置 `txtSplitMinLen` 的值为 5 后，会被切分成以下三条字幕。

```
"你好，我是001"
今天天气不错
可以去钓鱼
```

通过 `txtSplitTimeStep` 参数可设置转换后得到的单条字幕的持续时间。

## 💻 设计与实现

本章将介绍该工具的整体设计思路与关键实现细节，旨在帮助具备一定编程能力的用户理解其内部机制，并为自行开发类似工具提供参考。

#### 技术选型

本工具主要面向桌面端用户，支持 Windows（主平台）和 macOS 等操作系统。为便于分发，最终程序需能编译为独立可执行文件（如 .exe）。基于此需求，后端采用 Go 语言：其出色的跨平台编译能力与单文件部署特性非常契合目标场景。

前端界面使用 Vue 3 构建，兼顾开发效率与用户体验。借助 Go 提供的 http.FS 与 embed 机制，可将前端构建产物（如打包后的静态资源）嵌入到 Go 二进制中。通过 gin 框架的 StaticFS 功能挂载这些资源，实现前后端一体化打包，最终生成单一可执行文件。

#### 项目结构

```
.
│  main.go
├─assets
├─constant
│  └─param_key
├─router
│      router.go
├─translator
│      translator.go
├─util
│      util.go
└─web
    └─dist
```

#### 统一抽象与转换机制

不同字幕格式（如 SRT、ASS、LRC、TXT 等）在语法和结构上存在显著差异。为统一处理逻辑，需对字幕内容进行抽象。

每条字幕被建模为一个 Sentence 结构体，包含顺序编号、起止时间（以毫秒为单位）及文本内容：

```go
type Sentence struct {
	Order    int
	TimeFrom int
	TimeTo   int
	Content  string
}
```

为支持多格式互转，定义统一的转换接口 Translator：
1. 将所给字幕文件（srt、ass 等）解析为统一的字幕列表
2. 将统一的字幕列表序列化为目标格式的字幕文件

```go
type Translator interface {
	ToSentenceList(file multipart.File) []*Sentence
	Translate(sl []*Sentence) string
}
```

提供工厂函数 BuildTranslator 根据目标格式动态创建对应的转换器实例

```go
func BuildTranslator(subtitleType int, ps map[string]string) Translator {
	switch subtitleType {
	case SRT:
		return NewSrtTranslator(ps[param_key.SrtSecMsSeparator])
	case TXT:
		{
			minLen, _ := strconv.Atoi(ps[param_key.TxtSplitMinLen])
			maxLen, _ := strconv.Atoi(ps[param_key.TxtSplitMaxLen])
			duration, _ := strconv.Atoi(ps[param_key.TxtSplitDuration])
			return NewTxtTranslator(minLen, maxLen, duration)
		}
	case LRC:
		return NewLrcTranslator()
	case ASS:
		return NewAssTranslator()
	default:
		return nil
	}
}
```

这样，我们转换字幕格式实际只需要以下两行代码。

```go
sl := translator.BuildTranslator(translator.GetSubtitleType(sourceType), ps).ToSentenceList(file)
s := translator.BuildTranslator(translator.GetSubtitleType(targetType), ps).Translate(sl)
```

#### 服务提供

Web 服务基于 Gin 框架构建，主要职责包括：处理 API 请求、提供静态资源、支持前后端交互。
- 设置 Gin 为 Release 模式以提升性能；
- 配置 CORS 中间件以支持跨域请求；
- 注册 /api 路由组，挂载业务逻辑；
- 使用 embed 嵌入前端构建产物，并通过 StaticFS 提供静态资源服务；
- 根路径 / 返回 index.html，实现 SPA（单页应用）路由支持；
- 启动 HTTP 服务器并监听 localhost:8787；
- 注册系统信号监听，确保程序可优雅退出。

```go
func main() {
	// web
	gin.SetMode(gin.ReleaseMode)
	server := gin.New()
	// 跨域配置
	corsConfig(server)
	// 路由
	router.Build(server.Group("/api"))
	// 静态资源
	server.Use(gzip.Gzip(gzip.BestCompression))
	server.StaticFS("assets", http.FS(assets.Assets))
	handlePage := func(c *gin.Context) {
		fb, _ := dist.Dist.ReadFile("index.html")
		_, _ = c.Writer.Write(fb)
	}
	server.GET("/", handlePage)
	// 启动服务
	fmt.Println("server is available at: localhost:8787")
	go func() {
		httpServer := &http.Server{
			Addr:    "localhost:8787",
			Handler: server,
		}
		_ = httpServer.ListenAndServe()
	}()
	// 监听关闭信号
	func() {
		c := make(chan os.Signal)
		signal.Notify(c, syscall.SIGHUP, syscall.SIGINT, syscall.SIGTERM, syscall.SIGQUIT)
		<-c
	}()
}
```