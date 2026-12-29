[![人体机能学 · 分类练习 · 错题复盘 · 模拟考试](showcase/cover.jpg)](https://delermanboy.github.io/human-physiology-quiz/)

# 人体机能学

按人体系统复习机能学，既可以逐章练习，也可以用模拟考试检查掌握情况。

**[↗ 在线体验](https://delermanboy.github.io/human-physiology-quiz/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 1,020 道题，怎么分组练？

- **复习单章**　从「分类修炼」选择正在学的系统。
- **考前排查**　用随机练习混合不同章节，再回看错题。
- **限时自测**　进入模拟考试，按题型完成这一轮。

[查看题库和题型](questions.json)

## 界面预览

| 分系统练习 | 题库总览 |
| :---: | :---: |
| [![分系统练习](showcase/detail.jpg)](showcase/detail.jpg) | [![题库总览](showcase/home.jpg)](showcase/home.jpg) |

<sub>封面为主题插画，仅作视觉展示。上方两图为项目界面截图。</sub>

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。
