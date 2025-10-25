<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>রক্তদাতা তালিকা</title>
  <style>
    body { font-family: 'Noto Sans Bengali', sans-serif; margin: 0; background: #f5f8fa; }
    header { background: #064663; color: #fff; text-align: center; padding: 15px 0; }
    .dashboard, .add-donor-form { text-align: center; background: #fff; margin: 15px; padding: 20px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    .dashboard h2 { color: #d00000; }
    .stats { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 10px; }
    .stat-box { background: #064663; color: white; padding: 10px 20px; border-radius: 8px; cursor: pointer; }
    .search-area { text-align: center; margin: 15px; }
    input[type="text"], input[type="date"], select { padding: 8px; border: 1px solid #ccc; border-radius: 5px; }
    .donor-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px; margin: 20px; }
    .donor-card { background: #fff; padding: 15px; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); transition: 0.3s; }
    .donor-card:hover { transform: scale(1.03); }
    .update-btn, .add-btn { background: #008CBA; color: white; border: none; padding: 6px 10px; border-radius: 5px; cursor: pointer; margin-top: 5px; }
    .update-btn:hover, .add-btn:hover { background: #007399; }
  </style>
</head>
<body>
  <header><h1>🩸 রক্তদাতা তালিকা সিস্টেম</h1></header>

  <section class="dashboard">
    <h2>রক্ত গ্রুপ সিলেক্ট করুন</h2>
    <div class="stats" id="bloodStats">
      <div class="stat-box">সব ডোনার: <span id="totalCount">0</span></div>
      <div class="stat-box" onclick="filterByGroup('A+')">A+</div>
      <div class="stat-box" onclick="filterByGroup('A-')">A-</div>
      <div class="stat-box" onclick="filterByGroup('B+')">B+</div>
      <div class="stat-box" onclick="filterByGroup('B-')">B-</div>
      <div class="stat-box" onclick="filterByGroup('O+')">O+</div>
      <div class="stat-box" onclick="filterByGroup('O-')">O-</div>
      <div class="stat-box" onclick="filterByGroup('AB+')">AB+</div>
      <div class="stat-box" onclick="filterByGroup('AB-')">AB-</div>
    </div>
  </section>

  <div class="search-area">
    <input type="text" id="searchInput" placeholder="নাম বা মোবাইল নাম্বার দিয়ে খুঁজুন" onkeyup="searchDonor()">
  </div>

  <div class="add-donor-form">
    <h3>🩸 নতুন ডোনার যোগ করুন</h3>
    <input type="text" id="newName" placeholder="নাম" required>
    <input type="text" id="newPhone" placeholder="ফোন" required>
    <select id="newBlood">
      <option value="">ব্লাড গ্রুপ</option>
      <option>A+</option><option>A-</option><option>B+</option><option>B-</option>
      <option>O+</option><option>O-</option><option>AB+</option><option>AB-</option>
    </select>
    <input type="text" id="newAddress" placeholder="ঠিকানা" required>
    <input type="date" id="newDate" required>
    <button class="add-btn" onclick="addDonor()">ডোনার যোগ করুন</button>
  </div>

  <div class="donor-list" id="donorList"></div>

  <!-- Firebase CDN Scripts -->
  <script type="module">
    // Import Firebase SDKs
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-app.js";
    import { getFirestore, collection, addDoc, getDocs } from "https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore.js";

    // Firebase config
    const firebaseConfig = {
      apiKey: "AIzaSyD_9ZyzEhObuiluLdiqUYNVcGZ1zR1PDl8",
      authDomain: "bajitpur-view.firebaseapp.com",
      projectId: "bajitpur-view",
      storageBucket: "bajitpur-view.firebasestorage.app",
      messagingSenderId: "77616378319",
      appId: "1:77616378319:web:4afab68cf24da781c7e2ba",
      measurementId: "G-V4KJSN3JEZ"
    };

    // Initialize Firebase + Firestore
    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);

    const donorList = document.getElementById('donorList');
    const totalCount = document.getElementById('totalCount');
    let donors = [];

    async function loadDonors(){
      donors = [];
      const querySnapshot = await getDocs(collection(db, "donors"));
      querySnapshot.forEach((doc) => donors.push(doc.data()));
      renderDonors(donors);
    }

    async function addDonor(){
      const name = document.getElementById('newName').value.trim();
      const phone = document.getElementById('newPhone').value.trim();
      const blood = document.getElementById('newBlood').value;
      const address = document.getElementById('newAddress').value.trim();
      const date = document.getElementById('newDate').value;

      if(name && phone && blood && address && date){
        await addDoc(collection(db, "donors"), { name, phone, blood, address, lastDonate: date });
        alert('✅ নতুন ডোনার সফলভাবে যুক্ত হয়েছে');
        document.getElementById('newName').value = '';
        document.getElementById('newPhone').value = '';
        document.getElementById('newBlood').value = '';
        document.getElementById('newAddress').value = '';
        document.getElementById('newDate').value = '';
        loadDonors();
      } else {
        alert('সব ঘর পূরণ করুন');
      }
    }

    function renderDonors(list){
      donorList.innerHTML = '';
      totalCount.textContent = list.length;
      list.forEach((d) => {
        const daysAgo = Math.floor((new Date() - new Date(d.lastDonate)) / (1000*60*60*24));
        const status = daysAgo >= 90 ? '✅ রক্তদানে যোগ্য' : `⏳ ${90 - daysAgo} দিন বাকি`;
        donorList.innerHTML += `
          <div class="donor-card">
            <h3>${d.name}</h3>
            <p>📞 <a href="tel:${d.phone}">${d.phone}</a></p>
            <p>🩸 ${d.blood}</p>
            <p>🏠 ${d.address}</p>
            <p>🗓 ${d.lastDonate}</p>
            <p>${status}</p>
          </div>`;
      });
    }

    function searchDonor(){
      const q = document.getElementById('searchInput').value.toLowerCase();
      const filtered = donors.filter(d => d.name.toLowerCase().includes(q) || d.phone.includes(q));
      renderDonors(filtered);
    }

    function filterByGroup(group){
      const filtered = donors.filter(d => d.blood === group);
      renderDonors(filtered);
    }

    loadDonors(); // প্রথমে ডেটা লোড
  </script>
</body>
</html>
