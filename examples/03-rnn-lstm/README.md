# 🔴 Level 3: RNN and LSTM

> **Goal:** See why sequences need **memory**, **measure** why a plain RNN forgets, and train an **LSTM that invents new Indian names**.

**🆕 New idea in this level:** **memory over sequences** (hidden state + LSTM gates)

| | Open in Colab | Use it for |
|---|---|---|
| 👩‍🎓 **Student** | [03_rnn_lstm_student.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/03-rnn-lstm/03_rnn_lstm_student.ipynb) | Class: the full lesson, plus an assignment with TODOs |
| 🧑‍🏫 **Solution** | [03_rnn_lstm_solution.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/03-rnn-lstm/03_rnn_lstm_solution.ipynb) | Teaching: an instructor checklist, notes and answers |

**In Colab:** Runtime → Run all. Only PyTorch (preinstalled). Runs in under 30 seconds on CPU.

## 🎯 What happens inside

| Step | What you'll see |
|---|---|
| Story | Your phone's keyboard: after "pri" it suggests "priya", but after "i" it has no idea |
| First demo | An RNN's **notebook** (hidden state) changing with every letter |
| ⭐ Measure memory | 20 letters back: plain RNN **≈ 0.006%** vs LSTM **≈ 15%** influence |
| Build | 88 Indian names → letters to IDs → Embed + LSTM + Linear |
| Train | Loss **≈ 3.2 → 1.1** in 8 epochs (a few seconds) |
| Generate | It invents names it never saw (in our run, **14 of 15 were new**), with a **temperature** knob |
| When it hurts | Reads one letter at a time (slow) · still forgets over long text → **Transformers** are next |

## 💡 Aha Moment
> The LSTM learned the **patterns** of Indian names, not just the list. Its gates (**eraser, highlighter, bookmark**) keep memory alive where a plain RNN forgets.
>
> 👉 *Guess, check, adjust*, one letter at a time.

🎓 **Done!** Back to the [main page](../../README.md).
