[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect

## 目标

NextCollect 按配置的时间间隔自动从授权来源获取数据，并记录观测及其来源信息。它支持用于以人为本分析和报告的可靠历史数据集，减少重复的人工收集。

**授权来源 → 定时采集 → 校验和规范化 → 幂等持久化 → 运行记录和监控。**

## 拟定范围

- 按机构定义数据来源、连接器、采集计划（间隔或日历）、时区、允许字段、目标、负责人和保留规则。
- 以版本化、最小权限的连接器从获批准的 API、数据库或文件获取信息；保留来源时间、采集时间、来源标识、运行 ID 和模式版本。
- 校验记录，成功校验的数据重试时无重复地存储；按政策保留历史快照或增量记录。跟踪错过的采集窗口、错误及重试结果，支持受控重放和回填。
- 提供运行状态、最近一次成功采集及数据新鲜度；持续失败时通知负责人员。禁止将凭据嵌入代码、日志或数据导出结果。

## 模块边界

NextCollect 管理定时采集作业、检查点与采集历史；NextIntegration 管理可复用连接器；NextData 管理结构化数据治理与模式；NextStorage 管理文件和对象存储。NextForm 接收人工填写的表单，不轮询数据来源。NextConfig 管理机构专属配置；NextID/NextRole 授权人员和服务主体；NextLog/NextMonitor 与 NextAudit 提供监控和独立审计证据。

## 验收标准（提案）

用合成或明确授权的数据验证按设定间隔采集、时间及来源元数据准确、幂等重试、数据源故障恢复、验证和隔离无效记录、租户隔离、授权访问与保留规则。以预先声明的基准比较人工投入和数据新鲜度；功能实现不是经证实的人类收益。

- **独立产品仓库:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [框架规范](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.md) · [框架目录](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md) · [NextRoadmap 分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**状态：**私有文档和规划工作区。创建仓库并未授权或证明已有采集器、调度器、已接通的数据源、定期作业、生产数据采集或部署。
