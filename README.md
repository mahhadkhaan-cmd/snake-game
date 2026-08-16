<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Snake Game</title>

    <style>
        body {
            margin: 0;
            background: #222;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
        }

        h1 {
            margin-bottom: 5px;
        }

        #score {
            font-size: 20px;
            margin-bottom: 10px;
        }

        canvas {
            background: black;
            border: 3px solid white;
        }

        button {
            margin-top: 15px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>🐍 Snake Game</h1>
    <div id="score">Score: 0</div>

    <canvas id="gameCanvas" width="400" height="400"></canvas>

    <br>
    <button onclick="restartGame()">Restart Game</button>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");

        const gridSize = 20;
        const tileCount = canvas.width / gridSize;

        let snake;
        let food;
        let direction;
        let nextDirection;
        let score;
        let gameOver;

        function startGame() {
            snake = [
                { x: 10, y: 10 },
                { x: 9, y: 10 },
                { x: 8, y: 10 }
            ];

            food = {
                x: Math.floor(Math.random() * tileCount),
                y: Math.floor(Math.random() * tileCount)
            };

            direction = "RIGHT";
            nextDirection = "RIGHT";
            score = 0;
            gameOver = false;

            document.getElementById("score").innerText = "Score: 0";
        }

        document.addEventListener("keydown", function(event) {

            if (event.key === "ArrowUp" && direction !== "DOWN") {
                nextDirection = "UP";
            }

            if (event.key === "ArrowDown" && direction !== "UP") {
                nextDirection = "DOWN";
            }

            if (event.key === "ArrowLeft" && direction !== "RIGHT") {
                nextDirection = "LEFT";
            }

            if (event.key === "ArrowRight" && direction !== "LEFT") {
                nextDirection = "RIGHT";
            }
        });

        function updateGame() {

            if (gameOver) return;

            direction = nextDirection;

            let head = { ...snake[0] };

            if (direction === "UP") {
                head.y--;
            }

            if (direction === "DOWN") {
                head.y++;
            }

            if (direction === "LEFT") {
                head.x--;
            }

            if (direction === "RIGHT") {
                head.x++;
            }

            // Check wall collision
            if (
                head.x < 0 ||
                head.x >= tileCount ||
                head.y < 0 ||
                head.y >= tileCount
            ) {
                endGame();
                return;
            }

            // Check snake collision
            for (let part of snake) {
                if (head.x === part.x && head.y === part.y) {
                    endGame();
                    return;
                }
            }

            snake.unshift(head);

            // Check if snake eats food
            if (head.x === food.x && head.y === food.y) {

                score++;

                document.getElementById("score").innerText =
                    "Score: " + score;

                generateFood();

            } else {
                snake.pop();
            }
        }

        function generateFood() {

            food = {
                x: Math.floor(Math.random() * tileCount),
                y: Math.floor(Math.random() * tileCount)
            };

            // Make sure food doesn't appear inside snake
            for (let part of snake) {
                if (food.x === part.x && food.y === part.y) {
                    generateFood();
                    return;
                }
            }
        }

        function drawGame() {

            // Clear canvas
            ctx.fillStyle = "black";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw food
            ctx.fillStyle = "red";
            ctx.fillRect(
                food.x * gridSize,
                food.y * gridSize,
                gridSize - 2,
                gridSize - 2
            );

            // Draw snake
            ctx.fillStyle = "lime";

            for (let part of snake) {
                ctx.fillRect(
                    part.x * gridSize,
                    part.y * gridSize,
                    gridSize - 2,
                    gridSize - 2
                );
            }

            // Game over text
            if (gameOver) {

                ctx.fillStyle = "white";
                ctx.font = "30px Arial";
                ctx.textAlign = "center";

                ctx.fillText(
                    "GAME OVER",
                    canvas.width / 2,
                    canvas.height / 2
                );

                ctx.font = "18px Arial";

                ctx.fillText(
                    "Press Restart to play again",
                    canvas.width / 2,
                    canvas.height / 2 + 35
                );
            }
        }

        function endGame() {
            gameOver = true;
        }

        function restartGame() {
            startGame();
        }

        // Start the game
        startGame();

        // Game loop
        setInterval(function() {
            updateGame();
            drawGame();
        }, 100);
    </script>

</body>
</html>
