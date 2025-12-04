<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Emotions, Actions & Concepts</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #9b59b6 0%, #3498db 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1100px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #8e44ad, #9b59b6);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #8e44ad, #9b59b6);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(142, 68, 173, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5eef8, #e8f4f8);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #9b59b6;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.2);
        }

        .word-bank h3 {
            color: #8e44ad;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #9b59b6, #8e44ad);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(155, 89, 182, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(155, 89, 182, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #9b59b6;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #8e44ad;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #27ae60;
            background: #d5f4e6;
        }

        .fill-blank.incorrect {
            border-color: #e74c3c;
            background: #fadbd8;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #9b59b6;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.2);
        }

        .option.selected {
            background: #9b59b6;
            color: white;
            border-color: #9b59b6;
        }

        .option.correct {
            background: #27ae60;
            color: white;
            border-color: #27ae60;
        }

        .option.incorrect {
            background: #e74c3c;
            color: white;
            border-color: #e74c3c;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #8e44ad;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #9b59b6;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.2);
        }

        .match-item.selected {
            background: #e8f4f8;
            border-color: #9b59b6;
        }

        .match-item.matched {
            background: #27ae60;
            color: white;
            border-color: #27ae60;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #9b59b6, #8e44ad);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(155, 89, 182, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #e74c3c, #c0392b);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #9b59b6, #8e44ad);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(155, 89, 182, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #8e44ad;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #9b59b6;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #9b59b6;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/27</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Emotions, Actions & Concepts</h1>
            <p>Learn and practice these useful English words!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #8e44ad;">Vocabulary Words and Meanings</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>mood</h3>
                    <p><strong>Definition:</strong> A temporary state of mind or feeling; emotional state.</p>
                    <p><strong>Usage:</strong> Describes how someone feels emotionally at a particular time.</p>
                    <p class="example"><strong>Example:</strong> "She's in a good mood today after receiving good news."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>once</h3>
                    <p><strong>Definition:</strong> One time; on one occasion; at some time in the past.</p>
                    <p><strong>Usage:</strong> Can indicate frequency (one time) or a past time reference.</p>
                    <p class="example"><strong>Example:</strong> "I've only been to Paris once in my life."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>issue</h3>
                    <p><strong>Definition:</strong> An important topic or problem for debate or discussion; a matter of concern.</p>
                    <p><strong>Usage:</strong> Can refer to problems, topics, or the act of distributing something.</p>
                    <p class="example"><strong>Example:</strong> "Climate change is a major issue facing our generation."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>kick</h3>
                    <p><strong>Definition:</strong> To strike or hit with the foot; a blow with the foot.</p>
                    <p><strong>Usage:</strong> Physical action in sports or fighting; also used metaphorically.</p>
                    <p class="example"><strong>Example:</strong> "He can kick the ball very far with his strong leg."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>used to (as abituato)</h3>
                    <p><strong>Definition:</strong> Accustomed to; familiar with something through repeated experience.</p>
                    <p><strong>Usage:</strong> Describes being familiar or comfortable with something (like Italian "abituato").</p>
                    <p class="example"><strong>Example:</strong> "I'm used to waking up early for work every day."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>wrong</h3>
                    <p><strong>Definition:</strong> Not correct or true; incorrect; mistaken; not in accordance with what is morally right.</p>
                    <p><strong>Usage:</strong> Can refer to incorrect answers, inappropriate actions, or immoral behavior.</p>
                    <p class="example"><strong>Example:</strong> "That answer is wrong; the correct one is 42."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>cruise ship</h3>
                    <p><strong>Definition:</strong> A large ship that takes passengers on vacation voyages, typically stopping at several ports.</p>
                    <p><strong>Usage:</strong> A type of vacation vessel with entertainment, dining, and accommodation facilities.</p>
                    <p class="example"><strong>Example:</strong> "They spent their honeymoon on a luxury cruise ship in the Caribbean."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>take advantage</h3>
                    <p><strong>Definition:</strong> To make use of an opportunity; to exploit a situation for personal benefit.</p>
                    <p><strong>Usage:</strong> Can be positive (using opportunities) or negative (exploiting others).</p>
                    <p class="example"><strong>Example:</strong> "You should take advantage of the discount before it expires."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>laws</h3>
                    <p><strong>Definition:</strong> Rules established by authority, society, or custom; system of rules that a country recognizes.</p>
                    <p><strong>Usage:</strong> Legal rules that govern behavior in a society; can also refer to scientific principles.</p>
                    <p class="example"><strong>Example:</strong> "Everyone must obey the laws of the country they live in."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">mood</span>
                    <span class="word-option">once</span>
                    <span class="word-option">issue</span>
                    <span class="word-option">kick</span>
                    <span class="word-option">used to</span>
                    <span class="word-option">wrong</span>
                    <span class="word-option">cruise ship</span>
                    <span class="word-option">take advantage</span>
                    <span class="word-option">laws</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #8e44ad;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="mood" onclick="selectMatch(this)">mood</div>
                    <div class="match-item" data-word="once" onclick="selectMatch(this)">once</div>
                    <div class="match-item" data-word="issue" onclick="selectMatch(this)">issue</div>
                    <div class="match-item" data-word="kick" onclick="selectMatch(this)">kick</div>
                    <div class="match-item" data-word="used to" onclick="selectMatch(this)">used to</div>
                    <div class="match-item" data-word="wrong" onclick="selectMatch(this)">wrong</div>
                    <div class="match-item" data-word="cruise ship" onclick="selectMatch(this)">cruise ship</div>
                    <div class="match-item" data-word="take advantage" onclick="selectMatch(this)">take advantage</div>
                    <div class="match-item" data-word="laws" onclick="selectMatch(this)">laws</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #8e44ad;">Multiple Choice Questions</h2>
            
            <div class="question">
                <h3>1. What does "mood" refer to?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">The time of day</div>
                    <div class="option" onclick="selectOption(this, true)">A temporary emotional state</div>
                    <div class="option" onclick="selectOption(this, false)">A type of food</div>
                    <div class="option" onclick="selectOption(this, false)">A musical instrument</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>2. When do we use "once"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To indicate something happens daily</div>
                    <div class="option" onclick="selectOption(this, true)">To indicate something happens one time</div>
                    <div class="option" onclick="selectOption(this, false)">To indicate something never happens</div>
                    <div class="option" onclick="selectOption(this, false)">To indicate something happens always</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>3. What is an "issue"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A celebration</div>
                    <div class="option" onclick="selectOption(this, true)">An important topic or problem</div>
                    <div class="option" onclick="selectOption(this, false)">A type of vehicle</div>
                    <div class="option" onclick="selectOption(this, false)">A musical performance</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>4. What does "kick" mean as a verb?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To throw with hands</div>
                    <div class="option" onclick="selectOption(this, true)">To strike with the foot</div>
                    <div class="option" onclick="selectOption(this, false)">To catch with hands</div>
                    <div class="option" onclick="selectOption(this, false)">To head with forehead</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>5. What does "used to" mean (as abituato)?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Never experienced before</div>
                    <div class="option" onclick="selectOption(this, true)">Accustomed or familiar with</div>
                    <div class="option" onclick="selectOption(this, false)">Completely new</div>
                    <div class="option" onclick="selectOption(this, false)">Strongly disliking</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>6. What does "wrong" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Completely accurate</div>
                    <div class="option" onclick="selectOption(this, true)">Not correct or true</div>
                    <div class="option" onclick="selectOption(this, false)">Exactly right</div>
                    <div class="option" onclick="selectOption(this, false)">Perfectly matched</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>7. What is a "cruise ship"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A small fishing boat</div>
                    <div class="option" onclick="selectOption(this, true)">A large vacation vessel</div>
                    <div class="option" onclick="selectOption(this, false)">A military warship</div>
                    <div class="option" onclick="selectOption(this, false)">A cargo transport ship</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>8. What does "take advantage" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To ignore opportunities</div>
                    <div class="option" onclick="selectOption(this, true)">To make use of opportunities</div>
                    <div class="option" onclick="selectOption(this, false)">To create problems</div>
                    <div class="option" onclick="selectOption(this, false)">To avoid situations</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>9. What are "laws"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Personal opinions</div>
                    <div class="option" onclick="selectOption(this, true)">Rules established by authority</div>
                    <div class="option" onclick="selectOption(this, false)">Social suggestions</div>
                    <div class="option" onclick="selectOption(this, false)">Individual preferences</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>10. Which sentence uses "used to" correctly?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">"I used to pizza for dinner yesterday."</div>
                    <div class="option" onclick="selectOption(this, true)">"I'm used to the cold weather in this city."</div>
                    <div class="option" onclick="selectOption(this, false)">"She used to the book from the library."</div>
                    <div class="option" onclick="selectOption(this, false)">"They used to movie at the cinema."</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "mood", text: "A temporary emotional state or feeling" },
            { meaning: "once", text: "One time; on one occasion" },
            { meaning: "issue", text: "An important topic or problem for discussion" },
            { meaning: "kick", text: "To strike or hit with the foot" },
            { meaning: "used to", text: "Accustomed or familiar with something" },
            { meaning: "wrong", text: "Not correct or true; incorrect" },
            { meaning: "cruise ship", text: "A large vacation vessel for passengers" },
            { meaning: "take advantage", text: "To make use of an opportunity" },
            { meaning: "laws", text: "Rules established by authority or society" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "She's in a good <input type='text' class='fill-blank' data-answer='mood' placeholder='answer'> today after receiving good news.", answer: "mood" },
            { text: "I've only been to Paris <input type='text' class='fill-blank' data-answer='once' placeholder='answer'> in my life.", answer: "once" },
            { text: "Climate change is a major <input type='text' class='fill-blank' data-answer='issue' placeholder='answer'> facing our generation.", answer: "issue" },
            { text: "He can <input type='text' class='fill-blank' data-answer='kick' placeholder='answer'> the ball very far with his strong leg.", answer: "kick" },
            { text: "I'm <input type='text' class='fill-blank' data-answer='used to' placeholder='answer'> waking up early for work every day.", answer: "used to" },
            { text: "That answer is <input type='text' class='fill-blank' data-answer='wrong' placeholder='answer'>; the correct one is 42.", answer: "wrong" },
            { text: "They spent their honeymoon on a luxury <input type='text' class='fill-blank' data-answer='cruise ship' placeholder='answer'> in the Caribbean.", answer: "cruise ship" },
            { text: "You should <input type='text' class='fill-blank' data-answer='take advantage' placeholder='answer'> of the discount before it expires.", answer: "take advantage" },
            { text: "Everyone must obey the <input type='text' class='fill-blank' data-answer='laws' placeholder='answer'> of the country they live in.", answer: "laws" },
            { text: "His <input type='text' class='fill-blank' data-answer='mood' placeholder='answer'> changed suddenly when he heard the bad news.", answer: "mood" },
            { text: "<input type='text' class='fill-blank' data-answer='Once' placeholder='answer'> upon a time, there was a beautiful princess.", answer: "Once" },
            { text: "The technical <input type='text' class='fill-blank' data-answer='issue' placeholder='answer'> with the website has been resolved.", answer: "issue" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences and take 9 (one for each word)
            const shuffledSentences = shuffleArray([...sentences]).slice(0, 9);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Fill in the blank ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                // Special handling for "used to" which might be entered differently
                const normalizedUserAnswer = userAnswer === "used" || userAnswer === "use to" ? "used to" : userAnswer;
                
                if (normalizedUserAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (normalizedUserAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score from all sections (9 fill-blanks + 9 matching + 10 multiple choice = 28 max)
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
