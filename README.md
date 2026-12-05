# JavaScript Online Exam

A simple web-based JavaScript quiz application built with HTML, CSS, and Vanilla JavaScript. It fetches 15 multiple-choice questions from an external JSON file and evaluates the user's score within a 2-minute countdown timer.

## Features
- **Name Validation:** Alerts the user if they try to start the exam without entering their name.
- **Dynamic Questions:** Fetches questions and options asynchronously from `questions.json` using `fetch` and `async/await`.
- **Countdown Timer:** 2-minute timer (`02:00`) that automatically submits the exam when time runs out.
- **Navigation:** Move back and forth between questions using `Previous` and `Next` buttons while preserving selected answers.
- **Instant Grading:** Calculates the percentage score and displays a pass/fail message (`>= 50%` to pass).

## Output Images

### 1. Start Screen & Name Validation
![Start Screen](<Output Images/1. Start Screen & Name Validation.png>)

### 2. Exam Result (Fail State)
![Fail Result](<Output Images/2. Exam Result (Fail State).png>)

### 3. Exam Result (Pass State)
![Pass Result](<Output Images/3. Exam Result (Pass State).png>)