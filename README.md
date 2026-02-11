<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Be My Valentine? ❤️</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: #ffeef2;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            text-align: center;
        }

        #container {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            max-width: 400px;
            width: 90%;
            transition: all 0.5s ease;
        }

        h1 {
            color: #d63384;
            font-size: 1.8rem;
            margin-bottom: 1rem;
        }

        img {
            width: 250px;
            height: 250px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 1.5rem;
        }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 10px;
        }

        button {
            padding: 12px 25px;
            font-size: 1rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }

        #yesBtn:hover {
            transform: scale(1.1);
            background-color: #ff0033;
        }

        #noBtn {
            background-color: #adb5bd;
            color: white;
            position: absolute; /* Needed for the jumping logic */
            transition: 0.1s ease;
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body>

    <div id="container">
        <div id="question-ui">
            <h1 id="headline">Will you be my Valentine?</h1>
            <img id="main-gif" src="https://media.tenor.com/iz2k_S8vH70AAAAM/puppy-eyes.gif" alt="Please?">
            <div class="buttons">
                <button id="yesBtn">Yes!</button>
                <button id="noBtn">No</button>
            </div>
        </div>

        <div id="celebration-ui" class="hidden">
            <h1>Yay! I knew it! ❤️</h1>
            <img src="https://media.tenor.com/gU_f_5vU68AAAAAM/milk-and-mocha-bear-couple.gif" alt="Success!">
            <p style="color: #ff4d6d; font-weight: bold;">See you on the 14th!</p>
        </div>
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const questionUi = document.getElementById('question-ui');
        const celebrationUi = document.getElementById('celebration-ui');

        // Logic to make the No button jump
        const moveButton = () => {
            // Calculate random positions within the visible window
            // Subtracting button dimensions so it doesn't go off-screen
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            
            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;
        };

        // Trigger on both hover (desktop) and touch (mobile)
        noBtn.addEventListener('mouseover', moveButton);
        noBtn.addEventListener('touchstart', (e) => {
            e.preventDefault(); // Prevents accidental clicking on mobile
            moveButton();
        });

        // Yes Button Logic
        yesBtn.addEventListener('click', () => {
            questionUi.classList.add('hidden');
            celebrationUi.classList.remove('hidden');
            
            // Add some confetti if you want to be extra
            document.body.style.backgroundColor = "#ffc8dd";
        });
    </script>
</body>
</html>
