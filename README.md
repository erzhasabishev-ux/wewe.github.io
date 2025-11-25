<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Soda Motivation</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      text-align: center;
      overflow: hidden;
    }
    #bottle {
      width: 150px;
      transition: transform 0.1s;
      cursor: grab;
      z-index: 2;
    }
    #message {
      position: absolute;
      top: 20%;
      font-size: 28px;
      font-weight: bold;
      color: #fff;
      text-shadow: 2px 2px 5px rgba(0,0,0,0.5);
      display: none;
      animation: fadeUp 2s ease-out forwards;
      z-index: 3;
    }
    @keyframes fadeUp {
      0% {opacity: 0; transform: translateY(20px);}
      50% {opacity: 1; transform: translateY(-20px);}
      100% {opacity: 0; transform: translateY(-150px);}
    }
    .sparkle {
      position: absolute;
      width: 12px;
      height: 12px;
      background: radial-gradient(circle, #fff, #ff0);
      border-radius: 50%;
      animation: sparkleAnim 1.2s linear forwards;
      z-index: 1;
    }
    @keyframes sparkleAnim {
      0% {opacity: 1; transform: translateY(0) scale(1);}
      100% {opacity: 0; transform: translateY(-250px) scale(0.5);}
    }
  </style>
</head>
<body>
  <!-- Base64 image of soda bottle -->
  <img id="bottle" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAABO0lEQVRYR+2WwQ3CMAxFf7tEq4wgsHDoBRsjk0NkGxqSY2d3cTVi7CMnvDJQpSbt9+JfI5TDgKQklL58Il4GgDgFxZ5UAWBWqAqJYik6R90hJ0QhKMYQExLPtG4VxJ9pX7wiQb2L1HOuzQgwY+ZPoOxC+G6i7o2QCYfC7Ai4Zy+1IY2XU4FGIZ8NmDAfZ6m9bdjRAdcJsy4fH2PoP2FmYEF5X34x5XUHa9AbU9Nw7q0nDW7wDArzX5XME7Kuh8DOh/o9jlSjXx0Y7l5JzqQAAAAASUVORK5CYII=" alt="Bottle" />
  <div id="message"></div>
  <audio id="popSound" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>

  <script>
    let shakeIntensity = 0;
    const bottle = document.getElementById("bottle");
    const message = document.getElementById("message");
    const popSound = document.getElementById("popSound");

    const motivations = [
      "You can do it!",
      "Never give up!",
      "Today is your day!",
      "Keep pushing!",
      "You are stronger than you think!"
    ];

    function createSparkle() {
      const sparkle = document.createElement('div');
      sparkle.className = 'sparkle';
      sparkle.style.left = Math.random() * window.innerWidth + 'px';
      sparkle.style.top = bottle.offsetTop + 'px';
      document.body.appendChild(sparkle);
      setTimeout(() => document.body.removeChild(sparkle), 1200);
    }

    if (window.DeviceMotionEvent) {
      window.addEventListener("devicemotion", (event) => {
        const total = Math.abs(event.acceleration.x || 0) + Math.abs(event.acceleration.y || 0) + Math.abs(event.acceleration.z || 0);

        if (total > 25) {
          shakeIntensity += total;
          bottle.style.transform = `rotate(${(Math.random() - 0.5) * 30}deg)`;
        }

        if (shakeIntensity > 300) {
          // Show explosion animation
          bottle.style.transform = 'scale(0.8) rotate(20deg)';
          message.style.display = "block";
          message.textContent = motivations[Math.floor(Math.random() * motivations.length)];
          popSound.play();
          for (let i = 0; i < 40; i++) createSparkle();
          shakeIntensity = 0;
          setTimeout(() => {
            message.style.display = "none";
            bottle.style.transform = `rotate(0deg) scale(1)`;
          }, 2500);
        }
      });
    } else {
      alert("Your device does not support motion tracking.");
    }
  </script>
</body>
</html>
