<p align="center">
  <img src="./assets/sumeru-4b.png" width="100%" alt="Sumeru-4B · Pushing the Frontier of Scientific Reasoning at 4B Scale">
</p>

<p align="center">
  Shengji Tang<sup>*</sup>, Haonan He<sup>*</sup>, Yichen Jiang, Weihao Lin, Fangchen Yu,<br>
  Wenlong Zhang, Shufei Zhang, Wanli Ouyang, Bo Zhang, Peng Ye<sup>†</sup><br>
  <strong>上海人工智能实验室 · AI4SGI 团队</strong><br>
  <sub>* 同等贡献 &nbsp;&nbsp; † 项目负责人</sub>
</p>

<p align="center">
  <a href="https://ai4sgi.github.io/Sumeru/"><img src="./assets/link-project.svg" width="101" alt="Project"></a>
  <a href="https://arxiv.org/abs/2612.22238"><img src="./assets/link-paper.svg" width="85" alt="Paper"></a>
  <a href="https://huggingface.co/AI4SGI/Sumeru"><img src="./assets/link-huggingface.svg" width="140" alt="Hugging Face"></a>
  <a href="https://modelscope.cn/models/AI4SGI/Sumeru"><img src="./assets/link-modelscope.svg" width="132" alt="ModelScope"></a>
  <a href="./README.md"><img src="./assets/link-en.svg" width="99" alt="English"></a>
</p>

**Sumeru-4B（须弥）** 是基于 Qwen3.5-4B 训练的稠密模型。它将 FrontierScience-Olympiad 准确率从 **42% 提升至 59%**，将 SciCode 得分从 **11.60 提升至 32.51**。推理时只需加载一套权重，就能处理数学、物理、化学、生物和科学编程任务。

## 训练方法

《维摩诘经》中，一粒芥子能容纳整座须弥山。模型由此得名。五位教师各有所长，一个 4B 模型能学到多少？

<img src="./assets/framework.svg" width="100%" alt="数学证明能力迁移、领域强化学习，以及按题目选择教师的多教师蒸馏。">

1. **数学证明微调（Proof SFT）。** 我们用 10,000 条解题和证明评判样本微调 Qwen3.5-4B。评测得分趋于稳定后，模型仍在把概率集中到越来越少的候选词元上。
2. **带熵正则的蒸馏（ER-OPD）。** 我们冻结微调后的模型，让它指导一份从原始 Qwen3.5-4B 出发的学生模型。学生自己生成解答，教师逐步反馈。熵正则项鼓励学生保留不同解法，为后续强化学习留出探索空间。
3. **领域强化学习（Domain RL）。** 同一次物理训练产生了两位教师，早期模型解物理题更简洁，后期模型更擅长数学。另两次训练分别用评分细则指导化学和生物问答，用单元测试检验科学计算代码。
4. **多教师蒸馏（MOPD）。** 我们按每位教师在具体题目上的成功率分配任务，并冻结一份 ER-OPD 阶段的学生模型，专门指导数学证明。学生每生成一份解答，只由一位教师逐个词元提供反馈。

**为什么要逐题选择教师？** 我们让四个候选模型对每道题各作答 16 次。结果发现，有 77 道物理题，只有化学与生物教师能在每题的 16 次尝试中至少答对 8 次。

## 评测结果

Sumeru-4B 在 **8 项科学推理评测**中均超过了 9 个小模型基线和 Qwen3.5-9B。在 AMO-Bench 上，它以 **63.00** 分位列全部 17 个参评模型之首。

<img src="./assets/benchmark-overview.png" width="100%" alt="Sumeru-4B 与七个小模型在八项科学评测上的表现。下表列出全部 17 个模型的得分。">

每题作答四次取平均分（`avg@4`），全程不调用工具或检索。**粗体**和<ins>下划线</ins>分别标出每列最高和次高的不同分数。Δ 表示相对 Qwen3.5-4B 的提升。

