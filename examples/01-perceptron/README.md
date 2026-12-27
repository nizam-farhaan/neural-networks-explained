# 🟢 Level 1: The Perceptron

> **Goal:** Build one artificial neuron **from scratch** and watch it learn *"Should Rahul go to the cricket match?"* 🏏 from 8 examples.

**🆕 New idea in this level:** **weights + bias + the learning rule** (guess, check, adjust)

| | Open in Colab | Use it for |
|---|---|---|
| 👩‍🎓 **Student** | [01_perceptron_student.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/01-perceptron/01_perceptron_student.ipynb) | Class: the full lesson, plus an assignment with TODOs |
| 🧑‍🏫 **Solution** | [01_perceptron_solution.ipynb](https://colab.research.google.com/github/nizam-farhaan/neural-networks-explained/blob/main/examples/01-perceptron/01_perceptron_solution.ipynb) | Teaching: an instructor checklist, notes and answers |

**In Colab:** Runtime → Run all. Only NumPy. Runs in under 5 seconds.

## 🎯 What happens inside

| Step | What you'll see |
|---|---|
| Story | Writing if/else rules for Rahul's decision explodes (8 cases for 3 questions) |
| First demo | The dot product (`@`) explained with **exam marks × weightage** |
| Build | 8 past Sundays → a neuron that starts at 0 → learns → **100% by round 4** |
| Read it | Learned weights: weather **+0.1**, friends **+0.1**, exam **−0.3** (it discovered "exam beats everything") |
| When it hurts | **XOR** (go only if exactly one of Aman/Priya comes): stuck at **50%**. One neuron = one straight line. |

## 💡 Aha Moment
> Nobody told the neuron Rahul's rule. It **learned it from examples**, and you can **read** what it learned from its weights.
>
> 👉 *Guess, check, adjust.*

👉 **Next:** [🟡 Level 2: Backprop](../02-backprop/): fix XOR with a team of neurons
