
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>DarkNet Vault | Premium Identity Asset</title>
  <!-- Google Fonts + Icons -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: radial-gradient(circle at 20% 30%, #0a0c12, #030507);
      font-family: 'Inter', sans-serif;
      color: #eef5ff;
      padding: 2rem 1.5rem;
      min-height: 100vh;
    }

    /* glassmorphic container */
    .listing-container {
      max-width: 1380px;
      margin: 0 auto;
      background: rgba(12, 18, 28, 0.65);
      backdrop-filter: blur(14px);
      border-radius: 3rem;
      border: 1px solid rgba(0, 255, 255, 0.2);
      box-shadow: 0 25px 45px -12px rgba(0,0,0,0.6), 0 0 0 1px rgba(0, 255, 255, 0.1) inset;
      overflow: hidden;
      transition: all 0.2s ease;
    }

    .market-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.5rem 2rem;
      background: rgba(0, 0, 0, 0.5);
      border-bottom: 1px solid rgba(0, 212, 255, 0.3);
      flex-wrap: wrap;
      gap: 1rem;
    }

    .neo-badge {
      background: #00d4ff20;
      backdrop-filter: blur(4px);
      padding: 0.35rem 1rem;
      border-radius: 40px;
      font-size: 0.8rem;
      font-weight: 500;
      border: 1px solid #00e0ff60;
      color: #b9f2ff;
    }

    .timestamp {
      background: #1f2a3e;
      padding: 0.35rem 1.2rem;
      border-radius: 32px;
      font-size: 0.8rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      color: #ffd966;
      border-left: 3px solid #ffb347;
    }

    .listing-grid {
      display: grid;
      grid-template-columns: 1fr 0.9fr;
      gap: 2rem;
      padding: 2rem 2rem 1.5rem 2rem;
    }

    @media (max-width: 950px) {
      .listing-grid { grid-template-columns: 1fr; gap: 2rem; }
      body { padding: 1rem; }
    }

    .info-panel {
      background: rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(8px);
      border-radius: 2rem;
      padding: 1.8rem;
      border: 1px solid rgba(72, 187, 255, 0.3);
    }

    .section-title {
      font-size: 1.2rem;
      font-weight: 700;
      margin-bottom: 1.5rem;
      display: flex;
      align-items: center;
      gap: 10px;
      border-left: 4px solid #0af;
      padding-left: 14px;
    }

    .detail-row {
      display: flex;
      align-items: center;
      margin-bottom: 1.2rem;
      background: #0e162210;
      padding: 0.6rem 1rem;
      border-radius: 20px;
      flex-wrap: wrap;
    }

    .detail-icon { width: 40px; font-size: 1.3rem; color: #2dd4ff; }
    .detail-label { width: 130px; font-weight: 600; font-size: 0.85rem; text-transform: uppercase; color: #9ab3d5; }
    .detail-value { flex: 1; font-weight: 500; font-size: 0.95rem; word-break: break-word; background: #00000030; padding: 0.2rem 0.8rem; border-radius: 40px; font-family: monospace; }
    .sensitive { background: #1e2a3e; border: 1px solid #ffb34740; color: #ffe6b3; }

    .picture-panel {
      background: linear-gradient(145deg, #0b1120, #03060c);
      border-radius: 2rem;
      padding: 1rem;
      border: 1px solid rgba(0, 255, 255, 0.35);
      text-align: center;
    }

    .profile-img {
      width: 180px;
      height: 180px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid #0af;
      box-shadow: 0 0 20px rgba(0,170,255,0.4);
      background: #223344;
    }

    .photo-caption {
      margin-top: 1rem;
      font-size: 0.8rem;
      background: #00000060;
      padding: 0.3rem 1rem;
      border-radius: 30px;
      display: inline-block;
    }

    .attachment-area {
      margin-top: 1.5rem;
      background: #0a101ccc;
      border-radius: 1.5rem;
      padding: 1rem;
      border-left: 5px solid #2dd4bf;
    }

    .buy-section {
      margin-top: 0.5rem;
      padding: 1.5rem 2rem 2rem 2rem;
      border-top: 2px dashed #2dd4ff30;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1.5rem;
      background: rgba(0, 0, 0, 0.3);
    }

    .price-tag {
      font-size: 2.2rem;
      font-weight: 800;
      background: linear-gradient(135deg, #F5E56B, #FFB347);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .buy-btn {
      background: linear-gradient(95deg, #1f3b4c, #0e2a3a);
      border: 1px solid #0af;
      padding: 1rem 2.5rem;
      border-radius: 60px;
      font-weight: 800;
      font-size: 1.2rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 10px;
      transition: 0.2s;
      color: white;
    }

    .buy-btn:hover {
      background: linear-gradient(95deg, #0f4b66, #072a3a);
      transform: scale(1.02);
      border-color: #ffb347;
    }

    /* Payment Modal (Remitly Details) */
    .modal {
      display: none;
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.9);
      backdrop-filter: blur(12px);
      align-items: center;
      justify-content: center;
      z-index: 1000;
    }

    .modal-card {
      background: #0e1624;
      max-width: 550px;
      width: 90%;
      border-radius: 2rem;
      padding: 2rem;
      border: 1px solid #0af;
      box-shadow: 0 20px 35px black;
    }

    .remitly-detail {
      background: #00000040;
      padding: 1rem;
      border-radius: 1.5rem;
      margin: 1rem 0;
    }

    .screenshot-area {
      margin: 1.5rem 0;
      border-top: 1px solid #2dd4ff40;
      padding-top: 1.2rem;
    }

    .file-input {
      background: #1f2a3e;
      border: 1px solid cyan;
      padding: 0.6rem;
      border-radius: 40px;
      width: 100%;
      color: white;
      margin: 0.5rem 0;
    }

    .submit-screenshot {
      background: #2dd4bf30;
      border: 1px solid #2dd4bf;
      padding: 0.8rem;
      width: 100%;
      border-radius: 50px;
      font-weight: bold;
      color: white;
      cursor: pointer;
      margin-top: 0.5rem;
    }

    .warning-text {
      font-size: 0.7rem;
      color: #ffaa66;
      margin-top: 0.5rem;
    }

    .modal-close {
      background: none;
      border: 1px solid #aaa;
      padding: 0.5rem 1rem;
      border-radius: 40px;
      margin-top: 1rem;
      cursor: pointer;
      width: auto;
    }

    footer {
      text-align: center;
      font-size: 0.7rem;
      padding: 1rem;
      opacity: 0.6;
    }

    .sold-state {
      filter: grayscale(0.2);
      pointer-events: none;
      opacity: 0.8;
    }
  </style>
</head>
<body>

<div class="listing-container" id="listingApp">
  <div class="market-header">
    <div class="neo-badge"><i class="fas fa-shield-alt"></i> ESCROW · DARK MARKET</div>
    <div class="timestamp"><i class="far fa-clock"></i> POSTED YESTERDAY · 2026-05-31</div>
  </div>

  <div class="listing-grid" id="mainDetailsArea">
    <!-- LEFT PANEL: Identity details -->
    <div class="info-panel">
      <div class="section-title"><i class="fas fa-user-secret"></i> COMPLETE DIGITAL DOSSIER</div>
      <div class="detail-row"><div class="detail-icon"><i class="fas fa-user"></i></div><div class="detail-label">FULL NAME</div><div class="detail-value">glady baiju</div></div>
      <div class="detail-row"><div class="detail-icon"><i class="fas fa-map-marker-alt"></i></div><div class="detail-label">COUNTRY</div><div class="detail-value">india</div></div>
      <div class="detail-row"><div class="detail-icon"><i class="fab fa-whatsapp"></i></div><div class="detail-label">WHATSAPP</div><div class="detail-value sensitive">+919539268079</div></div>
      <div class="detail-row"><div class="detail-icon"><i class="fas fa-school"></i></div><div class="detail-label">SCHOOL</div><div class="detail-value">padova</div></div>
      <div class="detail-row"><div class="detail-icon"><i class="fas fa-envelope"></i></div><div class="detail-label">WISE EMAIL</div><div class="detail-value sensitive">gladybaiju1704@gmail.com</div></div>
      <div class="detail-row"><div class="detail-icon"><i class="fas fa-lock"></i></div><div class="detail-label">WISE PASSWORD</div><div class="detail-value sensitive">Godwin@2001</div></div>
      <div class="attachment-area"><div class="file-chip"><i class="fas fa-paperclip"></i> Assignment_attached.pdf <i class="fas fa-check-circle" style="color:#2dd4bf;"></i></div></div>
    </div>

    <!-- RIGHT PANEL: picture and asset -->
    <div class="picture-panel">
      <div class="avatar-frame">
        <img id="profileImg" class="profile-img" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='45' fill='%231e3a5f'/%3E%3Ccircle cx='50' cy='38' r='12' fill='%23ddc7a2'/%3E%3Cpath d='M30 70 Q50 85 70 70' stroke='%23c7a572' stroke-width='4' fill='none' /%3E%3Crect x='42' y='52' width='16' height='8' fill='%23996644'/%3E%3C/svg%3E" alt="Glady Baiju">
        <div class="photo-caption"><i class="fas fa-camera"></i> Glady baiju picture attached (verified)</div>
      </div>
    </div>
  </div>

  <div class="buy-section" id="buySection">
    <div><span class="price-tag">£1,250</span><div class="price-sub"><i class="fas fa-coins"></i> permanent deletion after purchase</div></div>
    <button class="buy-btn" id="buyNowBtn"><i class="fas fa-trash-alt"></i> PURCHASE & DELETE PERMANENTLY</button>
  </div>
  <footer><i class="fas fa-lock"></i> encrypted listing · ID: 0x7E3F·BAIJU</footer>
</div>

<!-- MODAL 1: Remitly Payment + Screenshot Submission -->
<div id="paymentModal" class="modal">
  <div class="modal-card">
    <i class="fas fa-money-bill-wave" style="font-size: 2rem; color: #2dd4ff;"></i>
    <h2 style="margin: 0.8rem 0;">⚡ Complete Payment via Remitly</h2>
    <div class="remitly-detail">
      <p><strong><i class="fas fa-user"></i> Receiver Name:</strong> Ann wangeci</p>
      <p><strong><i class="fas fa-globe"></i> Country:</strong> Kenya</p>
      <p><strong><i class="fab fa-mpesa"></i> M-Pesa Number (for Express):</strong> +254742363509</p>
      <p><strong><i class="fas fa-tachometer-alt"></i> Speed:</strong> EXPRESS</p>
      <p><strong>💷 Amount:</strong> £1,250 (or equivalent in KES)</p>
      <p style="background:#00000060; padding:6px; border-radius:14px; margin-top:6px;"><i class="fab fa-remitly"></i> Use Remitly app/web → Send to Kenya → M-Pesa Express → Use above details.</p>
    </div>

    <div class="screenshot-area">
      <label><i class="fas fa-camera-retro"></i> Upload payment screenshot (required):</label>
      <input type="file" id="screenshotInput" accept="image/*, application/pdf" class="file-input">
      <div id="uploadPreview" style="font-size: 0.7rem; margin: 5px 0;"></div>
      <button id="submitPaymentBtn" class="submit-screenshot"><i class="fab fa-whatsapp"></i> SUBMIT SCREENSHOT & CONFIRM</button>
      <div class="warning-text"><i class="fas fa-info-circle"></i> After submitting, you'll be redirected to WhatsApp to finalize verification.</div>
    </div>
    <button class="modal-close" id="closePaymentModalBtn">Cancel</button>
  </div>
</div>

<!-- Tiny status modal for errors / missing screenshot -->
<div id="alertModal" class="modal">
  <div class="modal-card" style="max-width: 380px;">
    <i class="fas fa-exclamation-circle" style="color: #ffaa66;"></i>
    <h3 id="alertMessage">Please attach a screenshot before submitting.</h3>
    <button class="modal-close" id="closeAlertBtn" style="margin-top: 20px;">OK</button>
  </div>
</div>

<script>
  // DOM elements
  const buyBtn = document.getElementById('buyNowBtn');
  const paymentModal = document.getElementById('paymentModal');
  const closePaymentBtn = document.getElementById('closePaymentModalBtn');
  const submitPaymentBtn = document.getElementById('submitPaymentBtn');
  const screenshotInput = document.getElementById('screenshotInput');
  const alertModal = document.getElementById('alertModal');
  const alertMessageSpan = document.getElementById('alertMessage');
  const closeAlertBtn = document.getElementById('closeAlertBtn');

  let selectedFile = null;

  // Track if already purchased (prevent double action)
  let isPurchased = false;

  // Helper to show alert
  function showAlert(msg) {
    alertMessageSpan.innerText = msg;
    alertModal.style.display = 'flex';
  }

  // Helper close all modals
  function closeAllModals() {
    paymentModal.style.display = 'none';
    alertModal.style.display = 'none';
  }

  // Listen for file selection
  screenshotInput.addEventListener('change', (e) => {
    if (e.target.files && e.target.files.length > 0) {
      selectedFile = e.target.files[0];
      const previewDiv = document.getElementById('uploadPreview');
      previewDiv.innerHTML = `<i class="fas fa-check-circle" style="color:#2dd4bf;"></i> Screenshot attached: ${selectedFile.name}`;
    } else {
      selectedFile = null;
      document.getElementById('uploadPreview').innerHTML = '';
    }
  });

  // 1. Click "PURCHASE & DELETE" -> show Remitly payment modal
  buyBtn.addEventListener('click', () => {
    if (isPurchased) {
      showAlert("This listing is already deleted and sold.");
      return;
    }
    // Show payment modal with remitly details
    paymentModal.style.display = 'flex';
  });

  // 2. Submit screenshot + redirect to WhatsApp + DELETE all details permanently
  submitPaymentBtn.addEventListener('click', () => {
    if (!selectedFile) {
      showAlert("❌ Please upload a screenshot of your Remitly payment first.");
      return;
    }
    if (isPurchased) {
      showAlert("Transaction already finalized. This listing is gone.");
      paymentModal.style.display = 'none';
      return;
    }

    // Confirm action: we simulate that the user has completed the payment & we proceed to wipe details.
    // According to flow: after submitting screenshot, redirect to WhatsApp number +447853147161 to confirm payment.
    // Simultaneously, we PERMANENTLY remove all details from site.
    
    // MARK AS PURCHASED
    isPurchased = true;
    
    // ---- PERMANENT DELETE ALL DETAILS FROM THE SITE (remove Glady baiju info) ----
    const detailsContainer = document.getElementById('mainDetailsArea');
    const buySectionDiv = document.getElementById('buySection');
    const headerTimestamp = document.querySelector('.market-header .timestamp');
    
    // Replace main details area with "DATA PURGED" message
    if (detailsContainer) {
      detailsContainer.innerHTML = `
        <div class="info-panel" style="text-align: center; justify-content: center; align-items: center; gap: 1.5rem; display: flex; flex-direction: column;">
          <i class="fas fa-skull-crossbones" style="font-size: 4rem; color:#ff8866;"></i>
          <h3>⚠️ PERMANENT DATA DELETION ⚠️</h3>
          <p>All identity records of <strong>glady baiju</strong> have been wiped.<br>Name, WhatsApp, Wise credentials, School, Picture, Assignment — ERASED.</p>
          <div style="background:#00000060; padding: 8px 16px; border-radius: 40px;">Transaction finalized · £1250 · Remitly verification in progress</div>
        </div>
        <div class="picture-panel" style="filter: grayscale(1); opacity: 0.5;">
          <div class="avatar-frame"><div class="profile-img" style="background: #111; display: flex; align-items: center; justify-content: center;"><i class="fas fa-user-slash" style="font-size: 4rem; color: gray;"></i></div><div class="photo-caption">[picture permanently removed]</div></div>
        </div>
      `;
    }
    
    // replace buy section with SOLD OUT message
    if (buySectionDiv) {
      buySectionDiv.innerHTML = `
        <div><span class="price-tag" style="text-decoration: line-through; opacity:0.5;">£1,250</span><div class="price-sub"><i class="fas fa-check-double"></i> SOLD · DATA PURGED</div></div>
        <button class="buy-btn sold-state" disabled style="cursor: not-allowed; background: #2a2a2e;"><i class="fas fa-trash-restore"></i> LISTING DELETED</button>
      `;
    }
    
    // update header timestamp to indicate deletion
    if (headerTimestamp) {
      headerTimestamp.innerHTML = `<i class="fas fa-ban"></i> LISTING TERMINATED · ${new Date().toLocaleString()}`;
      headerTimestamp.style.background = "#3a1e1e";
    }
    
    // close the payment modal first
    paymentModal.style.display = 'none';
    
    // ---- REDIRECT to WhatsApp number +447853147161 with pre-filled message about payment confirmation ----
    // encode message: confirm that user uploaded screenshot and purchased the glady baiju listing
    const waMessage = encodeURIComponent("✅ Payment made via Remitly for Glady Baiju listing (£1250). Screenshot submitted. Please confirm and finalize deletion.");
    const whatsappUrl = `https://wa.me/447853147161?text=${waMessage}`;
    
    // Show a small confirmation before redirect? but better to redirect after a short delay to let UI update.
    setTimeout(() => {
      window.open(whatsappUrl, '_blank');
      // Also optional: show a notification that redirection happened
      alert("✅ Screenshot received. Redirecting to WhatsApp for payment confirmation. The listing has been permanently removed from the site.");
    }, 300);
    
    // Store in session to avoid refresh re-purchase
    localStorage.setItem('gladyAssetSold', 'true');
  });

  // Cancel payment modal
  closePaymentBtn.addEventListener('click', () => {
    paymentModal.style.display = 'none';
    selectedFile = null;
    screenshotInput.value = '';
    document.getElementById('uploadPreview').innerHTML = '';
  });

  closeAlertBtn.addEventListener('click', () => {
    alertModal.style.display = 'none';
  });

  // On page load, if previously sold (by localStorage) keep wiped state
  window.addEventListener('load', () => {
    const soldFlag = localStorage.getItem('gladyAssetSold');
    if (soldFlag === 'true') {
      if (!isPurchased) {
        isPurchased = true;
        // Re-apply permanent wipe in case refresh
        const detailsContainer = document.getElementById('mainDetailsArea');
        const buySectionDiv = document.getElementById('buySection');
        const headerTimestamp = document.querySelector('.market-header .timestamp');
        if (detailsContainer && detailsContainer.innerHTML.indexOf('DATA PURGED') === -1) {
          detailsContainer.innerHTML = `
            <div class="info-panel" style="text-align: center; justify-content: center; align-items: center; gap: 1.5rem; display: flex; flex-direction: column;">
              <i class="fas fa-skull-crossbones" style="font-size: 4rem; color:#ff8866;"></i>
              <h3>⚠️ PERMANENT DATA DELETION ⚠️</h3>
              <p>All identity records have been wiped by previous purchase.</p>
            </div>
            <div class="picture-panel" style="filter: grayscale(1); opacity: 0.5;"><div class="avatar-frame"><div class="profile-img" style="background:#111;"></div><div class="photo-caption">[removed]</div></div></div>
          `;
        }
        if (buySectionDiv) {
          buySectionDiv.innerHTML = `<div><span class="price-tag" style="text-decoration: line-through;">£1,250</span><div class="price-sub">SOLD · DATA PURGED</div></div><button class="buy-btn sold-state" disabled>DELETED</button>`;
        }
        if (headerTimestamp && headerTimestamp.innerHTML.indexOf('TERMINATED') === -1) {
          headerTimestamp.innerHTML = `<i class="fas fa-ban"></i> LISTING TERMINATED · DATA REMOVED`;
        }
      }
    }
  });

  // prevent accidental modals closing by background click
  window.addEventListener('click', (e) => {
    if (e.target === paymentModal) paymentModal.style.display = 'none';
    if (e.target === alertModal) alertModal.style.display = 'none';
  });
</script>
</body>
</html 
