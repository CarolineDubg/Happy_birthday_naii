<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HBD Naii Sayang</title>
    <style>
        body {
            background: linear-gradient(to bottom, #e3f2fd, #bbdefb);
            text-align: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #1565c0;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }
        .container {
            background: rgba(255, 255, 255, 0.9);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 350px;
        }
        .cake-img {
            width: 100%;
            border-radius: 15px;
            margin-bottom: 20px;
        }
        h1 { font-size: 1.5rem; margin-bottom: 10px; }
        p { font-size: 1rem; line-height: 1.6; margin-bottom: 20px; }
        .play-btn {
            background-color: #1e88e5;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <div class="container">
        <img src="https://m.media-amazon.com/images/I/718yGk8Z6RL._AC_UF1000,1000_QL80_.jpg" alt="Blue Cake" class="cake-img">
        
        <h1>Happy Birthday Nai 🎉</h1>
        
        <p>"Happy birthday nai pacar ayato, panjang umur dan cepat sembuh, aku sayang kamu, semoga apapun yg kamu mau tercapai ya sayang."</p>

        <button class="play-btn" id="btnMusik" onclick="playMusic()">Putar Musik 🎵</button>

        <audio id="hbdMusic" loop>
            <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
        </audio>
    </div>

    <script>
        function playMusic() {
            var music = document.getElementById("hbdMusic");
            var btn = document.getElementById("btnMusik");
            if (music.paused) {
                music.play().catch(e => alert("Klik sekali lagi untuk putar musik!"));
                btn.innerHTML = "Matikan Musik 🔇";
            } else {
                music.pause();
                btn.innerHTML = "Putar Musik 🎵";
            }
        }
    </script>
</body>
</html>
