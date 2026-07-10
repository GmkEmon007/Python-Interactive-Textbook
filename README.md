# 🐍 AIBD Advanced Python — Interactive 32-Class Textbook

An interactive, animated, client-side WebAssembly-powered textbook designed to make learning Python fun, engaging, and highly visual for students. The layout is optimized with modern aesthetics and signature styling palettes inspired by W3Schools.

---

## 🌟 Key Features

### 1. Interactive Sidebar & Navigation
* **Hierarchical Indexing**: Grouped by Module and Class sections with GSAP-powered smooth accordion heights.
* **Local Search Engine**: Live keyword filtering inside the search bar immediately filters matching classes.
* **Progress Tracking**: Tracks reading progress via checkboxes synced directly to `localStorage`, rendering a dynamic completion percentage bar in the sidebar.

### 2. Client-Side Python Sandbox
* **Pyodide WebAssembly Integration**: Run any code block directly in the web browser without installing Python locally.
* **Interactive Code Editor**: Click **✏️ Edit Code** to toggle any code snippet into an editable editor area, write your own modifications, and execute.
* **Interactive Run consoles**: Dynamic standard output terminal windows that slide open using GSAP timelines.

### 3. Gamified Mascot Companion (Pip 🐍)
* **Animated Idle Float**: Floats gently on the bottom right of the screen.
* **Scroll Squash-and-Stretch**: Responds with a bounce transition as the student scrolls through lessons.
* **Helpful Jargon Hints & Jokes**: Click Pip to trigger a 360-degree spin animation and read random python-themed jokes or explanations.
* **Achievement Celebrations**: Answering quizzes or fill-in-the-blank cards correctly triggers celebratory bounces, fly-up `+10 XP` badges, and a colorful confetti blast.

### 4. Interactive Learning Verifications
* **Multiple Choice Questions**: Features color feedback (correct answers highlight green with a scale pop, incorrect selections red with a wobble) and detailed solutions.
* **Fill-in-the-Blank exercises**: Styled exercise cards with immediate string-matching validation.
* **Glassmorphic Badge Shelf**: Features 6 unlockable module badges (File Wizard, OOP Architect, Automation Ninja, GUI Master, AI Scientist, Grand Champion) that trigger celebration blasts upon completion.

---

## 🛠️ Built With

* **Frontend**: HTML5 (Semantic Structure) & CSS3 (Vanilla design tokens, responsive grid systems, dark theme modes)
* **Animations**: GSAP (GreenSock Animation Platform) for height accordions, spring pops, hover transforms, and viewport scrolls
* **Wasm Runtime**: Pyodide (v0.25.0) compiling and executing Python 3.12+ directly in-browser
* **Celebrations**: Canvas-Confetti for badge and answer celebration bursts

---

## 🚀 How to Run

1. Clone this repository to your local machine.
2. Simply open `aibd_python.html` in any web browser (Chrome, Edge, Firefox, or Safari).
3. For the best development experience (like code edits syncing), serve the folder using a local server utility (such as **VS Code Live Server** or Python's built-in module: `python -m http.server 5500`).
