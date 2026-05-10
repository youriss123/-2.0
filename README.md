<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>母亲节快乐 🌸</title>
    <style>
        :root {
            --pink-light: #fff0f3;
            --pink: #f8d5da;
            --pink-deep: #e8b4b8;
            --rose: #d4959b;
            --rose-dark: #b87a80;
            --text-dark: #4a2c2c;
            --text-medium: #6b3d3d;
            --text-light: #8b5e5e;
            --paper: #fdf8f4;
            --paper-line: #e8ddd4;
            --gold: #c8966e;
            --white: #fffbfb;
            --shadow-soft: 0 4px 20px rgba(180, 120, 130, 0.18);
            --shadow-card: 0 8px 32px rgba(160, 100, 110, 0.22);
            --shadow-btn: 0 4px 16px rgba(200, 130, 140, 0.35);
            --transition-smooth: 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'STKaiti', 'KaiTi', serif;
            background: linear-gradient(170deg, #fce4e9 0%, #fdf0f3 20%, #fff5f6 40%, #fef0f2 60%, #fbe8ec 80%, #f9dfe5 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            overflow-y: auto;
            position: relative;
            -webkit-tap-highlight-color: transparent;
            user-select: none;
            -webkit-user-select: none;
            cursor: default;
        }

        #petals-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .petal {
            position: absolute;
            top: -60px;
            pointer-events: none;
            animation: fall linear forwards;
            opacity: 0.85;
            filter: blur(0.5px);
        }

        @keyframes fall {
            0% {
                transform: translateY(-60px) rotate(0deg) translateX(0px);
                opacity: 0.9;
            }
            15% {
                opacity: 1;
            }
            50% {
                transform: translateY(50vh) rotate(200deg) translateX(80px);
                opacity: 0.8;
            }
            75% {
                transform: translateY(75vh) rotate(340deg) translateX(-40px);
                opacity: 0.55;
            }
            100% {
                transform: translateY(105vh) rotate(520deg) translateX(30px);
                opacity: 0;
            }
        }

        #main-container {
            position: relative;
            z-index: 1;
            width: 92vw;
            max-width: 520px;
            min-height: 560px;
            perspective: 1200px;
        }

        .screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            background: var(--white);
            border-radius: 24px;
            box-shadow: var(--shadow-card);
            padding: 36px 28px 32px;
            transition: all var(--transition-smooth);
            opacity: 0;
            transform: translateY(30px) scale(0.96);
            pointer-events: none;
            z-index: 1;
            min-height: 520px;
            display: flex;
            flex-direction: column;
            align-items: center;
            border: 1.5px solid rgba(220, 180, 185, 0.35);
        }

        .screen.active {
            opacity: 1;
            transform: translateY(0) scale(1);
            pointer-events: all;
            z-index: 10;
            position: relative;
        }

        #screen-cover {
            text-align: center;
            justify-content: center;
            gap: 18px;
            background: linear-gradient(180deg, #fffbfc 0%, #fff5f7 30%, #fef0f3 70%, #fde8ec 100%);
            border: 2px solid rgba(220, 170, 180, 0.45);
            position: relative;
            overflow: hidden;
        }

        #screen-cover::before {
            content: '';
            position: absolute;
            top: -80px;
            right: -60px;
            width: 200px;
            height: 200px;
            background: radial-gradient(circle, rgba(240, 180, 190, 0.25) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }
        #screen-cover::after {
            content: '';
            position: absolute;
            bottom: -50px;
            left: -50px;
            width: 180px;
            height: 180px;
            background: radial-gradient(circle, rgba(235, 170, 180, 0.2) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        .cover-icon-row {
            font-size: 48px;
            letter-spacing: 10px;
            animation: float-gentle 3s ease-in-out infinite;
            position: relative;
            z-index: 1;
        }

        @keyframes float-gentle {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-14px);
            }
        }

        .cover-title {
            font-size: 2.4em;
            font-weight: 700;
            color: var(--rose-dark);
            letter-spacing: 3px;
            position: relative;
            z-index: 1;
            text-shadow: 0 2px 8px rgba(180, 120, 130, 0.2);
            line-height: 1.3;
        }
        .cover-subtitle {
            font-size: 1.1em;
            color: var(--text-medium);
            letter-spacing: 2px;
            position: relative;
            z-index: 1;
            font-weight: 400;
        }
        .cover-date {
            font-size: 0.9em;
            color: var(--text-light);
            letter-spacing: 1px;
            position: relative;
            z-index: 1;
            margin-top: 2px;
        }
        .cover-decor {
            font-size: 28px;
            letter-spacing: 6px;
            position: relative;
            z-index: 1;
            animation: float-gentle 3.5s ease-in-out infinite reverse;
        }

        .btn-open {
            position: relative;
            z-index: 1;
            margin-top: 8px;
            padding: 16px 44px;
            font-size: 1.2em;
            letter-spacing: 2px;
            background: linear-gradient(135deg, #e8b4b8 0%, #d4959b 50%, #c8808a 100%);
            color: #fff;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            font-weight: 600;
            box-shadow: var(--shadow-btn);
            transition: all 0.35s ease;
            animation: pulse-btn 2.4s ease-in-out infinite;
        }
        .btn-open:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 28px rgba(200, 120, 135, 0.5);
            background: linear-gradient(135deg, #ecbcc0 0%, #dba0a6 50%, #cf8a93 100%);
        }
        .btn-open:active {
            transform: scale(0.95);
            box-shadow: 0 3px 12px rgba(200, 120, 135, 0.4);
            transition: all 0.12s ease;
        }

        @keyframes pulse-btn {
            0%, 100% {
                box-shadow: 0 4px 16px rgba(200, 130, 140, 0.35);
            }
            50% {
                box-shadow: 0 8px 32px rgba(200, 130, 145, 0.6), 0 0 0 12px rgba(220, 160, 170, 0.12);
            }
        }

        #screen-letter {
            background: var(--paper);
            border: 2px solid rgba(200, 170, 160, 0.4);
            padding: 28px 24px 28px;
            align-items: stretch;
            gap: 14px;
            background-image: repeating-linear-gradient(0deg,
                    transparent,
                    transparent 31px,
                    var(--paper-line) 31px,
                    var(--paper-line) 32px);
            background-position: 0 50px;
            box-shadow: var(--shadow-card), inset 0 0 0 1px rgba(220, 190, 180, 0.25);
            max-height: 75vh;
            overflow-y: auto;
            scroll-behavior: smooth;
        }

        #screen-letter::-webkit-scrollbar {
            width: 5px;
        }
        #screen-letter::-webkit-scrollbar-track {
            background: transparent;
            border-radius: 10px;
        }
        #screen-letter::-webkit-scrollbar-thumb {
            background: rgba(200, 160, 165, 0.4);
            border-radius: 10px;
        }

        .letter-header {
            text-align: center;
            font-size: 1.5em;
            font-weight: 700;
            color: var(--rose-dark);
            letter-spacing: 3px;
            padding-top: 6px;
            line-height: 1.5;
        }
        .letter-salutation {
            font-size: 1.15em;
            color: var(--text-dark);
            margin-top: 6px;
            letter-spacing: 1.5px;
            font-weight: 500;
            line-height: 2;
        }
        .letter-body {
            font-size: 1.02em;
            color: var(--text-medium);
            line-height: 2;
            letter-spacing: 0.8px;
            text-align: justify;
            padding: 0 2px;
            font-weight: 400;
        }
        .letter-body .indent {
            text-indent: 2em;
            display: block;
            margin-bottom: 0.3em;
        }
        .letter-body .highlight {
            color: var(--rose-dark);
            font-weight: 600;
            letter-spacing: 1px;
        }
        .letter-signature {
            text-align: right;
            margin-top: 18px;
            font-size: 1.05em;
            color: var(--text-dark);
            letter-spacing: 2px;
            font-weight: 500;
            line-height: 2.2;
        }
        .letter-emoji-row {
            text-align: center;
            font-size: 26px;
            letter-spacing: 8px;
            margin: 10px 0;
        }

        .btn-row {
            display: flex;
            gap: 14px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 4px;
        }
        .btn-secondary {
            padding: 12px 28px;
            font-size: 1em;
            letter-spacing: 1.5px;
            background: #fff;
            color: var(--rose-dark);
            border: 2px solid var(--pink-deep);
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            font-weight: 500;
            transition: all 0.3s ease;
            box-shadow: 0 2px 10px rgba(180, 120, 130, 0.12);
        }
        .btn-secondary:hover {
            background: var(--pink-light);
            border-color: var(--rose);
            transform: translateY(-2px);
            box-shadow: 0 5px 18px rgba(180, 120, 130, 0.22);
        }
        .btn-secondary:active {
            transform: scale(0.94);
            transition: all 0.1s ease;
        }
        .btn-primary-sm {
            padding: 12px 28px;
            font-size: 1em;
            letter-spacing: 1.5px;
            background: linear-gradient(135deg, #e8b4b8 0%, #d4959b 100%);
            color: #fff;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-family: inherit;
            font-weight: 600;
            transition: all 0.3s ease;
            box-shadow: var(--shadow-btn);
        }
        .btn-primary-sm:hover {
            transform: translateY(-2px);
            box-shadow: 0 7px 24px rgba(200, 120, 135, 0.45);
        }
        .btn-primary-sm:active {
            transform: scale(0.94);
            transition: all 0.1s ease;
        }

        #screen-blessing {
            text-align: center;
            justify-content: center;
            gap: 16px;
            background: linear-gradient(180deg, #fffbfc 0%, #fff4f6 40%, #fef0f3 100%);
            border: 2px solid rgba(220, 170, 180, 0.4);
            position: relative;
            overflow: hidden;
        }
        #screen-blessing::before {
            content: '';
            position: absolute;
            width: 250px;
            height: 250px;
            background: radial-gradient(circle, rgba(240, 175, 185, 0.22) 0%, transparent 70%);
            border-radius: 50%;
            top: -60px;
            left: -60px;
            pointer-events: none;
            z-index: 0;
        }
        #screen-blessing::after {
            content: '';
            position: absolute;
            width: 200px;
            height: 200px;
            background: radial-gradient(circle, rgba(235, 165, 175, 0.18) 0%, transparent 70%);
            border-radius: 50%;
            bottom: -40px;
            right: -40px;
            pointer-events: none;
            z-index: 0;
        }

        .blessing-icon-big {
            font-size: 64px;
            animation: float-gentle 3s ease-in-out infinite;
            position: relative;
            z-index: 1;
        }
        .blessing-title {
            font-size: 2em;
            font-weight: 700;
            color: var(--rose-dark);
            letter-spacing: 2px;
            position: relative;
            z-index: 1;
        }
        .blessing-text {
            font-size: 1.1em;
            color: var(--text-medium);
            line-height: 2;
            letter-spacing: 1px;
            position: relative;
            z-index: 1;
            max-width: 380px;
        }
        .blessing-hearts {
            font-size: 36px;
            letter-spacing: 8px;
            animation: float-gentle 3.5s ease-in-out infinite reverse;
            position: relative;
            z-index: 1;
        }

        @media (max-width: 480px) {
            .screen {
                padding: 24px 18px 22px;
                border-radius: 20px;
                min-height: 460px;
            }
            .cover-title {
                font-size: 1.8em;
                letter-spacing: 2px;
            }
            .cover-icon-row {
                font-size: 36px;
                letter-spacing: 6px;
            }
            .btn-open {
                padding: 14px 34px;
                font-size: 1.05em;
            }
            #screen-letter {
                padding: 18px 14px 18px;
                background-image: repeating-linear-gradient(0deg,
                        transparent,
                        transparent 28px,
                        var(--paper-line) 28px,
                        var(--paper-line) 29px);
                background-position: 0 42px;
                max-height: 68vh;
            }
            .letter-header {
                font-size: 1.25em;
                letter-spacing: 2px;
            }
            .letter-body {
                font-size: 0.93em;
                line-height: 1.85;
            }
            .letter-signature {
                font-size: 0.95em;
            }
            .btn-secondary,
            .btn-primary-sm {
                padding: 10px 20px;
                font-size: 0.9em;
                letter-spacing: 1px;
            }
            .blessing-title {
                font-size: 1.5em;
            }
            .blessing-icon-big {
                font-size: 48px;
            }
            .blessing-text {
                font-size: 0.95em;
                line-height: 1.8;
            }
        }
    </style>
