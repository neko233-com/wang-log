# wang-log

[English](README.md) | 简体中文

内存结构化日志，支持级别过滤。派生日志器使用受检 Rc 共享收集器并复制字段。Last 返回独立记录快照，FormatJson 保留字面键并正确转义。未知级别默认 INFO。不是持久化服务，请脱敏并管理内存生命周期。

当前 main 模块别名 StructuredLog，入口 src/Log.wang，清单 0.2.0 开发版本；历史 v0.1.0 标签保留，不视为当前语言验收或新标签发布。依赖使用确定提交并保留锁文件。

```sh
wang check .
wang test tests/Log.test.wang --strict -j 1
wang test tests/Log.test.wang --strict --wbc -j 1
wang test tests/Log.test.wang --strict --native -j 1
```

Mac arm64、CWANG=0：VM/WBC/原生 AOT 每种 5/5 通过，无 unsupported。精确编译器 SHA 见英文文档，不代表其他平台验收。
