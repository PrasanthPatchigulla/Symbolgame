
# Java Slot Machine 🎰

A **Java console-based slot machine game** where players can place bets, spin reels, and win payouts based on matching symbols.

## 📜 Features

* Starting balance of **\$100**.
* Place bets and spin the reels with fun symbols 🍊 🍉 🍓 🍄.
* Win payouts based on matching three symbols.
* Adjustable bet amounts with validation for insufficient funds or invalid bets.
* Option to play multiple rounds until balance reaches zero or player quits.

## 🛠️ Technologies Used

* **Java** (JDK 8 or higher)
* `Random` for generating random slot results
* `Scanner` for user input
* Unicode emoji symbols for a fun visual experience

## 🚀 How to Run

1. **Compile the program**

   ```
   javac Main.java
   ```

2. **Run the program**

   ```
   java Main
   ```

3. **Gameplay example**

```
 Welcome To java  Slots 
Symbols: 🍊  🍉  🍓  🍄

Current balance:$ 100
Place your bet amount: 10
Spinning......

🍉 | 🍓 | 🍓

You lost 
Do you want to play again(Y/N): Y

Current balance:$ 90
...
```

## 📌 Payout Rules

| Symbol | Payout Multiplier |
| ------ | ----------------- |
| 🍊     | x3                |
| 🍉     | x2                |
| 🍓     | x2                |
| 🍄     | x4                |

*(Payout = Bet × Multiplier if all 3 symbols match)*

## 📄 License

This project is licensed under the MIT License – feel free to use and modify it.

---
