# iqiyi-draft-workflow —— 爱奇艺数字资产库草稿箱批改工具

一个**自包含 HTML 工具**(单文件,无依赖),把 [asset.iqiyi.com](https://asset.iqiyi.com) 数字资产库「草稿箱」的批量批改流程沉淀成「填参数 → 生成 Playwright 脚本」。

## 它解决什么

手动一条条改素材太慢。这个工具把两条链路参数化,生成可直接粘贴运行的 Playwright 脚本:

- **Script A · 改所属项目**:列表页把多条素材的「所属项目」从源项目批量改到目标项目。自带「跳过审核中锁定行」+ 自消费循环(改完即掉出视图),断点可重跑。
- **Script B · 编辑页填表 + 发布**:进每条素材编辑页,自动填 `内容类别 / 标签 / 气氛时间 / 天气` 四项并点发布,循环到清零。

## 怎么用

1. 浏览器打开 `iqiyi-draft-workflow.html`。
2. 填参数(源项目名、目标项目名、标签、内容类别分组、可选 Excel 交叉校验)。
3. 点生成 → 复制 Script A / Script B。
4. 在 Claude Code 里,通过 **Playwright MCP** 的 `browser_run_code_unsafe` 运行(需已登录的持久化 Chrome profile)。

## 设计要点

- **气氛时间 / 天气从文件名编码解析**:读取编辑页素材文件名,取倒数第 4 段=气氛码、倒数第 3 段=天气码,按 LED 资产命名规范字典映射(`AN→下午`、`NT→夜晚`、`N→正常天气`、`R→下雨`…)。车拍等带方向码的文件名尾段位置不变,取倒数 4/3 段恒成立。
- **内容类别 = 分类模块**:可加多组,每组 = 内容类别 + 素材名清单;首个命中即填该类别,都没命中用默认类别。
- **Excel 仅交叉校验**(可选):文件名推出的值与 Excel 打架时在结果里标「存疑」,不阻塞填写。

## 依赖

- Playwright MCP(对话式驱动浏览器),需一个已登录 asset.iqiyi.com 的持久化 Chrome user-data-dir。
- 脚本基于站点的 Vue + Element UI DOM 实测沉淀(`.line-value` + label 兄弟定位、标签 type+Enter、字段间 Escape 关 popper 等)。

## 来源

沉淀自「斗局」项目实战(41 条素材全量发布验证)+ LED 资产命名规范。仅供内部自动化使用。
