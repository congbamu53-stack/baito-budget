<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#2563eb" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="バイト代家計簿" />
  <link rel="manifest" href="manifest.json" />
  <link rel="apple-touch-icon" href="icon-192.png" />
  <title>バイト代バランス＆カレンダー</title>
  <style>
    :root {
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --primary: #2563eb;
      --primary-soft: #dbeafe;
      --paid: #f97316;
      --paid-soft: #ffedd5;
      --plan: #eab308;
      --plan-soft: #fef9c3;
      --free: #10b981;
      --free-soft: #d1fae5;
      --save: #0ea5e9;
      --save-soft: #e0f2fe;
      --repay: #e11d48;
      --repay-soft: #ffe4e6;
      --danger: #dc2626;
      --border: #e2e8f0;
      --radius: 16px;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 16px 14px calc(96px + env(safe-area-inset-bottom));
    }

    .container {
      max-width: 640px;
      margin: 0 auto;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      gap: 8px;
    }

    h1 {
      font-size: 1.15rem;
      margin: 0;
      font-weight: 700;
    }

    .date-chip {
      font-size: 0.78rem;
      color: var(--muted);
      background: var(--card);
      border: 1px solid var(--border);
      padding: 4px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 12px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    .card-title {
      font-size: 0.86rem;
      font-weight: 700;
      color: var(--muted);
      margin: 0 0 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    /* クイック入力グリッド */
    .quick-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }

    .quick-btn {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 12px;
      background: #f8fafc;
      color: var(--text);
      font-weight: 700;
      font-size: 0.86rem;
      min-height: 44px;
      cursor: pointer;
      transition: transform 0.08s ease, background 0.12s ease;
    }

    .quick-btn:active {
      transform: scale(0.97);
      background: var(--paid-soft);
      border-color: var(--paid);
    }

    .quick-btn-left {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      text-align: left;
      min-width: 0;
    }

    .quick-btn-title {
      font-size: 0.86rem;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 100%;
    }

    .quick-btn-cat {
      font-size: 0.68rem;
      color: var(--muted);
      font-weight: 500;
    }

    .quick-btn-amt {
      font-size: 0.9rem;
      color: #c2410c;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    /* トースト通知（取り消し用） */
    .toast {
      position: fixed;
      left: 14px;
      right: 14px;
      bottom: calc(74px + env(safe-area-inset-bottom));
      max-width: 612px;
      margin: 0 auto;
      background: #0f172a;
      color: #fff;
      padding: 10px 14px;
      border-radius: 12px;
      display: none;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      font-size: 0.84rem;
      z-index: 60;
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.25);
    }

    .toast.show { display: flex; }

    .toast-actions {
      display: flex;
      gap: 6px;
      flex-shrink: 0;
    }

    .toast button {
      background: #334155;
      color: #fff;
      border: none;
      padding: 5px 9px;
      font-size: 0.76rem;
      min-height: 30px;
      font-weight: 700;
    }

    .toast button.undo-all {
      background: #dc2626;
    }

    /* 警告バナー */
    .alert-box {
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 12px;
      font-size: 0.86rem;
      font-weight: 600;
      display: none;
    }
    .alert-box.danger {
      display: block;
      background: #fef2f2;
      border: 1px solid #fecaca;
      color: #991b1b;
    }
    .alert-box.warn {
      display: block;
      background: #fffbeb;
      border: 1px solid #fde68a;
      color: #92400e;
    }

    /* 実質使える枠ヒーロー */
    .safe-banner {
      background: linear-gradient(135deg, #eff6ff 0%, #ecfdf5 100%);
      border: 1px solid #bfdbfe;
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 14px;
    }

    .safe-banner.over {
      background: #fef2f2;
      border-color: #fecaca;
    }

    .safe-top {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 8px;
    }

    .safe-label {
      font-size: 0.8rem;
      color: var(--muted);
      font-weight: 600;
    }

    .safe-amount {
      font-size: 1.55rem;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      color: #047857;
    }

    .safe-amount.over { color: var(--danger); }

    .safe-sub {
      font-size: 0.76rem;
      color: var(--muted);
      margin-top: 6px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    /* ドーナツ図エリア */
    .chart-hero {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .donut-wrap {
      position: relative;
      width: 150px;
      height: 150px;
      flex-shrink: 0;
    }

    .donut-wrap svg {
      width: 100%;
      height: 100%;
      transform: rotate(-90deg);
    }

    .donut-center {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      pointer-events: none;
    }

    .donut-center-label { font-size: 0.68rem; color: var(--muted); }
    .donut-center-value { font-size: 1.08rem; font-weight: 800; font-variant-numeric: tabular-nums; }

    .legend-list {
      flex: 1;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px 10px;
      min-width: 0;
    }

    .legend-item { display: flex; flex-direction: column; gap: 1px; }
    .legend-top {
      display: flex;
      align-items: center;
      gap: 5px;
      font-size: 0.74rem;
      color: var(--muted);
    }
    .dot { width: 9px; height: 9px; border-radius: 999px; flex-shrink: 0; }
    .legend-amount {
      font-size: 0.9rem;
      font-weight: 700;
      font-variant-numeric: tabular-nums;
      padding-left: 14px;
    }

    /* カレンダー */
    .cal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }

    .cal-month-title {
      font-weight: 700;
      font-size: 0.98rem;
    }

    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 4px;
      text-align: center;
    }

    .cal-dow {
      font-size: 0.72rem;
      color: var(--muted);
      font-weight: 700;
      padding: 4px 0;
    }
    .cal-dow.sun { color: #dc2626; }
    .cal-dow.sat { color: #2563eb; }

    .cal-day {
      min-height: 58px;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px 3px;
      background: #fff;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
      gap: 2px;
      transition: 0.12s ease;
    }

    .cal-day.empty {
      background: transparent;
      border-color: transparent;
      cursor: default;
    }

    .cal-day.today {
      border-color: var(--primary);
      box-shadow: inset 0 0 0 1px var(--primary);
    }

    .cal-day.selected {
      background: #eff6ff;
      border-color: var(--primary);
    }

    .cal-day-num {
      font-size: 0.78rem;
      font-weight: 700;
      line-height: 1.2;
    }

    .cal-tag {
      font-size: 0.62rem;
      line-height: 1.15;
      padding: 1px 3px;
      border-radius: 4px;
      font-weight: 700;
      max-width: 100%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      font-variant-numeric: tabular-nums;
    }

    .cal-tag.paid { background: var(--paid-soft); color: #c2410c; }
    .cal-tag.plan { background: var(--plan-soft); color: #a16207; }
    .cal-tag.inc { background: var(--primary-soft); color: var(--primary); }
    .cal-tag.repay { background: var(--repay-soft); color: var(--repay); }

    .cal-detail {
      margin-top: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
    }

    .cal-detail-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-size: 0.86rem;
      font-weight: 700;
    }

    /* タブ・フォーム */
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    .form-group { margin-bottom: 10px; }
    label {
      display: block;
      font-size: 0.78rem;
      color: var(--muted);
      margin-bottom: 4px;
    }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 10px;
      font-size: 16px;
      font-family: inherit;
      background: #fff;
      min-height: 44px;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--primary);
    }

    .row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .check-inline {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.88rem;
      margin: 6px 0 12px;
      cursor: pointer;
    }

    .check-inline input[type="checkbox"] {
      width: 18px;
      height: 18px;
      min-height: 18px;
      margin: 0;
    }

    button {
      font-family: inherit;
      font-size: 0.88rem;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      padding: 8px 12px;
      border-radius: 10px;
      cursor: pointer;
      min-height: 38px;
    }

    button.primary {
      width: 100%;
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
      font-weight: 700;
      min-height: 46px;
    }

    button.small { padding: 5px 9px; font-size: 0.78rem; min-height: 32px; }
    button.danger-outline { color: var(--danger); border-color: #fecaca; }

    /* リスト */
    .filters { display: flex; gap: 6px; margin-bottom: 10px; flex-wrap: wrap; }
    .filter-btn.active { background: var(--text); color: #fff; border-color: var(--text); }

    .item-list { list-style: none; padding: 0; margin: 0; }
    .item-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }
    .item-row:last-child { border-bottom: none; }

    .badge {
      font-size: 0.7rem;
      padding: 2px 8px;
      border-radius: 999px;
      font-weight: 700;
      white-space: nowrap;
    }
    .badge.paid { background: var(--paid-soft); color: #c2410c; }
    .badge.plan { background: var(--plan-soft); color: #a16207; }
    .badge.inc { background: var(--primary-soft); color: var(--primary); }
    .badge.repay { background: var(--repay-soft); color: var(--repay); }

    .item-left { display: flex; align-items: center; gap: 8px; min-width: 0; }
    .item-title { font-weight: 600; font-size: 0.92rem; word-break: break-all; }
    .item-meta { font-size: 0.75rem; color: var(--muted); }
    .item-right { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .amount { font-weight: 700; font-variant-numeric: tabular-nums; font-size: 0.92rem; }
    .empty-msg { text-align: center; color: var(--muted); font-size: 0.84rem; padding: 14px 0; }

    /* 下部ナビゲーション */
    .bottom-nav {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      padding: 6px 8px calc(6px + env(safe-area-inset-bottom));
      z-index: 50;
    }

    .nav-btn {
      border: none;
      background: transparent;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      font-size: 0.75rem;
      color: var(--muted);
      padding: 6px 4px;
      min-height: 48px;
      font-weight: 600;
    }

    .nav-btn .nav-icon { font-size: 1.2rem; line-height: 1; }
    .nav-btn.active { color: var(--primary); }

    .backup-row { display: flex; gap: 8px; flex-wrap: wrap; }
    .backup-row button { flex: 1; }

    @media (max-width: 480px) {
      .chart-hero { flex-direction: column; }
      .legend-list { width: 100%; }
      .cal-day { min-height: 52px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>バイト代バランス</h1>
      <span class="date-chip" id="todayLabel"></span>
    </header>

    <!-- タブ1：ホーム（クイック入力・警告・残高図・カレンダー） -->
    <main id="tab-home" class="tab-panel active">
      <div id="alertBox" class="alert-box"></div>

      <!-- ワンタップ クイック入力 -->
      <section class="card">
        <div class="card-title">
          <span>⚡ ワンタップ支出登録（今日・済）</span>
          <button type="button" class="small" onclick="switchTab('add')">＋ボタン編集</button>
        </div>
        <div class="quick-grid" id="quickButtonsGrid"></div>
      </section>

      <section class="card">
        <div class="safe-banner" id="safeBanner">
          <div class="safe-top">
            <span class="safe-label">貯金・返済を除いて自由に使える枠</span>
            <span class="safe-amount" id="safeAvailableVal">¥0</span>
          </div>
          <div class="safe-sub">
            <span>収入: <strong id="sumIncome">¥0</strong></span>
            <span>使途済: <strong id="sumPaid">¥0</strong></span>
            <span>予定: <strong id="sumPlan">¥0</strong></span>
            <span>貯金枠: <strong id="sumSavings">¥0</strong></span>
            <span>未済返済: <strong id="sumRepay">¥0</strong></span>
          </div>
        </div>

        <div class="chart-hero">
          <div class="donut-wrap">
            <svg viewBox="0 0 120 120">
              <circle cx="60" cy="60" r="46" fill="none" stroke="#e2e8f0" stroke-width="14"></circle>
              <circle id="segFree" cx="60" cy="60" r="46" fill="none" stroke="var(--free)" stroke-width="14" stroke-dasharray="0 289.03"></circle>
              <circle id="segSave" cx="60" cy="60" r="46" fill="none" stroke="var(--save)" stroke-width="14" stroke-dasharray="0 289.03"></circle>
              <circle id="segRepay" cx="60" cy="60" r="46" fill="none" stroke="var(--repay)" stroke-width="14" stroke-dasharray="0 289.03"></circle>
              <circle id="segPlan" cx="60" cy="60" r="46" fill="none" stroke="var(--plan)" stroke-width="14" stroke-dasharray="0 289.03"></circle>
              <circle id="segPaid" cx="60" cy="60" r="46" fill="none" stroke="var(--paid)" stroke-width="14" stroke-dasharray="0 289.03"></circle>
            </svg>
            <div class="donut-center">
              <span class="donut-center-label">自由枠</span>
              <span class="donut-center-value" id="centerFree">¥0</span>
            </div>
          </div>

          <div class="legend-list">
            <div class="legend-item">
              <div class="legend-top"><span class="dot" style="background:var(--paid);"></span>使った額</div>
              <div class="legend-amount" style="color:#c2410c;" id="legPaid">¥0</div>
            </div>
            <div class="legend-item">
              <div class="legend-top"><span class="dot" style="background:var(--plan);"></span>使う予定</div>
              <div class="legend-amount" style="color:#a16207;" id="legPlan">¥0</div>
            </div>
            <div class="legend-item">
              <div class="legend-top"><span class="dot" style="background:var(--repay);"></span>返済予定</div>
              <div class="legend-amount" style="color:var(--repay);" id="legRepay">¥0</div>
            </div>
            <div class="legend-item">
              <div class="legend-top"><span class="dot" style="background:var(--save);"></span>貯金枠</div>
              <div class="legend-amount" style="color:#0369a1;" id="legSave">¥0</div>
            </div>
            <div class="legend-item" style="grid-column: 1 / -1;">
              <div class="legend-top"><span class="dot" style="background:var(--free);"></span>自由に使える枠</div>
              <div class="legend-amount" style="color:#047857;" id="legFree">¥0</div>
            </div>
          </div>
        </div>
      </section>

      <!-- カレンダーカード -->
      <section class="card">
        <div class="cal-header">
          <button type="button" class="small" id="prevMonthBtn">◀ 前月</button>
          <span class="cal-month-title" id="calMonthLabel"></span>
          <button type="button" class="small" id="nextMonthBtn">次月 ▶</button>
        </div>

        <div class="cal-grid" id="calDowRow"></div>
        <div class="cal-grid" id="calDaysGrid" style="margin-top:4px;"></div>

        <div class="cal-detail" id="calDetail">
          <div class="cal-detail-header">
            <span id="selectedDateLabel">日付をタップすると予定・支出が見られます</span>
          </div>
          <ul class="item-list" id="selectedDateList"></ul>
        </div>
      </section>
    </main>

    <!-- タブ2：入力（支出・返済・貯金・バイト代・クイックボタン設定） -->
    <section id="tab-add" class="tab-panel">
      <form class="card" id="expenseForm">
        <div class="card-title"><span>使う項目・使ったお金を追加</span></div>
        <div class="form-group">
          <label for="expenseTitle">項目名</label>
          <input type="text" id="expenseTitle" placeholder="例：昼食・定期代・参考書" required />
        </div>
        <div class="row-2">
          <div class="form-group">
            <label for="expenseAmount">金額（円）</label>
            <input type="number" id="expenseAmount" inputmode="numeric" min="1" step="1" placeholder="例：1500" required />
          </div>
          <div class="form-group">
            <label for="expenseCategory">カテゴリ</label>
            <select id="expenseCategory">
              <option value="食費">食費</option>
              <option value="固定費">固定費</option>
              <option value="交通費">交通費</option>
              <option value="学業・書籍">学業・書籍</option>
              <option value="交際・娯楽">交際・娯楽</option>
              <option value="その他">その他</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label for="expenseDate">日付（カレンダーに反映）</label>
          <input type="date" id="expenseDate" />
        </div>
        <label class="check-inline">
          <input type="checkbox" id="expensePaid" checked />
          すでに使った（支払済み）として記録する
        </label>
        <button type="submit" class="primary">支出を登録する</button>
      </form>

      <form class="card" id="quickPresetForm">
        <div class="card-title"><span>⚡ クイック入力ボタンをカスタマイズ</span></div>
        <div class="form-group">
          <label for="presetTitle">ボタン名</label>
          <input type="text" id="presetTitle" placeholder="例：学食・電車賃・自販機" required />
        </div>
        <div class="row-2">
          <div class="form-group">
            <label for="presetAmount">固定金額（円）</label>
            <input type="number" id="presetAmount" inputmode="numeric" min="1" step="1" placeholder="例：500" required />
          </div>
          <div class="form-group">
            <label for="presetCategory">カテゴリ</label>
            <select id="presetCategory">
              <option value="食費">食費</option>
              <option value="交通費">交通費</option>
              <option value="固定費">固定費</option>
              <option value="学業・書籍">学業・書籍</option>
              <option value="交際・娯楽">交際・娯楽</option>
              <option value="その他">その他</option>
            </select>
          </div>
        </div>
        <button type="submit" class="primary" style="background:#334155; border-color:#334155;">クイックボタンを追加</button>
        <ul class="item-list" id="presetManageList" style="margin-top:10px;"></ul>
      </form>

      <form class="card" id="repayForm">
        <div class="card-title"><span>「この日までにこれだけ返す」返済予定を追加</span></div>
        <div class="form-group">
          <label for="repayTitle">返済先・名目</label>
          <input type="text" id="repayTitle" placeholder="例：クレカ請求・立替分・分割払い" required />
        </div>
        <div class="row-2">
          <div class="form-group">
            <label for="repayAmount">返済額（円）</label>
            <input type="number" id="repayAmount" inputmode="numeric" min="1" step="1" placeholder="例：20000" required />
          </div>
          <div class="form-group">
            <label for="repayDueDate">返済期限</label>
            <input type="date" id="repayDueDate" required />
          </div>
        </div>
        <button type="submit" class="primary" style="background:var(--repay); border-color:var(--repay);">返済予定を登録する</button>
      </form>

      <form class="card" id="savingsForm">
        <div class="card-title"><span>「これだけは貯金する」貯金枠を設定</span></div>
        <div class="row-2">
          <div class="form-group" style="margin-bottom:0;">
            <label for="savingsGoalInput">必ず残す貯金額（円）</label>
            <input type="number" id="savingsGoalInput" inputmode="numeric" min="0" step="1" placeholder="例：15000" />
          </div>
          <div style="display:flex; align-items:flex-end;">
            <button type="submit" class="primary" style="background:#0284c7; border-color:#0284c7;">貯金枠を保存</button>
          </div>
        </div>
      </form>

      <form class="card" id="incomeForm">
        <div class="card-title"><span>振り込まれるバイト代を追加</span></div>
        <div class="row-2">
          <div class="form-group">
            <label for="incomeTitle">バイト先・名目</label>
            <input type="text" id="incomeTitle" placeholder="例：バイト代" required />
          </div>
          <div class="form-group">
            <label for="incomeAmount">振込額（円）</label>
            <input type="number" id="incomeAmount" inputmode="numeric" min="1" step="1" placeholder="例：65000" required />
          </div>
        </div>
        <div class="form-group">
          <label for="incomeDate">振込予定日（カレンダーに反映）</label>
          <input type="date" id="incomeDate" />
        </div>
        <button type="submit" class="primary">バイト代を登録する</button>
      </form>
    </section>

    <!-- タブ3：明細・返済管理・バックアップ -->
    <section id="tab-list" class="tab-panel">
      <div class="card">
        <div class="card-title"><span>返済予定一覧（返済したら「済」へ）</span></div>
        <ul class="item-list" id="repayList"></ul>
      </div>

      <div class="card">
        <div class="card-title"><span>支出の明細</span></div>
        <div class="filters">
          <button type="button" class="small filter-btn active" data-filter="all">すべて</button>
          <button type="button" class="small filter-btn" data-filter="paid">使った額</button>
          <button type="button" class="small filter-btn" data-filter="plan">使う予定</button>
        </div>
        <ul class="item-list" id="expenseList"></ul>
      </div>

      <div class="card">
        <div class="card-title"><span>登録中のバイト代</span></div>
        <ul class="item-list" id="incomeList"></ul>
      </div>

      <div class="card">
        <div class="card-title"><span>データ管理</span></div>
        <div class="backup-row">
          <button type="button" id="exportBtn">JSON保存</button>
          <button type="button" id="importBtn">JSON読込</button>
          <input type="file" id="importFile" accept="application/json" style="display:none" />
          <button type="button" class="danger-outline" id="resetBtn">全消去</button>
        </div>
      </div>
    </section>
  </div>

  <!-- 誤タップ取り消し用トースト -->
  <div class="toast" id="quickToast">
    <span id="toastText">登録しました</span>
    <div class="toast-actions">
      <button type="button" id="toastUndoOneBtn">1個消す</button>
      <button type="button" class="undo-all" id="toastUndoAllBtn" style="display:none;">重複分も消す</button>
    </div>
  </div>

  <nav class="bottom-nav">
    <button type="button" class="nav-btn active" data-tab="home">
      <span class="nav-icon">📅</span>
      <span>ホーム・暦</span>
    </button>
    <button type="button" class="nav-btn" data-tab="add">
      <span class="nav-icon">＋</span>
      <span>入力する</span>
    </button>
    <button type="button" class="nav-btn" data-tab="list">
      <span class="nav-icon">≡</span>
      <span>明細・返済</span>
    </button>
  </nav>

  <script>
    const STORAGE_KEY = "baito_budget_planner_v2";
    const CIRC = 2 * Math.PI * 46;

    const DEFAULT_PRESETS = [
      { id: "pre-1", title: "昼食・ランチ", amount: 800, category: "食費" },
      { id: "pre-2", title: "交通費", amount: 400, category: "交通費" },
      { id: "pre-3", title: "コンビニ・飲み物", amount: 500, category: "食費" },
      { id: "pre-4", title: "カフェ・軽食", amount: 600, category: "食費" }
    ];

    const nowObj = new Date();
    let calYear = nowObj.getFullYear();
    let calMonth = nowObj.getMonth();
    let selectedDateStr = formatDateKey(nowObj);
    let currentFilter = "all";
    let recentQuickIds = [];
    let toastTimer = null;
    let state = loadState();

    function formatDateKey(d) {
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, "0");
      const day = String(d.getDate()).padStart(2, "0");
      return `${y}-${m}-${day}`;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          return {
            incomes: Array.isArray(parsed.incomes) ? parsed.incomes : [],
            expenses: Array.isArray(parsed.expenses) ? parsed.expenses : [],
            repays: Array.isArray(parsed.repays) ? parsed.repays : [],
            savingsGoal: Number(parsed.savingsGoal || 0),
            presets: Array.isArray(parsed.presets) ? parsed.presets : DEFAULT_PRESETS
          };
        }
      } catch (e) {
        console.error(e);
      }
      const todayKey = formatDateKey(new Date());
      return {
        incomes: [
          { id: "inc-1", title: "バイト代（振込予定）", amount: 65000, date: todayKey }
        ],
        expenses: [
          { id: "exp-1", title: "昼食・飲み物", category: "食費", amount: 1200, date: todayKey, paid: true },
          { id: "exp-2", title: "交通費・定期", category: "交通費", amount: 5000, date: todayKey, paid: false }
        ],
        repays: [],
        savingsGoal: 10000,
        presets: DEFAULT_PRESETS
      };
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function formatYen(num) {
      const sign = num < 0 ? "-" : "";
      return sign + "¥" + Math.abs(Math.round(num)).toLocaleString("ja-JP");
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function setTodayLabel() {
      const m = nowObj.getMonth() + 1;
      const d = nowObj.getDate();
      const w = ["日", "月", "火", "水", "木", "金", "土"][nowObj.getDay()];
      document.getElementById("todayLabel").textContent = `${m}/${d}（${w}）`;
      document.getElementById("savingsGoalInput").value = state.savingsGoal || "";
    }

    window.switchTab = function(tabName) {
      document.querySelectorAll(".tab-panel").forEach(p => p.classList.remove("active"));
      document.getElementById(`tab-${tabName}`).classList.add("active");
      document.querySelectorAll(".nav-btn").forEach(b => {
        b.classList.toggle("active", b.dataset.tab === tabName);
      });
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    function daysUntil(dateStr) {
      if (!dateStr) return null;
      const [y, m, d] = dateStr.split("-").map(Number);
      if (!y || !m || !d) return null;
      const target = new Date(y, m - 1, d);
      const base = new Date(nowObj.getFullYear(), nowObj.getMonth(), nowObj.getDate());
      return Math.round((target - base) / (1000 * 60 * 60 * 24));
    }

    function updateToastUI() {
      const toast = document.getElementById("quickToast");
      const undoAllBtn = document.getElementById("toastUndoAllBtn");
      if (recentQuickIds.length === 0) {
        toast.classList.remove("show");
        undoAllBtn.style.display = "none";
        return;
      }
      const lastItem = state.expenses.find(e => e.id === recentQuickIds[recentQuickIds.length - 1]);
      const titleLabel = lastItem ? `${lastItem.title} ${formatYen(lastItem.amount)}` : "項目";
      if (recentQuickIds.length >= 2) {
        document.getElementById("toastText").textContent = `${titleLabel}（連続${recentQuickIds.length}件登録中）`;
        undoAllBtn.style.display = "inline-block";
      } else {
        document.getElementById("toastText").textContent = `${titleLabel} を登録しました`;
        undoAllBtn.style.display = "none";
      }
      toast.classList.add("show");
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        recentQuickIds = [];
        toast.classList.remove("show");
      }, 5000);
    }

    document.getElementById("toastUndoOneBtn").addEventListener("click", () => {
      const targetId = recentQuickIds.pop();
      if (targetId) {
        state.expenses = state.expenses.filter(e => e.id !== targetId);
        render();
      }
      updateToastUI();
    });

    document.getElementById("toastUndoAllBtn").addEventListener("click", () => {
      if (recentQuickIds.length === 0) return;
      const removeSet = new Set(recentQuickIds);
      state.expenses = state.expenses.filter(e => !removeSet.has(e.id));
      recentQuickIds = [];
      render();
      updateToastUI();
    });

    window.triggerQuickPreset = function(presetId) {
      const preset = state.presets.find(p => p.id === presetId);
      if (!preset) return;
      const todayKey = formatDateKey(new Date());
      const newId = "exp-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6);
      state.expenses.push({
        id: newId,
        title: preset.title,
        category: preset.category,
        amount: Number(preset.amount),
        date: todayKey,
        paid: true
      });
      recentQuickIds.push(newId);
      selectedDateStr = todayKey;
      render();
      updateToastUI();
    };

    function renderQuickButtons() {
      const grid = document.getElementById("quickButtonsGrid");
      const manageList = document.getElementById("presetManageList");

      if (!state.presets || state.presets.length === 0) {
        grid.innerHTML = `<div class="empty-msg" style="grid-column:1/-1; padding:6px 0;">「＋ボタン編集」からよく使う支出を登録できます</div>`;
        manageList.innerHTML = `<li class="empty-msg">クイックボタンはまだありません</li>`;
        return;
      }

      grid.innerHTML = state.presets.map(p => `
        <button type="button" class="quick-btn" onclick="triggerQuickPreset('${p.id}')">
          <span class="quick-btn-left">
            <span class="quick-btn-title">${escapeHtml(p.title)}</span>
            <span class="quick-btn-cat">${escapeHtml(p.category)}</span>
          </span>
          <span class="quick-btn-amt">-${formatYen(p.amount)}</span>
        </button>
      `).join("");

      manageList.innerHTML = state.presets.map(p => `
        <li class="item-row">
          <div class="item-left">
            <span class="badge paid">クイック</span>
            <div>
              <div class="item-title">${escapeHtml(p.title)}</div>
              <div class="item-meta">${escapeHtml(p.category)}</div>
            </div>
          </div>
          <div class="item-right">
            <span class="amount">${formatYen(p.amount)}</span>
            <button type="button" class="small danger-outline" onclick="deletePreset('${p.id}')">削除</button>
          </div>
        </li>
      `).join("");
    }

    window.deletePreset = function(id) {
      state.presets = state.presets.filter(p => p.id !== id);
      render();
    };

    function render() {
      const totalIncome = state.incomes.reduce((s, i) => s + Number(i.amount || 0), 0);
      const paidTotal = state.expenses.filter(e => e.paid).reduce((s, e) => s + Number(e.amount || 0), 0);
      const planTotal = state.expenses.filter(e => !e.paid).reduce((s, e) => s + Number(e.amount || 0), 0);
      const unpaidRepayTotal = state.repays.filter(r => !r.paid).reduce((s, r) => s + Number(r.amount || 0), 0);
      const savingsGoal = Math.max(0, Number(state.savingsGoal || 0));

      const freeAvailable = totalIncome - paidTotal - planTotal - unpaidRepayTotal - savingsGoal;
      const freeClamped = Math.max(0, freeAvailable);

      document.getElementById("sumIncome").textContent = formatYen(totalIncome);
      document.getElementById("sumPaid").textContent = formatYen(paidTotal);
      document.getElementById("sumPlan").textContent = formatYen(planTotal);
      document.getElementById("sumSavings").textContent = formatYen(savingsGoal);
      document.getElementById("sumRepay").textContent = formatYen(unpaidRepayTotal);

      const safeEl = document.getElementById("safeAvailableVal");
      const bannerEl = document.getElementById("safeBanner");
      safeEl.textContent = formatYen(freeAvailable);
      safeEl.classList.toggle("over", freeAvailable < 0);
      bannerEl.classList.toggle("over", freeAvailable < 0);

      document.getElementById("centerFree").textContent = formatYen(freeAvailable);
      document.getElementById("centerFree").style.color = freeAvailable < 0 ? "var(--danger)" : "var(--text)";

      document.getElementById("legPaid").textContent = formatYen(paidTotal);
      document.getElementById("legPlan").textContent = formatYen(planTotal);
      document.getElementById("legRepay").textContent = formatYen(unpaidRepayTotal);
      document.getElementById("legSave").textContent = formatYen(savingsGoal);
      document.getElementById("legFree").textContent = freeAvailable < 0 ? `超過 ${formatYen(Math.abs(freeAvailable))}` : formatYen(freeClamped);

      const alertBox = document.getElementById("alertBox");
      const urgentRepays = state.repays.filter(r => {
        if (r.paid) return false;
        const diff = daysUntil(r.dueDate);
        return diff !== null && diff <= 3;
      });

      if (freeAvailable < 0) {
        alertBox.className = "alert-box danger";
        alertBox.textContent = `⚠ 貯金枠・返済予定を含めると ${formatYen(Math.abs(freeAvailable))} オーバーしています！支出予定か貯金枠を見直してください。`;
      } else if (urgentRepays.length > 0) {
        const names = urgentRepays.map(r => `${r.title}（${formatYen(r.amount)}・${r.dueDate}）`).join(" / ");
        alertBox.className = "alert-box warn";
        alertBox.textContent = `⏰ 返済期限が近い予定があります：${names}。自由枠（${formatYen(freeAvailable)}）を確認しましょう。`;
      } else if (totalIncome > 0 && freeAvailable <= totalIncome * 0.1) {
        alertBox.className = "alert-box warn";
        alertBox.textContent = `⚡ 自由に使える枠が残りわずか（${formatYen(freeAvailable)}）です。使いすぎに注意してください。`;
      } else {
        alertBox.className = "alert-box";
        alertBox.textContent = "";
      }

      const totalAllocated = paidTotal + planTotal + unpaidRepayTotal + savingsGoal + freeClamped;
      const base = Math.max(totalIncome, totalAllocated, 1);

      const segments = [
        { el: document.getElementById("segPaid"), val: paidTotal },
        { el: document.getElementById("segPlan"), val: planTotal },
        { el: document.getElementById("segRepay"), val: unpaidRepayTotal },
        { el: document.getElementById("segSave"), val: savingsGoal },
        { el: document.getElementById("segFree"), val: freeClamped }
      ];

      let offset = 0;
      segments.forEach(seg => {
        const len = CIRC * (seg.val / base);
        seg.el.style.strokeDasharray = `${len} ${CIRC}`;
        seg.el.style.strokeDashoffset = `${-offset}`;
        offset += len;
      });

      renderQuickButtons();
      renderCalendar();
      renderSelectedDateDetail();
      renderRepays();
      renderExpenses();
      renderIncomes();
      saveState();
    }

    function renderCalendar() {
      const dowRow = document.getElementById("calDowRow");
      const dows = ["日", "月", "火", "水", "木", "金", "土"];
      dowRow.innerHTML = dows.map((d, idx) =>
        `<div class="cal-dow ${idx === 0 ? "sun" : idx === 6 ? "sat" : ""}">${d}</div>`
      ).join("");

      document.getElementById("calMonthLabel").textContent = `${calYear}年 ${calMonth + 1}月`;

      const firstDay = new Date(calYear, calMonth, 1).getDay();
      const lastDate = new Date(calYear, calMonth + 1, 0).getDate();
      const todayKey = formatDateKey(nowObj);

      const cells = [];
      for (let i = 0; i < firstDay; i++) {
        cells.push(`<div class="cal-day empty"></div>`);
      }

      for (let day = 1; day <= lastDate; day++) {
        const dateKey = `${calYear}-${String(calMonth + 1).padStart(2, "0")}-${String(day).padStart(2, "0")}`;
        const dayExpenses = state.expenses.filter(e => e.date === dateKey);
        const dayPaid = dayExpenses.filter(e => e.paid).reduce((s, e) => s + Number(e.amount || 0), 0);
        const dayPlan = dayExpenses.filter(e => !e.paid).reduce((s, e) => s + Number(e.amount || 0), 0);
        const dayInc = state.incomes.filter(i => i.date === dateKey).reduce((s, i) => s + Number(i.amount || 0), 0);
        const dayRepay = state.repays.filter(r => !r.paid && r.dueDate === dateKey).reduce((s, r) => s + Number(r.amount || 0), 0);

        let tagsHtml = "";
        if (dayPaid > 0) tagsHtml += `<span class="cal-tag paid">済 ¥${dayPaid.toLocaleString("ja-JP")}</span>`;
        if (dayPlan > 0) tagsHtml += `<span class="cal-tag plan">予 ¥${dayPlan.toLocaleString("ja-JP")}</span>`;
        if (dayRepay > 0) tagsHtml += `<span class="cal-tag repay">返 ¥${dayRepay.toLocaleString("ja-JP")}</span>`;
        if (dayInc > 0) tagsHtml += `<span class="cal-tag inc">+¥${dayInc.toLocaleString("ja-JP")}</span>`;

        const classes = ["cal-day"];
        if (dateKey === todayKey) classes.push("today");
        if (dateKey === selectedDateStr) classes.push("selected");

        cells.push(`
          <div class="${classes.join(" ")}" onclick="selectCalendarDate('${dateKey}')">
            <span class="cal-day-num">${day}</span>
            ${tagsHtml}
          </div>
        `);
      }

      document.getElementById("calDaysGrid").innerHTML = cells.join("");
    }

    window.selectCalendarDate = function(dateKey) {
      selectedDateStr = dateKey;
      renderCalendar();
      renderSelectedDateDetail();
    };

    function renderSelectedDateDetail() {
      const labelEl = document.getElementById("selectedDateLabel");
      const listEl = document.getElementById("selectedDateList");

      if (!selectedDateStr) {
        labelEl.textContent = "日付をタップすると予定・支出が見られます";
        listEl.innerHTML = "";
        return;
      }

      labelEl.textContent = `${selectedDateStr} の記録・予定`;
      const rows = [];

      state.incomes.filter(i => i.date === selectedDateStr).forEach(i => {
        rows.push(`
          <li class="item-row">
            <div class="item-left">
              <span class="badge inc">振込予定</span>
              <span class="item-title">${escapeHtml(i.title)}</span>
            </div>
            <div class="item-right">
              <span class="amount" style="color:var(--primary);">+${formatYen(i.amount)}</span>
              <button type="button" class="small danger-outline" onclick="deleteIncome('${i.id}')">削除</button>
            </div>
          </li>
        `);
      });

      state.repays.filter(r => r.dueDate === selectedDateStr).forEach(r => {
        rows.push(`
          <li class="item-row">
            <div class="item-left">
              <span class="badge repay">${r.paid ? "返済済" : "返済期限"}</span>
              <span class="item-title">${escapeHtml(r.title)}</span>
            </div>
            <div class="item-right">
              <span class="amount" style="color:var(--repay);">${formatYen(r.amount)}</span>
              <button type="button" class="small danger-outline" onclick="deleteRepay('${r.id}')">削除</button>
            </div>
          </li>
        `);
      });

      state.expenses.filter(e => e.date === selectedDateStr).forEach(e => {
        rows.push(`
          <li class="item-row">
            <div class="item-left">
              <span class="badge ${e.paid ? "paid" : "plan"}">${e.paid ? "済" : "予定"}</span>
              <div>
                <div class="item-title">${escapeHtml(e.title)}</div>
                <div class="item-meta">${escapeHtml(e.category)}</div>
              </div>
            </div>
            <div class="item-right">
              <span class="amount">${formatYen(e.amount)}</span>
              <button type="button" class="small danger-outline" onclick="deleteExpense('${e.id}')">削除</button>
            </div>
          </li>
        `);
      });

      if (rows.length === 0) {
        listEl.innerHTML = `<li class="empty-msg">この日の登録はありません</li>`;
      } else {
        listEl.innerHTML = rows.join("");
      }
    }

    function renderRepays() {
      const ul = document.getElementById("repayList");
      if (state.repays.length === 0) {
        ul.innerHTML = `<li class="empty-msg">返済予定はありません</li>`;
        return;
      }
      ul.innerHTML = state.repays.map(r => {
        const diff = daysUntil(r.dueDate);
        const diffText = diff === null ? "" : diff < 0 ? `（期限超過 ${Math.abs(diff)}日）` : diff === 0 ? `（今日が期限）` : `（あと${diff}日）`;
        return `
          <li class="item-row">
            <div class="item-left">
              <span class="badge repay">${r.paid ? "返済済" : "未返済"}</span>
              <div>
                <div class="item-title">${escapeHtml(r.title)}</div>
                <div class="item-meta">期限: ${escapeHtml(r.dueDate || "未設定")} ${diffText}</div>
              </div>
            </div>
            <div class="item-right">
              <span class="amount">${formatYen(r.amount)}</span>
              <button type="button" class="small" onclick="toggleRepayPaid('${r.id}')">${r.paid ? "未済へ" : "済へ"}</button>
              <button type="button" class="small danger-outline" onclick="deleteRepay('${r.id}')">削除</button>
            </div>
          </li>
        `;
      }).join("");
    }

    function renderExpenses() {
      const ul = document.getElementById("expenseList");
      const filtered = state.expenses.filter(item => {
        if (currentFilter === "paid") return item.paid;
        if (currentFilter === "plan") return !item.paid;
        return true;
      });
      if (filtered.length === 0) {
        ul.innerHTML = `<li class="empty-msg">該当する項目がありません</li>`;
        return;
      }
      ul.innerHTML = filtered.map(item => `
        <li class="item-row">
          <div class="item-left">
            <span class="badge ${item.paid ? "paid" : "plan"}">${item.paid ? "済" : "予定"}</span>
            <div>
              <div class="item-title">${escapeHtml(item.title)}</div>
              <div class="item-meta">${escapeHtml(item.category)}${item.date ? ` ・ ${escapeHtml(item.date)}` : ""}</div>
            </div>
          </div>
          <div class="item-right">
            <span class="amount">${formatYen(item.amount)}</span>
            <button type="button" class="small" onclick="toggleExpensePaid('${item.id}')">${item.paid ? "予定へ" : "済へ"}</button>
            <button type="button" class="small danger-outline" onclick="deleteExpense('${item.id}')">削除</button>
          </div>
        </li>
      `).join("");
    }

    function renderIncomes() {
      const ul = document.getElementById("incomeList");
      if (state.incomes.length === 0) {
        ul.innerHTML = `<li class="empty-msg">バイト代が登録されていません</li>`;
        return;
      }
      ul.innerHTML = state.incomes.map(item => `
        <li class="item-row">
          <div class="item-left">
            <span class="badge inc">収入</span>
            <div>
              <div class="item-title">${escapeHtml(item.title)}</div>
              ${item.date ? `<div class="item-meta">振込日: ${escapeHtml(item.date)}</div>` : ""}
            </div>
          </div>
          <div class="item-right">
            <span class="amount" style="color:var(--primary);">+${formatYen(item.amount)}</span>
            <button type="button" class="small danger-outline" onclick="deleteIncome('${item.id}')">削除</button>
          </div>
        </li>
      `).join("");
    }

    document.querySelectorAll(".nav-btn").forEach(btn => {
      btn.addEventListener("click", () => switchTab(btn.dataset.tab));
    });

    document.getElementById("prevMonthBtn").addEventListener("click", () => {
      calMonth--;
      if (calMonth < 0) { calMonth = 11; calYear--; }
      renderCalendar();
    });

    document.getElementById("nextMonthBtn").addEventListener("click", () => {
      calMonth++;
      if (calMonth > 11) { calMonth = 0; calYear++; }
      renderCalendar();
    });

    document.getElementById("expenseForm").addEventListener("submit", e => {
      e.preventDefault();
      const title = document.getElementById("expenseTitle").value.trim();
      const amount = Number(document.getElementById("expenseAmount").value);
      const category = document.getElementById("expenseCategory").value;
      const date = document.getElementById("expenseDate").value || selectedDateStr || formatDateKey(nowObj);
      const paid = document.getElementById("expensePaid").checked;
      if (!title || !Number.isFinite(amount) || amount <= 0) return;

      state.expenses.push({
        id: "exp-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        title, category, amount, date, paid
      });
      selectedDateStr = date;
      e.target.reset();
      document.getElementById("expensePaid").checked = true;
      render();
      switchTab("home");
    });

    document.getElementById("quickPresetForm").addEventListener("submit", e => {
      e.preventDefault();
      const title = document.getElementById("presetTitle").value.trim();
      const amount = Number(document.getElementById("presetAmount").value);
      const category = document.getElementById("presetCategory").value;
      if (!title || !Number.isFinite(amount) || amount <= 0) return;

      state.presets.push({
        id: "pre-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        title, amount, category
      });
      e.target.reset();
      render();
    });

    document.getElementById("repayForm").addEventListener("submit", e => {
      e.preventDefault();
      const title = document.getElementById("repayTitle").value.trim();
      const amount = Number(document.getElementById("repayAmount").value);
      const dueDate = document.getElementById("repayDueDate").value;
      if (!title || !Number.isFinite(amount) || amount <= 0 || !dueDate) return;

      state.repays.push({
        id: "rep-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        title, amount, dueDate, paid: false
      });
      selectedDateStr = dueDate;
      e.target.reset();
      render();
      switchTab("home");
    });

    document.getElementById("savingsForm").addEventListener("submit", e => {
      e.preventDefault();
      const val = Math.max(0, Number(document.getElementById("savingsGoalInput").value || 0));
      state.savingsGoal = Number.isFinite(val) ? val : 0;
      render();
      switchTab("home");
    });

    document.getElementById("incomeForm").addEventListener("submit", e => {
      e.preventDefault();
      const title = document.getElementById("incomeTitle").value.trim();
      const amount = Number(document.getElementById("incomeAmount").value);
      const date = document.getElementById("incomeDate").value || formatDateKey(nowObj);
      if (!title || !Number.isFinite(amount) || amount <= 0) return;

      state.incomes.push({
        id: "inc-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        title, amount, date
      });
      selectedDateStr = date;
      e.target.reset();
      render();
      switchTab("home");
    });

    window.toggleExpensePaid = function(id) {
      const item = state.expenses.find(e => e.id === id);
      if (item) { item.paid = !item.paid; render(); }
    };
    window.deleteExpense = function(id) {
      state.expenses = state.expenses.filter(e => e.id !== id);
      recentQuickIds = recentQuickIds.filter(qid => qid !== id);
      render();
      updateToastUI();
    };
    window.toggleRepayPaid = function(id) {
      const item = state.repays.find(r => r.id === id);
      if (item) { item.paid = !item.paid; render(); }
    };
    window.deleteRepay = function(id) {
      state.repays = state.repays.filter(r => r.id !== id);
      render();
    };
    window.deleteIncome = function(id) {
      state.incomes = state.incomes.filter(i => i.id !== id);
      render();
    };

    document.querySelectorAll(".filter-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        currentFilter = btn.dataset.filter;
        document.querySelectorAll(".filter-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        renderExpenses();
      });
    });

    document.getElementById("exportBtn").addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "baito-budget-v3.json";
      a.click();
      URL.revokeObjectURL(url);
    });

    const importFile = document.getElementById("importFile");
    document.getElementById("importBtn").addEventListener("click", () => importFile.click());
    importFile.addEventListener("change", e => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const data = JSON.parse(reader.result);
          if (Array.isArray(data.incomes) && Array.isArray(data.expenses)) {
            state = {
              incomes: data.incomes,
              expenses: data.expenses,
              repays: Array.isArray(data.repays) ? data.repays : [],
              savingsGoal: Number(data.savingsGoal || 0),
              presets: Array.isArray(data.presets) ? data.presets : DEFAULT_PRESETS
            };
            document.getElementById("savingsGoalInput").value = state.savingsGoal || "";
            render();
          } else {
            alert("JSONの形式が正しくありません。");
          }
        } catch {
          alert("ファイルを読み込めませんでした。");
        }
      };
      reader.readAsText(file);
      e.target.value = "";
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      if (!confirm("すべてのデータを消去しますか？")) return;
      state = { incomes: [], expenses: [], repays: [], savingsGoal: 0, presets: DEFAULT_PRESETS };
      document.getElementById("savingsGoalInput").value = "";
      render();
    });

    if ("serviceWorker" in navigator) {
      window.addEventListener("load", () => {
        navigator.serviceWorker.register("./sw.js").catch((err) => {
          console.error("SW registration failed:", err);
        });
      });
    }

    setTodayLabel();
    render();
  </script>
</body>
</html>
