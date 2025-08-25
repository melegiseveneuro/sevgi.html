# sevgi.html
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>Beni Seviyor musun?</title>
  <style>
    body {
      font-family: 'Comic Sans MS', cursive, sans-serif;
      text-align: center;
      height: 100vh;
      margin: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      background-image: url('https://upload.wikimedia.org/wikipedia/en/3/33/Hello_Kitty.svg'); 
      background-size: cover;
      background-repeat: no-repeat;
      background-position: center;
    }
    h1 {
      color: #fff;
      font-size: 40px;
      margin-bottom: 50px;
      text-shadow: 2px 2px 5px #ff4da6;
    }
    button {
      font-size: 20px;
      padding: 15px 35px;
      margin: 20px;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }
    #seviyor {
      background-color: #ff4da6;
      color: white;
    }
    #sevmiyor {
      background-color: #444;
      color: white;
    }
    .particle {
      position: absolute;
      font-size: 20px;
      animation: float 5s linear forwards;
      pointer-events: none;
    }
    @keyframes float {
      0% { transform: translateY(0) rotate(0deg); opacity: 1; }
      100% { transform: translateY(-800px) rotate(360deg); opacity: 0; }
    }
  </style>
</head>
<body>
  <h1>Beni seviyor musun Aşkım? ❤️</h1>
  <button id="seviyor">Evet Seviyorum</button>
  <button id="sevmiyor">Hayır Sevmiyorum</button>

  <script>
    const seviyorBtn = document.getElementById("seviyor");
    const sevmiyorBtn = document.getElementById("sevmiyor");

    sevmiyorBtn.addEventListener("click", () => {
      let currentSize = parseInt(window.getComputedStyle(seviyorBtn).fontSize);
      seviyorBtn.style.fontSize = (currentSize + 10) + "px";
    });

    seviyorBtn.addEventListener("click", () => {
      alert("Bende seni çooook seviyorum ❤️😍💖");
      createParticles();
    });

    function createParticles() {
      setInterval(() => {
        const particle = document.createElement("div");
        particle.classList.add("particle");

        const colors = ["#ff4da6","#ffb6c1","#ff69b4","#ff1493","#ff66cc"];
        const shapes = ["💖","💘","💝","💗","💞"];
        particle.innerHTML = shapes[Math.floor(Math.random() * shapes.length)];
        particle.style.color = colors[Math.floor(Math.random() * colors.length)];
        particle.style.left = Math.random() * window.innerWidth + "px";
        particle.style.bottom = "0px";
        particle.style.fontSize = (Math.random() * 30 + 20) + "px";

        document.body.appendChild(particle);

        setTimeout(() => {
          particle.remove();
        }, 5000);
      }, 150);
    }
  </script>
</body>
</html>