</head>
<body>
    <div id="petals-container"></div>
    <div id="main-container">
        <!-- 封面 -->
        <div class="screen active" id="screen-cover">
            <div class="cover-icon-row">🌸💐🌷</div>
            <div class="cover-title">母亲节快乐</div>
            <div class="cover-subtitle">献给我最亲爱的妈妈</div>
            <div class="cover-decor">💗✨💗</div>
            <div class="cover-date">2026年5月10日 · 母亲节</div>
            <button class="btn-open" id="btn-open-letter">💌 打开心意 <span class="btn-icon">❤️</span></button>
        </div>
        <!-- 信件 -->
        <div class="screen" id="screen-letter">
            <div class="letter-header">📜 给妈妈的一封信</div>
            <div class="letter-emoji-row">💌✉️💗</div>
            <div class="letter-salutation">亲爱的妈妈：</div>
            <div class="letter-body">
                <span class="indent">时光如一条静静流淌的河，悄无声息地带走了岁月，却始终带不走您在我生命中刻下的那些温暖印记。又是一年母亲节，我坐在窗前，看窗外花影摇曳，忽然很想给您写这封信。</span>
                <span class="indent">还记得儿时，<span class="highlight">您的怀抱是我最安心的港湾</span>。那些雨夜里，您轻轻拍着我入睡的手掌温度；那些清晨里，您早早起床为我准备早餐时厨房里飘来的香气；那些黄昏里，您站在门口等我放学归来的身影——这些画面，经年累月，已在心底长成了一片温柔的花园。</span>
                <span class="indent">您用一双勤劳的手，为我撑起了一片无风无雨的晴空。<span class="highlight">深夜的灯光下，是您为我缝补衣裳的专注侧影；寒冬的被窝里，是您悄悄塞进的热水袋带来的暖意。</span>每一个看似平凡的日常，都是您倾注了无数心血的深情。而我，在很长一段时间里，竟将这些都当作了理所当然。</span>
                <span class="indent">如今我已长大，走过了您曾走过的路，才真正懂得——<span class="highlight">原来爱，就藏在那些最不起眼的细节里。</span>藏在您眼角的细纹里，那是岁月为您的温柔刻下的勋章；藏在您鬓边的白发里，那是时光对您的辛劳留下的见证；藏在每一次电话那头“记得好好吃饭”“天冷多穿衣”的叮嘱里，那是跨越千山万水也割不断的牵挂。</span>
                <span class="indent">妈妈，谢谢您。谢谢您给了我生命，更谢谢您<span class="highlight">用一生的时光，教会我如何去爱、如何去生活、如何成为一个温暖的人。</span>您的善良、坚韧与包容，是我人生中最宝贵的财富，也是我前行路上最明亮的灯塔。</span>
                <span class="indent">我知道，再多的言语也无法完全表达我对您的感激。但在这个特别的日子里，我还是想认认真真地对您说一句——<span class="highlight">妈妈，我爱您，胜过世间一切美好的词汇。</span></span>
            </div>
            <div class="letter-signature">
                永远爱您的孩子&nbsp;&nbsp;敬上<br>2026年5月10日&nbsp;🌸
            </div>
            <div class="letter-emoji-row">💐🌸🌷💗✨</div>
            <div class="btn-row">
                <button class="btn-secondary" id="btn-back-cover">⬅ 返回封面</button>
                <button class="btn-primary-sm" id="btn-to-blessing">继续 ❤️</button>
            </div>
        </div>
        <!-- 祝福页 -->
        <div class="screen" id="screen-blessing">
            <div class="blessing-icon-big">👩‍👧‍👦💖</div>
            <div class="blessing-title">愿时光温柔以待</div>
            <div class="blessing-hearts">❤️💗💕💝💖</div>
            <div class="blessing-text">
                愿岁月对您温柔一些，再温柔一些。<br>
                愿您的笑容永远如春花般灿烂，<br>
                愿健康与幸福常伴您左右。<br>
                您陪我长大，我陪您变老。<br>
                妈妈，母亲节快乐！🎉
            </div>
            <div class="blessing-hearts">🌸✨💐✨🌸</div>
            <div class="btn-row">
                <button class="btn-secondary" id="btn-back-letter">⬅ 再看一遍信</button>
                <button class="btn-primary-sm" id="btn-restart">🔄 回到首页</button>
            </div>
        </div>
    </div>

    <script>
        (function() {
            // 获取三个屏幕元素
            const screens = {
    封面：document.getElementById('screen-cover'),
    字母：document.getElementById('screen-letter'),
    祝福：document.getElementById('screen-blessing')
            };
            let current = 'cover';

            // 核心切换函数（简洁可靠）
            function switchScreen(from, to) {
                const fromEl = screens[from];
                const toEl = screens[to];
                if (!fromEl || !toEl) return;

                fromEl.classList.remove('active');
                toEl.classList.add('active');
                current = to;

                // 滚动到顶部（如果信或祝福页有滚动）
                if (to === 'letter' && screens.letter) {
                    screens.letter.scrollTop = 0;
                }
                if (to === 'blessing' && screens.blessing) {
                    screens.blessing.scrollTop = 0;
                }
            }

            // 绑定按钮事件
            document.getElementById('btn-open-letter').addEventListener('click', () => switchScreen('cover', 'letter'));
            document.getElementById('btn-back-cover').addEventListener('click', () => switchScreen('letter', 'cover'));
            document.getElementById('btn-to-blessing').addEventListener('click', () => switchScreen('letter', 'blessing'));
            document.getElementById('btn-back-letter').addEventListener('click', () => switchScreen('blessing', 'letter'));
            document.getElementById('btn-restart').addEventListener('click', () => switchScreen('blessing', 'cover'));

            // 飘落花瓣（定时生成）
            const petalsContainer = document.getElementById('petals-container');
    函数 创建花瓣() {
                const emojis = ['🌸', '💗', '🌷', '💮', '🌺', '💕', '✨'];
                const petal = document.createElement('span');
    花瓣.className = '花瓣';
                petal.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                petal.style.left = Math.random() * 100 + '%';
                petal.style.fontSize = (16 + Math.random() * 20) + 'px';
                petal.style.animationDuration = (8 + Math.random() * 12) + 's';
    花瓣容器.appendChild(花瓣);
                // 清理超出动画时间的元素
                setTimeout(() => {
    如果 (花瓣的父节点) 花瓣.remove();
                }, 20000);
            }
            // 初始批量生成
            for (let i = 0; i < 15; i++) {
                setTimeout(createPetal, i * 250);
            }
            // 持续补充
            setInterval(createPetal, 2200);

            // 点击空白区域出现爱心
            document.addEventListener('click', function(e) {
                // 避免与按钮交互冲突（按钮本身已有功能）
                if (e.target.tagName === 'BUTTON') return;
                const heart = document.createElement('span');
                heart.textContent = '❤️';
                heart.style.cssText = `
                    position: fixed;
                    left: ${e.clientX - 15}px;
                    top: ${e.clientY - 15}px;
                    font-size: 28px;
                    pointer-events: none;
                    z-index: 999;
                    animation: floatUp 1.5s ease-out forwards;
                `;
                document.body.appendChild(heart);
                setTimeout(() => {
                    if (heart.parentNode) heart.remove();
                }, 1500);
            });

            // 补充上浮动画的keyframes
            const styleSheet = document.createElement('style');
            styleSheet.textContent = `
                @keyframes floatUp {
                    0% { opacity: 1; transform: translateY(0) scale(0.8); }
                    100% { opacity: 0; transform: translateY(-150px) scale(1.2); }
                }
            `;
            document.head.appendChild(styleSheet);
        })();
    </script>
</body>
</html>
