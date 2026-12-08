# Ex07 Smiley Drawing using HTML5 Canvas
## Date:02.12.26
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
```
SMILEY.HTML
<html>
    <head>
        <title>web</title>
        <link href="smiley.css" rel="stylesheet">
    </head>
    <body>
        <canvas id="graph" width="600" height="400">
            <script>
                var c = document.getElementById("graph");
                var ctx = c.getContext('2d')
                ctx.beginPath();
                ctx.arc(300,200,150,0,2*Math.PI);
                ctx.fillStyle="yellow";
                ctx.strokeStyle="blue";
                ctx.linewidth=3;
                ctx.fill();
                ctx.stroke();
                ctx.beginPath();
                ctx.arc(240,170,20,0,2*Math.PI);
                ctx.fillStyle="black";
                ctx.fill();
                ctx.stroke();
                ctx.beginPath();
                ctx.arc(360,170,20,0,2*Math.PI);
                ctx.fillStyle="black";
                ctx.fill();
                ctx.stroke();
                ctx.beginPath();
                ctx.arc(300,220,100,0,Math.PI);
                ctx.fillStyle="red";
                ctx.fill();
                ctx.stroke();
                ctx.beginPath();
                ctx.font="bold 80px";
                ctx.fillStyle="red";
                ctx.textAlign="center";
                ctx.fillText("SREENIDHI",300,380);
            </script>
        </canvas> 
    </body>
</html>
SMILEY.CSS

canvas
{
    border:2px solid red
}
```

## OUTPUT

![alt text](image-1.png)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
