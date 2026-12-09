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
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="style.css">
 </head>
 <body>

    <div class="calculator">
        <h2><i>My Calculator</i></h2>

        <input type="text" id="display" readonly>

        <div class="buttons">
            <button onclick="clearDisplay()">C</button>
            <button onclick="add('/')">/</button>
            <button onclick="add('*')">*</button>
            <button onclick="add('-')">-</button>

            <button onclick="add('7')">7</button>
            <button onclick="add('8')">8</button>
            <button onclick="add('9')">9</button>
            <button onclick="add('+')">+</button>

            <button onclick="add('4')">4</button>
            <button onclick="add('5')">5</button>
            <button onclick="add('6')">6</button>
            <button onclick="add('1')">1</button>

            <button onclick="add('2')">2</button>
            <button onclick="add('3')">3</button>
            <button onclick="add('0')">0</button>
            <button onclick="add('.')">.</button>

            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>

    <footer>
    &copy; A ASHIK BASHA - (26018692)
   </footer>

    <script src="scripts.js"></script>

 </body>
</html>

javascript

let display = document.getElementById("display");

function add(value) {
    display.value = display.value + value;
}

function clearDisplay() {
    display.value = "";
}

function calculate() {
    try {
        display.value = eval(display.value);
    }
    catch {
        display.value = "Error";
    }
}

style.css

body {
    font-family: Arial;
    background-color:lightblue;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.calculator {
    background:linear-gradient(to right, blue, white);
    padding: 20px;
    width: 250px;
    border-radius: 15px;
    text-align: center;
}

input {
    width: 95%;
    height: 40px;
    font-size: 20px;
    margin-bottom: 10px;
    text-align: right;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 45px;
    font-size: 18px;
    cursor: pointer;
}

.equal {
    background-color:  white;
}

footer {
  position: fixed;
    bottom: 0;
  background-color: white;
  color: black;
  text-align: center;
  font-family: "Times New Roman", Georgia, serif;
  font-size: 13px;
  padding: 4px 0;
}

```






## OUTPUT:
![alt text](<Screenshot 2026-12-07 224420.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
