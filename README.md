# Hi，我是 spyderman1123

正在转行做后端开发，从 2026 年 8 月开始系统学 Python，每天记录代码。

## 最近在学

- **并发**：`threading`、GIL 的真实边界、竞态条件与锁的作用域
- **网络编程**：TCP 服务端/客户端、粘包与收发缓冲区
- **面向对象进阶**：描述符、`__slots__`、魔术方法、MRO

## 仓库

| 仓库 | 说明 |
| --- | --- |
| [python-notes](https://github.com/spyderman1123/python-notes) | 学习笔记 + 可运行示例：装饰器、深浅拷贝、OOP 进阶、并发与 GIL、Socket。每个脚本都实际跑过，附踩坑记录 |
| [python-notes/practice](https://github.com/spyderman1123/python-notes/tree/main/practice) | 2026-08 至今跟课敲的 58 个练习文件，原样保留，不做美化 |
| [mall-api](https://github.com/spyderman1123/mall-api) | 商城后端：Express + Sequelize + PostgreSQL，JWT 鉴权、下单事务、库存回滚，48 项冒烟测试全通过 |
| [mall-frontend](https://github.com/spyderman1123/mall-frontend) | Vue 商城前端，[在线 Demo](https://mall-frontend-phi.vercel.app) |

## 技术栈

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vue](https://img.shields.io/badge/-Vue-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

## 学习方式

写代码 → 跑出问题 → 搞清楚为什么 → 记进 README 的「踩过的坑」。

比如 `python-notes` 里那个竞态实验：不加锁的 `+=` 在紧凑循环里跑 80 万次一次不丢，插一个 `time.sleep(0)` 就丢 60%。这种"本地测不出来、上线必炸"的差异，比背概念有用得多。
