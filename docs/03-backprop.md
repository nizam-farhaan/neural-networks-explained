# 3️⃣ Backprop: How a Team of Neurons Learns

> One neuron can't solve XOR. A **team** can, if we can figure out **how to train the team**. 🧑‍🤝‍🧑

---

## 🧑‍⚖️ The Team of Judges

Put **two judges in the middle** (a **hidden layer**), and one **final judge** at the end:

```mermaid
flowchart LR
    A["Aman comes?"] --> J1["Judge A<br/>at least one coming?"]
    P["Priya comes?"] --> J1
    A --> J2["Judge B<br/>both coming?"]
    P --> J2
    J1 --> F["Final judge<br/>A yes AND B no → GO"]
    J2 --> F
```

Each judge draws **one simple line**. Together, they solve XOR. ✅

**But who trains the middle judges?** We only know whether the **final** answer was right. Nobody tells the hidden judges what they should have said.

---

## 🗣️ Think of a Group Project

Your group got low marks. How does everyone improve?

| Step | Group project | Neural network |
|---|---|---|
| 1 | The group submits its work | **Forward pass**: inputs flow through the layers → a **guess** |
| 2 | The teacher says *"you're off by this much"* | **Loss**: one number for how wrong the guess was |
| 3 | The leader works out **how much each member's part** caused the miss | **Backward pass (backprop)**: each weight's share of the blame, from the output **back** to the start |
| 4 | Everyone fixes **their own part**, in proportion to the blame | **Update**: nudge each weight against its blame |

Repeat thousands of times: **guess, check, adjust.** 🔁

```mermaid
flowchart LR
    F["1. Forward<br/>(guess)"] --> L["2. Loss<br/>(how wrong?)"] --> B["3. Backward<br/>(pass the blame back)"] --> U["4. Update<br/>(adjust weights)"]
    U -->|"repeat"| F
```

---

## ⛰️ Gradient Descent: Rolling Downhill

Picture the loss as a **hilly valley**. Every set of weights is a spot on the hills, and **low = good**.

- The **gradient** of a weight = which way is **uphill**, and how steep it is (its blame)
- **Gradient descent** = take a small step **downhill** for every weight
- The **learning rate** = how big each step is: too small = slow, too big = you overshoot the valley

In [Level 2](../examples/02-backprop/), the loss rolls from **0.343 → 0.001** in 5,000 steps, and the network gets XOR **100%** right.

### 🌊 Why "smooth" neurons?

The perceptron's step rule jumps straight from 0 to 1. Nudge a weight a tiny bit and **usually nothing changes**, so there's no slope to follow.
So we use a **sigmoid**: a **smooth** S-curve between 0 and 1. Now every tiny nudge makes a tiny, measurable change.

<details>
<summary>👀 <b>Peek inside:</b> the chain rule (the maths behind "passing the blame back")</summary>

To find a hidden weight's blame, multiply the effects **along the path** from that weight to the loss:

```text
blame(hidden weight) = (how the loss changes with the output)
                     × (how the output changes with the hidden judge)
                     × (how the hidden judge changes with that weight)
```

Each piece is easy to compute locally. Backprop computes them **from the output backward** and **reuses** each result for the layer before. That's why it gets **every** weight's blame in **one pass**, instead of testing each weight separately.

In Level 2, you **check** this: nudge one weight, measure the change in loss, and compare with backprop's answer. They match to 6 decimal places.

</details>

---

## 🩹 When It Hurts

| Problem | What happens (seen in Level 2) |
|---|---|
| **Too few neurons** | 1 hidden judge = one line again → stuck at **75%** |
| **Unlucky start** | The ball gets stuck in a small dip (a **local minimum**) → loss stuck at **0.169** |
| **Fading blame** | Sigmoid slopes are small. Pass blame back through **many** layers and it fades to nearly nothing: the **vanishing gradient** problem |

That last one becomes a **big** problem when a network reads a **sequence** one step at a time. 👉 Page 4.

---

## 💡 Common Questions

> 💡 **Why not just try random weights until one works?**
> A network with millions of weights has more combinations than you could ever try. The gradient tells you **which direction to go**, so every step is useful.

> 💡 **Do people really write `backward()` by hand?**
> No. Libraries like **PyTorch** record every calculation and compute all the blame with one line: `loss.backward()`. Level 2 shows both.

---

## 📋 Recap

- **Hidden layers** = a team of judges, which together solve what one neuron can't
- **Backprop** = passing the blame from the output **back** to every weight, in one pass
- **Gradient descent** = step every weight downhill. *Guess, check, adjust.*
- Watch out for **vanishing gradients**: blame fades through many steps

🛠️ **Build it:** [🟡 Level 2: Backprop](../examples/02-backprop/)

👉 **Next:** [4️⃣ RNN and LSTM](04-rnn-and-lstm.md): networks with memory
