# Abyaz Nabeel Fazl Mahardhika

**Artificial Intelligence student at BINUS University · inference, edge AI, world models, robotics**

## What I'm working on

- **Paper reproductions:** NeurIPS 2026 reproductions of *Learning Rate Matters* (re-tuning LoRA variants) and *ROVER* (reward-free exploration pretraining). Results and agent traces on [Hugging Face](https://huggingface.co/Aozoraa).
- **Edge AI:** int4 quantization for a tiny LLM on an ESP32-S3. I traced an F1 collapse to one outlier column in the embedding matrix and recovered it with int4-aware training.
- **World models:** a Dreamer-style world model for Breakout, built over 21 logged experiments. Build log at [outofgravity.xyz](https://outofgravity.xyz).
- **Robotics:** [Sentinel Scout](https://github.com/Skyoathzero/sentinel-scout), a tethered micro-rover for gas-leak scouting with ROS 2 Nav2, LiDAR SLAM and a tether-aware planner.

I also keep an Obsidian vault to work through how models are built, how data behaves, and what makes systems run.

<a href="#user-content-learning-map">
<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/notebook-bot.svg">
  <img src="assets/notebook-bot-static.svg" alt="A little notebook robot: learning in progress — models, data and math, systems." width="960">
</picture>
</a>

[Learning map](#user-content-learning-map) · [Website](https://outofgravity.xyz) · [Hugging Face](https://huggingface.co/Aozoraa) · [Repositories](https://github.com/Skyoathzero?tab=repositories)

## Learning map

From my Obsidian notes: things I've been working through, revisiting, and connecting.

| Thread | In my notebook |
| :--- | :--- |
| 🧠 **Models** | PyTorch data pipelines · U-Net · attention · vision-language models |
| 📐 **Data & math** | pandas · Bayesian inference · gradients · time-series decomposition |
| ⚙️ **Systems & hardware** | vectorization · inference latency · Arduino timing, interrupts & debounce |

<details>
<summary><strong>🧠 Models — taking the pieces apart</strong></summary>

I've been tracing how data reaches a model: custom PyTorch datasets, preprocessing, batching, and data loaders. My U-Net notes work through downsampling, upsampling, skip connections, and the training loop.

Attention and vision-language models connect another set of pieces: queries, keys, values, masking, image embeddings, and how visual features meet a language model.

</details>

<details>
<summary><strong>📐 Data & math — connecting the ideas</strong></summary>

My notes move between pandas indexing, cleaning, merging and aggregation, and the ideas underneath the data. I've been working through Bayesian belief updates, partial derivatives for neural networks, and separating time series into trend, seasonality, and residuals.

I keep coming back to how a mathematical idea shows up in the code.

</details>

<details>
<summary><strong>⚙️ Systems & hardware — thinking about what runs</strong></summary>

On the software side, my notes compare Python loops and vectorization, then look at the latency and hardware tradeoffs of inference.

On the hardware side, I've been learning about Arduino timing, keeping interrupt routines short, and debouncing switch inputs. Different layers, the same curiosity about what happens underneath.

</details>

<details>
<summary>💬 A message from the notebook robot</summary>

```text
input  → one more question
output → probably another question
```

</details>

[Back to top ↑](#user-content-abyaz-nabeel-fazl-mahardhika)
