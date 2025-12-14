# Bday-edit
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday!</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;500&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <style>
        /* --- CSS STYLES START --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Poppins', sans-serif;
            padding: 20px;
        }

        .card {
            background: rgba(255, 255, 255, 0.3);
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.18);
            width: 100%;
            max-width: 500px;
            padding: 30px;
            text-align: center;
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3rem;
            color: #fff;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
            margin-bottom: 5px;
        }

        h3 {
            color: #582e87;
            margin-bottom: 20px;
            font-weight: 500;
        }

        /* Slideshow Styling */
        .slideshow-container {
            position: relative;
            max-width: 100%;
            margin: 20px auto;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            border: 4px solid white;
        }

        .mySlides {
            display: none;
        }

        .mySlides img {
            width: 100%;
            height: 300px; /* Fixed height for consistency */
            object-fit: cover; /* Ensures photos don't stretch weirdly */
        }

        /* Next & previous buttons */
        .prev, .next {
            cursor: pointer;
            position: absolute;
            top: 50%;
            width: auto;
            margin-top: -22px;
            padding: 16px;
            color: white;
            font-weight: bold;
            font-size: 18px;
            transition: 0.6s ease;
            border-radius: 0 3px 3px 0;
            user-select: none;
            background-color: rgba(0,0,0,0.3);
        }

        .next {
            right: 0;
            border-radius: 3px 0 0 3px;
        }

        .prev {
            left: 0;
            border-radius: 3px 0 0 3px;
        }

        .prev:hover, .next:hover {
            background-color: rgba(0,0,0,0.8);
        }

        /* Caption text */
        .text {
            color: #f2f2f2;
            font-size: 15px;
            padding: 8px 12px;
            position: absolute;
            bottom: 8px;
            width: 100%;
            text-align: center;
            background: rgba(0,0,0,0.5);
        }

        .message {
            color: #333;
            font-size: 1rem;
            line-height: 1.6;
            margin: 20px 0;
            background: rgba(255,255,255, 0.6);
            padding: 15px;
            border-radius: 10px;
        }

        .btn {
            background: linear-gradient(45deg, #ff9a9e, #fad0c4);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }
        /* --- CSS STYLES END --- */
    </style>
</head>
<body>

    <div class="card">
        <h1 style="color: aqua;"> Happy Birthday Amiraaa !!!</h1>
        <h3> May Allah blesss u abundantly ✨</h3>

        <div class="slideshow-container">
            
            <div class="mySlides fade">
                <img src="image1edit.jpg">
                <div class="text"> The only photo of ur chilhood i had, lol</div>
            </div>

            <div class="mySlides fade">
                <img src="image2edit2.jpg">
                <div class="text"> Ur last Birthday</div>
            </div>

            <div class="mySlides fade">
                <img src="image3.jpg.jpeg">
                <div class="text"> The wedding u went during 11th </div>
            </div>

            <div class="mySlides fade">
                <img src="image4edit.jpg">
                <div class="text">  Yeh bhi wohi wedding ki [White suits You!!]</div>
            </div>

            <div class="mySlides fade">
                <img src="image5edit.JPG">
                <div class="text"> Allen ke woh din!</div>
            </div>

            <div class="mySlides fade">
                <img src="image6edit.jpg">
                <div class="text"> last time ka cafe </div>
            </div>

            <div class="mySlides fade">
                <img src="image7edit.JPG">
                <div class="text"> chudail , lmao [sundar dikhri isme bhi] </div>
            </div>

            <div class="mySlides fade">
                <img src="image8edit.jpg">
                <div class="text"> tere edit ka ek part </div>
            </div>
                
            <div class="mySlides fade">
                <img src="image9.jpg.jpeg">
                <div class="text"> Thankyou for being in my life</div>
            </div>

            <a class="prev" onclick="plusSlides(-1)">&#10094;</a>
            <a class="next" onclick="plusSlides(1)">&#10095;</a>
        </div>
        <p class="message">
            Happy Birthday! I have put together some of your  memories i had here.
            Thank you for being such a supportive, funny, and genuine friend, YOU really mean alot to me.
            Here is to another year of chaos and laughter!
        </p>

        <button onclick="celebrate()" class="btn" id="buton">Make a Wish! 🎂</button>
    </div>

    <script>
        /* --- JAVASCRIPT (JAVA) START --- */
        
        // 1. Slideshow Logic
        let slideIndex = 1;
        showSlides(slideIndex);
        var a=1

        // Next/previous controls
        function plusSlides(n) {
            showSlides(slideIndex += n);
        }

        function showSlides(n) {
            let i;
            let slides = document.getElementsByClassName("mySlides");
            if (n > slides.length) {slideIndex = 1}
            if (n < 1) {slideIndex = slides.length}
            for (i = 0; i < slides.length; i++) {
                slides[i].style.display = "none";
            }
            slides[slideIndex-1].style.display = "block";
        }

        // 2. Auto-Play Slideshow (Optional - uncomment next line to enable)
        // setInterval(() => { plusSlides(1) }, 3000); 

        // 3. Confetti Effect
        function celebrate() {
            var duration = 3000;
            var animationEnd = Date.now() + duration;
            var defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 0 };

            function randomInRange(min, max) {
                return Math.random() * (max - min) + min;
            }

            var interval = setInterval(function() {
                var timeLeft = animationEnd - Date.now();

                if (timeLeft <= 0) {
                    return clearInterval(interval);
                }

                var particleCount = 50 * (timeLeft / duration);
                
                confetti(Object.assign({}, defaults, { 
                    particleCount, 
                    origin: { x: randomInRange(0.1, 0.3), y: Math.random() - 0.2 } 
                }));
                confetti(Object.assign({}, defaults, { 
                    particleCount, 
                    origin: { x: randomInRange(0.7, 0.9), y: Math.random() - 0.2 } 
                }));
            }, 250);
            if (a==1){
            document.getElementById("buton").innerText = `Bol Delhi se kya leke aau tere liye!?`;
        a++}
            else if(a==2){
                document.getElementById("buton").innerText = `Jaldi milte hai and yeah Party chahiye mujhe!!!`;
            
            }

        }
        /* --- JAVASCRIPT END --- */
    </script>
</body>
</html>
