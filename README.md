<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>Webテトリス</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #222;
            margin: 0;
        }
        /* キャンバス（ゲーム画面）のスタイル */
        canvas {
            background-color: #000;
            border: 2px solid #fff;
        }
    </style>
</head>
<body>

    <!-- ゲームを描画するキャンバス。横300px、縦600px -->
    <canvas id="tetrisCanvas" width="300" height="600"></canvas>

    <script>
        // キャンバスの取得
        const canvas = document.getElementById('tetrisCanvas');
        const ctx = canvas.getContext('2d');

        // 1マスのサイズを30pxに設定（横10マス、縦20マスになる）
        const BLOCK_SIZE = 30;

        // テスト描画：赤いブロックを一つ描いてみる
        ctx.fillStyle = 'red';
        ctx.fillRect(BLOCK_SIZE * 4, BLOCK_SIZE * 0, BLOCK_SIZE, BLOCK_SIZE);
        
        // ブロックの枠線
        ctx.strokeStyle = 'white';
        ctx.strokeRect(BLOCK_SIZE * 4, BLOCK_SIZE * 0, BLOCK_SIZE, BLOCK_SIZE);
    </script>

</body>
</html>
