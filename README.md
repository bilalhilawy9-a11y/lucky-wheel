[gemini-code-1780846706494.html](https://github.com/user-attachments/files/28683725/gemini-code-1780846706494.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عجلة الحظ - LIRA COIN</title>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    
    <style>
        /* --- 🚨 كود سحري لإخفاء عناصر قالب بلوجر الافتراضية 🚨 --- */
        #header-wrapper, .header-outer, #sidebar-wrapper, .sidebar-outer,
        #footer-wrapper, .footer-outer, .comment-outer, #comments,
        .post-footer, .breadcrumbs, .blog-pager, .tabs-outer, .widget {
            display: none !important;
            max-height: 0px !important;
            overflow: hidden !important;
            visibility: hidden !important;
        }
        
        /* تصفير هوامش بلوجر وإجبار الخلفية على التغير */
        html, body, .main-outer, .content-inner, .main, .post {
            background: linear-gradient(135deg, #1e1e2f, #111119) !important;
            margin: 0 !important;
            padding: 0 !important;
            border: none !important;
            width: 100% !important;
            min-height: 100vh !important;
            box-shadow: none !important;
        }

        /* --- تصميم التطبيق المصغر --- */
        .wrapper-app {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #fff;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            box-sizing: border-box;
            min-height: 100vh;
        }

        h1 {
            color: #ffd700;
            margin: 0 0 5px 0;
            font-size: 24px;
        }

        p {
            color: #aaa;
            font-size: 14px;
            margin: 0 0 25px 0;
        }

        .wheel-container {
            position: relative;
            width: 280px;
            height: 280px;
            margin-bottom: 20px;
        }

        .pointer {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 15px solid transparent;
            border-right: 15px solid transparent;
            border-top: 30px solid #ff3333;
            z-index: 10;
        }

        .wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 6px solid #ffd700;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
            background: conic-gradient(
                #ff4b5c 0deg 60deg,
                #1f4068 60deg 120deg,
                #00b4d8 120deg 180deg,
                #9b5de5 180deg 240deg,
                #f15bb5 240deg 300deg,
                #00f5d4 300deg 360deg
            );
            transition: transform 4s cubic-bezier(0.1, 0.8, 0.1, 1);
        }

        .spin-btn {
            background: linear-gradient(45deg, #ffd700, #ffae00);
            border: none;
            color: #111;
            padding: 12px 50px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 25px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 215, 0, 0.3);
            transition: 0.3s;
            margin-top: 15px;
        }

        .spin-btn:disabled {
            background: #555;
            color: #888;
            cursor: not-allowed;
            box-shadow: none;
        }

        .ad-space {
            margin-top: 25px;
            width: 100%;
            max-width: 320px;
            min-height: 50px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px dashed #555;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #666;
            font-size: 12px;
        }
    </style>
</head>
<body>

    <div class="wrapper-app">
        <h1>🎡 عجلة الحظ اليومية</h1>
        <p>أدر العجلة واربح نقاط LIRA COIN فوراً!</p>

        <div class="wheel-container">
            <div class="pointer"></div>
            <div class="wheel" id="wheel"></div>
        </div>

        <button class="spin-btn" id="spinBtn" onclick="startSpin()">اضغط للتدوير 🚀</button>

        <div class="ad-space">
            مساحة إعلانية بدعم البوت
        </div>
    </div>

    <script>
        const tg = window.Telegram.WebApp;
        tg.expand();

        const userId = tg.initDataUnsafe?.user?.id || "مستخدم تجريبي";
        let isSpinning = false;
        const wheel = document.getElementById('wheel');
        const spinBtn = document.getElementById('spinBtn');

        const prizes = [
            { text: "5 نقاط", minDegree: 0, maxDegree: 60, amount: 5 },
            { text: "50 نقطة", minDegree: 60, maxDegree: 120, amount: 50 },
            { text: "10 نقاط", minDegree: 120, maxDegree: 180, amount: 10 },
            { text: "100 نقطة", minDegree: 180, maxDegree: 240, amount: 100 },
            { text: "20 نقطة", minDegree: 240, maxDegree: 300, amount: 20 },
            { text: "حظ أوفر", minDegree: 300, maxDegree: 360, amount: 0 }
        ];

        function startSpin() {
            if (isSpinning) return;
            isSpinning = true;
            spinBtn.disabled = true;

            // 💡 للربح: يمكنك وضع كود فتح الإعلان المنبثق هنا إذا أردت
            
            const randomExtraDegree = Math.floor(Math.random() * 360);
            const totalDegree = (360 * 8) + randomExtraDegree;

            wheel.style.transform = `rotate(${totalDegree}deg)`;

            setTimeout(() => {
                const actualDegree = randomExtraDegree;
                const winningDegree = (360 - actualDegree) % 360;

                let wonPrize = prizes.find(p => winningDegree >= p.minDegree && winningDegree < p.maxDegree);
                if (!wonPrize) wonPrize = prizes[0];

                if (wonPrize.amount > 0) {
                    alert(`🎉 مبروك! لقد ربحت: ${wonPrize.text}`);
                    sendPointsToBackend(userId, wonPrize.amount);
                } else {
                    alert("😢 حظ أوفر في المرة القادمة!");
                    tg.close();
                }

                isSpinning = false;
                spinBtn.disabled = false;
            }, 4000);
        }

        function sendPointsToBackend(user, points) {
            // استبدل هذا برابط السيرفر الخاص بك لاحقاً لربط النقاط بقاعدة البيانات
            const backendUrl = "https://your-bot-server.com/api/add_points";

            fetch(backendUrl, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({
                    user_id: user,
                    points: points,
                    secret: "LIRA_SECRET"
                })
            })
            .then(res => res.json())
            .then(data => {
                tg.close();
            })
            .catch(err => {
                alert("حدث خطأ أثناء حفظ النقاط.");
                tg.close();
            });
        }
    </script>
</body>
</html>
