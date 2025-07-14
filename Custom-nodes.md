# 🎯 ChanceFlow

The `ChanceFlow` node allows you to **execute a connected flow based on probability**.

You define a chance (0–100%), and the node decides at runtime whether to trigger the output.

---

## ✨ Use Case

Useful for:
- Random events (e.g. loot drop)
- Chance-based enemy behavior
- Dynamic storytelling

---

## 🧪 How It Works

- Input: A float or int (0–100) representing the success chance
- Output: Executes the connected flow **only if the random roll succeeds**

---

## 🖼️ Example

<img src="https://github.com/user-attachments/assets/6f942e05-b82c-4b4e-a2bc-bb13dddb84aa" alt="Unity screenshot" width="1000" />



In this example, there's a **20% chance** to run the logic connected to the output.

---

## 🧠 Tips

- Use with a `Random.Range(0, 100)` input for dynamic results  
- Combine with `CooldownGate` or `RandomFlow` for layered randomness

---

Made by **ByFit** 💡
