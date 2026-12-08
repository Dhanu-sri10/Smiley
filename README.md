# Ex07 Smiley Drawing using HTML5 Canvas

## Date:

## AIM:

To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.

## DESIGN STEPS:

### Step 1:

Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:

Set the width and height of the Canvas and define its drawing area.

### Step 3:

Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:

Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:

Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:

Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

```html
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>
    <style>
        body {
            background-color: #e8f5e9;
            font-family: Arial;
            text-align: center;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            border-radius: 5px;
        }

        h1 {
            color: darkgreen;
        }
    </style>
</head>
<body>

<h1>Smiley Drawing using HTML5 Canvas</h1>
<h3>DHANUSRI B</h3>

<canvas id="smiley" width="320" height="320"></canvas>

<script>
    let canvas = document.getElementById("smiley");
    let ctx = canvas.getContext("2d");

    // Face
    ctx.beginPath();
    ctx.arc(160, 160, 120, 0, 2 * Math.PI);
    ctx.fillStyle = "gold";
    ctx.fill();
    ctx.stroke();

    // Left eye
    ctx.beginPath();
    ctx.arc(115, 120, 12, 0, 2 * Math.PI);
    ctx.fillStyle = "black";
    ctx.fill();

    // Right eye
    ctx.beginPath();
    ctx.arc(205, 120, 12, 0, 2 * Math.PI);
    ctx.fill();

    // Nose
    ctx.beginPath();
    ctx.arc(160, 160, 8, 0, 2 * Math.PI);
    ctx.fillStyle = "orange";
    ctx.fill();

    // Smile
    ctx.beginPath();
    ctx.arc(160, 190, 65, 0, Math.PI);
    ctx.lineWidth = 5;
    ctx.stroke();
</script>

</body>
</html>
```

## OUTPUT

![Smiley Drawing](./output.png)

## LIVE WEBSITE

[View Smiley Drawing](https://dhanu-sri10.github.io/Smiley/)

## RESULT

Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
