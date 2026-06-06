# 5pollq
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>রাষ্ট্রবিজ্ঞান কুইজ (Political Science Quiz)</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            max-width: 600px;
            width: 100%;
        }
        h2 {
            color: #333;
            text-align: center;
        }
        .question {
            font-size: 18px;
            margin-bottom: 10px;
            font-weight: bold;
        }
        .options {
            list-style-type: none;
            padding: 0;
        }
        .options li {
            background-color: #e9e9e9;
            margin-bottom: 8px;
            padding: 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: 0.3s;
        }
        .options li:hover {
            background-color: #ddd;
        }
        #next-btn {
            background-color: #28a745;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
            display: none;
            float: right;
        }
        #next-btn:hover {
            background-color: #218838;
        }
        #result {
            font-size: 20px;
            font-weight: bold;
            text-align: center;
            color: #007bff;
        }
    </style>
</head>
<body>

<div class="quiz-container">
    <h2>রাষ্ট্রবিজ্ঞান কুইজ</h2>
    <hr>
    <div id="quiz-body">
        <div class="question" id="question">প্রশ্ন এখানে দেখাবে</div>
        <ul class="options" id="options">
            </ul>
        <button id="next-btn" onclick="nextQuestion()">পরবর্তী প্রশ্ন</button>
    </div>
    <div id="result"></div>
</div>

<script>
    // ৫টি পলিটিক্যাল সায়েন্স প্রশ্ন ও উত্তরের অ্যারে (Array)
    const quizData = [
        {
            question: "১. 'রাষ্ট্রবিজ্ঞানের জনক' কাকে বলা হয়?",
            options: ["প্লেটো", "অ্যারিস্টটল", "ম্যাকিয়াভেলি", "কার্ল মার্ক্স"],
            answer: "অ্যারিস্টটল"
        },
        {
            question: "২. 'The Republic' বিখ্যাত গ্রন্থটি কার লেখা?",
            options: ["সক্রেটিস", "হবস", "প্লেটো", "লক"],
            answer: "প্লেটো"
        },
        {
            question: "৩. আধুনিক রাষ্ট্রবিজ্ঞানের জনক বা বাস্তববাদী চিন্তাবিদ কাকে বলা হয়?",
            options: ["নিকোলো ম্যাকিয়াভেলি", "জন লক", "রুশো", "হেগেল"],
            answer: "নিকোলো ম্যাকিয়াভেলি"
        },
        {
            question: "৪. ভারতের সংবিধানের প্রধান স্থপতি বা জনক কাকে বলা হয়?",
            options: ["মহাত্মা গান্ধী", "ড. বি. আর. আম্বেদকর", "জওহরলাল নেহেরু", "ড. রাজেন্দ্র প্রসাদ"],
            answer: "ড. বি. আর. আম্বেদকর"
        },
        {
            question: "৫. 'সবুজ বিপ্লব' (Green Revolution) শব্দটি মূলত কোন ক্ষেত্রের সাথে যুক্ত?",
            options: ["শিল্প খাত", "রাজনীতি", "কৃষি খাত", "অর্থনীতি"],
            answer: "কৃষি খাত"
        }
    ];

    let currentQuestionIndex = 0;
    let score = 0;

    const questionElement = document.getElementById("question");
    const optionsElement = document.getElementById("options");
    const nextButton = document.getElementById("next-btn");
    const resultElement = document.getElementById("result");
    const quizBody = document.getElementById("quiz-body");

    // কুইজ শুরু করার ফাংশন
    function loadQuiz() {
        resetState();
        let currentQuiz = quizData[currentQuestionIndex];
        questionElement.innerText = currentQuiz.question;

        currentQuiz.options.forEach(option => {
            const li = document.createElement("li");
            li.innerText = option;
            li.addEventListener("click", () => selectOption(li, currentQuiz.answer));
            optionsElement.appendChild(li);
        });
    }

    // আগের অপশনগুলো মুছে ফেলার ফাংশন
    function resetState() {
        nextButton.style.display = "none";
        optionsElement.innerHTML = "";
    }

    // উত্তর সিলেক্ট করার ফাংশন
    function selectOption(selectedLi, correctAnswer) {
        let allOptions = optionsElement.children;
        
        // একবার ক্লিক করলে বাকি অপশনগুলো ডিজেবল করে দেওয়া
        for(let i=0; i<allOptions.length; i++) {
            allOptions[i].style.pointerEvents = "none";
            if(allOptions[i].innerText === correctAnswer) {
                allOptions[i].style.backgroundColor = "#28a745"; // সঠিক উত্তর সবুজ হবে
                allOptions[i].style.color = "white";
            }
        }

        // ভুল উত্তর দিলে সেটা লাল হবে
        if (selectedLi.innerText !== correctAnswer) {
            selectedLi.style.backgroundColor = "#dc3545";
            selectedLi.style.color = "white";
        } else {
            score++; // সঠিক হলে স্কোর বাড়বে
        }

        nextButton.style.display = "block";
    }

    // পরবর্তী প্রশ্নে যাওয়ার ফাংশন
    function nextQuestion() {
        currentQuestionIndex++;
        if (currentQuestionIndex < quizData.length) {
            loadQuiz();
        } else {
            showResult();
        }
    }

    // ফলাফল দেখানোর ফাংশন
    function showResult() {
        quizBody.style.display = "none";
        resultElement.innerHTML = `কুইজ শেষ!<br>আপনার মোট স্কোর: ${score} / ${quizData.length}`;
    }

    // প্রথমবার কুইজ লোড করা
    loadQuiz();
</script>

</body>
</html>
