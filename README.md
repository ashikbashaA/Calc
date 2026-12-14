# Ex.06 Design of a Standard Calculator
## Date:7/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
index.html

<html>

<head>
    <title> Calculator </title>
    <script src="scripts.js"></script>
    <link href="style.css" rel="stylesheet">
</head>

<body>
    <h3><i>Ashik Basha A(26018692)</i></h3>
    <div class="man">
        <input type="text" id="t1" disabled>
        <br></br>
        <button onclick="AC()">AC</button>
        <button onclick="AppendNumber('1')">1</button>
        <button onclick="AppendNumber('2')">2</button>
        <button onclick="AppendOperator('*')">X</button>
        <br></br>
        <button onclick="AppendNumber('3')">3</button>
        <button onclick="AppendNumber('4')">4</button>
        <button onclick="AppendNumber('5')">5</button>
        <button onclick="AppendOperator('/')">/</button>
        <br></br>
        <button onclick="AppendNumber('6')">6</button>
        <button onclick="AppendNumber('7')">7</button>
        <button onclick="AppendNumber('8')">8</button>
        <button onclick="AppendOperator('+')">+</button>
        <br></br>
        <button onclick="AppendNumber('9')">9</button>
        <button onclick="AppendNumber('0')">0</button>
        <button onclick="AppendOperator('-')">-</button>
        <button onclick="result()">=</button>
    </div>
</body>

</html>



javascript

function AppendNumber(x) {
    document.getElementById('t1').value += x;

}
function AppendOperator(y) {
    document.getElementById('t1').value += y;
}
function AC() {
    document.getElementById('t1').value = " ";
}
function result() {
    var expr = document.getElementById('t1').value;
    document.getElementById('t1').value = eval(expr);
}


style.css

calc.css body {
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
}

.man {

    border: solid black;
    border-width: 6px;
    border-radius: 30px;
    padding: 30px;
    width: 260px;
    text-align: center;

}

```
## OUTPUT:
![alt text](<Screenshot 2026-12-14 145725.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
