<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DeudasPagas - Control Financiero & Deudas</title>
    <!-- Configuración PWA -->
    <meta name="theme-color" content="#2563eb">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="DeudasPagas">
    
    <style>
        :root {
            --primary: #2563eb;
            --primary-dark: #1d4ed8;
            --success: #16a34a;
            --danger: #dc2626;
            --warning: #d97706;
            --bg: #f8fafc;
            --card-bg: #ffffff;
            --text: #0f172a;
            --text-muted: #64748b;
            --border: #e2e8f0;
            --orange: #f59e0b;
            --rates-bg: #f0f9ff;
            --rates-border: #bae6fd;
            --rate-box-bg: #ffffff;
            --mini-card-bg: #f1f5f9;
            --calc-bg: #f8fafc;

            /* Variables Vista Minimalista */
            --min-bg-color: #f8fafc;
            --min-card-bg: #ffffff;
            --min-text-color: #0f172a;
            --min-text-secondary: #64748b;
            --min-border-color: #e2e8f0;
            --min-accent-green: #059669;
            --min-accent-red: #dc2626;
            --min-accent-blue: #2563eb;
            --min-input-bg: #f1f5f9;
            --min-radius: 12px;
            --min-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
        }

        [data-theme="dark"] {
            --primary: #3b82f6;
            --primary-dark: #60a5fa;
            --success: #22c55e;
            --danger: #ef4444;
            --warning: #f59e0b;
            --bg: #0f172a;
            --card-bg: #1e293b;
            --text: #f1f5f9;
            --text-muted: #94a3b8;
            --border: #334155;
            --orange: #fbbf24;
            --rates-bg: #1e293b;
            --rates-border: #334155;
            --rate-box-bg: #0f172a;
            --mini-card-bg: #334155;
            --calc-bg: #0f172a;

            /* Variables Vista Minimalista Oscuro */
            --min-bg-color: #030712;
            --min-card-bg: #111827;
            --min-text-color: #f9fafb;
            --min-text-secondary: #9ca3af;
            --min-border-color: #1f2937;
            --min-accent-green: #10b981;
            --min-accent-red: #ef4444;
            --min-accent-blue: #3b82f6;
            --min-input-bg: #1f2937;
            --min-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            transition: background-color 0.3s ease, color 0.3s ease;
        }

        #mainAppWrapper {
            padding-bottom: 90px;
        }

        header.main-header {
            background: var(--card-bg);
            padding: 8px 12px;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 1px 3px rgba(0,0,0,0.04);
            transition: background-color 0.3s ease, border-color 0.3s ease;
        }

        .header-brand {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            margin-bottom: 6px;
        }

        .header-brand svg {
            width: 20px;
            height: 20px;
            fill: var(--primary);
        }

        .header-title-container {
            text-align: center;
        }

        .header-title {
            font-size: 0.95rem;
            font-weight: 800;
            color: var(--primary);
            line-height: 1.1;
        }

        .header-subtitle {
            font-size: 0.6rem;
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .header-rates-bar {
            display: grid;
            grid-template-columns: repeat(3, 1fr) repeat(4, auto);
            align-items: center;
            background: var(--rates-bg);
            padding: 4px 6px;
            border-radius: 8px;
            border: 1px solid var(--rates-border);
            gap: 4px;
        }

        .rate-box {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: var(--rate-box-bg);
            padding: 3px;
            border-radius: 6px;
            border: 1px solid var(--border);
        }

        .rate-label {
            font-size: 0.5rem;
            font-weight: 700;
            color: var(--text-muted);
            text-transform: uppercase;
        }

        .rate-value-input {
            width: 100%;
            padding: 1px;
            border: none;
            font-weight: 800;
            font-size: 0.75rem;
            text-align: center;
            color: var(--primary-dark);
            background: transparent;
            outline: none;
        }

        .rate-static-value {
            font-weight: 800;
            font-size: 0.75rem;
            color: var(--primary-dark);
            text-align: center;
            padding: 1px;
        }

        .btn {
            padding: 6px 10px;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
            transition: opacity 0.2s;
            font-size: 0.8rem;
        }

        .btn:active { opacity: 0.8; }
        .btn-primary { background: var(--primary); color: white; }
        .btn-success { background: var(--success); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn-warning { background: var(--warning); color: white; }
        .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }
        .btn-sm { padding: 3px 6px; font-size: 0.75rem; }

        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 14px;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 12px 14px;
            margin-bottom: 12px;
            border: 1px solid var(--border);
            box-shadow: 0 1px 3px rgba(0,0,0,0.03);
            transition: background-color 0.3s ease, border-color 0.3s ease;
        }

        .card.important {
            border-left: 5px solid var(--orange);
            background: var(--card-bg);
        }

        .section-header-title {
            font-size: 0.78rem;
            font-weight: 800;
            color: var(--primary);
            text-transform: uppercase;
            margin: 14px 0 6px 2px;
            letter-spacing: 0.6px;
            border-left: 3px solid var(--primary);
            padding-left: 6px;
        }

        .mini-summary-card {
            background: var(--mini-card-bg);
            border-radius: 8px;
            padding: 8px 12px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.85rem;
            font-weight: 700;
            border: 1px solid var(--border);
        }

        .filter-section-title {
            font-size: 0.65rem;
            font-weight: 700;
            color: var(--text-muted);
            margin-bottom: 3px;
            text-transform: uppercase;
            letter-spacing: 0.3px;
        }

        .filter-bar {
            display: flex;
            gap: 6px;
            overflow-x: auto;
            padding-bottom: 4px;
            margin-bottom: 6px;
            scrollbar-width: none;
        }
        .filter-bar::-webkit-scrollbar { display: none; }

        .filter-btn {
            white-space: nowrap;
            padding: 4px 10px;
            border-radius: 20px;
            border: 1px solid var(--border);
            background: var(--card-bg);
            color: var(--text-muted);
            font-size: 0.72rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .filter-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
            box-shadow: 0 2px 5px rgba(37, 99, 235, 0.2);
        }

        .minimal-filter-box {
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 8px 10px;
            margin-bottom: 10px;
        }

        .dashboard-hero {
            background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 100%);
            color: white;
            border-radius: 16px;
            padding: 16px;
            margin-bottom: 12px;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.15);
        }

        .dashboard-net-label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            opacity: 0.8;
            margin-bottom: 2px;
        }

        .dashboard-net-value {
            font-size: 1.6rem;
            font-weight: 900;
            margin-bottom: 2px;
        }

        .dashboard-net-bs {
            font-size: 0.75rem;
            opacity: 0.85;
            margin-bottom: 12px;
        }

        .dashboard-subgrid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            padding-top: 10px;
        }

        .dashboard-sub-item h4 {
            font-size: 0.65rem;
            text-transform: uppercase;
            opacity: 0.85;
            margin-bottom: 2px;
        }

        .dashboard-sub-item .val {
            font-size: 1rem;
            font-weight: 800;
        }

        .dashboard-sub-item .val-bs {
            font-size: 0.65rem;
            opacity: 0.8;
        }

        .nav-tabs {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: var(--card-bg);
            display: flex;
            justify-content: space-around;
            border-top: 1px solid var(--border);
            padding: 8px 0;
            z-index: 100;
            transition: background-color 0.3s ease, border-color 0.3s ease;
        }

        .tab-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            font-size: 0.65rem;
            color: var(--text-muted);
            cursor: pointer;
            border: none;
            background: none;
            min-width: 45px;
        }

        .tab-item.active { color: var(--primary); font-weight: bold; }
        .tab-item span { font-size: 1.1rem; }

        .form-group { margin-bottom: 8px; }
        .form-group label { display: block; font-size: 0.75rem; font-weight: 600; margin-bottom: 2px; }
        .form-control { width: 100%; padding: 7px 10px; border: 1px solid var(--border); border-radius: 8px; font-size: 0.9rem; background: var(--card-bg); color: var(--text); }

        .date-select-group { display: flex; gap: 4px; }

        .currency-selector { display: flex; gap: 4px; margin-top: 3px; }
        .currency-btn { flex: 1; padding: 4px; border: 1px solid var(--border); background: var(--card-bg); color: var(--text); border-radius: 6px; cursor: pointer; text-align: center; font-weight: 600; font-size: 0.75rem; }
        .currency-btn.active { background: var(--primary); color: white; border-color: var(--primary); }

        .item-list { display: flex; flex-direction: column; gap: 6px; }
        .list-item { border: 1px solid var(--border); border-radius: 8px; padding: 8px 10px; background: var(--card-bg); display: flex; flex-direction: column; gap: 3px; }
        .list-item-header { display: flex; justify-content: space-between; align-items: flex-start; cursor: pointer; }

        .income-item-compact { padding: 6px 8px; font-size: 0.8rem; }

        .badge { padding: 2px 5px; border-radius: 4px; font-size: 0.65rem; font-weight: bold; }
        .badge-pending { background: #fef3c7; color: var(--warning); }
        .badge-paid { background: #dcfce7; color: var(--success); }

        .modal-backdrop {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(0,0,0,0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 200;
            padding: 16px;
        }

        .modal {
            background: var(--card-bg);
            border-radius: 12px;
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            padding: 16px;
            color: var(--text);
            border: 1px solid var(--border);
        }

        .action-row { display: flex; gap: 4px; flex-wrap: wrap; margin-top: 4px; border-top: 1px dashed var(--border); padding-top: 4px; }
        .hidden { display: none !important; }

        .calc-display {
            width: 100%;
            background: var(--calc-bg);
            color: var(--primary-dark);
            font-size: 1.6rem;
            font-family: monospace;
            text-align: right;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 12px;
            box-sizing: border-box;
            border: 1px solid var(--border);
            letter-spacing: 1px;
        }
        .calc-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            grid-template-rows: repeat(5, auto);
            gap: 8px;
        }
        .calc-btn {
            padding: 14px 0;
            font-size: 1.15rem;
            font-weight: 700;
            border-radius: 8px;
            border: 1px solid var(--border);
            background: var(--card-bg);
            color: var(--text);
            cursor: pointer;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;
            user-select: none;
        }
        .calc-btn:active { background: var(--border); }
        .calc-btn.op { background: var(--rates-bg); color: var(--primary); border-color: var(--border); }
        .calc-btn.eq { background: var(--primary); color: white; border-color: var(--primary-dark); grid-row: span 3; }
        .calc-btn.clear { background: #fee2e2; color: var(--danger); border-color: #fca5a5; }
        .calc-btn.zero { grid-column: span 2; }

        .help-icon-btn {
            background: var(--rates-bg);
            border: 1px solid var(--border);
            color: var(--primary);
            border-radius: 50%;
            width: 22px;
            height: 22px;
            font-size: 0.75rem;
            font-weight: bold;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        #toastNotification {
            position: fixed;
            bottom: 75px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: #0f172a;
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 300;
            pointer-events: none;
        }
        #toastNotification.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* =========================================================
           ESTILOS DEL BLOQUE DE CÓDIGO MINIMALISTA
           ========================================================= */
        #minimalViewWrapper {
            background-color: var(--min-bg-color);
            color: var(--min-text-color);
            min-height: 100vh;
            padding: 12px;
            display: flex;
            justify-content: center;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        .min-container {
            width: 100%;
            max-width: 480px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .top-exit-bar {
            background: var(--min-card-bg);
            border: 1px solid var(--min-border-color);
            border-radius: var(--min-radius);
            padding: 8px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: var(--min-shadow);
        }

        .top-actions {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .btn-exit-minimal {
            background: var(--min-input-bg);
            border: 1px solid var(--min-border-color);
            color: var(--min-accent-blue);
            font-size: 10px;
            font-weight: 800;
            padding: 5px 10px;
            border-radius: 6px;
            cursor: pointer;
            text-decoration: none;
        }

        .theme-toggle-btn {
            background: var(--min-input-bg);
            border: 1px solid var(--min-border-color);
            color: var(--min-text-color);
            font-size: 11px;
            font-weight: 800;
            padding: 5px 8px;
            border-radius: 6px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .app-brand {
            font-size: 12px;
            font-weight: 900;
            color: var(--min-text-secondary);
            letter-spacing: 0.8px;
        }

        .min-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--min-card-bg);
            padding: 8px 12px;
            border-radius: var(--min-radius);
            border: 1px solid var(--min-border-color);
            box-shadow: var(--min-shadow);
        }

        .date-selectors {
            display: flex;
            gap: 6px;
            align-items: center;
        }

        .nav-btn {
            background: var(--min-input-bg);
            border: 1px solid var(--min-border-color);
            color: var(--min-accent-blue);
            font-size: 12px;
            font-weight: 900;
            padding: 4px 9px;
            border-radius: 6px;
            cursor: pointer;
        }

        .select-date {
            background: var(--min-input-bg);
            color: var(--min-text-color);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            padding: 5px 8px;
            font-size: 11px;
            font-weight: 900;
        }

        .global-mode-bar {
            background: var(--min-card-bg);
            border: 1px solid var(--min-border-color);
            border-radius: var(--min-radius);
            padding: 8px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 11px;
            font-weight: 900;
            color: var(--min-text-secondary);
            box-shadow: var(--min-shadow);
        }

        .mode-select-mini {
            background: var(--min-input-bg);
            color: var(--min-text-color);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            padding: 5px 8px;
            font-size: 11px;
            font-weight: 800;
            max-width: 170px;
        }

        .summary-mini {
            background: var(--min-card-bg);
            border: 1px solid var(--min-border-color);
            border-radius: var(--min-radius);
            padding: 10px 14px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: var(--min-shadow);
            border-left: 4px solid var(--min-accent-blue);
        }

        .summary-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 2px;
        }

        .summary-label {
            font-size: 9px;
            font-weight: 900;
            color: var(--min-text-secondary);
            letter-spacing: 0.5px;
        }

        .summary-val {
            font-size: 12px;
            font-weight: 900;
        }

        .min-card {
            background: var(--min-card-bg);
            border-radius: var(--min-radius);
            padding: 12px;
            border: 1px solid var(--min-border-color);
            display: flex;
            flex-direction: column;
            gap: 10px;
            box-shadow: var(--min-shadow);
        }

        .min-card.income-card { border-left: 4px solid var(--min-accent-green); }
        .min-card.debt-card { border-left: 4px solid var(--min-accent-red); }

        .section-title {
            font-size: 12px;
            font-weight: 900;
            letter-spacing: 0.5px;
            color: var(--min-text-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .sheet-table {
            width: 100%;
            border-collapse: collapse;
        }

        .sheet-table th {
            font-size: 10px;
            font-weight: 900;
            color: var(--min-text-secondary);
            text-align: left;
            padding-bottom: 6px;
            border-bottom: 2px solid var(--min-border-color);
            letter-spacing: 0.4px;
        }

        .sheet-table td {
            padding: 6px 2px;
            border-bottom: 1px dashed var(--min-border-color);
            vertical-align: middle;
        }

        .sheet-input {
            width: 100%;
            background: var(--min-input-bg);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            padding: 6px 8px;
            color: var(--min-text-color);
            font-size: 12px;
            font-weight: 600;
        }

        .sheet-input:focus {
            outline: none;
            border-color: var(--min-accent-blue);
            box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.15);
        }

        .sheet-input.amount { text-align: right; }

        .currency-select {
            background: var(--min-input-bg);
            color: var(--min-text-color);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            padding: 6px 4px;
            font-size: 11px;
            font-weight: 800;
        }

        .mini-source-select {
            background: var(--min-input-bg);
            color: var(--min-accent-blue);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            padding: 5px 4px;
            font-size: 10px;
            font-weight: 900;
            max-width: 72px;
        }

        tr.is-paid {
            background-color: rgba(16, 185, 129, 0.08);
        }

        tr.is-paid .sheet-input {
            text-decoration: line-through;
            color: var(--min-accent-green);
            font-weight: 800;
            opacity: 0.8;
        }

        .btn-check-icon {
            background: var(--min-input-bg);
            border: 1px solid var(--min-border-color);
            border-radius: 6px;
            color: var(--min-text-secondary);
            font-size: 12px;
            font-weight: 900;
            width: 28px;
            height: 28px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        tr.is-paid .btn-check-icon {
            background: var(--min-accent-green);
            color: #ffffff;
            border-color: var(--min-accent-green);
        }

        .btn-icon {
            background: none;
            border: none;
            color: var(--min-accent-red);
            cursor: pointer;
            font-size: 16px;
            padding: 2px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            opacity: 0.8;
        }

        .btn-icon:hover { opacity: 1; }

        .btn-add {
            background: var(--min-input-bg);
            border: 1px dashed var(--min-border-color);
            color: var(--min-accent-blue);
            border-radius: 8px;
            padding: 8px;
            width: 100%;
            font-size: 11px;
            font-weight: 900;
            cursor: pointer;
            text-align: center;
            margin-top: 4px;
        }

        .btn-add:hover {
            background: rgba(37, 99, 235, 0.05);
            border-color: var(--min-accent-blue);
        }

        .section-total {
            display: flex;
            justify-content: space-between;
            font-size: 11px;
            font-weight: 900;
            color: var(--min-text-secondary);
            padding-top: 6px;
        }

        .positive { color: var(--min-accent-green); }
        .negative { color: var(--min-accent-red); }
    </style>
</head>
<body data-theme="light">

    <div id="toastNotification">📋 ¡Acción completada con éxito!</div>

    <!-- =========================================================
         APLICACIÓN PRINCIPAL
         ========================================================= -->
    <div id="mainAppWrapper">
        <header class="main-header">
            <div class="header-brand">
                <svg viewBox="0 0 24 24">
                    <path d="M21 18v1c0 1.1-.9 2-2 2H5c-1.11 0-2-.9-2-2V5c0-1.1.89-2 2-2h14c1.1 0 2 .9 2 2v1h-9c-1.11 0-2 .9-2 2v8c0 1.1.89 2 2 2h9zm-9-2h10V8H12v8zm4-2.5c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5z"/>
                </svg>
                <div class="header-title-container">
                    <div class="header-title">DeudasPagas</div>
                    <div class="header-subtitle">Control Financiero & Deudas</div>
                </div>
            </div>
            
            <div class="header-rates-bar">
                <div class="rate-box">
                    <span class="rate-label">🇻🇪 1 USD (Bs)</span>
                    <input type="number" id="usdRateInput" step="0.01" class="rate-value-input" onchange="updateRates()">
                </div>
                <div class="rate-box">
                    <span class="rate-label">🇺🇸 Base ($)</span>
                    <div class="rate-static-value">1,00 $</div>
                </div>
                <div class="rate-box">
                    <span class="rate-label">💶 Euros (€)</span>
                    <div class="rate-static-value" id="rateEurDisplay">0,85 €</div>
                </div>
                <button class="btn btn-outline btn-sm" onclick="fetchRateOnline()" title="Sincronizar API" style="padding:4px 6px;">🔄</button>
                <button class="btn btn-outline btn-sm" onclick="enterMinimalDesign()" title="Abrir Bloc Minimalista" style="padding:4px 6px;">📝</button>
                <button class="btn btn-outline btn-sm" onclick="toggleTheme()" id="themeToggleBtn" title="Cambiar Modo Nocturno" style="padding:4px 6px;">🌙</button>
                <button class="help-icon-btn" onclick="openSubModal('currencyHelpModal')" title="Ayuda multimoneda">❓</button>
            </div>
        </header>

        <div class="container">

            <!-- TAB: DASHBOARD -->
            <div id="tab-dashboard" class="tab-content">
                <div style="display:flex; gap:6px; margin-bottom:12px;">
                    <button class="btn btn-primary" style="flex:1; font-size:0.8rem;" onclick="openAddDebtModal()">➕ Registrar Deuda</button>
                    <button class="btn btn-success" style="flex:1; font-size:0.8rem;" onclick="openQuickPayModal()">💳 Registrar Abono</button>
                </div>

                <div class="dashboard-hero">
                    <div class="dashboard-net-label">Balance Neto Disponible</div>
                    <div class="dashboard-net-value" id="dashNet">$0.00</div>
                    <div class="dashboard-net-bs" id="dashNetBs">0.00 Bs</div>
                    
                    <div class="dashboard-subgrid">
                        <div class="dashboard-sub-item">
                            <h4>Total Ingresos</h4>
                            <div class="val" id="dashIncome">$0.00</div>
                            <div class="val-bs" id="dashIncomeBs">0.00 Bs</div>
                        </div>
                        <div class="dashboard-sub-item">
                            <h4>Deudas Pendientes</h4>
                            <div class="val" id="dashDebt">$0.00</div>
                            <div class="val-bs" id="dashDebtBs">0.00 Bs</div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <h3 style="font-size:0.85rem; margin-bottom:8px; color:var(--primary);">📈 Análisis Financiero</h3>
                    
                    <div style="background:var(--calc-bg); padding:8px 10px; border-radius:8px; border:1px solid var(--border); margin-bottom:8px;">
                        <div style="font-size:0.65rem; color:var(--text-muted); text-transform:uppercase;">Estructura de Deudas Pendientes</div>
                        <div style="display:flex; justify-content:space-between; align-items:center; margin-top:2px;">
                            <span id="analysisDebesUSD" style="font-size:0.8rem; font-weight:bold; color:var(--danger);">$0.00</span>
                            <span id="analysisDebesBs" style="font-size:0.8rem; font-weight:800; color:var(--danger);">0.00 Bs</span>
                        </div>
                    </div>

                    <div style="background:var(--calc-bg); padding:8px 10px; border-radius:8px; border:1px solid var(--border); margin-bottom:8px;">
                        <div style="font-size:0.65rem; color:var(--text-muted); text-transform:uppercase;">Progreso General de Pago</div>
                        <div style="display:flex; justify-content:space-between; align-items:center; margin-top:2px; font-size:0.75rem; font-weight:bold;">
                            <span>Devuelto Histórico:</span>
                            <span id="analysisProgressText" style="color:var(--success);">0%</span>
                        </div>
                        <div style="width:100%; background:var(--border); height:6px; border-radius:3px; margin-top:4px; overflow:hidden;">
                            <div id="analysisProgressBar" style="width:0%; background:var(--success); height:100%;"></div>
                        </div>
                    </div>

                    <div style="background:var(--calc-bg); padding:8px 10px; border-radius:8px; border:1px solid var(--border);">
                        <div style="font-size:0.65rem; color:var(--primary-dark); text-transform:uppercase; font-weight:bold;">📅 Progreso Deudas del Mes Actual</div>
                        <div style="display:flex; justify-content:space-between; align-items:center; margin-top:2px; font-size:0.75rem; font-weight:bold;">
                            <span id="monthlyDebtSubtext" style="color:var(--text-muted); font-weight:normal; font-size:0.7rem;">Pagado este mes:</span>
                            <span id="monthlyProgressText" style="color:var(--primary);">0%</span>
                        </div>
                        <div style="width:100%; background:var(--border); height:6px; border-radius:3px; margin-top:4px; overflow:hidden;">
                            <div id="monthlyProgressBar" style="width:0%; background:var(--primary); height:100%;"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- TAB: DEUDAS -->
            <div id="tab-debts" class="tab-content hidden">
                <div class="mini-summary-card">
                    <span>Total Pendiente Deudas:</span>
                    <div style="display:flex; align-items:center; gap:8px;">
                        <span id="miniDebtTotal" style="color:var(--danger);">$0.00</span>
                        <button class="btn btn-outline btn-sm" style="padding:4px 8px;" onclick="copyMonthPendingDebtsSummary()" title="Copiar resumen de deudas pendientes del mes">📋</button>
                    </div>
                </div>

                <div style="margin-bottom: 10px;">
                    <button class="btn btn-primary" style="width:100%;" onclick="openAddDebtModal()">➕ Registrar Nueva Deuda</button>
                </div>

                <div class="minimal-filter-box">
                    <div style="margin-bottom: 6px;">
                        <div class="filter-section-title">🔍 Filtrar por Abono:</div>
                        <div id="cutoffFilterBar" class="filter-bar" style="margin-bottom:0;"></div>
                    </div>
                    <div>
                        <div class="filter-section-title">📅 Período:</div>
                        <div style="display:flex; gap:4px; align-items:center;">
                            <select id="filterMonth" class="form-control" style="padding:4px 6px; font-size:0.75rem;" onchange="renderDebts()">
                                <option value="ALL">Todos los Meses</option>
                                <option value="01">Enero</option><option value="02">Febrero</option><option value="03">Marzo</option>
                                <option value="04">Abril</option><option value="05">Mayo</option><option value="06">Junio</option>
                                <option value="07">Julio</option><option value="08">Agosto</option><option value="09">Septiembre</option>
                                <option value="10">Octubre</option><option value="11">Noviembre</option><option value="12">Diciembre</option>
                            </select>
                            <select id="filterYear" class="form-control" style="padding:4px 6px; font-size:0.75rem; width:80px;" onchange="renderDebts()">
                                <option value="ALL">Año</option>
                            </select>
                            <button class="btn btn-outline btn-sm" onclick="setDashboardCurrentMonth()" style="white-space:nowrap; font-size:0.7rem;">Mes Actual</button>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <h3 style="font-size:0.9rem; margin-bottom:8px;">Lista de Deudas Pendientes</h3>
                    <div id="debtsList" class="item-list"></div>
                </div>
            </div>

            <!-- TAB: INGRESOS -->
            <div id="tab-income" class="tab-content hidden">
                <div class="mini-summary-card">
                    <span>Total Ingresos:</span>
                    <span id="miniIncomeTotal" style="color:var(--success);">$0.00</span>
                </div>

                <div style="display:flex; gap:6px; margin-bottom: 10px;">
                    <button class="btn btn-success" style="width:100%;" onclick="openAddIncomeModal()">➕ Registrar Nuevo Ingreso</button>
                </div>

                <div class="minimal-filter-box">
                    <div class="filter-section-title">📅 Período de Ingresos:</div>
                    <div style="display:flex; gap:4px;">
                        <select id="incomeFilterMonth" class="form-control" style="padding:4px 6px; font-size:0.75rem;" onchange="renderIncome()">
                            <option value="ALL">Todos los Meses</option>
                            <option value="01">Enero</option><option value="02">Febrero</option><option value="03">Marzo</option>
                            <option value="04">Abril</option><option value="05">Mayo</option><option value="06">Junio</option>
                            <option value="07">Julio</option><option value="08">Agosto</option><option value="09">Septiembre</option>
                            <option value="10">Octubre</option><option value="11">Noviembre</option><option value="12">Diciembre</option>
                        </select>
                        <select id="incomeFilterYear" class="form-control" style="padding:4px 6px; font-size:0.75rem; width:85px;" onchange="renderIncome()">
                            <option value="ALL">Todos</option>
                        </select>
                    </div>
                </div>

                <div class="card">
                    <h3 style="font-size:0.9rem; margin-bottom:8px;">Lista de Ingresos</h3>
                    <div id="incomeList" class="item-list"></div>
                </div>
            </div>

            <!-- TAB: CALCULADORA -->
            <div id="tab-calculator" class="tab-content hidden">
                <div class="card" style="max-width:400px; margin:0 auto;">
                    <h3 style="font-size:0.95rem; margin-bottom:10px; color:var(--primary); text-align:center;">🧮 Calculadora Rápida</h3>
                    <input type="text" id="calcDisplayTab" class="calc-display" readonly value="0">
                    <div class="calc-grid">
                        <button class="calc-btn clear" onclick="calcClear('Tab')">C</button>
                        <button class="calc-btn op" onclick="calcAppend('/', 'Tab')">÷</button>
                        <button class="calc-btn op" onclick="calcAppend('*', 'Tab')">×</button>
                        <button class="calc-btn op" onclick="calcAppend('-', 'Tab')">-</button>

                        <button class="calc-btn" onclick="calcAppend('7', 'Tab')">7</button>
                        <button class="calc-btn" onclick="calcAppend('8', 'Tab')">8</button>
                        <button class="calc-btn" onclick="calcAppend('9', 'Tab')">9</button>
                        <button class="calc-btn op" onclick="calcAppend('+', 'Tab')">+</button>

                        <button class="calc-btn" onclick="calcAppend('4', 'Tab')">4</button>
                        <button class="calc-btn" onclick="calcAppend('5', 'Tab')">5</button>
                        <button class="calc-btn" onclick="calcAppend('6', 'Tab')">6</button>
                        <button class="calc-btn eq" onclick="calcCalculate('Tab')">=</button>

                        <button class="calc-btn" onclick="calcAppend('1', 'Tab')">1</button>
                        <button class="calc-btn" onclick="calcAppend('2', 'Tab')">2</button>
                        <button class="calc-btn" onclick="calcAppend('3', 'Tab')">3</button>

                        <button class="calc-btn zero" onclick="calcAppend('0', 'Tab')" style="grid-column: span 2;">0</button>
                        <button class="calc-btn" onclick="calcAppend('.', 'Tab')">.</button>
                    </div>
                </div>
            </div>

            <!-- TAB: MÁS... -->
            <div id="tab-settings" class="tab-content hidden">
                <div class="section-header-title">📝 VISTA ALTERNATIVA</div>
                <div class="card">
                    <button class="btn btn-primary" style="width:100%; justify-content:space-between;" onclick="enterMinimalDesign()">
                        <span>📝 Abrir Bloc Financiero (Estilo Excel)</span> ➡️
                    </button>
                </div>

                <div class="section-header-title">📇 AGENDA Y CONTACTOS</div>
                <div class="card">
                    <button class="btn btn-outline" style="width:100%; justify-content:space-between;" onclick="openSubModal('contactsModal')">
                        <span>📇 Gestionar Contactos de Pago Móvil</span> ➡️
                    </button>
                </div>

                <div class="section-header-title">📜 REGISTROS E HISTORIAL</div>
                <div class="card" style="display:flex; flex-direction:column; gap:6px;">
                    <button class="btn btn-outline" style="justify-content:space-between;" onclick="openSubModal('paidModal')">
                        <span>✅ Ver Deudas Pagadas</span> ➡️
                    </button>
                    <button class="btn btn-outline" style="justify-content:space-between;" onclick="openSubModal('historyModal')">
                        <span>📜 Ver Historial de Pagos</span> ➡️
                    </button>
                </div>

                <div class="section-header-title">📖 GUÍA DE USO Y AYUDA</div>
                <div class="card">
                    <button class="btn btn-outline" style="width:100%; justify-content:space-between;" onclick="openSubModal('instructionsModal')">
                        <span>❓ Manual Paso a Paso e Instrucciones</span> ➡️
                    </button>
                </div>

                <div class="section-header-title">📱 APLICACIÓN Y DISPOSITIVO</div>
                <div class="card" style="display:flex; flex-direction:column; gap:8px;">
                    <button class="btn btn-success" id="installAppBtn" onclick="installPWA()" style="width:100%; font-size:0.85rem; padding:10px;">
                        📲 Instalar DeudasPagas en el Teléfono
                    </button>
                    <div style="font-size:0.75rem; color:var(--text-muted); text-align:center; background:var(--calc-bg); padding:8px; border-radius:6px; border:1px solid var(--border);">
                        💡 <b>Tip para iPhone/Safari:</b> Toca el botón <b>Compartir</b> ↗️ y selecciona <b>"Añadir a la pantalla de inicio"</b>.
                    </div>
                </div>

                <div class="section-header-title">💾 REPORTES Y RESPALDOS</div>
                <div class="card" style="display:flex; flex-direction:column; gap:8px;">
                    <button class="btn btn-primary" onclick="exportCSV()">📥 Descargar Reporte en Excel (CSV)</button>
                    <button class="btn btn-outline" onclick="downloadJSONBackup()">💾 Descargar Respaldo JSON</button>
                    <div style="border-top:1px dashed var(--border); padding-top:8px;">
                        <label class="form-group" style="margin-bottom:0;">
                            <span style="font-size:0.75rem; font-weight:bold;">Restaurar Respaldo JSON:</span>
                            <input type="file" id="backupFile" accept=".json" class="form-control" style="margin-top:4px; font-size:0.75rem;" onchange="restoreJSONBackup(event)">
                        </label>
                    </div>
                </div>
            </div>

        </div>

        <!-- NAV -->
        <nav class="nav-tabs">
            <button class="tab-item active" onclick="switchTab('dashboard', this)"><span>📊</span>Dashboard</button>
            <button class="tab-item" onclick="switchTab('debts', this)"><span>🔴</span>Deudas</button>
            <button class="tab-item" onclick="switchTab('income', this)"><span>🟢</span>Ingresos</button>
            <button class="tab-item" onclick="switchTab('calculator', this)"><span>🧮</span>Calculadora</button>
            <button class="tab-item" onclick="switchTab('settings', this)"><span>⚙️</span>Más...</button>
        </nav>
    </div>

    <!-- =========================================================
         BLOQUE DE CÓDIGO MINIMALISTA (BLOC FINANCIERO)
         ========================================================= -->
    <div id="minimalViewWrapper" class="hidden">
        <div class="min-container">
            <!-- Barra Superior con Botón de Modo Nocturno -->
            <div class="top-exit-bar">
                <span class="app-brand">DEUDASPAGAS</span>
                <div class="top-actions">
                    <button class="theme-toggle-btn" id="theme-btn" onclick="toggleTheme()" title="Cambiar Modo Nocturno">🌙</button>
                    <button class="btn-exit-minimal" onclick="exitMinimalDesign()">Salir minimalista</button>
                </div>
            </div>

            <!-- Período con Botones y Selectores -->
            <div class="min-header">
                <span style="font-size: 10px; font-weight: 900; color: var(--min-text-secondary);">PERÍODO:</span>
                <div class="date-selectors">
                    <button class="nav-btn" onclick="changeMonth(-1)">&lt;</button>
                    <select id="select-month" class="select-date" onchange="onDateSelectChange()">
                        <option value="0">ENE</option>
                        <option value="1">FEB</option>
                        <option value="2">MAR</option>
                        <option value="3">ABR</option>
                        <option value="4">MAY</option>
                        <option value="5">JUN</option>
                        <option value="6">JUL</option>
                        <option value="7">AGO</option>
                        <option value="8">SEP</option>
                        <option value="9">OCT</option>
                        <option value="10">NOV</option>
                        <option value="11">DIC</option>
                    </select>
                    <select id="select-year" class="select-date" onchange="onDateSelectChange()">
                        <option value="2025">2025</option>
                        <option value="2026">2026</option>
                        <option value="2027">2027</option>
                        <option value="2028">2028</option>
                    </select>
                    <button class="nav-btn" onclick="changeMonth(1)">&gt;</button>
                </div>
            </div>

            <!-- Modo Global -->
            <div class="global-mode-bar">
                <span>MODO:</span>
                <div style="display: flex; gap: 6px; align-items: center;">
                    <select id="global-mode-select" class="mode-select-mini" onchange="changeGlobalMode(this.value)">
                        <option value="mensual">Mensual</option>
                        <option value="corte">Por Corte</option>
                    </select>
                    <select id="active-income-filter" class="mode-select-mini" style="display: none;" onchange="renderMinimal()"></select>
                </div>
            </div>

            <!-- Resumen Minimalista Pequeño -->
            <div class="summary-mini">
                <div class="summary-item">
                    <span class="summary-label">INGRESOS</span>
                    <span id="summary-incomes" class="summary-val" style="color: var(--min-accent-green);">$0 | Bs 0</span>
                </div>
                <div class="summary-item">
                    <span class="summary-label">DEUDAS</span>
                    <span id="summary-debts" class="summary-val" style="color: var(--min-accent-red);">$0 | Bs 0</span>
                </div>
                <div class="summary-item">
                    <span class="summary-label">BALANCE</span>
                    <span id="summary-balance" class="summary-val positive">$0 | Bs 0</span>
                </div>
            </div>

            <!-- Tabla de Ingresos -->
            <div class="min-card income-card">
                <div class="section-title">
                    <span>INGRESOS</span>
                    <span id="income-filter-badge" style="font-size: 9px; color: var(--min-accent-blue); font-weight: 800;"></span>
                </div>
                <table class="sheet-table">
                    <thead>
                        <tr>
                            <th style="width: 50%;">CONCEPTO</th>
                            <th style="width: 30%;">MONTO</th>
                            <th style="width: 15%;">MONEDA</th>
                            <th style="width: 5%;"></th>
                        </tr>
                    </thead>
                    <tbody id="incomes-tbody"></tbody>
                </table>
                <button class="btn-add" onclick="addItem('incomes')">+ Ingreso</button>
                <div class="section-total">
                    <span>Total Ingresos:</span>
                    <span id="incomes-totals">$0.00 | Bs. 0,00</span>
                </div>
            </div>

            <!-- Tabla de Deudas -->
            <div class="min-card debt-card">
                <div class="section-title">
                    <span>DEUDAS</span>
                    <span id="debt-filter-badge" style="font-size: 9px; color: var(--min-accent-blue); font-weight: 800;"></span>
                </div>
                <table class="sheet-table">
                    <thead>
                        <tr>
                            <th style="width: 40%;">CONCEPTO</th>
                            <th style="width: 22%;">MONTO</th>
                            <th style="width: 13%;">MONEDA</th>
                            <th style="width: 13%;" class="debt-source-header">CORTE</th>
                            <th style="width: 8%;">LISTO</th>
                            <th style="width: 4%;"></th>
                        </tr>
                    </thead>
                    <tbody id="debts-tbody"></tbody>
                </table>
                <button class="btn-add" onclick="addItem('debts')">+ Deuda</button>
                <div class="section-total">
                    <span>Total Deudas:</span>
                    <span id="debts-totals">$0.00 | Bs. 0,00</span>
                </div>
            </div>
        </div>
    </div>

    <!-- =========================================================
         MODALES DE LA APLICACIÓN PRINCIPAL
         ========================================================= -->
    <div id="currencyHelpModal" class="modal-backdrop">
        <div class="modal" style="max-width:380px;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                <h3 style="font-size:0.95rem; color:var(--primary);">🔱 Guía de Tasa del Día</h3>
                <button class="btn btn-outline btn-sm" onclick="closeSubModal('currencyHelpModal')">✕</button>
            </div>
            <div style="font-size:0.8rem; line-height:1.4; color:var(--text); display:flex; flex-direction:column; gap:8px;">
                <p><b>🇻🇪 1 USD (Bs):</b> Configura cuántos bolívares cuesta exactamente 1 Dólar hoy. Puedes escribirla manualmente o tocar 🔄 para actualizarla.</p>
                <p><b>🇺🇸 Base ($):</b> Unidad base de referencia para tus cálculos en dólares.</p>
                <p><b>💶 Euros (€):</b> Muestra la proporción relativa del euro frente al dólar.</p>
                <p><b>📝 Bloc Minimalista:</b> Toca el ícono de libreta en la barra superior para cambiar al modo tabla rápida tipo Excel.</p>
            </div>
        </div>
    </div>

    <div id="instructionsModal" class="modal-backdrop">
        <div class="modal">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px; border-bottom:1px solid var(--border); padding-bottom:8px;">
                <h3 style="font-size:0.95rem; color:var(--primary);">📖 Manual Paso a Paso & Guía Completa</h3>
                <button class="btn btn-outline btn-sm" onclick="closeSubModal('instructionsModal')">✕</button>
            </div>
            <div style="font-size:0.8rem; line-height:1.45; color:var(--text); display:flex; flex-direction:column; gap:10px;">
                
                <!-- Bloque 1: Qué es cada sección -->
                <div style="background:var(--calc-bg); padding:10px; border-radius:8px; border:1px solid var(--border);">
                    <strong style="color:var(--primary); font-size:0.85rem;">1️⃣ ¿Qué es cada sección de la App?</strong><br><br>
                    • <b>📊 Dashboard:</b> Es tu tablero principal. Muestra tu Balance Neto Disponible (Ingresos menos Deudas Pendientes), equivalentes en Bolívares y barras de progreso de pago.<br>
                    • <b>🔴 Deudas:</b> Lista detallada de todas tus deudas pendientes, fechas de vencimiento, fuente de pago asociada y datos de Pago Móvil.<br>
                    • <b>🟢 Ingresos:</b> Registro de tus entradas de dinero (quincenas, bonos, pagos extras) con fecha de cobro.<br>
                    • <b>🧮 Calculadora:</b> Calculadora rápida integrada para sacar cuentas sin salir de la aplicación.<br>
                    • <b>📝 Bloc Financiero (Modo Minimalista):</b> Vista tipo hoja de cálculo (Excel) para anotar y tachar ingresos y deudas rápidamente por mes o por corte.<br>
                    • <b>⚙️ Más...:</b> Contiene tu agenda de contactos, historial de deudas pagadas, historial de abonos, instalación PWA y respaldos.
                </div>

                <!-- Bloque 2: Cómo usar el Diseño Principal -->
                <div style="background:var(--calc-bg); padding:10px; border-radius:8px; border:1px solid var(--border);">
                    <strong style="color:var(--success); font-size:0.85rem;">2️⃣ Instrucciones: Diseño Principal</strong><br><br>
                    • <b>Configurar la Tasa del Día:</b> En la barra superior escribe el valor del Dólar en Bs o presiona <b>🔄</b> para sincronizarlo automáticamente.<br>
                    • <b>Registrar un Ingreso:</b> Ve a <i>Ingresos ➡️ ➕ Registrar Nuevo Ingreso</i>, coloca el concepto (Ej: Bono, Quincena), monto en $ o Bs y fecha.<br>
                    • <b>Registrar una Deuda:</b> Toca <i>➕ Registrar Deuda</i>, ingresa acreedor, monto, con qué ingreso la vas a pagar y si deseas marca <i>"⚠️ Importante"</i>.<br>
                    • <b>Pago Móvil Inteligente:</b> Dentro de una deuda marca <i>"Añadir datos de Pago Móvil"</i>. Puedes tocar <b>Pegar</b> para que la app detecte teléfono, cédula y banco automáticamente desde un mensaje copiado, o elegirlo desde tu agenda (<b>📇</b>).<br>
                    • <b>Abonar o Pagar:</b> Toca cualquier deuda pendiente para desplegar sus opciones y presiona <b>💳 Pagar</b> (puedes abonar una parte o tocar <i>"Pagar Saldo Completo"</i>).
                </div>

                <!-- Bloque 3: Cómo usar el Bloc Minimalista -->
                <div style="background:var(--calc-bg); padding:10px; border-radius:8px; border:1px solid var(--border);">
                    <strong style="color:var(--primary-dark); font-size:0.85rem;">3️⃣ Instrucciones: Bloc Financiero (📝)</strong><br><br>
                    • <b>Entrar y Salir:</b> Toca el ícono <b>📝</b> arriba a la derecha para abrir el Bloc. Para volver al diseño normal toca <b>"Salir minimalista"</b>. La app recordará automáticamente la última vista que usaste.<br>
                    • <b>Navegar por Período:</b> Usa las flechas <b>&lt; &gt;</b> o los selectores de Mes y Año arriba para cambiar de mes.<br>
                    • <b>Modo Mensual vs. Por Corte:</b><br>
                      - En <b>Mensual</b> ves todos tus ingresos y deudas del mes juntos.<br>
                      - En <b>Por Corte</b> eliges un ingreso específico arriba y tanto la tabla de Ingresos como la de Deudas filtrarán únicamente lo que pertenece a ese corte.<br>
                    • <b>Respaldo "Ingreso General":</b> Si eliminas o cambias el nombre a un ingreso que tenía deudas asociadas, esas deudas <b>no se borran</b>; se mueven automáticamente a <b>"Ingreso General"</b> para que puedas verlas y reasignarlas cuando quieras.<br>
                    • <b>Marcar como Listo (✓):</b> Toca el botón <b>✓</b> al lado de cada deuda para tacharla y enviarla al final de la lista.
                </div>

                <!-- Bloque 4: Respaldos -->
                <div style="background:var(--calc-bg); padding:10px; border-radius:8px; border:1px solid var(--border);">
                    <strong style="color:var(--warning); font-size:0.85rem;">4️⃣ Reportes y Copias de Seguridad</strong><br><br>
                    • Tus datos se guardan localmente en tu teléfono. Te recomendamos ir periódicamente a <i>Más... ➡️ 💾 Descargar Respaldo JSON</i> para guardar una copia de seguridad o descargar tu reporte en Excel (CSV).
                </div>

            </div>
        </div>
    </div>

    <div id="debtModal" class="modal-backdrop">
        <div class="modal">
            <h3 id="debtFormTitle" style="font-size:0.95rem; margin-bottom:10px;">Registrar Nueva Deuda</h3>
            <form id="debtForm" onsubmit="saveDebt(event)">
                <input type="hidden" id="editingDebtId">
                <div class="form-group" style="display:flex; align-items:center; gap:6px; background:var(--calc-bg); padding:6px; border-radius:6px; border:1px solid var(--border);">
                    <input type="checkbox" id="isImportant" style="width:16px; height:16px;">
                    <label for="isImportant" style="margin-bottom:0; cursor:pointer; color:var(--orange); font-weight:bold; font-size:0.8rem;">⚠️ Marcar como Importante</label>
                </div>
                <div class="form-group">
                    <label>Nombre / Persona / Acreedor *</label>
                    <input type="text" id="debtName" class="form-control" required>
                </div>
                <div class="form-group">
                    <label>Concepto / Descripción (Opcional)</label>
                    <input type="text" id="debtConcept" class="form-control">
                </div>
                <div class="form-group">
                    <label>Monto *</label>
                    <input type="number" step="0.01" id="debtAmount" class="form-control" oninput="updateLiveBsConversion()" required>
                    <div style="font-size:0.7rem; color:var(--text-muted); opacity:0.8; margin-top:2px;" id="liveBsConversion">Equivalente: 0.00 $ o Bs</div>
                    <div class="currency-selector">
                        <div class="currency-btn active" onclick="setDebtCurrency('USD', this)">USD ($)</div>
                        <div class="currency-btn" onclick="setDebtCurrency('BS', this)">BS (Bs)</div>
                    </div>
                </div>
                <div class="form-group">
                    <label>¿Con qué pago vas a cancelar? *</label>
                    <select id="debtCutoff" class="form-control" required>
                        <option value="">-- Selecciona fuente o pago --</option>
                    </select>
                </div>
                <div class="form-group">
                    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:2px;">
                        <label style="margin-bottom:0;">Fecha Límite</label>
                        <div style="display:flex; align-items:center; gap:4px; font-size:0.7rem;">
                            <input type="checkbox" id="noDueDate" style="width:12px; height:12px;" onchange="toggleNoDueDate()">
                            <label for="noDueDate" style="margin-bottom:0; cursor:pointer;">Sin vencimiento</label>
                        </div>
                    </div>
                    <div class="date-select-group" id="dueDateSelectsContainer">
                        <select id="debtDay" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                        <select id="debtMonth" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                        <select id="debtYear" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                    </div>
                </div>
                <div class="form-group" style="display:flex; align-items:center; gap:6px; margin-top:6px;">
                    <input type="checkbox" id="hasPaymentMobile" style="width:15px; height:15px;" onchange="togglePmFields()">
                    <label for="hasPaymentMobile" style="margin-bottom:0; cursor:pointer; font-size:0.8rem;">Añadir datos de Pago Móvil</label>
                </div>
                <div id="pmFieldsContainer" class="hidden" style="border:1px solid var(--border); padding:8px; border-radius:6px; margin-bottom:8px;">
                    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:4px;">
                        <span style="font-size:0.7rem; font-weight:bold; color:var(--text-muted);">Asistente Inteligente:</span>
                        <div style="display:flex; gap:4px;">
                            <button type="button" class="btn btn-outline btn-sm" onclick="pastePaymentMobileClipboard('debt')">Pegar</button>
                            <button type="button" class="btn btn-outline btn-sm" onclick="openContactPickerModal()" title="Seleccionar de Contactos">📇</button>
                        </div>
                    </div>
                    <textarea id="pmManualPasteArea" class="form-control" style="font-size:0.75rem; height:45px; margin-bottom:4px; resize:none;" oninput="processManualPasteText(this.value, 'debt')"></textarea>
                    <input type="text" id="pmName" class="form-control" style="margin-bottom:3px; font-size:0.8rem;" placeholder="Nombre Titular">
                    <input type="text" id="pmId" class="form-control" style="margin-bottom:3px; font-size:0.8rem;" placeholder="Cédula / RIF">
                    <input type="text" id="pmPhone" class="form-control" style="margin-bottom:3px; font-size:0.8rem;" placeholder="Teléfono">
                    <div style="display:flex; gap:4px; margin-bottom:6px;">
                        <input type="text" id="pmBank" class="form-control" style="font-size:0.8rem; flex:1;" placeholder="Código Banco">
                        <select id="bankCatalogSelect" class="form-control" style="font-size:0.8rem; width:110px;" onchange="selectBankFromCatalog(this, 'pmBank')">
                            <option value="">Banco...</option>
                        </select>
                    </div>
                    <div style="display:flex; align-items:center; gap:5px; font-size:0.72rem; color:var(--text-muted);">
                        <input type="checkbox" id="autoSaveContact" checked>
                        <label for="autoSaveContact" style="margin-bottom:0;">Guardar en agenda de contactos</label>
                    </div>
                </div>
                <div style="display:flex; gap:6px; margin-top:10px;">
                    <button type="submit" class="btn btn-primary" style="flex:1;" id="debtSubmitBtn">Guardar Deuda</button>
                    <button type="button" class="btn btn-outline" onclick="closeModal('debtModal')">Cancelar</button>
                </div>
            </form>
        </div>
    </div>

    <div id="contactsModal" class="modal-backdrop">
        <div class="modal">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                <h3 style="font-size:0.95rem;">📇 Agenda de Contactos Pago Móvil</h3>
                <button class="btn btn-outline btn-sm" onclick="closeSubModal('contactsModal')">✕</button>
            </div>
            <div style="margin-bottom:10px;">
                <button class="btn btn-success btn-sm" style="width:100%;" onclick="openContactFormModal()">➕ Añadir Nuevo Contacto</button>
            </div>
            <div id="contactsList" class="item-list"></div>
        </div>
    </div>

    <div id="contactFormModal" class="modal-backdrop">
        <div class="modal" style="max-width:400px;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                <h3 id="contactFormTitle" style="font-size:0.9rem;">Nuevo Contacto Pago Móvil</h3>
                <button type="button" class="btn btn-outline btn-sm" onclick="pastePaymentMobileClipboard('contact')">Pegar</button>
            </div>
            <textarea id="contactManualPasteArea" class="form-control" style="font-size:0.75rem; height:45px; margin-bottom:6px; resize:none;" oninput="processManualPasteText(this.value, 'contact')"></textarea>
            <form onsubmit="saveContact(event)">
                <input type="hidden" id="editingContactId">
                <div class="form-group"><label>Nombre del Contacto *</label><input type="text" id="contactName" class="form-control" required></div>
                <div class="form-group"><label>Cédula / RIF *</label><input type="text" id="contactId" class="form-control" required></div>
                <div class="form-group"><label>Teléfono *</label><input type="text" id="contactPhone" class="form-control" required></div>
                <div class="form-group">
                    <label>Banco *</label>
                    <div style="display:flex; gap:4px;">
                        <input type="text" id="contactBank" class="form-control" required style="flex:1;">
                        <select id="contactBankCatalogSelect" class="form-control" style="font-size:0.8rem; width:110px;" onchange="selectBankFromCatalog(this, 'contactBank')">
                            <option value="">Banco...</option>
                        </select>
                    </div>
                </div>
                <div style="display:flex; gap:6px; margin-top:10px;">
                    <button type="submit" class="btn btn-success" style="flex:1;">Guardar Contacto</button>
                    <button type="button" class="btn btn-outline" onclick="closeModal('contactFormModal')">Cancelar</button>
                </div>
            </form>
        </div>
    </div>

    <div id="contactPickerModal" class="modal-backdrop">
        <div class="modal" style="max-width:400px;">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                <h3 style="font-size:0.9rem;">📇 Selecciona un Contacto</h3>
                <button class="btn btn-outline btn-sm" onclick="closeModal('contactPickerModal')">✕</button>
            </div>
            <div id="contactPickerList" class="item-list"></div>
        </div>
    </div>

    <div id="incomeModal" class="modal-backdrop">
        <div class="modal">
            <h3 id="incomeFormTitle" style="font-size:0.95rem; margin-bottom:10px;">Registrar Ingreso / Abono</h3>
            <form id="incomeForm" onsubmit="saveIncome(event)">
                <input type="hidden" id="editingIncomeId">
                <div class="form-group"><label>Concepto / Nombre del Abono *</label><input type="text" id="incConcept" class="form-control" required></div>
                <div class="form-group"><label>Descripción / Detalle (Opcional)</label><input type="text" id="incDesc" class="form-control"></div>
                <div class="form-group">
                    <label>Monto *</label>
                    <input type="number" step="0.01" id="incAmount" class="form-control" required oninput="updateLiveIncConversion()">
                    <div style="font-size:0.7rem; color:var(--text-muted); opacity:0.8; margin-top:2px;" id="liveIncConversion">Equivalente: 0.00 $ o Bs</div>
                    <div class="currency-selector">
                        <div class="currency-btn active" onclick="setIncCurrency('USD', this)">USD ($)</div>
                        <div class="currency-btn" onclick="setIncCurrency('BS', this)">BS (Bs)</div>
                    </div>
                </div>
                <div class="form-group">
                    <label>Fecha de Cobro *</label>
                    <div class="date-select-group">
                        <select id="incDay" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                        <select id="incMonth" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                        <select id="incYear" class="form-control" style="padding:5px; font-size:0.8rem;"></select>
                    </div>
                </div>
                <div style="display:flex; gap:6px; margin-top:10px;">
                    <button type="submit" class="btn btn-success" style="flex:1;" id="incomeSubmitBtn">Guardar Ingreso</button>
                    <button type="button" class="btn btn-outline" onclick="closeModal('incomeModal')">Cancelar</button>
                </div>
            </form>
        </div>
    </div>

    <div id="paidModal" class="modal-backdrop">
        <div class="modal">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                <h3 style="font-size:0.95rem;">✅ Historial de Deudas Pagadas</h3>
                <button class="btn btn-outline btn-sm" onclick="closeSubModal('paidModal')">✕</button>
            </div>
            <div class="filter-section-title">🔍 Filtro Abono:</div>
            <div id="paidCutoffFilterBar" class="filter-bar" style="margin-bottom:6px;"></div>
            <div id="paidDebtsList" class="item-list"></div>
        </div>
    </div>

    <div id="historyModal" class="modal-backdrop">
        <div class="modal">
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                <h3 style="font-size:0.95rem;">📜 Historial de Pagos</h3>
                <button class="btn btn-outline btn-sm" onclick="closeSubModal('historyModal')">✕</button>
            </div>
            <div style="display:flex; justify-content:flex-end; margin-bottom:6px;">
                <button class="btn btn-danger btn-sm" onclick="confirmDeleteAllHistory()">🧹 Limpiar Todo el Historial</button>
            </div>
            <div id="historyList" class="item-list"></div>
        </div>
    </div>

    <div id="payModal" class="modal-backdrop">
        <div class="modal">
            <h3 style="font-size:1rem; margin-bottom:8px;" id="modalDebtTitle">Abonar a Deuda</h3>
            <p style="font-size:0.75rem; color:var(--text-muted); margin-bottom:8px;" id="modalDebtDetails"></p>
            <form onsubmit="processPayment(event)">
                <input type="hidden" id="modalDebtId">
                <div class="form-group" id="quickDebtSelectContainer">
                    <label>Selecciona la Deuda Pendiente *</label>
                    <select id="quickPayDebtSelect" class="form-control" required onchange="onQuickDebtSelected()">
                        <option value="">-- Selecciona una deuda --</option>
                    </select>
                </div>
                <div class="form-group"><label>1. Moneda del Pago *</label><select id="payCurrency" class="form-control"><option value="USD">USD ($)</option><option value="BS">VES (Bs)</option></select></div>
                <div class="form-group">
                    <label>2. Monto a Pagar *</label>
                    <input type="number" step="0.01" id="payAmount" class="form-control" required>
                    <button type="button" class="btn btn-outline btn-sm" style="margin-top:2px;" onclick="fillFullPayment()">Pagar Saldo Completo</button>
                </div>
                <div class="form-group"><label>Número de Referencia / Comprobante</label><input type="text" id="payRef" class="form-control"></div>
                <div class="action-row" style="margin-top:10px; border:none;">
                    <button type="submit" class="btn btn-success" style="flex:1;">Registrar Pago</button>
                    <button type="button" class="btn btn-outline" style="flex:1;" onclick="closeModal('payModal')">Cancelar</button>
                </div>
            </form>
        </div>
    </div>

    <div id="confirmModal" class="modal-backdrop">
        <div class="modal" style="max-width:300px; text-align:center;">
            <h3 style="font-size:0.95rem; margin-bottom:6px;">⚠️ Confirmar Acción</h3>
            <p id="confirmModalText" style="font-size:0.8rem; color:var(--text-muted); margin-bottom:10px;"></p>
            <div style="display:flex; gap:6px;">
                <button id="confirmModalYesBtn" class="btn btn-danger" style="flex:1;">Confirmar</button>
                <button onclick="closeConfirmModal()" class="btn btn-outline" style="flex:1;">Cancelar</button>
            </div>
        </div>
    </div>

<script>
    /* =========================================================
       LÓGICA DE LA APLICACIÓN PRINCIPAL
       ========================================================= */
    let state = {
        rateUSD: parseFloat(localStorage.getItem('app_rate_usd')) || 901.00,
        rateEUR: parseFloat(localStorage.getItem('app_rate_eur')) || 0.85,
        theme: localStorage.getItem('app_theme') || localStorage.getItem('deudasPagasTheme') || 'light',
        cutoffFilter: 'Todos',
        paidCutoffFilter: 'Todos',
        debts: JSON.parse(localStorage.getItem('app_debts')) || [],
        incomes: JSON.parse(localStorage.getItem('app_incomes')) || [],
        history: JSON.parse(localStorage.getItem('app_history')) || [],
        contacts: JSON.parse(localStorage.getItem('app_contacts')) || []
    };

    let selectedDebtCurrency = 'USD';
    let selectedIncCurrency = 'USD';
    let deferredPrompt = null;
    let calcValTab = '0';

    function calcAppend(val, suffix = 'Tab') {
        let currentVal = suffix === 'Tab' ? calcValTab : '0';
        if (currentVal === '0' && val !== '.') currentVal = val;
        else currentVal += val;
        if (suffix === 'Tab') calcValTab = currentVal;
        const displayEl = document.getElementById('calcDisplay' + suffix);
        if (displayEl) displayEl.value = currentVal;
    }

    function calcClear(suffix = 'Tab') {
        if (suffix === 'Tab') calcValTab = '0';
        const displayEl = document.getElementById('calcDisplay' + suffix);
        if (displayEl) displayEl.value = '0';
    }

    function calcCalculate(suffix = 'Tab') {
        try {
            let currentVal = suffix === 'Tab' ? calcValTab : '0';
            let res = String(eval(currentVal));
            if (suffix === 'Tab') calcValTab = res;
            const displayEl = document.getElementById('calcDisplay' + suffix);
            if (displayEl) displayEl.value = res;
        } catch (e) {
            const displayEl = document.getElementById('calcDisplay' + suffix);
            if (displayEl) displayEl.value = 'Error';
            if (suffix === 'Tab') calcValTab = '0';
        }
    }

    const banksListCatalog = [
        { code: "0102", name: "Banco de Venezuela" }, { code: "0105", name: "Banco Mercantil" },
        { code: "0108", name: "Banco Provincial" }, { code: "0114", name: "Bancaribe" },
        { code: "0115", name: "Banco Exterior" }, { code: "0128", name: "Banco Caroní" },
        { code: "0134", name: "Banesco" }, { code: "0138", name: "Banco Sofitasa" },
        { code: "0151", name: "Fondo Común (BFC)" }, { code: "0156", name: "100% Banco" },
        { code: "0157", name: "Del Sur" }, { code: "0163", name: "Banco del Tesoro" },
        { code: "0166", name: "Banco Agrícola" }, { code: "0168", name: "Bancrecer" },
        { code: "0171", name: "Banco Activo" }, { code: "0172", name: "Bancamiga" },
        { code: "0174", name: "Banplus" }, { code: "0175", name: "Banco Bicentenario" },
        { code: "0177", name: "Banfanb" }, { code: "0191", name: "Banco Nacional de Crédito (BNC)" }
    ];

    const monthsList = ["Enero", "Febrero", "Marzo", "Abril", "Mayo", "Junio", "Julio", "Agosto", "Septiembre", "Octubre", "Noviembre", "Diciembre"];

    window.addEventListener('beforeinstallprompt', (e) => {
        e.preventDefault();
        deferredPrompt = e;
        const installBtn = document.getElementById('installAppBtn');
        if (installBtn) installBtn.style.display = 'block';
    });

    function installPWA() {
        if (deferredPrompt) {
            deferredPrompt.prompt();
            deferredPrompt.userChoice.then(() => { deferredPrompt = null; });
        } else {
            alert('Para instalar:\n\n📱 Android: Menú del navegador ➡️ "Instalar aplicación" o "Agregar a pantalla principal".\n\n🍎 iPhone: Botón Compartir ↗️ ➡️ "Añadir a la pantalla de inicio".');
        }
    }

    document.addEventListener('DOMContentLoaded', () => {
        applyTheme(state.theme);
        const usdInput = document.getElementById('usdRateInput');
        if (usdInput) usdInput.value = state.rateUSD;
        updateRatesUI();
        populateDateSelects('debtDay', 'debtMonth', 'debtYear');
        populateDateSelects('incDay', 'incMonth', 'incYear');
        populateFilterYears();
        populateBankCatalogSelects();
        renderAll();
        renderMinimal();

        const lastView = localStorage.getItem('deudasPagasLastView');
        if (lastView === 'minimal') {
            enterMinimalDesign();
        }
    });

    function applyTheme(theme) {
        state.theme = theme;
        document.body.setAttribute('data-theme', theme);
        localStorage.setItem('app_theme', theme);
        localStorage.setItem('deudasPagasTheme', theme);
        const icon = theme === 'dark' ? '☀️' : '🌙';
        const themeBtnMain = document.getElementById('themeToggleBtn');
        const themeBtnMin = document.getElementById('theme-btn');
        if (themeBtnMain) themeBtnMain.innerText = icon;
        if (themeBtnMin) themeBtnMin.innerText = icon;
    }

    function toggleTheme() {
        applyTheme(state.theme === 'dark' ? 'light' : 'dark');
    }

    /* Alternancia entre App Principal y Vista Minimalista con memoria */
    function enterMinimalDesign() {
        document.getElementById('mainAppWrapper').classList.add('hidden');
        document.getElementById('minimalViewWrapper').classList.remove('hidden');
        localStorage.setItem('deudasPagasLastView', 'minimal');
        renderMinimal();
    }

    function exitMinimalDesign() {
        document.getElementById('minimalViewWrapper').classList.add('hidden');
        document.getElementById('mainAppWrapper').classList.remove('hidden');
        localStorage.setItem('deudasPagasLastView', 'main');
    }

    function populateBankCatalogSelects() {
        ['bankCatalogSelect', 'contactBankCatalogSelect'].forEach(id => {
            const select = document.getElementById(id);
            if (!select) return;
            select.innerHTML = '<option value="">Banco...</option>';
            banksListCatalog.forEach(b => {
                const opt = document.createElement('option');
                opt.value = b.code;
                opt.innerText = `${b.code} - ${b.name}`;
                select.appendChild(opt);
            });
        });
    }

    function selectBankFromCatalog(sel, targetInputId) {
        if (sel && sel.value) {
            const target = document.getElementById(targetInputId);
            if (target) target.value = sel.value;
        }
    }

    function populateFilterYears() {
        const currentYear = new Date().getFullYear();
        ['filterYear', 'incomeFilterYear'].forEach(id => {
            const yearSelect = document.getElementById(id);
            if (!yearSelect) return;
            const currentVal = yearSelect.value;
            yearSelect.innerHTML = `<option value="ALL">${id === 'filterYear' ? 'Año' : 'Todos'}</option>`;
            for (let y = currentYear - 1; y <= currentYear + 2; y++) {
                const opt = document.createElement('option');
                opt.value = y.toString();
                opt.innerText = y.toString();
                yearSelect.appendChild(opt);
            }
            yearSelect.value = currentVal;
        });
    }

    function setDashboardCurrentMonth() {
        const now = new Date();
        const m = (now.getMonth() + 1).toString().padStart(2, '0');
        const y = now.getFullYear().toString();
        const fMonth = document.getElementById('filterMonth');
        const fYear = document.getElementById('filterYear');
        if (fMonth) fMonth.value = m;
        if (fYear) fYear.value = y;
        renderDebts();
    }

    function populateDateSelects(dayId, monthId, yearId) {
        const daySelect = document.getElementById(dayId);
        const monthSelect = document.getElementById(monthId);
        const yearSelect = document.getElementById(yearId);
        if (!daySelect || !monthSelect || !yearSelect) return;
        daySelect.innerHTML = ''; monthSelect.innerHTML = ''; yearSelect.innerHTML = '';
        const now = new Date();
        const currentDay = now.getDate();
        const currentMonth = now.getMonth();
        const currentYear = now.getFullYear();

        for (let i = 1; i <= 31; i++) {
            const opt = document.createElement('option');
            opt.value = i < 10 ? '0' + i : i.toString();
            opt.innerText = i.toString();
            if (i === currentDay) opt.selected = true;
            daySelect.appendChild(opt);
        }
        monthsList.forEach((m, idx) => {
            const opt = document.createElement('option');
            const mVal = idx + 1;
            opt.value = mVal < 10 ? '0' + mVal : mVal.toString();
            opt.innerText = m;
            if (idx === currentMonth) opt.selected = true;
            monthSelect.appendChild(opt);
        });
        for (let y = currentYear - 1; y <= currentYear + 2; y++) {
            const opt = document.createElement('option');
            opt.value = y.toString();
            opt.innerText = y.toString();
            if (y === currentYear) opt.selected = true;
            yearSelect.appendChild(opt);
        }
    }

    function toggleNoDueDate() {
        const noDue = document.getElementById('noDueDate');
        const container = document.getElementById('dueDateSelectsContainer');
        if (noDue && container) {
            if (noDue.checked) container.classList.add('hidden');
            else container.classList.remove('hidden');
        }
    }

    function getDateString(dayId, monthId, yearId) {
        const noDue = document.getElementById('noDueDate');
        if (noDue && noDue.checked) return '';
        const dEl = document.getElementById(dayId);
        const mEl = document.getElementById(monthId);
        const yEl = document.getElementById(yearId);
        if (!dEl || !mEl || !yEl) return '';
        return `${yEl.value}-${mEl.value}-${dEl.value}`;
    }

    function setDateSelects(dateStr, dayId, monthId, yearId) {
        const noDue = document.getElementById('noDueDate');
        if (!dateStr) {
            if (noDue) { noDue.checked = true; toggleNoDueDate(); }
            return;
        }
        if (noDue) { noDue.checked = false; toggleNoDueDate(); }
        const parts = dateStr.split('-');
        if (parts.length === 3) {
            const yEl = document.getElementById(yearId);
            const mEl = document.getElementById(monthId);
            const dEl = document.getElementById(dayId);
            if (yEl) yEl.value = parts[0];
            if (mEl) mEl.value = parts[1];
            if (dEl) dEl.value = parts[2];
        }
    }

    function saveState() {
        localStorage.setItem('app_rate_usd', state.rateUSD.toString());
        localStorage.setItem('app_rate_eur', state.rateEUR.toString());
        localStorage.setItem('app_debts', JSON.stringify(state.debts));
        localStorage.setItem('app_incomes', JSON.stringify(state.incomes));
        localStorage.setItem('app_history', JSON.stringify(state.history));
        localStorage.setItem('app_contacts', JSON.stringify(state.contacts));
        renderAll();
    }

    function updateRates() {
        const usdInput = document.getElementById('usdRateInput');
        const usdVal = usdInput ? parseFloat(usdInput.value) || 0 : 0;
        if (usdVal > 0) state.rateUSD = usdVal;
        saveState();
        updateRatesUI();
        renderAll();
    }

    function updateRatesUI() {
        const usdInput = document.getElementById('usdRateInput');
        if (usdInput) usdInput.value = state.rateUSD.toString();
        const eurDisp = document.getElementById('rateEurDisplay');
        if (eurDisp) eurDisp.innerText = `${state.rateEUR.toLocaleString('es-VE', {minimumFractionDigits: 2, maximumFractionDigits: 2})} €`;
    }

    async function fetchRateOnline() {
        try {
            const res = await fetch('https://open.er-api.com/v6/latest/USD');
            const data = await res.json();
            if (data && data.rates && data.rates.VES) {
                state.rateUSD = parseFloat(data.rates.VES.toFixed(2));
                if (data.rates.EUR) state.rateEUR = parseFloat(data.rates.EUR.toFixed(2));
                saveState();
                updateRatesUI();
                renderAll();
                showToast('¡Tasa sincronizada con éxito!');
            }
        } catch (e) { alert('No se pudo conectar a la API.'); }
    }

    function showToast(message) {
        const toast = document.getElementById('toastNotification');
        if (!toast) return;
        toast.innerText = message;
        toast.classList.add('show');
        setTimeout(() => { toast.classList.remove('show'); }, 2500);
    }

    function switchTab(tabId, btn) {
        document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
        document.querySelectorAll('.tab-item').forEach(el => el.classList.remove('active'));
        const targetTab = document.getElementById(`tab-${tabId}`);
        if (targetTab) targetTab.classList.remove('hidden');
        if (btn) btn.classList.add('active');
    }

    function openSubModal(modalId) {
        const modal = document.getElementById(modalId);
        if (modal) modal.style.display = 'flex';
        renderPaidDebts(); renderHistory(); renderContactsList();
    }

    function closeSubModal(modalId) { document.getElementById(modalId).style.display = 'none'; }
    function openModal(modalId) { document.getElementById(modalId).style.display = 'flex'; }
    function closeModal(modalId) { document.getElementById(modalId).style.display = 'none'; }

    function openAddDebtModal() {
        document.getElementById('debtForm').reset();
        document.getElementById('editingDebtId').value = '';
        document.getElementById('debtFormTitle').innerText = 'Registrar Nueva Deuda';
        document.getElementById('debtSubmitBtn').innerText = 'Guardar Deuda';
        document.getElementById('pmFieldsContainer').classList.add('hidden');
        document.getElementById('noDueDate').checked = false;
        toggleNoDueDate();
        populateDateSelects('debtDay', 'debtMonth', 'debtYear');
        updateCutoffDropdown();
        selectedDebtCurrency = 'USD';
        updateLiveBsConversion();
        openModal('debtModal');
    }

    function openAddIncomeModal() {
        document.getElementById('incomeForm').reset();
        document.getElementById('editingIncomeId').value = '';
        document.getElementById('incomeFormTitle').innerText = 'Registrar Ingreso / Abono';
        document.getElementById('incomeSubmitBtn').innerText = 'Guardar Ingreso';
        populateDateSelects('incDay', 'incMonth', 'incYear');
        selectedIncCurrency = 'USD';
        updateLiveIncConversion();
        openModal('incomeModal');
    }

    function openContactFormModal() {
        document.getElementById('contactFormModal').style.display = 'flex';
        document.getElementById('editingContactId').value = '';
        document.getElementById('contactFormTitle').innerText = 'Nuevo Contacto Pago Móvil';
        ['contactName', 'contactId', 'contactPhone', 'contactBank', 'contactManualPasteArea'].forEach(id => {
            const el = document.getElementById(id);
            if (el) el.value = '';
        });
    }

    function openContactPickerModal() {
        const container = document.getElementById('contactPickerList');
        if (!container) return;
        container.innerHTML = '';
        if (state.contacts.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">No hay contactos guardados.</p>';
        } else {
            state.contacts.forEach(c => {
                const div = document.createElement('div');
                div.className = 'list-item';
                div.style.cursor = 'pointer';
                div.innerHTML = `<div style="display:flex; justify-content:space-between; align-items:center;"><strong>📇 ${c.name}</strong><span style="font-size:0.75rem; color:var(--primary); font-weight:bold;">Seleccionar ➡️</span></div><div style="font-size:0.7rem; color:var(--text-muted);">CI/RIF: ${c.id} | Tel: ${c.phone} | Banco: ${c.bank}</div>`;
                div.onclick = () => {
                    document.getElementById('pmName').value = c.name;
                    document.getElementById('pmId').value = c.id;
                    document.getElementById('pmPhone').value = c.phone;
                    document.getElementById('pmBank').value = c.bank;
                    closeModal('contactPickerModal');
                };
                container.appendChild(div);
            });
        }
        openModal('contactPickerModal');
    }

    function checkDuplicateContact(name, id, bank) {
        return state.contacts.find(c => c.id.toLowerCase() === id.toLowerCase() && c.bank === bank && c.name.toLowerCase() === name.toLowerCase());
    }

    function saveContact(e) {
        e.preventDefault();
        const editingId = document.getElementById('editingContactId').value;
        const name = document.getElementById('contactName').value.trim();
        const id = document.getElementById('contactId').value.trim();
        const phone = document.getElementById('contactPhone').value.trim();
        const bank = document.getElementById('contactBank').value.trim();

        const duplicate = checkDuplicateContact(name, id, bank);
        if (duplicate && duplicate.id_contact !== editingId) {
            if (!confirm(`El contacto "${name}" ya existe. ¿Deseas continuar?`)) return;
        }

        if (editingId) {
            const contact = state.contacts.find(c => c.id_contact === editingId);
            if (contact) { contact.name = name; contact.id = id; contact.phone = phone; contact.bank = bank; }
        } else if (duplicate) {
            duplicate.name = name; duplicate.phone = phone;
        } else {
            state.contacts.push({ id_contact: 'contact_' + Date.now(), name, id, phone, bank });
        }
        saveState();
        closeModal('contactFormModal');
        renderContactsList();
        showToast('Contacto guardado con éxito.');
    }

    function editContact(idContact) {
        const c = state.contacts.find(x => x.id_contact === idContact);
        if (!c) return;
        document.getElementById('editingContactId').value = c.id_contact;
        document.getElementById('contactFormTitle').innerText = 'Editar Contacto';
        document.getElementById('contactName').value = c.name;
        document.getElementById('contactId').value = c.id;
        document.getElementById('contactPhone').value = c.phone;
        document.getElementById('contactBank').value = c.bank;
        openModal('contactFormModal');
    }

    function renderContactsList() {
        const container = document.getElementById('contactsList');
        if (!container) return;
        container.innerHTML = '';
        if (state.contacts.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">No hay contactos.</p>';
            return;
        }
        state.contacts.forEach(c => {
            const div = document.createElement('div');
            div.className = 'list-item';
            div.innerHTML = `<div class="list-item-header"><div><strong>📇 ${c.name}</strong><div style="font-size:0.7rem; color:var(--text-muted);">CI: ${c.id} | Tel: ${c.phone} | Banco: ${c.bank}</div></div></div><div class="action-row" style="display:flex; justify-content:flex-end; gap:4px;"><button class="btn btn-warning btn-sm" onclick="editContact('${c.id_contact}')">✏️ Editar</button><button class="btn btn-danger btn-sm" onclick="confirmDelete('contact', '${c.id_contact}', '${c.name}')">🗑️ Borrar</button></div>`;
            container.appendChild(div);
        });
    }

    function setCutoffFilter(cutoff, btn) {
        state.cutoffFilter = cutoff;
        if (btn && btn.parentElement) {
            btn.parentElement.querySelectorAll('.filter-btn').forEach(el => el.classList.remove('active'));
            btn.classList.add('active');
        }
        renderDebts();
    }

    function setPaidCutoffFilter(cutoff, btn) {
        state.paidCutoffFilter = cutoff;
        if (btn && btn.parentElement) {
            btn.parentElement.querySelectorAll('.filter-btn').forEach(el => el.classList.remove('active'));
            btn.classList.add('active');
        }
        renderPaidDebts();
    }

    function togglePmFields() {
        const pmCheck = document.getElementById('hasPaymentMobile');
        const container = document.getElementById('pmFieldsContainer');
        if (pmCheck && container) {
            if (pmCheck.checked) container.classList.remove('hidden');
            else container.classList.add('hidden');
        }
    }

    function convertToUSD(amount, currency) {
        if (currency === 'USD') return amount;
        if (currency === 'BS') return state.rateUSD > 0 ? amount / state.rateUSD : amount;
        return amount;
    }

    function convertFromUSD(amountUSD, targetCurrency) {
        if (targetCurrency === 'USD') return amountUSD;
        if (targetCurrency === 'BS') return amountUSD * state.rateUSD;
        return amountUSD;
    }

    function updateLiveBsConversion() {
        const amtInput = document.getElementById('debtAmount');
        const convEl = document.getElementById('liveBsConversion');
        if (!amtInput || !convEl) return;
        const val = parseFloat(amtInput.value) || 0;
        if (selectedDebtCurrency === 'USD') {
            const bsVal = val * state.rateUSD;
            convEl.innerText = `Equivalente: ${bsVal.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} Bs`;
        } else {
            const usdVal = state.rateUSD > 0 ? val / state.rateUSD : 0;
            convEl.innerText = `Equivalente: $ ${usdVal.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
        }
    }

    function updateLiveIncConversion() {
        const incInput = document.getElementById('incAmount');
        const convEl = document.getElementById('liveIncConversion');
        if (!incInput || !convEl) return;
        const val = parseFloat(incInput.value) || 0;
        if (selectedIncCurrency === 'USD') {
            const bsVal = val * state.rateUSD;
            convEl.innerText = `Equivalente: ${bsVal.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} Bs`;
        } else {
            const usdVal = state.rateUSD > 0 ? val / state.rateUSD : 0;
            convEl.innerText = `Equivalente: $ ${usdVal.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
        }
    }

    function setDebtCurrency(curr, btn) {
        selectedDebtCurrency = curr;
        if (btn && btn.parentElement) {
            btn.parentElement.querySelectorAll('.currency-btn').forEach(el => el.classList.remove('active'));
            btn.classList.add('active');
        }
        updateLiveBsConversion();
    }

    function setIncCurrency(curr, btn) {
        selectedIncCurrency = curr;
        if (btn && btn.parentElement) {
            btn.parentElement.querySelectorAll('.currency-btn').forEach(el => el.classList.remove('active'));
            btn.classList.add('active');
        }
        updateLiveIncConversion();
    }

    function processManualPasteText(text, targetType) {
        if (!text) return;
        const matchPhone = text.match(/(0414|0422|0416|0412|0424|0426)\d{7}/);
        const matchBank = text.match(/\b\d{4}\b/);
        const matchId = text.match(/\b([VVEJGP])?\d{7,9}\b/i);
        const matchAmount = text.match(/\d+[\.,]\d{2}/);

        if (targetType === 'debt') {
            if (matchPhone) document.getElementById('pmPhone').value = matchPhone[0];
            if (matchBank) document.getElementById('pmBank').value = matchBank[0];
            if (matchId) document.getElementById('pmId').value = matchId[0];
            if (matchAmount) {
                document.getElementById('debtAmount').value = matchAmount[0].replace(',', '.');
                updateLiveBsConversion();
            }
        } else if (targetType === 'contact') {
            if (matchPhone) document.getElementById('contactPhone').value = matchPhone[0];
            if (matchBank) document.getElementById('contactBank').value = matchBank[0];
            if (matchId) document.getElementById('contactId').value = matchId[0];
        }
    }

    async function pastePaymentMobileClipboard(targetType) {
        try {
            const text = await navigator.clipboard.readText();
            if (!text) { showToast('Portapapeles vacío.'); return; }
            if (targetType === 'debt') document.getElementById('pmManualPasteArea').value = text;
            else document.getElementById('contactManualPasteArea').value = text;
            processManualPasteText(text, targetType);
            showToast('Datos pegados con éxito.');
        } catch (err) { showToast('Pega el texto manualmente.'); }
    }

    function toggleDetails(id) {
        document.getElementById('details_' + id).classList.toggle('hidden');
    }

    function formatCurr(amountUSD) {
        return `$ ${amountUSD.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
    }

    function formatBs(amountUSD) {
        const val = amountUSD * state.rateUSD;
        return `${val.toLocaleString('es-VE', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} Bs`;
    }

    function renderAll() {
        updateCutoffDropdown();
        updateCutoffFilters();
        renderDashboard();
        renderDebts();
        renderPaidDebts();
        renderIncome();
        renderHistory();
        renderContactsList();
        renderMiniTotals();
        renderFinancialAnalysis();
        updateRatesUI();
    }

    function renderMiniTotals() {
        const totalDebtUSD = state.debts.filter(d => (d.totalUSD - d.paidUSD) > 0).reduce((acc, d) => acc + (d.totalUSD - d.paidUSD), 0);
        const totalIncomeUSD = state.incomes.reduce((acc, i) => acc + i.amountUSD, 0);
        document.getElementById('miniDebtTotal').innerText = formatCurr(totalDebtUSD);
        document.getElementById('miniIncomeTotal').innerText = formatCurr(totalIncomeUSD);
    }

    function renderFinancialAnalysis() {
        const totalDebtUSD = state.debts.reduce((acc, d) => acc + d.totalUSD, 0);
        const totalPaidUSD = state.debts.reduce((acc, d) => acc + d.paidUSD, 0);
        const pendingDebtUSD = totalDebtUSD - totalPaidUSD;

        document.getElementById('analysisDebesUSD').innerText = formatCurr(pendingDebtUSD);
        document.getElementById('analysisDebesBs').innerText = formatBs(pendingDebtUSD);

        let progressPercent = totalDebtUSD > 0 ? Math.round((totalPaidUSD / totalDebtUSD) * 100) : 0;
        document.getElementById('analysisProgressText').innerText = `${progressPercent}%`;
        document.getElementById('analysisProgressBar').style.width = `${progressPercent}%`;

        const now = new Date();
        const currentYear = now.getFullYear();
        const currentMonth = (now.getMonth() + 1).toString().padStart(2, '0');
        const currentMonthDebts = state.debts.filter(d => {
            if (!d.dueDate) return false;
            const parts = d.dueDate.split('-');
            return parts[0] === currentYear.toString() && parts[1] === currentMonth;
        });

        const monthTotalUSD = currentMonthDebts.reduce((acc, d) => acc + d.totalUSD, 0);
        const monthPaidUSD = currentMonthDebts.reduce((acc, d) => acc + d.paidUSD, 0);
        let monthProgressPercent = monthTotalUSD > 0 ? Math.round((monthPaidUSD / monthTotalUSD) * 100) : 0;

        const mName = monthsList[now.getMonth()];
        document.getElementById('monthlyDebtSubtext').innerText = `Deudas de ${mName}: ${formatCurr(monthPaidUSD)} / ${formatCurr(monthTotalUSD)}`;
        document.getElementById('monthlyProgressText').innerText = `${monthProgressPercent}%`;
        document.getElementById('monthlyProgressBar').style.width = `${monthProgressPercent}%`;
    }

    function copyMonthPendingDebtsSummary() {
        const now = new Date();
        const currentYear = now.getFullYear();
        const currentMonth = (now.getMonth() + 1).toString().padStart(2, '0');
        const mName = monthsList[now.getMonth()];

        const currentMonthPending = state.debts.filter(d => {
            const pending = d.totalUSD - d.paidUSD;
            if (pending <= 0 || !d.dueDate) return false;
            const parts = d.dueDate.split('-');
            return parts[0] === currentYear.toString() && parts[1] === currentMonth;
        });

        if (currentMonthPending.length === 0) { showToast('No hay deudas pendientes este mes.'); return; }

        let text = `📋 RESUMEN DEUDAS PENDIENTES (${mName.toUpperCase()} ${currentYear})\n\n`;
        let totalMonthPendingUSD = 0;
        currentMonthPending.forEach(d => {
            const pendingUSD = d.totalUSD - d.paidUSD;
            totalMonthPendingUSD += pendingUSD;
            text += `• ${d.name}: ${formatCurr(pendingUSD)} (${formatBs(pendingUSD)})\n  Fuente: ${d.cutoff || 'General'}\n  Vence: ${d.dueDate}\n\n`;
        });
        text += `Total Pendiente Mes: ${formatCurr(totalMonthPendingUSD)} (${formatBs(totalMonthPendingUSD)})`;

        navigator.clipboard.writeText(text).then(() => { showToast('📋 ¡Resumen copiado!'); });
    }

    function updateCutoffDropdown() {
        const select = document.getElementById('debtCutoff');
        if (!select) return;
        const currentVal = select.value;
        select.innerHTML = '<option value="">-- Selecciona fuente o pago --</option>';
        const optOtros = document.createElement('option');
        optOtros.value = 'Otros'; optOtros.innerText = 'Otros (Sin fuente fija)';
        select.appendChild(optOtros);
        state.incomes.forEach(i => {
            const opt = document.createElement('option');
            opt.value = i.concept;
            opt.innerText = `${i.concept} (${formatCurr(i.amountUSD)})`;
            select.appendChild(opt);
        });
        if (currentVal) select.value = currentVal;
    }

    function updateCutoffFilters() {
        const cutoffs = new Set(['Otros']);
        state.incomes.forEach(i => { if (i.concept) cutoffs.add(i.concept); });
        state.debts.forEach(d => { if (d.cutoff) cutoffs.add(d.cutoff); });
        const list = ['Todos', ...Array.from(cutoffs)];

        const cutoffBar = document.getElementById('cutoffFilterBar');
        if (cutoffBar) {
            cutoffBar.innerHTML = '';
            list.forEach(c => {
                const btn = document.createElement('button');
                btn.className = `filter-btn ${state.cutoffFilter === c ? 'active' : ''}`;
                btn.innerText = c;
                btn.onclick = () => setCutoffFilter(c, btn);
                cutoffBar.appendChild(btn);
            });
        }
        const paidBar = document.getElementById('paidCutoffFilterBar');
        if (paidBar) {
            paidBar.innerHTML = '';
            list.forEach(c => {
                const btn = document.createElement('button');
                btn.className = `filter-btn ${state.paidCutoffFilter === c ? 'active' : ''}`;
                btn.innerText = c;
                btn.onclick = () => setPaidCutoffFilter(c, btn);
                paidBar.appendChild(btn);
            });
        }
    }

    function renderDashboard() {
        const totalIncomeUSD = state.incomes.reduce((acc, i) => acc + i.amountUSD, 0);
        const totalDebtUSD = state.debts.filter(d => (d.totalUSD - d.paidUSD) > 0).reduce((acc, d) => acc + (d.totalUSD - d.paidUSD), 0);
        const netUSD = totalIncomeUSD - totalDebtUSD;

        document.getElementById('dashIncome').innerText = formatCurr(totalIncomeUSD);
        document.getElementById('dashIncomeBs').innerText = formatBs(totalIncomeUSD);
        document.getElementById('dashDebt').innerText = formatCurr(totalDebtUSD);
        document.getElementById('dashDebtBs').innerText = formatBs(totalDebtUSD);
        document.getElementById('dashNet').innerText = formatCurr(netUSD);
        document.getElementById('dashNetBs').innerText = formatBs(netUSD);
    }

    function renderDebts() {
        const container = document.getElementById('debtsList');
        if (!container) return;
        container.innerHTML = '';
        const mFilter = document.getElementById('filterMonth').value;
        const yFilter = document.getElementById('filterYear').value;

        const pendingDebts = state.debts.filter(d => {
            const pending = d.totalUSD - d.paidUSD;
            if (pending <= 0) return false;
            if (state.cutoffFilter !== 'Todos' && d.cutoff !== state.cutoffFilter) return false;
            if (d.dueDate) {
                const parts = d.dueDate.split('-');
                if (mFilter !== 'ALL' && parts[1] !== mFilter) return false;
                if (yFilter !== 'ALL' && parts[0] !== yFilter) return false;
            } else if (mFilter !== 'ALL' || yFilter !== 'ALL') return false;
            return true;
        });

        if (pendingDebts.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">No hay deudas pendientes.</p>';
            return;
        }

        pendingDebts.forEach(d => {
            const pendingUSD = d.totalUSD - d.paidUSD;
            const div = document.createElement('div');
            div.className = `list-item ${d.isImportant ? 'important' : ''}`;
            div.innerHTML = `<div class="list-item-header" onclick="toggleDetails('${d.id}')"><div><strong>${d.isImportant ? '⚠️ ' : ''}${d.name}</strong> ${d.concept ? '- ' + d.concept : ''}<div style="font-size:0.7rem; color:var(--text-muted);">Fuente: ${d.cutoff || 'General'} | Vence: ${d.dueDate || 'Sin vencimiento'} 🔽</div></div><span class="badge badge-pending">${formatCurr(pendingUSD)}</span></div><div id="details_${d.id}" class="hidden" style="margin-top:6px;"><div style="font-size:0.8rem; margin-bottom:6px;">Total: ${formatCurr(d.totalUSD)} | Pagado: ${formatCurr(d.paidUSD)}<br><strong>Pendiente: ${formatCurr(pendingUSD)} (${formatBs(pendingUSD)})</strong></div><div class="action-row"><button class="btn btn-primary btn-sm" onclick="openPayModal('${d.id}')">💳 Pagar</button><button class="btn btn-warning btn-sm" onclick="editDebt('${d.id}')">✏️ Editar</button><button class="btn btn-danger btn-sm" onclick="confirmDelete('debt', '${d.id}', '${d.name}')">🗑️ Borrar</button>${d.paymentMobile ? `<button class="btn btn-outline btn-sm" style="width:100%; margin-top:3px;" onclick="copyPaymentMobile('${d.id}')">📋 Copiar Pago Móvil</button>` : ''}</div></div>`;
            container.appendChild(div);
        });
    }

    function renderPaidDebts() {
        const container = document.getElementById('paidDebtsList');
        if (!container) return;
        container.innerHTML = '';
        const paidDebts = state.debts.filter(d => {
            if ((d.totalUSD - d.paidUSD) > 0) return false;
            if (state.paidCutoffFilter !== 'Todos' && d.cutoff !== state.paidCutoffFilter) return false;
            return true;
        });
        if (paidDebts.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">No hay deudas pagadas.</p>';
            return;
        }
        paidDebts.forEach(d => {
            const div = document.createElement('div');
            div.className = 'list-item';
            div.style.borderLeft = '4px solid var(--success)';
            div.innerHTML = `<div class="list-item-header"><div><strong>✅ ${d.name}</strong> ${d.concept ? '- ' + d.concept : ''}<div style="font-size:0.7rem; color:var(--text-muted);">Saldado</div></div><span class="badge badge-paid">Pagado</span></div><div style="font-size:0.8rem; color:var(--text-muted); display:flex; justify-content:space-between; align-items:center;"><span>Original: ${formatCurr(d.totalUSD)}</span><button class="btn btn-danger btn-sm" onclick="confirmDelete('debt', '${d.id}', '${d.name}')">🗑️ Eliminar</button></div>`;
            container.appendChild(div);
        });
    }

    function renderIncome() {
        const container = document.getElementById('incomeList');
        if (!container) return;
        container.innerHTML = '';
        const mFilter = document.getElementById('incomeFilterMonth').value;
        const yFilter = document.getElementById('incomeFilterYear').value;

        const filteredIncomes = state.incomes.filter(i => {
            if (i.date) {
                const parts = i.date.split('-');
                if (mFilter !== 'ALL' && parts[1] !== mFilter) return false;
                if (yFilter !== 'ALL' && parts[0] !== yFilter) return false;
            } else if (mFilter !== 'ALL' || yFilter !== 'ALL') return false;
            return true;
        });

        if (filteredIncomes.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">No hay ingresos.</p>';
            return;
        }

        filteredIncomes.forEach(i => {
            const bsEquivalent = i.amountUSD * state.rateUSD;
            const div = document.createElement('div');
            div.className = 'list-item income-item-compact';
            div.style.borderLeft = '4px solid var(--success)';
            div.innerHTML = `<div class="list-item-header"><div><strong>🟢 ${i.concept}</strong> ${i.description ? '(' + i.description + ')' : ''}<div style="font-size:0.65rem; color:var(--text-muted);">Fecha: ${i.date}</div></div><div style="text-align:right;"><strong style="font-size:0.85rem;">${formatCurr(i.amountUSD)}</strong><div style="font-size:0.65rem; color:var(--success); font-weight:bold;">${bsEquivalent.toLocaleString('es-VE', {minimumFractionDigits: 2})} Bs</div></div></div><div class="action-row" style="display:flex; justify-content:flex-end; gap:4px;"><button class="btn btn-warning btn-sm" style="padding:2px 6px; font-size:0.7rem;" onclick="editIncome('${i.id}')">✏️ Editar</button><button class="btn btn-danger btn-sm" style="padding:2px 6px; font-size:0.7rem;" onclick="confirmDelete('income', '${i.id}', '${i.concept}')">🗑️ Borrar</button></div>`;
            container.appendChild(div);
        });
    }

    function renderHistory() {
        const container = document.getElementById('historyList');
        if (!container) return;
        container.innerHTML = '';
        if (state.history.length === 0) {
            container.innerHTML = '<p style="font-size:0.8rem; color:var(--text-muted); text-align:center;">Sin historial de pagos.</p>';
            return;
        }
        state.history.forEach(h => {
            const div = document.createElement('div');
            div.className = 'list-item';
            div.innerHTML = `<div class="list-item-header"><div><strong>Pago a: ${h.debtName}</strong><div style="font-size:0.7rem; color:var(--text-muted);">Fecha: ${h.date} | Ref: ${h.ref || 'N/A'}</div></div><span class="badge badge-paid">${formatCurr(h.amountUSD)}</span></div><div style="display:flex; justify-content:flex-end; margin-top:3px;"><button class="btn btn-danger btn-sm" onclick="confirmDelete('history', '${h.id}', 'este pago')">🗑️ Eliminar</button></div>`;
            container.appendChild(div);
        });
    }

    function saveDebt(e) {
        e.preventDefault();
        const editingId = document.getElementById('editingDebtId').value;
        const name = document.getElementById('debtName').value.trim();
        const concept = document.getElementById('debtConcept').value.trim();
        const rawAmount = parseFloat(document.getElementById('debtAmount').value) || 0;
        const cutoff = document.getElementById('debtCutoff').value;
        const dueDate = getDateString('debtDay', 'debtMonth', 'debtYear');
        const isImportant = document.getElementById('isImportant').checked;
        const hasPm = document.getElementById('hasPaymentMobile').checked;
        let paymentMobile = null;

        if (hasPm) {
            const pmName = document.getElementById('pmName').value.trim() || name;
            const pmId = document.getElementById('pmId').value.trim();
            const pmPhone = document.getElementById('pmPhone').value.trim();
            const pmBank = document.getElementById('pmBank').value.trim();
            paymentMobile = { name: pmName, id: pmId, phone: pmPhone, bank: pmBank };

            if (document.getElementById('autoSaveContact').checked && pmId && pmBank) {
                const dup = checkDuplicateContact(pmName, pmId, pmBank);
                if (dup) { dup.name = pmName; dup.phone = pmPhone; }
                else state.contacts.push({ id_contact: 'contact_' + Date.now(), name: pmName, id: pmId, phone: pmPhone, bank: pmBank });
            }
        }

        const amountUSD = convertToUSD(rawAmount, selectedDebtCurrency);
        if (editingId) {
            const debt = state.debts.find(d => d.id === editingId);
            if (debt) Object.assign(debt, { name, concept, totalUSD: amountUSD, cutoff, dueDate, isImportant, paymentMobile });
        } else {
            state.debts.push({ id: 'debt_' + Date.now(), name, concept, totalUSD: amountUSD, paidUSD: 0, cutoff, dueDate, isImportant, paymentMobile });
        }
        saveState();
        closeModal('debtModal');
        showToast('Deuda guardada.');
    }

    function editDebt(id) {
        const debt = state.debts.find(d => d.id === id);
        if (!debt) return;
        document.getElementById('editingDebtId').value = debt.id;
        document.getElementById('debtName').value = debt.name;
        document.getElementById('debtConcept').value = debt.concept || '';
        document.getElementById('debtAmount').value = debt.totalUSD.toFixed(2);
        selectedDebtCurrency = 'USD';
        updateLiveBsConversion();
        updateCutoffDropdown();
        document.getElementById('debtCutoff').value = debt.cutoff || '';
        setDateSelects(debt.dueDate, 'debtDay', 'debtMonth', 'debtYear');
        document.getElementById('isImportant').checked = debt.isImportant || false;

        const pmCheck = document.getElementById('hasPaymentMobile');
        const pmContainer = document.getElementById('pmFieldsContainer');
        if (debt.paymentMobile) {
            pmCheck.checked = true;
            pmContainer.classList.remove('hidden');
            document.getElementById('pmName').value = debt.paymentMobile.name || '';
            document.getElementById('pmId').value = debt.paymentMobile.id || '';
            document.getElementById('pmPhone').value = debt.paymentMobile.phone || '';
            document.getElementById('pmBank').value = debt.paymentMobile.bank || '';
        } else {
            pmCheck.checked = false;
            pmContainer.classList.add('hidden');
        }
        document.getElementById('debtFormTitle').innerText = 'Editar Deuda';
        document.getElementById('debtSubmitBtn').innerText = 'Actualizar Deuda';
        openModal('debtModal');
    }

    function saveIncome(e) {
        e.preventDefault();
        const editingId = document.getElementById('editingIncomeId').value;
        const concept = document.getElementById('incConcept').value.trim();
        const description = document.getElementById('incDesc').value.trim();
        const rawAmount = parseFloat(document.getElementById('incAmount').value) || 0;
        const date = getDateString('incDay', 'incMonth', 'incYear');
        const amountUSD = convertToUSD(rawAmount, selectedIncCurrency);

        if (editingId) {
            const inc = state.incomes.find(i => i.id === editingId);
            if (inc) Object.assign(inc, { concept, description, amountUSD, date });
        } else {
            state.incomes.push({ id: 'inc_' + Date.now(), concept, description, amountUSD, date });
        }
        saveState();
        closeModal('incomeModal');
        showToast('Ingreso guardado.');
    }

    function editIncome(id) {
        const inc = state.incomes.find(i => i.id === id);
        if (!inc) return;
        document.getElementById('editingIncomeId').value = inc.id;
        document.getElementById('incConcept').value = inc.concept;
        document.getElementById('incDesc').value = inc.description || '';
        document.getElementById('incAmount').value = inc.amountUSD.toFixed(2);
        setDateSelects(inc.date, 'incDay', 'incMonth', 'incYear');
        document.getElementById('incomeFormTitle').innerText = 'Editar Ingreso';
        document.getElementById('incomeSubmitBtn').innerText = 'Actualizar Ingreso';
        openModal('incomeModal');
    }

    function openQuickPayModal() {
        const select = document.getElementById('quickPayDebtSelect');
        select.innerHTML = '<option value="">-- Selecciona una deuda --</option>';
        state.debts.forEach(d => {
            const pending = d.totalUSD - d.paidUSD;
            if (pending > 0) {
                const opt = document.createElement('option');
                opt.value = d.id;
                opt.innerText = `${d.name} (${formatCurr(pending)})`;
                select.appendChild(opt);
            }
        });
        document.getElementById('quickDebtSelectContainer').style.display = 'block';
        document.getElementById('modalDebtTitle').innerText = 'Registrar Abono Rápido';
        document.getElementById('modalDebtDetails').innerText = 'Selecciona la deuda a abonar.';
        document.getElementById('payCurrency').value = 'USD';
        document.getElementById('payAmount').value = '';
        document.getElementById('payRef').value = '';
        openModal('payModal');
    }

    function openPayModal(debtId) {
        const debt = state.debts.find(d => d.id === debtId);
        if (!debt) return;
        const pendingUSD = debt.totalUSD - debt.paidUSD;
        document.getElementById('modalDebtId').value = debt.id;
        document.getElementById('quickDebtSelectContainer').style.display = 'none';
        document.getElementById('modalDebtTitle').innerText = `Abonar a: ${debt.name}`;
        document.getElementById('modalDebtDetails').innerText = `Pendiente: ${formatCurr(pendingUSD)} (${formatBs(pendingUSD)})`;
        document.getElementById('payCurrency').value = 'USD';
        document.getElementById('payAmount').value = '';
        document.getElementById('payRef').value = '';
        openModal('payModal');
    }

    function onQuickDebtSelected() {
        const debtId = document.getElementById('quickPayDebtSelect').value;
        const debt = state.debts.find(d => d.id === debtId);
        if (debt) {
            document.getElementById('modalDebtId').value = debt.id;
            const pendingUSD = debt.totalUSD - debt.paidUSD;
            document.getElementById('modalDebtDetails').innerText = `Pendiente: ${formatCurr(pendingUSD)} (${formatBs(pendingUSD)})`;
        }
    }

    function fillFullPayment() {
        const debtId = document.getElementById('modalDebtId').value || document.getElementById('quickPayDebtSelect').value;
        const debt = state.debts.find(d => d.id === debtId);
        if (debt) {
            const pendingUSD = debt.totalUSD - debt.paidUSD;
            document.getElementById('payAmount').value = convertFromUSD(pendingUSD, document.getElementById('payCurrency').value).toFixed(2);
        }
    }

    function processPayment(e) {
        e.preventDefault();
        const debtId = document.getElementById('modalDebtId').value || document.getElementById('quickPayDebtSelect').value;
        const rawAmount = parseFloat(document.getElementById('payAmount').value) || 0;
        const payCurr = document.getElementById('payCurrency').value;
        const ref = document.getElementById('payRef').value;

        const debt = state.debts.find(d => d.id === debtId);
        if (!debt) return;
        const amountUSD = convertToUSD(rawAmount, payCurr);
        debt.paidUSD += amountUSD;

        state.history.push({ id: 'pay_' + Date.now(), debtId: debt.id, debtName: debt.name, amountUSD, ref, date: new Date().toISOString().split('T')[0] });
        saveState();
        closeModal('payModal');
        showToast('Pago registrado.');
    }

    function confirmDelete(type, id, name) {
        document.getElementById('confirmModalText').innerText = `¿Deseas eliminar "${name}"?`;
        document.getElementById('confirmModalYesBtn').onclick = () => {
            if (type === 'debt') state.debts = state.debts.filter(d => d.id !== id);
            else if (type === 'income') state.incomes = state.incomes.filter(i => i.id !== id);
            else if (type === 'history') state.history = state.history.filter(h => h.id !== id);
            else if (type === 'contact') state.contacts = state.contacts.filter(c => c.id_contact !== id);
            saveState();
            closeConfirmModal();
        };
        openModal('confirmModal');
    }

    function confirmDeleteAllHistory() {
        if (state.history.length === 0) { showToast('El historial está vacío.'); return; }
        document.getElementById('confirmModalText').innerText = '¿Deseas limpiar TODO el historial?';
        document.getElementById('confirmModalYesBtn').onclick = () => {
            state.history = [];
            saveState();
            closeConfirmModal();
        };
        openModal('confirmModal');
    }

    function closeConfirmModal() { closeModal('confirmModal'); }

    function copyPaymentMobile(debtId) {
        const debt = state.debts.find(d => d.id === debtId);
        if (!debt || !debt.paymentMobile) return;
        const pendingUSD = debt.totalUSD - debt.paidUSD;
        const pendingBs = (pendingUSD * state.rateUSD).toFixed(2);
        const text = `📌 PAGO MÓVIL (${debt.name})\nMonto: ${pendingBs} Bs\nTitular: ${debt.paymentMobile.name}\nCédula: ${debt.paymentMobile.id}\nTeléfono: ${debt.paymentMobile.phone}\nBanco: ${debt.paymentMobile.bank}`;
        navigator.clipboard.writeText(text).then(() => { showToast('Datos copiados.'); });
    }

    function exportCSV() {
        let csv = "\uFEFFDeuda/Concepto,Monto Total (USD),Pagado (USD),Pendiente (USD),Abono Asociado,Fecha Limite\n";
        state.debts.forEach(d => {
            csv += `"${d.name} - ${d.concept || ''}",${d.totalUSD.toFixed(2)},${d.paidUSD.toFixed(2)},${(d.totalUSD - d.paidUSD).toFixed(2)},"${d.cutoff}","${d.dueDate || 'Sin vencimiento'}"\n`;
        });
        const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(blob);
        link.download = `DeudasPagas_Reporte_${new Date().toISOString().split('T')[0]}.csv`;
        link.click();
    }

    function downloadJSONBackup() {
        const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(state));
        const link = document.createElement('a');
        link.setAttribute("href", dataStr);
        link.setAttribute("download", `DeudasPagas_Respaldo_${new Date().toISOString().split('T')[0]}.json`);
        link.click();
    }

    function restoreJSONBackup(e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function(evt) {
            try {
                const importedState = JSON.parse(evt.target.result);
                if (importedState && importedState.debts) {
                    state = importedState;
                    saveState();
                    showToast('Respaldo restaurado.');
                }
            } catch (err) { alert('Error al leer el archivo JSON.'); }
        };
        reader.readAsText(file);
    }

    /* =========================================================
       LÓGICA DEL BLOQUE DE CÓDIGO MINIMALISTA
       (Con respaldo automático a "Ingreso General" y filtro exacto)
       ========================================================= */
    let currentDate = new Date();
    let allData = JSON.parse(localStorage.getItem('deudasPagasData')) || {};
    let currentMode = 'mensual';
    const FALLBACK_SOURCE = 'Ingreso General';

    function getMonthKey(date) {
        return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}`;
    }

    function initMonthData(key) {
        if (!allData[key]) {
            allData[key] = { incomes: [], debts: [] };
        }
    }

    function onDateSelectChange() {
        const m = parseInt(document.getElementById('select-month').value);
        const y = parseInt(document.getElementById('select-year').value);
        currentDate.setFullYear(y);
        currentDate.setMonth(m);
        renderMinimal();
    }

    function changeMonth(direction) {
        currentDate.setMonth(currentDate.getMonth() + direction);
        document.getElementById('select-month').value = currentDate.getMonth();
        document.getElementById('select-year').value = currentDate.getFullYear();
        renderMinimal();
    }

    function changeGlobalMode(mode) {
        currentMode = mode;
        const filterSelect = document.getElementById('active-income-filter');
        if (mode === 'corte') {
            filterSelect.style.display = 'inline-block';
        } else {
            filterSelect.style.display = 'none';
        }
        renderMinimal();
    }

    function addItem(type) {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        
        const incomeNames = allData[key].incomes.map(i => i.concept.trim()).filter(c => c.length > 0);
        const activeFilter = document.getElementById('active-income-filter').value;
        
        if (type === 'incomes') {
            allData[key].incomes.push({ concept: '', amount: 0, currency: '$' });
            // Si estábamos filtrando por un corte y creamos un ingreso nuevo, pasamos brevemente a Mensual para que pueda escribirle el nombre cómodamente
            if (currentMode === 'corte') {
                currentMode = 'mensual';
                document.getElementById('global-mode-select').value = 'mensual';
                document.getElementById('active-income-filter').style.display = 'none';
                showToast('Modo cambiado a Mensual para nombrar tu nuevo ingreso.');
            }
        } else {
            const defaultSource = (currentMode === 'corte' && activeFilter)
                ? activeFilter
                : (incomeNames[0] || FALLBACK_SOURCE);
            allData[key].debts.push({ concept: '', amount: 0, currency: '$', incomeSource: defaultSource, paid: false });
        }
        saveAndRenderMinimal();
    }

    function removeItem(type, index) {
        const key = getMonthKey(currentDate);
        initMonthData(key);

        if (type === 'incomes') {
            const deletedIncome = allData[key].incomes[index];
            const deletedName = deletedIncome ? deletedIncome.concept.trim() : '';
            allData[key].incomes.splice(index, 1);

            // Reasignar deudas vinculadas al ingreso eliminado hacia "Ingreso General"
            if (deletedName) {
                let movedCount = 0;
                allData[key].debts.forEach(d => {
                    if ((d.incomeSource || '').trim() === deletedName) {
                        d.incomeSource = FALLBACK_SOURCE;
                        movedCount++;
                    }
                });
                if (movedCount > 0) {
                    showToast(`Deudas movidas a "${FALLBACK_SOURCE}"`);
                }
            }
        } else {
            allData[key][type].splice(index, 1);
        }
        saveAndRenderMinimal();
    }

    function togglePaid(index) {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        
        allData[key].debts[index].paid = !allData[key].debts[index].paid;
        allData[key].debts.sort((a, b) => (b.paid === true) - (a.paid === true));

        saveAndRenderMinimal();
    }

    function updateItem(type, index, field, value) {
        const key = getMonthKey(currentDate);
        initMonthData(key);

        if (type === 'incomes' && field === 'concept') {
            const oldName = (allData[key].incomes[index].concept || '').trim();
            const newName = value.trim();
            allData[key].incomes[index].concept = value;

            // Sincronizar en tiempo real las deudas vinculadas a este ingreso
            if (oldName && oldName !== newName) {
                allData[key].debts.forEach(d => {
                    if ((d.incomeSource || '').trim() === oldName) {
                        d.incomeSource = newName || FALLBACK_SOURCE;
                    }
                });
            }
            saveDataOnlyMinimal();
            updateIncomeSelectorsOnlyMinimal(newName);
            updateDebtRowSourceSelects();
            calculateTotalsMinimal();
            return;
        }

        if (field === 'amount') {
            allData[key][type][index][field] = parseFloat(value) || 0;
        } else {
            allData[key][type][index][field] = value;
        }
        saveDataOnlyMinimal();
        calculateTotalsMinimal();
    }

    function saveDataOnlyMinimal() {
        localStorage.setItem('deudasPagasData', JSON.stringify(allData));
    }

    function saveAndRenderMinimal() {
        saveDataOnlyMinimal();
        renderMinimal();
    }

    function formatMoneyShort(usd, bs) {
        return `$${usd.toFixed(2)} | Bs ${bs.toLocaleString('es-VE', {minimumFractionDigits: 0, maximumFractionDigits: 2})}`;
    }

    function getAvailableSourceOptions(monthData) {
        const incomeNames = monthData.incomes.map(i => (i.concept || '').trim()).filter(c => c.length > 0);
        const uniqueSources = Array.from(new Set([...incomeNames, FALLBACK_SOURCE]));
        return uniqueSources;
    }

    function calculateTotalsMinimal() {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        const monthData = allData[key];
        const activeIncomeFilter = (document.getElementById('active-income-filter').value || '').trim();

        let incUSD = 0, incBs = 0;
        let debtUSD = 0, debtBs = 0;

        if (currentMode === 'mensual') {
            monthData.incomes.forEach(item => {
                if (item.currency === '$') incUSD += item.amount;
                else incBs += item.amount;
            });
            monthData.debts.forEach(item => {
                if (item.currency === '$') debtUSD += item.amount;
                else debtBs += item.amount;
            });
        } else {
            monthData.incomes.forEach(item => {
                if ((item.concept || '').trim() === activeIncomeFilter) {
                    if (item.currency === '$') incUSD += item.amount;
                    else incBs += item.amount;
                }
            });
            monthData.debts.forEach(item => {
                const src = (item.incomeSource || '').trim() || FALLBACK_SOURCE;
                if (src === activeIncomeFilter) {
                    if (item.currency === '$') debtUSD += item.amount;
                    else debtBs += item.amount;
                }
            });
        }

        document.getElementById('incomes-totals').innerText = formatMoneyShort(incUSD, incBs);
        document.getElementById('debts-totals').innerText = formatMoneyShort(debtUSD, debtBs);

        document.getElementById('summary-incomes').innerText = formatMoneyShort(incUSD, incBs);
        document.getElementById('summary-debts').innerText = formatMoneyShort(debtUSD, debtBs);

        const balUSD = incUSD - debtUSD;
        const balBs = incBs - debtBs;
        const balanceEl = document.getElementById('summary-balance');
        
        balanceEl.innerText = formatMoneyShort(balUSD, balBs);
        if (balUSD < 0 || balBs < 0) {
            balanceEl.className = "summary-val negative";
        } else {
            balanceEl.className = "summary-val positive";
        }
    }

    function updateIncomeSelectorsOnlyMinimal(preferredSelection = '') {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        const monthData = allData[key];
        const sources = getAvailableSourceOptions(monthData);
        
        const incomeFilterSelect = document.getElementById('active-income-filter');
        const previousFilter = preferredSelection || incomeFilterSelect.value;
        incomeFilterSelect.innerHTML = '';
        
        sources.forEach(name => {
            const opt = document.createElement('option');
            opt.value = name;
            opt.innerText = name;
            if (name === previousFilter) opt.selected = true;
            incomeFilterSelect.appendChild(opt);
        });
    }

    function updateDebtRowSourceSelects() {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        const monthData = allData[key];
        const sources = getAvailableSourceOptions(monthData);

        document.querySelectorAll('.mini-source-select').forEach(sel => {
            const rowIdx = parseInt(sel.getAttribute('data-debt-index'));
            const currentSrc = (monthData.debts[rowIdx]?.incomeSource || '').trim() || FALLBACK_SOURCE;
            sel.innerHTML = '';
            sources.forEach(name => {
                const opt = document.createElement('option');
                opt.value = name;
                opt.innerText = name;
                if (name === currentSrc) opt.selected = true;
                sel.appendChild(opt);
            });
        });
    }

    function renderMinimal() {
        const key = getMonthKey(currentDate);
        initMonthData(key);
        const monthData = allData[key];

        // Normalizar fuentes huérfanas antiguas hacia "Ingreso General"
        const validIncomeNames = monthData.incomes.map(i => (i.concept || '').trim()).filter(c => c.length > 0);
        let needsSave = false;
        monthData.debts.forEach(d => {
            const src = (d.incomeSource || '').trim();
            if (!src || src === 'General' || (!validIncomeNames.includes(src) && src !== FALLBACK_SOURCE)) {
                d.incomeSource = FALLBACK_SOURCE;
                needsSave = true;
            }
        });
        if (needsSave) saveDataOnlyMinimal();

        document.getElementById('select-month').value = currentDate.getMonth();
        document.getElementById('select-year').value = currentDate.getFullYear();

        updateIncomeSelectorsOnlyMinimal();
        const activeIncomeFilter = (document.getElementById('active-income-filter').value || '').trim();

        const incBadge = document.getElementById('income-filter-badge');
        const debtBadge = document.getElementById('debt-filter-badge');
        if (currentMode === 'corte') {
            incBadge.innerText = `Filtro: ${activeIncomeFilter}`;
            debtBadge.innerText = `Filtro: ${activeIncomeFilter}`;
        } else {
            incBadge.innerText = 'Todos del mes';
            debtBadge.innerText = 'Todas del mes';
        }

        const sourceHeaders = document.querySelectorAll('.debt-source-header');
        sourceHeaders.forEach(th => {
            th.style.display = currentMode === 'corte' ? '' : 'none';
        });

        const sources = getAvailableSourceOptions(monthData);

        // Renderizar Ingresos (filtrando también si está en modo "Por Corte")
        const incTbody = document.getElementById('incomes-tbody');
        incTbody.innerHTML = '';
        let visibleIncomesCount = 0;

        monthData.incomes.forEach((item, index) => {
            if (currentMode === 'corte' && (item.concept || '').trim() !== activeIncomeFilter) return;
            visibleIncomesCount++;

            incTbody.innerHTML += `
                <tr>
                    <td><input type="text" class="sheet-input" value="${item.concept}" placeholder="Concepto" oninput="updateItem('incomes', ${index}, 'concept', this.value)"></td>
                    <td><input type="number" step="any" class="sheet-input amount" value="${item.amount || ''}" placeholder="0.00" oninput="updateItem('incomes', ${index}, 'amount', this.value)"></td>
                    <td>
                        <select class="currency-select" onchange="updateItem('incomes', ${index}, 'currency', this.value)">
                            <option value="$" ${item.currency === '$' ? 'selected' : ''}>$</option>
                            <option value="Bs" ${item.currency === 'Bs' ? 'selected' : ''}>Bs</option>
                        </select>
                    </td>
                    <td><button class="btn-icon" onclick="removeItem('incomes', ${index})">×</button></td>
                </tr>
            `;
        });

        if (visibleIncomesCount === 0 && currentMode === 'corte') {
            incTbody.innerHTML = `<tr><td colspan="4" style="text-align:center; font-size:11px; color:var(--min-text-secondary); padding:10px;">Sin ingreso específico en "${activeIncomeFilter}"</td></tr>`;
        }

        // Renderizar Deudas
        const debtTbody = document.getElementById('debts-tbody');
        debtTbody.innerHTML = '';
        let visibleDebtsCount = 0;

        monthData.debts.forEach((item, index) => {
            const itemSource = (item.incomeSource || '').trim() || FALLBACK_SOURCE;
            if (currentMode === 'corte' && itemSource !== activeIncomeFilter) return;
            visibleDebtsCount++;

            let incomeOptions = '';
            sources.forEach(name => {
                incomeOptions += `<option value="${name}" ${itemSource === name ? 'selected' : ''}>${name}</option>`;
            });

            const paidClass = item.paid ? 'is-paid' : '';
            debtTbody.innerHTML += `
                <tr class="${paidClass}">
                    <td><input type="text" class="sheet-input" value="${item.concept}" placeholder="Concepto" oninput="updateItem('debts', ${index}, 'concept', this.value)"></td>
                    <td><input type="number" step="any" class="sheet-input amount" value="${item.amount || ''}" placeholder="0.00" oninput="updateItem('debts', ${index}, 'amount', this.value)"></td>
                    <td>
                        <select class="currency-select" onchange="updateItem('debts', ${index}, 'currency', this.value)">
                            <option value="$" ${item.currency === '$' ? 'selected' : ''}>$</option>
                            <option value="Bs" ${item.currency === 'Bs' ? 'selected' : ''}>Bs</option>
                        </select>
                    </td>
                    <td style="display: ${currentMode === 'corte' ? '' : 'none'};">
                        <select class="mini-source-select" data-debt-index="${index}" onchange="updateItem('debts', ${index}, 'incomeSource', this.value)">
                            ${incomeOptions}
                        </select>
                    </td>
                    <td><button class="btn-check-icon" onclick="togglePaid(${index})">✓</button></td>
                    <td><button class="btn-icon" onclick="removeItem('debts', ${index})">×</button></td>
                </tr>
            `;
        });

        if (visibleDebtsCount === 0 && currentMode === 'corte') {
            debtTbody.innerHTML = `<tr><td colspan="6" style="text-align:center; font-size:11px; color:var(--min-text-secondary); padding:10px;">No hay deudas en "${activeIncomeFilter}"</td></tr>`;
        }

        calculateTotalsMinimal();
    }
</script>

<script>
    if ('serviceWorker' in navigator) {
        window.addEventListener('load', () => {
            navigator.serviceWorker.register('./sw.js').catch(err => console.log('SW error:', err));
        });
    }
</script>

</body>
</html>
