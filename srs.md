<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Styled Heading</title>
    <style>
        body {
            background-color: #121212;
            color: white;
            font-family: Arial, sans-serif;
        }
        
        .heading {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .button-container {
            position: relative;
            display: inline-block;
        }

        .button {
            display: inline-block;
            padding: 8px 14px;
            font-size: 14px;
            font-weight: bold;
            color: white;
            border-radius: 10px;
            position: absolute;
        }

        .button1 {
            background-color: #6A0DAD;
            position: relative;
            z-index: 2;
        }

        .button2 {
            background-color: #550044;
            top: 15px;
            left: 15px;
            z-index: 1;
        }
    </style>
</head>
<body>

    <div class="heading">3. SRS</div>
    <div class="button-container">
        <span class="button button1">Take a Look</span>
        <span class="button button2">Now</span>
    </div>

</body>
</html>
