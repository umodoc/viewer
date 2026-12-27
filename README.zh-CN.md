<p style="text-align: center; margin: 2rem 0;">
<a href="https://umodoc.com" target="_blank"><img src="https://unpkg.com/@umoteam/editor-external@latest/static/logo.svg" alt="umodoc.com" width="280" /></a>
</p>

<p style="text-align: center;">
<a href="https://github.com/umodoc/viewer/blob/main/LICENSE" target="_blank"><img src="https://img.shields.io/npm/l/@umoteam/viewer" /></a>
<a href="https://www.npmjs.com/package/@umoteam/viewer" target="_blank"><img src="https://img.shields.io/npm/v/@umoteam/viewer" /></a>
<a href="https://www.npmjs.com/package/@umoteam/viewer" target="_blank"><img src="https://img.shields.io/npm/d18m/@umoteam/viewer" /></a>
<a href="https://www.npmjs.com/package/@umoteam/viewer" target="_blank"><img src="https://img.shields.io/npm/unpacked-size/%40umoteam%2Fviewer" /></a>
<a href="https://github.com/umodoc/viewer/commits" target="_blank"><img src="https://img.shields.io/github/commit-activity/m/umodoc/viewer" /></a>
</p>
<p style="text-align: center;"><a href="https://dev.umodoc.com/products/en/viewer">[English Documentation]</a> | 中文文档</p>

# 基本介绍

> 注意：自 v1.0.0 版本起，Umo Viewer 不再支持 PDF 文档的预览。

