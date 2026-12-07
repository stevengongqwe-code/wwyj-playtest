# 万物有价 · 永夜审判庭（Browser Playtest Build）

《万物有价 · 永夜审判庭》的公开浏览器试玩单文件打包版本，托管于 GitHub Pages。

- **在线试玩**：https://stevengongqwe-code.github.io/wwyj-playtest/

## 仓库说明

- 本仓库为可直接在浏览器试玩的**静态单文件构建产物**（`index.html`，内嵌资源与运行时脚本），不包含工程源码、构建配置或私有开发历史。
- 未附加开源许可证（MIT/Apache 等）；美术、文案与游戏内容版权保留所有权利，仅供在线试玩与体验。

## 本地预览

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# 打开 http://127.0.0.1:8000/
```

## 目录结构

```text
├── .nojekyll                # 禁用 GitHub Pages Jekyll 处理
├── index.html               # 试玩构建单文件
├── README.md                # 试玩与版权说明
└── .github/workflows/ci.yml # 文件完整性、内联 JS 语法与凭据扫描检查
```
