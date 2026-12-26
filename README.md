# 移动互联网软件工程实践

**从 HarmonyOS 新闻列表到 Java 接口**　2023 秋季 · ArkTS · Java · MySQL

[应用模型](1/harmonyOS/) · [新闻阅读](1/news2/) · [课程项目](project/) · [参考样例](project/Frontend/Ref/)

## 先跟踪一次页面跳转

在第二版新闻阅读练习里，对照下面三个文件，查看一条新闻怎样从数据源进入列表，再进入详情页。

| 层次 | 代码 | 问题 |
| --- | --- | --- |
| 数据 | [ListDataSource.ets](1/news2/entry/src/main/ets/viewmodel/ListDataSource.ets) | 列表从哪里读取数据？ |
| 列表 | [ListPage.ets](1/news2/entry/src/main/ets/pages/ListPage.ets) | 页面如何组织新闻条目？ |
| 详情 | [DetailPage.ets](1/news2/entry/src/main/ets/pages/DetailPage.ets) | 打开单篇新闻后显示哪些字段？ |

还可对照[初版新闻列表](1/news/entry/src/main/ets/view/NewsList.ets)，或分别打开 [FA](1/harmonyOS/test_FA/) 和 [Stage](1/harmonyOS/test_stage/) 示例查看应用结构。

## 课程项目的服务端

- [PostAPIController](project/project1/src/main/java/app/web/PostAPIController.java) 提供帖子查询和写入入口，数据访问见 [PostRepo](project/project1/src/main/java/app/data/PostRepo.java)。
- [Java 工程](project/project1/pom.xml) 与 [MySQL 表结构](project/Backend/sql/) 分开保存。演示时请使用自己的测试数据。

## 如何打开

在 DevEco Studio 中单独导入 `1/news/` 或 `1/news2/`，并核对对应 SDK。后端从 `project/project1/` 的 Maven 配置开始阅读。`project/Frontend/Ref/` 收录参考实现，各示例保留自己的文档和署名。
