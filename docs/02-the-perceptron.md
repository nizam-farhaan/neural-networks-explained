# 2️⃣ The Perceptron: One Neuron That Learns

> Page 1 was the **pain**. This page is the first **relief**: a machine that writes its own rules. 😌

---

## 🧠 In One Sentence

> A **perceptron** is one artificial neuron: it **multiplies each input by a weight, adds them up with a bias, and says YES if the total is above 0**.

It was invented in **1958** by Frank Rosenblatt, loosely inspired by brain cells, which "fire" when they get enough signal.

---

## ⚖️ Think of a Judge

Rahul decides whether to go to the colony cricket match 🏏 based on 3 questions:

| Part | Meaning | Rahul's example |
|---|---|---|
| **Inputs** | The evidence (1 = yes, 0 = no) | weather good? friends going? exam tomorrow? |
| **Weights** | How important each one is. Negative = "against going". | weather **+1**, friends **+1**, exam **−2** |
| **Bias** | The starting lean, before any evidence | **−0.5** (a bit lazy by default) |
| **Step rule** | Total above 0 → YES | 1 + 1 + 0 − 0.5 = **1.5 → GO** |

```mermaid
flowchart LR
    I1["weather = 1"] -->|"× +1"| S(("Σ + bias"))
    I2["friends = 1"] -->|"× +1"| S
    I3["exam = 0"] -->|"× −2"| S
    S --> D{"> 0 ?"}
    D -->|"yes"| GO["🏏 GO"]
    D -->|"no"| H["🏠 home"]
```

---

## 🔁 The Big Change: It LEARNS the Weights

Nobody picks the weights. The perceptron starts at **0** and learns from examples, one at a time:

```text
guess  =  decide(example)
error  =  truth − guess              (+1, 0 or −1)
weight += learning_rate × error × input
```

**Guess, check, adjust.** In [Level 1](../examples/01-perceptron/) it learns Rahul's habit from **8 past Sundays** in **4 rounds**, and discovers by itself that **exam = −0.3**, the strongest weight: an exam beats everything. 🤯

### The reveal

![Before: endless hand-written rules. After: one neuron that learns its weights from examples](../assets/rules-before-after.svg)

> 📜 rules = **if/else written by hand** · ⚖️ weights = **rules the neuron learned itself** · 📚 examples = **past Sundays**

---

## ✅ The 4 Pains, Fixed (mostly)

| # | Pain (page 1) | How a learning neuron fixes it |
|---|---|---|
| 1 | 😣 **Brittle** | New tricks? Add new **examples** and retrain. No new rules. |
| 2 | 🎨 **Can't explain the feel** | Weights capture "how much each thing matters", even when we can't say it |
| 3 | 🍝 **Explosion** | One formula with **3 weights** handles all 8 cases. No 8 rules needed. |
| 4 | 🧊 **Doesn't learn** | It **learns**: that's the whole point |

---

## 😱 But… One Neuron Has a Limit

New rule: Rahul goes **only if exactly ONE** of his friends Aman and Priya comes (they argue when they're together). This is called **XOR**.

| Aman | Priya | Rahul |
|---|---|---|
| no | no | home |
| no | **yes** | **GO** |
| **yes** | no | **GO** |
| yes | yes | home |

One neuron can only draw **one straight line** between GO and home. XOR's GO cases sit **diagonally**, so no single line works. The perceptron gets stuck at **50%**.

This limit (shown in 1969) stalled neural network research for years. The fix: **more neurons, in layers**, and a way to train them all. 👉 **Backprop**.

---

## 💡 Common Questions

> 💡 **Is a perceptron like a real brain cell?**
> Only loosely. Both "fire" when the input signal is strong enough. Real neurons are far more complex. Think "inspired by", not "a copy of".

> 💡 **Why compare with a "lazy" baseline?**
> In Level 1, a neuron that knows nothing (always says "home") already scores **62.5%**, because Rahul stayed home on 5 of 8 Sundays. A model has to beat that to be useful.

---

## 📋 Recap

- **Perceptron** = inputs × weights + bias → step → yes/no
- It **learns** its weights: guess, check, adjust
- It solved Rahul's habit (**62.5% → 100%**), but **can't** solve XOR (one straight line only)

🛠️ **Build it:** [🟢 Level 1: Perceptron](../examples/01-perceptron/)

👉 **Next:** [3️⃣ Backprop](03-backprop.md): teaching a whole team of neurons
