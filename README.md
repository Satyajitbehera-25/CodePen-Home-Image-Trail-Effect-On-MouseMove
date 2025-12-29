<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>cosmos</title>
  <style>
    :root {
  --bg: #0c0c0c;
  --border: #303030;
  --color: #7e7e7e;
}

html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  background: var(--bg);
}

h1 {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  font-family: "Acid Grotesk";
  font-weight: 500;
  color: #fff;
  text-transform: uppercase;
  font-size: 30px;
  margin: 0;
}

.container {
  position: absolute;
  top: 0;
  height: 100vh;
  width: 100vw;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.cosmos {
  position: absolute;
  width: 80px;
  height: 150px;
}

.cosmos-item {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--color);
  animation: fall-and-disapper 5s infinite ease-in-out;
  transform-origin: bottom;
  transform: scale(0);
}

.cosmos-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@keyframes fall-and-disapper {
  0% {
    opacity: 0;
    top: 0;
    left: 0;
    transform: scale(1);
  }

  25% {
    opacity: 1;
    transform: scale(1);
  }

  50% {
    top: -200px;
    transform: scale(1);
  }
  100% {
    top: -150px;
    left: -300px;
    transform: scale(0);
  }
}

  </style>
  </head>
  <body>
    <h1>Cosmic<sup>®</sup></h1>
    <div class="container">
      <div class="cosmos">
        <div class="cosmos-item">
          <img src="./images/img1.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img2.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img3.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img4.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img5.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img6.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img7.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img8.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img9.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img10.jpg" alt="" />
        </div>
      </div>
      <div class="cosmos">
        <div class="cosmos-item">
          <img src="./images/img11.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img12.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img13.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img14.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img15.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img16.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img17.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img18.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img19.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img20.jpg" alt="" />
        </div>
      </div>

      <div class="cosmos">
        <div class="cosmos-item">
          <img src="./images/img10.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img9.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img8.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img7.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img6.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img5.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img4.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img3.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img2.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img1.jpg" alt="" />
        </div>
      </div>

      <div class="cosmos">
        <div class="cosmos-item">
          <img src="./images/img20.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img19.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img18.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img17.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img16.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img15.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img14.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img13.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img12.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img11.jpg" alt="" />
        </div>
      </div>

      <div class="cosmos">
        <div class="cosmos-item">
          <img src="./images/img11.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img12.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img13.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img14.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img15.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img16.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img17.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img18.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img19.jpg" alt="" />
        </div>
        <div class="cosmos-item">
          <img src="./images/img20.jpg" alt="" />
        </div>
      </div>
    </div>
    <script>
      window.onload = function () {
        let cosmos = document.querySelectorAll(".cosmos");
        let total = cosmos.length;
        let container = document.querySelector(".container");

        for (let i = 0; i < total; i++) {
          let angle = (360 / total) * i;
          let transform = `rotate(${angle}deg) translate(55vh)`;
          cosmos[i].style.transform = transform;
          let cosmosItems = cosmos[i].querySelectorAll(".cosmos-item");

          for (let j = 0; j < cosmosItems.length; j++) {
            cosmosItems[j].style.animationDelay = `${j * 0.5}s`;
          }
        }
      };
    </script>
  </body>
</html>
# CodePen-Home-Image-Trail-Effect-On-MouseMove
![img2](https://github.com/user-attachments/assets/d72f1156-7785-495c-a7ff-3de4f69fe825)
