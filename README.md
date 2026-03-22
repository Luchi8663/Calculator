<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Гоё 3D тооны машин</title>
</head>
<style>
    <body {
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        background: linear-gradient(135deg, #ff758c, #ff7eb3);
        font-family: 'Arial', sans-serif;
    }
     .calculator {
        background: linear-gradient(145deg, #f0f0f0, #dcdcdc);
        border-radius: 30px;
        padding: 30px;
        width: 360px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.3), inset 0 -5px 10px rgba(255,255,255,0.6);
    }
     .display {
        width: 100%;
        height: 70px;
        font-size: 32px;
        text-align: right;
        padding: 10px 15px;
        border-radius: 20px;
        border: none;
        margin-bottom: 20px;
        box-shadow: inset 0 -4px 10px rgba(0,0,0,0.2);
        background: #e0e0e0;
    }
      .buttons {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 15px;
    }

    button {
        padding: 20px;
        font-size: 22px;
        border: none;
        border-radius: 15px;
        cursor: pointer;
        transition: all 0.2s ease;
        box-shadow: 0 6px 10px rgba(0,0,0,0.2);
        background: linear-gradient(145deg, #e6e6e6, #cccccc);
    }
 button:hover {
        transform: translateY(-3px);
        box-shadow: 0 10px 20px rgba(0,0,0,0.3);
    }

    button:active {
        transform: translateY(1px);
        box-shadow: 0 4px 6px rgba(0,0,0,0.2);
    }

    .operator {
        background: linear-gradient(145deg, #f6b93b, #f9ca24);
        color: #fff;
    }
     .equal {
        background: linear-gradient(145deg, #6ab04c, #78e08f);
        color: #fff;
        grid-column: span 4;
    }

    .clear {
        background: linear-gradient(145deg, #eb4d4b, #ff6b6b);
        color: #fff;
    }

    .back {
        background: linear-gradient(145deg, #22a6b3, #2ed573);
        color: #fff;
    }
</style>
</head>
<body>
