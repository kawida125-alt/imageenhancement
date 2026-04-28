<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Diagnostic Image Enhancer - Pro</title>
  
  <style>
    /* =========================================
       1. VARIABLES & RESET
       ========================================= */
    :root {
      --primary: #4a6363;
      --primary-dark: #2c3e3e;
      --secondary: #2c3e3e;
      --accent: #b0c4c4;
      --accent-dark: #1a2525;
      --bg-color: #f4f7f7;
      --card-bg: #ffffff;
      --input-bg: #e8eeee;
      --white: #ffffff;
      --danger: #d9534f;
      --success: #5cb85c;
      --warning: #f39c12;
    }

    * { box-sizing: border-box; font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background-color: var(--bg-color); color: var(--secondary); margin: 0; display: flex; flex-direction: column; align-items: center; min-height: 100vh; overflow-x: hidden; }
    .hidden { display: none !important; }

    /* =========================================
       2. KEYFRAMES
       ========================================= */
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes slideOutUp { from { transform: translateY(0); opacity: 1; } to { transform: translateY(-100%); opacity: 0; } }

    /* =========================================
       3. INTRO SCREEN
       ========================================= */
    #intro-screen {
      position: absolute; top: 0; left: 0; width: 100%; min-height: 100vh;
      background: linear-gradient(135deg, var(--bg-light) 0%, #dce5e5 100%);
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      z-index: 100; text-align: center; padding: 20px; box-sizing: border-box;
      transition: all 0.5s ease;
    }

    .intro-title { font-size: 4.5rem; font-weight: 900; color: var(--accent-dark); margin: 0 0 10px 0; letter-spacing: -1.5px; animation: fadeIn 0.8s ease; }
    .intro-wave { font-size: 2rem; color: var(--primary); letter-spacing: -2px; margin-bottom: 20px; font-weight: bold; animation: fadeIn 1s ease; }
    .intro-subtitle { font-size: 1.2rem; color: var(--secondary); max-width: 600px; line-height: 1.6; margin-bottom: 40px; animation: fadeIn 1.2s ease; }

    .btn-start {
      background-color: var(--accent-dark); color: white; padding: 18px 45px;
      font-size: 1.1rem; font-weight: 800; border-radius: 40px; border: none;
      cursor: pointer; box-shadow: 0 10px 20px rgba(0,0,0,0.1); transition: 0.3s; animation: fadeIn 1.4s ease;
    }
    .btn-start:hover { background-color: var(--primary); transform: translateY(-3px); box-shadow: 0 15px 25px rgba(118, 155, 155, 0.4); }

    .features-badge { display: flex; gap: 15px; margin-top: 40px; flex-wrap: wrap; justify-content: center; animation: fadeIn 1.6s ease; }
    .badge { background: rgba(255, 255, 255, 0.6); color: var(--secondary); padding: 8px 20px; border-radius: 20px; font-size: 0.9rem; font-weight: bold; border: 1px solid rgba(118, 155, 155, 0.3); }

    /* =========================================
       4. MAIN APP LAYOUT
       ========================================= */
    #main-app { display: none; flex-direction: column; align-items: center; width: 100%; min-height: 100vh; animation: fadeIn 0.5s ease; }
    .header-banner { width: 100%; padding: 60px 20px 40px 20px; text-align: center; }
    .header-banner h1 { font-size: 3.5rem; margin: 0 0 10px 0; font-weight: 900; color: var(--accent-dark); }
    .header-banner .wave-line { font-size: 1.5rem; color: var(--primary); letter-spacing: -2px; margin: 5px 0 15px 0; display: block; }
    .header-banner p { color: #666; max-width: 550px; margin: 0 auto; line-height: 1.6; font-size: 1rem; }
    .container { max-width: 1000px; width: 90%; margin-bottom: 60px; flex: 1; }

    /* =========================================
       5. UPLOAD & RECOMMENDATION
       ========================================= */
    .upload-zone { background-color: var(--input-bg); padding: 40px; border-radius: 20px; margin-bottom: 40px; text-align: center; border: 2px dashed rgba(74, 99, 99, 0.3); transition: 0.3s; }
    .upload-zone:hover { border-color: var(--primary); }
    .upload-zone p { color: var(--secondary); font-weight: 700; margin-top: 0; margin-bottom: 20px; }
    .upload-zone input[type="file"] { background: var(--white); padding: 12px 20px; border-radius: 30px; color: var(--secondary); font-weight: bold; cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.05); border: none; }

    #recommendation-box { background-color: var(--primary); color: white; padding: 35px; border-radius: 20px; margin-bottom: 40px; display: none; animation: fadeIn 0.5s ease; box-shadow: 0 10px 20px rgba(118, 155, 155, 0.3); }
    #recommendation-box h3 { margin: 0 0 15px 0; font-size: 1.4rem; border-bottom: 1px solid rgba(255,255,255,0.3); padding-bottom: 10px; }

    .status-tag { display: inline-block; padding: 8px 20px; border-radius: 30px; font-weight: 900; font-size: 1rem; margin-bottom: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
    .text-danger { background: #fffafa; color: #c0392b; border: 2px solid #e74c3c; }
    .text-success { background: #f2fcf5; color: #145a32; border: 2px solid #27ae60; }
    .text-info { background: #f4f9fd; color: #154360; border: 2px solid #2980b9; }
    .text-warning { background: #fffdf0; color: #b9770e; border: 2px solid #f1c40f; }

    /* =========================================
       6. PREVIEW & EDITOR CARDS
       ========================================= */
    .preview-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; margin-bottom: 40px; }
    .image-card { background: var(--card-bg); border-radius: 20px; overflow: hidden; box-shadow: 0 5px 25px rgba(0,0,0,0.05); }
    .image-card label { display: block; padding: 15px; background: var(--white); color: var(--secondary); font-weight: 800; font-size: 0.9rem; text-align: center; border-bottom: 1px solid #f0f0f0; }
    
    img, canvas { max-width: 100%; width: auto; height: auto; max-height: 70vh; display: block; margin: 0 auto; background: #111; object-fit: contain; }

    .editor-section { background: var(--card-bg); padding: 35px; border-radius: 20px; box-shadow: 0 5px 25px rgba(0,0,0,0.05); }
    .slider-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 25px; margin-bottom: 20px; }
    .slider-group label { display: flex; justify-content: space-between; font-weight: 700; margin-bottom: 10px; font-size: 0.95rem; color: #333; }
    .slider-group span { color: var(--primary-dark); }
    input[type="range"] { width: 100%; height: 8px; border-radius: 5px; accent-color: var(--primary-dark); cursor: pointer; background: #e0e6e6; outline: none; }

    /* =========================================
       7. BUTTONS
       ========================================= */
    .button-group { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; margin-top: 30px; padding-top: 30px; border-top: 1px solid #f0f0f0; }
    button { padding: 15px 30px; border-radius: 30px; border: none; font-weight: 800; font-size: 0.9rem; cursor: pointer; transition: 0.2s; }
    .btn-filter { background: var(--input-bg); color: var(--secondary); border: 2px solid transparent;}
    .btn-filter:hover { background: var(--primary); color: white; transform: translateY(-2px); }
    .btn-main { background: var(--accent-dark); color: white; padding: 15px 40px; }
    .btn-main:hover { background: #111; transform: translateY(-2px); }
    .btn-reset { background: transparent; color: var(--danger); border: 2px solid var(--danger); }
    .btn-reset:hover { background: var(--danger); color: white; }
    #filter-description { background: #fdfdfd; padding: 20px; border-radius: 12px; margin-top: 25px; display: none; text-align: left; border: 1px solid #eee; }

    /* =========================================
       8. FOOTER
       ========================================= */
    .footer { width: 100%; background: #4a6363; padding: 40px 20px; text-align: center; color: white; margin-top: auto; }
    @media (max-width: 768px) { .preview-grid, .slider-grid { grid-template-columns: 1fr; } .intro-title { font-size: 3rem; } }
  </style>
</head>
<body>

<div id="intro-screen">
  <h1 class="intro-title">Image Diagnostics</h1>
  <div class="intro-wave">〰〰〰〰</div>
  <p class="intro-subtitle">
    ระบบวิเคราะห์และยกระดับคุณภาพภาพถ่ายทางการแพทย์อัตโนมัติ<br>
    เรียนรู้หลักการประมวลผลสัญญาณภาพรังสีดิจิทัล (Digital Radiography)
  </p>
  <button id="btn-start" class="btn-start">เข้าสู่ระบบวิเคราะห์ภาพ</button>
  
  <div class="features-badge">
    <span class="badge">🤖 Pixel Analysis AI</span>
    <span class="badge">📚 Radiography Education</span>
  </div>
</div>

<div id="main-app">
  
  <div class="header-banner">
    <h1>Image Diagnostics</h1>
    <span class="wave-line">〰〰〰</span>
    <p>อัปโหลดภาพ X-ray, CT Scan หรือ Ultrasound เพื่อเริ่มต้นการวิเคราะห์พิกเซล</p>
  </div>

  <div class="container">
    
    <div class="upload-zone">
      <p>เลือกไฟล์ภาพสแกน (PNG, JPG)</p>
      <input type="file" id="upload" accept="image/*">
    </div>

    <div id="recommendation-box">
      <h3>🩺 Clinical Advice & Educational Note</h3>
      <div id="recommendation-content" style="font-size: 1rem; line-height: 1.6;">กำลังวิเคราะห์พิกเซลภาพ...</div>
      <p style="font-size: 0.85rem; color: #ffd1d1; margin-top: 15px; padding-top: 10px; border-top: 1px dashed rgba(255,255,255,0.4);">
        * เครื่องมือนี้จัดทำขึ้นเพื่อการศึกษาหลักการประมวลผลภาพทางการแพทย์ ไม่สามารถใช้ทดแทนการวินิจฉัยจริงได้
      </p>
    </div>

    <div class="preview-grid">
      <div class="image-card"><label>ORIGINAL SCAN</label><img id="before-img" alt="Original Image"></div>
      <div class="image-card"><label>DIAGNOSTIC VIEW</label><img id="main-img" class="hidden" alt="Processed Image"></div>
    </div>

    <div id="editor-ui" class="hidden">
      <div class="editor-section">
        <div class="slider-grid">
          <div class="slider-group">
            <label>Brightness (Level) <span id="v-bright">100%</span></label>
            <input type="range" id="bright" min="0" max="250" value="100">
          </div>
          <div class="slider-group">
            <label>Contrast (Width) <span id="v-contrast">100%</span></label>
            <input type="range" id="contrast" min="0" max="250" value="100">
          </div>
          <div class="slider-group">
            <label>Smoothing (Tissue Blend) <span id="v-smooth">0px</span></label>
            <input type="range" id="smooth" min="0" max="10" value="0">
          </div>
          <div class="slider-group">
            <label>Sharpness (Edge Definition) <span id="v-sharp">0%</span></label>
            <input type="range" id="sharp" min="0" max="100" value="0">
          </div>
        </div>

        <div class="button-group">
          <button class="btn-filter" id="btn-mean" onclick="setFilter('mean')">Averaging (Mean)</button>
          <button class="btn-filter" id="btn-gaussian" onclick="setFilter('gaussian')">Gaussian Blur</button>
          <button class="btn-filter" id="btn-median" onclick="setFilter('median')">Median Filter</button>
          <button class="btn-reset" onclick="resetAll()">Reset</button>
        </div>
        
        <div class="button-group" style="border-top: none; padding-top: 0; margin-top: 15px;">
          <button class="btn-main" onclick="showFinal()">GENERATE FINAL IMAGE</button>
        </div>

        <div id="filter-description">
          <strong style="color: var(--primary-dark);">🔍 หลักการประมวลผลทางคลินิก:</strong>
          <p id="filter-description-text" style="margin-top: 8px; color: #555; font-size: 0.95rem; line-height: 1.6; margin-bottom: 0;"></p>
        </div>
      </div>
    </div>

    <div id="result-ui" class="hidden">
      <img id="final-result-img" alt="Final Diagnostic Image" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); margin-bottom: 30px; max-width: 100%; display: block; margin: 0 auto;" />
      <canvas id="after-canvas" style="display:none;"></canvas>
      <div class="button-group" style="border: none;">
        <button class="btn-main" onclick="downloadImage()">💾 SAVE DIAGNOSTIC IMAGE</button>
        <button class="btn-filter" onclick="goBack()">RETURN TO EDITOR</button>
      </div>
      <p style="color: #666; font-size: 0.9rem; margin-top: 20px; text-align: center; line-height: 1.5;">
        📱 <b>ทริคสำหรับมือถือ:</b> หากปุ่ม Save ด้านบนไม่ทำงาน สามารถ <b style="color:var(--danger)">"แตะค้างที่รูปภาพ"</b> แล้วเลือก <b>"บันทึกรูปภาพ"</b> ลงเครื่องได้เลยครับ
      </p>
    </div>
  </div>

  <div class="footer">
    <h3 style="margin: 0 0 10px 0;">Influenca Medical System</h3>
    <p style="font-size: 0.85rem; opacity: 0.8; margin: 0;">© 2024 Developed for Clinical Image Enhancement.</p>
  </div>

</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  
  const btnStart = document.getElementById('btn-start');
  if(btnStart) {
    btnStart.addEventListener('click', function() {
      const introScreen = document.getElementById('intro-screen');
      const mainApp = document.getElementById('main-app');
      
      introScreen.style.animation = "slideOutUp 0.6s forwards";
      setTimeout(() => {
        introScreen.style.display = 'none';
        mainApp.style.display = 'flex';
      }, 500);
    });
  }

  const upload = document.getElementById('upload'), mainImg = document.getElementById('main-img');
  const brightness = document.getElementById('bright'), contrast = document.getElementById('contrast');
  const sharp = document.getElementById('sharp'), smooth = document.getElementById('smooth');
  const recBox = document.getElementById('recommendation-box'), recContent = document.getElementById('recommendation-content');
  const filterDescBox = document.getElementById('filter-description'), filterDescText = document.getElementById('filter-description-text');
  const editorUI = document.getElementById('editor-ui'); 

  let currentFilter = 'none', originalSrc = '', processedBaseSrc = '', fileExtension = 'image/png';

  function analyzeDiagnosticImage() {
    recBox.style.display = "block";
    const img = new Image();
    img.src = mainImg.src;
    img.onload = function() {
      const canvas = document.createElement('canvas');
      const ctx = canvas.getContext('2d');
      const scale = Math.min(300 / img.width, 300 / img.height);
      const w = Math.floor(img.width * scale);
      const h = Math.floor(img.height * scale);
      canvas.width = w; canvas.height = h;
      ctx.drawImage(img, 0, 0, w, h);
      
      const imageData = ctx.getImageData(0, 0, w, h);
      const pixelData = imageData.data;
      
      let validPixels = 0, totalGray = 0;
      let brightPixels = 0, darkPixels = 0, pureBlackCount = 0;
      let generalNoiseCount = 0, saltPepperCount = 0;
      let lapSum = 0, lapSumSq = 0, lapCount = 0;
      let colorPixelCount = 0;
      let structuralEdgeCount = 0; 

      for (let y = 1; y < h - 1; y++) {
        for (let x = 1; x < w - 1; x++) {
          const i = (y * w + x) * 4;
          const r = pixelData[i];
          const g = pixelData[i + 1];
          const b = pixelData[i + 2];
          
          let grayValue = (r + g + b) / 3;
          let maxColor = Math.max(r, g, b);
          let minColor = Math.min(r, g, b);
          
          if (maxColor - minColor > 30) colorPixelCount++;
          if (grayValue < 15) pureBlackCount++; 

          const t = (pixelData[i - w*4] + pixelData[i - w*4 + 1] + pixelData[i - w*4 + 2]) / 3;
          const l = (pixelData[i - 4] + pixelData[i - 3] + pixelData[i - 2]) / 3;
          
          let diffX = Math.abs(grayValue - l);
          let diffY = Math.abs(grayValue - t);
          let maxDiff = Math.max(diffX, diffY);

          if (maxDiff > 35) generalNoiseCount++;
          if ((grayValue > 240 && l < 180) || (grayValue < 15 && l > 60)) saltPepperCount++;

          if (grayValue > 40 && maxDiff > 8) {
              structuralEdgeCount++;
          }

          if (grayValue > 15) { 
              validPixels++;
              totalGray += grayValue;
              if (grayValue > 220) brightPixels++;
              if (grayValue <= 60) darkPixels++;
              
              const bot = (pixelData[i + w*4] + pixelData[i + w*4 + 1] + pixelData[i + w*4 + 2]) / 3;
              const r_pixel = (pixelData[i + 4] + pixelData[i + 5] + pixelData[i + 6]) / 3;
              const lap = 4 * grayValue - t - bot - l - r_pixel;
              lapSum += lap; lapSumSq += lap * lap; lapCount++;
          }
        }
      }
      if (validPixels === 0) validPixels = 1; 

      const blurScore = lapCount > 0 ? (lapSumSq / lapCount) - Math.pow(lapSum / lapCount, 2) : 100;
      const tissueBrightness = totalGray / validPixels;
      const brightRatio = (brightPixels / validPixels) * 100;
      const darkRatio = (darkPixels / validPixels) * 100;
      const totalArea = w * h;
      const noiseRatio = (generalNoiseCount / totalArea) * 100;
      const spRatio = (saltPepperCount / totalArea) * 100;
      const colorRatio = (colorPixelCount / totalArea) * 100;
      const pureBlackRatio = (pureBlackCount / totalArea) * 100; 
      
      const structuralRatio = (structuralEdgeCount / totalArea) * 100;

      let advice = "", statusClass = "", statusText = "", focusBtn = "";
      let isMedicalImage = true;

      const isAnatomicalShapeDetected = (structuralRatio > 0.5);
      const isSeverelyWashedOut = (brightRatio > 15 || tissueBrightness > 160) && (colorRatio < 5);
      
      // [อัปเดต]: เพิ่มเงื่อนไขตรวจจับ Ultrasound (มีพื้นที่ดำกว้าง + สัญญาณแทรกสอด)
      const isUltrasound = (pureBlackRatio > 8 && spRatio > 0.05 && colorRatio < 5);

      if (colorRatio > 12) { 
        statusText = "❌ ไม่สามารถประเมินได้"; statusClass = "text-danger";
        advice = "ระบบประเมินว่านี่ไม่ใช่ภาพถ่ายทางการแพทย์ เนื่องจากมีเฉดสีมากเกินไป (Color Image)";
        isMedicalImage = false;
      // [อัปเดต]: ยอมให้ Ultrasound ผ่านด่านตรวจได้
      } else if (pureBlackRatio < 0.2 && !isAnatomicalShapeDetected && !isSeverelyWashedOut && !isUltrasound) {
        statusText = "❌ ไม่สามารถประเมินได้"; statusClass = "text-danger";
        advice = "ไม่พบพื้นหลังรังสีและโครงสร้างทางกายวิภาคที่ชัดเจน ลองใช้ภาพที่มีความเปรียบต่างสูงกว่านี้";
        isMedicalImage = false;
      } else {
        if ((isAnatomicalShapeDetected || isSeverelyWashedOut) && pureBlackRatio < 0.2) {
            console.log("Anatomical Structure or Wash-out Detected: Bypassed background check.");
        }

        // ======================================================================
        // [อัปเดต]: แยกลอจิกคำแนะนำระหว่าง Ultrasound และ X-Ray/CT
        // ======================================================================
        if (isUltrasound) {
            // โหมดวิเคราะห์ Ultrasound
            if (brightRatio > 12 || tissueBrightness > 150) {
              statusText = "⚠️ High Receiver Gain (Ultrasound)"; statusClass = "text-danger";
              advice = "💡 <b>Educational Note:</b> ภาพสว่างจ้าและขาดมิติ เกิดจากการตั้งค่า <b>Gain</b> สูงเกินไป แนะนำให้ <b>ลด Brightness ลง</b> และใช้ <b>Median Filter</b> เพื่อลดจุดรบกวน";
              focusBtn = "btn-median";
            } else if (darkRatio > 25 || tissueBrightness < 80) {
              statusText = "⚠️ Acoustic Attenuation / Low Gain"; statusClass = "text-danger";
              advice = "💡 <b>Educational Note:</b> ภาพมืดทึบอาจเกิดจากการดูดกลืนคลื่นเสียงสูง หรือตั้ง Gain ต่ำ แนะนำให้ <b>เพิ่ม Brightness</b> เพื่อดึงรายละเอียดของ Echogenicity ที่ซ่อนอยู่ออกมา";
              focusBtn = "";
            } else {
              statusText = "✅ ตรวจพบ Acoustic Speckle Noise"; statusClass = "text-warning";
              advice = "💡 <b>Educational Note:</b> พบสัญญาณแทรกสอดแบบจุดที่เป็นเอกลักษณ์ของ Ultrasound แนะนำให้ใช้ <b>Median Filter</b> เพื่อเกลี่ยจุดรบกวนออกโดยยังรักษาขอบเขตอวัยวะไว้";
              focusBtn = "btn-median";
            }
        } else {
            // โหมดวิเคราะห์ X-Ray/CT (โค้ดเดิมที่ผู้ใช้ไม่อยากให้ลบ)
            if (brightRatio > 15 || tissueBrightness > 160) {
              statusText = "⚠️ ภาพสว่างขาวโพลน (Severe Underexposure)"; statusClass = "text-danger";
              advice = "💡 <b>Educational Note:</b> ภาพสว่างจ้าและแบนราบเกิดจาก <b>Underexposure (รังสีน้อยไป)</b> ทำให้ระบบเร่งแสงชดเชยจนภาพขาดมิติ แนะนำให้ <b>ลด Brightness ลง</b> ควบคู่กับ <b>เพิ่ม Contrast</b> และใช้ <b>Averaging (Mean)</b> เพื่อเกลี่ยจุดรบกวน";
              focusBtn = "btn-mean";
            } else if (darkRatio > 25 || tissueBrightness < 80) {
              statusText = "⚠️ ภาพมืดทึบเกินเกณฑ์ (Possible Overexposure)"; statusClass = "text-danger";
              advice = "💡 <b>Educational Note:</b> ภาพรังสีที่มืดทึบเกิดจาก <b>Overexposure (ได้รับรังสีมากไป)</b> ระวังภาวะ <b>Dose Creep</b>! แนะนำให้ <b>เพิ่ม Brightness</b> เพื่อดึงรายละเอียดที่ซ่อนอยู่ในเงามืดออกมาให้ชัดเจนขึ้น";
              focusBtn = "";
            } else if (noiseRatio > 6 || spRatio > 0.5) {
              statusText = "⚠️ ตรวจพบ High Noise Level (Quantum Mottle / Speckle)"; statusClass = "text-warning";
              advice = "💡 <b>Educational Note:</b> สัญญาณรบกวนหนาแน่น (มักเกิดจาก <b>Underexposure</b>) หากเป็นจุดดำ-ขาวชัดเจน แนะนำ <b>Median Filter</b> / หากเป็นเม็ดเกรนละเอียดทั่วภาพ แนะนำ <b>Gaussian Blur</b>";
              focusBtn = "btn-gaussian";
            } else if (blurScore < 30) {
              statusText = "⚠️ ตรวจพบ Motion Artifact (ภาพเบลอ)"; statusClass = "text-warning";
              advice = "ความคมชัดของเส้นขอบต่ำ อาจเกิดจากการขยับตัว แนะนำให้ใช้ <b>Gaussian Blur</b> เพื่อเกลี่ยจุดก่อนปรับความคมชัด";
              focusBtn = "btn-gaussian";
            } else if (brightRatio === 0 && darkRatio === 0 && tissueBrightness > 100 && tissueBrightness < 140) {
              statusText = "💡 Low Dynamic Range (ภาพขาดความเปรียบต่าง)"; statusClass = "text-info";
              advice = "เนื้อเยื่อสีกลืนกัน แนะนำให้เพิ่ม Contrast เพื่อขยายระยะห่างของ Echogenicity ให้เห็นมิติชัดเจนขึ้น";
              focusBtn = "";
            } else {
              statusText = "✅ ภาพมีคุณภาพดี (Optimal Gain & Exposure)"; statusClass = "text-success";
              advice = "สัญญาณภาพอยู่ในเกณฑ์มาตรฐาน (Exposure Index เหมาะสม) มีความคมชัดสูง แนะนำให้ปรับเพียง Sharpness เล็กน้อย หากต้องการเน้นขอบเขต";
            }
        }
      }

      recContent.innerHTML = `<div class="status-tag ${statusClass}">${statusText}</div><p style="margin-bottom:0; color: white;">${advice}</p>`;
      
      if (!isMedicalImage) {
        editorUI.style.display = "none";
        mainImg.style.filter = "none";
      } else {
        editorUI.style.display = "block";
        editorUI.classList.remove('hidden');
        document.querySelectorAll('.btn-filter').forEach(b => b.style.border = "2px solid transparent");
        if(focusBtn) {
            const targetBtn = document.getElementById(focusBtn);
            if(targetBtn) targetBtn.style.border = "2px solid #222";
        }
      }
    };
  }

  function applyPixelFilter(type) {
    if (type === 'none') {
      processedBaseSrc = originalSrc;
      mainImg.src = processedBaseSrc;
      updateStyles();
      filterDescText.innerHTML = "คืนค่าภาพต้นฉบับสำเร็จ";
      return;
    }

    const img = new Image();
    img.src = originalSrc;
    img.onload = function() {
      const canvas = document.createElement('canvas');
      const ctx = canvas.getContext('2d');
      const w = img.naturalWidth || img.width; 
      const h = img.naturalHeight || img.height;
      canvas.width = w; canvas.height = h;
      ctx.drawImage(img, 0, 0);

      const imageData = ctx.getImageData(0, 0, w, h);
      const data = imageData.data;
      const tempData = new Uint8ClampedArray(data); 

      for (let y = 1; y < h - 1; y++) {
        for (let x = 1; x < w - 1; x++) {
          const i = (y * w + x) * 4;

          if (type === 'median') {
            let neighbors = [];
            for (let wy = -1; wy <= 1; wy++) {
              for (let wx = -1; wx <= 1; wx++) {
                const idx = ((y + wy) * w + (x + wx)) * 4;
                neighbors.push(tempData[idx]);
              }
            }
            neighbors.sort((a, b) => a - b);
            const medianValue = neighbors[4];
            data[i] = data[i+1] = data[i+2] = medianValue;

          } else if (type === 'gaussian') {
            const kernel = [1, 2, 1, 2, 4, 2, 1, 2, 1];
            const kernelWeight = 16;
            let sum = 0; let kIndex = 0;
            for (let wy = -1; wy <= 1; wy++) {
              for (let wx = -1; wx <= 1; wx++) {
                const idx = ((y + wy) * w + (x + wx)) * 4;
                sum += tempData[idx] * kernel[kIndex];
                kIndex++;
              }
            }
            data[i] = data[i+1] = data[i+2] = sum / kernelWeight;

          } else if (type === 'mean') {
            let total = 0;
            for (let wy = -1; wy <= 1; wy++) {
              for (let wx = -1; wx <= 1; wx++) {
                const idx = ((y + wy) * w + (x + wx)) * 4;
                total += tempData[idx];
              }
            }
            data[i] = data[i+1] = data[i+2] = total / 9;
          }
        }
      }

      ctx.putImageData(imageData, 0, 0);
      processedBaseSrc = canvas.toDataURL('image/png');
      mainImg.src = processedBaseSrc; 
      
      let textDesc = filterDescText.innerHTML;
      filterDescText.innerHTML = textDesc.replace(
        "<span style='color:#e74c3c;'>⏳ กำลังคำนวณ Convolution Matrix...</span><br>", 
        "<span style='color:#27ae60;'>✅ ประมวลผลคณิตศาสตร์ระดับพิกเซลสำเร็จ:</span><br>"
      );
      updateStyles();
    };
  }

  window.setFilter = function(f) {
    currentFilter = f; filterDescBox.style.display = "block";
    let text = "";
    
    switch(f) {
      case 'mean': text = "<b>Averaging (Mean) Filter:</b> คำนวณค่าเฉลี่ยของพิกเซลในกรอบ 3x3 ช่วยลดเกรน (Quantum Mottle) ได้ แต่อาจทำให้ขอบภาพกระดูกเบลอได้"; break;
      case 'gaussian': text = "<b>Gaussian Filter:</b> ใช้ Gaussian Kernel ในการถ่วงน้ำหนักพิกเซลตรงกลางให้มากที่สุด ช่วยเกลี่ย Gaussian Noise (Quantum Mottle) อย่างเป็นธรรมชาติโดยรักษารายละเอียดได้ดีกว่าแบบ Mean"; break;
      case 'median': text = "<b>Median Filter:</b> เลือกค่าพิกเซลตรงกลางจากการเรียงลำดับ เป็นอัลกอริทึมที่ดีที่สุดในการกำจัด Noise ที่กระโดดข้ามค่าไปมาแบบ Salt & Pepper ใน Ultrasound"; break;
    }
    
    document.querySelectorAll('.btn-filter').forEach(b => b.style.border = "2px solid transparent");
    const activeBtn = document.getElementById('btn-' + f);
    if(activeBtn) activeBtn.style.border = "2px solid #222";

    filterDescText.innerHTML = "<span style='color:#e74c3c;'>⏳ กำลังคำนวณ Convolution Matrix...</span><br>" + text;
    setTimeout(() => { applyPixelFilter(f); }, 50); 
  }

  function updateStyles() {
    const sVal = parseInt(sharp.value); 
    const smVal = parseInt(smooth.value);
    
    let filterStr = `brightness(${brightness.value}%) contrast(${contrast.value}%) blur(${smVal}px) grayscale(100%) contrast(${100 + (sVal * 0.4)}%)`;
    mainImg.style.filter = filterStr;
    
    document.getElementById('v-bright').innerText = brightness.value + '%';
    document.getElementById('v-contrast').innerText = contrast.value + '%';
    document.getElementById('v-smooth').innerText = smVal + 'px';
    document.getElementById('v-sharp').innerText = sVal + '%';
  }

  window.resetAll = () => { 
    brightness.value = 100; contrast.value = 100; sharp.value = 0; smooth.value = 0; 
    currentFilter = 'none'; filterDescBox.style.display = "none"; 
    document.querySelectorAll('.btn-filter').forEach(b => b.style.border = "2px solid transparent");
    applyPixelFilter('none'); 
  }

  upload.addEventListener('change', function(e) {
    const file = e.target.files[0];
    if (!file) return;

    fileExtension = file.type;
    const reader = new FileReader();
    reader.onload = (event) => {
      originalSrc = event.target.result;
      processedBaseSrc = originalSrc; 
      mainImg.src = originalSrc;
      document.getElementById('before-img').src = originalSrc;
      
      editorUI.style.display = "none"; 
      mainImg.classList.remove('hidden'); 
      
      analyzeDiagnosticImage(); 
      resetAll();
    }
    reader.readAsDataURL(file);
  });
  
  window.showFinal = function() { 
    editorUI.style.display = "none";
    document.getElementById('result-ui').classList.remove('hidden'); 
    
    const canvas = document.getElementById('after-canvas');
    const finalImg = document.getElementById('final-result-img');
    const ctx = canvas.getContext('2d');
    const img = new Image(); 
    
    img.src = mainImg.src; 
    
    img.onload = function() { 
      canvas.width = img.naturalWidth; 
      canvas.height = img.naturalHeight; 
      ctx.imageSmoothingEnabled = false; 
      
      ctx.drawImage(img, 0, 0, canvas.width, canvas.height); 
      
      const bVal = parseInt(brightness.value) / 100;       
      const cVal = parseInt(contrast.value) / 100;         
      const sVal = parseInt(sharp.value);                  
      const smVal = parseInt(smooth.value);                
      const totalContrast = cVal * (1 + (sVal * 0.4) / 100);

      try {
          const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
          const data = imageData.data;

          for (let i = 0; i < data.length; i += 4) {
              let r = data[i];
              let g = data[i+1];
              let b = data[i+2];

              r *= bVal; g *= bVal; b *= bVal;

              r = ((r / 255 - 0.5) * totalContrast + 0.5) * 255;
              g = ((g / 255 - 0.5) * totalContrast + 0.5) * 255;
              b = ((b / 255 - 0.5) * totalContrast + 0.5) * 255;

              r = Math.min(255, Math.max(0, r));
              g = Math.min(255, Math.max(0, g));
              b = Math.min(255, Math.max(0, b));

              let gray = (r * 0.299 + g * 0.587 + b * 0.114);

              data[i] = data[i+1] = data[i+2] = gray;
          }
          
          ctx.putImageData(imageData, 0, 0);

          if (smVal > 0) {
              const tempCanvas = document.createElement('canvas');
              tempCanvas.width = canvas.width;
              tempCanvas.height = canvas.height;
              const tempCtx = tempCanvas.getContext('2d');
              tempCtx.filter = `blur(${smVal}px)`;
              tempCtx.drawImage(canvas, 0, 0);
              
              finalImg.src = tempCanvas.toDataURL(fileExtension || 'image/png', 1.0);
          } else {
              finalImg.src = canvas.toDataURL(fileExtension || 'image/png', 1.0);
          }

      } catch (e) {
          console.error("เกิดข้อผิดพลาดในการประมวลผลพิกเซลบนอุปกรณ์ของคุณ:", e);
          finalImg.src = canvas.toDataURL(fileExtension || 'image/png', 1.0);
      }
    } 
  }
  
  window.goBack = () => { editorUI.style.display = "block"; document.getElementById('result-ui').classList.add('hidden'); }
  
  window.downloadImage = () => { 
    const finalImg = document.getElementById('final-result-img');
    const link = document.createElement('a'); 
    link.download = 'medical_report_image.' + (fileExtension.split('/')[1] || 'png'); 
    link.href = finalImg.src;
    document.body.appendChild(link);
    link.click(); 
    document.body.removeChild(link);
  }
  
  brightness.addEventListener('input', updateStyles); contrast.addEventListener('input', updateStyles); sharp.addEventListener('input', updateStyles); smooth.addEventListener('input', updateStyles);
});
</script>
</body>
</html>
