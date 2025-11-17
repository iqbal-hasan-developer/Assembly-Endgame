Assembly: Endgame

A word-guessing React game built with Vite

Assembly: Endgame is an interactive word-guessing game where players must uncover a hidden word within 8 attempts to protect the programming world from the rise of Assembly. Each incorrect guess eliminates a programming language with a unique farewell message, raising the stakes as the game progresses. Win the game and enjoy a celebratory confetti animation!

🚀 Features

Word-guessing gameplay with 8 attempts

Dynamic programming language chips that “die” on wrong guesses

Farewell messages for each eliminated language

Confetti animation when the player wins

Clear win/lose states with final word reveal

Restart button for a smooth new-game experience

Clean component logic using React hooks + conditional rendering

🛠️ Tech Stack

React (with Vite)

clsx for conditional class handling

React Confetti for win effects

Custom utilities for random word selection and farewell messages

📚 What I Learned

Building this project helped deepen my understanding of:

Managing state with useState

Handling side effects with useEffect

Conditional rendering

Using clsx for dynamic classnames

Improving component structure and game logic flow

▶️ Getting Started
Installation
npm install

Development Server
npm run dev


Open your browser at the URL shown in your terminal.

📂 Project Structure
src/
 ├── App.jsx
 ├── languages.js
 ├── utils.js
 ├── words.js
 ├── styles/
 └── components/

🎮 How to Play

Guess letters to reveal the hidden word.

Each wrong guess eliminates one programming language.

Win with correct guesses or lose when all languages are gone.

Click New Game to restart.

📸 Preview

![alt text](image.png)

📄 License

This project is for learning purposes as part of the Scrimba React course.