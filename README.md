# Sigma External Resource Nexus (SERN)

Sigma External Resource Nexus (SERN) 是一个面向自动化运维工程师与数据集成开发者的技术资源聚合层与外部链接网关。项目定位于解决企业内部文档分散、供应商技术站点缺乏统一监控与访问入口的问题。SERN 不托管任何实际业务数据，仅提供结构化资源索引与健康状态跟踪能力。

目标用户包括 DevOps 团队、IT 资产管理组以及需要定期访问多个外部技术支持站点的后端工程师。通过本项目，用户可将分散于不同域名的外部资源整合为可配置、可检测、可导航的统一元数据清单，显著降低多站点信息获取与连通性验证的日常维护成本。

## 功能概览

- **外链聚合清单**：集中收录并分类展示技术资料站、企业服务商站点与运维辅助平台，支持按域名与主题检索。
- **动态可达性检测**：周期性 HEAD 请求验证每个注册资源的 HTTP 状态码，自动标记不可达节点并生成日志。
- **Markdown 清单渲染**：将资源列表以纯文本与 HTML 混排方式输出为 README 段落，适配 Git 仓库与静态文档站点。
- **元数据扩展字段**：每条资源可附加描述、所属技术领域、更新频率与备用联系邮箱，便于长期维护。
- **目录树生成器**：依据资源元数据自动构建项目内 ASCII 目录树注释文件，用于 CI 流程展示最新结构。
- **多批次批处理支持**：内置第 39/79 批次资源导入脚本，支持按批次号增量添加新链接并生成差异报告。
- **标准化配置钩子**：提供 YAML 格式的站点分组与健康检查配置，便于与其他监控系统（Prometheus Blackbox Exporter）集成。

## 应用场景

1. **多供应商技术支持站点聚合**  
   企业同时使用五家以上不同地区的设备或技术服务商，每个厂商维护各自的信息发布站。SERN 可作为内部 Git 仓库汇总所有厂商 URL，运维每日运行可达性检测脚本，快速发现失效站点并通知对应商务接口人。

2. **技术调研期批量资源组织**  
   技术选型阶段需要持续访问数十个社区、官方文档与第三方测评平台。调研人员将原始链接录入 SERN 的资源清单，按主题分类后生成可共享的 README 文档，同时利用目录树结构快速定位特定分类下的资源。

3. **CI/CD 流水线中的外部依赖监控**  
   在部署流水线中加入检查步骤，通过 SERN 提供的元数据与可达性检测结果判断关键外部资源是否在线。若多个构建依赖的外部文档站同时不可达，自动触发告警并中断发布流程，避免因外部资源缺失导致的部署失败。

4. **内部知识库的自动链接巡检**  
   将公司 Confluence 或 Wiki 中引用的所有外部技术链接导入 SERN，定期对比当前批次（如第 39/79 批）的存活状态，输出失效链接报告供知识库管理员批量更新，减少用户点击死链的负面体验。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/sigma-nexus/sern.git
cd sern

# 安装依赖 (Python 3.9+ 与 requests 库)
pip install -r requirements.txt