<table>
  <thead>
    <tr><th align="left">模型</th><th colspan="4">科学与物理</th><th colspan="3">数学</th><th>编程</th></tr>
    <tr><th align="left">8B–40B</th><th align="right">FS-O</th><th align="right">FS-R</th><th align="right">HiPhO</th><th align="right">HLE</th><th align="right">Proof</th><th align="right">AIME</th><th align="right">AMO</th><th align="right">SciCode</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">DRIFT-8B-Physics</td><td align="right">11.00</td><td align="right">10.50</td><td align="right">14.70</td><td align="right">3.50</td><td align="right">8.50</td><td align="right">55.80</td><td align="right">16.50</td><td align="right">24.70</td></tr>
    <tr><td align="left">Ministral-3-8B-R</td><td align="right">12.00</td><td align="right">17.60</td><td align="right">11.30</td><td align="right">4.30</td><td align="right">5.00</td><td align="right">35.80</td><td align="right">7.00</td><td align="right">4.70</td></tr>
    <tr><td align="left">Qwen3.5-9B</td><td align="right">55.00</td><td align="right">25.70</td><td align="right">31.30</td><td align="right">15.80</td><td align="right">25.40</td><td align="right">77.50</td><td align="right">34.50</td><td align="right">25.50</td></tr>
    <tr><td align="left">Qwen3.5-35B-A3B</td><td align="right"><strong>64.50</strong></td><td align="right">26.80</td><td align="right"><strong>38.50</strong></td><td align="right"><ins>19.60</ins></td><td align="right">31.30</td><td align="right">94.20</td><td align="right">53.00</td><td align="right">40.50</td></tr>
    <tr><td align="left">GPT-OSS-20B</td><td align="right">40.75</td><td align="right">25.44</td><td align="right">24.63</td><td align="right">7.60</td><td align="right">19.11</td><td align="right">80.83</td><td align="right">25.00</td><td align="right">34.81</td></tr>
    <tr><td align="left">Inkling-2-Mini</td><td align="right">61.25</td><td align="right">20.97</td><td align="right">37.56</td><td align="right"><strong>28.06</strong></td><td align="right"><strong>63.45</strong></td><td align="right"><strong>95.83</strong></td><td align="right">39.00</td><td align="right"><strong>46.27</strong></td></tr>
    <tr><td align="left">Muse-Glimmer-30B</td><td align="right"><ins>61.75</ins></td><td align="right"><strong>30.75</strong></td><td align="right"><ins>37.61</ins></td><td align="right">18.28</td><td align="right">34.29</td><td align="right">91.67</td><td align="right">50.00</td><td align="right"><ins>42.62</ins></td></tr>
    <tr><th align="left">≤4B</th><th align="right">FS-O</th><th align="right">FS-R</th><th align="right">HiPhO</th><th align="right">HLE</th><th align="right">Proof</th><th align="right">AIME</th><th align="right">AMO</th><th align="right">SciCode</th></tr>
    <tr><td align="left">Qwen3.5-2B</td><td align="right">6.75</td><td align="right">5.31</td><td align="right">9.48</td><td align="right">4.70</td><td align="right">4.35</td><td align="right">11.67</td><td align="right">0.00</td><td align="right">1.91</td></tr>
    <tr><td align="left">DASD-4B-Thinking</td><td align="right">34.00</td><td align="right">17.60</td><td align="right">22.60</td><td align="right">8.00</td><td align="right">20.80</td><td align="right">82.50</td><td align="right">35.00</td><td align="right">20.60</td></tr>
    <tr><td align="left">gemma-4-E2B-it</td><td align="right">10.00</td><td align="right">13.79</td><td align="right">12.87</td><td align="right">5.08</td><td align="right">4.76</td><td align="right">31.67</td><td align="right">2.00</td><td align="right">21.27</td></tr>
    <tr><td align="left">gemma-4-E4B-it</td><td align="right">15.50</td><td align="right">15.40</td><td align="right">16.64</td><td align="right">4.94</td><td align="right">3.99</td><td align="right">40.00</td><td align="right">6.50</td><td align="right">26.04</td></tr>
    <tr><td align="left">MiniCPM5-2B</td><td align="right">17.00</td><td align="right">12.50</td><td align="right">16.00</td><td align="right">8.60</td><td align="right">22.10</td><td align="right">80.80</td><td align="right">41.50</td><td align="right">26.10</td></tr>
    <tr><td align="left">VibeThinker-3B</td><td align="right">38.00</td><td align="right">17.50</td><td align="right">26.30</td><td align="right">11.10</td><td align="right">36.40</td><td align="right">94.20</td><td align="right"><ins>60.00</ins></td><td align="right">21.50</td></tr>
    <tr><td align="left">Ministral-3-3B-R</td><td align="right">8.00</td><td align="right">10.70</td><td align="right">9.40</td><td align="right">5.50</td><td align="right">4.90</td><td align="right">29.20</td><td align="right">4.50</td><td align="right">7.60</td></tr>
    <tr><td align="left">Spark-X2.5-4B</td><td align="right">37.00</td><td align="right">13.80</td><td align="right">24.80</td><td align="right">15.00</td><td align="right">32.30</td><td align="right">91.70</td><td align="right">43.00</td><td align="right">14.30</td></tr>
    <tr><td align="left">Qwen3.5-4B</td><td align="right">42.00</td><td align="right">18.70</td><td align="right">31.00</td><td align="right">11.60</td><td align="right">20.40</td><td align="right">80.30</td><td align="right">32.00</td><td align="right">11.60</td></tr>
    <tr><td align="left"><strong>Sumeru-4B</strong></td><td align="right">59.00</td><td align="right"><ins>27.40</ins></td><td align="right">34.60</td><td align="right">18.12</td><td align="right"><ins>44.40</ins></td><td align="right"><ins>95.00</ins></td><td align="right"><strong>63.00</strong></td><td align="right">32.51</td></tr>
    <tr><td align="left"><em>Δ vs. Qwen3.5-4B</em></td><td align="right"><em>+17.00</em></td><td align="right"><em>+8.70</em></td><td align="right"><em>+3.60</em></td><td align="right"><em>+6.52</em></td><td align="right"><em>+24.00</em></td><td align="right"><em>+14.70</em></td><td align="right"><em>+31.00</em></td><td align="right"><em>+20.91</em></td></tr>
  </tbody>
