<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Uploaded Applications</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 920px; margin: 24px auto; padding: 0 16px; }
    table { width:100%; border-collapse: collapse; margin-top:12px; }
    th, td { border:1px solid #ddd; padding:8px; text-align:left; }
    th { background:#f6f6f6; }
    a { color: #0366d6; }
    .empty { color:#666; }
  </style>
</head>
<body>
  <h1>Uploaded Applications</h1>
  <p><a href="/">Back to form</a></p>
  <div id="root">Loading…</div>

  <script>
    async function load() {
      const root = document.getElementById('root');
      try {
        const res = await fetch('/applicants');
        if (!res.ok) { root.textContent = 'Failed to load'; return; }
        const rows = await res.json();
        if (!rows || rows.length === 0) {
          root.innerHTML = '<p class="empty">No applications yet.</p>';
          return;
        }
        const table = document.createElement('table');
        table.innerHTML = '<thead><tr><th>When</th><th>Name</th><th>Email</th><th>Document</th></tr></thead>';
        const tbody = document.createElement('tbody');
        for (const r of rows) {
          const tr = document.createElement('tr');
          const when = new Date(r.uploaded_at).toLocaleString();
          const link = `<a href="/uploads/${encodeURIComponent(r.filename)}" target="_blank" rel="noopener">${escapeHtml(r.originalname)}</a>`;
          tr.innerHTML = `<td>${when}</td><td>${escapeHtml(r.name)}</td><td>${escapeHtml(r.email)}</td><td>${link}</td>`;
          tbody.appendChild(tr);
        }
        table.appendChild(tbody);
        root.innerHTML = '';
        root.appendChild(table);
      } catch (err) {
        root.textContent = 'Error loading applications';
      }
    }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, (m) => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'})[m]);
    }

    load();
  </script>
</body>
</html>
