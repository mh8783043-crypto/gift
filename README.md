<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  
  <!-- بيانات المعاينة عند إرسال الرابط على واتساب/ماسنجر -->
  <title>حقك عليا يا بودي❤️</title>
  <meta name="description" content="لو معرفتش الباسوورد هنكد عليك" />
  <meta property="og:site_name" content="عاملالك هديه جميله" />
  <meta property="og:title" content="حقك عليا يا بودي❤️" />
  <meta property="og:description" content="لو معرفتش الباسوورد هنكد عليك" />
  <meta property="og:type" content="website" />
  <!-- لو حابة صورة تظهر في المعاينة، حطي اسمها هنا -->
  <meta property="og:image" content="photo1.jpg" />

  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Cairo', sans-serif;
    }

    body {
      min-height: 100vh;
      background: linear-gradient(180deg, #f3e8ff 0%, #fce7f3 50%, #e0e7ff 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      overflow-x: hidden;
    }

    /* الشاشة الأولى: القفل */
    .lock-card {
      background: #ffffff;
      width: 100%;
      max-width: 390px;
      border-radius: 28px;
      padding: 35px 25px;
      text-align: center;
      box-shadow: 0 15px 35px rgba(168, 85, 247, 0.15);
      transition: all 0.5s ease;
    }

    .top-preview-note {
      font-size: 13px;
      font-weight: 700;
      color: #a855f7;
      background: #f3e8ff;
      display: inline-block;
      padding: 4px 14px;
      border-radius: 20px;
      margin-bottom: 12px;
    }

    .bear-emoji {
      font-size: 64px;
      margin-bottom: 10px;
      display: block;
      animation: bounce 2s infinite;
    }

    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-8px); }
    }

    .lock-title {
      font-size: 24px;
      font-weight: 800;
      color: #1f2937;
      margin-bottom: 6px;
    }

    .lock-subtitle {
      font-size: 14px;
      color: #6b7280;
      margin-bottom: 22px;
    }

    .pass-input {
      width: 100%;
      padding: 14px 18px;
      border: 2px solid #f472b6;
      border-radius: 16px;
      font-size: 17px;
      text-align: center;
      outline: none;
      margin-bottom: 15px;
      transition: 0.3s;
    }

    .pass-input::placeholder {
      letter-spacing: normal;
      color: #9ca3af;
    }

    .pass-input:focus {
      border-color: #a855f7;
      box-shadow: 0 0 0 4px rgba(168, 85, 247, 0.15);
    }

    .unlock-btn {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 16px;
      background: linear-gradient(90deg, #f472b6, #a855f7);
      color: white;
      font-size: 17px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(244, 114, 182, 0.35);
      transition: transform 0.2s;
    }

    .unlock-btn:active {
      transform: scale(0.97);
    }

    .hint-box {
      margin-top: 20px;
      font-size: 13px;
      color: #6b7280;
      line-height: 1.8;
    }

    .hint-highlight {
      color: #ec4899;
      font-weight: 700;
      display: block;
      margin-top: 4px;
    }

    .error-msg {
      color: #ef4444;
      font-size: 13px;
      font-weight: 700;
      margin-top: 10px;
      display: none;
    }

    /* الشاشة الثانية: الجواب */
    .letter-screen {
      display: none;
      width: 100%;
      max-width: 410px;
      text-align: center;
      animation: fadeIn 0.8s ease forwards;
      padding-bottom: 30px;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .top-tag {
      font-size: 13px;
      color: #6b7280;
      margin-bottom: 4px;
    }

    .recipient-name {
      font-size: 28px;
      font-weight: 800;
      color: #ec4899;
      margin-bottom: 22px;
    }

    .paper-card {
      position: relative;
      background: #ffffff;
      border-radius: 22px;
      padding: 32px 22px 25px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.08);
      margin-bottom: 28px;
    }

    /* شريط لاصق وردي أعلى الورقة */
    .tape {
      position: absolute;
      top: -12px;
      left: 50%;
      transform: translateX(-50%) rotate(-2deg);
      width: 90px;
      height: 24px;
      background: rgba(244, 114, 182, 0.55);
      border-radius: 4px;
    }

    .letter-text {
      font-size: 16px;
      line-height: 2;
      color: #1f2937;
      font-weight: 600;
    }

    .sender-name {
      margin-top: 18px;
      font-size: 19px;
      font-weight: 800;
      color: #ec4899;
    }

    /* الصور في الأسفل بشكل مائل */
    .photos-grid {
      display: flex;
      justify-content: center;
      gap: 14px;
      margin-top: 10px;
    }

    .photo-frame {
      position: relative;
      background: #ffffff;
      padding: 8px 8px 22px;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
      width: 47%;
    }

    .photo-frame:first-child {
      transform: rotate(-3deg);
    }

    .photo-frame:last-child {
      transform: rotate(3deg);
    }

    .photo-frame::before {
      content: "";
      position: absolute;
      top: -8px;
      left: 50%;
      transform: translateX(-50%);
      width: 55px;
      height: 16px;
      background: rgba(168, 85, 247, 0.35);
      border-radius: 3px;
    }

    .photo-frame img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 8px;
      display: block;
    }
  </style>
