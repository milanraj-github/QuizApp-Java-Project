# QuizApp - Java Swing Desktop Application

A premium, interactive desktop-based Quiz Application built using Java Swing and AWT. The application allows users to log in, read rules, answer questions under a time limit, use lifelines, score points, and review their answers.

## Features

- **Timer System**: Users have exactly 15 seconds to answer each question.
- **50-50 Lifeline**: Users can use a "Help" button once to eliminate two incorrect options.
- **Score Tracker**: Automatically calculates the user's score based on correct answers (+10 points per correct answer).
- **Review Answers**: A dedicated screen showing the questions, the correct answers, and the user's responses after completion.
- **Interactive UI**: Custom Swing design, graphics, custom fonts, and styled buttons.

---

## Folder Structure

```text
QuizApp/
├── .idea/                  # IntelliJ IDEA settings
├── .vscode/                # VS Code launch configurations
│   └── launch.json         # Automated debug/run configuration for VS Code
├── src/                    # Source files
│   ├── icons/              # Image resources (.png files)
│   └── quiz/
│       └── app/
│           ├── Login.java          # Entry point login frame
│           ├── Rules.java          # Rules description screen
│           ├── Quiz.java           # Core quiz engine & timer
│           ├── Score.java          # Final score presentation
│           └── ReviewAnswers.java  # Review correct and user answers
├── QuizApp.iml             # IntelliJ project module configuration
└── README.md               # Project documentation
```

---

## Prerequisites

- **Java Development Kit (JDK)**: JDK 8 or higher (tested on JDK 21).
  Verify version in your terminal:
  ```bash
  javac -version
  ```

---

## How to Run the Application

### 1. Running in VS Code

1. Open **VS Code**.
2. Go to **File > Open Folder...** and select this directory.
3. Make sure you have the **Extension Pack for Java** installed.
4. Press `F5` or go to the **Run and Debug** panel, select **Run QuizApp (Login)**, and click the green start button.

---

### 2. Running in IntelliJ IDEA

1. Open **IntelliJ IDEA**.
2. Click **File > Open...** and select this directory.
3. The project is pre-configured to recognize the `src` folder as the source root.
4. Open `src/quiz/app/Login.java` and click the green run icon next to the `main` method.

---

### 3. Running via Command Line (Terminal)

Open your command prompt or terminal in the project root directory and follow the steps below:

#### Step 1: Compile the Code
Compile all `.java` files and output the classes to a temporary `out` directory:

- **Command Prompt (CMD)**:
  ```cmd
  javac -d out src/quiz/app/*.java
  ```

- **PowerShell**:
  ```powershell
  javac -d out (Get-ChildItem -Path "src\quiz\app\*.java").FullName
  ```

#### Step 2: Launch the App
Run the application by adding the `out` directory and the `src` folder (so the resource classloader can find the image assets under `src/icons`) to your classpath:

- **Command Prompt & PowerShell**:
  ```cmd
  java -cp "out;src" quiz.app.Login
  ```
