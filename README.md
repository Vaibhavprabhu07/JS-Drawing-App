# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:
# AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

# ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
# PROGRAM
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Drawing Application</title>
</head>
<body style="text-align:center;">
<h2>JavaScript Drawing Application</h2>

<label for="shape">Shape:</label>
<select id="shape">
  <option value="line">Line</option>
  <option value="rect">Rectangle</option>
  <option value="circle">Circle</option>
</select>
<button id="clear">Clear</button>
<br><br>

<canvas id="canvas" width="700" height="400"
        style="border:2px solid black; cursor:crosshair;"></canvas>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const shapeSel = document.getElementById("shape");
let startX = 0, startY = 0;

ctx.lineWidth = 2;
ctx.strokeStyle = "blue";

canvas.addEventListener("mousedown", e => {
  const r = canvas.getBoundingClientRect();
  startX = e.clientX - r.left;
  startY = e.clientY - r.top;
});

canvas.addEventListener("mouseup", e => {
  const r = canvas.getBoundingClientRect();
  const endX = e.clientX - r.left;
  const endY = e.clientY - r.top;
  const shape = shapeSel.value;

  ctx.beginPath();
  if (shape === "line") {
    ctx.moveTo(startX, startY);
    ctx.lineTo(endX, endY);
    ctx.stroke();
  } else if (shape === "rect") {
    ctx.strokeRect(startX, startY, endX - startX, endY - startY);
  } else if (shape === "circle") {
    const radius = Math.hypot(endX - startX, endY - startY);
    ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
    ctx.stroke();
  }
});

document.getElementById("clear").onclick = () =>
  ctx.clearRect(0, 0, canvas.width, canvas.height);
</script>
</body>
</html>
# OUTPUT
<img width="873" height="498" alt="image" src="https://github.com/user-attachments/assets/01ae46c0-f803-4e5d-8c1b-c717a2df5bf1" />

# RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