</head>
<body>

  <!-- الشاشة الأولى: القفل -->
  <div class="lock-card" id="lockScreen">
    <div class="top-preview-note">عاملالك هديه جميله</div>
    <span class="bear-emoji">🧸</span>
    <h1 class="lock-title">استنى استنى! 🔒</h1>
    <p class="lock-subtitle">الجواب ده سر... اكتب الباسوورد</p>

    <input type="text" id="passwordInput" class="pass-input" placeholder="اكتب الباسوورد" />
    <button class="unlock-btn" onclick="checkPassword()">افتح الجواب 🫣</button>

    <p class="error-msg" id="errorMsg">الباسوورد غلط! هنكد عليك بجد ركز 😉</p>

    <div class="hint-box">
      <span>تاريخ قرايه فاتحتنا🤔 :Hint</span>
      <span class="hint-highlight">انت نسيت ولا ايه 🤔</span>
    </div>
  </div>

  <!-- الشاشة الثانية: الجواب -->
  <div class="letter-screen" id="letterScreen">
    <p class="top-tag">✦ جواب مخصوص ليك ✦</p>
    <h2 class="recipient-name">لـ عبد الرحمن ♡</h2>

    <div class="paper-card">
      <div class="tape"></div>
      <p class="letter-text">
        عايزه اقولك حقك عليا يا نور عين منه انا عارفه اني بزعلك كتير بس والله انا مليش غيرك انا والله ببقي تايهه منغيرك يا بابا انا اسفه يا حبيبي حقك علي عيني يا نور عيني وحبيب عمري اوعي تفكر اني ممكن استغني عنك أو اتغير عليك انت حياتي كلها انت اهلي وانت سندي وانت بابيا وحبيبي وابني وجوزي وكل حاجه ليا ربنا يديمك ليا يا بابا وميحرمنيش منك ابدا اوعي تزهق اول تتعب مني ف يوم من الايام انا عمري ما هعرف اعيش منغيرك ولا هعرف احب غيرك انا مش عايزه غيرك من الدنيا
      </p>
      <div class="sender-name">منه</div>
    </div>

    <div class="photos-grid">
      <div class="photo-frame">
        <img src="photo1.jpg" alt="صورتنا 1" />
      </div>
      <div class="photo-frame">
        <img src="photo2.jpg" alt="صورتنا 2" />
      </div>
    </div>
  </div>

  <script>
    const CORRECT_PASSWORD = "12/12/2026";

    function checkPassword() {
      const entered = document.getElementById("passwordInput").value.trim();
      const errorMsg = document.getElementById("errorMsg");

      if (entered === CORRECT_PASSWORD) {
        document.getElementById("lockScreen").style.display = "none";
        document.getElementById("letterScreen").style.display = "block";
      } else {
        errorMsg.style.display = "block";
      }
    }

    document.getElementById("passwordInput").addEventListener("keypress", function(e) {
      if (e.key === "Enter") {
        checkPassword();
      }
    });
  </script>

</body>
</html>
