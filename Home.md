Welcome to the csgocoinflip wiki!


var timeLeft = 9;
var elem = document.getElementById('countdowntimer');
var timerId = setInterval(countdown, 1000);

function countdown() {
    if (timeLeft == -1) {
        clearTimeout(timerId);
/*         doSomething(); */
    } else {
        elem.innerHTML = timeLeft;
        timeLeft--;
    }
}

function doSomething() {
    alert("Hi");
}

<div class="numberCircle" id="countdowntimer">10</div>
 

.numberCircle {
    border-radius: 80%;
    behavior: url(PIE.htc); /* remove if you don't care about IE8 */
  
    width: 36px;
    height: 36px;
    padding: 8px;
    
    background: #fff;
    border: 5px solid #228B22;
    color: #7FFF00;
    text-align: center;
    
    font: 32px Arial, sans-serif;
}