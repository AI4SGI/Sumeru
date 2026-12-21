<p align="center">
  <img src="./assets/sumeru-4b.png" width="100%" alt="Sumeru-4B · Pushing the Frontier of Scientific Reasoning at 4B Scale">
</p>

<p align="center">
  Shengji Tang<sup>*</sup>, Haonan He<sup>*</sup>, Yichen Jiang, Weihao Lin, Fangchen Yu,<br>
  Wenlong Zhang, Shufei Zhang, Wanli Ouyang, Bo Zhang, Peng Ye<sup>†</sup><br>
  <strong>AI4SGI Team · Shanghai AI Laboratory</strong><br>
  <sub>* Equal contribution &nbsp;&nbsp; † Project lead</sub>
</p>

<p align="center">
  <a href="https://ai4sgi.github.io/Sumeru/"><img src="./assets/link-project.svg" width="101" alt="Project"></a>
  <a href="https://arxiv.org/abs/2612.22238"><img src="./assets/link-paper.svg" width="85" alt="Paper"></a>
  <a href="https://huggingface.co/AI4SGI/Sumeru"><img src="./assets/link-huggingface.svg" width="140" alt="Hugging Face"></a>
  <a href="https://modelscope.cn/models/AI4SGI/Sumeru"><img src="./assets/link-modelscope.svg" width="132" alt="ModelScope"></a>
  <a href="./README.zh-CN.md"><img src="./assets/link-zh.svg" width="109" alt="简体中文"></a>
</p>

**Sumeru-4B** is a dense model for mathematics, physics, chemistry, biology and scientific coding. Built on Qwen3.5-4B, it raises FrontierScience-Olympiad accuracy from **42% to 59%** and the SciCode score from **11.60 to 32.51**. One checkpoint handles all five disciplines at inference.

## How Sumeru learns

The name recalls a mustard seed that holds Mount Sumeru in the *Vimalakīrti Sūtra*. How much of five teachers’ expertise can a single 4B model retain?

<img src="./assets/framework.svg" width="100%" alt="Proof transfer, specialist training and consolidation with a teacher selected for each prompt.">

1. **Proof SFT.** We fine-tuned Qwen3.5-4B on 10,000 examples of solving problems and assessing proofs. Even after evaluation scores leveled off, the model kept concentrating probability on fewer continuations.
2. **Entropy-regularized on-policy distillation (ER-OPD).** We froze the proof model as a teacher. A fresh copy of Qwen3.5-4B generated its own solutions and learned from the teacher’s feedback. An entropy bonus kept alternative solution paths open for reinforcement learning.
3. **Domain RL.** One physics run produced two specialists. An early checkpoint gave concise physics solutions and a later one excelled at mathematics. Two more runs used rubrics for chemistry and biology and unit tests for scientific code.
4. **Multi-teacher on-policy distillation (MOPD).** We matched questions to specialists by measured success. A frozen copy of the ER-OPD student supervised proofs. Each student response received token-level feedback from one teacher.

**Why match by question?** In a comparison of four candidate teachers, 77 physics problems stood out. Only the chemistry and biology teacher solved each of those problems at least eight times in 16 attempts.

## Results

Sumeru-4B outperformed all nine compact baselines and Qwen3.5-9B on **all eight scientific benchmarks**. Its **63.00** on AMO-Bench ranked first among all 17 models.

<img src="./assets/benchmark-overview.png" width="100%" alt="Sumeru-4B and seven compact baselines on eight scientific benchmarks. Full scores for all 17 models follow.">

Each score averages four responses per question (`avg@4`) without tools or retrieval. **Bold** and <ins>underlined</ins> values mark the two highest distinct scores in each column. Δ is the gain over Qwen3.5-4B.

<table>
  <thead>
    <tr><th align="left">Model</th><th colspan="4">Science &amp; physics</th><th colspan="3">Mathematics</th><th>Coding</th></tr>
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

FS-O and FS-R refer to FrontierScience-Olympiad and FrontierScience-Research. Proof, AIME and AMO denote IMO-ProofBench, AIME 2025 and AMO-Bench.

The VibeThinker-3B row follows the project page and Hugging Face. For HLE, Proof, AIME and AMO, arXiv v1 reported 8.70, 28.90, 91.40 and 28.00, respectively.

### Student and teachers

Sumeru-4B matched its physics teacher on FrontierScience-Olympiad (59%) and edged out the coding teacher on SciCode (32.51 vs. 32.20). For the other six tasks, the gap to the best teacher was at most 2.87 points.

<details>
<summary><strong>Scores for all five teachers and Sumeru-4B</strong></summary>

