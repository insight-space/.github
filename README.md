# Mindspace · Insight

**Digital-twin platform: model → scene → data binding → replay → big-screen dashboard.**

从参数化/LLM 建模到可视化大屏的自研数字孪生全链路。中文文档见各仓库 README 与 `insight-docs`（内部）。

## 公开模块

| 仓库 | 说明 |
|---|---|
| [insight-studio](https://github.com/mindspace-insight/insight-studio) | 场景编辑器（Wails3 桌面）：三栏编辑、流动组件、日志回放、数据绑定 |
| [insight-viewer](https://github.com/mindspace-insight/insight-viewer) | 大屏驾驶舱（Wails3 桌面，Vue3 + ECharts + three）：3D 数据包脉冲 + 图表同源联动、日志回放 |
| [insight-web](https://github.com/mindspace-insight/insight-web) | 平台门户（Vue3）：平台介绍、案例/模型列表、Studio 下载、注册登录 |
| [insight-mock](https://github.com/mindspace-insight/insight-mock) | 规范驱动的模拟数据生成器（读任意 spec.json 产 JSONL） |
| [insight-data](https://github.com/mindspace-insight/insight-data) | 共享数据根：数据规范（字段模式/枚举）与场景格式样例 |

模型生成器、服务端、管理端与设计文档为内部模块，暂不开源。

## 快速开始

```bash
git clone https://github.com/mindspace-insight/insight-mock.git
cd insight-mock && go run .          # 生成规范模拟数据
# studio / viewer / web 见各仓库 README
```

## 技术栈

Go 1.26 · Wails v3 · Vue 3.5 · Vite 6 · three.js 0.169 · ECharts 5 · Sculta DSL · DeepSeek
