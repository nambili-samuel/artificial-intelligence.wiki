<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image with Columns</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #f0f0f0;
        }
        .container {
            width: 80%;
            max-width: 1200px;
            text-align: center;
        }
        .columns {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
        }
        .column {
            width: 30%;
            padding: 10px;
            background-color: #fff;
            border: 1px solid #ddd;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        .column img {
            max-width: 100%;
            height: auto;
        }
    </style>
</head>
<body>
    <div class="container">
        <img src="https://raw.githubusercontent.com/Nambili-Samuel/Nambili-Samuel/main/ai.gif" alt="AI Animated Header" width="100%">

        <div class="columns">
            <div class="column">
                <img src="https://upload.wikimedia.org/wikipedia/commons/0/00/Flag_of_Namibia.svg" alt="Namibia Flag">
                <p>Namibia</p>
            </div>
            <div class="column">
                <img src="path/to/signature.png" alt="Signature">
                <p>Signature</p>
            </div>
            <div class="column">
                <img src="path/to/qrcode.png" alt="QR Code">
                <p>QR Code</p>
            </div>
        </div>
    </div>
</body>
</html>