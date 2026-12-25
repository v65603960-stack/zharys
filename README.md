<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Спортшылар тізімін жіберу</title>
    <style>
        :root {
            --navy-950: #091729;
            --navy-900: #0f2540;
            --navy-800: #1e3a5f;
            --gold-500: #e09f1f;
            --gold-400: #f5b942;
            --bg: #f1f5f9;
            --card: #ffffff;
            --text: #1e293b;
            --muted: #64748b;
            --border: #cbd5e1;
            --emerald: #059669;
            --emerald-dark: #047857;
            --rose: #e11d48;
            --blue: #1d4ed8;
        }
        * { box-sizing: border-box; }
        body {
            margin: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }
        header {
            background: var(--navy-900);
            color: #fff;
            padding: 16px;
            box-shadow: 0 4px 14px rgba(15, 37, 64, 0.2);
        }
        .header-inner {
            max-width: 920px;
            margin: 0 auto;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }
        h1 { margin: 0; font-size: 20px; font-weight: 800; }
        .subtitle { margin: 4px 0 0; font-size: 12px; color: #cbd5e1; }
        .badge {
            background: var(--navy-800);
            border: 1px solid #334155;
            color: var(--gold-400);
            padding: 6px 12px;
            border-radius: 10px;
            font-size: 13px;
            font-weight: 700;
        }
        main {
            max-width: 920px;
            width: 100%;
            margin: 0 auto;
            padding: 18px 14px 36px;
            display: flex;
            flex-direction: column;
            gap: 16px;
            flex: 1;
        }
        .card {
            background: var(--card);
            border: 1px solid #e2e8f0;
            border-radius: 16px;
            padding: 18px;
            box-shadow: 0 1px 4px rgba(15, 23, 42, 0.05);
        }
        .section-title {
            margin: 0 0 12px;
            font-size: 13px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            color: var(--navy-900);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .dot { width: 9px; height: 9px; border-radius: 50%; display: inline-block; }
        .dot-gold { background: var(--gold-500); }
        .dot-green { background: var(--emerald); }
        .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
        .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }
        .grid-4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; }
        .span-2 { grid-column: span 2; }
        @media (max-width: 640px) { .span-2 { grid-column: span 1; } }
        label { display: block; font-size: 12px; font-weight: 700; color: #475569; margin-bottom: 5px; }
        input, select {
            width: 100%;
            padding: 10px 12px;
            font-size: 14px;
            border: 1px solid var(--border);
            border-radius: 10px;
            background: #fff;
            color: var(--text);
            outline: none;
        }
        input:focus, select:focus {
            border-color: var(--navy-800);
            box-shadow: 0 0 0 3px rgba(30, 58, 95, 0.12);
        }
        .actions-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }
        .btn-group { display: flex; flex-wrap: wrap; gap: 8px; }
        button {
            border: none;
            border-radius: 11px;
            padding: 10px 16px;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            transition: opacity 0.15s, transform 0.05s;
        }
        button:active { transform: scale(0.99); }
        .btn-primary { background: var(--navy-900); color: #fff; }
        .btn-primary:hover { background: var(--navy-800); }
        .btn-success { background: var(--emerald); color: #fff; }
        .btn-success:hover { background: var(--emerald-dark); }
        .btn-secondary { background: #e2e8f0; color: #1e293b; }
        .btn-danger { background: #ffe4e6; color: #be123c; border: 1px solid #fecdd3; font-size: 12px; padding: 8px 12px; }
        .btn-link { background: transparent; color: var(--blue); padding: 4px 6px; font-size: 12px; }
        .btn-link-danger { background: transparent; color: var(--rose); padding: 4px 6px; font-size: 12px; }
        .hint { font-size: 12px; color: var(--muted); line-height: 1.45; max-width: 520px; }
        .table-wrap { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; font-size: 14px; }
        th {
            background: #f8fafc;
            color: #475569;
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 0.04em;
            text-align: left;
            padding: 11px 10px;
            border-bottom: 1px solid #e2e8f0;
        }
        td { padding: 10px; border-bottom: 1px solid #f1f5f9; vertical-align: middle; }
        .center { text-align: center; }
        .right { text-align: right; }
        .pill-ok { background: #d1fae5; color: #065f46; padding: 3px 9px; border-radius: 999px; font-size: 12px; font-weight: 700; }
        .pill-no { background: #ffe4e6; color: #9f1239; padding: 3px 9px; border-radius: 999px; font-size: 12px; font-weight: 700; }
        .empty { text-align: center; color: #94a3b8; padding: 34px 16px; font-size: 14px; }
        .hidden { display: none !important; }
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            z-index: 100;
        }
        .modal-box {
            background: #fff;
            border-radius: 16px;
            max-width: 400px;
            width: 100%;
            padding: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.25);
        }
        .modal-title { margin: 0 0 8px; font-size: 17px; font-weight: 800; color: var(--navy-900); }
        .modal-text { margin: 0 0 18px; font-size: 14px; color: #475569; line-height: 1.5; }
        .modal-actions { display: flex; justify-content: flex-end; gap: 8px; }
        .wa-note {
            background: #ecfdf5;
            border: 1px solid #a7f3d0;
            color: #065f46;
            border-radius: 12px;
            padding: 11px 14px;
            font-size: 12px;
            line-height: 1.45;
        }
        .json-preview {
            width: 100%;
            min-height: 150px;
            max-height: 240px;
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
            font-size: 11px;
            padding: 10px;
            border: 1px solid var(--border);
            border-radius: 10px;
            background: #f8fafc;
            color: #0f172a;
            margin: 0 0 12px;
            resize: vertical;
        }
    </style>
</head>
<body>
    <header>
        <div class="header-inner">
            <div>
                <h1>Спортшылар тізімін жіберу</h1>
                <p class="subtitle">WhatsApp арқылы жіберіп, браузерде тікелей ашуға арналған автономды форма</p>
            </div>
            <div class="badge">Енгізілді: <span id="statCount">0</span></div>
        </div>
    </header>

    <main>
        <div class="wa-note">
            <strong>Кеңес:</strong> Бұл файлға сыртқы интернет-кітапханалар қажет емес. WhatsApp-тан түскенде <strong>«Ашу»</strong> немесе <strong>«Браузерде ашу»</strong> таңдаңыз.
        </div>

        <section class="card">
            <h2 class="section-title"><span class="dot dot-gold"></span>Команда / Жаттықтырушы (әдепкі)</h2>
            <div class="grid-2">
                <div>
                    <label for="defaultTeam">Команда / Мектеп</label>
                    <input type="text" id="defaultTeam" oninput="saveDraft()" placeholder="Мысалы: Шымкент БЖСМ-1">
                </div>
                <div>
                    <label for="defaultCoach">Жаттықтырушы</label>
                    <input type="text" id="defaultCoach" oninput="saveDraft()" placeholder="Мысалы: Серікбаев А.">
                </div>
            </div>
        </section>

        <section class="card" style="display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;">
            <div style="font-size:13px;color:#475569;">
                Ер: <strong id="statMale">0</strong> · Әйел: <strong id="statFemale">0</strong>
            </div>
            <div style="min-width:190px;">
                <select id="genderFilter" onchange="renderTable()">
                    <option value="">Барлық жыныстар</option>
                    <option value="Ер">Ер</option>
                    <option value="Әйел">Әйел</option>
                </select>
            </div>
        </section>

        <section class="card">
            <h2 class="section-title" id="formHeading"><span class="dot dot-green"></span>Спортшыны қосу</h2>
            <form id="athleteForm" onsubmit="addOrUpdateAthlete(event)">
                <input type="hidden" id="editIndex" value="-1">
                <div class="grid-4">
                    <div class="span-2">
                        <label for="athName">Аты-жөні *</label>
                        <input type="text" id="athName" required placeholder="Мысалы: Әлиев Нұрлан">
                    </div>
                    <div>
                        <label for="athGender">Жынысы</label>
                        <select id="athGender">
                            <option value="Ер">Ер</option>
                            <option value="Әйел">Әйел</option>
                        </select>
                    </div>
                    <div>
                        <label for="athYear">Туған жылы</label>
                        <input type="number" id="athYear" min="1950" max="2026" placeholder="2006">
                    </div>
                </div>
                <div class="grid-3" style="margin-top: 12px;">
                    <div>
                        <label for="athWeight">Салмақ</label>
                        <input type="text" id="athWeight" placeholder="60 кг">
                    </div>
                    <div>
                        <label for="athMedical">Дәрігерлік рұқсат</label>
                        <select id="athMedical">
                            <option value="Бар">Бар</option>
                            <option value="Жоқ">Жоқ</option>
                        </select>
                    </div>
                    <div>
                        <label for="athNotes">Ескертпе (міндетті емес)</label>
                        <input type="text" id="athNotes" placeholder="Қосымша ақпарат">
                    </div>
                </div>
                <div class="btn-group" style="justify-content: flex-end; margin-top: 14px;">
                    <button type="button" id="cancelEditBtn" class="btn-secondary hidden" onclick="resetForm()">Болдырмау</button>
                    <button type="submit" id="submitBtn" class="btn-primary">+ Тізімге қосу</button>
                </div>
            </form>
        </section>

        <section class="card actions-row">
            <div class="hint">
                Спортшыларды толтырып болған соң <strong>«JSON файлды жүктеу»</strong> батырмасын басып, пайда болған файлды ұйымдастырушыға WhatsApp арқылы жіберіңіз.
            </div>
            <div class="btn-group">
                <button type="button" class="btn-danger" onclick="clearAll()">Тізімді тазалау</button>
                <button type="button" class="btn-success" onclick="exportForMainSite()">JSON файлды жүктеу</button>
            </div>
        </section>

        <section class="card" style="padding: 0; overflow: hidden;">
            <div class="table-wrap">
                <table>
                    <thead>
                        <tr>
                            <th class="center" style="width: 48px;">№</th>
                            <th>Аты-жөні</th>
                            <th class="center">Жынысы</th>
                            <th class="center">Жылы</th>
                            <th>Салмақ</th>
                            <th>Команда</th>
                            <th class="center">Дәрігер</th>
                            <th class="right">Әрекет</th>
                        </tr>
                    </thead>
                    <tbody id="tableBody"></tbody>
                </table>
            </div>
            <div id="emptyState" class="empty">Әзірге бірде-бір спортшы қосылмаған. Жоғарыдағы форманы толтырыңыз.</div>
        </section>
    </main>

    <div id="msgModal" class="modal-backdrop hidden">
        <div class="modal-box">
            <h3 id="msgTitle" class="modal-title"></h3>
            <p id="msgText" class="modal-text"></p>
            <textarea id="msgJsonBox" class="json-preview hidden" readonly></textarea>
            <div class="modal-actions" style="flex-wrap:wrap;">
                <button type="button" id="msgCopy" class="btn-secondary hidden">Мәтінді көшіру</button>
                <button type="button" id="msgShare" class="btn-success hidden">Бөлісу / WhatsApp</button>
                <button type="button" id="msgCancel" class="btn-secondary hidden">Жоқ</button>
                <button type="button" id="msgOk" class="btn-primary">Түсінікті</button>
            </div>
        </div>
    </div>

    <script>
        const DRAFT_KEY = 'sportshy_sender_draft_v1';
        let list = [];

        function escapeHtml(str) {
            return String(str == null ? '' : str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showMsg(title, text) {
            const m = document.getElementById('msgModal');
            document.getElementById('msgTitle').textContent = title;
            document.getElementById('msgText').textContent = text;
            document.getElementById('msgJsonBox').classList.add('hidden');
            document.getElementById('msgCopy').classList.add('hidden');
            document.getElementById('msgShare').classList.add('hidden');
            document.getElementById('msgCancel').classList.add('hidden');
            const ok = document.getElementById('msgOk');
            ok.textContent = 'Түсінікті';
            ok.onclick = () => m.classList.add('hidden');
            m.classList.remove('hidden');
        }

        function showExportFallbackModal(filename, jsonText) {
            const m = document.getElementById('msgModal');
            document.getElementById('msgTitle').textContent = 'iPhone-да файлды жіберу';
            document.getElementById('msgText').textContent = `«${filename}» файлын тікелей жүктеу шектелген болса, «Бөлісу / WhatsApp» батырмасын басыңыз немесе JSON мәтінін көшіріп жіберіңіз.`;
            const box = document.getElementById('msgJsonBox');
            const copyBtn = document.getElementById('msgCopy');
            const shareBtn = document.getElementById('msgShare');
            const cancelBtn = document.getElementById('msgCancel');
            const okBtn = document.getElementById('msgOk');

            box.value = jsonText;
            box.classList.remove('hidden');
            cancelBtn.classList.add('hidden');
            okBtn.textContent = 'Жабу';
            okBtn.onclick = () => m.classList.add('hidden');

            copyBtn.classList.remove('hidden');
            copyBtn.textContent = 'Мәтінді көшіру';
            copyBtn.onclick = async () => {
                try {
                    if (navigator.clipboard && navigator.clipboard.writeText) {
                        await navigator.clipboard.writeText(jsonText);
                    } else {
                        box.select();
                        document.execCommand('copy');
                    }
                    copyBtn.textContent = 'Көшірілді ✓';
                } catch (e) {
                    box.select();
                    document.execCommand('copy');
                    copyBtn.textContent = 'Таңдалды';
                }
            };

            const fileObj = (typeof File !== 'undefined')
                ? new File([jsonText], filename, { type: 'application/json' })
                : null;
            const canShareFile = !!(fileObj && navigator.share && navigator.canShare && navigator.canShare({ files: [fileObj] }));

            if (canShareFile) {
                shareBtn.classList.remove('hidden');
                shareBtn.onclick = async () => {
                    try {
                        await navigator.share({
                            title: filename,
                            files: [fileObj]
                        });
                    } catch (e) {}
                };
            } else {
                shareBtn.classList.add('hidden');
            }

            m.classList.remove('hidden');
        }

        function showConfirm(title, text, onYes) {
            const m = document.getElementById('msgModal');
            document.getElementById('msgTitle').textContent = title;
            document.getElementById('msgText').textContent = text;
            document.getElementById('msgJsonBox').classList.add('hidden');
            document.getElementById('msgCopy').classList.add('hidden');
            document.getElementById('msgShare').classList.add('hidden');
            const cancel = document.getElementById('msgCancel');
            const ok = document.getElementById('msgOk');
            cancel.classList.remove('hidden');
            ok.textContent = 'Иә';
            cancel.onclick = () => m.classList.add('hidden');
            ok.onclick = () => {
                m.classList.add('hidden');
                if (typeof onYes === 'function') onYes();
            };
            m.classList.remove('hidden');
        }

        function saveDraft() {
            try {
                const payload = {
                    team: (document.getElementById('defaultTeam')?.value || '').trim(),
                    coach: (document.getElementById('defaultCoach')?.value || '').trim(),
                    list
                };
                localStorage.setItem(DRAFT_KEY, JSON.stringify(payload));
            } catch (e) {}
        }

        function loadDraft() {
            try {
                const raw = localStorage.getItem(DRAFT_KEY);
                if (!raw) return;
                const data = JSON.parse(raw);
                const tEl = document.getElementById('defaultTeam');
                const cEl = document.getElementById('defaultCoach');
                if (tEl) tEl.value = data.team || '';
                if (cEl) cEl.value = data.coach || '';
                list = Array.isArray(data.list) ? data.list : [];
            } catch (e) { list = []; }
        }

        function addOrUpdateAthlete(e) {
            e.preventDefault();
            const name = document.getElementById('athName').value.trim();
            if (!name) return;

            const editIdx = parseInt(document.getElementById('editIndex').value, 10);
            const duplicate = list.findIndex((a, i) => a.name.toLowerCase() === name.toLowerCase() && i !== editIdx);
            if (duplicate !== -1) {
                showMsg('Қайталану', `«${name}» тізімде бұрыннан бар.`);
                return;
            }

            const athlete = {
                id: editIdx >= 0 ? list[editIdx].id : ('a_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6)),
                name,
                gender: document.getElementById('athGender').value || 'Ер',
                year: document.getElementById('athYear').value.trim(),
                weight: document.getElementById('athWeight').value.trim(),
                team: (document.getElementById('defaultTeam')?.value || '').trim(),
                coach: (document.getElementById('defaultCoach')?.value || '').trim(),
                medical: document.getElementById('athMedical').value,
                notes: document.getElementById('athNotes').value.trim()
            };

            if (editIdx >= 0) list[editIdx] = athlete;
            else list.push(athlete);

            saveDraft();
            renderTable();
            resetForm();
            document.getElementById('athName').focus();
        }

        function editAthlete(idx) {
            const a = list[idx];
            if (!a) return;
            document.getElementById('editIndex').value = idx;
            document.getElementById('athName').value = a.name || '';
            document.getElementById('athGender').value = a.gender || 'Ер';
            document.getElementById('athYear').value = a.year || '';
            document.getElementById('athWeight').value = a.weight || '';
            document.getElementById('athMedical').value = a.medical || 'Бар';
            document.getElementById('athNotes').value = a.notes || '';
            document.getElementById('formHeading').innerHTML = '<span class="dot dot-gold"></span>Спортшыны өңдеу';
            document.getElementById('submitBtn').textContent = 'Сақтау';
            document.getElementById('cancelEditBtn').classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function deleteAthlete(idx) {
            const a = list[idx];
            if (!a) return;
            showConfirm('Өшіру', `«${a.name}» спортшысын тізімнен өшіресіз бе?`, () => {
                list.splice(idx, 1);
                saveDraft();
                renderTable();
            });
        }

        function resetForm() {
            document.getElementById('athleteForm').reset();
            document.getElementById('editIndex').value = '-1';
            document.getElementById('athGender').value = 'Ер';
            document.getElementById('formHeading').innerHTML = '<span class="dot dot-green"></span>Спортшыны қосу';
            document.getElementById('submitBtn').textContent = '+ Тізімге қосу';
            document.getElementById('cancelEditBtn').classList.add('hidden');
        }

        function clearAll() {
            if (list.length === 0) return;
            showConfirm('Тізімді тазалау', 'Барлық енгізілген спортшыларды өшіргіңіз келе ме?', () => {
                list = [];
                saveDraft();
                renderTable();
                resetForm();
            });
        }

        function renderTable() {
            const filter = document.getElementById('genderFilter')?.value || '';
            const maleCount = list.filter(a => (a.gender || 'Ер') === 'Ер').length;
            const femaleCount = list.filter(a => a.gender === 'Әйел').length;
            document.getElementById('statCount').textContent = list.length;
            const mEl = document.getElementById('statMale');
            const fEl = document.getElementById('statFemale');
            if (mEl) mEl.textContent = maleCount;
            if (fEl) fEl.textContent = femaleCount;

            const visible = list
                .map((a, idx) => ({ a, idx }))
                .filter(({ a }) => !filter || (a.gender || 'Ер') === filter);

            const tbody = document.getElementById('tableBody');
            const empty = document.getElementById('emptyState');

            if (visible.length === 0) {
                tbody.innerHTML = '';
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');

            tbody.innerHTML = visible.map(({ a, idx }, i) => `
                <tr>
                    <td class="center">${i + 1}</td>
                    <td><strong>${escapeHtml(a.name)}</strong></td>
                    <td class="center">${escapeHtml(a.gender || 'Ер')}</td>
                    <td class="center">${escapeHtml(a.year || '—')}</td>
                    <td>${escapeHtml(a.weight || '—')}</td>
                    <td>${escapeHtml(a.team || '—')}</td>
                    <td class="center"><span class="${a.medical === 'Бар' ? 'pill-ok' : 'pill-no'}">${escapeHtml(a.medical || '—')}</span></td>
                    <td class="right" style="white-space: nowrap;">
                        <button type="button" class="btn-link" onclick="editAthlete(${idx})">Өңдеу</button>
                        <button type="button" class="btn-link-danger" onclick="deleteAthlete(${idx})">Өшіру</button>
                    </td>
                </tr>
            `).join('');
        }

        function exportForMainSite() {
            if (list.length === 0) {
                showMsg('Тізім бос', 'Алдымен кемінде 1 спортшы қосыңыз.');
                return;
            }
            const defaultTeam = (document.getElementById('defaultTeam')?.value || '').trim();
            const defaultCoach = (document.getElementById('defaultCoach')?.value || '').trim();

            const payload = {
                version: 2,
                source: 'sportshy_zhiberu',
                exportedAt: new Date().toISOString(),
                athletes: list.map(a => ({
                    id: a.id,
                    name: a.name,
                    gender: a.gender || 'Ер',
                    year: a.year,
                    weight: a.weight,
                    team: a.team || defaultTeam,
                    coach: a.coach || defaultCoach,
                    medical: a.medical,
                    notes: a.notes
                })),
                matchups: []
            };

            const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8;' });
            const jsonText = JSON.stringify(payload, null, 2);
            const safeTeam = (defaultTeam || 'sportshylar').replace(/[^a-zA-Z0-9_-]+/g, '_').replace(/^_+|_+$/g, '') || 'sportshylar';
            const filename = `${safeTeam}_sportshylar.json`;

            const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent || '');
            if (isIOS && typeof File !== 'undefined' && navigator.share && navigator.canShare) {
                try {
                    const iosFile = new File([jsonText], filename, { type: 'application/json' });
                    if (navigator.canShare({ files: [iosFile] })) {
                        navigator.share({ title: filename, files: [iosFile] }).catch(() => {
                            showExportFallbackModal(filename, jsonText);
                        });
                        return;
                    }
                } catch (e) {}
            }

            try {
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 1500);
                showMsg('Файл дайын', `«${filename}» жүктелді. Егер iPhone-да көрінбесе, «Файлдар» (Files) қолданбасын тексеріңіз.`);
            } catch (e) {
                showExportFallbackModal(filename, jsonText);
            }
        }

        window.onload = function () {
            loadDraft();
            renderTable();
        };
    </script>
</body>
</html>
