# 多模型大语言模型部署与对比实验
## 项目概述
Deployment and comparative evaluation of multiple large language models (Qwen-7B, ChatGLM3-6B, Baichuan2-7B) on ModelScope platform.
在 ModelScope 平台部署多个大语言模型（Qwen-7B、ChatGLM3-6B、Baichuan2-7B）并进行横向对比实验。

实验内容包括：
- 环境配置  
- 大语言模型本地部署  
- 中文语义问答测试  
- 不同模型的横向对比分析  
---

## 部署模型

本次实验部署并测试了以下开源大语言模型：

1. Qwen-7B-Chat  
2. ChatGLM3-6B  
3. Baichuan2-7B-Base  

---

## 实验环境

| 项目              | 描述         |
| ------------------| ---------- |
| 平台              | ModelScope |
| 设备              | CPU 实例    |
| 操作系统           | Linux      |
| Python 版本       | 3.10       |
| PyTorch 版本      | 2.3.0      |
| Transformers 版本 | 4.33.3     |

---

## 模型下载

### Qwen-7B-Chat

```bash
git clone https://www.modelscope.cn/qwen/Qwen-7B-Chat.git
```

### ChatGLM3-6B

```bash
git clone https://www.modelscope.cn/ZhipuAI/chatglm3-6b.git
```

### Baichuan2-7B-Base

```bash
git clone https://www.modelscope.cn/baichuan-inc/Baichuan2-7B-Base.git
```

---

## 推理运行

```bash
python run_llm.py
```

---

## 测试问题示例

1. 冬天：能穿多少穿多少
   夏天：能穿多少穿多少

2. 单身狗产生的原因有两个，一是谁都看不上，二是谁都看不上

3. 他知道我知道你知道他不知道吗？

4. 明明明明明白白白喜欢他，可她就是不说。

5. “意思”在不同语境中的含义分析

---


