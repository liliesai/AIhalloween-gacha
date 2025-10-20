# AIhalloween-gacha
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>うちの子ハロウィン化！衣装＆シチュエーションプロンプトガチャ</title>
    <style>
        body { font-family: 'Helvetica Neue', Arial, sans-serif; background-color: #1a1a2e; color: #e0e0e0; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 20px; box-sizing: border-box; }
        .container { background-color: #16213e; padding: 30px; border-radius: 15px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5); max-width: 800px; width: 100%; text-align: center; border: 2px solid #5d3a9b; }
        h1 { color: #9d78ff; font-size: 2.2em; margin-bottom: 10px; text-shadow: 2px 2px 4px #0f3460; }
        p.description { color: #c0c0c0; margin-bottom: 30px; background-color: #0f3460; padding: 10px; border-radius: 5px; border-left: 4px solid #9d78ff; text-align: left; }
        .gacha-button { background: linear-gradient(45deg, #9d78ff, #e94560); color: white; border: none; padding: 15px 30px; font-size: 1.2em; font-weight: bold; border-radius: 50px; cursor: pointer; transition: transform 0.2s, box-shadow 0.2s; margin-bottom: 30px; box-shadow: 0 5px 15px rgba(157, 120, 255, 0.4); }
        .gacha-button:active { transform: scale(0.95); }
        .result-area { background-color: #0f3460; border-radius: 10px; padding: 20px; margin-top: 20px; text-align: left; border: 1px solid #533483; }
        .result-title { color: #9d78ff; font-size: 1.2em; font-weight: bold; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; }
        .copy-button { background-color: #e94560; color: white; border: none; padding: 8px 15px; border-radius: 5px; cursor: pointer; font-size: 0.9em; transition: background-color 0.2s; }
        .copy-button:active { background-color: #c33c52; }
        textarea { width: 100%; height: 120px; background-color: #1a1a2e; border: 1px solid #533483; color: #e0e0e0; border-radius: 5px; padding: 10px; font-size: 1em; resize: vertical; box-sizing: border-box; margin-bottom: 15px; }
        .prompt-components { margin-top: 20px; text-align: left; font-size: 0.9em; color: #a0a0a0; }
        .prompt-components ul { list-style: none; padding: 0; display: flex; flex-wrap: wrap; gap: 10px; }
        .prompt-components li { background-color: #0f3460; padding: 5px 10px; border-radius: 15px; border: 1px solid #533483; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎃 うちの子ハロウィン化プロンプトガチャ 🎃</h1>
        <p class="description">あなただけのキャラクターをハロウィン仕様に！<br>下のボタンで衣装や背景のプロンプトを生成します。お手持ちのキャラクタープロンプトの後ろにカンマ(,)で区切って付け足して使ってくださいね！</p>
        <button class="gacha-button" onclick="generatePrompt()">衣装とシチュエーションを生成！</button>
        <div id="result" style="display: none;">
            <div class="result-area">
                <div class="result-title">
                    <span>ハロウィン要素プロンプト</span>
                    <button class="copy-button" onclick="copyToClipboard('prompt')">コピー</button>
                </div>
                <textarea id="prompt" readonly placeholder="例：(masterpiece, 1boy, silver hair), [ここに生成されたプロンプトを貼り付け]"></textarea>
                <div class="result-title">
                    <span>推奨ネガティブプロンプト</span>
                    <button class="copy-button" onclick="copyToClipboard('negative_prompt')">コピー</button>
                </div>
                <textarea id="negative_prompt" readonly></textarea>
            </div>
            <div class="prompt-components">
                <p><strong>今回の組み合わせ：</strong></p>
                <ul id="components-list"></ul>
            </div>
        </div>
    </div>
    <script>
        const costumes = ["vampire costume", "devil costume", "werewolf costume", "wizard costume", "grim reaper costume", "pirate costume", "ghost prince costume", "black cat kemonomimi costume", "mad scientist costume", "frankenstein's monster costume", "mummy costume", "gothic aristocrat", "jiangshi (chinese zombie) costume", "scarecrow costume"];
        const backgrounds = ["in a pumpkin patch at night", "in a spooky foggy forest", "in an old gothic castle", "at a haunted mansion party", "on a dark street lit by jack-o'-lanterns", "in a cemetery under the full moon", "in a mad scientist's laboratory", "in a grand library with floating candles", "in a dark fantasy throne room"];
        const poses = ["smirking confidently", "reaching out a hand towards the viewer", "brandishing a cape", "looking out a window melancholically", "holding a scythe over shoulder", "offering candy with a mischievous smile", "casting a spell", "winking playfully", "sitting on a throne", "leaning against a wall coolly", "a dynamic pose with magic effects", "holding a jack-o'-lantern"];
        const atmospheres = ["dark, mysterious, cinematic lighting", "bewitching, alluring, enchanting", "pop, cheerful, colorful", "cool, stylish, monochrome with accent color", "gothic, solemn, dramatic shadows", "cute, slightly horror, playful", "epic, fantasy, glowing lights"];
        const details = ["jack-o'-lanterns", "flying bats", "spider webs", "full moon", "glowing eyes", "mist", "floating ghosts", "scattered candy", "old books", "potion bottles"];
        function getRandomElement(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
        function generatePrompt() {
            const selected = { costume: getRandomElement(costumes), background: getRandomElement(backgrounds), pose: getRandomElement(poses), atmosphere: getRandomElement(atmospheres), detail1: getRandomElement(details), detail2: getRandomElement(details.filter(d => d !== this.detail1)) };
            document.getElementById('prompt').value = [`wearing a ${selected.costume}`, selected.background, selected.pose, selected.atmosphere, selected.detail1, selected.detail2].join(", ");
            document.getElementById('negative_prompt').value = "low quality, worst quality, normal quality, nsfw, text, signature, watermark, username, artist name, fan art, copyrighted character, existing character, character name, bad hands, bad anatomy, bad proportions, ugly, extra limbs, fused fingers, blurry, jpeg artifacts, monochrome, NG_DeepNegative_V1_75T";
            const componentsList = document.getElementById('components-list');
            componentsList.innerHTML = `<li>コスプレ: ${selected.costume}</li><li>背景: ${selected.background}</li><li>ポーズ: ${selected.pose}</li><li>雰囲気: ${selected.atmosphere}</li>`;
            document.getElementById('result').style.display = 'block';
        }
        function copyToClipboard(elementId) {
            const textArea = document.getElementById(elementId);
            const tempInput = document.createElement('textarea');
            tempInput.value = textArea.value;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            alert((elementId === 'prompt' ? 'プロンプト' : 'ネガティブプロンプト') + 'をコピーしました！');
        }
    </script>
</body>
</html>
