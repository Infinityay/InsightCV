# 🧠 InsightCV — AI 智能简历解析系统

> **一句话简介：**
> InsightCV 是一个基于 **Java + Python 微服务架构** 的智能简历解析系统，利用大语言模型（LLM）从 PDF、Word、图片等格式的简历中自动提取候选人的关键信息，生成结构化结果。

---

## 📘 项目简介

在招聘流程中，大量候选人简历需要人工筛选。
InsightCV 通过融合 **Spring Boot + FastAPI + OpenAI API** 实现自动化信息抽取，具备以下特点：

* 🧾 支持多种简历格式（PDF / Word / 图片 / txt）；
* ⚙️ 自动格式转换（统一为 PDF）；
* 🧠 基于 LLM（如 GPT-5）智能提取信息；
* 📊 返回结构化 JSON 结果，前端即时展示；
* 🚀 微服务架构：Java 负责业务编排，Python 负责 AI 推理。

---

## 🏗️ 系统架构概览

```
[Web 前端]  ←→  [Java 网关服务]  ←→  [Python AI 服务]  ←→  [OpenAI API]
```

| 模块               | 技术栈                     | 职责                      |
| ---------------- | ----------------------- | ----------------------- |
| **Web 前端**       | React + Tailwind        | 文件上传、结果展示、状态提示          |
| **Java 网关服务**    | Spring Boot 3 + Java 21 | 文件上传、格式判断、调用 Python 微服务 |
| **Python AI 服务** | FastAPI + OpenAI SDK    | 提取简历关键信息、生成结构化 JSON     |
| **文件转换模块**       | LibreOffice / pdfbox    | 将 Word / 图片转为 PDF       |
| **存储模块**         | MinIO / LocalFS         | 存储上传文件和中间结果             |

---

## 📅 开发时间线（基础版）

| 阶段                     | 模块                   | 任务内容                                     | 预计周期  |
| ---------------------- | -------------------- | ---------------------------------------- | ----- |
| **阶段 1：项目初始化**         | 全体                   | 创建 Git 仓库、编写 README、定义 JSON Schema       | 0.5 天 |
| **阶段 2：前端开发**          | React + Tailwind     | 实现文件上传、进度条、结果展示                          | 1 天   |
| **阶段 3：Java 网关服务**     | Spring Boot          | 实现 `/upload` 接口、保存文件、判断格式、调用 Python 微服务  | 1 天   |
| **阶段 4：文件转换模块**        | LibreOffice / pdfbox | Word → PDF；图片 → PDF                      | 0.5 天 |
| **阶段 5：Python AI 微服务** | FastAPI + OpenAI     | 实现 `/extract` 接口；读取 PDF 文本；调用 LLM API 解析 | 1.5 天 |
| **阶段 6：系统集成**          | Java + Python + 前端   | 联调测试、错误处理、返回 JSON 结果到前端展示                | 1 天   |
| **阶段 7：优化与文档**         | 全体                   | 完善日志、异常处理、编写部署文档                         | 0.5 天 |

**总开发周期：约 5.5~6 天（单人开发可行）**

---

## 📤 文件处理与提取逻辑

1. **前端上传文件**
   支持 `.pdf` `.docx` `.jpg` `.png` `.txt`
   → 发送到 Java 网关。

2. **Java 网关处理**

   * 判断文件类型；
   * 若非 txt → 转为 PDF；
   * 将 PDF 发送至 Python AI 微服务。

3. **Python AI 微服务**

   * 解析 PDF 文本；
   * 调用 OpenAI 模型生成结构化 JSON。

4. **结果回传前端**
   前端展示提取结果（基础信息、教育、工作、项目、技能）。

---

## 📑 输出 JSON 结构

```json
{
  "basicInfo": {
    "name": "张三",
    "email": "zhangsan@example.com",
    "phone": "13800000000",
    "gender": "男",
    "location": "北京",
    "jobIntention": "Java后端开发"
  },
  "education": [
    {"school": "清华大学", "major": "计算机科学", "degree": "本科", "startDate": "2018-09", "endDate": "2022-07"}
  ],
  "workExperience": [
    {"company": "阿里巴巴", "position": "Java开发工程师", "startDate": "2022-07", "endDate": "present", "description": "负责后端开发"}
  ],
  "projectExperience": [
    {"project": "简历抽取系统", "role": "开发者", "time": "2024", "description": "实现AI抽取模块"}
  ],
  "skills": ["Java", "Spring Boot", "Python", "Docker"]
}
```

---

## ⚙️ 环境与部署

### 🐳 Docker Compose（后期）

计划拆分三个服务：

| 服务           | 端口   | 描述                  |
| ------------ | ---- | ------------------- |
| `frontend`   | 3000 | React 前端            |
| `gateway`    | 8080 | Java Spring Boot 后端 |
| `ai-service` | 8000 | Python FastAPI 服务   |

```bash
docker-compose up --build
```

---

## 🚀 后续扩展计划（可选）

| 模块                  | 功能                               |
| ------------------- | -------------------------------- |
| **OCR 模块**          | 处理扫描版 PDF / 图片简历                 |
| **Layout-Aware 抽取** | 接入论文版索引指针机制                      |
| **自动评估模块**          | 使用匈牙利算法计算字段匹配准确率                 |
| **前端可视化**           | 高亮展示简历中对应字段的来源                   |
| **本地模型接入**          | 替换 GPT 为自训练模型（如 Qwen 或 DeepSeek） |

---

## 🧩 项目亮点（可放简历上）

* 构建 **Java + Python 微服务协同架构**；
* 统一处理多格式文件，支持自动转 PDF；
* 基于 **OpenAI API** 实现结构化信息抽取；
* React 前端即时展示结果；
* 模块化设计，后续可扩展 OCR 与评估系统。


