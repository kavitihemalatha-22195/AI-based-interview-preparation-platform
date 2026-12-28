
const questions = {
    technical: [
        {
            question: "What is HTML and why is it used?",
            answer: "HTML stands for HyperText Markup Language. It is used to create the structure of web pages using elements such as headings, paragraphs, images and links."
        },
        {
            question: "What is the difference between HTML and CSS?",
            answer: "HTML defines the structure and content of a webpage, while CSS controls its design, colors, layout and appearance."
        },
        {
            question: "What is JavaScript?",
            answer: "JavaScript is a programming language used to make web pages interactive. It supports events, DOM manipulation and dynamic content."
        },
        {
            question: "What is the difference between let, var and const?",
            answer: "Var is function-scoped, while let and const are block-scoped. Let allows reassignment, whereas const does not allow reassignment."
        },
        {
            question: "What is a database?",
            answer: "A database is an organized collection of information that can be stored, managed, retrieved and updated efficiently."
        }
    ],

    hr: [
        {
            question: "Tell me about yourself.",
            answer: "My name is [Your Name]. I am a motivated student interested in technology and software development. I enjoy learning new skills, solving problems and working on projects."
        },
        {
            question: "What are your strengths?",
            answer: "My strengths include communication, problem-solving, teamwork, adaptability and a willingness to learn new things."
        },
        {
            question: "What is your weakness?",
            answer: "Sometimes I spend extra time making sure my work is accurate. I am improving my time management and prioritization skills."
        },
        {
            question: "Why should we hire you?",
            answer: "I am eager to learn, adaptable and committed to delivering quality work. I believe my skills and positive attitude can contribute to the organization."
        },
        {
            question: "Where do you see yourself in five years?",
            answer: "I see myself as a skilled professional with strong technical knowledge, contributing to meaningful projects and growing with the organization."
        }
    ],

    coding: [
        {
            question: "What is a variable in programming?",
            answer: "A variable is a named storage location used to hold data that can be accessed and manipulated in a program."
        },
        {
            question: "What is an array?",
            answer: "An array is a data structure used to store multiple values in an ordered collection."
        },
        {
            question: "What is a function?",
            answer: "A function is a reusable block of code designed to perform a particular task."
        },
        {
            question: "What is a loop?",
            answer: "A loop is a programming structure that repeats a block of code while a specified condition is true."
        },
        {
            question: "What is the difference between == and === in JavaScript?",
            answer: "Double equals compares values after type conversion, while triple equals compares both value and data type without type conversion."
        }
    ]
};

let currentQuestions = [];
let currentIndex = 0;
let score = 0;
let submitted = false;
let seconds = 0;
let timerInterval = null;

function startInterview() {
    const category = document.getElementById("category").value;

    currentQuestions = questions[category];
    currentIndex = 0;
    score = 0;
    seconds = 0;

    document.querySelector(".settings").style.display = "none";
    document.getElementById("result").style.display = "none";
    document.getElementById("interview").style.display = "block";

    clearInterval(timerInterval);

    timerInterval = setInterval(() => {
        seconds++;

        const minutes = String(
            Math.floor(seconds / 60)
        ).padStart(2, "0");

        const secs = String(seconds % 60).padStart(2, "0");

        document.getElementById("timer").textContent =
            `Time: ${minutes}:${secs}`;
    }, 1000);

    displayQuestion();
}

function displayQuestion() {
    const question = currentQuestions[currentIndex];

    document.getElementById("question").textContent =
        question.question;

    document.getElementById("questionNumber").textContent =
        `Question ${currentIndex + 1} / ${currentQuestions.length}`;

    document.getElementById("progressBar").style.width =
        `${(currentIndex / currentQuestions.length) * 100}%`;

    document.getElementById("answer").value = "";

    document.getElementById("sampleAnswer").style.display = "none";

    document.getElementById("nextButton").disabled = true;

    document.getElementById("nextButton").textContent =
        currentIndex === currentQuestions.length - 1
            ? "Finish Interview"
            : "Next Question →";

    submitted = false;
}

function showAnswer() {
    const sampleAnswer =
        currentQuestions[currentIndex].answer;

    const answerBox = document.getElementById("sampleAnswer");

    answerBox.textContent =
        "💡 Sample Answer: " + sampleAnswer;

    answerBox.style.display = "block";
}

function submitAnswer() {
    if (submitted) return;

    const userAnswer =
        document.getElementById("answer").value.trim();

    if (userAnswer.length < 10) {
        alert("Please enter an answer with at least 10 characters.");
        return;
    }

    submitted = true;

    // Basic practice score based on answer length.
    // This is not an AI evaluation.
    if (userAnswer.length >= 100) {
        score += 10;
    } else if (userAnswer.length >= 50) {
        score += 7;
    } else {
        score += 5;
    }

    document.getElementById("nextButton").disabled = false;

    document.getElementById("nextButton").textContent =
        currentIndex === currentQuestions.length - 1
            ? "Finish Interview"
            : "Next Question →";
}

function nextQuestion() {
    if (!submitted) return;

    currentIndex++;

    if (currentIndex < currentQuestions.length) {
        displayQuestion();
    } else {
        finishInterview();
    }
}

function finishInterview() {
    clearInterval(timerInterval);

    document.getElementById("interview").style.display = "none";

    document.getElementById("result").style.display = "block";

    const percentage = Math.round(
        (score / (currentQuestions.length * 10)) * 100
    );

    document.getElementById("finalScore").textContent =
        `Your Practice Score: ${percentage}%`;

    document.getElementById("feedback").textContent =
        percentage >= 80
            ? "Excellent! Keep up your preparation."
            : percentage >= 60
            ? "Good effort! Practice more to improve."
            : "Keep learning and practicing. You can do it!";

    document.getElementById("progressBar").style.width = "100%";
}

function restartInterview() {
    clearInterval(timerInterval);

    document.getElementById("result").style.display = "none";
    document.getElementById("interview").style.display = "none";
    document.querySelector(".settings").style.display = "block";

    document.getElementById("timer").textContent = "Time: 00:00";
    document.getElementById("progressBar").style.width = "0%";
}
