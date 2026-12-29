# 吉林大学《分布计算系统》期末复习

[十章思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc) · [按章节分类的题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh) · [综述题速记](essays.md) · [十章自测](#十章自测)

给下一届同学的一份复习笔记。考完后回看，这次遇到的不少题目在往年资料里都能找到相近的考点。建议先做题，再回课件查自己说不清的地方。每年的题型和范围都可能变化。

**明天就考试？** 先做下面的自测，再用 [两道综述题共用的记忆表](essays.md) 练习写提纲。还有时间就从 [资料来源](#资料来源) 找回忆卷，独立做一遍。

## 飞书分章导航

| 章节 | 看图 | 做题 |
| --- | --- | --- |
| 第 1 章 绪论 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#ZYYJdMIWEoqneaxEXxLcrsGen2f) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnC6BsQqTbnMTayPJqmSE0ph) |
| 第 2 章 进程通信 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcn8YnVPMsu21DDaRhwKaAODf) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnZC8iALRoS47DmnZRZIv3eb) |
| 第 3 章 命名与保护 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnrLSbmrbaoOSthUsLeCKJ9g) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcn0DgVVsqMUmNEyTnIEGwHrg) |
| 第 4 章 同步和互斥 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnUaiCJAcD8voObUVDOhjaaf) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnOkVf90nixhnadn5L1wS9cd) |
| 第 5 章 分布式系统中的死锁 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnHSGnOCRXMcgikz8aMwIsad) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnLlaDQb8kDXqYiu1U5Z2mog) |
| 第 6 章 分布式系统中的容错技术 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnjHleTBP6MiwK0WbSXcCd35) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcncA5RukK0hnH4daCiDIROYf) |
| 第 7 章 分布式数据管理 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnw06o1juyNzSv42t2xdNTnc) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcn0shzlQVZ6SvzdeieUOrbuf) |
| 第 8 章 分布式文件系统 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcna3ILDsoZdPYeQjDmDFonLf) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnPRH5S1BpJRMXKmyLX3xrCc) |
| 第 9 章 分布式调度 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnc8F5BhVBbNg9jmCQSnJTcL) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnwDbMMqyoa8YB1Likq5Z5Lf) |
| 第 10 章 分布式共享存储器 | [思维导图](https://kcnb9fbfl7ed.feishu.cn/docx/SLgad8pxjoSa6TxE2QfcKidYnDc#doxcnXPTSqeiR7EGbEwa6ysOaeh) | [分类题库](https://kcnb9fbfl7ed.feishu.cn/docx/GH7sdbYVloARA5xnUMucq4Qcnfh#doxcnqC5Ug0WNC75fZiVW8HzB5c) |

## 十章自测

每行先遮住右侧，试着用一句话回答。

| 章节 | 问自己 | 核对关键词 |
| --- | --- | --- |
| 1 绪论 | 名字透明和位置透明有什么区别？ | 从不同地方访问用同一个名字。位置透明还要求名字不暴露资源位置，资源迁移后仍能沿用原名。 |
| 2 进程通信 | 更新需要发给一组副本怎么办？ | 用组播传播更新，按需求选择可靠性与顺序保证。 |
| 3 命名与保护 | 重复解析和递归解析，谁继续查？ | 重复解析由请求方继续查，递归解析由服务器代查。 |
| 4 同步与互斥 | 标量时钟较小能证明因果关系吗？ | 不能。因果先后能推出时钟先后，反推不成立。Lamport 互斥需 3(n−1) 条报文，RA 需 2(n−1) 条。 |
| 5 死锁 | 环和结怎么选？ | 经典 AND 模型看环，OR 模型看结。时间戳法回退重启保留原时间戳，防止饥饿。 |
| 6 容错 | 异步恢复看到孤儿报文怎么办？ | 有收无发，接收方回退。反复检查直到无孤儿。按课程定义，强一致还要求无丢失报文。 |
| 7 分布式数据管理 | 2PL 和 2PC 各管什么？ | 两阶段封锁保证冲突可串行化，严格 2PL 仍可能死锁。两阶段提交协调全局提交或中止，保证原子性。 |
| 8 分布式文件系统 | 对话语义下，谁能看见修改？ | 按课件，同机立即可见。异机要等写者关闭后再开始新对话。 |
| 9 分布式调度 | 粒度等于 1 属于哪类？ | ≤1 为细粒度，最优聚类类型不确定。粗粒度可在线性聚类中找到最优解。 |
| 10 分布式共享存储器 | Berkeley 协议下，读到别人的重写块会怎样？ | 原所有者转共享重写，读者变有效，主存暂不更新。换出重写或共享重写块时才需要写回。 |

## 两个容易丢分的例子

**读写定额**　7 份副本，想让读操作最方便，取读定额 1、写定额 7。检查两条条件，读定额与写定额之和大于 7，写定额的两倍也大于 7。只看第一条会误选 (5, 3)。

**对话语义**　A 和 B 同机，C 在另一台机器上。三人都打开文件后，A 把 10 改成 20。B 立刻看到 20。若 C 在 A 关闭前重开，仍看到 10。即使随后 A 关闭，C 也要再开一次才能看到 20。

## 资料来源

- [2023 年回忆卷 · Phil_jida](https://blog.csdn.net/m0_46335449/article/details/135460025)
- [2024 年回忆卷及 2023 年部分解析 · Atoposyz](https://atoposyz.github.io/posts/courses/CourseOfDCS_highlight)
- [分布计算系统题解 · Phil_jida](https://blog.csdn.net/m0_46335449/article/details/135445498)

本仓库为个人复习整理，使用 AI 辅助归纳。回忆卷和题解可能有误，课程定义以当年授课材料为准。感谢原作者分享。欢迎通过 Issues 补充勘误，请标明章节、题目来源和修改理由。
