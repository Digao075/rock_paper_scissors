# 🎮 Rock, Paper, Scissors (Python CLI)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

A concise, modular implementation of the classic decision-making game "Rock, Paper, Scissors." This project demonstrates core Python proficiencies including control flow, function separation, and boolean logic.

## 🚀 Key Features

* **Modular Design:** Game logic is decoupled from the win-condition logic (`is_win`), promoting code readability and maintainability.
* **Boolean Logic:** Utilizes compound conditional statements to efficiently determine the winner.
* **Randomization:** leverages the `random` module to simulate an unpredictable computer opponent.
* **CLI Interaction:** Clean command-line interface for user input and game feedback.

## 🛠️ How It Works

The application is split into two primary components:

1.  **`play()`**: Handles user input and the main game loop.
2.  **`is_win(player, opponent)`**: A pure function that returns `True` if the win condition is met based on standard game rules:
    * Rock (`r`) > Scissors (`s`)
    * Scissors (`s`) > Paper (`p`)
    * Paper (`p`) > Rock (`r`)

## 💻 Usage

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/Digao075/rock-paper-scissors.git](https://github.com/Digao075/rock-paper-scissors.git)
    cd rock-paper-scissors
    ```

2.  **Run the script**
    ```bash
    python main.py
    ```

3.  **Follow the prompt**
    * Type `r` for Rock
    * Type `p` for Paper
    * Type `s` for Scissors

## 🧠 Code Highlight: Logic Separation

By abstracting the winning logic into its own function, the code avoids deeply nested `if-else` statements, making it easier to read and test.

