# OJ 助手 · 算法题 AI 生成浏览器扩展

Edge / Chrome 扩展（Manifest V3），开源免费。在 OJ 题面页按一次快捷键，自动抓取题面与代码模板，用你自备的大模型 API 生成解题思路与可提交代码——**全程不切屏、不刷新、不打断沉浸计时**。

## 支持的平台

程天学（acm.tju.edu.cn）、力扣、洛谷、Codeforces、蓝桥、PTA、牛客、AcWing、AtCoder、VJudge。
其它网站可在扩展弹窗里点「在当前网页启用」手动注入。

## 安装

1. 到 [Releases](https://github.com/Drench-Moon/OJ_helper/releases/latest) 下载 `Prompt_coding.zip`，解压到一个固定目录（不要放下载/临时目录）；
2. 打开 `edge://extensions` 或 `chrome://extensions`，开启「开发人员模式」；
3. 点「加载解压缩的扩展」，选择解压出来的文件夹；
4. 点工具栏的扩展图标 → 选择模型服务（推荐 DeepSeek）→ 填自己的 API Key → 保存 → 点「测试连通性」。

支持 DeepSeek、硅基流动、Kimi、通义、豆包、智谱、OpenRouter、本地 Ollama 等任何兼容 OpenAI `/chat/completions` 的服务。API Key 只保存在浏览器本地。

## 快捷键（可在右键菜单里自定义）

| 快捷键 | 功能 |
| --- | --- |
| Alt+G | 抓取当前题目并生成 |
| Alt+C | 静默生成，只把代码复制到剪贴板（防窥屏） |
| Alt+S | 显示 / 隐藏悬浮球 |
| Alt+Shift+R | 复位悬浮球与面板位置 |

## 更新

扩展页点一次「重新加载」即可，答题页无需刷新；扩展会自己重注入脚本。

## 代码偏好

右键悬浮球 →「✏ 代码偏好」，可勾选「生成代码不要任何注释」，也可手写换行、大括号、输入输出等偏好，保存后对下次生成生效。

## 使用边界

本项目仅用于课后自主练习与学习辅助，不用于监考、竞赛及课程考核。生成内容仅供思路参考，最终提交的代码请自行理解与验证。
