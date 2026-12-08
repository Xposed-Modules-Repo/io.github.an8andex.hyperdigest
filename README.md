# HyperDigest（AI通知总结）

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![LSPosed API](https://img.shields.io/badge/libxposed-API%20102-brightgreen.svg)](https://github.com/libxposed/api)
[![HyperOS](https://img.shields.io/badge/HyperOS-4-orange.svg)](#兼容性)
[![Package](https://img.shields.io/badge/Package-io.github.an8andex.hyperdigest-informational.svg)](https://modules.lsposed.org/module/io.github.an8andex.hyperdigest)

本地端侧与云端大模型驱动的 HyperOS 通知摘要模块。

把通知中心里零散的折叠通知交给大模型，压成一句能一眼读完的摘要。

---

## 功能

- **分组摘要**：同一应用的多条折叠通知合并为一段带流光的摘要，直接显示在通知卡片上
- **长通知概括**：正文过长的单条通知自动提炼要点，不必展开就能读完
- **重要通知识别**：按内容判断重要性，收纳推广类通知，重要通知进独立分区
- **减少干扰**：配合勿扰规则只放行重要通知，其余静默收纳

## 三种推理方式

| 方式 | 说明 |
| --- | --- |
| 本地 MNN | 端侧推理，通知不离开设备；支持 Hexagon NPU、Vulkan GPU 与 CPU 回退 |
| 系统 MiMo | 兼容的玄戒设备直接调用系统内置模型 |
| 第三方 API | 任一 OpenAI 兼容接口，填写地址、模型名与密钥即可 |

## 兼容性

- HyperOS 4 / Android 17 / ARM64
- LSPosed，需支持 libxposed API 102
- 作用域：系统框架、系统界面、通知管理、设置、模块自身；使用 MiMo 时另加小米 AI 服务

## 隐私

本地模型模式下通知内容不离开设备。切换到第三方 API 后，用于摘要、概括与分类的通知内容会发送给所配置的服务商，界面会明确提示。

## 协议

GPL-3.0。基于上游 [LocalAiNotif For HyperOS](https://github.com/InternetBugs/LocalAiNotif-For-HyperOS) 分支维护，上游作者酥鱼（InternetBugs）。

## 源码

https://github.com/An8andex/LocalAiNotif-For-HyperOS
