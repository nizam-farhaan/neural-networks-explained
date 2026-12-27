# 1️⃣ The Problem: "Just Write the Rules!" 😩

> To love the solution, you first have to feel the pain. This page is a short story in **4 acts**.

---

## 🎬 Act 1: Rules Work!

### 📅 Day 1: You build a spam filter

Your college email is full of spam. Easy fix:

```python
def is_spam(email):
    if "lottery" in email:
        return True
    return False
```

It catches *"You won the LOTTERY!"* ✅ You feel like a genius.

**Rules: 1** 🙂

---

## 🎬 Act 2: The Spammers Fight Back

### 📅 Day 2: New tricks

Spammers write **"l0ttery"**, **"FREE money"** and **"claim your prize"**. So you add rules:

```python
    if "lottery" in email or "l0ttery" in email:    return True
    if "free money" in email:                        return True
    if "prize" in email:                             return True     # 🆕
    ...
```

Then the college sends: *"Congratulations, you won the **hackathon prize**!"* → **marked as spam** ❌

**Rules: 1 → 12** 😐

> 😣 **Pain #1: Brittle.** Every new trick needs a new rule, and new rules break good emails.

---

## 🎬 Act 3: The Explosion 💥

### 📅 Day 10: A harder job

Now your boss wants the computer to **read handwritten digits** on exam papers. Write the rule for a "7"?

```text
if there's a horizontal line at the top
  and a diagonal line going down-left
  and NOT a loop (that would be a 9)
  and ... what if it's tilted? what if it has a line through the middle?
```

Nobody can write this. You **recognise** a 7 instantly, but you **can't explain how**.

> 🎨 **Pain #2: Can't explain the "feel".** Many things (handwriting, tone, faces) we know, but can't put into rules.

### 📅 Day 20: The rulebook explodes

Every yes/no question **doubles** the number of cases to handle:

![An endless stack of hand-written rules](../assets/rules-before.svg)

| Yes/no questions | Cases to handle |
|---|---|
| 3 (weather, friends, exam) | **8** |
| 10 | **1,024** |
| A tiny 28×28 black-and-white image (784 pixels) | **2⁷⁸⁴**, more than atoms in the universe 😱 |

> 🍝 **Pain #3: Explosion.** The number of rules grows faster than any team can write them.

---

## 🎬 Act 4: Nobody Wins

### 📅 Day 31: The rules go stale

Spammers changed tricks again. Your 300 rules from last month miss half the spam. **The rules never improve on their own.** Someone has to sit and rewrite them, forever.

| Who | Their headache |
|---|---|
| 👩‍💻 **You** | "I write rules all day and it's never enough." |
| 📧 **Users** | "Real emails go to spam, and spam gets through." |
| 🏢 **The company** | "Every new problem needs a new team of rule-writers." |

> 🧊 **Pain #4: Doesn't learn.** Rules stay frozen while the world changes.

---

## 📋 Recap: The 4 Pains

| # | Pain | In one line | Seen in |
|---|---|---|---|
| 1 | 😣 **Brittle** | New tricks need new rules, and they break old cases | Day 2 |
| 2 | 🎨 **Can't explain the feel** | We recognise things we can't describe in rules | Day 10 |
| 3 | 🍝 **Explosion** | Every question doubles the cases | Day 20 |
| 4 | 🧊 **Doesn't learn** | Rules never improve on their own | Day 31 |

---

## 🤔 So… what if?

> What if, instead of **writing** the rules,
> we **show the computer examples**: *"this is spam, this isn't"*, *"this is a 7"*,
> and let it **work out the rules itself**?

👉 **Next:** [2️⃣ The Perceptron](02-the-perceptron.md): the first machine that learned from examples
