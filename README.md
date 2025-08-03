# GAME_QUIZ<!DOCTYPE html>
<html>
<head>
  <title>How Smart Are You?</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #f9fafb;
      text-align: center;
      padding: 50px;
    }

    .quiz-container {
      background: #fff;
      border-radius: 15px;
      padding: 30px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      display: inline-block;
      max-width: 400px;
    }

    h1 {
      color: #2c5282;
    }

    .option {
      display: block;
      margin: 10px;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: #ebf8ff;
      cursor: pointer;
      font-size: 16px;
    }

    .option:hover {
      background: #bee3f8;
    }

    #result {
      font-size: 20px;
      font-weight: bold;
      margin-top: 20px;
    }

    #nextBtn {
      display: none;
      margin-top: 20px;
      padding: 10px 20px;
      background: #2c5282;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <div class="quiz-container">
    <h1>🧠 How Smart Are You?</h1>
    <p id="question">Loading...</p>
    <div id="options"></div>
    <p id="result"></p>
    <button id="nextBtn" onclick="nextQuestion()">Next</button>
  </div>

  <script>
    const quizData = [
      {
        question: "What goes up but never comes down?",
        options: ["A balloon", "Your age", "A rocket", "Tide"],
        answer: "Your age"
      },
      {
        question: "Which letter comes after 'E'?",
        options: ["G", "F", "H", "D"],
        answer: "F"
      },
      {
        question: "What color is a banana?",
        options: ["Red", "Blue", "Yellow", "Green"],
        answer: "Yellow"
      },
      {
        question: "How many legs does a spider have?",
        options: ["6", "8", "10", "4"],
        answer: "8"
      }
    ];

    let currentQ = 0;
    let score = 0;

    const questionEl = document.getElementById("question");
    const optionsEl = document.getElementById("options");
    const resultEl = document.getElementById("result");
    const nextBtn = document.getElementById("nextBtn");

    function loadQuestion() {
      const q = quizData[currentQ];
      questionEl.textContent = q.question;
      optionsEl.innerHTML = "";
      resultEl.textContent = "";
      nextBtn.style.display = "none";

      q.options.forEach(option => {
        const btn = document.createElement("button");
        btn.textContent = option;
        btn.className = "option";
        btn.onclick = () => checkAnswer(option);
        optionsEl.appendChild(btn);
      });
    }

    function checkAnswer(selected) {
      const correct = quizData[currentQ].answer;
      if (selected === correct) {
        resultEl.textContent = "✅ Correct!";
        score++;
      } else {
        resultEl.textContent = "❌ Wrong!";
      }

      document.querySelectorAll(".option").forEach(btn => btn.disabled = true);
      nextBtn.style.display = "inline-block";
    }

    function nextQuestion() {
      currentQ++;
      if (currentQ < quizData.length) {
        loadQuestion();
      } else {
        showFinalResult();
      }
    }

    function showFinalResult() {
      questionEl.textContent = "🎉 Your Final Score:";
      optionsEl.innerHTML = "";
      resultEl.innerHTML = `You got ${score}/${quizData.length} right!<br><br>` +
        (score === quizData.length ? "🌟 You're a GENIUS!" :
        score >= 2 ? "😎 Smart enough!" :
        "😅 Try again!");
      nextBtn.style.display = "none";
    }

    loadQuestion();
  </script>

</body>
</html>
