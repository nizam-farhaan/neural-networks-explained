# 4️⃣ RNN and LSTM: Networks With Memory

> So far, every input was **one snapshot**. But text, music and stock prices come **in order**. Now the network needs **memory**. 📖

---

## ⌨️ Why Memory?

You type **"pri"** and your phone suggests **"priya"**. You type just **"i"** and it has no idea.
The next letter depends on **what came before**. A normal network sees one input and **forgets it immediately**.

| Problem | Example |
|---|---|
| **Order matters** | "dog bites man" ≠ "man bites dog" (same words!) |
| **Length varies** | Names have 2 letters or 10. Sentences have 3 words or 300. |
| **Needs memory** | The next letter depends on all the earlier ones |

---

## 📒 RNN: Reading With a Notebook

A **Recurrent Neural Network (RNN)** reads **one step at a time** and keeps a small **notebook** (the **hidden state**).
After each letter, it **rewrites the notebook** from the new letter + the old notes, then predicts the next letter.

```mermaid
flowchart LR
    P["read p"] -->|"notebook"| R["read r"] -->|"notebook"| I["read i"] -->|"notebook"| Y["predict: y"]
```

The **same small network** is used at every step. Only the notebook changes.

### 😱 The problem: the notebook forgets

The notebook is **rewritten at every step**. To learn that letter 1 mattered for letter 20, the blame must travel back through **20 rewrites**: Level 2's **vanishing gradient**, again.

In [Level 3](../examples/03-rnn-lstm/), we **measure** it. How much influence does the **first** letter still have, **20 letters later**?

| Letters back | Plain RNN | LSTM |
|---|---|---|
| 2 | 36% | 87% |
| 10 | 0.9% | 20% |
| 20 | **0.006%** | **15%** |

*(Average of 5 random starts; exact digits can vary slightly by PyTorch version.)*

---

## 🖍️ LSTM: A Notebook With Tools

**LSTM (Long Short-Term Memory)**, invented in 1997, gives the notebook a **long-term page** (the **cell state**) and **3 gates** that decide what changes:

| Gate | 🧰 Tool | Job | Example |
|---|---|---|---|
| **Forget gate** | ✏️ Eraser | What old notes to **rub out** | "The last name ended, so forget it" |
| **Input gate** | 🖍️ Highlighter | What new info is worth **writing down** | "This name started with 'pr'" |
| **Output gate** | 🔖 Bookmark | What part of the notes to **use right now** | "Use 'pr…' to guess the next letter" |

**Notes on the long-term page stay untouched unless a gate says so.** So information, and the blame, survive many more steps.

<details>
<summary>👀 <b>Peek inside:</b> what a gate really is</summary>

Each gate is a tiny **sigmoid layer** (from Level 2) that outputs numbers between **0 and 1**:

- **0** = "block completely" · **1** = "let everything through"
- The long-term page is updated like this: `new_page = forget × old_page + input × new_notes`

Because the page is updated by **adding**, not completely rewritten, the blame can flow backward through it without fading as fast.

</details>

---

## 🌍 Where You've Seen Them

LSTMs powered phone keyboards, Google Translate and speech recognition for years.
Then **Transformers** (the "T" in GPT) arrived: instead of reading one word at a time, they **look at every word at once** (attention). They're faster and remember further back. But the idea of **gates** deciding what to keep still lives on.

---

## 🩹 When It Hurts

| Limit | Why |
|---|---|
| **Slow** | Must read one step at a time, so it can't process the whole text in parallel |
| **Still forgets** | Much better than an RNN, but memory fades over hundreds of words |
| **Small data** | Train too long and it **memorizes** (in Level 3, 30 epochs → only 2 of 15 names are new) |

---

## 💡 Common Questions

> 💡 **What does "temperature" do when generating?**
> It controls boldness. **Low** = safe choices (copies real names). **High** = wild choices (gibberish). The same knob exists in ChatGPT!

> 💡 **Are RNNs still used?**
> Less for text (Transformers won), but they're still used for small devices, some time-series and audio tasks. The concepts are a must for interviews.

---

## 📋 Recap

- Sequences need **memory**: an **RNN** carries a **notebook** (hidden state) from step to step
- Plain RNNs **forget** (vanishing gradients): **0.006%** influence after 20 steps
- **LSTM** = a long-term page + **forget, input, output** gates: **15%** after 20 steps
- Next stop: **Transformers and attention**

🛠️ **Build it:** [🔴 Level 3: RNN and LSTM](../examples/03-rnn-lstm/): an AI that invents names

🎓 **You've gone from one neuron to networks with memory. Guess, check, adjust!**
