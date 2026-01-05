<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026 Tokyo Family Trip</title>
    <style>
        :root {
            --primary-blue: #2c5d7d;
            --bg-light: #f0f4f8;
            --white-80: rgba(255, 255, 255, 0.8);
            --confirmed-color: #28a745;
            --planning-color: #007bff;
            --draft-color: #6c757d;
        }

        body {
            font-family: -apple-system, "Noto Sans TC", sans-serif;
            margin: 0;
            background-color: var(--bg-light);
            color: #333;
            overflow-x: hidden;
        }

        /* 頁面切換機制 */
        .page { display: none; min-height: 100vh; width: 100%; }
        .page.active { display: block; }

        /* --- Page 1: Home --- */
        .hero {
            width: 100%;
            height: 220px;
            background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?auto=format&fit=crop&q=80&w=1000') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.6rem;
            font-weight: bold;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .day-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            padding: 25px 15px;
            max-width: 500px;
            margin: 0 auto;
        }

        .day-card {
            background-color: var(--primary-blue);
            color: white;
            border: none;
            border-radius: 12px;
            padding: 18px 5px;
            text-align: center;
            cursor: pointer;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }
        .day-card:active { transform: scale(0.95); }
        .day-card .date-label { font-size: 0.75rem; opacity: 0.8; display: block; margin-bottom: 4px; }
        .day-card .day-label { font-size: 1.1rem; font-weight: bold; display: block; }

        /* --- Page 2: Detail --- */
        .detail-view {
            background: url('https://images.unsplash.com/photo-1540959733332-e94e270b2d42?auto=format&fit=crop&w=1000') no-repeat center center fixed;
            background-size: cover;
        }

        .glass-overlay {
            background-color: var(--white-80); /* 80% 透明度 [cite: 26] */
            min-height: 100vh;
            padding: 20px 15px;
            box-sizing: border-box;
        }

        .header-nav {
            display: flex;
            align-items: center;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }

        .back-btn {
            background: white;
            border: 1px solid var(--primary-blue);
            color: var(--primary-blue);
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
        }

        .act-card {
            background: white;
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 15px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            position: relative;
        }

        .act-time { font-size: 0.85rem; color: #666; margin-bottom: 4px; font-weight: 500; }
        .act-name { font-size: 1.15rem; font-weight: bold; margin: 4px 0; color: #111; }
        
        .status-tag {
            display: inline-block;
            font-size: 0.7rem;
            padding: 2px 8px;
            border-radius: 4px;
            text-transform: uppercase;
            font-weight: bold;
            margin-bottom: 10px;
        }
        .status-confirmed { background: #d4edda; color: #155724; }
        .status-planning { background: #cce5ff; color: #004085; }
        .status-draft { background: #e2e3e5; color: #383d41; }

        .btn-group {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }

        .action-btn {
            flex: 1;
            padding: 10px 5px;
            border: none;
            border-radius: 6px;
            font-size: 0.8rem;
            font-weight: bold;
            cursor: pointer;
            text-align: center;
            color: white;
        }
        .btn-map { background-color: #4285f4; }
        .btn-web { background-color: #34a853; }
        .btn-ticket { background-color: #fbbc05; color: #333; } /* Ticket 按鈕樣式 [cite: 22-23] */

        /* --- Page 3: Resource --- */
        .resource-page {
            background: white;
            text-align: center;
        }
        .res-container { padding: 40px 20px; }
        .qr-placeholder {
            width: 250px;
            height: 250px;
            background: #f8f9fa;
            border: 1px dashed #ddd;
            margin: 20px auto;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 15px;
        }

        footer { text-align: center; font-size: 0.7rem; color: #888; padding: 20px; }
    </style>
</head>
<body>

    <!-- 頁面 1: 首頁 (日期選擇) -->
    <div id="page-home" class="page active">
        <div class="hero">
            <span>Tokyo Family Trip 2026</span>
        </div>
        <div class="day-grid" id="home-grid">
            <!-- 由 JS 動態生成按鈕 -->
        </div>
        <footer>Data Version: 2026/01/05</footer>
    </div>

    <!-- 頁面 2: 行程細節 (80% 透明遮罩) -->
    <div id="page-detail" class="page detail-view">
        <div class="glass-overlay">
            <div class="header-nav">
                <button class="back-btn" onclick="navigateTo('page-home')">返回</button>
                <h2 id="detail-date" style="margin-left: 15px; font-size: 1.2rem;">Day 1</h2>
            </div>
            <div id="activity-list">
                <!-- 由 JS 動態生成活動卡片 -->
            </div>
        </div>
    </div>

    <!-- 頁面 3: 資源查看 (票券/地圖/網頁) -->
    <div id="page-resource" class="page resource-page">
        <div class="header-nav" style="padding: 20px;">
            <button class="back-btn" onclick="navigateTo('page-detail')">關閉</button>
            <h2 id="resource-title" style="margin-left: 15px; font-size: 1.2rem;">資源檢視</h2>
        </div>
        <div class="res-container">
            <div id="resource-content">
                <!-- 動態顯示圖片或 QR -->
            </div>
        </div>
    </div>

    <script>
        // 1st-Layer 資料整合 (Day 1 & Day 2)
        const itinerary = {
            "Day 1": {
                date: "21/01/2026",
                acts: [
                    { time: "05:30", cat: "Transportation", name: "Pickup from Home to TSA", status: "Planning", loc: "華三街12號", ticket: false },
                    { time: "07:15", cat: "Transportation", name: "TSA to HND", status: "Confirmed", loc: "Taipei Songshan Airport", ticket: false },
                    { time: "11:10", cat: "Activity", name: "VJW", status: "Planning", loc: "Haneda Airport", url: "https://www.vjw.digital.go.jp/", ticket: false },
                    { time: "12:00", cat: "Transportation", name: "Option#1: Monorail", status: "Draft", loc: "Haneda T3", ticket: true, img: "https://bobbyfun.tw/wp-content/uploads/pixnet/8b8e9dfd832a4af2de8cbabbc4574e8e.jpg" },
                    { time: "17:30", cat: "Dinner", name: "Dinner at Yasuyoshi", status: "Confirmed", loc: "Yasuyoshi", url: "https://www.yasuyoshi.net/menu.html", ticket: false }
                ]
            },
            "Day 2": {
                date: "22/01/2026",
                acts: [
                    { time: "08:50", cat: "Activity", name: "Ski Course", status: "Confirmed", loc: "Ishiuchi Maruyama Ski Resort", url: "https://ishiuchi.or.jp/zh-TW/winter/", ticket: true }
                ]
            }
        };

        // 初始化首頁 8 天按鈕
        function initHome() {
            const grid = document.getElementById('home-grid');
            const dates = ["Jan/21", "Jan/22", "Jan/23", "Jan/24", "Jan/25", "Jan/26", "Jan/27", "Jan/28"];
            
            dates.forEach((d, i) => {
                const dayNum = i + 1;
                const btn = document.createElement('button');
                btn.className = 'day-card';
                btn.onclick = () => openDay(`Day ${dayNum}`);
                btn.innerHTML = `<span class="date-label">${d}</span><span class="day-label">Day ${dayNum}</span>`;
                grid.appendChild(btn);
            });
        }

        // 切換頁面
        function navigateTo(id) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            window.scrollTo(0, 0);
        }

        // 開啟日期詳情
        function openDay(dayKey) {
            const data = itinerary[dayKey];
            const listContainer = document.getElementById('activity-list');
            document.getElementById('detail-date').innerText = `${dayKey} - ${data ? data.date : '尚未更新'}`;
            listContainer.innerHTML = '';

            if (!data) {
                listContainer.innerHTML = '<p style="text-align:center; padding:20px;">資料建置中...</p>';
            } else {
                data.acts.forEach(act => {
                    const card = document.createElement('div');
                    card.className = 'act-card';
                    card.innerHTML = `
                        <div class="act-time">${act.time} | ${act.cat}</div>
                        <div class="act-name">${act.name}</div>
                        <div class="status-tag status-${act.status.toLowerCase()}">${act.status}</div>
                        <div class="btn-group">
                            <button class="action-btn btn-map" onclick="window.open('https://www.google.com/maps/search/${act.loc}')">Map</button>
                            ${act.url ? `<button class="action-btn btn-web" onclick="window.open('${act.url}')">Web</button>` : ''}
                            ${act.ticket ? `<button class="action-btn btn-ticket" onclick="openResource('${act.name}', '${act.img || ''}')">Ticket</button>` : ''}
                        </div>
                    `;
                    listContainer.appendChild(card);
                });
            }
            navigateTo('page-detail');
        }

        // 開啟資源頁
        function openResource(name, imgUrl) {
            document.getElementById('resource-title').innerText = name;
            const content = document.getElementById('resource-content');
            
            if (imgUrl) {
                content.innerHTML = `<img src="${imgUrl}" style="max-width:100%; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">`;
            } else {
                content.innerHTML = `
                    <div class="qr-placeholder">
                        <div style="text-align:center;">
                            <p style="font-size:3rem; margin:0;">📱</p>
                            <p style="color:#888;">QR Code / PDF 預留位置</p>
                        </div>
                    </div>
                `;
            }
            navigateTo('page-resource');
        }

        // 啟動
        window.onload = initHome;
    </script>
</body>
</html>