</table>

FS-O 与 FS-R 指 FrontierScience 的奥赛与研究赛道。Proof、AIME、AMO 分别指 IMO-ProofBench、AIME 2025、AMO-Bench。

VibeThinker-3B 采用项目主页和 Hugging Face 的数据。arXiv v1 中，该模型在 HLE、Proof、AIME 和 AMO 上的分数依次为 8.70、28.90、91.40 和 28.00。

### 学生与教师对比

在 FrontierScience-Olympiad 上，Sumeru-4B 与物理教师的准确率均为 59%。在 SciCode 上，学生以 32.51 分超过编程教师的 32.20 分。其余六项评测中，学生与各项最优教师的差距均不超过 2.87 分。

<details>
<summary><strong>查看五位教师和 Sumeru-4B 的完整得分</strong></summary>

<table>
  <thead>
    <tr><th align="left">模型</th><th align="right">FS-O</th><th align="right">FS-R</th><th align="right">HiPhO</th><th align="right">HLE</th><th align="right">Proof</th><th align="right">AIME</th><th align="right">AMO</th><th align="right">SciCode</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">自教师</td><td align="right"><ins>57.80</ins></td><td align="right">21.70</td><td align="right">33.96</td><td align="right"><strong>18.47</strong></td><td align="right">41.69</td><td align="right">95.00</td><td align="right">62.50</td><td align="right">25.00</td></tr>
    <tr><td align="left">物理</td><td align="right"><strong>59.00</strong></td><td align="right">25.56</td><td align="right"><strong>36.65</strong></td><td align="right">17.67</td><td align="right"><ins>45.00</ins></td><td align="right"><ins>96.67</ins></td><td align="right">51.00</td><td align="right">24.74</td></tr>
    <tr><td align="left">数学</td><td align="right">56.80</td><td align="right">22.90</td><td align="right"><ins>36.30</ins></td><td align="right">17.56</td><td align="right"><strong>47.27</strong></td><td align="right"><strong>97.50</strong></td><td align="right"><strong>64.00</strong></td><td align="right">28.60</td></tr>
    <tr><td align="left">化学与生物</td><td align="right">55.75</td><td align="right"><strong>28.83</strong></td><td align="right">34.17</td><td align="right">16.00</td><td align="right">33.81</td><td align="right">90.00</td><td align="right">54.00</td><td align="right">24.34</td></tr>
    <tr><td align="left">科学编程</td><td align="right">46.25</td><td align="right">17.92</td><td align="right">29.44</td><td align="right">10.74</td><td align="right">20.00</td><td align="right">77.50</td><td align="right">27.00</td><td align="right"><ins>32.20</ins></td></tr>
    <tr><td align="left"><strong>Sumeru-4B</strong></td><td align="right"><strong>59.00</strong></td><td align="right"><ins>27.40</ins></td><td align="right">34.60</td><td align="right"><ins>18.12</ins></td><td align="right">44.40</td><td align="right">95.00</td><td align="right"><ins>63.00</ins></td><td align="right"><strong>32.51</strong></td></tr>
  </tbody>
</table>

五位教师各自在至少一项评测中取得教师组最高分。其中，自教师在 HLE 上表现最好，化学与生物教师在 FrontierScience-Research 上领先。

