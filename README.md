# Valentine- <!DOCTYPE html>
<html>
<head>
    <title>For You ❤️</title>
    <style>
        body {
            background: linear-gradient(to right, #ff758c, #ff7eb3);
            font-family: Arial, sans-serif;
            text-align: center;
            color: white;
            padding-top: 100px;
        }
        h1 {
            font-size: 40px;
        }
        button {
            padding: 15px 30px;
            font-size: 20px;
            margin: 10px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
        }
        .yes {
            background-color: #28a745;
            color: white;
        }
        .no {
            background-color: #dc3545;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

    <h1>Will you be my Valentine? ❤️</h1>

    <button class="yes" onclick="yes()">Yes</button>
    <button class="no" onmouseover="move()">No</button>

    <script>
        function yes() {
            document.body.innerHTML = "<h1>Yay! I love you ❤️</h1>";
        }

        function move() {
            let x = Math.random() * window.innerWidth;
            let y = Math.random() * window.innerHeight;
            document.querySelector('.no').style.left = x + "px";
            document.querySelector('.no').style.top = y + "px";
        }
    </script>

</body>
</html>
