<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>蘇家 2026 東京行 - 動態行程表 (V2.0)</title>
    
    <style>
        :root {
            --primary-color: #336699; 
            --secondary-color: #6c757d;
            --background-color: #f4f7f6;
            --card-bg-color: #ffffff;
            --highlight-color: #ffc107; 
            --map-height: 200px; /* 手機友善地圖高度 */
        }

        body {
            font-family: 'Arial', 'Microsoft YaHei', sans-serif;
            background-color: var(--background-color);
            margin: 0;
            padding: 20px;
            color: #343a40;
        }

        .container {
            max-width: 900px;
            margin: auto;
        }

        h1 {
            color: var(--primary-color);
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 3px solid var(--primary-color);
            padding-bottom: 10px;
        }

        .day-container {
            background-color: var(--card-bg-color);
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
            margin-bottom: 30px;
        }

        .day-header {
            background-color: var(--primary-color);
            color: white;
            padding: 15px 20px;
            font-size: 1.4rem;
            font-weight: bold;
        }

        .activity-card-header {
            display: flex;
            align-items: center;
            padding: 15px 20px;
            border-bottom: 1px solid #e9ecef;
            cursor: pointer; 
            transition: background-color 0.3s;
        }

        .activity-card-header:hover {
            background-color: #e2f0ff; 
        }
        
        .toggle-icon {
            font-size: 1.2rem;
            transition: transform 0.3s;
            margin-left: auto; 
        }

        .activity-card-header.active .toggle-icon {
            transform: rotate(90deg); 
        }

        /* 隱藏的細節面板 (Accordion) */
        .activity-detail-panel {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-in-out, padding 0.5s; /* 增加過渡時間 */
            background-color: #fcfcfc;
            border-left: 5px solid var(--highlight-color);
            padding: 0 20px; /* 初始 padding 為 0 */
        }

        .activity-card-header.active + .activity-detail-panel {
            max-height: 1000px; /* 設置足夠大的值 */
            padding: 20px; /* 展開時才顯示 padding */
        }

        /* 1. 照片顯示樣式調整 (針對手機優化) */
        .detail-photo {
            height: 180px; /* 調整高度，手機視覺更佳 */
            max-width: 100%;
            background-size: cover;
            background-position: center;
            border-radius: 4px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            text-shadow: 1px 1px 3px black;
        }

        /* 地圖容器樣式 */
        .map-container {
            height: var(--map-height);
            width: 100%;
            margin-top: 15px;
            background-color: #e9ecef;
            border-radius: 4px;
        }
        
        .cost-input-group {
            display: flex;
            align-items: center;
            margin-top: 10px;
        }

        .cost-input-group input {
            padding: 8px;
            border: 1px solid #ced4da;
            border-radius: 4px;
            margin-left: 10px;
            width: 120px;
            text-align: right;
        }
        
        /* 其他樣式 (保持不變) */
        .time-slot {
            font-weight: bold;
            flex-basis: 120px;
            flex-shrink: 0;
            color: var(--primary-color);
            padding-right: 15px;
            text-align: right;
            border-right: 1px dashed #ced4da;
        }

        .activity-summary {
            flex-grow: 1;
            padding-left: 20px;
        }

        .notes-text {
            color: #6c757d;
            font-size: 0.9em;
            font-style: italic;
        }

        @media (max-width: 600px) {
            .activity-card-header {
                flex-wrap: wrap;
            }
            .time-slot {
                border-right: none;
                border-bottom: 1px dashed #ced4da;
                text-align: left;
                padding-right: 0;
                padding-bottom: 5px;
                flex-basis: 100%;
            }
            .activity-summary {
                padding-left: 0;
                padding-top: 5px;
            }
            .toggle-icon {
                margin-left: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🗓️ 蘇家 2026 東京行 動態行程表 </h1>
        
        <div id="itinerary-output"></div>
    </div>

    <script>
        // *** Google Maps API Key ***
        const GOOGLE_MAPS_API_KEY = "AIzaSyD1SZXwZhbnrraBXo_MOMqB59QcfK78Xzk"; 
        
        // *** Apps Script/Web App URL (待您設定完成後填入) ***
        const APPS_SCRIPT_URL = "YOUR_GOOGLE_APPS_SCRIPT_DEPLOYMENT_URL";

        // 這是根據您更新後的資料邏輯整合的 JSON 格式
        const tripData = [
            {
                "Day": "Day 1",
                "Date": "2026/01/21",
                "Activities": [
                    // A1. Pickup
                    {
                        "Start time": "05:30",
                        "End time": "06:00",
                        "Activity": "Pickup from Home to TSA",
                        "Location": "華三街12號",
                        "Coordinates": { lat: 25.05, lng: 121.5 }, // 示範：台北某處
                        "Owner": "amandasj.yang",
                        "Notes": "Planning",
                        "Details": { "Pictures url": "", "QR-Cord": "無", "Cost": 0 }
                    },
                    // A2. TSA to HND
                    {
                        "Start time": "07:15",
                        "End time": "11:10",
                        "Activity": "TSA to HND",
                        "Location": "Taipei Songshan Airport (TSA)",
                        "Coordinates": { lat: 25.0766, lng: 121.5501 }, 
                        "Owner": "amandasj.yang",
                        "Notes": "Confirmed",
                        "Details": { "Pictures url": "", "QR-Cord": "登機證連結", "Cost": 0 }
                    },
                    // A3. VJW (新活動)
                    {
                        "Start time": "11:10",
                        "End time": "11:30",
                        "Activity": "VJW (Visit Japan Web)",
                        "Location": "Haneda Airport Terminal 3 Station",
                        "Coordinates": { lat: 35.5489, lng: 139.7788 }, // 示範：羽田T3站
                        "Owner": "蘇侯翔",
                        "Notes": "Planning",
                        "Details": { 
                            "Pictures url": "", 
                            "QR-Cord": "VJW 連結: https://www.vjw.digital.go.jp/main/#/vjwpco001", 
                            "Web url": "https://www.vjw.digital.go.jp/main/#/vjwpco001",
                            "Cost": 0 
                        }
                    },
                    // A4. Insurance (新活動)
                    {
                        "Start time": "11:30",
                        "End time": "12:00",
                        "Activity": "Purchase JP Local Insurance",
                        "Location": "Haneda Airport Terminal 3 Station",
                        "Coordinates": { lat: 35.5489, lng: 139.7788 }, 
                        "Owner": "蘇侯翔",
                        "Notes": "Planning",
                        "Details": { 
                            "Pictures url": "", 
                            "QR-Cord": "保險連結", 
                            "Web url": "https://t-o.tokiomarine-nichido.co.jp/IB01/dfw/IB01/ZS3101_WC_PUB/startWC.html?__ZS_gid=COMMON&__ZS_aid=RENAR001&cd=13190093T9021000000000000UNYUHUKUSENKAI",
                            "Cost": 0 
                        }
                    },
                    // A5. Option#1: Monorail
                    {
                        "Start time": "12:00",
                        "End time": "TBD",
                        "Activity": "Option#1: Monorail",
                        "Location": "Haneda Airport Terminal 3 Station",
                        "Coordinates": { lat: 35.5489, lng: 139.7788 }, 
                        "Owner": "蘇侯翔",
                        "Notes": "Draft",
                        "Details": {
                            "Pictures url": "https://bobbyfun.tw/wp-content/uploads/pixnet/8b8e9dfd832a4af2de8cbabbc4574e8e.jpg",
                            "QR-Cord": "Monorail Ticket Link or Text",
                            "Cost": 600 
                        }
                    },
                    // A6. Option#2: Keikyu Line
                    {
                        "Start time": "12:00",
                        "End time": "TBD",
                        "Activity": "Option#2: Keikyu Line",
                        "Location": "Keikyu Tourist Information Center",
                        "Coordinates": { lat: 35.5489, lng: 139.7788 }, 
                        "Owner": "蘇侯翔",
                        "Notes": "Draft",
                        "Details": {
                            "Pictures url": "https://bobbyfun.tw/wp-content/uploads/pixnet/181906e813461a5131aa82dece8c8051.jpg",
                            "QR-Cord": "Keikyu Line Ticket Link or Text",
                            "Cost": 500 
                        }
                    },
                    // A7. JR 上野
                    {
                        "Start time": "14:30",
                        "End time": "TBD",
                        "Activity": "JR上野",
                        "Location": "JR 上野駅",
                        "Coordinates": { lat: 35.7136, lng: 139.7772 }, // 示範：JR 上野站
                        "Owner": "amandasj.yang",
                        "Notes": "Planning",
                        "Details": { "Pictures url": "", "QR-Cord": "無", "Cost": 0 }
                    },
                    // A8. JR 越後湯澤
                    {
                        "Start time": "16:00",
                        "End time": "TBD",
                        "Activity": "JR越後湯澤",
                        "Location": "越後湯澤駅",
                        "Coordinates": { lat: 36.9535, lng: 138.8258 }, // 越後湯澤站
                        "Owner": "",
                        "Notes": "",
                        "Details": { "Pictures url": "", "QR-Cord": "新幹線票務連結", "Cost": 0 }
                    },
                    // A9. Check-in Hotel
                    {
                        "Start time": "08:00",
                        "End time": "TBD",
                        "Activity": "Check-in Hotel",
                        "Location": "越後湯澤駅", // 暫定
                        "Coordinates": { lat: 36.9535, lng: 138.8258 }, 
                        "Owner": "amandasj.yang",
                        "Notes": "越後湯澤駅附近",
                        "Details": { "Pictures url": "", "QR-Cord": "飯店訂單 QR code", "Cost": 0 }
                    }
                ]
            },
            {
                "Day": "Day 2",
                "Date": "2026/01/22",
                "Activities": [
                    {
                        "Start time": "09:00",
                        "End time": "TBD",
                        "Activity": "Scean 1",
                        "Location": "待定景點 1",
                        "Coordinates": { lat: 36.95, lng: 138.82 }, 
                        "Owner": "",
                        "Notes": "",
                        "Details": { "Pictures url": "", "QR-Cord": "無", "Cost": 0 }
                    },
                    {
                        "Start time": "11:00",
                        "End time": "TBD",
                        "Activity": "Lunch",
                        "Location": "待定餐廳",
                        "Coordinates": { lat: 36.95, lng: 138.82 }, 
                        "Owner": "",
                        "Notes": "Planning",
                        "Details": { "Pictures url": "", "QR-Cord": "無", "Cost": 3000 }
                    }
                ]
            }
        ];

        // ----------------------------------------------------
        
        const formatTime = (time) => time ? time.substring(0, 5) : 'TBD';
        
        // *** Google Maps 相關函式 ***
        /** 載入 Google 地圖的函式 */
        function initMap(locationId, coordinates, locationName) {
            if (!coordinates || !coordinates.lat || !coordinates.lng) {
                document.getElementById(locationId).innerHTML = `
                    <p style="color: #dc3545; padding: 10px; text-align: center;">❌ 缺少座標，無法顯示地圖 (${locationName})</p>
                `;
                return;
            }
            
            const mapOptions = {
                center: coordinates,
                zoom: 15,
                mapTypeId: 'roadmap'
            };
            
            const map = new google.maps.Map(document.getElementById(locationId), mapOptions);
            
            new google.maps.Marker({
                position: coordinates,
                map: map,
                title: locationName
            });
        }
        
        /** 處理花費輸入 - 包含 Apps Script 連動預留 */
        function recordCost(activityId, inputElement) {
            const cost = parseFloat(inputElement.value);
            console.log(`活動 ID: ${activityId}，已記錄花費: ${cost} JPY`);
            
            // 檢查是否設定了 Apps Script URL
            if (APPS_SCRIPT_URL === "YOUR_GOOGLE_APPS_SCRIPT_DEPLOYMENT_URL") {
                 alert('⚠️ 請先設定 Google Apps Script URL 才能寫入資料！');
                 inputElement.style.backgroundColor = '#f8d7da'; // 淺紅提示
                 return;
            }

            // [TODO: 後端連動 - 實作 Google Apps Script]
            // fetch(APPS_SCRIPT_URL, {
            //     method: 'POST',
            //     mode: 'no-cors', // 避免 CORS 錯誤，雖然會隱藏響應
            //     cache: 'no-cache',
            //     headers: { 'Content-Type': 'application/json' },
            //     body: JSON.stringify({ activityId, cost })
            // })
            // .then(response => {
                inputElement.style.backgroundColor = '#d4edda'; // 淺綠表示成功
                setTimeout(() => {
                    inputElement.style.backgroundColor = 'white';
                }, 1000);
            // })
            // .catch(error => {
            //     console.error('Error sending cost to Apps Script:', error);
            //     alert('寫入資料失敗！請檢查網路或 Apps Script 設定。');
            //     inputElement.style.backgroundColor = '#f8d7da';
            // });
        }
        
        /** 渲染單個行程卡片 */
        function renderActivity(activity, index) {
            const activityId = `activity-${index}`;
            const startTime = formatTime(activity['Start time']);
            const endTime = formatTime(activity['End time']);
            const timeSlot = startTime + (endTime && endTime !== 'TBD' && endTime !== startTime ? ' - ' + endTime : '');
            
            const details = activity.Details;
            
            let photoStyle = '';
            let photoContent = '點擊展開查看詳細資訊';

            if (details && details['Pictures url']) {
                photoStyle = `background-image: url('${details['Pictures url']}');`;
                photoContent = '';
            } 

            // QR Code 連結處理
            let qrCodeLink = details['QR-Cord'] || '無資料';
            if (details['Web url']) {
                qrCodeLink = `<a href="${details['Web url']}" target="_blank" style="color: var(--primary-color); word-break: break-all;">${details['Web url']}</a>`;
            }

            return `
                <div class="activity-card-header" onclick="toggleDetailPanel('${activityId}', this)">
                    <div class="time-slot">${timeSlot}</div>
                    <div class="activity-summary">
                        <p><strong>${activity.Activity}</strong></p>
                        <p class="notes-text">地點: ${activity.Location} | 負責人: ${activity.Owner.split('@')[0] || '未定'}</p>
                    </div>
                    <span class="toggle-icon">▶</span>
                </div>
                
                <div class="activity-detail-panel" id="${activityId}">
                    <div class="detail-photo" style="${photoStyle}">${photoContent}</div>

                    <div class="map-container" id="map-${activityId}"> [地圖載入中...] </div>

                    <p style="margin-top: 15px;">🎫 <strong>票務連結/詳細資訊:</strong> ${qrCodeLink}</p>
                    
                    <div class="cost-input-group">
                        <span>💰 <strong>即時花費 (JPY):</strong></span>
                        <input 
                            type="number" 
                            id="cost-${activityId}"
                            value="${details['Cost'] || 0}"
                            placeholder="輸入金額"
                            onchange="recordCost('${activityId}', this)"
                        >
                    </div>
                    
                    <p style="margin-top: 15px; border-top: 1px dashed #eee; padding-top: 10px;">
                        <span class="notes-text">備註: ${activity.Notes || '無'}</span>
                    </p>
                </div>
            `;
        }

        /** 展開/收起面板的函式 */
        window.toggleDetailPanel = function(panelId, headerElement) {
            const panel = document.getElementById(panelId);
            const mapId = `map-${panelId}`;
            
            const isExpanded = headerElement.classList.contains('active');
            
            if (isExpanded) {
                panel.style.maxHeight = '0';
                headerElement.classList.remove('active');
            } else {
                // 展開: 確保只有一個面板展開 (可選)
                document.querySelectorAll('.activity-card-header.active').forEach(h => {
                    h.classList.remove('active');
                    h.nextElementSibling.style.maxHeight = '0';
                });
                
                // 展開當前面板
                panel.style.maxHeight = panel.scrollHeight + 'px'; 
                headerElement.classList.add('active');

                // *** 地圖初始化 (展開後才載入) ***
                const activityData = tripData.flatMap(day => day.Activities).find((_, i) => `activity-${i}` === panelId);
                if (activityData) {
                    // 使用 setTimeout 確保面板完全展開後，地圖容器才正確初始化
                    setTimeout(() => {
                        initMap(mapId, activityData.Coordinates, activityData.Location);
                    }, 500); 
                }
            }
        }
        
        // 頁面載入時執行渲染
        document.addEventListener('DOMContentLoaded', () => {
            const outputDiv = document.getElementById('itinerary-output');
            let activityIndex = 0;
            
            tripData.forEach(day => {
                const dayContainer = document.createElement('div');
                dayContainer.className = 'day-container';
                dayContainer.innerHTML = `<div class="day-header">${day.Day}：${day.Date}</div>`;

                day.Activities.forEach(activity => {
                    const activityWrapper = document.createElement('div');
                    activityWrapper.className = 'activity-wrapper';
                    activityWrapper.innerHTML = renderActivity(activity, activityIndex++);
                    dayContainer.appendChild(activityWrapper);
                });

                outputDiv.appendChild(dayContainer);
            });
        });
    </script>
    
    <script async defer
        src="https://maps.googleapis.com/maps/api/js?key=${GOOGLE_MAPS_API_KEY}&callback=Function.prototype">
    </script>
</body>
</html>
