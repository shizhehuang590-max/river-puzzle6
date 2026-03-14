<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>過河謎題邏輯動畫演示</title>
    <style>
        body {
            font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
            background-color: #f4f7f6;
            color: #333;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        h1 {
            color: #2c3e50;
            text-align: center;
            margin-bottom: 30px;
        }
        .puzzle-container {
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            margin-bottom: 40px;
            padding: 25px;
            width: 100%;
            max-width: 900px;
        }
        .puzzle-title {
            font-size: 1.5em;
            color: #2980b9;
            margin-top: 0;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .scene {
            display: flex;
            justify-content: space-between;
            align-items: stretch;
            height: 180px;
            background-color: #e0f2f1;
            border-radius: 8px;
            overflow: hidden;
            position: relative;
            margin-bottom: 20px;
            border: 2px solid #b2dfdb;
        }
        .bank {
            width: 30%;
            background-color: #a5d6a7;
            padding: 15px;
            box-sizing: border-box;
            font-size: 28px;
            line-height: 1.4;
            display: flex;
            align-content: flex-start;
            flex-wrap: wrap;
            border-right: 4px solid #81c784;
            letter-spacing: 2px;
        }
        .bank.right {
            border-right: none;
            border-left: 4px solid #81c784;
        }
        .river {
            flex-grow: 1;
            position: relative;
            background: linear-gradient(180deg, #bbdefb 0%, #90caf9 100%);
        }
        .boat {
            position: absolute;
            bottom: 20px;
            width: 100px;
            min-height: 40px;
            background-color: #8d6e63;
            border-radius: 5px 5px 20px 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 24px;
            color: white;
            transition: left 0.8s ease-in-out;
            box-shadow: 0 5px 10px rgba(0,0,0,0.2);
            padding: 5px;
            border: 3px solid #5d4037;
        }
        /* 控制面板 */
        .controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
            border: 1px solid #dee2e6;
        }
        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s;
            font-weight: bold;
        }
        .btn:hover:not(:disabled) {
            background-color: #0056b3;
        }
        .btn:disabled {
            background-color: #cccccc;
            cursor: not-allowed;
        }
        .log-box {
            flex-grow: 1;
            margin: 0 20px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            color: #e67e22;
        }
        .step-counter {
            font-size: 14px;
            color: #666;
            margin-bottom: 5px;
        }
    </style>
