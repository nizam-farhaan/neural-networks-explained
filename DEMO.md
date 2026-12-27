# 👩‍🏫 Live Demo Script: 60 Minutes

> Your plan for teaching this repo **by screen-sharing**. Use the **solution** notebooks to teach, and share the **student** notebooks with the class.

---

## 🧳 Before Class (10 minutes)

| # | Do this | Why |
|---|---|---|
| 1 | Push the repo to GitHub, then open all 3 **solution** notebooks from the [README](README.md) Colab links | Colab opens notebooks straight from GitHub |
| 2 | In each one: **Runtime → Run all** once | Warms up Colab. Level 3 takes ~30 s the first time. |
| 3 | Check the 🧑‍🏫 **Instructor checklist** at the top of each notebook against your output | You'll know the expected numbers before students ask |
| 4 | Post the 3 **student** links in your class chat | Students follow along and do the assignments |
| 5 | Zoom your browser to **125%** | Students can read the code |

> 💡 Every notebook is **fully runnable with no API key and no GPU**. If Colab is slow, the pictures are already embedded, so you can teach from them without running anything.

---

## 🎬 The Class Plan

### Part 1: The problem (~7 min): docs

| Time | Show | Say (key line) |
|---|---|---|
| 0–4 | [01 · The Problem](docs/01-the-problem.md) | *"Who here has written if/else rules that kept growing?"* 🙋 Walk through the spam story → the "write a rule for 7" moment. |
| 4–7 | [02 · The Perceptron](docs/02-the-perceptron.md): the reveal image | *"What if the computer wrote its own rules from examples?"* |

### Part 2: 🟢 Level 1, Perceptron (~15 min)

| Step | Show in the notebook | Say | Expect |
|---|---|---|---|
| 1 | Story + rulebook picture | *"Write Rahul's rule. Go!"* (let them try for 30 s) | Students struggle with 8 combinations |
| 2 | Judge picture | *"Evidence times importance, added up, then decide."* | — |
| 3 | Dot product cell | *"You already know this: final grade = marks × weightage."* | **79.0** |
| 4 | Steps 1–4 | *"It starts knowing nothing. Watch it learn."* | 62.5% → **100% by round 4** |
| 5 | Step 5 weights | ✨ *"It discovered the exam matters most, by itself."* | exam **−0.3** |
| 6 | XOR | *"Now Aman and Priya…"* | Stuck at **50%** 😱 (cliffhanger) |

### Part 3: 🟡 Level 2, Backprop (~15 min)

| Step | Show | Say | Expect |
|---|---|---|---|
| 1 | Team of judges picture | *"One judge can't. A team can. But who trains the hidden judges?"* | — |
| 2 | Group project picture | *"Backprop = the teacher's feedback flowing back through the group."* | — |
| 3 | Sigmoid demo | *"Smooth decisions make blame measurable."* | 0.50 at total 0 |
| 4 | Gradient check | ✨ *"Two completely different methods, same answer."* | **−0.042592** twice |
| 5 | Train + loss picture | *"The ball rolling downhill."* | 0.343 → **0.001** |
| 6 | PyTorch cell | *"All of that is just `loss.backward()` in real life."* | loss < 0.01 |
| 7 | When it hurts | *"The third card, fading blame, is why Level 3 exists."* | 75% / stuck |

### Part 4: 🔴 Level 3, RNN and LSTM (~18 min)

| Step | Show | Say | Expect |
|---|---|---|---|
| 1 | Keyboard story | *"What does the keyboard know after 'pri'?"* | Memory! |
| 2 | Notebook + gates pictures | *"RNN = a notebook. LSTM = a notebook with an eraser, a highlighter and a bookmark."* | — |
| 3 | ⭐ Memory reach | ✨ *"Same axis. The RNN's bar is invisible."* | RNN **≈ 0.006%** vs LSTM **≈ 15%** |
| 4 | Train | *"Same loop as Level 2: guess, check, adjust."* | 3.2 → **~1.1** |
| 5 | Generate | Ask students for **their initials**, then use `generate("<letter>")` live 🎉 | New names |
| 6 | Try `TEMPERATURE = 0.3` and `2.0` | *"Same knob as ChatGPT's 'creativity'."* | Copies vs gibberish |

### Part 5: Wrap up (~5 min)

- The mantra: ***"Guess, check, adjust."***
- What's next: **Transformers and attention**
- Homework: the **Assignment** at the end of each student notebook (each has a "Check your work" cell)

---

## 🛟 Backup Plan

| If… | Then… |
|---|---|
| Colab is slow or down | The pictures are already embedded in the notebooks. Teach from them, and run later. |
| Level 3 names look different from the README | Expected: generated names depend on the PyTorch version. Say *"randomness!"* and compare with neighbours. |
| A student's numbers differ in Levels 1–2 | They changed a value. **Runtime → Restart and run all.** |
| Running out of time | Skip the PyTorch cell in Level 2 and the Try-it sections. The story still holds. |
