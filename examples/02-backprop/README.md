# 🟡 Level 2: Backpropagation

> **Goal:** Build a tiny 2-layer network **from scratch** that solves XOR, the problem Level 1 failed. Then do the same in PyTorch.

**🆕 New idea in this level:** **hidden layers + backprop** (passing the blame back)

| | Open in Colab | Use it for |
|---|---|---|
| 👩‍🎓 **Student** | [02_backprop_student.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/02-backprop/02_backprop_student.ipynb) | Class: the full lesson, plus an assignment with TODOs |
| 🧑‍🏫 **Solution** | [02_backprop_solution.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/02-backprop/02_backprop_solution.ipynb) | Teaching: an instructor checklist, notes and answers |

**In Colab:** Runtime → Run all. NumPy + PyTorch (both preinstalled). Runs in under 15 seconds.

## 🎯 What happens inside

| Step | What you'll see |
|---|---|
| Story | A **team of judges** solves XOR, but who trains the hidden judges? |
| First demo | **Sigmoid**: a smooth yes/no, so blame becomes measurable |
| Build | Forward pass → loss → ⭐ **backward pass** → update, all in NumPy |
| Check | **Gradient check:** backprop and "nudge and measure" agree to 6 decimals |
| Train | Loss **0.343 → 0.001**, accuracy **50% → 100%** |
| PyTorch | The same thing, where `loss.backward()` does the blame for you |
| When it hurts | 1 hidden neuron → **75%** · unlucky start → stuck · **vanishing gradients** (leads to Level 3) |

## 💡 Aha Moment
> Backprop finds **every** weight's share of the blame in **one backward pass**. That's what makes deep learning possible.
>
> 👉 *Guess, check, adjust*, now for a whole team.

👉 **Next:** [🔴 Level 3: RNN and LSTM](../03-rnn-lstm/): networks with memory