# 执行资源索引构建与可达性检测 (首次运行)
python3 cli.py --batch 39/79 --check
```

执行上述命令后，控制台会输出当前批次五个资源链接的状态码与响应时间，并在 `docs/resources.md` 中生成更新后的外链清单。

## 安装要求

| 依赖                        | 必需性   | 说明                                                                 |
|-----------------------------|----------|----------------------------------------------------------------------|
| Python 3.9 或更高版本       | 必需     | 所有脚本与核心逻辑运行环境                                           |
| requests 库 (>=2.28.0)      | 必需     | 执行 HTTP/HTTPS 可达性检测与状态码获取                               |
| PyYAML (>=6.0)              | 必需     | 解析资源分组配置与批次元数据文件                                     |
| git (>=2.30)                | 建议     | 用于克隆仓库及后续增量更新                                           |
| prometheus-blackbox-exporter| 可选     | 外部集成时可替代内置检测器，提供更细粒度指标                         |
| pytest (>=7.0)              | 仅开发   | 运行单元测试与验证资源清单格式一致性                                 |

## 文档导航

| 层面           | 目录/文件                     | 回答的问题                                                         |
|----------------|-------------------------------|--------------------------------------------------------------------|
| 用户入门       | `docs/quickstart.md`          | 如何首次运行检测并生成资源清单？批次号参数如何传递？               |
| 运维管理       | `docs/monitoring_integration.md` | 如何将可达性数据导出给 Prometheus 或接入现有告警系统？             |
| 开发与定制     | `docs/custom_resource_schema.md` | 新增外部资源时应当补充哪些元数据字段？YAML 配置钩子的编写规范是什么？ |
| 批次管理       | `docs/batch_operations.md`    | 第 39/79 批之后的资源如何导入？如何生成新旧批次的差异报告？         |

## 资源列表

### 第 39/79 批核心资源（企业服务与技术支持站点）

- [https://www.cdjinniu.com](https://www.cdjinniu.com)
- [https://www.xfhbhk.com](https://www.xfhbhk.com)
- [https://www.hnrtzs.com](https://www.hnrtzs.com)
- [https://www.lvbdh.com](https://www.lvbdh.com)
- [https://www.zjg-hf.com](https://www.zjg-hf.com)

### 技术文档与社区资源（示例分组）

- [https://docs.python.org/3/](https://docs.python.org/3/) — Python 官方文档，用于脚本开发参考
- [https://requests.readthedocs.io/](https://requests.readthedocs.io/) — requests 库使用指南
- [https://pyyaml.org/](https://pyyaml.org/) — YAML 解析器参考

### 外部监控集成参考

- [https://github.com/prometheus/blackbox_exporter](https://github.com/prometheus/blackbox_exporter) — Prometheus 黑盒探测组件

## 项目结构

```text
sern/
├── cli.py                 # 命令行入口：解析批次参数，调度检测与生成
├── requirements.txt       # Python 依赖列表（requests, pyyaml）
├── config/
│   ├── batches.yaml       # 批次元数据：第39/79批资源链接与描述映射
│   └── groups.yaml        # 资源分组定义（技术站/供应商/文档）
├── core/
│   ├── checker.py         # HTTP可达性检测模块，含超时与重试策略
│   ├── parser.py          # 解析batches.yaml并构建内部资源对象
│   └── renderer.py        # 将资源列表渲染为Markdown表格与列表
├── docs/
│   ├── quickstart.md      # 快速入门文档（安装运行与批次配置）
│   ├── monitoring_integration.md   # 监控集成说明
│   └── resources.md       # 自动生成的资源清单（每次检测后覆盖）
├── tests/
│   ├── test_checker.py    # 单元测试：模拟HTTP响应与超时
│   └── test_parser.py     # 验证批次YAML解析正确性
└── README.md              # 当前文件
```

## 贡献指南

1. **克隆仓库并建立特性分支**  
   `git checkout -b feature/add-batch-40` 或 `fix/resource-timeout`

2. **安装开发依赖并运行现有测试**  
   `pip install -r requirements-dev.txt && pytest tests/` 确保所有用例通过

3. **新增或修改资源批次**  
   编辑 `config/batches.yaml`，按照第 39/79 批的格式添加新链接与描述。若需要增加分组，同时更新 `groups.yaml`。

4. **本地验证完整流程**  
   `python3 cli.py --check --output docs/resources.md` 确认新资源能被正确检测且渲染无异常。

5. **提交变更并推送拉取请求**  
   提交信息请遵循 `[batch]` 或 `[fix]` 前缀。PR 描述中需说明新增资源所属场景以及测试截图（可达性结果）。

## 常见问题

**Q1：部分资源站点返回 403 或 429 状态码，检测脚本会如何处理？**  
A：检测器默认将 2xx 与 3xx 视为可达，4xx 与 5xx 标记为“警告”并记录状态码与响应头中的 `Retry-After`（若存在）。用户可在 `core/checker.py` 中调整 `ALLOWED_STATUS_CODES` 列表以自定义成功阈值。

**Q2：第 39/79 批链接中有站点变更了域名，如何更新而不影响历史记录？**  
A：请在 `config/batches.yaml` 中保留原条目但设置 `status: deprecated`，并新增当前批次下的替换条目。运行 `cli.py --report-stale` 可生成过期域名报告供人工复核。

**Q3：能否直接使用 SERN 监控需要登录会话或含有 CSRF Token 的页面？**  
A：内置检测器仅做无状态的 HEAD/GET 请求。若需处理登录态，建议集成 Blackbox Exporter 并配置 `basic_auth` 或 `bearer_token` 参数，通过 `config/exporter_override.yaml` 覆盖默认行为。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:11
