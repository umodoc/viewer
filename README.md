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
<p style="text-align: center;">English Documentation | <a href="https://dev.umodoc.com/products/cn/viewer">[中文文档]</a></p>

# 中文介绍

> 注意：自 v1.0.0 版本起，Umo Viewer 不再支持 PDF 文档的预览。

Umo Viewer 是一款预览 Umo Editor 文档内容的文档查看器。Umo Viewer 是的诞生是为了解决[Umo Editor](https://github.com/umodoc/editor)文档的预览问题。在大部分的非编辑应用场景中，只需要显示文档内容而无需加载整个编辑器以提高加载速度，Umo Viewer 能与 [Umo Editor](https://github.com/umodoc/editor) 文档无缝集成并保持良好的兼容性。

[Umo Editor](https://github.com/umodoc/editor) 是一个基于 Vue3 和 Tiptap 的本土化开源文档编辑器，专为国人用户设计。它提供了强大的文档编辑能力和 AI 创作功能，支持分页模式和普通 Web 模式、Markdown 语法、富文本编辑、多种格式的节点插入、页面样式设置、文档导出与打印等功能。Umo Viewer 是 Umo Editor 的文档查看器，提供了与 Umo Editor 文档无缝集成的预览功能。

# Introduction

> Note: Starting from version v1.0.0, Umo Viewer no longer supports PDF document preview.

Umo Viewer is a document viewer for previewing Umo Editor documents. It was created to solve the preview problem of [Umo Editor](https://github.com/umodoc/editor) documents. In most non-editing scenarios, only the document content needs to be displayed without loading the entire editor to improve loading speed. Umo Viewer can seamlessly integrate with [Umo Editor](https://github.com/umodoc/editor) documents and maintain good compatibility.

[Umo Editor](https://github.com/umodoc/viewer) is an open-source document editor based on Vue3 and Tiptap. It provides powerful document editing capabilities and AI-assisted creation features. Umo Editor supports pagination and normal web layout, Markdown syntax, rich text editing, insertion of various node types, page style settings, document export, and printing. Additionally, it supports custom extensions, multi-language settings, and a dark theme. Umo Editor also supports web layout, and you can use it as a regular rich text editor. Umo Viewer is a document viewer for Umo Editor, providing seamless integration with Umo Editor documents and preview features.

![Umo Viewer](https://s2.umodoc.com/images/umo-viewer-en@2x.png)

## Umo Office

Umo Office is an embeddable office component suite built for business applications, with full support for on-premises deployment. Mount the unified entry component or import individual packages on demand to bring ten office apps (**Word, Excel, PPT, PDF, Mind, Draw, Canvas, Markdown, Pix, and Survey**) directly into your existing web pages. Documents are parsed, edited, and saved back to your backend in their native formats (such as DOCX, XLSX, PPTX, and PDF) right in the browser, while authentication, permissions, and file storage remain under your system's control. Vue 3 apps can mount the components directly, and React, Angular, or vanilla JS projects can integrate via the official embed SDK.

Beyond the ten core office apps, Umo Office provides modular extensions that you can adopt as needed:

- **Document Viewer ([Viewer](https://umodoc.com/products/viewer))**: A standalone read-only viewer for previewing 10+ office and project file types with outline navigation, search, password unlock, and printing.
- **Collaboration & Document Server ([Server](https://umodoc.com/server))**: An optional self-hosted companion server for real-time multi-user collaboration, unified document and template services, batch variable filling, and legacy office format conversion.
- **AI Agents ([AI](https://umodoc.com/ai))**: Context-aware in-editor AI sidebar and standalone chat components for drafting, rewriting with diff review, and tool execution across mainstream LLM providers.
- **Command-Line Tool ([CLI](https://umodoc.com/cli))**: A local CLI for inspecting, reading, editing, batch-populating template variables, and converting office documents in terminals and automation pipelines.
- **MCP Server ([MCP](https://umodoc.com/mcp))**: A standard Model Context Protocol server enabling AI clients and coding agents to read, edit, and generate office documents with structured precision.

Links: [Website](https://umodoc.com) | [Online Playground](https://umodoc.com/apps) | [Documentation](https://dev.umodoc.com)

<table>
  <tbody>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/word@2x.png" alt="Umo Word" />
        <br />
        <strong>Umo Word · Documents</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/excel@2x.png" alt="Umo Excel" />
        <br />
        <strong>Umo Excel · Spreadsheets</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/ppt@2x.png" alt="Umo PPT" />
        <br />
        <strong>Umo PPT · Presentations</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pdf@2x.png" alt="Umo PDF" />
        <br />
        <strong>Umo PDF · PDF Editor</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/mind@2x.png" alt="Umo Mind" />
        <br />
        <strong>Umo Mind · Mind Maps</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/draw@2x.png" alt="Umo Draw" />
        <br />
        <strong>Umo Draw · Diagrams</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/canvas@2x.png" alt="Umo Canvas" />
        <br />
        <strong>Umo Canvas · Whiteboard</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/md@2x.png" alt="Umo Markdown" />
        <br />
        <strong>Umo Markdown · Markdown</strong>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/pix@2x.png" alt="Umo Pix" />
        <br />
        <strong>Umo Pix · Image Editor</strong>
      </td>
      <td width="50%" align="center">
        <img src="https://s3.umodoc.com/images/umo-office/survey@2x.png" alt="Umo Survey" />
        <br />
        <strong>Umo Survey · Forms &amp; Surveys</strong>
      </td>
    </tr>
  </tbody>
</table>

## Online Experience

Visit [https://editor.umodoc.com/demo?target=viewer](https://editor.umodoc.com/demo?target=viewer) for a quick demo.

## Documentation

See [https://dev.umodoc.com/products/en/viewer](https://dev.umodoc.com/products/en/viewer).

## Key Features

- Support for previewing [Umo Editor](https://github.com/umodoc/editor) document content
- Password protection for documents
- Extensive customization options
- Multi-language support
- Custom themes
- Custom document metadata
- Print and share
- Automatic outline extraction
- Zoom and responsive layout
- Display in modal dialogs or embed via iframe

## Browser Support

| Browser                | Version | Support |
| ---------------------- | ------- | :-----: |
| Google Chrome          | Latest  |   ✅    |
| Firefox                | Latest  |   ✅    |
| Safari                 | Latest  |   ✅    |
| Microsoft Edge         | Latest  |   ✅    |
| Internet Explorer (IE) | All     |   ❌    |

## Environment Support

- **Node.js** (>=v18.0.0)
- **Vue** (>=v3.x)
- **Vite** (>=v4.x)

## Join the Community

We encourage users to join the Umo Viewer open-source community and participate in the development and improvement of the product. Whether it's submitting bug reports, feature requests, or code contributions, your involvement is invaluable to our community.

Submit issues or suggestions via [GitHub Discussions](https://github.com/umodoc/viewer/discussions).

Report bugs via [GitHub Issues](https://github.com/umodoc/viewer/issues).

## Contributing

We welcome all forms of contributions, including but not limited to submitting bug reports, feature requests, and code contributions.

## Contact Us

If you have any questions or suggestions, please contact us through the following channels. Before doing so, we recommend reading this documentation thoroughly to understand how to use Umo Viewer.

- Feedback: [GitHub Issues](https://github.com/umodoc/viewer/issues)
- Community: [GitHub Discussions](https://github.com/umodoc/viewer/discussions)
- Email: [contact@umodoc.com](mailto:contact@umodoc.com)

## Technical Exchange

- Discord：[Umo Editor](https://discord.gg/yBwBmm8e)

## Support Us

If you find Umo Viewer useful, please consider supporting us in the following ways:

- ⭐ Star the [Umo Viewer repository](https://github.com/umodoc/viewer) to show your support.
- 🔗 If you use Umo Viewer in your project, add a link to https://github.com/umodoc/viewer.

## Other Products

- [Umo Office](https://umodoc.com): An embeddable office suite for business systems with on-premises deployment support, covering ten office apps (Word, Excel, PPT, PDF, Mind, Draw, Canvas, Markdown, Pix, and Survey) and a multi-format document viewer, with optional real-time collaboration, format conversion, and AI capabilities.
- [Umo Editor](https://dev.umodoc.com/products/en/editor): A localized open-source document editor based on Vue3 and Tiptap.
- [Umo Viewer](https://dev.umodoc.com/products/en/viewer): An open-source, lightweight document viewer for Umo Editor.
- [Umo Editor Next](https://dev.umodoc.com/products/en/next): An enhanced version of Umo Editor that includes all features of the latest Umo Editor while adding or improving support for multi-user real-time collaborative editing, document annotations (comments), document version history, AI-assisted creation, document import/export, tables, and more. It also enhances customization of toolbars and sidebars.
- [Umo Editor Server](https://dev.umodoc.com/products/en/server): A companion server-side software developed to extend Umo Editor capabilities such as multi-user collaborative editing, document annotations, and document import/export.

## Open Source License

Umo Viewer is licensed under the [MIT License](https://github.com/umodoc/viewer/raw/main/LICENSE). You are free to use, modify, and distribute this software, but this does **not** mean you are allowed to remove the copyright information at will. Please retain the Umo Viewer copyright notice and the link displayed in the interface. Removal of these will be considered an infringement. We encourage you to support open-source projects.

This documentation is published under the [CC BY-NC-SA 4.0 DEED License](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en).
