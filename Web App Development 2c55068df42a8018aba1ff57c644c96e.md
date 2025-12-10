# Web App Development

`<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>蘇家 2026 東京行 - 我們的 Vibe Trip</title>
    
    <style>
        :root {
            --primary-color: #007bff;
            --secondary-color: #6c757d;
            --background-color: #f8f9fa;
            --card-bg-color: #ffffff;
        }

        body {
            font-family: 'Arial', 'Microsoft YaHei', sans-serif;
            background-color: var(--background-color);
            margin: 0;
            padding: 20px;
            color: #343a40;
        }

        .container {
            max-width: 1000px;
            margin: auto;
        }

        h1 {
            color: var(--primary-color);
            text-align: center;
            margin-bottom: 30px;
        }

        /* 日期卡片樣式 */
        .day-container {
            background-color: var(--card-bg-color);
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            margin-bottom: 30px;
            padding: 20px;
        }

        .day-header {
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 10px;
            margin-bottom: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .day-title {
            font-size: 1.5rem;
            font-weight: bold;
        }

        /* 行程細節樣式 */
        .activity-card {
            display: flex;
            border-left: 4px solid var(--secondary-color);
            padding: 10px 0 10px 15px;
            margin-bottom: 15px;
            position: relative;
        }

        .time-slot {
            font-weight: bold;
            flex-basis: 120px;
            flex-shrink: 0;
            color: var(--primary-color);
        }

        .activity-details {
            flex-grow: 1;
        }

        .activity-details p {
            margin: 0 0 5px 0;
        }
        
        /* 標籤樣式 */
        .tag {
            display: inline-block;
            background-color: #e9ecef;
            color: var(--secondary-color);
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 0.8rem;
            margin-right: 5px;
        }

        .location {
            font-style: italic;
            color: #495057;
        }

        /* 地圖和 QR Code 預留區 */
        /* **重點更新**：為地圖設定固定大小 */
        .map-placeholder {
            height: 250px; /* 增加高度讓地圖更易讀 */
            width: 100%;
            background-color: #e9ecef;
            border-radius: 6px;
            margin-top: 15px;
        }
        
        .qr-placeholder {
            min-height: 50px;
            background-color: #e9ecef;
            border-radius: 6px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--secondary-color);
            margin-top: 15px;
        }

        /* 手機響應式設計 (Responsive Design) */
        @media (max-width: 600px) {
            body {
                padding: 10px;
            }
            .activity-card {
                flex-direction: column;
                border-left: none;
                border-top: 4px solid var(--secondary-color);
            }
            .time-slot {
                margin-bottom: 5px;
                padding-bottom: 5px;
                border-bottom: 1px dashed #ced4da;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>👨‍👩‍👧‍👦 蘇家 2026 東京行 規劃 ✈️</h1>
        
        <div id="itinerary-output">
            </div>

    </div>

    <script>
        // 為了讓地圖能夠運作，我們為 Day 1 的行程加上了「預設」的經緯度 (latitude, longitude)。
        // **您必須手動找到並更新其他行程的經緯度**，地圖才能準確顯示。
        const tripData = [
            {
                "Day": "Day 1",
                "Date": "2026/01/21",
                "Hotel": "越後湯澤 (Echigo-Yuzawa) 附近",
                "Activities": [
                    {
                        "Start time": "05:30",
                        "End time": "06:00",
                        "Activity": "從家裡出發接送至松山機場 (TSA)",
                        "Activity type": "Activity 1",
                        "Location": "Taipei Songshan Airport (TSA)",
                        "Coordinates": { lat: 25.0766, lng: 121.5501 }, // 松山機場經緯度
                        "Owner": "amandasj.yang@icloud.com",
                        "Notes": "記得帶護照與登機證 (QR-code)"
                    },
                    {
                        "Start time": "07:15",
                        "End time": "11:10",
                        "Activity": "松山機場 (TSA) 飛往 羽田機場 (HND)",
                        "Activity type": "Activity 2",
                        "Location": "Tokyo Haneda Airport (HND)",
                        "Coordinates": { lat: 35.5494, lng: 139.7798 }, // 羽田機場經緯度
                        "Owner": "amandasj.yang@icloud.com",
                        "Notes": "確認行李托運額度"
                    },
                    {
                        "Start time": "12:00",
                        "End time": "TBD",
                        "Activity": "抵達羽田機場",
                        "Activity type": "Activity 3",
                        "Location": "Echigo-Yuzawa Station",
                        "Coordinates": { lat: 36.9535, lng: 138.8258 }, // 越後湯澤站經緯度
                        "Owner": "Kathlyn Su",
                        "Notes": "從 HND 前往 越後湯澤駅 (Echigo-Yuzawa Station)"
                    },
                    {
                        "Start time": "TBD",
                        "End time": "TBD",
                        "Activity": "Check-in Hotel & Scean 1",
                        "Activity type": "Accommodation",
                        "Location": "越後湯澤 (Echigo-Yuzawa) 附近飯店",
                        "Coordinates": { lat: 36.9535, lng: 138.8258 }, // 暫時使用車站經緯度
                        "Owner": "",
                        "Notes": "享受雪景"
                    }
                ]
            }
            // **TODO:** 請在這裡補上 Day 2, Day 3... 等行程資料
            // **重要**: 記得為每個行程添加 "Coordinates": { lat: 緯度, lng: 經度 }
        ];
        
        // **!!! 請替換為您自己的 API Key !!!**
        const GOOGLE_MAPS_API_KEY = "AIzaSyD1SZXwZhbnrraBXo_MOMqB59QcfK78Xzk"; 
        
        // ----------------------------------------------------
        
        /**
         * 載入 Google 地圖的函式
         * @param {string} locationId - HTML 元素 ID，地圖將顯示在這個 ID 內
         * @param {object} coordinates - 包含 lat 和 lng 的物件
         * @param {string} locationName - 地點名稱
         */
        function initMap(locationId, coordinates, locationName) {
            if (!coordinates || !coordinates.lat || !coordinates.lng) {
                document.getElementById(locationId).innerHTML = `
                    <p style="color: #dc3545; padding: 10px;">❌ 缺少座標資訊，無法顯示地圖 (${locationName})</p>
                `;
                return;
            }
            
            const mapOptions = {
                center: coordinates,
                zoom: 15,
                mapTypeId: 'roadmap'
            };
            
            const map = new google.maps.Map(document.getElementById(locationId), mapOptions);
            
            // 加入地標
            new google.maps.Marker({
                position: coordinates,
                map: map,
                title: locationName
            });
        }
        
        // ----------------------------------------------------
        
        document.addEventListener('DOMContentLoaded', () => {
            const outputDiv = document.getElementById('itinerary-output');
            let activityIndex = 0; // 用於生成唯一的地圖 ID
            
            tripData.forEach(day => {
                // ... (創建 dayContainer 和 header 的程式碼保持不變)
                const dayContainer = document.createElement('div');
                dayContainer.className = 'day-container';
                
                const header = document.createElement('div');
                header.className = 'day-header';
                header.innerHTML = `
                    <div class="day-title">${day.Day}：${day.Date}</div>
                    <div>飯店：${day.Hotel}</div>
                `;
                dayContainer.appendChild(header);

                day.Activities.forEach(activity => {
                    const activityCard = document.createElement('div');
                    activityCard.className = 'activity-card';
                    
                    const timeSlot = activity['Start time'] + (activity['End time'] && activity['End time'] !== 'TBD' ? ' - ' + activity['End time'] : '');
                    
                    // 生成地圖的唯一 ID
                    const mapId = `map-${activityIndex++}`; 
                    
                    // 建立 HTML 內容
                    activityCard.innerHTML = `
                        <div class="time-slot">${timeSlot}</div>
                        <div class="activity-details">
                            <p><strong>${activity.Activity}</strong></p>
                            <p class="location">${activity.Location}</p>
                            <p>
                                <span class="tag">負責人: ${activity.Owner.split('@')[0]}</span>
                                <span class="tag">${activity['Activity type']}</span>
                            </p>
                            <p style="color: #dc3545; font-size: 0.9em;">**備註 (Notes)**: ${activity.Notes || '無'}</p>
                            
                            <div class="map-placeholder" id="${mapId}"> [Google Map 載入中...] </div>
                            <div class="qr-placeholder"> [QR-code 預留圖: ${activity.Activity}] </div>
                        </div>
                    `;
                    dayContainer.appendChild(activityCard);
                    
                    // ***地圖載入調用***
                    // 將地圖 ID、座標和地點名稱傳遞給 initMap 函式
                    initMap(mapId, activity.Coordinates, activity.Location);
                });

                outputDiv.appendChild(dayContainer);
            });
        });
    </script>
    
    <script async defer
        src="https://maps.googleapis.com/maps/api/js?key=${GOOGLE_MAPS_API_KEY}&callback=Function.prototype">
    </script>
</body>
</html>`