Umo Viewer 是一款预览 Umo Editor 文档内容的文档查看器。Umo Viewer 是的诞生是为了解决[Umo Editor](https://github.com/umodoc/editor)文档的预览问题。在大部分的非编辑应用场景中，只需要显示文档内容而无需加载整个编辑器以提高加载速度，Umo Viewer 能与 [Umo Editor](https://github.com/umodoc/editor) 文档无缝集成并保持良好的兼容性。

[Umo Editor](https://github.com/umodoc/editor) 是一个基于 Vue3 和 Tiptap 的本土化开源文档编辑器，专为国人用户设计。它提供了强大的文档编辑能力和 AI 创作功能，支持分页模式和普通 Web 模式、Markdown 语法、富文本编辑、多种格式的节点插入、页面样式设置、文档导出与打印等功能。Umo Viewer 是 Umo Editor 的文档查看器，提供了与 Umo Editor 文档无缝集成的预览功能。

![Umo Viewer](https://s2.umodoc.com/images/umo-viewer-cn@2x.png)

## Umo Office 套件

Umo Office 是面向企业业务系统的可嵌入办公组件套件，支持内网私有化部署。通过统一入口组件或按需引入独立应用包，即可在现有业务页面中嵌入 **Word、Excel、PPT、PDF、思维导图（Mind）、流程绘图（Draw）、自由白板（Canvas）、知识写作（Markdown）、图片处理（Pix）、问卷表单（Survey）** 等十款办公应用。组件在浏览器内直接按 DOCX、XLSX、PPTX、PDF 等原格式解析、编辑并写回业务系统，账号认证、权限控制与文件存储仍由您的业务后端管理；Vue 3 项目可直接以组件方式挂载，React、Angular 等其他前端框架可通过官方嵌入 SDK 集成。

除核心办公应用外，Umo Office 还提供完整的配套扩展包，可按业务场景按需选用：

- **文档预览器（[Viewer](https://umodoc.com/products/viewer)）**：独立轻量挂载，统一只读预览十余类办公文档与工程附件，支持目录导航、全文查找、密码解锁与打印。
- **协作与文档服务端（[Server](https://umodoc.com/server)）**：支持私有部署的配套服务端，提供多人实时协同编辑、统一文档与模板服务、服务端变量批量生成及更多历史办公格式互转。
- **AI 智能体（[AI](https://umodoc.com/ai)）**：内置与当前文档上下文联动的 AI 侧边栏与独立对话组件，支持文档创作、改写对比与工具调用，兼容主流大模型接口。
- **命令行工具（[CLI](https://umodoc.com/cli)）**：面向本地终端与自动化流水线的文档命令行工具，支持在脚本中直接查询结构、读写内容、批量填充变量与转换格式。
- **MCP 服务（[MCP](https://umodoc.com/mcp)）**：基于标准 Model Context Protocol，供各类 AI 客户端与编码智能体安全、结构化地读取、编辑和生成办公文档。

相关链接：[官网](https://umodoc.com) | [在线体验](https://umodoc.com/apps) | [开发文档](https://dev.umodoc.com)

<table>
  <tbody>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/word@2x.png" alt="Umo Word" />
        <br />
        <strong>Umo Word · 文字文档</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/excel@2x.png" alt="Umo Excel" />
        <br />
        <strong>Umo Excel · 电子表格</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/ppt@2x.png" alt="Umo PPT" />
        <br />
        <strong>Umo PPT · 演示文稿</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pdf@2x.png" alt="Umo PDF" />
        <br />
        <strong>Umo PDF · PDF 文档</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/mind@2x.png" alt="Umo Mind" />
        <br />
        <strong>Umo Mind · 思维导图</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/draw@2x.png" alt="Umo Draw" />
        <br />
        <strong>Umo Draw · 流程绘图</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/canvas@2x.png" alt="Umo Canvas" />
        <br />
        <strong>Umo Canvas · 自由白板</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/md@2x.png" alt="Umo Markdown" />
        <br />
        <strong>Umo Markdown · 知识写作</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pix@2x.png" alt="Umo Pix" />
        <br />
        <strong>Umo Pix · 图片处理</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/survey@2x.png" alt="Umo Survey" />
        <br />
        <strong>Umo Survey · 问卷表单</strong>
      </td>
    </tr>
  </tbody>
</table>

## 在线体验

访问[https://editor.umodoc.com/demo?target=viewer](https://editor.umodoc.com/demo?target=viewer)快速体验。

## 开发文档

请访问[https://dev.umodoc.com/products/cn/viewer](https://dev.umodoc.com/products/cn/viewer)。

## 核心特性

- 支持[Umo Editor](https://github.com/umodoc/editor)文档的预览
- 丰富的自定义配置
- 支持多语言设置
- 支持自定义主题
- 支持自定义文档元信息
- 支持输入密码解锁文档
- 支持打印、分享文档内容
- 支持自动提取文档大纲
- 支持缩放和自适应布局
- 支持在弹框中显示或者通过 Iframe 中嵌入

## 浏览器支持

| 浏览器                   |  版本  | 支持情况  |
| ------------------------ | :----: | :-------: |
| Google Chrome            | 最新版 |  ✅ 支持  |
| Firefox                  | 最新版 |  ✅ 支持  |
| Safari                   | 最新版 |  ✅ 支持  |
| Microsoft Edge           | 最新版 |  ✅ 支持  |
| 360 极速浏览器           | 最新版 |  ✅ 支持  |
| 各类国产浏览器的极速模式 | 最新版 |  ✅ 支持  |
| Internet Explorer (IE)   |  所有  | ❌ 不支持 |

## 环境支持

- **Node.js** (>=v18.0.0)
- **Vue** (>=v3.x)
- **Vite** (>=v4.x)

## 加入社区

我们鼓励用户加入 Umo Viewer 的开源社区，共同参与到产品的开发和改进中。无论是提交 Bug 报告、功能请求还是代码贡献，都是我们社区宝贵的一部分。

您可以通过 [GitHub Discussions](https://github.com/umodoc/viewer/discussions) 提交问题或意见。

或通过 [GitHub Issues](https://github.com/umodoc/viewer/issues) 提交 Bug 报告。

## 贡献代码

我们欢迎任何形式的贡献，包括但不限于提交 Bug 报告、功能请求、代码贡献等。

## 联系我们

如果您有任何疑问或建议，请通过以下方式联系我们。在此之前，建议您详细阅读本文档，以便了解如何使用 Umo Viewer。

- 反馈：[GitHub Issues](https://github.com/umodoc/viewer/issues)
- 社区：[GitHub Discussions](https://github.com/umodoc/viewer/discussions)
- 邮件：[contact@umodoc.com](mailto:contact@umodoc.com)

## 技术交流

- Umo Editor 技术交流 1 群(即将满员)：[994500039](https://qm.qq.com/q/gFsQShETqE)
- Umo Editor 技术交流 2 群：[455825557](https://qm.qq.com/q/rzgt2bUcAE)
- Discord：[Umo Editor](https://discord.gg/yBwBmm8e)

## 支持我们

如果您觉得 Umo Viewer 有用，请考虑通过以下方式支持我们：

- ⭐ 给[Umo Viewer 仓库](https://github.com/umodoc/viewer)点个 Star，表示对项目的支持。
- 🔗 如果您在项目中使用了 Umo Viewer，请添加一个链接到 https://github.com/umodoc/viewer 。

## 其他产品

- [Umo Office](https://umodoc.com): 面向业务系统的可嵌入办公套件，支持私有化部署，涵盖 Word、Excel、PPT、PDF、思维导图、流程图、白板、Markdown、图片、问卷十款办公应用与文档预览器，可按需接入多人协作、格式转换与 AI 能力。
- [Umo Editor](https://dev.umodoc.com/products/cn/editor): 基于 Vue3 和 Tiptap 的本土化开源文档编辑器，专为国人用户设计。
- [Umo Viewer](https://dev.umodoc.com/products/cn/viewer): 开源轻量级的 Umo Editor 文档查看器。
- [Umo Editor Next](https://dev.umodoc.com/products/cn/next): Umo Editor 的增强版，在包含最新版本的 Umo Editor 所有功能的基础上，重点增加或者增强了对多用户在线协作编辑、文档批注(评论)、文档历史版本管理、AI 创作、文档导入导出、表格等功能的支持，同时增强了工具栏和页边栏等区域的自定义能力。
- [Umo Editor Server](https://dev.umodoc.com/products/cn/server): 为增强 Umo Editor 功能，如多用户在线协作编辑、文档批注(评论)、文档导入导出等功能而开发的配套服务器端软件。

## 开源协议

Umo Viewer 采用 [MIT 许可证](https://github.com/umodoc/viewer/raw/main/LICENSE)，您可以免费使用、修改和使用本软件，但这不代表您可以随意删除版权信息，请保留 Umo Viewer 的版权信息和界面上的链接地址，否则视为侵权，请支持开源项目。

本文档采用[CC BY-NC-SA 4.0 DEED 许可证](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)发布。
