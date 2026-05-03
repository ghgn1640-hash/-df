# -df <!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Trang Web Đơn Giản</title>
    <style>
        /* CSS: Thiết kế giao diện */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f4f9;
            color: #333;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            background: #4285f4;
            color: white;
            padding: 2rem;
            width: 100%;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .container {
            padding: 2rem;
            max-width: 600px;
            background: white;
            margin-top: 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            text-align: center;
        }

        button {
            background-color: #34a853;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.3s ease;
        }

        button:hover {
            background-color: #2d8e47;
        }

        #message {
            margin-top: 1.5rem;
            font-weight: bold;
            color: #4285f4;
        }
    </style>
</head>
<body>

    <header>
        <h1>Chào mừng bạn đến với Website của tôi</h1>
    </header>

    <div class="container">
        <h2>Xin chào!</h2>
        <p>Đây là một trang web đơn giản được tạo bằng HTML, CSS và JavaScript.</p>
        <button id="btnClick">Nhấn vào đây!</button>
        <p id="message"></p>
    </div>

    <script>
        // JavaScript: Xử lý tương tác
        const button = document.getElementById('btnClick');
        const message = document.getElementById('message');

        button.addEventListener('click', () => {
            message.textContent = "Cảm ơn bạn đã ghé thăm trang web này! Chúc bạn một ngày tốt lành.";
        });
    </script>

</body>
</html>
