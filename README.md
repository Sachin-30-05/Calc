# Ex.06 Design of a Standard Calculator
## Date:26/11/2026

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
<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
</head>
<body>

<h2>Simple Calculator</h2>

<table border="1">
    <tr>
        <td colspan="4">
            <input type="text" id="display">
        </td>
    </tr>

    <tr>
        <td><button onclick="add('7')">7</button></td>
        <td><button onclick="add('8')">8</button></td>
        <td><button onclick="add('9')">9</button></td>
        <td><button onclick="add('/')">/</button></td>
    </tr>

    <tr>
        <td><button onclick="add('4')">4</button></td>
        <td><button onclick="add('5')">5</button></td>
        <td><button onclick="add('6')">6</button></td>
        <td><button onclick="add('*')">*</button></td>
    </tr>

    <tr>
        <td><button onclick="add('1')">1</button></td>
        <td><button onclick="add('2')">2</button></td>
        <td><button onclick="add('3')">3</button></td>
        <td><button onclick="add('-')">-</button></td>
    </tr>

    <tr>
        <td><button onclick="add('0')">0</button></td>
        <td><button onclick="add('.')">.</button></td>
        <td><button onclick="calculate()">=</button></td>
        <td><button onclick="add('+')">+</button></td>
    </tr>

    <tr>
        <td colspan="4">
            <button onclick="clearDisplay()">Clear</button>
        </td>
    </tr>
</table>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function calculate() {
        let exp = document.getElementById("display").value;
        document.getElementById("display").value = eval(exp);
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }
</script>

</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-10 221146.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
