# WWE-website-
!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WWE byS mart - Latest WWE News & YouTube</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #0a0a0a;
            color: #fff;
        }
        header {
            background-color: #c41e3a;
            padding: 20px;
            text-align: center;
        }
        header h1 {
            margin: 0;
            font-size: 32px;
        }
        nav {
            background-color: #1a1a1a;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }
        nav a:hover {
            color: #c41e3a;
        }
        .hero {
            text-align: center;
            padding: 30px 10px;
        }
        .hero img {
            width: 90%;
            max-width: 700px;
            border-radius: 10px;
        }
        .youtube-btn {
            display: inline-block;
            background-color: #FF0000;
            color: #fff;
            padding: 12px 25px;
            margin-top: 15px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            font-size: 18px;
        }
        .youtube-btn:hover {
            background-color: #cc0000;
        }
        .container {
            width: 90%;
            max-width: 1100px;
            margin: 20px auto;
        }
        .section-title {
            border-bottom: 2px solid #c41e3a;
            padding-bottom: 5px;
            margin-bottom: 15px;
        }
        .cards {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }
        .card {
            background-color: #1a1a1a;
            padding: 15px;
            border-radius: 8px;
            width: 100%;
            max-width: 320px;
        }
        .card h3 {
            color: #c41e3a;
            margin-top: 0;
        }
        footer {
            background-color: #1a1a1a;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <header>
        <h1>WWE byS mart</h1>
        <p>Your #1 Source for WWE News, Results & YouTube Videos</p>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#">News</a>
        <a href="#">Results</a>
        <a href="#">Superstars</a>
        <a href="#">Videos</a>
        <a href="#">Contact</a>
    </nav>

    <div class="hero">
        <img src="wwe.jpg" alt="WWE Raw in the ring">
        <h2>Welcome to WWE byS mart</h2>
        <p>I leart coding in Port Harcourt and built this site for all WWE fans!</p>
        
        <!-- YOUR YOUTUBE CHANNEL BUTTON -->
        <a href="https://www.youtube.com/@WWEbySmart" target="_blank" class="youtube-btn">
            ▶ Subscribe to WWE byS mart on YouTube
        </a>
        <p style="font-size: 14px; margin-top: 10px;">Watch match highlights, reactions & WWE news on my channel!</p>
    </div>

    <div class="container">
        <h2 class="section-title">Latest News</h2>
        <div class="cards">
            <div class="card">
                <h3>Raw Results</h3>
                <p>Catch up on everything that happened on WWE Raw this week. New rivalries, big returns, and title matches.</p>
            </div>
            <div class="card">
                <h3>SmackDown Highlights</h3>
                <p>The Blue Brand delivered again. Check the best moments and backstage segments from SmackDown.</p>
            </div>
            <div class="card">
                <h3>Superstar Update</h3>
                <p>Injury updates, contract news, and who’s coming back next. Stay updated with your favorite wrestlers.</p>
            </div>
        </div>

        <h2 class="section-title" style="margin-top: 40px;">Watch on YouTube: WWE byS mart</h2>
        <div class="card" style="max-width: 100%;">
            <p>Don’t miss my latest videos! On <b>WWE byS mart</b> YouTube channel I post:</p>
            <ul>
                <li>Weekly WWE Raw & SmackDown reviews</li>
                <li>PPV predictions and results</li>
                <li>Top 10 moments and highlights</li>
                <li>Fan reactions and opinions</li>
            </ul>
            <a href="https://www.youtube.com/@WWEbySmart" target="_blank" class="youtube-btn">Go to Channel</a>
        </div>

        <h2 class="section-title" style="margin-top: 40px;">About WWE byS mart</h2>
        <div class="card" style="max-width: 100%;">
            <p>Welcome! My name is S mart and I created WWE byS mart because I love wrestling.</p>
            <p>I started learning how to code here in Port Harcourt and this is my first real website project.</p>
            <p>Follow me on YouTube: <b>WWE byS mart</b> for daily WWE content!</p>
        </div>
    </div>

    <footer>
        <p>&copy; 2026 WWE byS mart. This is a fan site. Not affiliated with WWE.</p>
        <p>YouTube: <a href="https://www.youtube.com/@WWEbySmart" target="_blank" style="color:#c41e3a;">WWE byS mart</a> | Contact: smart@email.com</p>
    </footer>

</body>
</html>
