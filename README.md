<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CS Farul Constanta - Sistem de Raportare Performante Sportive</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800&family=Inter:wght@400;500;600&display=swap');
  :root {
    --blue: #1A3A8F; --blue2: #0E2570; --blue3: #2450B8;
    --white: #FFFFFF; --offwhite: #F4F7FF; --ice: #EBF0FA;
    --muted: #5A6A8A; --border: #C8D4EC;
    --green: #1A7A40; --red: #B91C1C; --radius: 8px;
  }
  *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
  body{font-family:'Inter',sans-serif;background:var(--ice);color:#1a2540;min-height:100vh}
  header{background:var(--blue);position:sticky;top:0;z-index:100;box-shadow:0 3px 16px rgba(14,37,112,.40);border-bottom:3px solid var(--blue3)}
  .header-inner{max-width:1440px;margin:0 auto;padding:10px 28px;display:flex;align-items:center;gap:18px}
  .club-logo{width:56px;height:66px;flex-shrink:0}
  .header-divider{width:1px;height:48px;background:rgba(255,255,255,.25);flex-shrink:0}
  .header-text h1{font-family:'Barlow Condensed',sans-serif;font-size:20px;font-weight:800;color:var(--white);letter-spacing:.05em;text-transform:uppercase;line-height:1.15}
  .header-text p{font-size:11px;color:rgba(255,255,255,.70);letter-spacing:.14em;text-transform:uppercase;margin-top:3px}
  .header-badge{margin-left:auto;background:var(--white);color:var(--blue);font-family:'Barlow Condensed',sans-serif;font-weight:800;font-size:13px;letter-spacing:.08em;padding:6px 16px;border-radius:50px;white-space:nowrap}
  main{max-width:1440px;margin:0 auto;padding:26px 20px 70px}
  .stats-bar{display:flex;gap:14px;margin-bottom:24px;flex-wrap:wrap}
  .stat-card{background:var(--white);border:1px solid var(--border);border-radius:var(--radius);padding:14px 22px;flex:1;min-width:130px;text-align:center;border-top:3px solid var(--blue)}
  .stat-card .num{font-family:'Barlow Condensed',sans-serif;font-size:34px;font-weight:800;color:var(--blue);line-height:1}
  .stat-card .lbl{font-size:11px;color:var(--muted);margin-top:4px;text-transform:uppercase;letter-spacing:.08em}
  .stat-card.green .num{color:var(--green)}
  .stat-card.accent .num{color:var(--blue3)}
  .tabs{display:flex;gap:4px;margin-bottom:22px;border-bottom:2px solid var(--border)}
  .tab-btn{font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;padding:10px 22px;border:none;background:transparent;cursor:pointer;color:var(--muted);border-bottom:3px solid transparent;margin-bottom:-2px;transition:color .18s,border-color .18s;border-radius:var(--radius) var(--radius) 0 0}
  .tab-btn:hover{color:var(--blue)}
  .tab-btn.active{color:var(--blue);border-bottom-color:var(--blue);background:rgba(26,58,143,.06)}
  .panel{display:none}.panel.active{display:block}
  .form-card{background:var(--white);border:1px solid var(--border);border-radius:var(--radius);padding:28px 30px 34px;margin-bottom:22px}
  .form-card h2{font-family:'Barlow Condensed',sans-serif;font-size:19px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--blue);margin-bottom:22px;padding-bottom:12px;border-bottom:2px solid var(--blue);display:flex;align-items:center;gap:10px}
  .section-badge{background:var(--blue);color:var(--white);font-size:11px;padding:2px 8px;border-radius:4px;letter-spacing:.1em;margin-left:auto}
  .form-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:16px 20px}
  .form-group{display:flex;flex-direction:column;gap:5px}
  .form-group.full{grid-column:1/-1}
  .form-group label{font-size:11px;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.08em}
  .form-group input,.form-group select,.form-group textarea{font-family:'Inter',sans-serif;font-size:14px;border:1.5px solid var(--border);border-radius:6px;padding:9px 12px;color:#1a2540;background:var(--white);transition:border-color .18s;outline:none}
  .form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--blue);box-shadow:0 0 0 3px rgba(26,58,143,.10)}
  .form-group input::placeholder{color:#b0bbc8}
  .required-star{color:var(--blue3);margin-left:2px}
  .triple-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}
  .triple-label{font-size:11px;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-bottom:8px}
  .result-block{background:var(--offwhite);border:1px solid var(--border);border-radius:6px;padding:14px 16px}
  .result-block .rb-title{font-family:'Barlow Condensed',sans-serif;font-size:13px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.06em;margin-bottom:10px;border-bottom:1px solid var(--border);padding-bottom:6px}
  .result-block .form-group{margin-bottom:8px}
  .pb-row{display:flex;gap:10px;flex-wrap:wrap}
  .pb-row input,.pb-row select{flex:1;min-width:130px;font-family:'Inter',sans-serif;font-size:14px;border:1.5px solid var(--border);border-radius:6px;padding:9px 12px;color:#1a2540;background:var(--white);transition:border-color .18s;outline:none}
  .pb-row input:focus,.pb-row select:focus{border-color:var(--blue);box-shadow:0 0 0 3px rgba(26,58,143,.10)}
  .btn{font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;padding:11px 24px;border-radius:6px;border:2px solid transparent;cursor:pointer;transition:all .18s;display:inline-flex;align-items:center;gap:7px}
  .btn-primary{background:var(--blue);color:var(--white);border-color:var(--blue)}
  .btn-primary:hover{background:var(--blue2)}
  .btn-outline{background:transparent;color:#1a2540;border-color:var(--border)}
  .btn-outline:hover{border-color:var(--blue);color:var(--blue)}
  .btn-danger{background:transparent;color:var(--red);border-color:var(--red);font-size:13px;padding:6px 12px}
  .btn-danger:hover{background:var(--red);color:#fff}
  .btn-sm{font-size:12px;padding:6px 12px}
  .form-actions{margin-top:26px;display:flex;gap:12px;flex-wrap:wrap;border-top:1px solid var(--border);padding-top:22px}
  .filter-bar{background:var(--white);border:1px solid var(--border);border-radius:var(--radius);padding:16px 22px;margin-bottom:20px;display:flex;gap:12px;flex-wrap:wrap;align-items:flex-end}
  .filter-bar .form-group{flex:1;min-width:150px;margin:0}
  .filter-bar label{font-size:10px;margin-bottom:4px}
  .filter-bar input,.filter-bar select{font-size:13px;padding:7px 10px}
  .table-wrap{background:var(--white);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden}
  .table-header{padding:15px 20px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--border);gap:12px;flex-wrap:wrap}
  .table-header h3{font-family:'Barlow Condensed',sans-serif;font-size:16px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--blue)}
  .table-actions{display:flex;gap:8px}
  .scroll-x{overflow-x:auto}
  table{width:100%;border-collapse:collapse;font-size:12.5px;min-width:1600px}
  thead tr{background:var(--blue);color:var(--white)}
  thead th{font-family:'Barlow Condensed',sans-serif;font-size:11px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;padding:11px 10px;text-align:left;white-space:nowrap;cursor:pointer;user-select:none}
  thead th:hover{background:var(--blue2)}
  thead th .si{color:rgba(255,255,255,.5);margin-left:3px;font-size:9px}
  tbody tr{border-bottom:1px solid var(--border);transition:background .12s}
  tbody tr:hover{background:var(--ice)}
  tbody tr:last-child{border-bottom:none}
  td{padding:9px 10px;vertical-align:middle}
  .badge{display:inline-block;font-size:10px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;padding:2px 7px;border-radius:50px}
  .badge-lot{background:rgba(26,122,64,.13);color:var(--green)}
  .badge-no{background:var(--ice);color:var(--muted)}
  .badge-blue{background:rgba(26,58,143,.10);color:var(--blue)}
  .perf-val{font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;color:var(--blue)}
  .perf-unit{font-size:10px;color:var(--muted);margin-left:2px}
  .mini-results{font-size:11px;line-height:1.6}
  .mini-results span{display:inline-block;background:var(--ice);border-radius:3px;padding:1px 5px;margin:1px 2px 1px 0;color:var(--blue);font-weight:600;cursor:help}
  .no-data{text-align:center;padding:60px 20px;color:var(--muted)}
  .no-data .icon{font-size:48px;margin-bottom:12px}
  .modal-overlay{display:none;position:fixed;inset:0;background:rgba(14,37,112,.50);z-index:500;justify-content:center;align-items:center;padding:20px}
  .modal-overlay.open{display:flex}
  .modal{background:var(--white);border-radius:var(--radius);padding:32px;max-width:960px;width:100%;max-height:90vh;overflow-y:auto;position:relative}
  .modal h2{font-family:'Barlow Condensed',sans-serif;font-size:20px;font-weight:800;color:var(--blue);margin-bottom:20px;border-bottom:3px solid var(--blue);padding-bottom:10px;text-transform:uppercase;letter-spacing:.05em}
  .modal-close{position:absolute;top:16px;right:18px;background:none;border:none;font-size:22px;cursor:pointer;color:var(--muted);transition:color .15s}
  .modal-close:hover{color:var(--red)}
  .detail-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px 28px}
  .detail-item label{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:.1em;font-weight:600}
  .detail-item span{display:block;font-size:14px;color:#1a2540;font-weight:500;margin-top:3px}
  .detail-section-title{grid-column:1/-1;font-family:'Barlow Condensed',sans-serif;font-size:14px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.07em;margin-top:12px;padding-top:12px;border-top:1px solid var(--border)}
  .alert{padding:12px 18px;border-radius:6px;margin-bottom:16px;font-size:14px;display:none}
  .alert.success{background:rgba(26,122,64,.10);color:var(--green);border-left:4px solid var(--green)}
  .alert.error{background:rgba(185,28,28,.08);color:var(--red);border-left:4px solid var(--red)}
  .alert.show{display:block}
  .pagination{display:flex;justify-content:flex-end;gap:6px;padding:14px 18px;border-top:1px solid var(--border);align-items:center;flex-wrap:wrap}
  .page-info{font-size:12px;color:var(--muted);margin-right:auto}
  .page-btn{font-family:'Barlow Condensed',sans-serif;font-size:13px;font-weight:700;padding:5px 12px;border-radius:4px;border:1.5px solid var(--border);background:var(--white);cursor:pointer;transition:all .15s}
  .page-btn:hover,.page-btn.active{background:var(--blue);color:var(--white);border-color:var(--blue)}
  @media(max-width:700px){.header-inner{padding:10px 14px}.club-logo{width:44px;height:52px}main{padding:14px 10px 50px}.form-card{padding:18px 14px}.triple-grid{grid-template-columns:1fr}.detail-grid{grid-template-columns:1fr}}
  @media print{header,.tabs,.filter-bar,.form-card,.stats-bar,.table-actions,.btn,.pagination{display:none!important}.table-wrap{border:none}table{font-size:9px;min-width:unset}.panel{display:block!important}}
</style>
</head>
<body>
<header>
  <div class="header-inner">
    <svg class="club-logo" viewBox="0 0 120 142" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <clipPath id="shieldClip">
          <path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z"/>
        </clipPath>
      </defs>
      <!-- Scut exterior albastru -->
      <path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z" fill="#1A3A8F"/>
      <!-- Bordura alba -->
      <path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z" fill="none" stroke="#ffffff" stroke-width="3"/>
      <!-- Scut interior contur -->
      <path d="M60 10 L107 10 L107 90 Q107 122 60 134 Q13 122 13 90 L13 10 Z" fill="none" stroke="#ffffff" stroke-width="1.5"/>
      <!-- Zona text sus (albastru inchis) -->
      <rect x="13" y="10" width="94" height="40" fill="#1A3A8F" clip-path="url(#shieldClip)"/>
      <!-- Linie separatoare alba groasa -->
      <rect x="7" y="48" width="106" height="3.5" fill="#ffffff"/>
      <!-- Zona dungi -->
      <rect x="7" y="51" width="106" height="90" fill="#1A3A8F" clip-path="url(#shieldClip)"/>
      <!-- Dungi albe verticale (clipate la scut) -->
      <rect x="14" y="51" width="9" height="90" fill="#ffffff" clip-path="url(#shieldClip)"/>
      <rect x="29" y="51" width="7" height="90" fill="#ffffff" clip-path="url(#shieldClip)"/>
      <rect x="44" y="51" width="19" height="90" fill="#ffffff" clip-path="url(#shieldClip)"/>
      <rect x="71" y="51" width="7" height="90" fill="#ffffff" clip-path="url(#shieldClip)"/>
      <rect x="86" y="51" width="9" height="90" fill="#ffffff" clip-path="url(#shieldClip)"/>
      <!-- Linie alba sub text -->
      <rect x="13" y="45" width="94" height="2" fill="#ffffff"/>
      <!-- Texte -->
      <text x="60" y="25" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="7" font-weight="bold" fill="#ffffff" letter-spacing="1.8">CLUBUL SPORTIV</text>
      <text x="60" y="38" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="13.5" font-weight="900" fill="#ffffff" letter-spacing="0.5">&quot;FARUL&quot;</text>
      <text x="60" y="47" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="7.5" font-weight="bold" fill="#ffffff" letter-spacing="4">CONSTANTA</text>
    </svg>
    <div class="header-divider"></div>
    <div class="header-text">
      <h1>Sistem de Raportare &amp; Centralizare Performante Sportive</h1>
      <p>Clubul Sportiv Farul Constanta &mdash; Sectie Tehnico-Metodica</p>
    </div>
    <div class="header-badge" id="yearBadge"></div>
  </div>
</header>

<main>
  <div class="stats-bar">
    <div class="stat-card"><div class="num" id="statTotal">0</div><div class="lbl">Total inregistrari</div></div>
    <div class="stat-card accent"><div class="num" id="statSports">0</div><div class="lbl">Ramuri de sport</div></div>
    <div class="stat-card green"><div class="num" id="statLot">0</div><div class="lbl">Sportivi la lot national</div></div>
    <div class="stat-card"><div class="num" id="statCoaches">0</div><div class="lbl">Antrenori activi</div></div>
    <div class="stat-card accent"><div class="num" id="statPB">0</div><div class="lbl">Record-uri personale</div></div>
  </div>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('add')">+ Adauga Raport</button>
    <button class="tab-btn" onclick="switchTab('list')">Centralizator</button>
    <button class="tab-btn" onclick="switchTab('report')">Raport Progres</button>
  </div>

  <!-- ADD PANEL -->
  <div class="panel active" id="panel-add">
    <div id="alertBox" class="alert"></div>

    <div class="form-card">
      <h2>Date Competitie <span class="section-badge">SECTIUNEA 1</span></h2>
      <div class="form-grid">
        <div class="form-group"><label>Denumirea Competitiei <span class="required-star">*</span></label><input type="text" id="f_comp_name" placeholder="ex: Campionatul National de Atletism"></div>
        <div class="form-group"><label>Nivelul Competitiei <span class="required-star">*</span></label>
          <select id="f_comp_level"><option value="">- Selectati -</option><option>Local / Judetean</option><option>Regional / Zonal</option><option>National</option><option>International</option><option>Campionat European</option><option>Campionat Mondial</option><option>Jocuri Olimpice</option></select>
        </div>
        <div class="form-group"><label>Nr. Structuri Participante <span class="required-star">*</span></label><input type="number" id="f_structures" placeholder="ex: 24" min="1"></div>
        <div class="form-group"><label>Data Competitiei</label><input type="date" id="f_date"></div>
        <div class="form-group"><label>Locul Desfasurarii</label><input type="text" id="f_location" placeholder="ex: Bucuresti, Sala Polivalenta"></div>
      </div>
    </div>

    <div class="form-card">
      <h2>Date Sportiv &amp; Antrenor <span class="section-badge">SECTIUNEA 2</span></h2>
      <div class="form-grid">
        <div class="form-group"><label>Ramura de Sport <span class="required-star">*</span></label>
          <select id="f_sport"><option value="">- Selectati -</option><option>Atletism</option><option>Baschet</option><option>Box</option><option>Ciclism</option><option>Fotbal</option><option>Gimnastica</option><option>Haltere</option><option>Handbal</option><option>Judo</option><option>Karate</option><option>Lupte greco-romane</option><option>Lupte libere</option><option>Natatie</option><option>Polo pe apa</option><option>Tenis</option><option>Tenis de masa</option><option>Volei</option><option>Altul</option></select>
        </div>
        <div class="form-group"><label>Numele Antrenorului <span class="required-star">*</span></label><input type="text" id="f_coach_last" placeholder="Nume"></div>
        <div class="form-group"><label>Prenumele Antrenorului <span class="required-star">*</span></label><input type="text" id="f_coach_first" placeholder="Prenume"></div>
        <div class="form-group"><label>Numele Sportivului <span class="required-star">*</span></label><input type="text" id="f_athlete_last" placeholder="Nume"></div>
        <div class="form-group"><label>Prenumele Sportivului <span class="required-star">*</span></label><input type="text" id="f_athlete_first" placeholder="Prenume"></div>
        <div class="form-group"><label>Categoria de Varsta <span class="required-star">*</span></label>
          <select id="f_age_cat"><option value="">- Selectati -</option><option>Copii</option><option>Juniori III</option><option>Juniori II</option><option>Juniori I</option><option>Cadeti</option><option>Tineret</option><option>Seniori</option><option>Veterani</option></select>
        </div>
        <div class="form-group"><label>Categoria de Greutate (Box/Lupte/Haltere)</label><input type="text" id="f_weight_cat" placeholder="ex: -75 kg, +100 kg"></div>
        <div class="form-group"><label>Anul Legitimarii</label><input type="number" id="f_reg_year" placeholder="ex: 2019" min="1980" max="2035"></div>
        <div class="form-group"><label>Apartenenta la Loturi Nationale</label>
          <select id="f_national_team"><option value="Nu">Nu face parte</option><option value="Lot national">Lot National</option><option value="Lot national de juniori">Lot National Juniori</option><option value="Lot national de cadeti">Lot National Cadeti</option><option value="Lot national de tineret">Lot National Tineret</option><option value="Lot olimpic">Lot Olimpic</option></select>
        </div>
      </div>
    </div>

    <div class="form-card">
      <h2>Performanta Obtinuta <span class="section-badge">SECTIUNEA 3</span></h2>
      <div class="form-grid">
        <div class="form-group"><label>Proba <span class="required-star">*</span></label><input type="text" id="f_event" placeholder="ex: 100m, Saritura in lungime"></div>
        <div class="form-group"><label>Stilul / Varianta</label><input type="text" id="f_style" placeholder="ex: liber, spate, greco-roman, snatch"></div>
        <div class="form-group"><label>Valoarea Performantei</label><input type="number" id="f_perf_value" placeholder="ex: 10.85" step="0.001"></div>
        <div class="form-group"><label>Unitatea de Masura</label>
          <select id="f_perf_unit"><option value="">- fara -</option><option value="cm">cm (centimetri)</option><option value="m">m (metri)</option><option value="s">s (secunde)</option><option value="min">min (minute)</option><option value="kg">kg (kilograme)</option><option value="min:s">min:s</option><option value="pct">pct (puncte)</option></select>
        </div>
        <div class="form-group"><label>Punctaj / Scor Obtinut</label><input type="text" id="f_score" placeholder="ex: 850 pct, 3-1"></div>
        <div class="form-group"><label>Locul Obtinut / Medalie</label>
          <select id="f_place"><option value="">- Selectati -</option><option>Locul 1 - Aur</option><option>Locul 2 - Argint</option><option>Locul 3 - Bronz</option><option>Locul 4</option><option>Locul 5</option><option>Locul 6</option><option>Locul 7</option><option>Locul 8</option><option>Top 10</option><option>Participare</option><option>Calificare</option><option>Record personal</option><option>Record national</option></select>
        </div>
      </div>
    </div>

    <div class="form-card">
      <h2>Istoric Performante &amp; Record Personal <span class="section-badge">SECTIUNEA 4</span></h2>

      <div class="form-group" style="margin-bottom:20px">
        <label>Personal Best - Cea mai buna performanta a sportivului</label>
        <div class="pb-row">
          <input type="number" id="f_pb_value" placeholder="ex: 10.42" step="0.001" style="flex:1;min-width:130px">
          <select id="f_pb_unit" style="flex:1;min-width:120px"><option value="">- unitate -</option><option value="cm">cm</option><option value="m">m</option><option value="s">s</option><option value="min">min</option><option value="kg">kg</option><option value="min:s">min:s</option><option value="pct">pct</option></select>
          <input type="text" id="f_pb_context" placeholder="Detalii PB ex: CM 2024 Budapesta" style="flex:2;min-width:180px">
        </div>
      </div>

      <div class="form-group" style="margin-bottom:20px">
        <label>Locul obtinut la ultima competitie</label>
        <div class="pb-row">
          <select id="f_last_place" style="flex:1;min-width:170px"><option value="">- Selectati -</option><option>Locul 1 - Aur</option><option>Locul 2 - Argint</option><option>Locul 3 - Bronz</option><option>Locul 4</option><option>Locul 5</option><option>Locul 6</option><option>Locul 7</option><option>Locul 8</option><option>Top 10</option><option>Participare</option><option>Calificare</option><option>Record personal</option><option>Record national</option></select>
          <input type="text" id="f_last_comp" placeholder="Denumirea ultimei competitii" style="flex:2;min-width:180px">
          <input type="date" id="f_last_comp_date" style="flex:1;min-width:130px">
        </div>
      </div>

      <div>
        <div class="triple-label">Ultimele 3 rezultate obtinute</div>
        <div class="triple-grid">
          <div class="result-block">
            <div class="rb-title">Rezultat 1 (cel mai recent)</div>
            <div class="form-group"><label>Competitie</label><input type="text" id="f_r1_comp" placeholder="Denumire competitie"></div>
            <div class="form-group"><label>Data</label><input type="date" id="f_r1_date"></div>
            <div class="form-group"><label>Performanta</label><input type="text" id="f_r1_perf" placeholder="ex: 10.85 s, 7.20 m"></div>
            <div class="form-group"><label>Loc / Medalie</label><input type="text" id="f_r1_place" placeholder="ex: Locul 2, Bronz"></div>
          </div>
          <div class="result-block">
            <div class="rb-title">Rezultat 2</div>
            <div class="form-group"><label>Competitie</label><input type="text" id="f_r2_comp" placeholder="Denumire competitie"></div>
            <div class="form-group"><label>Data</label><input type="date" id="f_r2_date"></div>
            <div class="form-group"><label>Performanta</label><input type="text" id="f_r2_perf" placeholder="ex: 10.91 s, 7.10 m"></div>
            <div class="form-group"><label>Loc / Medalie</label><input type="text" id="f_r2_place" placeholder="ex: Locul 1, Aur"></div>
          </div>
          <div class="result-block">
            <div class="rb-title">Rezultat 3</div>
            <div class="form-group"><label>Competitie</label><input type="text" id="f_r3_comp" placeholder="Denumire competitie"></div>
            <div class="form-group"><label>Data</label><input type="date" id="f_r3_date"></div>
            <div class="form-group"><label>Performanta</label><input type="text" id="f_r3_perf" placeholder="ex: 11.02 s, 7.05 m"></div>
            <div class="form-group"><label>Loc / Medalie</label><input type="text" id="f_r3_place" placeholder="ex: Locul 3, Bronz"></div>
          </div>
        </div>
      </div>

      <div class="form-group" style="margin-top:18px">
        <label>Observatii / Note suplimentare</label>
        <textarea id="f_notes" rows="2" style="resize:vertical" placeholder="Record club, detalii tehnice, conditii speciale..."></textarea>
      </div>

      <div class="form-actions">
        <button class="btn btn-primary" onclick="saveRecord()">Salveaza Raportul</button>
        <button class="btn btn-outline" onclick="clearForm()">Curata Formularul</button>
      </div>
    </div>
  </div>

  <!-- LIST PANEL -->
  <div class="panel" id="panel-list">
    <div class="filter-bar">
      <div class="form-group"><label>Cautare rapida</label><input type="text" id="q_search" placeholder="Sportiv, antrenor, sport..." oninput="applyFilters()"></div>
      <div class="form-group"><label>Ramura de sport</label><select id="q_sport" onchange="applyFilters()"><option value="">Toate sporturile</option></select></div>
      <div class="form-group"><label>Nivel competitie</label>
        <select id="q_level" onchange="applyFilters()"><option value="">Toate nivelurile</option><option>Local / Judetean</option><option>Regional / Zonal</option><option>National</option><option>International</option><option>Campionat European</option><option>Campionat Mondial</option><option>Jocuri Olimpice</option></select>
      </div>
      <div class="form-group"><label>Categoria varsta</label>
        <select id="q_age" onchange="applyFilters()"><option value="">Toate categoriile</option><option>Copii</option><option>Juniori III</option><option>Juniori II</option><option>Juniori I</option><option>Cadeti</option><option>Tineret</option><option>Seniori</option><option>Veterani</option></select>
      </div>
      <div class="form-group"><label>Lot national</label>
        <select id="q_lot" onchange="applyFilters()"><option value="">Toti</option><option value="lot">Doar la lot</option></select>
      </div>
      <button class="btn btn-outline btn-sm" onclick="resetFilters()">X Reseteaza</button>
    </div>

    <div class="table-wrap">
      <div class="table-header">
        <h3>Centralizator Performante</h3>
        <div class="table-actions">
          <button class="btn btn-outline btn-sm" onclick="exportCSV()">Export CSV</button>
          <button class="btn btn-outline btn-sm" onclick="printTable()">Printare</button>
        </div>
      </div>
      <div class="scroll-x">
        <table id="mainTable">
          <thead><tr>
            <th onclick="sortTable('id')">#</th>
            <th onclick="sortTable('date')">Data <span class="si">v</span></th>
            <th onclick="sortTable('comp_name')">Competitie <span class="si">v</span></th>
            <th onclick="sortTable('comp_level')">Nivel <span class="si">v</span></th>
            <th onclick="sortTable('structures')">Structuri <span class="si">v</span></th>
            <th onclick="sortTable('sport')">Ramura Sport <span class="si">v</span></th>
            <th onclick="sortTable('coach')">Antrenor <span class="si">v</span></th>
            <th onclick="sortTable('athlete')">Sportiv <span class="si">v</span></th>
            <th onclick="sortTable('age_cat')">Cat. Varsta <span class="si">v</span></th>
            <th>Cat. Greutate</th>
            <th onclick="sortTable('reg_year')">An Legit. <span class="si">v</span></th>
            <th onclick="sortTable('national_team')">Lot National <span class="si">v</span></th>
            <th onclick="sortTable('event')">Proba <span class="si">v</span></th>
            <th>Stil</th>
            <th onclick="sortTable('perf_value')">Performanta <span class="si">v</span></th>
            <th>Punctaj/Scor</th>
            <th onclick="sortTable('place')">Loc/Medalie <span class="si">v</span></th>
            <th>Personal Best</th>
            <th>Loc Ult. Comp.</th>
            <th>Ultimele 3 Rezultate</th>
            <th>Actiuni</th>
          </tr></thead>
          <tbody id="tableBody"></tbody>
        </table>
      </div>
      <div class="pagination" id="paginationBox"></div>
    </div>
  </div>
  <!-- REPORT PANEL -->
  <div class="panel" id="panel-report">
    <div class="form-card" style="margin-bottom:18px">
      <h2>Selectie Sportiv &amp; Proba <span class="section-badge">PARAMETRI RAPORT</span></h2>
      <div style="display:flex;gap:14px;flex-wrap:wrap;align-items:flex-end">
        <div class="form-group" style="flex:2;min-width:200px">
          <label>Sportiv</label>
          <select id="rp_athlete" onchange="buildReport()">
            <option value="">-- Selectati sportivul --</option>
          </select>
        </div>
        <div class="form-group" style="flex:2;min-width:180px">
          <label>Proba / Disciplina</label>
          <select id="rp_event" onchange="buildReport()">
            <option value="">-- Toate probele --</option>
          </select>
        </div>
        <button class="btn btn-primary" onclick="buildReport()" style="align-self:flex-end">Genereaza Raport</button>
        <button class="btn btn-outline" onclick="printReport()" style="align-self:flex-end">Printeaza</button>
      </div>
    </div>

    <div id="reportOutput" style="display:none">

      <!-- RAPORT SCRIS -->
      <div class="form-card" id="reportCard">
        <div id="reportHeader" style="display:flex;align-items:center;gap:20px;margin-bottom:24px;padding-bottom:18px;border-bottom:3px solid var(--blue)">
          <svg width="52" height="62" viewBox="0 0 120 142" xmlns="http://www.w3.org/2000/svg">
            <defs><clipPath id="sc2"><path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z"/></clipPath></defs>
            <path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z" fill="#1A3A8F"/>
            <path d="M60 4 L113 4 L113 91 Q113 127 60 140 Q7 127 7 91 L7 4 Z" fill="none" stroke="#fff" stroke-width="3"/>
            <path d="M60 10 L107 10 L107 90 Q107 122 60 134 Q13 122 13 90 L13 10 Z" fill="none" stroke="#fff" stroke-width="1.5"/>
            <rect x="13" y="10" width="94" height="40" fill="#1A3A8F" clip-path="url(#sc2)"/>
            <rect x="7" y="48" width="106" height="3.5" fill="#fff"/>
            <rect x="7" y="51" width="106" height="90" fill="#1A3A8F" clip-path="url(#sc2)"/>
            <rect x="14" y="51" width="9" height="90" fill="#fff" clip-path="url(#sc2)"/>
            <rect x="29" y="51" width="7" height="90" fill="#fff" clip-path="url(#sc2)"/>
            <rect x="44" y="51" width="19" height="90" fill="#fff" clip-path="url(#sc2)"/>
            <rect x="71" y="51" width="7" height="90" fill="#fff" clip-path="url(#sc2)"/>
            <rect x="86" y="51" width="9" height="90" fill="#fff" clip-path="url(#sc2)"/>
            <rect x="13" y="45" width="94" height="2" fill="#fff"/>
            <text x="60" y="25" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="7" font-weight="bold" fill="#fff" letter-spacing="1.8">CLUBUL SPORTIV</text>
            <text x="60" y="38" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="13.5" font-weight="900" fill="#fff">&quot;FARUL&quot;</text>
            <text x="60" y="47" text-anchor="middle" font-family="Arial Narrow,Arial,sans-serif" font-size="7.5" font-weight="bold" fill="#fff" letter-spacing="4">CONSTANTA</text>
          </svg>
          <div>
            <div style="font-family:'Barlow Condensed',sans-serif;font-size:11px;color:var(--muted);letter-spacing:.14em;text-transform:uppercase">Clubul Sportiv Farul Constanta</div>
            <div style="font-family:'Barlow Condensed',sans-serif;font-size:22px;font-weight:800;color:var(--blue);text-transform:uppercase;letter-spacing:.04em" id="rptTitle">Raport de Progres Performante</div>
            <div style="font-size:12px;color:var(--muted)" id="rptMeta"></div>
          </div>
        </div>

        <!-- INDICATORI CHEIE -->
        <div id="kpiRow" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:14px;margin-bottom:28px"></div>

        <!-- GRAFIC SVG -->
        <div style="margin-bottom:28px">
          <div style="font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Evolutia Performantelor in Timp</div>
          <div style="background:var(--offwhite);border:1px solid var(--border);border-radius:8px;padding:16px;overflow-x:auto">
            <svg id="perfChart" width="100%" viewBox="0 0 820 320" xmlns="http://www.w3.org/2000/svg" style="min-width:500px"></svg>
          </div>
          <div id="chartLegend" style="margin-top:10px;display:flex;flex-wrap:wrap;gap:10px;font-size:12px"></div>
        </div>

        <!-- TABEL REZULTATE -->
        <div style="margin-bottom:28px">
          <div style="font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.06em;margin-bottom:10px">Istoricul Complet al Rezultatelor</div>
          <div style="overflow-x:auto">
            <table id="rptTable" style="width:100%;border-collapse:collapse;font-size:13px">
              <thead><tr style="background:var(--blue);color:#fff">
                <th style="padding:9px 12px;text-align:left;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Nr.</th>
                <th style="padding:9px 12px;text-align:left;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Data</th>
                <th style="padding:9px 12px;text-align:left;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Competitie</th>
                <th style="padding:9px 12px;text-align:left;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Nivel</th>
                <th style="padding:9px 12px;text-align:left;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Proba</th>
                <th style="padding:9px 12px;text-align:right;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Performanta</th>
                <th style="padding:9px 12px;text-align:center;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Loc/Medalie</th>
                <th style="padding:9px 12px;text-align:right;font-family:Barlow Condensed,sans-serif;font-size:11px;letter-spacing:.08em">Progres %</th>
              </tr></thead>
              <tbody id="rptTableBody"></tbody>
            </table>
          </div>
        </div>

        <!-- ANALIZA TEXTUALA -->
        <div>
          <div style="font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;color:var(--blue);text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px">Analiza &amp; Concluzii</div>
          <div id="rptAnalysis" style="font-size:14px;line-height:1.75;color:#1a2540"></div>
        </div>

        <!-- FOOTER RAPORT -->
        <div style="margin-top:32px;padding-top:16px;border-top:1px solid var(--border);display:flex;justify-content:space-between;font-size:11px;color:var(--muted)">
          <span id="rptFooterLeft">CS Farul Constanta - Sectie Tehnico-Metodica</span>
          <span id="rptFooterDate"></span>
        </div>
      </div>
    </div>

    <div id="reportEmpty" style="background:var(--white);border:1px solid var(--border);border-radius:8px;padding:60px 20px;text-align:center;color:var(--muted)">
      <div style="font-size:52px;margin-bottom:16px">📊</div>
      <div style="font-family:'Barlow Condensed',sans-serif;font-size:18px;font-weight:700;text-transform:uppercase;letter-spacing:.06em;margin-bottom:8px">Selectati un sportiv pentru a genera raportul</div>
      <p style="font-size:14px">Raportul calculeaza automat rata de progres pe baza tuturor rezultatelor inregistrate.</p>
    </div>
  </div>

</main>

<div class="modal-overlay" id="detailModal">
  <div class="modal">
    <button class="modal-close" onclick="closeModal()">X</button>
    <h2 id="modalTitle">Detalii Raport</h2>
    <div id="modalBody"></div>
  </div>
</div>

<script>
const STORE_KEY = 'farul_perf_v3';
let records = [], filtered = [];
let sortCol = 'id', sortDir = 1, page = 1;
const PER_PAGE = 20;
let editId = null;

function load() { try { records = JSON.parse(localStorage.getItem(STORE_KEY)) || []; } catch(e) { records = []; } }
function save() { localStorage.setItem(STORE_KEY, JSON.stringify(records)); }
function uid() { return Date.now() + Math.random().toString(36).slice(2,6); }
function fv(id) { var el = document.getElementById(id); return el ? el.value.trim() : ''; }

function showAlert(msg, type) {
  type = type || 'success';
  var el = document.getElementById('alertBox');
  el.className = 'alert ' + type + ' show';
  el.textContent = msg;
  setTimeout(function(){ el.classList.remove('show'); }, 3500);
}

document.getElementById('yearBadge').textContent = 'An ' + new Date().getFullYear();

function switchTab(t) {
  var btns = document.querySelectorAll('.tab-btn');
  var tabs = ['add','list','report'];
  for(var i=0;i<btns.length;i++) btns[i].classList.toggle('active', tabs[i]===t);
  var panels = document.querySelectorAll('.panel');
  for(var j=0;j<panels.length;j++) panels[j].classList.remove('active');
  document.getElementById('panel-'+t).classList.add('active');
  if(t==='list') { applyFilters(); populateSportFilter(); }
  if(t==='report') { populateReportSelectors(); }
}

var ALL_FIELDS = [
  'f_comp_name','f_comp_level','f_structures','f_date','f_location',
  'f_sport','f_coach_last','f_coach_first','f_athlete_last','f_athlete_first',
  'f_age_cat','f_weight_cat','f_reg_year','f_national_team',
  'f_event','f_style','f_perf_value','f_perf_unit','f_score','f_place',
  'f_pb_value','f_pb_unit','f_pb_context',
  'f_last_place','f_last_comp','f_last_comp_date',
  'f_r1_comp','f_r1_date','f_r1_perf','f_r1_place',
  'f_r2_comp','f_r2_date','f_r2_perf','f_r2_place',
  'f_r3_comp','f_r3_date','f_r3_perf','f_r3_place','f_notes'
];

function clearForm() {
  for(var i=0;i<ALL_FIELDS.length;i++){
    var el=document.getElementById(ALL_FIELDS[i]);
    if(el) el.value='';
  }
  editId = null;
}

function saveRecord() {
  var req = ['f_comp_name','f_comp_level','f_structures','f_sport','f_coach_last','f_coach_first','f_athlete_last','f_athlete_first','f_age_cat','f_event'];
  for(var i=0;i<req.length;i++){
    if(!fv(req[i])){ showAlert('Campurile marcate cu * sunt obligatorii!','error'); document.getElementById(req[i]).focus(); return; }
  }
  var rec = {
    id: editId || uid(),
    comp_name: fv('f_comp_name'), comp_level: fv('f_comp_level'), structures: fv('f_structures'),
    date: fv('f_date'), location: fv('f_location'), sport: fv('f_sport'),
    coach_last: fv('f_coach_last'), coach_first: fv('f_coach_first'),
    athlete_last: fv('f_athlete_last'), athlete_first: fv('f_athlete_first'),
    age_cat: fv('f_age_cat'), weight_cat: fv('f_weight_cat'), reg_year: fv('f_reg_year'),
    national_team: fv('f_national_team'), event: fv('f_event'), style: fv('f_style'),
    perf_value: fv('f_perf_value'), perf_unit: fv('f_perf_unit'),
    score: fv('f_score'), place: fv('f_place'),
    pb_value: fv('f_pb_value'), pb_unit: fv('f_pb_unit'), pb_context: fv('f_pb_context'),
    last_place: fv('f_last_place'), last_comp: fv('f_last_comp'), last_comp_date: fv('f_last_comp_date'),
    r1_comp: fv('f_r1_comp'), r1_date: fv('f_r1_date'), r1_perf: fv('f_r1_perf'), r1_place: fv('f_r1_place'),
    r2_comp: fv('f_r2_comp'), r2_date: fv('f_r2_date'), r2_perf: fv('f_r2_perf'), r2_place: fv('f_r2_place'),
    r3_comp: fv('f_r3_comp'), r3_date: fv('f_r3_date'), r3_perf: fv('f_r3_perf'), r3_place: fv('f_r3_place'),
    notes: fv('f_notes'),
    created: editId ? ((records.filter(function(r){return r.id===editId;})[0]||{}).created) : new Date().toISOString()
  };
  if(editId) {
    for(var i=0;i<records.length;i++){ if(records[i].id===editId){ records[i]=rec; break; } }
    editId=null; showAlert('Raportul a fost actualizat cu succes!');
  } else {
    records.push(rec); showAlert('Raportul a fost salvat cu succes!');
  }
  save(); clearForm(); updateStats();
}

function updateStats() {
  document.getElementById('statTotal').textContent = records.length;
  var sports = {}; records.forEach(function(r){ if(r.sport) sports[r.sport]=1; });
  document.getElementById('statSports').textContent = Object.keys(sports).length;
  document.getElementById('statLot').textContent = records.filter(function(r){ return r.national_team && r.national_team!=='Nu'; }).length;
  var coaches = {}; records.forEach(function(r){ if(r.coach_last||r.coach_first) coaches[(r.coach_last+r.coach_first).toLowerCase()]=1; });
  document.getElementById('statCoaches').textContent = Object.keys(coaches).length;
  document.getElementById('statPB').textContent = records.filter(function(r){ return r.pb_value; }).length;
}

function populateSportFilter() {
  var sel = document.getElementById('q_sport'), cur = sel.value;
  var sp = []; records.forEach(function(r){ if(r.sport && sp.indexOf(r.sport)<0) sp.push(r.sport); }); sp.sort();
  sel.innerHTML = '<option value="">Toate sporturile</option>' + sp.map(function(s){ return '<option'+(s===cur?' selected':'')+'>'+s+'</option>'; }).join('');
}

function applyFilters() {
  var q = document.getElementById('q_search').value.toLowerCase();
  var sp = document.getElementById('q_sport').value;
  var lv = document.getElementById('q_level').value;
  var ag = document.getElementById('q_age').value;
  var lt = document.getElementById('q_lot').value;
  filtered = records.filter(function(r) {
    var txt = [r.comp_name,r.sport,r.coach_last,r.coach_first,r.athlete_last,r.athlete_first,r.event,r.location].join(' ').toLowerCase();
    if(q && txt.indexOf(q)<0) return false;
    if(sp && r.sport!==sp) return false;
    if(lv && r.comp_level!==lv) return false;
    if(ag && r.age_cat!==ag) return false;
    if(lt==='lot' && (!r.national_team||r.national_team==='Nu')) return false;
    return true;
  });
  filtered.sort(function(a,b){
    var va=(a[sortCol]||'').toString().toLowerCase(), vb=(b[sortCol]||'').toString().toLowerCase();
    return va<vb?-sortDir:va>vb?sortDir:0;
  });
  page=1; renderTable();
}

function sortTable(col) { if(sortCol===col) sortDir*=-1; else{sortCol=col;sortDir=1;} applyFilters(); }

function esc(s) { return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

function renderTable() {
  var tbody = document.getElementById('tableBody');
  var total = filtered.length, pages = Math.ceil(total/PER_PAGE)||1;
  page = Math.min(page, pages);
  var start = (page-1)*PER_PAGE, slice = filtered.slice(start, start+PER_PAGE);
  if(!total) {
    tbody.innerHTML = '<tr><td colspan="21"><div class="no-data"><div class="icon">X</div><p>Nu exista inregistrari care sa corespunda filtrelor selectate.</p></div></td></tr>';
    document.getElementById('paginationBox').innerHTML=''; return;
  }
  var html = '';
  for(var i=0;i<slice.length;i++) {
    var r = slice[i];
    var isLot = r.national_team && r.national_team!=='Nu';
    var perf = r.perf_value ? '<span class="perf-val">'+r.perf_value+'</span><span class="perf-unit">'+(r.perf_unit||'')+'</span>' : '-';
    var pb = r.pb_value ? '<span class="perf-val">'+r.pb_value+'</span><span class="perf-unit">'+(r.pb_unit||'')+'</span>'+(r.pb_context?'<br><span style="font-size:10px;color:var(--muted)">'+esc(r.pb_context)+'</span>':'') : '-';
    var lastP = r.last_place ? esc(r.last_place)+(r.last_comp?'<br><span style="font-size:10px;color:var(--muted)">'+esc(r.last_comp)+'</span>':'') : '-';
    var res = [];
    if(r.r1_perf) res.push('<span title="'+esc(r.r1_comp||'')+' '+esc(r.r1_date||'')+'">'+esc(r.r1_perf)+(r.r1_place?' / '+esc(r.r1_place):'')+'</span>');
    if(r.r2_perf) res.push('<span title="'+esc(r.r2_comp||'')+' '+esc(r.r2_date||'')+'">'+esc(r.r2_perf)+(r.r2_place?' / '+esc(r.r2_place):'')+'</span>');
    if(r.r3_perf) res.push('<span title="'+esc(r.r3_comp||'')+' '+esc(r.r3_date||'')+'">'+esc(r.r3_perf)+(r.r3_place?' / '+esc(r.r3_place):'')+'</span>');
    var resHtml = res.length ? '<div class="mini-results">'+res.join('')+'</div>' : '-';
    html += '<tr>';
    html += '<td style="color:var(--muted);font-size:11px">'+(start+i+1)+'</td>';
    html += '<td>'+(r.date||'-')+'</td>';
    html += '<td><strong>'+esc(r.comp_name)+'</strong>'+(r.location?'<br><span style="font-size:10px;color:var(--muted)">'+esc(r.location)+'</span>':'')+'</td>';
    html += '<td><span class="badge badge-blue">'+esc(r.comp_level)+'</span></td>';
    html += '<td style="text-align:center">'+(r.structures||'-')+'</td>';
    html += '<td><span class="badge badge-blue">'+esc(r.sport)+'</span></td>';
    html += '<td>'+esc(r.coach_last)+' '+esc(r.coach_first)+'</td>';
    html += '<td><strong>'+esc(r.athlete_last)+' '+esc(r.athlete_first)+'</strong></td>';
    html += '<td>'+esc(r.age_cat)+'</td>';
    html += '<td>'+(r.weight_cat?esc(r.weight_cat):'-')+'</td>';
    html += '<td>'+(r.reg_year||'-')+'</td>';
    html += '<td><span class="badge '+(isLot?'badge-lot':'badge-no')+'">'+(isLot?esc(r.national_team):'Nu')+'</span></td>';
    html += '<td>'+esc(r.event)+'</td>';
    html += '<td>'+(r.style?esc(r.style):'-')+'</td>';
    html += '<td>'+perf+'</td>';
    html += '<td>'+(r.score?esc(r.score):'-')+'</td>';
    html += '<td>'+(r.place?esc(r.place):'-')+'</td>';
    html += '<td>'+pb+'</td>';
    html += '<td>'+lastP+'</td>';
    html += '<td>'+resHtml+'</td>';
    html += '<td style="white-space:nowrap"><button class="btn btn-outline btn-sm" onclick="viewRecord(''+r.id+'')" title="Detalii">&#128065;</button> <button class="btn btn-outline btn-sm" onclick="editRecord(''+r.id+'')" title="Editare">&#9998;</button> <button class="btn btn-danger" onclick="deleteRecord(''+r.id+'')" title="Stergere">&#128465;</button></td>';
    html += '</tr>';
  }
  tbody.innerHTML = html;

  var pagHtml = '<span class="page-info">Afisare '+(start+1)+'-'+Math.min(start+PER_PAGE,total)+' din '+total+' inregistrari</span>';
  if(pages>1){
    if(page>1) pagHtml+='<button class="page-btn" onclick="goPage('+(page-1)+')">&lsaquo;</button>';
    for(var p2=1;p2<=pages;p2++){
      if(pages<=7||Math.abs(p2-page)<=2||p2===1||p2===pages) pagHtml+='<button class="page-btn'+(p2===page?' active':'')+'" onclick="goPage('+p2+')">'+p2+'</button>';
      else if(Math.abs(p2-page)===3) pagHtml+='<span style="padding:0 4px;color:var(--muted)">...</span>';
    }
    if(page<pages) pagHtml+='<button class="page-btn" onclick="goPage('+(page+1)+')">&rsaquo;</button>';
  }
  document.getElementById('paginationBox').innerHTML = pagHtml;
}

function goPage(p2){ page=p2; renderTable(); window.scrollTo(0,0); }

function deleteRecord(id) {
  if(!confirm('Stergeti definitiv aceasta inregistrare?')) return;
  records = records.filter(function(r){ return r.id!==id; });
  save(); updateStats(); applyFilters();
}

function editRecord(id) {
  var r = null;
  for(var i=0;i<records.length;i++) if(records[i].id===id){ r=records[i]; break; }
  if(!r) return;
  editId = id;
  var map = {
    f_comp_name:r.comp_name, f_comp_level:r.comp_level, f_structures:r.structures,
    f_date:r.date, f_location:r.location, f_sport:r.sport,
    f_coach_last:r.coach_last, f_coach_first:r.coach_first,
    f_athlete_last:r.athlete_last, f_athlete_first:r.athlete_first,
    f_age_cat:r.age_cat, f_weight_cat:r.weight_cat, f_reg_year:r.reg_year,
    f_national_team:r.national_team, f_event:r.event, f_style:r.style,
    f_perf_value:r.perf_value, f_perf_unit:r.perf_unit, f_score:r.score, f_place:r.place,
    f_pb_value:r.pb_value, f_pb_unit:r.pb_unit, f_pb_context:r.pb_context,
    f_last_place:r.last_place, f_last_comp:r.last_comp, f_last_comp_date:r.last_comp_date,
    f_r1_comp:r.r1_comp, f_r1_date:r.r1_date, f_r1_perf:r.r1_perf, f_r1_place:r.r1_place,
    f_r2_comp:r.r2_comp, f_r2_date:r.r2_date, f_r2_perf:r.r2_perf, f_r2_place:r.r2_place,
    f_r3_comp:r.r3_comp, f_r3_date:r.r3_date, f_r3_perf:r.r3_perf, f_r3_place:r.r3_place,
    f_notes:r.notes
  };
  for(var k in map){ var el=document.getElementById(k); if(el) el.value=map[k]||''; }
  switchTab('add'); window.scrollTo(0,0);
  showAlert('Editati raportul - modificati datele si salvati.');
}

function viewRecord(id) {
  var r = null;
  for(var i=0;i<records.length;i++) if(records[i].id===id){ r=records[i]; break; }
  if(!r) return;
  document.getElementById('modalTitle').textContent = r.athlete_last+' '+r.athlete_first+' - '+r.comp_name;
  function row(lbl,val){ return val?'<div class="detail-item"><label>'+lbl+'</label><span>'+esc(val)+'</span></div>':''; }
  var r3 = '';
  if(r.r1_perf) r3+='<div class="detail-item"><label>Rezultat 1 (cel mai recent)</label><span>'+esc(r.r1_perf)+(r.r1_place?' - '+r.r1_place:'')+(r.r1_comp?' | '+r.r1_comp:'')+(r.r1_date?' ('+r.r1_date+')':'')+'</span></div>';
  if(r.r2_perf) r3+='<div class="detail-item"><label>Rezultat 2</label><span>'+esc(r.r2_perf)+(r.r2_place?' - '+r.r2_place:'')+(r.r2_comp?' | '+r.r2_comp:'')+(r.r2_date?' ('+r.r2_date+')':'')+'</span></div>';
  if(r.r3_perf) r3+='<div class="detail-item"><label>Rezultat 3</label><span>'+esc(r.r3_perf)+(r.r3_place?' - '+r.r3_place:'')+(r.r3_comp?' | '+r.r3_comp:'')+(r.r3_date?' ('+r.r3_date+')':'')+'</span></div>';
  document.getElementById('modalBody').innerHTML = '<div class="detail-grid">'
    +row('Competitie',r.comp_name)+row('Nivel competitie',r.comp_level)
    +row('Nr. structuri participante',r.structures)+row('Data',r.date)
    +row('Locul desfasurarii',r.location)+row('Ramura de sport',r.sport)
    +row('Antrenor',r.coach_last+' '+r.coach_first)+row('Sportiv',r.athlete_last+' '+r.athlete_first)
    +row('Categoria de varsta',r.age_cat)+row('Categoria de greutate',r.weight_cat)
    +row('Anul legitimarii',r.reg_year)+row('Lot national',r.national_team)
    +row('Proba',r.event)+row('Stilul',r.style)
    +row('Performanta',r.perf_value?(r.perf_value+' '+(r.perf_unit||'')):'')
    +row('Punctaj/Scor',r.score)+row('Loc / Medalie',r.place)
    +'<div class="detail-section-title">Istoric &amp; Record Personal</div>'
    +row('Personal Best',r.pb_value?(r.pb_value+' '+(r.pb_unit||'')+(r.pb_context?' - '+r.pb_context:'')):'')
    +row('Loc la ultima competitie',r.last_place?(r.last_place+(r.last_comp?' - '+r.last_comp:'')+(r.last_comp_date?' ('+r.last_comp_date+')':'')):'')
    +r3
    +'<div class="detail-section-title">Note</div>'
    +row('Observatii',r.notes)
    +row('Inregistrat la',r.created?new Date(r.created).toLocaleString('ro-RO'):'')
    +'</div>';
  document.getElementById('detailModal').classList.add('open');
}

function closeModal(){ document.getElementById('detailModal').classList.remove('open'); }
document.getElementById('detailModal').addEventListener('click',function(e){ if(e.target===e.currentTarget) closeModal(); });

function exportCSV(){
  var cols=['Competitie','Nivel','Structuri','Data','Locatie','Sport','Antrenor','Sportiv','Cat.Varsta','Cat.Greutate','An Legitimare','Lot National','Proba','Stil','Performanta','Unitate','Punctaj','Loc/Medalie','Personal Best','Unitate PB','Context PB','Loc Ult.Comp','Ult.Comp','Data Ult.Comp','Rez.1 Comp','Rez.1 Data','Rez.1 Perf','Rez.1 Loc','Rez.2 Comp','Rez.2 Data','Rez.2 Perf','Rez.2 Loc','Rez.3 Comp','Rez.3 Data','Rez.3 Perf','Rez.3 Loc','Note'];
  var rows=filtered.map(function(r){
    return [r.comp_name,r.comp_level,r.structures,r.date,r.location,r.sport,r.coach_last+' '+r.coach_first,r.athlete_last+' '+r.athlete_first,r.age_cat,r.weight_cat,r.reg_year,r.national_team,r.event,r.style,r.perf_value,r.perf_unit,r.score,r.place,r.pb_value,r.pb_unit,r.pb_context,r.last_place,r.last_comp,r.last_comp_date,r.r1_comp,r.r1_date,r.r1_perf,r.r1_place,r.r2_comp,r.r2_date,r.r2_perf,r.r2_place,r.r3_comp,r.r3_date,r.r3_perf,r.r3_place,r.notes].map(function(v){ return '"'+(v||'').toString().replace(/"/g,'""')+'"'; });
  });
  var csv=[cols.map(function(c){ return '"'+c+'"'; }).join(',')].concat(rows.map(function(r){ return r.join(','); })).join('\n');
  var blob=new Blob(['\uFEFF'+csv],{type:'text/csv;charset=utf-8'});
  var a=document.createElement('a'); a.href=URL.createObjectURL(blob);
  a.download='farul_performante_'+new Date().toISOString().slice(0,10)+'.csv'; a.click();
}

function printTable(){ window.print(); }

function resetFilters(){
  var ids=['q_search','q_sport','q_level','q_age','q_lot'];
  for(var i=0;i<ids.length;i++){ var el=document.getElementById(ids[i]); if(el) el.value=''; }
  applyFilters();
}


// ── RAPORT PROGRES ─────────────────────────────────────────────────────────────

function populateReportSelectors() {
  var sel = document.getElementById('rp_athlete');
  var cur = sel.value;
  var athletes = {};
  records.forEach(function(r){
    var key = r.athlete_last + ' ' + r.athlete_first;
    if(key.trim()) athletes[key] = 1;
  });
  var atList = Object.keys(athletes).sort();
  sel.innerHTML = '<option value="">-- Selectati sportivul --</option>' + atList.map(function(a){
    return '<option'+(a===cur?' selected':'')+'>'+a+'</option>';
  }).join('');
  if(cur) buildReport();
}

function getAthleteRecords(athlete, event) {
  // Colecteaza toate punctele de date disponibile
  var pts = [];
  records.forEach(function(r) {
    var name = r.athlete_last + ' ' + r.athlete_first;
    if(name !== athlete) return;
    if(event && r.event && r.event !== event) return;

    // Performanta curenta
    if(r.date && r.perf_value && !isNaN(parseFloat(r.perf_value))) {
      pts.push({ date: r.date, val: parseFloat(r.perf_value), unit: r.perf_unit||'', comp: r.comp_name||'', event: r.event||'', place: r.place||'', level: r.comp_level||'', source: 'comp' });
    }
    // Ultimele 3 rezultate
    var rezArr = [
      {d:r.r1_date, v:r.r1_perf, c:r.r1_comp, p:r.r1_place},
      {d:r.r2_date, v:r.r2_perf, c:r.r2_comp, p:r.r2_place},
      {d:r.r3_date, v:r.r3_perf, c:r.r3_comp, p:r.r3_place}
    ];
    rezArr.forEach(function(x){
      if(x.d && x.v) {
        var num = parseFloat(x.v);
        if(!isNaN(num)) {
          pts.push({ date: x.d, val: num, unit: r.perf_unit||'', comp: x.c||'', event: r.event||'', place: x.p||'', level: '', source: 'hist' });
        }
      }
    });
    // Personal Best
    if(r.pb_value && !isNaN(parseFloat(r.pb_value))) {
      var pbDate = r.last_comp_date || r.date || '';
      pts.push({ date: pbDate||'PB', val: parseFloat(r.pb_value), unit: r.pb_unit||'', comp: 'Personal Best'+(r.pb_context?' - '+r.pb_context:''), event: r.event||'', place: '', level: 'PB', source: 'pb', isPB: true });
    }
  });
  // Sorteaza dupa data
  pts.sort(function(a,b){ return a.date < b.date ? -1 : a.date > b.date ? 1 : 0; });
  // Elimina duplicate (aceeasi data + valoare)
  var seen = {}, unique = [];
  pts.forEach(function(p){
    var k = p.date + '_' + p.val;
    if(!seen[k]){ seen[k]=1; unique.push(p); }
  });
  return unique;
}

function calcProgress(pts) {
  if(pts.length < 2) return null;
  var valid = pts.filter(function(p){ return !p.isPB; });
  if(valid.length < 2) return null;
  var first = valid[0].val, last = valid[valid.length-1].val;
  // Unele sporturi sunt mai bune cu valori MAI MICI (timpi: s, min)
  // altele cu valori MAI MARI (distante: m, cm, kg, pct)
  return { first: first, last: last, diff: last - first, pct: ((last - first) / Math.abs(first)) * 100 };
}

function isTimeUnit(unit) {
  return unit === 's' || unit === 'min' || unit === 'min:s';
}

function buildReport() {
  var athlete = document.getElementById('rp_athlete').value;
  if(!athlete) { document.getElementById('reportOutput').style.display='none'; document.getElementById('reportEmpty').style.display='block'; return; }

  var event = document.getElementById('rp_event').value;

  // Populeaza probele
  var evSel = document.getElementById('rp_event');
  var curEv = evSel.value;
  var evMap = {};
  records.forEach(function(r){ var n=r.athlete_last+' '+r.athlete_first; if(n===athlete&&r.event) evMap[r.event]=1; });
  var evList = Object.keys(evMap).sort();
  evSel.innerHTML = '<option value="">-- Toate probele --</option>' + evList.map(function(e){ return '<option'+(e===curEv?' selected':'')+'>'+e+'</option>'; }).join('');
  if(curEv) evSel.value = curEv;

  // Date sportiv
  var sportivRec = records.filter(function(r){ return r.athlete_last+' '+r.athlete_first === athlete; });
  var unit = sportivRec.length ? (sportivRec[0].perf_unit||'') : '';
  var sport = sportivRec.length ? sportivRec[0].sport : '';
  var coach = sportivRec.length ? sportivRec[0].coach_last+' '+sportivRec[0].coach_first : '';
  var ageCat = sportivRec.length ? sportivRec[0].age_cat : '';
  var lotNat = sportivRec.length ? sportivRec[0].national_team : '';
  var regYear = sportivRec.length ? sportivRec[0].reg_year : '';

  var pts = getAthleteRecords(athlete, event || '');
  var prog = calcProgress(pts);
  var isTime = isTimeUnit(unit);

  document.getElementById('reportOutput').style.display = 'block';
  document.getElementById('reportEmpty').style.display = 'none';

  // Titlu
  document.getElementById('rptTitle').textContent = 'Raport de Progres - ' + athlete;
  document.getElementById('rptMeta').textContent = (sport||'') + (ageCat?' | '+ageCat:'') + (event?' | Proba: '+event:'') + ' | Generat: ' + new Date().toLocaleDateString('ro-RO');
  document.getElementById('rptFooterDate').textContent = 'Data generarii: ' + new Date().toLocaleString('ro-RO');

  // KPI cards
  var pb = null;
  pts.forEach(function(p){ if(p.isPB) pb = p; });
  var validPts = pts.filter(function(p){ return !p.isPB && !isNaN(p.val); });
  var medals = sportivRec.filter(function(r){ return r.place && (r.place.indexOf('Aur')>=0||r.place.indexOf('Argint')>=0||r.place.indexOf('Bronz')>=0); }).length;

  var kpis = [];
  kpis.push({ label: 'Nr. Rezultate Inregistrate', val: validPts.length, icon: '📋', color: '#1A3A8F' });
  if(prog) {
    var sign = isTime ? (prog.diff <= 0 ? '+' : '') : (prog.diff >= 0 ? '+' : '');
    var progVal = (isTime ? -prog.pct : prog.pct);
    kpis.push({ label: 'Rata de Progres', val: (progVal >= 0 ? '+' : '') + progVal.toFixed(2) + '%', icon: progVal >= 0 ? '📈' : '📉', color: progVal >= 0 ? '#1A7A40' : '#B91C1C' });
    kpis.push({ label: 'Prima Performanta', val: prog.first + ' ' + unit, icon: '🏁', color: '#5A6A8A' });
    kpis.push({ label: 'Ultima Performanta', val: prog.last + ' ' + unit, icon: '🏁', color: '#1A3A8F' });
  }
  if(pb) kpis.push({ label: 'Personal Best', val: pb.val + ' ' + pb.unit, icon: '🏅', color: '#B8860B' });
  kpis.push({ label: 'Medalii/Podium', val: medals, icon: '🥇', color: '#C9A83C' });
  if(lotNat && lotNat !== 'Nu') kpis.push({ label: 'Lot National', val: lotNat, icon: '🇷🇴', color: '#1A3A8F' });

  var kpiHtml = kpis.map(function(k){
    return '<div style="background:var(--offwhite);border:1px solid var(--border);border-radius:8px;padding:14px 16px;text-align:center;border-top:3px solid '+k.color+'">'
      + '<div style="font-size:24px;margin-bottom:4px">'+k.icon+'</div>'
      + '<div style="font-family:Barlow Condensed,sans-serif;font-size:20px;font-weight:800;color:'+k.color+'">'+k.val+'</div>'
      + '<div style="font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:.08em;margin-top:3px">'+k.label+'</div>'
      + '</div>';
  }).join('');
  document.getElementById('kpiRow').innerHTML = kpiHtml;

  // Grafic SVG
  drawChart(validPts.concat(pb?[pb]:[]), unit, isTime);

  // Tabel rezultate cu progres
  var tbodyHtml = '';
  var prevVal = null;
  validPts.forEach(function(p, i) {
    var progPct = '';
    var progColor = '';
    if(prevVal !== null && !isNaN(p.val)) {
      var delta = ((p.val - prevVal) / Math.abs(prevVal)) * 100;
      var realProg = isTime ? -delta : delta;
      progPct = (realProg >= 0 ? '+' : '') + realProg.toFixed(2) + '%';
      progColor = realProg > 0 ? '#1A7A40' : realProg < 0 ? '#B91C1C' : '#5A6A8A';
    }
    prevVal = p.val;
    var rowBg = i % 2 === 0 ? '#fff' : 'var(--ice)';
    tbodyHtml += '<tr style="border-bottom:1px solid var(--border);background:'+rowBg+'">'
      + '<td style="padding:8px 12px;color:var(--muted);font-size:11px">'+(i+1)+'</td>'
      + '<td style="padding:8px 12px">'+(p.date||'-')+'</td>'
      + '<td style="padding:8px 12px"><strong>'+esc(p.comp)+'</strong></td>'
      + '<td style="padding:8px 12px"><span style="background:rgba(26,58,143,.10);color:#1A3A8F;font-size:10px;padding:2px 7px;border-radius:50px;font-weight:600">'+esc(p.level)+'</span></td>'
      + '<td style="padding:8px 12px">'+esc(p.event||event||'')+'</td>'
      + '<td style="padding:8px 12px;text-align:right"><strong style="font-family:Barlow Condensed,sans-serif;font-size:16px;color:#1A3A8F">'+p.val+'</strong> <span style="font-size:11px;color:var(--muted)">'+unit+'</span></td>'
      + '<td style="padding:8px 12px;text-align:center">'+(p.place||'-')+'</td>'
      + '<td style="padding:8px 12px;text-align:right;font-weight:700;color:'+progColor+'">'+progPct+'</td>'
      + '</tr>';
  });
  document.getElementById('rptTableBody').innerHTML = tbodyHtml || '<tr><td colspan="8" style="text-align:center;padding:20px;color:var(--muted)">Nu exista date cu valori numerice pentru a calcula progresul.</td></tr>';

  // Analiza textuala
  buildAnalysis(athlete, sport, coach, ageCat, lotNat, regYear, validPts, prog, pb, isTime, unit, event, medals);
}

function drawChart(pts, unit, isTime) {
  var svg = document.getElementById('perfChart');
  var chartLegend = document.getElementById('chartLegend');
  svg.innerHTML = '';
  chartLegend.innerHTML = '';

  var W = 820, H = 320;
  var padL = 68, padR = 30, padT = 28, padB = 56;
  var cW = W - padL - padR, cH = H - padT - padB;

  var mainPts = pts.filter(function(p){ return !p.isPB; });
  var pbPt = pts.filter(function(p){ return p.isPB; })[0];

  if(mainPts.length < 1) {
    svg.innerHTML = '<text x="410" y="160" text-anchor="middle" font-family="Inter,sans-serif" font-size="14" fill="#5A6A8A">Insuficiente date numerice pentru grafic.</text>';
    return;
  }

  var vals = mainPts.map(function(p){ return p.val; });
  var minV = Math.min.apply(null, vals), maxV = Math.max.apply(null, vals);
  if(pbPt) { minV = Math.min(minV, pbPt.val); maxV = Math.max(maxV, pbPt.val); }
  var range = maxV - minV || 1;
  var pad5 = range * 0.12;
  minV -= pad5; maxV += pad5;

  function xPos(i, total) { return padL + (total > 1 ? i / (total-1) * cW : cW/2); }
  function yPos(v) { return padT + cH - ((v - minV) / (maxV - minV)) * cH; }

  // Grila
  var ySteps = 5;
  for(var s=0; s<=ySteps; s++) {
    var yV = minV + (maxV - minV) * s / ySteps;
    var yP = yPos(yV);
    svg.innerHTML += '<line x1="'+padL+'" y1="'+yP+'" x2="'+(padL+cW)+'" y2="'+yP+'" stroke="#C8D4EC" stroke-width="1" stroke-dasharray="4,3"/>';
    svg.innerHTML += '<text x="'+(padL-6)+'" y="'+(yP+4)+'" text-anchor="end" font-family="Inter,sans-serif" font-size="11" fill="#5A6A8A">'+yV.toFixed(2)+'</text>';
  }

  // Axa X etichete
  mainPts.forEach(function(p, i) {
    var xP = xPos(i, mainPts.length);
    var lbl = (p.date && p.date !== 'PB') ? p.date.slice(0,10) : (p.comp||'').slice(0,12);
    svg.innerHTML += '<text x="'+xP+'" y="'+(H-padB+16)+'" text-anchor="middle" font-family="Inter,sans-serif" font-size="9" fill="#5A6A8A" transform="rotate(-35,'+xP+','+(H-padB+16)+')">'+lbl+'</text>';
    svg.innerHTML += '<line x1="'+xP+'" y1="'+padT+'" x2="'+xP+'" y2="'+(padT+cH)+'" stroke="#EBF0FA" stroke-width="1"/>';
  });

  // Zona umbrire sub linie
  if(mainPts.length > 1) {
    var areaPath = 'M'+padL+','+(padT+cH);
    mainPts.forEach(function(p, i){ areaPath += ' L'+xPos(i,mainPts.length)+','+yPos(p.val); });
    areaPath += ' L'+xPos(mainPts.length-1,mainPts.length)+','+(padT+cH)+' Z';
    svg.innerHTML += '<path d="'+areaPath+'" fill="rgba(26,58,143,0.08)"/>';
    // Linie principala
    var linePath = 'M';
    mainPts.forEach(function(p, i){ linePath += (i?'L':'')+xPos(i,mainPts.length)+','+yPos(p.val)+' '; });
    svg.innerHTML += '<path d="'+linePath+'" fill="none" stroke="#1A3A8F" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/>';
  }

  // Puncte
  mainPts.forEach(function(p, i) {
    var xP = xPos(i, mainPts.length), yP = yPos(p.val);
    svg.innerHTML += '<circle cx="'+xP+'" cy="'+yP+'" r="5" fill="#1A3A8F" stroke="#fff" stroke-width="2"/>';
    svg.innerHTML += '<title>'+esc(p.comp||'')+': '+p.val+' '+unit+'</title>';
    // Eticheta valoare
    var lblY = yP - 10;
    svg.innerHTML += '<text x="'+xP+'" y="'+lblY+'" text-anchor="middle" font-family="Barlow Condensed,sans-serif" font-size="12" font-weight="700" fill="#1A3A8F">'+p.val+'</text>';
  });

  // PB linie orizontala
  if(pbPt) {
    var pbY = yPos(pbPt.val);
    svg.innerHTML += '<line x1="'+padL+'" y1="'+pbY+'" x2="'+(padL+cW)+'" y2="'+pbY+'" stroke="#B8860B" stroke-width="1.5" stroke-dasharray="6,4"/>';
    svg.innerHTML += '<text x="'+(padL+cW-4)+'" y="'+(pbY-4)+'" text-anchor="end" font-family="Barlow Condensed,sans-serif" font-size="11" font-weight="700" fill="#B8860B">PB: '+pbPt.val+' '+unit+'</text>';
  }

  // Axe
  svg.innerHTML += '<line x1="'+padL+'" y1="'+padT+'" x2="'+padL+'" y2="'+(padT+cH)+'" stroke="#1A3A8F" stroke-width="1.5"/>';
  svg.innerHTML += '<line x1="'+padL+'" y1="'+(padT+cH)+'" x2="'+(padL+cW)+'" y2="'+(padT+cH)+'" stroke="#1A3A8F" stroke-width="1.5"/>';
  // Label axa Y
  svg.innerHTML += '<text x="14" y="'+(padT+cH/2)+'" text-anchor="middle" font-family="Inter,sans-serif" font-size="11" fill="#5A6A8A" transform="rotate(-90,14,'+(padT+cH/2)+')">Valoare ('+unit+')</text>';

  // Legenda
  chartLegend.innerHTML = '<span style="display:inline-flex;align-items:center;gap:6px"><span style="display:inline-block;width:24px;height:3px;background:#1A3A8F;border-radius:2px"></span>Evolutie performante</span>'
    + (pbPt ? '<span style="display:inline-flex;align-items:center;gap:6px"><span style="display:inline-block;width:24px;height:2px;background:#B8860B;border:none;border-top:2px dashed #B8860B"></span>Personal Best ('+pbPt.val+' '+unit+')</span>' : '');
}

function buildAnalysis(athlete, sport, coach, ageCat, lotNat, regYear, pts, prog, pb, isTime, unit, event, medals) {
  var el = document.getElementById('rptAnalysis');
  if(!pts.length) { el.innerHTML = '<p style="color:var(--muted)">Insuficiente date pentru a genera o analiza textuala.</p>'; return; }

  var html = '';

  // Paragraf 1: Prezentare sportiv
  html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Date generale.</strong> ';
  html += 'Sportivul <strong>'+athlete+'</strong>';
  if(sport) html += ', activ in ramura de sport <strong>'+sport+'</strong>';
  if(ageCat) html += ', categoria <strong>'+ageCat+'</strong>';
  if(coach) html += ', antrenat de <strong>'+coach+'</strong>';
  if(regYear) html += ' (legitimat din '+regYear+')';
  html += '. ';
  if(lotNat && lotNat !== 'Nu') html += 'Sportivul face parte din <strong>'+lotNat+'</strong>. ';
  html += 'In baza de date sunt inregistrate <strong>'+pts.length+' rezultate numerice</strong>'+(event?' la proba <strong>'+event+'</strong>':'')+'.</p>';

  // Paragraf 2: Analiza progres
  if(prog) {
    var realPct = isTime ? -prog.pct : prog.pct;
    var trend = realPct > 0 ? 'pozitiv' : realPct < 0 ? 'negativ' : 'constant';
    var trendAdj = realPct > 5 ? 'semnificativ pozitiv' : realPct > 0 ? 'usor pozitiv' : realPct < -5 ? 'negativ semnificativ' : realPct < 0 ? 'usor negativ' : 'constant';

    html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Analiza progresului.</strong> ';
    html += 'De la prima performanta inregistrata (<strong>'+prog.first+' '+unit+'</strong>) pana la ultima (<strong>'+prog.last+' '+unit+'</strong>), ';
    html += 'sportivul inregistreaza un trend <strong style="color:'+(realPct>=0?'#1A7A40':'#B91C1C')+'">'+trendAdj+'</strong>, ';
    html += 'cu o rata de progres de <strong style="color:'+(realPct>=0?'#1A7A40':'#B91C1C')+'">'+(realPct>=0?'+':'')+realPct.toFixed(2)+'%</strong>. ';

    if(isTime) {
      if(realPct > 0) html += 'Scaderea timpului indica o imbunatatire clara a vitezei si eficientei tehnice. ';
      else if(realPct < 0) html += 'Cresterea timpului poate reflecta solicitari de concurs la nivel superior sau o perioada de adaptare la noi cerinte tehnice. ';
    } else {
      if(realPct > 0) html += 'Cresterea valorii performantei confirma evolutia pozitiva a capacitatilor fizice si tehnice. ';
      else if(realPct < 0) html += 'Scaderea valorii necesita o analiza aprofundata a factorilor tehnici, fizici si de recuperare. ';
    }
    html += '</p>';

    // Medie si variatie
    var sum = 0; pts.forEach(function(p){ sum+=p.val; });
    var avg = sum/pts.length;
    var variance = 0; pts.forEach(function(p){ variance += Math.pow(p.val-avg,2); });
    variance = Math.sqrt(variance/pts.length);
    html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Consistenta performantelor.</strong> ';
    html += 'Media performantelor este de <strong>'+avg.toFixed(3)+' '+unit+'</strong>, ';
    html += 'cu o deviatie standard de <strong>'+variance.toFixed(3)+'</strong>. ';
    if(variance/avg < 0.02) html += 'Aceasta indica un nivel ridicat de <strong>consistenta si stabilitate</strong> a performantelor. ';
    else if(variance/avg < 0.05) html += 'Performantele prezinta o <strong>variabilitate moderata</strong>, normala in contextul competitional. ';
    else html += 'Variabilitatea mai ridicata poate sugera influenta factorilor externi (oboseala, conditii de concurs, nivel competitional diferit). ';
  }

  // Personal Best
  if(pb) {
    html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Record personal.</strong> ';
    html += 'Cel mai bun rezultat al sportivului este de <strong>'+pb.val+' '+pb.unit+'</strong>';
    if(pb.comp && pb.comp !== 'Personal Best') html += ', realizat la '+pb.comp;
    html += '. ';
    if(prog) {
      var gapToPB = Math.abs(pb.val - prog.last);
      var gapPct = (gapToPB / Math.abs(pb.val)) * 100;
      if(gapToPB > 0.001) html += 'Diferenta fata de ultima performanta inregistrata este de <strong>'+gapToPB.toFixed(3)+' '+unit+'</strong> ('+gapPct.toFixed(1)+'%), ';
      html += 'reprezentand potentialul de imbunatatire urmarit. ';
    }
    html += '</p>';
  }

  // Rezultate notabile
  if(medals > 0) {
    html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Rezultate notabile.</strong> ';
    html += 'Sportivul a obtinut <strong>'+medals+' rezultate pe podium</strong> (medalie) in competitiile inregistrate. ';
    if(lotNat && lotNat !== 'Nu') html += 'Calificarea in cadrul <strong>'+lotNat+'</strong> confirma valoarea la nivel national. ';
    html += '</p>';
  }

  // Recomandari
  html += '<p style="margin-bottom:14px"><strong style="color:var(--blue)">Recomandari.</strong> ';
  if(prog) {
    var realPct2 = isTime ? -prog.pct : prog.pct;
    if(realPct2 > 5) html += 'Trendul pozitiv semnificativ recomanda <strong>mentinerea planului de antrenament</strong> curent si cresterea progresiva a volumului de concurs la nivel superior. ';
    else if(realPct2 > 0) html += 'Progresul pozitiv, desi moderat, indica ca planul de pregatire este pe directia corecta. Se recomanda <strong>intensificarea lucrului tehnic specific</strong> si participarea la competitii de nivel mai ridicat. ';
    else if(realPct2 < -5) html += 'Regresul semnificativ necesita o <strong>revizuire urgenta a planului de antrenament</strong>, evaluare medicala si analiza factorilor psiho-pedagogici. ';
    else html += 'Stagnarea sau regresul minor poate fi temporar. Se recomanda o <strong>evaluare detaliata a sarcinii de antrenament</strong> si ajustarea perioadelor de recuperare. ';
  } else {
    html += 'Pentru o analiza completa a progresului, se recomanda <strong>inregistrarea mai multor rezultate numerice</strong> la probe definite. ';
  }
  html += '</p>';

  // Concluzie
  html += '<p style="background:rgba(26,58,143,0.06);border-left:4px solid var(--blue);padding:12px 16px;border-radius:0 6px 6px 0;margin-top:8px"><strong>Concluzie:</strong> ';
  if(prog) {
    var rp = isTime ? -prog.pct : prog.pct;
    html += 'Sportivul <strong>'+athlete+'</strong> prezinta un progres global de <strong style="color:'+(rp>=0?'#1A7A40':'#B91C1C')+'">'+(rp>=0?'+':'')+rp.toFixed(2)+'%</strong>';
    html += ' pe baza a '+pts.length+' inregistrari, cu un potential de dezvoltare in concordanta cu obiectivele clubului CS Farul Constanta.';
  } else {
    html += 'Sportivul <strong>'+athlete+'</strong> este inregistrat cu '+pts.length+' rezultat(e). Continuati inregistrarea pentru monitorizare completa.';
  }
  html += '</p>';

  el.innerHTML = html;
}

function printReport() {
  var orig = document.title;
  document.title = 'Raport Progres - CS Farul Constanta';
  window.print();
  document.title = orig;
}


load(); updateStats();
</script>
</body>
</html>