<table>
  <thead>
    <tr><th align="left">Model</th><th align="right">FS-O</th><th align="right">FS-R</th><th align="right">HiPhO</th><th align="right">HLE</th><th align="right">Proof</th><th align="right">AIME</th><th align="right">AMO</th><th align="right">SciCode</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">Self-teacher</td><td align="right"><ins>57.80</ins></td><td align="right">21.70</td><td align="right">33.96</td><td align="right"><strong>18.47</strong></td><td align="right">41.69</td><td align="right">95.00</td><td align="right">62.50</td><td align="right">25.00</td></tr>
    <tr><td align="left">Physics</td><td align="right"><strong>59.00</strong></td><td align="right">25.56</td><td align="right"><strong>36.65</strong></td><td align="right">17.67</td><td align="right"><ins>45.00</ins></td><td align="right"><ins>96.67</ins></td><td align="right">51.00</td><td align="right">24.74</td></tr>
    <tr><td align="left">Math</td><td align="right">56.80</td><td align="right">22.90</td><td align="right"><ins>36.30</ins></td><td align="right">17.56</td><td align="right"><strong>47.27</strong></td><td align="right"><strong>97.50</strong></td><td align="right"><strong>64.00</strong></td><td align="right">28.60</td></tr>
    <tr><td align="left">Chemistry &amp; Biology</td><td align="right">55.75</td><td align="right"><strong>28.83</strong></td><td align="right">34.17</td><td align="right">16.00</td><td align="right">33.81</td><td align="right">90.00</td><td align="right">54.00</td><td align="right">24.34</td></tr>
    <tr><td align="left">Scientific coding</td><td align="right">46.25</td><td align="right">17.92</td><td align="right">29.44</td><td align="right">10.74</td><td align="right">20.00</td><td align="right">77.50</td><td align="right">27.00</td><td align="right"><ins>32.20</ins></td></tr>
    <tr><td align="left"><strong>Sumeru-4B</strong></td><td align="right"><strong>59.00</strong></td><td align="right"><ins>27.40</ins></td><td align="right">34.60</td><td align="right"><ins>18.12</ins></td><td align="right">44.40</td><td align="right">95.00</td><td align="right"><ins>63.00</ins></td><td align="right"><strong>32.51</strong></td></tr>
  </tbody>
</table>

Each teacher led the group on at least one task. The self-teacher was strongest on HLE, while the chemistry and biology teacher led on FrontierScience-Research.

</details>

### Broader reasoning

Sumeru-4B led the ten compact models on all six tasks. Relative to Qwen3.5-4B, its largest gains were on ZebraLogic (**+17.19**) and BBEH Mini (**+13.86**). FR-Hard denotes FinanceReasoning Hard.

<details>
<summary><strong>Scores for all ten compact models</strong></summary>

<table>
  <thead>
    <tr><th align="left">Model</th><th align="right">ZebraLogic</th><th align="right">BBEH Mini</th><th align="right">FR-Hard</th><th align="right">MedXpertQA</th><th align="right">MuSR</th><th align="right">LEXam</th></tr>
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

## Quickstart

The public checkpoint `AI4SGI/Sumeru` includes a 4.21B-parameter language model. Its BF16 weights occupy **9.32 GB** on disk. Allow additional memory for inference. The model is available under Apache 2.0.

Install PyTorch for your hardware in a Python 3.11+ environment, then install Transformers.

```bash
python -m pip install "transformers==5.25.1"
```

### Direct answers and extended reasoning

The chat template enables thinking by default. For short answers, set `enable_thinking=False`. For proofs and longer derivations, allow enough tokens for both reasoning and the answer.

| Setting | Direct answer | Extended reasoning |
| :--- | ---: | ---: |
| `enable_thinking` | `False` | `True` |
| `temperature` | 0.7 | 0.6 |
| `top_p` | 0.80 | 0.95 |
| `top_k` | 20 | 20 |
| `max_new_tokens` | 512 | 32,768 |

### Worked example · A nonlinear spring

Try the elevator problem from the project’s physics training examples. Set `thinking=True` to ask for a longer derivation.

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
    "An elevator of mass M hangs from a massless rope. Tension is beta*x^2 "
    "for extension x, with beta > 0. Find the period of small vertical "
    "oscillations about equilibrium."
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

**Reference solution.** At equilibrium, βx₀² = Mg. For a small displacement, the slope of the tension curve gives the effective spring constant k = 2βx₀. The period is **T = 2π√(M / (2βx₀))**.

## Local deployment

### Serve with vLLM

In a separate Linux environment with vLLM installed, start a text-only server on the loopback interface.

```bash
vllm serve AI4SGI/Sumeru \
  --host 127.0.0.1 --port 8000 \
  --served-model-name sumeru-4b \
  --language-model-only \
  --max-model-len 65536 \
  --reasoning-parser qwen3
```

The checkpoint supports up to **262,144 tokens** of context. This server uses 65,536 to limit memory use. A 32,768-token output budget leaves 32,768 tokens for the formatted input.

### OpenAI-compatible client

Install the client with `python -m pip install openai`. This follow-up checks how the period changes when the elevator mass doubles. The reasoning parser returns the final answer in `message.content`.

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="EMPTY")
question = (
    "An elevator hangs from a rope with tension beta*x^2 for extension x. "
    "By what factor does the small-oscillation period change if the mass "
    "doubles and beta stays fixed? Derive the scaling."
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

**Check.** The equilibrium extension scales as √M, so the period scales as the fourth root of M. Doubling the mass multiplies the period by **⁴√2 ≈ 1.189**.

## Citation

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
