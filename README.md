<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Jumpifurz Download">
    <title>Jumpifurz – Download</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --blue: #2563eb;
            --blue-dark: #1d4ed8;
            --blue-light: #60a5fa;
            --bg: #07111f;
            --card: rgba(15, 30, 50, 0.78);
            --text: #f8fafc;
            --muted: #94a3b8;
            --border: rgba(96, 165, 250, 0.18);
        }

        body {
            min-height: 100vh;
            font-family: Arial, sans-serif;
            color: var(--text);
            background:
                radial-gradient(circle at 20% 20%, rgba(37, 99, 235, 0.25), transparent 30%),
                radial-gradient(circle at 80% 70%, rgba(59, 130, 246, 0.18), transparent 30%),
                var(--bg);
            overflow-x: hidden;
        }

        .background {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: -1;
            overflow: hidden;
        }

        .circle {
            position: absolute;
            border-radius: 50%;
            opacity: 0.25;
        }

        .circle.one {
            width: 300px;
            height: 300px;
            background: #2563eb;
            top: -100px;
            left: -80px;
            filter: blur(2px);
        }

        .circle.two {
            width: 400px;
            height: 400px;
            background: #3b82f6;
            right: -150px;
            bottom: -150px;
            filter: blur(2px);
        }

        nav {
            width: min(1100px, 92%);
            margin: auto;
            padding: 25px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 21px;
            font-weight: 800;
        }

        .logo-icon {
            width: 38px;
            height: 38px;
            display: grid;
            place-items: center;
            border-radius: 12px;
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            box-shadow: 0 8px 25px rgba(37, 99, 235, 0.35);
            font-size: 22px;
        }

        .nav-badge {
            padding: 8px 14px;
            border: 1px solid var(--border);
            border-radius: 999px;
            color: #bfdbfe;
            background: rgba(37, 99, 235, 0.08);
            font-size: 13px;
        }

        .hero {
            width: min(1100px, 92%);
            margin: 70px auto 0;
            text-align: center;
        }

        .tag {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 8px 14px;
            border-radius: 999px;
            background: rgba(37, 99, 235, 0.12);
            border: 1px solid var(--border);
            color: #93c5fd;
            font-size: 13px;
            margin-bottom: 22px;
        }

        .dot {
            width: 7px;
            height: 7px;
            background: #60a5fa;
            border-radius: 50%;
            box-shadow: 0 0 12px #60a5fa;
        }

        h1 {
            max-width: 800px;
            margin: auto;
            font-size: clamp(42px, 7vw, 76px);
            line-height: 1;
            letter-spacing: -3px;
        }

        h1 span {
            color: #60a5fa;
        }

        .hero-text {
            max-width: 600px;
            margin: 24px auto 0;
            color: var(--muted);
            font-size: 17px;
            line-height: 1.7;
        }

        .download-card {
            width: min(650px, 92%);
            margin: 50px auto;
            padding: 30px;
            background: var(--card);
            border: 1px solid var(--border);
            border-radius: 25px;
            backdrop-filter: blur(18px);
            box-shadow:
                0 25px 80px rgba(0, 0, 0, 0.35),
                0 0 60px rgba(37, 99, 235, 0.08);
        }

        .file {
            display: flex;
            align-items: center;
            gap: 18px;
            padding: 18px;
            border-radius: 18px;
            background: rgba(255, 255, 255, 0.035);
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        .file-icon {
            width: 58px;
            height: 58px;
            flex-shrink: 0;
            display: grid;
            place-items: center;
            border-radius: 15px;
            background: linear-gradient(
                135deg,
                rgba(59, 130, 246, 0.25),
                rgba(29, 78, 216, 0.15)
            );
            color: #60a5fa;
            font-size: 27px;
        }

        .file-info {
            text-align: left;
            flex: 1;
        }

        .file-info h2 {
            font-size: 17px;
            margin-bottom: 5px;
        }

        .file-info p {
            color: var(--muted);
            font-size: 13px;
        }

        .version {
            padding: 6px 10px;
            border-radius: 8px;
            color: #bfdbfe;
            background: rgba(37, 99, 235, 0.12);
            font-size: 12px;
        }

        .download-btn {
            width: 100%;
            margin-top: 22px;
            border: none;
            padding: 17px 20px;
            border-radius: 14px;
            background: linear-gradient(135deg, #3b82f6, #1d4ed8);
            color: white;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            transition: 0.25s ease;
            box-shadow: 0 12px 30px rgba(37, 99, 235, 0.25);
        }

        .download-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 16px 35px rgba(37, 99, 235, 0.4);
        }

        .download-btn:active {
            transform: translateY(0);
        }

        .download-btn:disabled {
            cursor: not-allowed;
            opacity: 0.75;
        }

        .progress-container {
            display: none;
            margin-top: 20px;
        }

        .progress-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 13px;
            color: var(--muted);
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            border-radius: 99px;
            overflow: hidden;
            background: rgba(255, 255, 255, 0.08);
        }

        .progress {
            width: 0%;
            height: 100%;
            border-radius: inherit;
            background: linear-gradient(90deg, #60a5fa, #2563eb);
            transition: width 0.15s linear;
        }

        .features {
            width: min(900px, 92%);
            margin: 70px auto 100px;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 18px;
        }

        .feature {
            padding: 24px;
            border-radius: 18px;
            border: 1px solid var(--border);
            background: rgba(15, 30, 50, 0.45);
            text-align: center;
        }

        .feature-icon {
            font-size: 25px;
            margin-bottom: 12px;
        }

        .feature h3 {
            font-size: 15px;
            margin-bottom: 7px;
        }

        .feature p {
            color: var(--muted);
            font-size: 13px;
            line-height: 1.5;
        }

        footer {
            text-align: center;
            padding: 25px;
            color: #64748b;
            font-size: 13px;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        @media (max-width: 650px) {
            nav {
                padding-top: 18px;
            }

            .nav-badge {
                display: none;
            }

            .hero {
                margin-top: 55px;
            }

            h1 {
                letter-spacing: -2px;
            }

            .hero-text {
                font-size: 15px;
            }

            .download-card {
                padding: 20px;
            }

            .file {
                padding: 14px;
            }

            .version {
                display: none;
            }

            .features {
                grid-template-columns: 1fr;
                margin-top: 50px;
            }
        }
    </style>
</head>

<body>

    <div class="background">
        <div class="circle one"></div>
        <div class="circle two"></div>
    </div>

    <nav>
        <div class="logo">
            <div class="logo-icon">↓</div>
            BlueDownload
        </div>

        <div class="nav-badge">
            Sicherer Download
        </div>
    </nav>

    <main>

        <section class="hero">

            <div class="tag">
                <span class="dot"></span>
                Jetzt verfügbar
            </div>

            <h1>
                Einfach.<br>
                Schnell. <span>Jumpifurz.</span>
            </h1>

            <p class="hero-text">
                Lade Jumpifurz schnell und unkompliziert herunter.
                Optimiert für Desktop und mobile Geräte.
            </p>

        </section>

        <section class="download-card">

            <div class="file">

                <div class="file-icon">
                    EXE
                </div>

                <div class="file-info">
                    <h2>Jumpifurz.exe</h2>
                    <p>Windows-Anwendung • EXE-Datei</p>
                </div>

                <div class="version">
                    v1.0.0
                </div>

            </div>

            <button class="download-btn" id="downloadButton">
                ⬇ &nbsp; Jumpifurz.exe herunterladen
            </button>

            <div class="progress-container" id="progressContainer">

                <div class="progress-info">
                    <span id="progressText">Download wird vorbereitet...</span>
                    <span id="progressPercent">0%</span>
                </div>

                <div class="progress-bar">
                    <div class="progress" id="progress"></div>
                </div>

            </div>

        </section>

        <section class="features">

            <div class="feature">
                <div class="feature-icon">⚡</div>
                <h3>Schneller Download</h3>
                <p>Jumpifurz.exe mit nur einem Klick herunterladen.</p>
            </div>

            <div class="feature">
                <div class="feature-icon">🔒</div>
                <h3>Einfach</h3>
                <p>Eine übersichtliche und moderne Download-Seite.</p>
            </div>

            <div class="feature">
                <div class="feature-icon">💻</div>
                <h3>Windows</h3>
                <p>Die Datei ist als Windows-EXE-Anwendung verfügbar.</p>
            </div>

        </section>

    </main>

    <footer>
        © 2026 BlueDownload · Jumpifurz
    </footer>

    <script>
        const downloadButton = document.getElementById("downloadButton");
        const progressContainer = document.getElementById("progressContainer");
        const progress = document.getElementById("progress");
        const progressText = document.getElementById("progressText");
        const progressPercent = document.getElementById("progressPercent");

        downloadButton.addEventListener("click", () => {

            downloadButton.disabled = true;
            downloadButton.textContent = "Download läuft...";

            progressContainer.style.display = "block";

            let percent = 0;

            const interval = setInterval(() => {

                percent += Math.floor(Math.random() * 8) + 3;

                if (percent >= 100) {
                    percent = 100;
                    clearInterval(interval);

                    progress.style.width = "100%";
                    progressText.textContent = "Download abgeschlossen ✓";
                    progressPercent.textContent = "100%";

                    /*
                     * Die echte Datei liegt hier:
                     * gamedownlod/Jumpifurz.exe
                     */

                    const link = document.createElement("a");

                    link.href = "gamedownlod/Jumpifurz.exe";
                    link.download = "Jumpifurz.exe";

                    document.body.appendChild(link);
                    link.click();
                    link.remove();

                    downloadButton.textContent = "✓ Erneut herunterladen";

                    setTimeout(() => {
                        downloadButton.disabled = false;
                    }, 1000);

                } else {

                    progress.style.width = percent + "%";
                    progressPercent.textContent = percent + "%";
                    progressText.textContent = "Download läuft...";

                }

            }, 180);

        });
    </script>

</body>
</html>
