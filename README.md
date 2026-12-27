# 🧠 Neural Networks, Simply: Perceptron → Backprop → RNN/LSTM

> Understand **why neural networks exist**, **how they learn**, and **how they remember**, by building three tiny ones yourself.

---

## 🤔 What is a neural network? (in one breath)

A **neural network** is a stack of tiny decision-makers (**neurons**). Each one weighs its inputs and passes on a result.
Instead of **writing rules**, you show it **examples**, and it **learns** the rules by adjusting its weights.

Think of it as **a team of judges** ⚖️ that gets better with every mistake.

```mermaid
flowchart LR
    E["📚 Examples"] --> N["🧠 Neural network<br/>(weights)"]
    N --> G["Guess"]
    G --> C{"Right?"}
    C -->|"no: adjust weights"| N
    C -->|"yes"| D["✅ Learned"]
```

---

## 🗺️ Learning Path

```mermaid
flowchart LR
    W["1️⃣ WHY<br/>Rules explode"] --> P["2️⃣ ONE NEURON<br/>Perceptron"] --> B["3️⃣ LEARNING<br/>Backprop"] --> M["4️⃣ MEMORY<br/>RNN / LSTM"]
```

| Step | Read this | Then build this (Colab, nothing to install) | You will understand |
|---|---|---|---|
| 1 | [The Problem](docs/01-the-problem.md) | — | Why writing rules by hand breaks 😩 |
| 2 | [The Perceptron](docs/02-the-perceptron.md) | [🟢 Level 1](examples/01-perceptron/) | One neuron: weigh, add, decide |
| 3 | [Backprop](docs/03-backprop.md) | [🟡 Level 2](examples/02-backprop/) | How a team of neurons learns |
| 4 | [RNN and LSTM](docs/04-rnn-and-lstm.md) | [🔴 Level 3](examples/03-rnn-lstm/) | How networks remember |

---

## 🔨 What You Will Build

| Level | Build | New idea you learn | The "wow" moment |
|---|---|---|---|
| 🟢 [**1. Perceptron**](examples/01-perceptron/) | One neuron from scratch that learns *"Should Rahul go to the cricket match?"* 🏏 | Weights, bias, the learning rule | It finds the rule by itself… then **fails at XOR** 😱 |
| 🟡 [**2. Backprop**](examples/02-backprop/) | A 2-layer network from scratch that solves XOR | Hidden layers + passing the blame back | Loss **0.343 → 0.001**, then the same thing in PyTorch |
| 🔴 [**3. RNN/LSTM**](examples/03-rnn-lstm/) | An LSTM that **invents new Indian names** | Memory over sequences | *"larhan", "laanya", "smanyaan"* (from our run): names it never saw 🤯 |

---

## ⚡ Quick Start

Each level is a **Google Colab** notebook: click, then **Runtime → Run all**. No setup, no API key, no GPU.

| Level | Student version (for class) | Solution version (for teachers) |
|---|---|---|
| 🟢 Perceptron | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/01-perceptron/01_perceptron_student.ipynb) | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/01-perceptron/01_perceptron_solution.ipynb) |
| 🟡 Backprop | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/02-backprop/02_backprop_student.ipynb) | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/02-backprop/02_backprop_solution.ipynb) |
| 🔴 RNN/LSTM | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/03-rnn-lstm/03_rnn_lstm_student.ipynb) | [Open in Colab](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/03-rnn-lstm/03_rnn_lstm_solution.ipynb) |

> 👩‍🏫 **Teaching this live?** Follow [DEMO.md](DEMO.md): a 60-minute plan with what to show and say.

---

## 💡 The One Idea to Remember

> **Guess, check, adjust.**

Every neural network, from one neuron to ChatGPT, learns the same way: make a guess, measure how wrong it was, nudge the weights, and repeat.

---

## 📁 Repo Structure

```
neural-networks-explained/
├── README.md                ← You are here
├── DEMO.md                  ← 60-minute class plan
├── docs/
│   ├── 01-the-problem.md    ← Why rules break
│   ├── 02-the-perceptron.md ← One neuron
│   ├── 03-backprop.md       ← How networks learn
│   └── 04-rnn-and-lstm.md   ← How networks remember
├── examples/                ← Colab notebooks (student + solution for each level)
│   ├── 01-perceptron/       ← 🟢
│   ├── 02-backprop/         ← 🟡
│   └── 03-rnn-lstm/         ← 🔴
└── assets/                  ← Images
```

---

## 📜 License

MIT: free to use for learning and teaching.
