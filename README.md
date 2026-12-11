<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>慢旅日常｜台南街角散步指南</title>
    <!-- 引入 Google Fonts 襯線體與無襯線體，營造文青雜誌感 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500&family=Noto+Serif+TC:wght@400;600&display=swap" rel="stylesheet">
    <!-- 對應圖片中的大寫 CSS 資料夾 -->
    <link rel="stylesheet" href="CSS/style.css">
</head>
<body>

    <!-- 頂部導覽列 -->
    <header class="navbar">
        <div class="container nav-container">
            <a href="#" class="logo">慢旅日常 <span>SLOW TRAVEL</span></a>
            <nav class="nav-links">
                <a href="#about">關於企劃</a>
                <a href="#spots">精選散策</a>
                <a href="#notes">旅人筆記</a>
            </nav>
        </div>
    </header>

    <!-- 主視覺 Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <p class="subtitle">ISSUE 01 — TAINAN, TAIWAN</p>
            <h1>在老屋與光影之間，<br>尋找城市的呼吸節奏</h1>
            <p class="description">放下緊湊的行程表，沿著紅磚巷弄漫步，用一杯手沖咖啡與一本書的時間，重新認識這座古都。</p>
            <a href="#spots" class="btn-outline">開始探索路線</a>
        </div>
        <div class="hero-image">
            <img src="https://images.unsplash.com/photo-1552465011-b4e21bf6e79a?auto=format&fit=crop&w=1200&q=80" alt="陽光灑落的靜謐巷弄">
        </div>
    </section>

    <!-- 關於企劃 -->
    <section id="about" class="about section-padding">
        <div class="container narrow-container">
            <span class="section-tag">ABOUT PROJECT</span>
            <h2>旅行不是抵達，而是感受當下</h2>
            <p>我們精選了三條適合午後散步的街區路線。沒有喧囂的觀光人潮，只有老屋改建的獨立書店、藏身二樓的喫茶店，以及夕陽西下時最溫柔的河岸微風。</p>
        </div>
    </section>

    <!-- 精選景點與分類篩選 -->
    <section id="spots" class="spots section-padding">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">CURATED SPOTS</span>
                <h2>精選散策地圖</h2>
                <!-- 分類篩選按鈕 -->
                <div class="filter-buttons">
                    <button class="filter-btn active" data-filter="all">全部地點</button>
                    <button class="filter-btn" data-filter="cafe">老屋喫茶</button>
                    <button class="filter-btn" data-filter="culture">藝文空間</button>
                    <button class="filter-btn" data-filter="nature">自然海景</button>
                </div>
            </div>

            <div class="spots-grid" id="spotsGrid">
                <!-- 卡片 1 -->
                <article class="spot-card" data-category="culture">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&w=800&q=80" alt="神農街老屋">
                    </div>
                    <div class="card-body">
                        <span class="category-tag">藝文空間 · 中西區</span>
                        <h3>神農街光影老屋</h3>
                        <p>保留清代街屋結構，木造窗櫺在午後陽光下投射出迷人幾何線條，適合靜靜欣賞建築細節。</p>
                        <button class="read-more-btn" 
                                data-title="神農街光影老屋" 
                                data-location="台南市中西區神農街" 
                                data-time="建議停留：1.5 小時｜最佳時段：15:30 - 17:30"
                                data-detail="百年前五條港的重要河道旁，如今轉化為手作職人與獨立藝廊的聚落。建議避開假日夜晚，選擇平日午後前來，能聽見木地板踩踏的微響與巷弄裡的風聲。">
                            閱讀散步筆記 →
                        </button>
                    </div>
                </article>

                <!-- 卡片 2 -->
                <article class="spot-card" data-category="cafe">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=800&q=80" alt="昭和風喫茶店">
                    </div>
                    <div class="card-body">
                        <span class="category-tag">老屋喫茶 · 東區</span>
                        <h3>巷弄二樓昭和喫茶</h3>
                        <p>推開磨石子階梯旁的木門，空氣中瀰漫著深焙咖啡豆與焦糖布丁的香氣，時間彷彿在此靜止。</p>
                        <button class="read-more-btn" 
                                data-title="巷弄二樓昭和喫茶" 
                                data-location="台南市東區衛民街巷弄" 
                                data-time="營業時間：13:00 - 20:00（週三公休）"
                                data-detail="店內擺放著老闆從日本各地蒐集而來的古董家具與黑膠唱片。點一杯手沖曼特寧搭配手工昭和硬布丁，靠在窗邊閱讀，是這趟旅程最奢侈的留白。">
                            閱讀散步筆記 →
                        </button>
                    </div>
                </article>

                <!-- 卡片 3 -->
                <article class="spot-card" data-category="nature">
                    <div class="card-img">
                        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=800&q=80" alt="漁光島海岸">
                    </div>
                    <div class="card-body">
                        <span class="category-tag">自然海景 · 安平區</span>
                        <h3>漁光島木麻黃步道</h3>
                        <p>穿過高聳筆直的木麻黃森林，眼前豁然開朗的是整片月牙灣沙灘與金黃色海面。</p>
                        <button class="read-more-btn" 
                                data-title="漁光島木麻黃步道" 
                                data-location="台南市安平區漁光路" 
                                data-time="建議停留：2 小時｜最佳時段：日落前一小時"
                                data-detail="沿著森林小徑步行約十分鐘即可抵達海岸線。傍晚時分，夕陽將海浪染成琥珀色，許多旅人會席地而坐，靜靜等待太陽沉入海平面的那一刻。">
                            閱讀散步筆記 →
                        </button>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- 旅人筆記 / 頁尾 -->
    <footer id="notes" class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-brand">
                    <h3>慢旅日常 SLOW TRAVEL</h3>
                    <p>11501 多媒體網頁設計課程專題作品</p>
                </div>
                <div class="footer-quote">
                    <p>
