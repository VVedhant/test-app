# test-app

## Project Overview

`test-app` is a small interactive command-line quiz application implemented in Node.js. The runnable project lives in the `test-app/` directory of this repository and presents multiple-choice programming questions in the terminal.

The application is designed for learners who want to practice JavaScript, Node.js, and general programming basics from a terminal-based interface. It also serves as a compact example of how to build a CLI app with:

- ES modules
- async/await
- file-based data loading
- terminal input handling with `readline`
- ANSI color formatting
- simple object-oriented quiz state management

At a high level, the application loads quiz data from `data/questions.json`, prompts the user to choose a category and question count, runs the quiz interactively, and then displays a final score with answer review.

## Features

- Interactive terminal quiz experience
- Multiple quiz categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Selectable quiz length:
  - all questions in a category
  - 3 questions
  - 5 questions
- Shuffled question order before each run
- Score tracking across the session
- Progress bar and per-question progress display
- Immediate feedback for correct and incorrect answers
- Explanations shown after each question when available
- End-of-quiz summary with score percentage
- Review section for incorrectly answered questions
- Replay prompt to start another round without restarting the process
- No third-party runtime dependencies declared in `package.json`

## Setup Instructions

### Prerequisites

- Node.js `>=18.0.0` (declared in `package.json`)
- A terminal capable of running Node.js applications

### Clone the repository

```bash
git clone https://github.com/VVedhant/test-app.git
cd test-app
```

### Move into the runnable project directory

The repository root contains a nested application folder also named `test-app`.

```bash
cd test-app
```

### Install dependencies

This project does not declare any external npm dependencies. Because of that, there is nothing mandatory to install before running the app.

If you still want to initialize the project locally with npm metadata, you can run:

```bash
npm install
```

### Environment configuration

No environment variables or `.env` files were found in the repository.

### Database setup / migrations

No database configuration or migration tooling was found in the repository.

### Start the application

```bash
npm start
```

This runs:

```bash
node index.js
```

## Usage Examples

### Run the quiz

```bash
cd test-app
npm start
```

### Run the entry point directly

```bash
cd test-app
node index.js
```

### Typical interactive flow

1. The app clears the terminal and shows a banner.
2. You choose a category.
3. You choose how many questions to answer.
4. You press Enter to begin.
5. For each question, you enter the number matching your selected answer.
6. The app shows whether your answer was correct and displays an explanation.
7. At the end, the app prints your score, percentage, and any questions to review.
8. You can choose to play again.

Example session:

```text
Choose a category:

  1. JavaScript Basics
  2. Node.js Fundamentals
  3. General Programming

Your choice (enter number): 2

How many questions?

  1. All questions
  2. 3 questions
  3. 5 questions

Your choice (enter number): 3
```

### Run the declared test command

```bash
cd test-app
npm test
```

`package.json` defines the test script as `node --test`, but no test files are currently present in the repository.

## File Structure

```text
.
├── README.md
├── __MACOSX/
│   └── ...
└── test-app/
    ├── .DS_Store
    ├── data/
    │   └── questions.json
    ├── index.js
    ├── package.json
    └── src/
        ├── colors.js
        ├── input.js
        └── quiz.js
```

### Important files and directories

- `test-app/package.json` - project metadata, Node.js engine requirement, and npm scripts
- `test-app/index.js` - application entry point and main quiz loop
- `test-app/data/questions.json` - quiz content, categories, options, answers, and explanations
- `test-app/src/input.js` - terminal input helpers built on Node's `readline` module
- `test-app/src/quiz.js` - quiz state, shuffling, scoring, progress rendering, and final results
- `test-app/src/colors.js` - ANSI color helper functions used for terminal output styling
- `__MACOSX/` and `.DS_Store` files - macOS archive metadata; not required for running the application

## Additional Repository Details

### Technology stack

- Language: JavaScript
- Runtime: Node.js
- Module system: ES Modules (`"type": "module"`)
- Package manager: npm
- Input handling: built-in `node:readline`
- File access: built-in `node:fs/promises`
- Path and module utilities: built-in `node:path` and `node:url`

### Application architecture

The application is organized into a few focused modules:

- `index.js` bootstraps the program, loads question data, and manages the play-again loop.
- `input.js` wraps terminal prompting into reusable async helpers such as selection and confirmation prompts.
- `quiz.js` encapsulates quiz behavior in a `Quiz` class, including scorekeeping, answer recording, progress tracking, and results reporting.
- `colors.js` provides formatting utilities for colored terminal output without external libraries.
- `questions.json` keeps quiz data separate from application logic.

### Data model

The quiz data file is structured around category objects. Each category contains:

- a display name
- a list of questions
- answer options for each question
- the correct answer index
- an explanation shown after answering

Based on the repository contents, the current dataset includes 3 categories with 5 questions each.

### Scripts

Defined npm scripts:

```json
{
  "start": "node index.js",
  "test": "node --test"
}
```

### License

`package.json` declares the project license as `MIT`.

> TODO: Add a top-level `LICENSE` file if you want the repository license text to be explicitly included.

### Repository observations

- No Dockerfile or container configuration was found.
- No CI/CD workflow configuration was found.
- No environment variable templates were found.
- No API server, HTTP routes, or external service integrations were found.
- No authentication or authorization logic was found.
- No deployment configuration was found.
- No dedicated test files were found.
- The repository appears to contain macOS archive artifacts (`__MACOSX/` and `.DS_Store`) in addition to the application source.
