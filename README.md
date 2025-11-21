# 🎲 Pig Dice Game

A fun and interactive two-player dice game where players take turns rolling a die and competing to be the first to reach 100 points.

## 🎯 Game Description

Pig Dice Game is a classic probability game where two players take turns rolling a single die. Players can roll as many times as they want, accumulating points with each roll. However, if a player rolls a 1, they lose all points accumulated in that turn and their turn ends. The first player to reach 100 points wins the game!

## 📸 Screenshots

### Game Start
![Start Game](https://github.com/gaball1/pig_game/blob/main/imgs/Start%20Game.png)

### During Gameplay
![In Game](https://github.com/gaball1/pig_game/blob/main/imgs/In%20Game.png)

### Winning Moment
![Win Game](https://github.com/gaball1/pig_game/blob/main/imgs/Win%20Game.png)

## 🎮 How to Play

1. **Game Start**: Player 1 starts first
2. **Roll Dice**: Click "🎲 Roll Dice" to roll - points add to your current score
3. **Hold**: Click "📥 Hold" to save your current score and pass the turn
4. **Risk**: If you roll a 1, you lose all current turn points
5. **Win**: First player to reach 100 points wins!

## 🚀 Live Demo
[Play the Game Here](https://gaball1.github.io/pig_game/)

## ✨ Features

- **🎲 Interactive Dice Rolling**: Realistic dice animations
- **👥 Two-Player Mode**: Switch between players automatically
- **📊 Score Tracking**: Current and total scores for both players
- **🏆 Win Detection**: Automatic winner announcement
- **🔄 New Game**: Reset and start fresh anytime
- **🎨 Visual Feedback**: Active player highlighting and win states
- **📱 Responsive Design**: Works on all devices

## 🛠️ Technologies Used

- **HTML5** - Game structure and semantics
- **CSS3** - Modern styling with gradients and animations
- **JavaScript (ES6)** - Game logic and DOM manipulation
- **Font Awesome** - Icons for buttons

## 📁 Project Structure
```
pig_game/
│
├── index.html # Main game interface
├── style.css # Game styles and animations
├── script.js # Game logic and functionality
├── imgs/ # Game screenshots folder
│ ├── Start Game.png
│ ├── In Game.png
│ └── Win Game.png
└── dice images # Dice face images
```

## 🎯 Game Rules

- Players take turns rolling a single six-sided die
- During each turn, players can roll multiple times
- If a player rolls:
  - **2-6**: Points are added to current score
  - **1**: Current turn score is lost and turn ends
- Players can choose to "Hold" to save current points to total score
- First player to reach **100 total points** wins

## 💻 Installation

```bash
# Clone the repository
git clone https://github.com/gaball1/pig_game.git

# Navigate to project directory
cd pig_game

# Open index.html in your browser
```
## 🎮 Controls

🎲 Roll Dice: Roll the die and risk your points

📥 Hold: Bank your current points and end your turn

🔄 New Game: Reset the game with fresh scores

## 🔧 Code Overview
```
// Initialize game state
const init = function () {
  scores = [0, 0];
  currentScore = 0;
  activePlayer = 0;
  playing = true;
};

// Switch between players
const switchPlayer = function () {
  currentScore = 0;
  activePlayer = activePlayer === 0 ? 1 : 0;
};

// Dice rolling logic
btnRoll.addEventListener("click", function () {
  if (playing) {
    const dice = Math.trunc(Math.random() * 6) + 1;
    // Handle dice roll outcome
  }
});
```
## 👨‍💻 Developer
Created by Abdelrahman gaball