</details>

### 通用推理

Sumeru-4B 在六项评测中均位列 10 个小模型之首。相较于 Qwen3.5-4B，得分提升最大的两项是 ZebraLogic（**+17.19**）和 BBEH Mini（**+13.86**）。FR-Hard 指 FinanceReasoning Hard。

<details>
<summary><strong>查看全部十个小模型的得分</strong></summary>

<table>
  <thead>
    <tr><th align="left">模型</th><th align="right">ZebraLogic</th><th align="right">BBEH Mini</th><th align="right">FR-Hard</th><th align="right">MedXpertQA</th><th align="right">MuSR</th><th align="right">LEXam</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">Qwen3.5-2B</td><td align="right">26.56</td><td align="right">4.29</td><td align="right">29.94</td><td align="right">10.50</td><td align="right">37.83</td><td align="right">16.00</td></tr>
    <tr><td align="left">DASD-4B-Thinking</td><td align="right">66.15</td><td align="right">20.43</td><td align="right">65.02</td><td align="right">18.83</td><td align="right">61.17</td><td align="right">44.67</td></tr>
    <tr><td align="left">gemma-4-E2B</td><td align="right">64.58</td><td align="right">17.93</td><td align="right">54.41</td><td align="right">15.75</td><td align="right">60.00</td><td align="right">40.33</td></tr>
    <tr><td align="left">gemma-4-E4B</td><td align="right">70.73</td><td align="right">30.54</td><td align="right">61.76</td><td align="right">19.58</td><td align="right">60.58</td><td align="right">48.50</td></tr>
    <tr><td align="left">MiniCPM5-2B</td><td align="right">77.71</td><td align="right">12.55</td><td align="right">53.99</td><td align="right">17.25</td><td align="right"><ins>64.08</ins></td><td align="right">33.42</td></tr>
    <tr><td align="left">VibeThinker-3B</td><td align="right">77.71</td><td align="right">21.03</td><td align="right">58.51</td><td align="right">17.08</td><td align="right">59.50</td><td align="right">32.42</td></tr>
    <tr><td align="left">Ministral-3-3B-R</td><td align="right">55.83</td><td align="right">13.59</td><td align="right">39.39</td><td align="right">12.17</td><td align="right">59.75</td><td align="right">25.67</td></tr>
    <tr><td align="left">Spark-X2.5-4B</td><td align="right">76.56</td><td align="right">28.75</td><td align="right">53.78</td><td align="right">15.75</td><td align="right">63.83</td><td align="right">33.92</td></tr>
    <tr><td align="left">Qwen3.5-4B</td><td align="right"><ins>79.06</ins></td><td align="right"><ins>34.35</ins></td><td align="right"><ins>78.38</ins></td><td align="right"><ins>30.18</ins></td><td align="right">63.07</td><td align="right"><ins>50.87</ins></td></tr>
    <tr><td align="left"><strong>Sumeru-4B</strong></td><td align="right"><strong>96.25</strong></td><td align="right"><strong>48.21</strong></td><td align="right"><strong>82.23</strong></td><td align="right"><strong>32.11</strong></td><td align="right"><strong>64.54</strong></td><td align="right"><strong>52.30</strong></td></tr>
    <tr><td align="left"><em>Δ vs. Qwen3.5-4B</em></td><td align="right"><em>+17.19</em></td><td align="right"><em>+13.86</em></td><td align="right"><em>+3.85</em></td><td align="right"><em>+1.93</em></td><td align="right"><em>+1.47</em></td><td align="right"><em>+1.43</em></td></tr>
  </tbody>
</table>

</details>

## 快速上手

公开模型 `AI4SGI/Sumeru` 的语言模型部分包含 42.1 亿个参数，完整 BF16 权重占用 **9.32 GB** 磁盘空间。运行时还需要额外的内存或显存。模型采用 Apache 2.0 许可协议。

在 Python 3.11 或更高版本的环境中，先按硬件配置安装 PyTorch，再安装 Transformers。

```bash
python -m pip install "transformers==5.25.1"
```

### 直接回答与深度思考

对话模板默认开启思考模式。简短问答可将 `enable_thinking` 设为 `False`。遇到证明题或较长推导时，记得为思考过程和最终答案共同预留输出空间。

| 推理设置 | 直接回答 | 深度思考 |
| :--- | ---: | ---: |
| `enable_thinking` | `False` | `True` |
| `temperature` | 0.7 | 0.6 |
| `top_p` | 0.80 | 0.95 |
| `top_k` | 20 | 20 |
| `max_new_tokens` | 512 | 32,768 |

