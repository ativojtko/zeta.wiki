<!doctype html>
<html lang="sk">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Zeta Wiki — Fission Track Standards</title>
  <meta name="description" content="Zeta factor calculator — reference ages and literature for apatite fission track standards.">
  <style>
    :root{--bg:#fbfbfb;--card:#fff;--muted:#666;--accent:#0b67d0}
    @media(prefers-color-scheme:dark){:root{--bg:#0b0d10;--card:#0f1418;--muted:#9aa6b2}}
    body{font-family:Inter,Segoe UI,Roboto,system-ui,Arial,sans-serif;margin:0;background:var(--bg);color:var(--muted)}
    .wrap{max-width:900px;margin:36px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    h1{margin:0;color:#111;font-size:1.6rem}
    p.lead{margin:6px 0 18px;color:#333}
    .card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 18px rgba(10,10,10,0.06)}
    table{width:100%;border-collapse:collapse;margin-top:8px}
    th,td{padding:10px 8px;text-align:left;border-bottom:1px solid #eee}
    th{font-weight:600;color:#111}
    .small{font-size:.92rem;color:var(--muted)}
    .refs{margin-top:16px}
    .btn{display:inline-block;padding:8px 12px;border-radius:8px;text-decoration:none;background:var(--accent);color:#fff;font-weight:600}
    .tools{display:flex;gap:8px;align-items:center}
    footer{margin-top:18px;font-size:.9rem;color:var(--muted)}
    @media(max-width:600px){.wrap{margin:16px;padding:14px}}
    pre{background:#0b0b0b;color:#f7f7f7;padding:12px;border-radius:8px;overflow:auto}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Zeta Wiki</h1>
        <p class="lead small">Calculator &amp; reference ages for the ζ-factor used in apatite fission track analysis.</p>
      </div>
      <div class="tools">
        <a class="btn" href="#standards">Standards</a>
        <a class="btn" href="#refs">References</a>
      </div>
    </header>

    <section id="intro" class="card" style="margin-top:18px">
      <h2 style="margin-top:0">Overview</h2>
      <p class="small">This page lists commonly used <strong>apatite</strong> geochronology standards (reference ages) for Fission Track Analysis (FTA). Copy this file into your GitHub Pages repository (root or <code>docs/</code>) and the page will be served automatically.</p>
    </section>

    <section id="standards" class="card" style="margin-top:14px">
      <h2 style="margin-top:0">Apatite Standards</h2>
      <table aria-describedby="standards-desc">
        <caption id="standards-desc" style="caption-side:top;text-align:left;padding:6px 0;font-weight:600">Reference ages commonly used in apatite FTA</caption>
        <thead>
          <tr><th>Standard</th><th>Code</th><th>Age (Ma)</th><th>Notes / References</th></tr>
        </thead>
        <tbody>
          <tr><td>Durango Apatite</td><td>DUR</td><td>31.44 ± 0.018</td><td>McDowell et al., 2005</td></tr>
          <tr><td>Fish Canyon Tuff</td><td>FCT</td><td>28.201 ± 0.012</td><td>Lanphere et al., 2001; Kuiper et al., 2008</td></tr>
          <tr><td>Duluth Complex</td><td>FC1</td><td>1099.0 ± 0.6</td><td>Common FTA reference</td></tr>
          <tr><td>Mount Dromedary</td><td>MD</td><td>99.12 ± 0.14</td><td>Standard literature</td></tr>
          <tr><td>Mount McClure</td><td>MM</td><td>523.51 ± 1.47</td><td>Standard literature</td></tr>
        </tbody>
      </table>

      <details style="margin-top:12px">
        <summary style="cursor:pointer">Copy HTML snippet for inclusion in other pages</summary>
        <pre id="snippet">&lt;!-- Zeta standards table --&gt;
&lt;table&gt;...&lt;/table&gt;</pre>
        <button class="btn" id="copy">Copy snippet</button>
      </details>
    </section>

    <section id="refs" class="card" style="margin-top:14px">
      <h2 style="margin-top:0">References</h2>
      <ol class="small">
        <li>Kuiper, K.F., Deino, A., Hilgen, P.J., Krijgsman, W., Renne, P.R., Wijbrans, J.R. (2008). <em>Synchronizing rock clocks of Earth history.</em> <strong>Science</strong>, 320, 500–504.</li>
        <li>Lanphere, M.A., &amp; Baadsgaard, H. (2001). <em>Precise K-Ar, 40Ar/39Ar, Rb-Sr and U-Pb mineral ages from the 27.5 Ma Fish Canyon Tuff reference standard.</em> <strong>Chemical Geology</strong>, 175, 653–671.</li>
        <li>McDowell, F.W., McIntosh, W.C., &amp; Farley, K.A. (2005). <em>A precise 40Ar/39Ar reference age for the Durango apatite (U–Th)/He and fission track dating standard.</em> <strong>Chemical Geology</strong>, 214, 249–263.</li>
      </ol>
    </section>

    <footer class="small">
      <p>How to publish on GitHub Pages: add this file to your repository (e.g. <code>index.html</code> in the root or <code>docs/</code>), push to <code>main</code> (or use <code>gh-pages</code>), then enable Pages in repository settings.</p>
      <p>Want additional formats? I can also export a Markdown version, a printable PDF, or add more standards (e.g., zircon).</p>
    </footer>
  </div>

  <script>
    document.getElementById('copy').addEventListener('click', async ()=>{
      const text = document.getElementById('snippet').innerText;
      try{await navigator.clipboard.writeText(text); alert('Snippet skopírovaný do schránky');}
      catch(e){alert('Kopírovanie zlyhalo — skopíruj ručne')}
    });
  </script>
</body>
</html>
