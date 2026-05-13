# Vim Tutor — 交互式 Vim 学习指南

一个交互式网页应用，帮助 Vim 初学者从零开始学习 Vim 的基础操作和进阶技巧。

## 快速开始

直接在浏览器中打开 `index.html` 即可开始学习。

```bash
# 用默认浏览器打开
start index.html    # Windows
open index.html     # macOS
xdg-open index.html # Linux
```

### 也支持用 Python 快速启动本地服务器

```bash
python -m http.server 8080
# 然后访问 http://localhost:8080
```

## 功能特点

- **6 大章节 · 22 个小节**：从基础移动到 Vimscript 编程，循序渐进
- **交互式 Vim 模拟器**：在浏览器中练习 Vim 指令，所见即所得
- **模式支持**：普通模式、插入模式、可视模式、命令行模式
- **进度追踪**：点击左侧章节自动标记完成，进度保存在浏览器中
- **搜索功能**：支持 `/` 搜索和 `n` / `N` 跳转
- **终端风格 UI**：暗色主题，代码编辑器的视觉体验
- **完全离线**：单文件 HTML，无需网络、无需安装

## 学习路线

### 第一部分：基础入门
1. **认识 Vim** — 为什么选择 Vim
2. **模式切换** — Normal / Insert / Visual / Cmd
3. **基本移动** — h j k l、单词移动、行内跳转
4. **基本编辑** — 插入、删除、复制、粘贴、撤销
5. **保存与退出** — :w :q :wq :q!

### 第二部分：进阶操作
6. **高效移动** — f t % 跳转、页滚动
7. **搜索与替换** — / ? :s 与正则
8. **可视模式** — 字符、行、块选择
9. **寄存器** — 多剪贴板系统
10. **宏录制** — q 录制、@ 播放

### 第三部分：窗口与工作流
11. **分割窗口** — :sp :vs Ctrl-w
12. **标签页** — :tabnew :tabn
13. **缓冲区** — :ls :b :bn
14. **折叠** — 隐藏代码块

### 第四部分：Vimscript 基础
15. **基本配置** — set 选项详解
16. **键盘映射** — map、noremap、leader
17. **变量与函数** — Vimscript 编程
18. **自动命令** — autocommands

### 第五部分：进阶主题
19. **文本对象** — iw i" i( aw
20. **全局命令** — :g :v
21. **Quickfix** — 错误列表与跳转
22. **插件管理** — vim-plug、推荐插件

### 第六部分：实用技巧合集
- 重复操作 `.`、数字+命令
- Shell 交互、拼写检查、diff 模式
- 大小写转换、行合并等

## 模拟器支持的按键

| 功能 | 按键 |
|------|------|
| 光标移动 | `h` `j` `k` `l` `w` `b` `e` `0` `$` `^` |
| 字符查找 | `f{char}` `t{char}` `F{char}` `T{char}` `;` `,` |
| 文件跳转 | `gg` `G` `:{number}` |
| 进入插入 | `i` `a` `I` `A` `o` `O` |
| 删除 | `x` `dd` `dw` `d$` |
| 复制粘贴 | `yy` `p` `P` |
| 撤销重做 | `u` `Ctrl+r` |
| 可视模式 | `v` `V` |
| 搜索 | `/` `?` `n` `N` `*` `#` |
| 大小写 | `~` |
| 合并行 | `J` |
| 文本对象 | `ciw` |
| 命令行 | `:` → `:w` `:q` `:wq` `:q!` |

## 技术栈

纯前端实现，无任何依赖：
- HTML5
- CSS3（暗色主题、响应式布局）
- Vanilla JavaScript（ES6+）

## 参考资料

- [Vim 官方文档](https://www.vim.org/docs.php)
- [Learn Vimscript the Hard Way](https://learnvimscriptthehardway.stevelosh.com/)
- [Vim Adventures](https://vim-adventures.com/) — 游戏化学习 Vim
- [Open Vim](https://www.openvim.com/) — 另一个交互式 Vim 教程
- [Vim Galore](https://github.com/mhinz/vim-galore) — Vim 知识大全

## License

MIT
