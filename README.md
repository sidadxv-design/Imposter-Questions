html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Undercover - Multiplayer Rooms</title>
    <style>
        * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
        body {
            font-family: -apple-system, system-ui, sans-serif;
            background: #111; color: white; margin: 0; padding: 15px;
            display: flex; justify-content: center; align-items: center; min-height: 100vh;
        }
        .container {
            width: 100%; max-width: 400px; background: #1a1a1a;
            padding: 25px; border-radius: 25px; border: 1px solid #333;
            box-shadow: 0 10px 30px rgba(0,0,0,0.8); text-align: center;
        }
        h1 { color: #2ecc71; font-size: 26px; margin-bottom: 25px; }
        h2 { color: #f1c40f; font-size: 20px; }
        input, button {
            width: 100%; height: 55px; border-radius: 16px; border: none;
            margin-bottom: 12px; font-size: 16px; font-weight: 700; text-align: center;
        }
        input { background: #222; color: white; border: 1px solid #444; }
        input:focus { border-color: #2ecc71; outline: none; }
        
        .btn-create { background: #e67e22; color: white; }
        .btn-join { background: #3498db; color: white; }
        .btn-start { background: #2ecc71; color: white; margin-top: 15px; }
        .btn-submit { background: #9b59b6; color: white; margin-top: 15px;}
        
        .room-code-box {
            background: #333; padding: 15px; border-radius: 15px;
            font-size: 30px; letter-spacing: 5px; font-weight: 900; color: #f1c40f;
            margin-bottom: 20px;
        }
        .player-list {
            background: #222; border-radius: 12px; padding: 10px;
            max-height: 150px; overflow-y: auto; text-align: right;
            border: 1px solid #333;
        }
        .player-item { padding: 8px; border-bottom: 1px solid #333; font-size: 15px; }
        
        .question-box {
            background: #f1c40f; color: #111; padding: 30px 20px;
            border-radius: 20px; font-size: 20px; font-weight: 800;
            margin: 25px 0; line-height: 1.4;
        }

        .result-item {
            background: #222; padding: 15px; border-radius: 12px;
            margin-bottom: 10px; text-align: right; border-right: 4px solid #555;
        }
        .hidden { display: none !important; }
    </style>
</head>
<body>

<div class="container">
    
    <div id="home-screen">
        <h1>🕵️‍♂️ یارییا ڤەشارتی</h1>
        <input type="text" id="my-name" placeholder="ناڤێ تە چییە؟">
        <button class="btn-create" onclick="createRoom()">ژوورێ دروست بکە (هۆست) ➕</button>
        <p style="color: #666; margin: 10px 0;">یان</p>
        <input type="text" id="join-code" placeholder="کۆدێ ژوورێ بنڤیسە" maxlength="4">
        <button class="btn-join" onclick="joinRoom()">بچە ژوورێ 🚪</button>
    </div>

    <div id="lobby-screen" class="hidden">
        <h2 id="lobby-title">چاڤەڕێی یاریزانانین...</h2>
        <p style="color: #aaa; font-size: 14px;">ئەڤی کۆدی بدە هەڤاڵێن خۆ:</p>
        <div class="room-code-box" id="display-room-code">0000</div>
        
        <div class="player-list" id="lobby-players"></div>
        
        <button id="start-game-btn" class="btn-start hidden" onclick="startGame()">دەستپێکرن ▶️</button>
        <p id="waiting-host-msg" class="hidden" style="color: #e67e22; margin-top: 15px;">چاڤەڕێی هۆستی بکە دا یاریێ دەستپێکەت...</p>
    </div>

    <div id="game-screen" class="hidden">
        <h2 style="color: #2ecc71;">پسیارا تە 👁️</h2>
        <p style="color: #aaa; font-size: 13px;">کەس نەزانیت تو چ دبینى!</p>
        
        <div id="my-question" class="question-box"></div>
        
        <input type="text" id="my-answer" placeholder="بەرسڤا خۆ بنڤیسە...">
        <button class="btn-submit" onclick="submitAnswer()">بەرسڤێ فرێدە 📤</button>
    </div>

    <div id="waiting-answers-screen" class="hidden">
        <h2>چاڤەڕێی هەمی یاریزانانین... ⏳</h2>
        <p style="color: #aaa;">هەتا هەمی بەرسڤ نەدەن ئەنجام دیار نابن.</p>
    </div>

    <div id="result-screen" class="hidden">
        <h2 style="color: #2ecc71;">ئەنجامێن دوماهیێ ✅</h2>
        
        <div style="background: #222; padding: 15px; border-radius: 15px; margin-bottom: 20px;">
            <p style="color: #2ecc71; margin-bottom: 5px; font-size: 14px;">پسیارا دروست ئەڤە بوو:</p>
            <div id="final-normal-q" style="font-size: 18px; font-weight: 800;"></div>
        </div>

        <div id="results-list" style="text-align: right; max-height: 250px; overflow-y: auto;"></div>
        
        <button id="restart-btn" class="btn-create hidden" style="margin-top: 20px;" onclick="restartGame()">گەڕەکەکا نوی 🔄</button>
        <p id="waiting-restart-msg" class="hidden" style="color: #aaa; margin-top: 15px;">چاڤەڕێی هۆستی بە بۆ یاریەکا نوی...</p>
    </div>

</div>

<script>
    // کۆمەکا مەزن یا پسیاران ل سەر داخوازیا تە
    const questionsDB = [
        { n: "د پاشەڕۆژێ دا تە دڤێت چەند زارۆک هەبن؟", i: "د پاشەڕۆژێ دا تە دڤێت چەند سەیارە هەبن؟" },
        { n: "د ڕۆژێ دا چەند دەمژمێران دنڤی؟", i: "د ڕۆژێ دا چەند دەمژمێران مۆبایلێ بکار دئینی؟" },
        { n: "نمرەیا پێلاڤا تە چەندە؟", i: "تەمەنێ تە چەندە؟" },
        { n: "هەیڤا ژدایکبوونا تە چەندە؟", i: "ژمارەیا تە یا دڵخواز چەندە؟" },
        { n: "باڵایێ تە چەندە ب سانتیمەتر؟", i: "کێشا تە چەندە ب کیلۆگرام؟" },
        { n: "حەز دکەی چەند پارە د بەنکێ دا هەبن؟", i: "حەز دکەی قەرێن تە چەند بن؟" },
        { n: "د حەفتیێ دا چەند ڕۆژان دەرکەڤی ژ مال؟", i: "د مانگێ دا چەند جاران دچییە خارنگەهێ؟" },
        { n: "خۆشترین خوارن ل دەف تە چییە؟", i: "نەخۆشترین خوارن ل دەف تە چییە؟" },
        { n: "پتر حەز ل چا دکەی یان قەهوێ؟", i: "پتر حەز ل شەربەتێ دکەی یان کۆلایێ؟" },
        { n: "پتر حەز ل گۆشتێ سۆر دکەی یان مریشکێ؟", i: "پتر حەز ل ماسیێ دکەی یان مریشکێ؟" },
        { n: "پتر حەز ل شیرینیێ دکەی یان سووریێ؟", i: "پتر حەز ل ترشیێ دکەی یان تیژیێ؟" },
        { n: "حەز ل چ ڕەنگ دکەی بۆ جلوبەرگان؟", i: "حەز ل چ ڕەنگ دکەی بۆ سەیارێ؟" },
        { n: "ڕەنگێ چاڤێن تە چییە؟", i: "ڕەنگێ پرچا تە چییە؟" },
        { n: "خۆشترین وەرزێ ساڵێ چییە؟", i: "نەخۆشترین وەرزێ ساڵێ چییە؟" },
        { n: "پتر حەز ل هاڤینێ دکەی یان زڤستانێ؟", i: "پتر حەز ل بهارێ دکەی یان پایزێ؟" },
        { n: "حەز دکەی گەشتێ بۆ چ وەڵات بکەی؟", i: "حەز دکەی ل چ وەڵات بژی؟" },
        { n: "پتر حەز ل چیایان دکەی یان دەریایێ؟", i: "پتر حەز ل باژێڕی دکەی یان گوندان؟" },
        { n: "حەز ل چ ئاژەڵ دکەی؟", i: "ژ چ ئاژەڵ دترسی؟" },
        { n: "حەز ل چ جۆرێ سەیاران دکەی؟", i: "حەز ل چ جۆرێ مۆبایلان دکەی؟" },
        { n: "حەز دکەی چەند دەمژمێران کار بکەی؟", i: "حەز دکەی چەند دەمژمێران یاریان بکەی؟" },
        { n: "پەیڤەکێ بێژە بۆ وەسفکرنا دایکێ؟", i: "پەیڤەکێ بێژە بۆ وەسفکرنا باڤی؟" }
    ];

    let myRole = ""; 
    let myName = "";
    
    // لیستەکا نوی بۆ پسیارێن بەردەست کو دوبارە نەبن
    let availableQuestions = [...questionsDB]; 

    let roomData = {
        code: "",
        players: [],
        pair: null,
        imposterIndex: -1,
        answers: []
    };

    function showScreen(id) {
        ['home-screen', 'lobby-screen', 'game-screen', 'waiting-answers-screen', 'result-screen'].forEach(s => {
            document.getElementById(s).classList.add('hidden');
        });
        document.getElementById(id).classList.remove('hidden');
    }

    function createRoom() {
        myName = document.getElementById('my-name').value.trim();
        if(!myName) return alert("هیڤییە ناڤێ خۆ بنڤیسە!");
        
        myRole = "host";
        roomData.code = Math.floor(1000 + Math.random() * 9000).toString(); 
        roomData.players = [{ name: myName, role: 'host' }];
        
        // یاریزانێن تێستێ بۆ تەجروبێ (پاشێ دێ ڤان ڕاکەین دەمێ ب ڕاستی گرێدەی)
        setTimeout(() => { roomData.players.push({name: "ئەحمەد", role: 'player'}); updateLobbyUI(); }, 2000);
        setTimeout(() => { roomData.players.push({name: "دلوڤان", role: 'player'}); updateLobbyUI(); }, 4000);
        
        document.getElementById('display-room-code').innerText = roomData.code;
        document.getElementById('start-game-btn').classList.remove('hidden');
        updateLobbyUI();
        showScreen('lobby-screen');
    }

    function joinRoom() {
        myName = document.getElementById('my-name').value.trim();
        const code = document.getElementById('join-code').value.trim();
        if(!myName || !code) return alert("ناڤ و کۆدی بنڤیسە!");
        
        myRole = "player";
        document.getElementById('display-room-code').innerText = code;
        document.getElementById('waiting-host-msg').classList.remove('hidden');
        
        roomData.players.push({ name: myName, role: 'player' });
        updateLobbyUI();
        showScreen('lobby-screen');
    }

    function updateLobbyUI() {
        document.getElementById('lobby-players').innerHTML = roomData.players.map(p => 
            `<div class="player-item">👤 ${p.name} ${p.role === 'host' ? '👑' : ''}</div>`
        ).join('');
    }

    function startGame() {
        if(roomData.players.length < 3) return alert("پێدڤییە ل کێماتی 3 یاریزان هەبن!");
        
        // لۆژیکا نەدوبارەبوونا پسیاران
        if (availableQuestions.length === 0) {
            alert("هەمی پسیار خلاس بوون! دێ ژ نوی پسیاران تێکەل کەینەڤە.");
            availableQuestions = [...questionsDB]; // ژ نوی پسیاران تژی دکەتەڤە
        }
        
        const randomIndex = Math.floor(Math.random() * availableQuestions.length);
        roomData.pair = availableQuestions[randomIndex];
        availableQuestions.splice(randomIndex, 1); // پسیارێ ژ لیستێ دبەت دا دوبارە نەبیت
        
        roomData.imposterIndex = Math.floor(Math.random() * roomData.players.length);
        roomData.answers = [];

        displayQuestion();
    }

    function displayQuestion() {
        showScreen('game-screen');
        
        const myIndex = roomData.players.findIndex(p => p.name === myName);
        const amIImposter = (myIndex === roomData.imposterIndex);
        
        document.getElementById('my-question').innerText = amIImposter ? roomData.pair.i : roomData.pair.n;
        document.getElementById('my-answer').value = "";
    }

    function submitAnswer() {
        const ans = document.getElementById('my-answer').value.trim() || "بێ بەرسڤ";
        const myIndex = roomData.players.findIndex(p => p.name === myName);
        
        roomData.answers.push({
            name: myName,
            ans: ans,
            isImp: (myIndex === roomData.imposterIndex)
        });

        showScreen('waiting-answers-screen');

        // بەرسڤێن تێستێ بۆ ئەزموونێ
        setTimeout(() => {
            roomData.players.forEach((p, i) => {
                if(p.name !== myName) {
                    roomData.answers.push({ name: p.name, ans: "بەرسڤا وان", isImp: (i === roomData.imposterIndex) });
                }
            });
            showFinalResults();
        }, 3000);
    }

    function showFinalResults() {
        showScreen('result-screen');
        
        document.getElementById('final-normal-q').innerText = roomData.pair.n;

        document.getElementById('results-list').innerHTML = roomData.answers.map(a => `
            <div class="result-item">
                <span style="color: #aaa; font-size: 13px;">${a.name}:</span>
                <div style="font-size: 18px; font-weight: 700; color: white;">
                    ${a.ans} ${a.isImp ? '<span style="color:#e74c3c; font-size:14px;">(خائین بوو 🕵️‍♂️)</span>' : ''}
                </div>
            </div>
        `).join('');

        if(myRole === 'host') {
            document.getElementById('restart-btn').classList.remove('hidden');
        } else {
            document.getElementById('waiting-restart-msg').classList.remove('hidden');
        }
    }

    function restartGame() {
        document.getElementById('restart-btn').classList.add('hidden');
        document.getElementById('waiting-restart-msg').classList.add('hidden');
        startGame();
    }
</script>

</body>
</html>
