<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عبود لولو للتصفح</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: white;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 50px 0;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            margin-bottom: 30px;
            box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
        }

        .logo {
            font-size: 3em;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4, #45b7d1, #f9ca24);
            background-size: 400% 400%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: gradient 3s ease infinite;
            margin-bottom: 10px;
        }

        @keyframes gradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .subtitle {
            font-size: 1.2em;
            opacity: 0.8;
            margin-top: 10px;
        }

        .nav-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .nav-card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .nav-card:hover {
            transform: translateY(-10px);
            background: rgba(255, 255, 255, 0.25);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
        }

        .nav-card h3 {
            font-size: 1.5em;
            margin-bottom: 15px;
            color: #ffd700;
        }

        .nav-card p {
            margin-bottom: 20px;
            opacity: 0.9;
            line-height: 1.6;
        }

        .btn {
            display: inline-block;
            padding: 12px 25px;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            color: white;
            text-decoration: none;
            border-radius: 25px;
            transition: all 0.3s ease;
            font-weight: bold;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 20px rgba(255, 107, 107, 0.4);
        }

        .search-section {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 40px;
            text-align: center;
            margin-bottom: 30px;
        }

        .search-box {
            display: flex;
            max-width: 600px;
            margin: 0 auto;
            gap: 10px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .search-input {
            flex: 1;
            min-width: 300px;
            padding: 15px;
            border: none;
            border-radius: 25px;
            font-size: 1.1em;
            outline: none;
            background: rgba(255, 255, 255, 0.9);
            color: #333;
        }

        .search-btn {
            padding: 15px 30px;
            background: linear-gradient(45deg, #4ecdc4, #44a08d);
            border: none;
            border-radius: 25px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .search-btn:hover {
            transform: scale(1.05);
        }

        .links-section {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
        }

        .quick-link {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .quick-link:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-5px);
        }

        .quick-link a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 30px;
            margin-top: 50px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 15px;
        }

        @media (max-width: 768px) {
            .logo {
                font-size: 2em;
            }
            
            .search-box {
                flex-direction: column;
            }
            
            .search-input {
                min-width: 100%;
            }
        }

        .emoji {
            font-size: 2em;
            margin-bottom: 15px;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">عبود لولو للتصفح</div>
            <div class="subtitle">🌐 بوابتك للإنترنت والمعلومات</div>
        </header>

        <div class="search-section">
            <h2>🔍 البحث السريع</h2>
            <br>
            <div class="search-box">
                <input type="text" class="search-input" placeholder="ابحث عن أي شيء..." id="searchInput">
                <button class="search-btn" onclick="performSearch()">بحث</button>
            </div>
        </div>

        <div class="nav-section">
            <div class="nav-card">
                <div class="emoji">📱</div>
                <h3>وسائل التواصل</h3>
                <p>تواصل مع الأصدقاء والعائلة من خلال منصات التواصل الاجتماعي المختلفة</p>
                <a href="#" class="btn" onclick="openSocialLinks()">تصفح المواقع</a>
            </div>

            <div class="nav-card">
                <div class="emoji">📰</div>
                <h3>الأخبار والمعلومات</h3>
                <p>ابق على اطلاع بآخر الأخبار المحلية والعالمية</p>
                <a href="#" class="btn" onclick="openNewsLinks()">قراءة الأخبار</a>
            </div>

            <div class="nav-card">
                <div class="emoji">🎬</div>
                <h3>الترفيه والفيديو</h3>
                <p>شاهد الفيديوهات والأفلام والمسلسلات المفضلة لديك</p>
                <a href="#" class="btn" onclick="openEntertainmentLinks()">مشاهدة</a>
            </div>

            <div class="nav-card">
                <div class="emoji">🛒</div>
                <h3>التسوق الإلكتروني</h3>
                <p>تسوق بأمان من أفضل المواقع التجارية الموثوقة</p>
                <a href="#" class="btn" onclick="openShoppingLinks()">بدء التسوق</a>
            </div>

            <div class="nav-card">
                <div class="emoji">🎓</div>
                <h3>التعليم والتطوير</h3>
                <p>تعلم مهارات جديدة وطور نفسك من خلال المنصات التعليمية</p>
                <a href="#" class="btn" onclick="openEducationLinks()">التعلم</a>
            </div>

            <div class="nav-card">
                <div class="emoji">⚽</div>
                <h3>الرياضة والألعاب</h3>
                <p>تابع آخر الأخبار الرياضية والألعاب الإلكترونية</p>
                <a href="#" class="btn" onclick="openSportsLinks()">متابعة الرياضة</a>
            </div>
        </div>

        <footer>
            <p>© 2025 عبود لولو للتصفح - جميع الحقوق محفوظة</p>
            <p>موقع آمن ومفيد لجميع احتياجاتك على الإنترنت</p>
        </footer>
    </div>

    <script>
        function performSearch() {
            const searchTerm = document.getElementById('searchInput').value;
            if (searchTerm.trim() !== '') {
                window.open(`https://www.google.com/search?q=${encodeURIComponent(searchTerm)}`, '_blank');
            }
        }

        document.getElementById('searchInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                performSearch();
            }
        });

        function openSocialLinks() {
            const socialSites = [
                'https://www.facebook.com',
                'https://www.twitter.com',
                'https://www.instagram.com',
                'https://www.tiktok.com',
                'https://www.linkedin.com'
            ];
            
            socialSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }

        function openNewsLinks() {
            const newsSites = [
                'https://www.bbc.com/arabic',
                'https://www.aljazeera.net',
                'https://www.cnn.com',
                'https://www.alarabiya.net'
            ];
            
            newsSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }

        function openEntertainmentLinks() {
            const entertainmentSites = [
                'https://www.youtube.com',
                'https://www.netflix.com',
                'https://www.twitch.tv',
                'https://www.spotify.com'
            ];
            
            entertainmentSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }

        function openShoppingLinks() {
            const shoppingSites = [
                'https://www.amazon.com',
                'https://www.ebay.com',
                'https://www.noon.com',
                'https://www.souq.com'
            ];
            
            shoppingSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }

        function openEducationLinks() {
            const educationSites = [
                'https://www.coursera.org',
                'https://www.udemy.com',
                'https://www.khanacademy.org',
                'https://www.edx.org'
            ];
            
            educationSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }

        function openSportsLinks() {
            const sportsSites = [
                'https://www.espn.com',
                'https://www.goal.com',
                'https://www.kooora.com',
                'https://www.fifa.com'
            ];
            
            sportsSites.forEach((site, index) => {
                setTimeout(() => {
                    window.open(site, '_blank');
                }, index * 500);
            });
        }
    </script>
</body>
</html>
