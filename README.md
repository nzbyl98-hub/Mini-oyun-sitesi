# Mini-oyun-sitesi
Oyun sitem
index.html
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Oyun Sitesi</title>
<style>
body { font-family: Arial, sans-serif; background: #f4f4f9; margin: 0; padding: 0; text-align: center; }
header { background: #2d89ef; color: white; padding: 20px; font-size: 24px; }
.container { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 20px; }
.game-card { background: white; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); padding: 15px; transition: transform 0.2s; }
.game-card:hover { transform: scale(1.05); }
iframe { width: 100%; height: 300px; border: none; border-radius: 8px; }
</style>
</head>
<body>
<header>🎮 Benim Oyun Sitem 🎮</header>
<div class="container">
<div class="game-card">
<h3>Uzay Savaşçısı</h3>
<iframe src=""></iframe>
</div>
<div class="game-card">
<h3>Flappy Bird</h3>
<iframe src=""></iframe>
</div>
<div class="game-card">
<h3>Araba Yarışı</h3>
<iframe src=""></iframe>
</div>
</div>
</body>
</html>