</head>
<body>

    <h1>🧠 過河謎題邏輯動畫</h1>

    <div class="puzzle-container">
        <h2 class="puzzle-title">第一題：8人過河 (15步完美解)</h2>
        <div class="scene">
            <div class="bank" id="p1-left"></div>
            <div class="river">
                <div class="boat" id="p1-boat"></div>
            </div>
            <div class="bank right" id="p1-right"></div>
        </div>
        <div class="controls">
            <button class="btn" id="p1-prev" onclick="changeStep(1, -1)">⬅️ 上一步</button>
            <div style="text-align: center; flex-grow:1;">
                <div class="step-counter" id="p1-counter">步驟: 0 / 15</div>
                <div class="log-box" id="p1-log"></div>
            </div>
            <button class="btn" id="p1-next" onclick="changeStep(1, 1)">下一步 ➡️</button>
        </div>
    </div>

    <div class="puzzle-container">
        <h2 class="puzzle-title">第二題：20人史詩過河 (19步極限解)</h2>
        <div class="scene">
            <div class="bank" id="p2-left" style="font-size: 20px;"></div>
            <div class="river">
                <div class="boat" id="p2-boat" style="width: 120px; font-size: 20px;"></div>
            </div>
            <div class="bank right" id="p2-right" style="font-size: 20px;"></div>
        </div>
        <div class="controls">
            <button class="btn" id="p2-prev" onclick="changeStep(2, -1)">⬅️ 上一步</button>
            <div style="text-align: center; flex-grow:1;">
                <div class="step-counter" id="p2-counter">步驟: 0 / 19</div>
                <div class="log-box" id="p2-log"></div>
            </div>
            <button class="btn" id="p2-next" onclick="changeStep(2, 1)">下一步 ➡️</button>
        </div>
    </div>

    <script>
        // --- 狀態資料庫 ---
        // 船的位置："left" 為 5%, "right" 為 70% (針對P1) 或 65% (針對P2)

        const p1_data = [
            { L:"👨👩👦👦👧👧🧑‍🔧🐕", B:"", R:"", pos:"left", log:"初始狀態：準備過河" },
            { L:"👩👦👧👧🧑‍🔧🐕", B:"👨👦", R:"", pos:"right", log:"第 1 步：爸爸帶兒子1過河 (避開狗，優先運送兒子)" },
            { L:"👩👦👧👧🧑‍🔧🐕", B:"👨", R:"👦", pos:"left", log:"第 2 步：爸爸單獨回來" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨👦", R:"👦", pos:"right", log:"第 3 步：爸爸帶兒子2過河" },
            { L:"👩👧👧🧑‍🔧🐕", B:"👨", R:"👦👦", pos:"left", log:"第 4 步：爸爸單獨回來" },
            { L:"👧👧🧑‍🔧🐕", B:"👨👩", R:"👦👦", pos:"right", log:"第 5 步：爸爸與媽媽過河 (為僕人鋪路)" },
            { L:"👧👧🧑‍🔧🐕", B:"👩", R:"👨👦👦", pos:"left", log:"第 6 步：媽媽單獨回來" },
            { L:"👩👧👧", B:"🧑‍🔧🐕", R:"👨👦👦", pos:"right", log:"第 7 步：僕人帶狗過河 (右岸有爸爸接應)" },
            { L:"👩👧👧", B:"👨", R:"👦👦🧑‍🔧🐕", pos:"left", log:"第 8 步：爸爸單獨回來交接" },
            { L:"👧👧", B:"👨👩", R:"👦👦🧑‍🔧🐕", pos:"right", log:"第 9 步：爸爸與媽媽再次過河" },
            { L:"👧👧", B:"👩", R:"👨👦👦🧑‍🔧🐕", pos:"left", log:"第 10 步：媽媽單獨回來 (準備接女兒)" },
            { L:"👧", B:"👩👧", R:"👨👦👦🧑‍🔧🐕", pos:"right", log:"第 11 步：媽媽帶女兒1過河" },
            { L:"👧", B:"🧑‍🔧🐕", R:"👨👩👦👦👧", pos:"left", log:"第 12 步：僕人帶狗回來 (利用狗單獨安全的特性)" },
            { L:"🐕", B:"🧑‍🔧👧", R:"👨👩👦👦👧", pos:"right", log:"第 13 步：僕人帶女兒2過河 (狗單獨在左岸非常安全)" },
            { L:"🐕", B:"🧑‍🔧", R:"👨👩👦👦👧👧", pos:"left", log:"第 14 步：僕人單獨回來接狗" },
            { L:"", B:"🧑‍🔧🐕", R:"👨👩👦👦👧👧", pos:"right", log:"第 15 步：僕人帶狗過河，全員安全抵達！" }
        ];

        const p2_data = [
            { L:"👨👩👴👵👦👦👦👦👧👧👧👧🧑‍🔧🧑‍✈️🐕🐶👮🦹👩‍🍼👶", B:"", R:"", pos:"left", log:"初始狀態：20人史詩級大遷徙" },
            { L:"👨👩👴👵👦👦👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👦👦", R:"", pos:"right", log:"第 1 步：駕駛V2 帶 兒子1,2 過河" },
            { L:"👨👩👴👵👦👦👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦", pos:"left", log:"第 2 步：駕駛V2 回來" },
            { L:"👨👩👴👵👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👦👦", R:"👦👦", pos:"right", log:"第 3 步：駕駛V2 帶 兒子3,4 過河" },
            { L:"👨👩👴👵👧👧👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦", pos:"left", log:"第 4 步：駕駛V2 回來" },
            { L:"👨👩👴👵👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👧👧", R:"👦👦👦👦", pos:"right", log:"第 5 步：駕駛V2 帶 女兒1,2 過河" },
            { L:"👨👩👴👵👧👧🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦👧👧", pos:"left", log:"第 6 步：駕駛V2 回來" },
            { L:"👨👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👧👧", R:"👦👦👦👦👧👧", pos:"right", log:"第 7 步：駕駛V2 帶 女兒3,4 過河" },
            { L:"👨👩👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👦👦👦👦👧👧👧👧", pos:"left", log:"第 8 步：駕駛V2 回來 (孩子全數轉移完畢)" },
            { L:"👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👨👩", R:"👦👦👦👦👧👧👧👧", pos:"right", log:"第 9 步：駕駛V2 帶 父母 過河 (父母互相牽制)" },
            { L:"👴👵🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"第 10 步：駕駛V2 回來" },
            { L:"🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️👴👵", R:"👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"第 11 步：駕駛V2 帶 爺奶 過河 (爺奶互相牽制)" },
            { L:"🧑‍🔧🐕🐶👮🦹👩‍🍼👶", B:"🧑‍✈️", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"第 12 步：駕駛V2 回來" },
            { L:"🧑‍🔧🐕🐶👮🦹", B:"🧑‍✈️👩‍🍼👶", R:"👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"第 13 步：駕駛V2 帶 保姆與嬰兒 過河" },
            { L:"🧑‍🔧🐕🐶👮🦹", B:"🧑‍✈️", R:"👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"第 14 步：駕駛V2 回來" },
            { L:"🧑‍🔧🐕🐶", B:"🧑‍✈️👮🦹", R:"👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"第 15 步：駕駛V2 帶 警察與小偷 過河" },
            { L:"🧑‍🔧🐕🐶", B:"🧑‍✈️", R:"👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"第 16 步：駕駛V2 回來 (左岸只剩僕人1與雙犬)" },
            { L:"🐶", B:"🧑‍✈️🧑‍🔧🐕", R:"👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"第 17 步：駕駛V2 帶 僕人1與狗1 過河 (留一狗獨處，安全)" },
            { L:"🐶", B:"🧑‍✈️", R:"🧑‍🔧🐕👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"left", log:"第 18 步：駕駛V2 回來接最後一隻狗" },
            { L:"", B:"🧑‍✈️🐶", R:"🧑‍🔧🐕👮🦹👩‍🍼👶👴👵👨👩👦👦👦👦👧👧👧👧", pos:"right", log:"第 19 步：駕駛V2 帶 狗2 過河！20人完美通關！" }
        ];

        let p1_current = 0;
        let p2_current = 0;

        function renderStep(puzId) {
            let state, currentStep, totalSteps, boatMaxRight;
            
            if (puzId === 1) {
                state = p1_data[p1_current];
                currentStep = p1_current;
                totalSteps = p1_data.length - 1;
                boatMaxRight = "calc(100% - 110px)";
            } else {
                state = p2_data[p2_current];
                currentStep = p2_current;
                totalSteps = p2_data.length - 1;
                boatMaxRight = "calc(100% - 130px)";
            }

            // 更新畫面元素
            document.getElementById(`p${puzId}-left`).innerText = state.L;
            document.getElementById(`p${puzId}-right`).innerText = state.R;
            document.getElementById(`p${puzId}-boat`).innerText = state.B;
            document.getElementById(`p${puzId}-log`).innerText = state.log;
            document.getElementById(`p${puzId}-counter`).innerText = `步驟: ${currentStep} / ${totalSteps}`;

            // 移動船隻
            const boatEl = document.getElementById(`p${puzId}-boat`);
            if (state.pos === "left") {
                boatEl.style.left = "10px";
            } else {
                boatEl.style.left = boatMaxRight;
            }

            // 按鈕狀態控制
            document.getElementById(`p${puzId}-prev`).disabled = (currentStep === 0);
            document.getElementById(`p${puzId}-next`).disabled = (currentStep === totalSteps);
        }

        function changeStep(puzId, direction) {
            if (puzId === 1) {
                p1_current += direction;
                renderStep(1);
            } else {
                p2_current += direction;
                renderStep(2);
            }
        }

        // 初始化
        window.onload = () => {
            renderStep(1);
            renderStep(2);
        };
    </script>
</body>
</html>
