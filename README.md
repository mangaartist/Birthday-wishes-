# Birthday-wishes-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday!</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --maroon: #800000;
            --gold: #ffd700;
            --soft-pink: #ffb6c1;
        }

        body {
            background-color: var(--maroon);
            color: white;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            overflow-x: hidden;
        }

        header {
            text-align: center;
            margin-top: 30px;
            animation: fadeInDown 1.5s ease;
        }

        h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .camera-icon {
            font-size: 2.5rem;
            color: var(--gold);
            margin-bottom: 20px;
        }

        /* Hearts Container */
        .hearts-container {
            display: flex;
            gap: 20px;
            margin: 40px 0;
            flex-wrap: wrap;
            justify-content: center;
        }

        .heart {
            font-size: 3rem;
            color: var(--soft-pink);
            cursor: pointer;
            transition: transform 0.3s ease, color 0.3s ease;
            filter: drop-shadow(0 0 5px rgba(255,182,193,0.5));
        }

        .heart:hover {
            transform: scale(1.2);
            color: #ff69b4;
        }

        /* Photo Display Area */
        #photo-display {
            width: 300px;
            height: 300px;
            border: 5px solid var(--gold);
            border-radius: 15px;
            margin-bottom: 30px;
            display: none;
            background-size: cover;
            background-position: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            animation: zoomIn 0.5s ease;
        }

        /* Message Button */
        #reveal-btn {
            background-color: var(--gold);
            color: var(--maroon);
            border: none;
            padding: 15px 30px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            display: none;
        }

        #reveal-btn:hover {
            transform: translateY(-3px);
            background-color: white;
        }

        /* Final Message Box */
        #final-message {
            max-width: 600px;
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            margin-top: 30px;
            line-height: 1.6;
            text-align: center;
            display: none;
            animation: fadeInUp 1s ease;
            border: 1px solid rgba(255,255,255,0.2);
        }

        /* Animations */
        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes zoomIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }
    </style>
</head>
<body>

    <header>
        <div class="camera-icon"><i class="fas fa-camera-retro"></i></div>
        <h1>Happy Birthday!</h1>
        <p>Click the hearts to unlock memories...</p>
    </header>

    <div class="hearts-container">
        <i class="fas fa-heart heart" onclick="showPhoto(0)"></i>
        <i class="fas fa-heart heart" onclick="showPhoto(1)"></i>
        <i class="fas fa-heart heart" onclick="showPhoto(2)"></i>
        <i class="fas fa-heart heart" onclick="showPhoto(3)"></i>
        <i class="fas fa-heart heart" onclick="showPhoto(4)"></i>
    </div>

    <div id="photo-display"></div>

    <button id="reveal-btn" onclick="showMessage()">Read My Heart 💌</button>

    <div id="final-message">
        <h2>To Someone Special,</h2>
        <p>
            They say life is measured not by the breaths we take, but by the moments that take our breath away. 
            Looking through these memories, I realize how many of those moments I owe to you. 
            Thank you for being the light in my world and for filling every day with your incredible energy.
        </p>
        <p>
            On your special day, I wish you nothing but the same happiness you give to everyone else. 
            May your year be as beautiful, kind, and wonderful as your soul is. 
            Happy Birthday!
        </p>
    </div>

    <script>
        // Array of photo URLs - Replace these with your own links!
        const photos = [
            "https://images.unsplash.com/photo-1530103862676-fa8c9d34bb34?w=500",
            "https://images.unsplash.com/photo-1464349153735-7db50ed83c84?w=500",
            "https://images.unsplash.com/photo-1513151233558-d860c5398176?w=500",
            "https://images.unsplash.com/photo-1527529482837-4698179dc6ce?w=500",
            "https://images.unsplash.com/photo-1504196606672-aef5c9cefc92?w=500"
        ];

        let clickedHearts = new Set();

        function showPhoto(index) {
            const display = document.getElementById('photo-display');
            display.style.display = 'block';
            display.style.backgroundImage = `url('${photos[index]}')`;
            
            // Track which hearts have been clicked
            clickedHearts.add(index);

            // If all 5 hearts have been clicked, show the message button
            if (clickedHearts.size === 5) {
                document.getElementById('reveal-btn').style.display = 'block';
            }

            // Scroll to the photo
            display.scrollIntoView({ behavior: 'smooth' });
        }

        function showMessage() {
            const msg = document.getElementById('final-message');
            msg.style.display = 'block';
            msg.scrollIntoView({ behavior: 'smooth' });
            
            // Celebration effect: change button text
            document.getElementById('reveal-btn').innerText = "I Love You!";
        }
    </script>
</body>
</html>
