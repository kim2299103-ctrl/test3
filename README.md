# test3
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>갈등 관리 스타일 진단</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            /* 갈등과 조화를 상징하는 추상적인 벡터 그래픽을 배경으로 사용 */
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100' preserveAspectRatio='xMidYMid slice'%3E%3Cpath fill='none' stroke='rgba(59, 130, 246, 0.2)' stroke-width='2' d='M0 50 L100 50' /%3E%3Cpath fill='none' stroke='rgba(239, 68, 68, 0.2)' stroke-width='2' d='M50 0 L50 100' /%3E%3Cpath fill='none' stroke='rgba(255, 255, 255, 0.2)' stroke-width='2' d='M25 25 L75 75 M75 25 L25 75' /%3E%3Ccircle cx='50' cy='50' r='15' fill='rgba(255, 255, 255, 0.1)' stroke='rgba(255, 255, 255, 0.3)' stroke-width='1' /%3E%3C/svg%3E");
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            transition: background-color 0.3s ease;
        }
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.4);
            z-index: -1;
        }
        .quiz-container {
            max-width: 768px;
            margin: auto;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 2rem;
        }
        .card {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 1rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            padding: 2rem;
            width: 100%;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .question-progress {
            height: 8px;
            background-color: #d1d5db;
            border-radius: 9999px;
            overflow: hidden;
            margin-bottom: 2rem;
        }
        .progress-bar {
            height: 100%;
            background-color: #3b82f6;
            transition: width 0.3s ease;
        }
        .quiz-option {
            cursor: pointer;
            padding: 1rem;
            margin-bottom: 0.75rem;
            border-radius: 0.75rem;
            border: 2px solid #e5e7eb;
            transition: all 0.2s ease;
        }
        .quiz-option:hover {
            border-color: #a3a3a3;
            background-color: #f9fafb;
        }
        .quiz-option.selected {
            background-color: #dbeafe;
            border-color: #2563eb;
            font-weight: 600;
        }
        .btn {
            padding: 0.75rem 2rem;
            border-radius: 0.75rem;
            font-weight: 600;
            transition: all 0.2s ease;
            cursor: pointer;
        }
        .btn-primary {
            background-color: #2563eb;
            color: white;
        }
        .btn-primary:hover {
            background-color: #1d4ed8;
        }
        .results-section h3 {
            font-weight: 700;
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
            color: #1f2937;
        }
        .results-section p {
            margin-bottom: 1rem;
            color: #4b5563;
        }
        .type-badge {
            display: inline-block;
            padding: 0.5rem 1rem;
            border-radius: 9999px;
            font-size: 0.875rem;
            font-weight: 600;
            color: white;
            margin-top: 1rem;
        }
        .type-badge.competing { background-color: #ef4444; }
        .type-badge.collaborating { background-color: #10b981; }
        .type-badge.compromising { background-color: #f59e0b; }
        .type-badge.avoiding { background-color: #6b7280; }
        .type-badge.accommodating { background-color: #3b82f6; }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen p-4">

    <!-- Main Quiz Container -->
    <div id="quiz-container" class="bg-white p-8 rounded-2xl shadow-xl max-w-2xl w-full text-center">
        <!-- Introduction Screen -->
        <div id="intro-screen">
            <h1 class="text-3xl font-extrabold text-gray-900 mb-4">갈등 관리 스타일 진단</h1>
            <p class="text-gray-600 mb-8">
                TKI (Thomas-Kilmann Conflict Mode Instrument) 모델을 기반으로 한 간단한 설문을 통해
                당신이 갈등 상황에서 어떤 방식을 선호하는지 알아보세요.
            </p>
            <button id="start-btn" class="btn btn-primary">진단 시작하기</button>
        </div>

        <!-- Quiz Screen -->
        <div id="quiz-screen" class="hidden">
            <div class="question-progress">
                <div id="progress-bar" class="progress-bar" style="width: 0%;"></div>
            </div>
            <p class="text-sm font-semibold text-gray-500 mb-2">
                <span id="current-question-number"></span> / <span id="total-questions-number"></span>
            </p>
            <h2 id="question-text" class="text-2xl font-bold text-gray-800 mb-6"></h2>
            <div id="options-container" class="flex flex-col gap-4">
                <!-- Options will be populated by JavaScript -->
            </div>
            <button id="next-btn" class="btn btn-primary mt-8 hidden">다음</button>
        </div>

        <!-- Result Screen -->
        <div id="result-screen" class="hidden text-left">
            <h2 class="text-3xl font-bold text-gray-800 mb-4 text-center">당신의 갈등 관리 스타일은...</h2>
            <div id="result-type-badge" class="type-badge mx-auto text-center"></div>
            <h3 id="result-title" class="text-2xl font-bold text-gray-800 mt-6 mb-2"></h3>
            <p id="result-description" class="text-gray-600 mb-4"></p>
            <p id="result-advice" class="text-gray-700 font-medium leading-relaxed"></p>

            <div class="mt-8">
                <h4 class="font-bold text-lg text-gray-800 mb-2">점수 분석</h4>
                <div class="w-full h-64 mb-4">
                    <canvas id="score-chart"></canvas>
                </div>
            </div>

            <div class="mt-8">
                <h4 class="font-bold text-lg text-gray-800 mb-2">적절한 상황</h4>
                <ul id="appropriate-situations" class="text-gray-600 mb-4 list-disc pl-5"></ul>
            </div>
            <div class="mt-8">
                <h4 class="font-bold text-lg text-gray-800 mb-2">부적절한 상황</h4>
                <ul id="inappropriate-situations" class="text-gray-600 mb-4 list-disc pl-5"></ul>
            </div>

            <div class="text-center mt-8">
                <button id="restart-btn" class="btn btn-primary">다시 하기</button>
            </div>
        </div>
    </div>

    <script>
        // Data for the quiz
        const questions = [
            {
                question: "목표가 충돌하는 상황에서 당신은 어떤 방식을 가장 선호하나요?",
                options: [
                    { text: "내 의견을 강력하게 주장하고, 상대방을 설득해서라도 내가 원하는 결과를 얻어낸다.", type: "경쟁형" },
                    { text: "상대방의 의견을 최대한 수용하고, 내가 조금 손해를 보더라도 관계를 유지하려 한다.", type: "수용형" },
                    { text: "나와 상대방의 의견을 모두 고려해서, 서로가 만족할 수 있는 새로운 해결책을 함께 찾아낸다.", type: "협력형" },
                    { text: "문제가 더 커지기 전에 서로의 주장을 조금씩 양보해서 타협점을 찾는다.", type: "타협형" }
                ]
            },
            {
                question: "동료와 의견이 다른 프로젝트에서, 당신은 어떻게 행동하나요?",
                options: [
                    { text: "어떻게든 갈등을 피하고, 다음 기회에 해결하려고 미룬다.", type: "회피형" },
                    { text: "서로 조금씩 양보해서 임시 방편으로 해결하고 프로젝트를 진행한다.", type: "타협형" },
                    { text: "상대방의 아이디어를 긍정적으로 받아들이고, 내 의견은 잠시 보류한다.", type: "수용형" },
                    { text: "내 아이디어가 최선임을 논리적으로 설명하고, 관철시키려 한다.", type: "경쟁형" }
                ]
            },
            {
                question: "중요한 결정을 내려야 할 때, 동료와 의견이 다르면 어떻게 하시겠어요?",
                options: [
                    { text: "내 의견을 강하게 밀고 나가지만, 동료의 의견도 어느 정도 반영한다.", type: "타협형" },
                    { text: "상대방과 나는 물론, 팀 전체에 가장 이로운 해결책을 함께 논의하여 도출한다.", type: "협력형" },
                    { text: "불필요한 논쟁을 피하고 상대방의 의견에 따르는 편이 낫다고 생각한다.", type: "회피형" },
                    { text: "논쟁을 통해 내가 옳다는 것을 확실히 증명하고 내 방식대로 진행한다.", type: "경쟁형" }
                ]
            },
            {
                question: "갈등 상황에서 당신이 가장 중요하게 생각하는 것은 무엇인가요?",
                options: [
                    { text: "내 개인적인 목표를 달성하는 것.", type: "경쟁형" },
                    { text: "갈등 없이 원만한 관계를 유지하는 것.", type: "수용형" },
                    { text: "모두가 만족할 수 있는 최상의 해결책을 찾는 것.", type: "협력형" },
                    { text: "갈등 상황 자체를 피하는 것.", type: "회피형" }
                ]
            },
            {
                question: "논쟁이 격해질 때, 당신의 행동은 어떤가요?",
                options: [
                    { text: "논쟁을 중단시키고 잠시 자리를 피한다.", type: "회피형" },
                    { text: "상대방의 주장에 동의하는 척하고 갈등을 끝낸다.", type: "수용형" },
                    { text: "내가 틀렸을 수도 있다는 가능성을 열어두고, 서로의 의견을 조율한다.", type: "타협형" },
                    { text: "주장을 굽히지 않고 끝까지 논리적으로 반박한다.", type: "경쟁형" }
                ]
            }
        ];

        // Result descriptions and advice
        const results = {
            "경쟁형": {
                title: "경쟁형 (Competing)",
                description: "갈등 상황에서 당신은 자신의 목표를 달성하기 위해 독단적이고 비협력적인 태도를 보입니다. 당신은 자신의 입장을 강력하게 주장하고 논쟁에서 이기려 합니다.",
                advice: "경쟁형 스타일은 긴급한 상황이나 중요한 원칙을 지켜야 할 때 유용할 수 있지만, 지나치게 사용하면 주변 사람들과의 관계를 해칠 수 있습니다. 때로는 상대방의 의견을 경청하고 타협점을 찾는 노력이 필요합니다.",
                appropriateSituations: [
                    "신속한 결정과 행동이 필요한 긴급 상황",
                    "중요한 원칙이나 가치를 지켜야 할 때",
                    "경쟁 환경에서 팀의 승리를 위해 독단적 리더십이 필요할 때"
                ],
                inappropriateSituations: [
                    "상대방과의 관계 유지가 목표 달성만큼 중요할 때",
                    "갈등의 원인이 복잡하여 창의적인 해결책이 필요할 때",
                    "상대방이 강력한 반발심을 가질 가능성이 높을 때"
                ]
            },
            "협력형": {
                title: "협력형 (Collaborating)",
                description: "갈등 상황에서 당신은 자신과 상대방의 목표를 모두 만족시키기 위해 적극적으로 노력합니다. 당신은 문제를 정면으로 다루고, 창의적인 해결책을 함께 모색하려 합니다.",
                advice: "협력형 스타일은 갈등을 긍정적으로 해결하고 관계를 발전시키는 데 가장 효과적입니다. 하지만 시간과 노력이 많이 소요될 수 있으므로, 모든 갈등에 이 방식을 고집하기보다 상황에 맞게 유연하게 대처하는 것이 좋습니다.",
                appropriateSituations: [
                    "양쪽의 목표가 모두 중요하고 타협할 수 없을 때",
                    "장기적인 관계 유지가 필수적일 때",
                    "모두의 아이디어를 모아 더 나은 해결책을 만들 때"
                ],
                inappropriateSituations: [
                    "갈등이 사소하거나 중요하지 않을 때",
                    "즉각적인 결정이 필요할 때",
                    "상대방이 비협조적이거나 신뢰 관계가 형성되지 않았을 때"
                ]
            },
            "타협형": {
                title: "타협형 (Compromising)",
                description: "갈등 상황에서 당신은 양측이 조금씩 양보하여 중간 지점을 찾으려 합니다. 당신은 관계와 목표를 모두 어느 정도 고려하지만, 어느 쪽도 완벽하게 만족시키지는 못할 수 있습니다.",
                advice: "타협형은 시간적 제약이 있거나 갈등의 중요성이 낮을 때 효율적입니다. 하지만 중요한 문제에서 지나치게 타협하면 핵심적인 목표를 놓칠 수 있으니, 상황에 따라 다른 스타일을 활용하는 유연성을 길러보세요.",
                appropriateSituations: [
                    "시간이 촉박하고 빠른 합의가 필요할 때",
                    "복잡한 문제에 대한 임시 방편이 필요할 때",
                    "상대방과 동등한 권한을 가지고 있을 때"
                ],
                inappropriateSituations: [
                    "도덕적, 윤리적 원칙이 걸린 문제일 때",
                    "장기적인 솔루션이 필요한 중요한 문제일 때",
                    "상대방이 타협할 의지가 없을 때"
                ]
            },
            "회피형": {
                title: "회피형 (Avoiding)",
                description: "갈등 상황에서 당신은 문제를 외면하거나 회피하려 합니다. 당신은 자신의 목표와 상대방의 관계 모두를 중요하게 생각하지 않고 갈등 자체를 피하는 경향이 있습니다.",
                advice: "회피형 스타일은 사소한 문제나 당장 해결하기 어려운 갈등에서 시간을 벌 때 도움이 됩니다. 하지만 중요한 문제를 회피하면 갈등이 더 커지거나 관계가 악화될 수 있으므로, 용기를 내어 문제를 직시하는 연습을 해보세요.",
                appropriateSituations: [
                    "갈등이 사소하고 중요하지 않을 때",
                    "갈등을 해결하는 데 드는 비용이 해결로 얻는 이익보다 클 때",
                    "감정적으로 격앙되어 냉정하게 생각할 시간이 필요할 때"
                ],
                inappropriateSituations: [
                    "문제가 심각하고 반드시 해결해야 할 때",
                    "리더로서 책임 있는 모습을 보여줘야 할 때",
                    "갈등을 해결하지 않으면 문제가 반복될 때"
                ]
            },
            "수용형": {
                title: "수용형 (Accommodating)",
                description: "갈등 상황에서 당신은 자신의 목표를 희생하면서까지 상대방의 의견을 수용하려 합니다. 당신은 관계의 조화를 매우 중요하게 생각하며, 갈등을 피하기 위해 기꺼이 양보합니다.",
                advice: "수용형 스타일은 관계를 유지하고 상대방의 신뢰를 얻는 데 효과적입니다. 하지만 자신의 의견을 지나치게 억누르면 장기적으로 불만족이 쌓일 수 있습니다. 자신의 필요와 목표에도 귀 기울이는 균형을 찾는 것이 중요합니다.",
                appropriateSituations: [
                    "상대방과의 관계가 목표 달성보다 훨씬 중요할 때",
                    "자신이 틀렸음을 깨달았을 때",
                    "상대방의 의견이 명백히 더 나은 해결책일 때"
                ],
                inappropriateSituations: [
                    "중요한 자신의 권리나 가치를 포기해야 할 때",
                    "계속해서 한쪽만 양보하는 불공정한 관계일 때",
                    "상대방이 당신의 양보를 당연하게 여길 때"
                ]
            }
        };

        let currentQuestionIndex = 0;
        let scores = { "경쟁형": 0, "협력형": 0, "타협형": 0, "회피형": 0, "수용형": 0 };
        let selectedOption = null;

        const introScreen = document.getElementById('intro-screen');
        const startBtn = document.getElementById('start-btn');
        const quizScreen = document.getElementById('quiz-screen');
        const resultScreen = document.getElementById('result-screen');
        const progressBar = document.getElementById('progress-bar');
        const currentQuestionNumber = document.getElementById('current-question-number');
        const totalQuestionsNumber = document.getElementById('total-questions-number');
        const questionText = document.getElementById('question-text');
        const optionsContainer = document.getElementById('options-container');
        const nextBtn = document.getElementById('next-btn');
        const resultTypeBadge = document.getElementById('result-type-badge');
        const resultTitle = document.getElementById('result-title');
        const resultDescription = document.getElementById('result-description');
        const resultAdvice = document.getElementById('result-advice');
        const scoreChartCanvas = document.getElementById('score-chart');
        const appropriateSituationsList = document.getElementById('appropriate-situations');
        const inappropriateSituationsList = document.getElementById('inappropriate-situations');
        const restartBtn = document.getElementById('restart-btn');
        let myChart = null;

        totalQuestionsNumber.textContent = questions.length;

        function showQuestion() {
            if (currentQuestionIndex >= questions.length) {
                showResults();
                return;
            }

            const currentQuestion = questions[currentQuestionIndex];
            questionText.textContent = currentQuestion.question;
            optionsContainer.innerHTML = '';
            selectedOption = null;
            nextBtn.classList.add('hidden');
            
            // Shuffle options
            currentQuestion.options.sort(() => Math.random() - 0.5);

            currentQuestion.options.forEach(option => {
                const optionDiv = document.createElement('div');
                optionDiv.textContent = option.text;
                optionDiv.className = 'quiz-option';
                optionDiv.onclick = () => selectOption(option, optionDiv);
                optionsContainer.appendChild(optionDiv);
            });

            // Update progress bar and question number
            const progressPercentage = ((currentQuestionIndex) / questions.length) * 100;
            progressBar.style.width = `${progressPercentage}%`;
            currentQuestionNumber.textContent = currentQuestionIndex + 1;
        }

        function selectOption(option, element) {
            // Deselect previous options
            document.querySelectorAll('.quiz-option').forEach(el => el.classList.remove('selected'));
            element.classList.add('selected');
            selectedOption = option;
            nextBtn.classList.remove('hidden');
        }

        function showResults() {
            // Final progress bar update
            progressBar.style.width = '100%';
            
            quizScreen.classList.add('hidden');
            resultScreen.classList.remove('hidden');

            const scoresArray = Object.entries(scores).sort(([, a], [, b]) => b - a);
            const mostLikelyType = scoresArray[0][0];
            const resultData = results[mostLikelyType];

            // Update result screen content
            resultTypeBadge.textContent = mostLikelyType;
            resultTypeBadge.className = `type-badge mx-auto text-center ${mostLikelyType === "경쟁형" ? "competing" : mostLikelyType === "협력형" ? "collaborating" : mostLikelyType === "타협형" ? "compromising" : mostLikelyType === "회피형" ? "avoiding" : "accommodating"}`;
            resultTitle.textContent = resultData.title;
            resultDescription.textContent = resultData.description;
            resultAdvice.textContent = resultData.advice;

            // Display appropriate and inappropriate situations
            appropriateSituationsList.innerHTML = '';
            resultData.appropriateSituations.forEach(situation => {
                const li = document.createElement('li');
                li.textContent = situation;
                appropriateSituationsList.appendChild(li);
            });

            inappropriateSituationsList.innerHTML = '';
            resultData.inappropriateSituations.forEach(situation => {
                const li = document.createElement('li');
                li.textContent = situation;
                inappropriateSituationsList.appendChild(li);
            });

            // Destroy old chart instance if it exists
            if (myChart) {
                myChart.destroy();
            }

            // Create the new chart as a horizontal bar chart
            const labels = Object.keys(scores);
            const data = Object.values(scores);
            const ctx = scoreChartCanvas.getContext('2d');
            myChart = new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: labels,
                    datasets: [{
                        label: '점수',
                        data: data,
                        backgroundColor: 'rgba(59, 130, 246, 0.2)',
                        borderColor: '#3b82f6',
                        pointBackgroundColor: '#3b82f6',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: '#3b82f6'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: {
                                display: true
                            },
                            grid: {
                                color: 'rgba(0, 0, 0, 0.1)'
                            },
                            pointLabels: {
                                font: {
                                    size: 14
                                }
                            },
                            suggestedMin: 0,
                            suggestedMax: questions.length
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        }
                    },
                    elements: {
                        line: {
                            borderWidth: 3
                        }
                    }
                }
            });
        }

        function resetQuiz() {
            currentQuestionIndex = 0;
            scores = { "경쟁형": 0, "협력형": 0, "타협형": 0, "회피형": 0, "수용형": 0 };
            selectedOption = null;
            introScreen.classList.remove('hidden');
            quizScreen.classList.add('hidden');
            resultScreen.classList.add('hidden');
            progressBar.style.width = '0%';
        }

        // Event Listeners
        startBtn.addEventListener('click', () => {
            introScreen.classList.add('hidden');
            quizScreen.classList.remove('hidden');
            showQuestion();
        });

        nextBtn.addEventListener('click', () => {
            if (selectedOption) {
                scores[selectedOption.type]++;
                currentQuestionIndex++;
                showQuestion();
            }
        });
        
        restartBtn.addEventListener('click', () => {
            resetQuiz();
        });

    </script>
</body>
</html>
