<!DOCTYPE html>
<html lang="hy">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Հոգեհանգստի հրավիրատոմս</title>
  <meta name="description" content="Հրավերի էջ՝ պապիկի հոգեհանգստի և հուղարկավորության մանրամասներով։" />
  <!-- Open Graph for sharing -->
  <meta property="og:title" content="Հոգեհանգստի հրավիրատոմս" />
  <meta property="og:description" content="Խոնարհ գրությամբ հրավիրում ենք մասնակցելու հանգուցյալ սիրելի պապիկի հոգեհանգստին։" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="preview.jpg" />
  <style>
    :root{
      --bg:#111213; /* near-black */
      --card:#1a1b1d;
      --text:#e9e9ea;
      --muted:#b7b7b7;
      --accent:#ffffff;
      --border:#2a2b2e;
      --ribbon:#000000;
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,Noto Sans,Arial,"Apple Color Emoji","Segoe UI Emoji"}
    a{color:inherit}
    .container{max-width:860px;margin:0 auto;padding:24px}
    .card{background:var(--card);border:1px solid var(--border);border-radius:20px;overflow:hidden;box-shadow:0 8px 24px rgba(0,0,0,.35)}
    .hero{position:relative;display:grid;grid-template-columns:1fr;}
    .photo{position:relative;aspect-ratio:16/9;background:#0c0d0e;display:flex;align-items:center;justify-content:center;overflow:hidden}
    .photo img{width:100%;height:100%;object-fit:cover;object-position: center 70%; /* կենտրոնից 30% ներքև */filter:grayscale(100%)}
    .ribbon{position:absolute;left:16px;bottom:12px;background:var(--ribbon);color:#fff;padding:6px 10px;border-radius:999px;font-size:14px;letter-spacing:.3px;display:flex;align-items:center;gap:8px}
    .ribbon::before{content:"";display:inline-block;width:10px;height:10px;border-radius:50%;background:#fff}
    .content{padding:22px}
    h1{margin:0 0 4px 0;font-weight:700;font-size:30px;letter-spacing:.3px}
    .dates{color:var(--muted);font-size:15px;margin-bottom:18px}
    .quote{margin:14px 0 20px 0;font-style:italic;color:#cfcfcf}
    .grid{display:grid;gap:16px}
    @media(min-width:720px){.grid{grid-template-columns:1fr 1fr}}
    .section{border:1px solid var(--border);border-radius:16px;padding:16px}
    .section h2{margin:0 0 10px 0;font-size:18px}
    .kv{display:grid;grid-template-columns:140px 1fr;gap:6px 12px}
    .kv div:nth-child(odd){color:var(--muted)}
    .btns{display:flex;flex-wrap:wrap;gap:10px;margin-top:18px}
    button, .btn{appearance:none;border:1px solid var(--border);background:#000;color:#fff;padding:10px 14px;border-radius:12px;cursor:pointer}
    button:active{transform:translateY(1px)}
    .footer{padding:18px;color:var(--muted);text-align:center}
    hr{border:0;border-top:1px solid var(--border);margin:20px 0}
    /* Print */
    @media print{
      body{background:#fff;color:#000}
      .card{box-shadow:none;border-color:#000}
      .ribbon{background:#000;color:#fff}
      .btns{display:none}
      a{color:#000;text-decoration:underline}
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <!-- HERO -->
      <div class="hero">
        <div class="photo">
          <!-- Replace src with your loved one's photo file name -->
          <img src="grandfather.jpg" alt="Սիրելի պապիկի լուսանկար" />
        </div>
        <div class="ribbon" aria-label="մահվան սեւ ժապավեն">Հիշատակին</div>
      </div>

      <div class="content">
        <h1 id="fullName">Պետրոս Համբարձումյան</h1>
        <div class="dates" id="lifeDates">1945 — 2025</div>
        <p class="quote" id="quote">«Եվ Աստված կհոգա ամեն արցունքը նրանց աչքերից…» (Հայտնություն 21:4)</p>

        <div class="grid">
          <!-- Service details -->
          <section class="section">
            <h2>Հոգեհանգստի և հուղարկավորության մանրամասներ</h2>
            <div class="kv">
              <div>Հոգեհանգիստ</div>
              <div id="wakeDate">Չորեքշաբթի, 27 Օգոստոս 2025 · 19:00</div>
              <div>Վայր</div>
              <div id="wakePlace">Սուրբ Սարգիս եկեղեցի</div>
              <div>Հուղարկավորություն</div>
              <div id="funeralDate">Հինգշաբթի, 28 Օգոստոս 2025 · 13:00</div>
              <div>Շիրիմ</div>
              <div id="burialPlace">կոտայք Ակունք</div>
            </div>
            <div class="btns">
              <a class="btn" id="mapWake" href="#" target="_blank" rel="noopener">Բացել քարտեզը (Հոգեհանգիստ)</a>
              <a class="btn" id="mapFuneral" href="#" target="_blank" rel="noopener">Բացել քարտեզը (Հուղարկավորություն)</a>
            </div>
          </section>

          <!-- Family / contacts -->
          <section class="section">
            <h2>Ընտանիքի հաղորդագրությունը</h2>
            <p id="familyMsg">Խոնարհ խնդրանք՝ ծաղիկների փոխարեն, ցանկության դեպքում, կարելի է օգնություն ցուցաբերել եկեղեցուն կամ բարեգործական հիմնադրամին։</p>
            <hr>
            <div class="kv">
              <div>Կապ</div>
              <div id="contact">Արթուր — +374 43 53 73 53</div>
              <div>Հասցե</div>
              <div id="address">Ք. Աբովյան, գ, Ակունք</div>
            </div>
            <div class="btns">
              <button id="addCalendar">Ավելացնել օրացույցին (.ics)</button>
              <button id="print">Տպել</button>
              <button id="share">Կիսվել</button>
            </div>
          </section>
        </div>

        <div class="footer">
          Եթե չեք կարողանում այցելել, ձեր աղոթքը մեզ համար մեծ մխիթարություն է։
        </div>
      </div>
    </div>
  </div>

<script>
  // === CONFIGURATION: EDIT THESE FIELDS ===
  const DATA = {
    fullName: "Պետրոս Համբարձումյան",
    lifeDates: "1945 — 2025",
    quote: "«Եվ Աստված կհոգա ամեն արցունքը նրանց աչքերից…» (Հայտնություն 21:4)",
    wake: {
      title: "Հոգեհանգիստ",
      datetime: new Date("2025-08-27T19:00:00+04:00"),
      place: "Սուրբ Սարգիս եկեղեցի",
      maps: "https://maps.google.com/?q=Սուրբ Անանիա եկեղեցի Երևան"
    },
    funeral: {
      title: "Հուղարկավորություն",
      datetime: new Date("2025-08-28T13:00:00+04:00"),
      place: "կոտայք Ակունք",
      maps: "https://maps.google.com/?q=Երևանի քաղաքային պանթեոն"
    },
    contact: "Արթուր — +374 43 53 73 53",
    address: "Ք. Աբովյան գ Ակունք",
    familyMsg: "Խոնարհ խնդրանք՝ ծաղիկների փոխարեն, ցանկության դեպքում, կարելի է օգնություն ցուցաբերել եկեղեցուն կամ բարեգործական հիմնադրամին։",
  };

  // === FILL UI ===
  function formatDate(dt){
    // Armenian locale fallback
    return dt.toLocaleString("hy-AM", { weekday:"long", day:"2-digit", month:"long", year:"numeric", hour:"2-digit", minute:"2-digit"});
  }
  document.getElementById('fullName').textContent = DATA.fullName;
  document.getElementById('lifeDates').textContent = DATA.lifeDates;
  document.getElementById('quote').textContent = DATA.quote;
  document.getElementById('wakeDate').textContent = formatDate(DATA.wake.datetime);
  document.getElementById('wakePlace').textContent = DATA.wake.place;
  document.getElementById('funeralDate').textContent = formatDate(DATA.funeral.datetime);
  document.getElementById('burialPlace').textContent = DATA.funeral.place;
  document.getElementById('contact').textContent = DATA.contact;
  document.getElementById('address').textContent = DATA.address;
  document.getElementById('familyMsg').textContent = DATA.familyMsg;
  document.getElementById('mapWake').href = DATA.wake.maps;
  document.getElementById('mapFuneral').href = DATA.funeral.maps;

  // === BUTTONS ===
  document.getElementById('print').addEventListener('click',()=>window.print());
  document.getElementById('share').addEventListener('click', async ()=>{
    const shareData = {
      title: document.title,
      text: `Խոնարհ հրավեր՝ ${DATA.fullName}-ի հոգեհանգիստ և հուղարկավորություն`,
      url: location.href
    }
    if(navigator.share){
      try{ await navigator.share(shareData);}catch(e){}
    }else{
      prompt('Պատճենեք հղումը և ուղարկեք:', location.href);
    }
  });

  // === ICS GENERATOR ===
  function toICSDate(d){
    const pad=n=>String(n).padStart(2,'0');
    const y=d.getUTCFullYear();
    const m=pad(d.getUTCMonth()+1);
    const day=pad(d.getUTCDate());
    const h=pad(d.getUTCHours());
    const min=pad(d.getUTCMinutes());
    return `${y}${m}${day}T${h}${min}00Z`;
  }

  function downloadICS(){
    const dtStart = new Date(DATA.wake.datetime);
    const dtEnd = new Date(dtStart.getTime()+2*60*60*1000); // 2 hours default
    const lines = [
      'BEGIN:VCALENDAR',
      'VERSION:2.0',
      'PRODID:-//Memorial Invite//HY//',
      'BEGIN:VEVENT',
      `UID:${Date.now()}@memorial`,
      `DTSTAMP:${toICSDate(new Date())}`,
      `DTSTART:${toICSDate(dtStart)}`,
      `DTEND:${toICSDate(dtEnd)}`,
      `SUMMARY:${DATA.fullName} — ${DATA.wake.title}`,
      `LOCATION:${DATA.wake.place}`,
      `DESCRIPTION:${DATA.familyMsg}`,
      'END:VEVENT',
      'END:VCALENDAR'
    ].join('\r\n');
    const blob = new Blob([lines], {type:'text/calendar'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'memorial-invite.ics';
    document.body.appendChild(a); a.click(); a.remove();
    URL.revokeObjectURL(url);
  }
  document.getElementById('addCalendar').addEventListener('click', downloadICS);
</script>
</body>
</html>
