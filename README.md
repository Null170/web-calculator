# 网页版计算器

一个纯原生 HTML / CSS / JavaScript 实现的桌面计算器，无需构建工具和第三方依赖，浏览器打开即用。

## 功能

- 四则运算：加、减、乘、除
- 百分比、正负号切换、小数点、退格、清空
- 除以零等非法运算给出错误提示
- 支持键盘输入：数字、`+ - * /`、回车（`=`）、退格、`Esc`（清空）、`%`
- 响应式布局，适配手机与桌面浏览器

## 使用方式

直接用浏览器打开 `index.html` 即可，例如：

```bash
# 任选其一
open index.html        # macOS
xdg-open index.html   # Linux
start index.html      # Windows
```

或启动一个本地静态服务：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 目录结构

```
web-calculator/
├── index.html    # 页面结构、样式与交互逻辑（单文件自包含）
├── preview.png   # 界面预览图
└── README.md     # 项目说明
```

## 技术说明

- 不使用 `eval`，运算通过状态机逐步计算，避免脚本注入风险。
- 浮点结果会做精度修正（保留 12 位有效数字后去除尾差）。
- 最多输入 12 位数字，超出后忽略多余输入。

## 预览

![计算器预览](preview.png)