### 物理示例 · 非线性弹性绳

以下问题改编自项目主页的物理训练样例。需要更详细的推导时，可以把 `thinking` 设为 `True`。

```python
import torch
from transformers import AutoTokenizer, Qwen3_5ForConditionalGeneration

model_id = "AI4SGI/Sumeru"
device = "cuda" if torch.cuda.is_available() else "cpu"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = Qwen3_5ForConditionalGeneration.from_pretrained(
    model_id, dtype="auto"
).to(device).eval()

thinking = False
prompt = (
    "质量为 M 的电梯悬在一根质量可忽略的弹性绳上。"
    "绳伸长 x 时，张力为 beta*x^2，且 beta > 0。"
    "求电梯在平衡位置附近做微小竖直振动的周期。"
)
inputs = tokenizer.apply_chat_template(
    [{"role": "user", "content": prompt}],
    enable_thinking=thinking, add_generation_prompt=True,
    tokenize=True, return_dict=True, return_tensors="pt",
).to(device)
stop = [tokenizer.eos_token_id, tokenizer.convert_tokens_to_ids("<|endoftext|>")]
with torch.inference_mode():
    tokens = model.generate(
        **inputs, do_sample=True, top_k=20,
        temperature=0.6 if thinking else 0.7, top_p=0.95 if thinking else 0.8,
        max_new_tokens=32768 if thinking else 512,
        pad_token_id=tokenizer.pad_token_id, eos_token_id=stop,
    )
text = tokenizer.decode(tokens[0, inputs["input_ids"].shape[1]:])
if thinking and "</think>" not in text:
    raise RuntimeError("Increase max_new_tokens to finish the derivation.")
answer = text.split("</think>")[-1] if thinking else text
print(answer.split("<|im_end|>")[0].split("<|endoftext|>")[0].strip())
```

**参考解答。** 平衡伸长量 x₀ 满足 βx₀² = Mg。取张力曲线在平衡点处的斜率，得到等效劲度系数 k = 2βx₀，因而微振动周期为 **T = 2π√(M / (2βx₀))**。

## 本地部署

### 使用 vLLM 启动服务

在单独的 Linux 环境中安装 vLLM 后，运行以下命令启动仅供本机访问的文本推理服务。

```bash
vllm serve AI4SGI/Sumeru \
  --host 127.0.0.1 --port 8000 \
  --served-model-name sumeru-4b \
  --language-model-only \
  --max-model-len 65536 \
  --reasoning-parser qwen3
```

模型配置的上下文上限为 **262,144 个词元**。此处将服务上限设为 65,536，以降低显存占用。若为输出预留 32,768 个词元，套用对话模板后的输入最多可占 32,768 个词元。

### 通过 OpenAI 兼容接口调用

使用 `python -m pip install openai` 安装客户端。下面沿用电梯问题，考察质量翻倍后周期如何变化。服务端的推理解析器会把最终答案放在 `message.content` 中。

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="EMPTY")
question = (
    "电梯悬挂在一根弹性绳上，绳伸长 x 时张力为 beta*x^2。"
    "若 beta 保持不变，电梯质量翻倍，平衡位置附近的微振动周期"
    "变为原来的多少倍？请推导。"
)
response = client.chat.completions.create(
    model="sumeru-4b",
    messages=[{"role": "user", "content": question}],
    temperature=0.6, top_p=0.95, max_tokens=32768,
    extra_body={
        "top_k": 20,
        "chat_template_kwargs": {"enable_thinking": True},
    },
)
print(response.choices[0].message.content)
```

**验算。** 平衡伸长量与质量的平方根成正比，因此周期与质量的四次方根成正比。质量翻倍后，周期变为原来的 **⁴√2 ≈ 1.189 倍**。

## 引用论文

```bibtex
@misc{tang2026sumeru,
  title  = {{Sumeru-4B}: Pushing the Frontier of Scientific Reasoning at {4B} Scale},
  author = {Shengji Tang and Haonan He and Yichen Jiang and Weihao Lin and
            Fangchen Yu and Wenlong Zhang and Shufei Zhang and
            Wanli Ouyang and Bo Zhang and Peng Ye},
  year   = {2026},
  eprint = {2612.22238},
  archivePrefix = {arXiv},
  primaryClass = {cs.LG},
  url    = {https://arxiv.org/abs/2612.22238}
}
```
