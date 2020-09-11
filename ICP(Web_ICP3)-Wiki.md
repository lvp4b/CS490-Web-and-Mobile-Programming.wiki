## Overview
This project covers the basics of JavaScript and Bootstrap with RWD (Responsive Web Design)

* Download [Bootstrap](https://getbootstrap.com/) or inlude Boostrap from a CDN

## Task 1 (JavaScript)
### For task 1, create the game called Rock-Paper-Scissor
* Implement Rock-Paper-Scissors using JavaScript
* Design a basic UI
* Optional: 
          * Use a random number generator to determine CPU/Player 2's outcome
          * Conditional statements to build application

## Task 2 (Bootstrap with RWD)
### For task 2, replicate similar page to given mockup (images and words of your choice)
* Download given file and follow TODO instructions in input file.
* Implement RWD and check for responsiveness (screen size increases or decreases)

## Github Repository
https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP3

## Screenshot

### Task 1
<img src="https://i.imgur.com/7u63WjO.png" width=75%>
<img src="https://i.imgur.com/XKz1Dtq.png" width=75%>
<img src="https://i.imgur.com/0H9R2SK.png" width=75%>

### Code Snippets
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP3/Source/Task%201

```
let score = 0;
let cpu_score = 0;

const onclick = ({currentTarget}) => {
    const player = currentTarget.id;

    // returns a random integer from 0 to 2
    const cpu = ["rock", "paper", "scissor"][Math.floor(Math.random() * 3)];

    const winsAgainst = {rock: "scissor", paper: "rock", scissor: "paper"};

    document.getElementById("cpu_option").src = `images/${cpu}.png`;

    // updates score
    if (player === cpu) {
    } else if (winsAgainst[player] === cpu) {
        score++;
    } else {
        cpu_score++;
    }

    document.getElementById("option").src = `images/${currentTarget.id}.png`;
    document.getElementById("score").innerText = score.toString();
    document.getElementById("cpu_score").innerText = cpu_score.toString();

    // reset
    setTimeout(()=>{
        document.getElementById("option").src = "images/rocking.gif";
        document.getElementById("cpu_option").src = "images/rocking.gif";
    }, 1500);
};

["rock", "paper", "scissor"].forEach(id => document.getElementById(id).addEventListener("click", onclick));

```

## Task 2
<img src="https://i.imgur.com/r1YzLgL.png" width="75%">
<img src="https://i.imgur.com/YrkpMU2.png" width="30%">
<img src="https://i.imgur.com/at7AVx0.png" width="75%">

### Code Snippets
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Web_ICP3/Source/Task%202

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

* Use of container, row and column
```
<div class="row">
        <div class="col">
            <div class="text">
                <img src="images/app1.jpg" width="555" height="300">
                <h3>Weather Station</h3>
                <p><a href="https://github.com/lvp4b/CS490/wiki/Weather-Station-Wiki">https://github.com/lvp4b/CS490/wiki/Weather-Station-Wik</a></p>
            </div>
        </div>
        <div class="col">
            <div class="text">
                <img src="images/app2.png" width="555" height="300">
                <h3>Audio Detection (ML Model)</h3>
                <p><a href="https://github.com/lvp4b/CS490/wiki/Audio-Detection-using-ML-model">https://github.com/lvp4b/CS490/wiki/Audio-Detection-using-ML-model</a></p>
            </div>
        </div>
        <div class="col">
            <div class="text">
                <img src="images/app3.png" width="555" height="300">
                <h3>Traffic Light Sensor</h3>
                <p><a href="https://github.com/lvp4b/CS490/wiki/Traffic-Light-Wiki">https://github.com/lvp4b/CS490/wiki/Traffic-Light-Wiki</a></p>
            </div>
        </div>
        <div class="col">
            <div class="text">
                <img src="images/app4.jpg" width="555" height="300">
                <h3>Ultrasonic Sensor</h3>
                <p><a href="https://github.com/lvp4b/CS490/wiki/Ultrasonic-Sensor-Wiki">https://github.com/lvp4b/CS490/wiki/Ultrasonic-Sensor-Wiki</a></p>
            </div>
        </div>
    </div>
```

## References and Links
* https://en.wikipedia.org/wiki/Rock_paper_scissors
* https://fonts.google.com/
* https://www.jetbrains.com/webstorm/
* Task 2 source code provided by lesson
* Image : [https://pixabay.com/vectors/rock-paper-scissors-game-roshambo-156171/](https://pixabay.com/vectors/rock-paper-scissors-game-roshambo-156171/)