# Quiz Maker Application - README

## 📌 Overview

The **Quiz Maker Application** is a complete Level-2 Task project built using **HTML, CSS, and JavaScript only**. It allows users to create quizzes, store them locally, and take quizzes directly in the browser.

All data (quizzes + results) is stored inside **localStorage**, meaning the entire application runs offline inside **one single HTML file**.

---

## 🚀 Features

### 🔹 1. Create Quiz

Users can create a quiz by adding:

* Quiz Title
* Unlimited Questions
* Four Options per Question (A, B, C, D)
* Correct Answer Selection

### 🔹 2. Save Quiz

* Quizzes are stored in `localStorage` automatically.
* Each quiz includes all its questions and correct answers.

### 🔹 3. Browse Quizzes

* Displays a list of all saved quizzes.
* Users can choose any quiz to start.

### 🔹 4. Take Quiz

* Clean UI for answering questions.
* Supports multiple-choice answers.
* Radio buttons ensure only one answer per question.

### 🔹 5. Score Calculation

After submission:

* Correct/incorrect answers are checked.
* Score is shown instantly.

---

## 🛠️ Technologies Used

* **HTML** → Page structure
* **CSS** → Layout & styles
* **JavaScript** → Quiz creation logic, scoring, UI updates
* **LocalStorage** → Saves quizzes and answers permanently

---

## 📂 File Structure

```
quiz_maker.html
```

Everything is contained inside this single file.

---

## 📦 How to Run

1. Download the file: `quiz_maker.html`
2. Open it in any browser:

   * Chrome
   * Edge
   * Firefox
3. The entire app works offline.

---

## 💾 Local Storage Usage

The project uses:

```
localStorage['quizzes'] → Array of quizzes (title, questions, correct answers)
```

Quizzes will stay stored even after closing or restarting the browser.

---

## 🧪 Testing Checklist

1. Create a quiz with multiple questions
2. Save the quiz
3. Reload the page (quiz should remain saved)
4. Take the quiz and verify score

---

## 🔧 Customization Options

You can easily extend the app:

* Add quiz categories
* Add a timer for quiz
* Add negative marking
* Add edit/delete quiz options
* Add user login for storing separate quiz results

---

## 🙌 Credits

Built as **Level-2 Task 2: Quiz Maker Application**.

If you want enhancements or hosting support, just ask!
