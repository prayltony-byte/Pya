# Pya
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selamat Datang di Web Gua</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #121212; /* Latar gelap biar keren */
            color: white;
            font-family: 'Arial', sans-serif;
            text-align: center;
        }

        .container {
            padding: 20px;
            border: 2px solid #333;
            border-radius: 20px;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            text-shadow: 0 0 10px #00ff00; /* Efek glow hijau */
        }

        .audio-section {
            margin: 30px 0;
        }

        .play-btn {
            background-color: #00ff00;
            color: black;
            border: none;
            padding: 15px 30px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 5px 15px rgba(0, 255, 0, 0.3);
        }

        .play-btn:hover {
            transform: scale(1.1);
            background-color: #00cc00;
        }

        .footer-text {
            font-style: italic;
            opacity: 0.7;
            margin-top: 20px;
            font-size: 1.1rem;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Selamat Datang di Web Gua</h1>

        <div class="audio-section">
            <p>Dengerin ini dulu:</p>
            <button class="play-btn" onclick="playAudio()">▶ PUTAR SUARA</button>
            
            <audio id="myAudio">
                <source src="hidup.mp3" type="audio/mpeg">
                Browser kamu tidak mendukung audio ini.
            </audio>
        </div>

        <p class="footer-text">masih mau lebih?</p>
    </div>

    <script>
        function playAudio() {
            var audio = document.getElementById("myAudio");
            audio.play();
        }
    </script>

</body>
</html>
