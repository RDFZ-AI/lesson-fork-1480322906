<!-- RDFZ lesson integration -->
# GeoDraw 接入说明

本课件使用 class 模式的静态托管，schoolData=true、bridge=false、useRuntime=false。入口为根目录 index.html，免构建；仅发布入口及 css、js 目录，保留原有相对引用。不发布 tools 中的 Python 备查程序及仓库文档。

当前页面没有自有账户、登录操作、会话接口、身份消息监听器、教师界面或受保护的学生数据。文字绘图、演示题、图形旋转、语音及图片输入均为原有匿名操作，不添加登录入口或启动登录弹窗，也不将页面初始化绑定到身份确认。

js/app.js 的 geodraw-upgrade-queue 是原有浏览器本地工具队列，不是学生进度或班级记录；保留其读取、写入、删除和导出行为及页面上的本地存储说明。该队列不按平台学生隔离，不属于班级数据，不应存放受保护的学生信息，也不宣称已同步平台。当前没有需要请求 /_identity 的业务操作。

如果后续新增学生进度，应先监听宿主身份快照，再读取当前课件挂载根下的 /_identity；消息须验证来源及同源，身份变化时丢弃迟到响应并清理旧用户状态。仅在原有受保护操作需要身份时派发 rdfz:lesson-identity，匿名绘图与导航继续可用。不得直接把当前本地工具队列当作学生数据上传。

当前没有生成式模型调用。js/engine.js 使用本地规则匹配；Kimi 仅出现在人工升级说明和导出文本中。js/inputs.js 按需从 jsDelivr 加载 Tesseract.js 5.1.0，随后加载 OCR worker、核心及语言资源，需要外网；语音使用浏览器 Web Speech API。均保留原实现，不导入服务端 SDK。未来确需平台模型时，应在有有效请求上下文的业务服务中调用 runtimeServices.chatCompletion({messages,maxTokens,timeoutMs,signal}) 并读取结果的 content；不得在静态页面中导入服务端 SDK 或伪造身份。

检查方式为静态读取与引用搜索，未安装依赖、执行仓库脚本或运行浏览器测试。入口按实际 index.html 文件 URL 打开，现有脚本和样式相对该文件解析。
