<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>P2P - Real P2P Chat and Calls</title>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    :root {
      --bg: #0b141a;
      --surface: #111b21;
      --surface-2: #202c33;
      --surface-3: #2a3942;
      --border: #222e35;
      --text-1: #e9edef;
      --text-2: #8696a0;
      --green: #00a884;
      --green-bright: #25d366;
      --out-bubble: #005c4b;
      --in-bubble: #202c33;
      --pill-active: #0a332c;
      --danger: #f15c6d;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    html, body {
      height: 100%;
      width: 100%;
      background-color: #050a0d;
      color: var(--text-1);
      overflow: hidden;
      touch-action: manipulation;
    }

    button, input, textarea, select {
      touch-action: manipulation;
    }

    .app-wrapper {
      width: 100%;
      height: 100%;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .app-shell {
      width: 100%;
      max-width: 440px;
      height: 100%;
      max-height: 100dvh;
      background-color: var(--bg);
      position: relative;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      border-left: 1px solid var(--border);
      border-right: 1px solid var(--border);
    }

    ::-webkit-scrollbar { width: 4px; height: 4px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #2a3942; border-radius: 99px; }

    .hidden { display: none !important; }
    .flex { display: flex; }
    .flex-col { flex-direction: column; }
    .items-center { align-items: center; }
    .justify-between { justify-content: space-between; }
    .justify-center { justify-content: center; }
    .gap-1 { gap: 4px; }
    .gap-2 { gap: 8px; }
    .gap-3 { gap: 12px; }
    .flex-1 { flex: 1; }
    .min-w-0 { min-width: 0; }
    .truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

    .top-header {
      background-color: var(--surface);
      padding: 12px 16px 8px;
      border-bottom: 1px solid rgba(34, 46, 53, 0.7);
      z-index: 10;
    }

    .brand-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }

    .brand-title {
      font-size: 21px;
      font-weight: 700;
      letter-spacing: -0.3px;
      color: var(--text-1);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand-badge {
      font-size: 10px;
      font-weight: 700;
      background: var(--pill-active);
      color: var(--green);
      padding: 2px 7px;
      border-radius: 99px;
      border: 1px solid rgba(0, 168, 132, 0.35);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: none;
      background: transparent;
      color: var(--text-1);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background 0.15s, transform 0.1s;
    }

    .icon-btn:hover, .icon-btn:active {
      background-color: var(--surface-2);
    }

    .icon-btn:active {
      transform: scale(0.94);
    }

    .mesh-bar {
      display: flex;
      align-items: center;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .mesh-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 10px;
      border-radius: 99px;
      font-size: 11px;
      font-weight: 600;
      border: 1px solid var(--border);
      background-color: var(--surface-2);
      color: var(--text-2);
      cursor: pointer;
      white-space: nowrap;
      transition: all 0.2s;
    }

    .mesh-pill.active {
      background-color: var(--pill-active);
      color: var(--green);
      border-color: rgba(0, 168, 132, 0.4);
    }

    .mesh-pill.net-online {
      background-color: rgba(0, 168, 132, 0.16);
      color: #25d366;
      border-color: rgba(37, 211, 102, 0.45);
    }

    .mesh-pill.net-offline {
      background-color: rgba(241, 92, 109, 0.14);
      color: #f15c6d;
      border-color: rgba(241, 92, 109, 0.35);
    }

    .status-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background-color: currentColor;
    }

    .mesh-pill.active .status-dot, .mesh-pill.net-online .status-dot {
      box-shadow: 0 0 6px currentColor;
    }

    .search-box-wrap {
      padding: 8px 14px 4px;
      background-color: var(--bg);
    }

    .search-input-container {
      display: flex;
      align-items: center;
      gap: 10px;
      background-color: var(--surface-2);
      border-radius: 99px;
      padding: 9px 14px;
    }

    .search-input-container input {
      flex: 1;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text-1);
      font-size: 14px;
    }

    .search-input-container input::placeholder {
      color: var(--text-2);
    }

    .filter-chips {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 8px 14px;
      overflow-x: auto;
    }

    .chip {
      padding: 6px 13px;
      border-radius: 99px;
      font-size: 12px;
      font-weight: 600;
      border: 1px solid transparent;
      background-color: var(--surface-2);
      color: var(--text-2);
      cursor: pointer;
      white-space: nowrap;
      transition: 0.15s;
    }

    .chip.active {
      background-color: var(--pill-active);
      color: var(--green);
      border-color: rgba(0, 168, 132, 0.35);
    }

    .tab-panel {
      flex: 1;
      overflow-y: auto;
      padding-bottom: 88px;
    }

    .chat-row {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 11px 16px;
      cursor: pointer;
      transition: background 0.15s;
    }

    .chat-row:hover, .chat-row:active {
      background-color: var(--surface);
    }

    .avatar {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      object-fit: cover;
      background-color: var(--surface-3);
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      color: var(--green);
      font-size: 16px;
    }

    .chat-meta {
      flex: 1;
      min-width: 0;
    }

    .chat-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 3px;
    }

    .chat-name {
      font-size: 15px;
      font-weight: 600;
      color: var(--text-1);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .chat-time {
      font-size: 11px;
      color: var(--text-2);
    }

    .chat-time.unread {
      color: var(--green);
      font-weight: 600;
    }

    .chat-bottom {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .chat-preview {
      font-size: 13px;
      color: var(--text-2);
      display: flex;
      align-items: center;
      gap: 4px;
      min-width: 0;
    }

    .unread-badge {
      background-color: var(--green);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      min-width: 20px;
      height: 20px;
      padding: 0 6px;
      border-radius: 99px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .fab-btn {
      position: absolute;
      right: 18px;
      bottom: 82px;
      width: 54px;
      height: 54px;
      border-radius: 16px;
      background-color: var(--green);
      color: #ffffff;
      border: none;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      z-index: 15;
      transition: transform 0.15s;
    }

    .fab-btn:active { transform: scale(0.94); }

    .bottom-nav {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 68px;
      background-color: var(--surface);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      align-items: center;
      padding: 4px 6px;
      z-index: 20;
    }

    .nav-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      background: transparent;
      border: none;
      color: var(--text-2);
      cursor: pointer;
      padding: 4px 0;
    }

    .nav-pill {
      position: relative;
      width: 54px;
      height: 30px;
      border-radius: 99px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.2s;
    }

    .nav-item.active .nav-pill {
      background-color: var(--pill-active);
      color: var(--green);
    }

    .nav-item.active .nav-label {
      color: var(--text-1);
      font-weight: 700;
    }

    .nav-label {
      font-size: 11px;
      font-weight: 500;
    }

    .nav-badge {
      position: absolute;
      top: -2px;
      right: 8px;
      background-color: var(--green);
      color: #ffffff;
      font-size: 10px;
      font-weight: 800;
      padding: 1px 5px;
      border-radius: 99px;
    }

    .fullscreen-view {
      position: absolute;
      inset: 0;
      background-color: var(--bg);
      z-index: 30;
      display: flex;
      flex-direction: column;
    }

    .chat-wallpaper {
      background-color: var(--bg);
      background-image: radial-gradient(rgba(134, 150, 160, 0.08) 1px, transparent 1px);
      background-size: 18px 18px;
    }

    .chat-header {
      background-color: var(--surface);
      padding: 10px 10px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 1px solid var(--border);
      position: relative;
    }

    .messages-area {
      flex: 1;
      overflow-y: auto;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .encryption-notice {
      align-self: center;
      background-color: rgba(24, 34, 41, 0.92);
      color: #ffd279;
      font-size: 11px;
      line-height: 1.4;
      text-align: center;
      padding: 8px 14px;
      border-radius: 12px;
      max-width: 92%;
      margin-bottom: 6px;
      border: 1px solid rgba(255, 210, 121, 0.15);
    }

    .msg-bubble {
      max-width: 82%;
      padding: 8px 11px 6px;
      border-radius: 14px;
      font-size: 14px;
      line-height: 1.4;
      position: relative;
      word-wrap: break-word;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
    }

    .msg-out {
      align-self: flex-end;
      background-color: var(--out-bubble);
      color: var(--text-1);
      border-top-right-radius: 4px;
    }

    .msg-in {
      align-self: flex-start;
      background-color: var(--in-bubble);
      color: var(--text-1);
      border-top-left-radius: 4px;
    }

    .msg-footer {
      display: flex;
      align-items: center;
      justify-content: flex-end;
      gap: 4px;
      font-size: 10px;
      color: rgba(233, 237, 239, 0.68);
      margin-top: 3px;
    }

    .mesh-relay-tag {
      font-size: 10px;
      color: #8696a0;
      margin-top: 4px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    .chat-composer {
      padding: 8px 10px;
      background-color: var(--bg);
      display: flex;
      align-items: flex-end;
      gap: 8px;
    }

    .composer-pill {
      flex: 1;
      background-color: var(--surface-2);
      border-radius: 24px;
      display: flex;
      align-items: center;
      padding: 4px 10px;
      min-height: 46px;
      gap: 6px;
    }

    .composer-pill input {
      flex: 1;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text-1);
      font-size: 14.5px;
      padding: 6px 4px;
    }

    .send-mic-btn {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      border: none;
      background-color: var(--green);
      color: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      flex-shrink: 0;
      transition: transform 0.15s, background 0.2s;
    }

    .send-mic-btn.recording {
      background-color: var(--danger);
      color: #fff;
      animation: pulseRec 1s infinite;
    }

    @keyframes pulseRec {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }

    .blocked-banner {
      background-color: var(--surface);
      border-top: 1px solid var(--border);
      padding: 14px 16px;
      text-align: center;
      font-size: 13px;
      color: var(--text-2);
      cursor: pointer;
    }

    .dropdown-menu {
      position: absolute;
      top: 54px;
      right: 12px;
      background-color: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 14px;
      min-width: 215px;
      padding: 6px 0;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
      z-index: 45;
    }

    .dropdown-item {
      width: 100%;
      text-align: left;
      background: transparent;
      border: none;
      color: var(--text-1);
      padding: 11px 16px;
      font-size: 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
    }

    .dropdown-item:hover {
      background-color: var(--surface-3);
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.78);
      backdrop-filter: blur(3px);
      z-index: 60;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding: 12px;
    }

    @media (min-width: 500px) {
      .modal-backdrop {
        align-items: center;
      }
    }

    .modal-card {
      width: 100%;
      max-width: 400px;
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 18px;
      max-height: 88vh;
      overflow-y: auto;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
      animation: slideUp 0.2s ease-out;
    }

    @keyframes slideUp {
      from { transform: translateY(16px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-2);
      margin-bottom: 5px;
    }

    .form-input {
      width: 100%;
      background-color: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      color: var(--text-1);
      font-size: 14px;
      outline: none;
    }

    .form-input:focus {
      border-color: var(--green);
    }

    .btn-primary {
      width: 100%;
      background-color: var(--green);
      color: #ffffff;
      font-weight: 700;
      font-size: 13.5px;
      border: none;
      border-radius: 12px;
      padding: 11px 14px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
    }

    .btn-primary:active { transform: scale(0.98); }

    .btn-secondary {
      width: 100%;
      background-color: var(--surface-2);
      color: var(--text-1);
      font-weight: 600;
      font-size: 13.5px;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 14px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
    }

    .btn-secondary:active { transform: scale(0.98); }

    .btn-danger {
      width: 100%;
      background-color: rgba(241, 92, 109, 0.14);
      color: var(--danger);
      font-weight: 700;
      font-size: 13.5px;
      border: 1px solid rgba(241, 92, 109, 0.35);
      border-radius: 12px;
      padding: 11px 14px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .attach-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      padding: 8px 2px;
    }

    .attach-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      background: transparent;
      border: none;
      color: var(--text-1);
      cursor: pointer;
      font-size: 12px;
    }

    .attach-circle {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
    }

    .toast-container {
      position: fixed;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 120;
      width: 92%;
      max-width: 390px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
    }

    .toast-pill {
      background: rgba(17, 27, 33, 0.96);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(0, 168, 132, 0.5);
      color: var(--text-1);
      padding: 11px 15px;
      border-radius: 16px;
      font-size: 12.5px;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 10px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.55);
      animation: slideUp 0.2s ease-out;
    }

    .profile-banner {
      background: linear-gradient(180deg, #13232c 0%, var(--bg) 100%);
      padding: 14px 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .settings-section-label {
      font-size: 11.5px;
      font-weight: 700;
      letter-spacing: 0.5px;
      color: var(--green);
      padding: 14px 18px 6px;
      text-transform: uppercase;
    }

    .settings-row {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 13px 18px;
      cursor: pointer;
      border-bottom: 1px solid rgba(34, 46, 53, 0.45);
      transition: background 0.15s;
    }

    .settings-row:hover, .settings-row:active {
      background-color: var(--surface);
    }

    .media-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .media-thumb {
      aspect-ratio: 1 / 1;
      width: 100%;
      border-radius: 10px;
      object-fit: cover;
      background: var(--surface-2);
      cursor: pointer;
    }

    .verified-pill {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      background: rgba(0, 168, 132, 0.14);
      color: var(--green);
      border: 1px solid rgba(0, 168, 132, 0.35);
      font-size: 11px;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 99px;
    }

    .legal-block {
      background-color: var(--bg);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      margin-bottom: 10px;
    }

    .legal-block h4 {
      font-size: 13.5px;
      font-weight: 700;
      color: var(--text-1);
      margin-bottom: 5px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .legal-block p {
      font-size: 12px;
      line-height: 1.5;
      color: var(--text-2);
    }

    .warning-banner {
      background: rgba(255, 183, 3, 0.1);
      border: 1px solid rgba(255, 183, 3, 0.35);
      border-radius: 14px;
      padding: 12px 14px;
      margin-bottom: 12px;
      color: #ffd279;
      font-size: 12px;
      line-height: 1.45;
    }

    .updates-composer-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 10px 12px;
      margin-bottom: 12px;
    }

    .updates-plus-btn {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      border: none;
      background: var(--green);
      color: #ffffff;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      flex-shrink: 0;
    }

    .updates-plus-btn:active {
      transform: scale(0.95);
    }

    .status-strip {
      display: flex;
      gap: 12px;
      overflow-x: auto;
      padding-bottom: 6px;
      margin-bottom: 12px;
    }

    .status-chip-card {
      width: 72px;
      flex-shrink: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 5px;
      cursor: pointer;
    }

    .status-ring {
      width: 54px;
      height: 54px;
      border-radius: 50%;
      padding: 2px;
      border: 2px solid var(--green);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .status-ring img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
    }

    .blog-post-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 13px;
      margin-bottom: 12px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.25);
    }

    .blog-post-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 9px;
    }

    .blog-post-title {
      font-size: 15px;
      font-weight: 700;
      color: var(--text-1);
      margin-bottom: 4px;
    }

    .blog-post-body {
      font-size: 13px;
      line-height: 1.5;
      color: #d7dfe4;
      white-space: pre-wrap;
      word-break: break-word;
    }

    .blog-post-img {
      width: 100%;
      max-height: 220px;
      border-radius: 12px;
      object-fit: cover;
      margin-top: 10px;
      border: 1px solid var(--border);
      cursor: pointer;
    }

    .blog-promo-link {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: 10px;
      padding: 9px 11px;
      border-radius: 12px;
      background: rgba(0, 168, 132, 0.12);
      border: 1px solid rgba(0, 168, 132, 0.35);
      color: var(--green);
      text-decoration: none;
      font-size: 12px;
      font-weight: 600;
    }

    .blog-tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 9px;
    }

    .blog-tag {
      font-size: 11px;
      font-weight: 600;
      color: var(--green);
      background: var(--pill-active);
      padding: 2px 8px;
      border-radius: 99px;
    }

    .blog-post-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-top: 11px;
      padding-top: 9px;
      border-top: 1px solid rgba(34, 46, 53, 0.75);
    }

    .blog-action-btn {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text-1);
      border-radius: 10px;
      padding: 6px 10px;
      font-size: 12px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      cursor: pointer;
    }

    .blog-action-btn.liked {
      color: var(--green);
      border-color: rgba(0, 168, 132, 0.5);
      background: var(--pill-active);
    }

    .blog-action-btn.loved {
      color: #fb7185;
      border-color: rgba(251, 113, 133, 0.5);
      background: rgba(244, 63, 94, 0.14);
    }

    #fxStandaloneSupportBtn {
      position: fixed;
      top: 12px;
      right: 12px;
      z-index: 9998;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 7px 12px;
      border-radius: 12px;
      border: 1px solid rgba(244, 63, 94, 0.45);
      background: linear-gradient(90deg, rgba(244, 63, 94, 0.22), rgba(245, 158, 11, 0.22));
      color: #fda4af;
      font-family: system-ui, -apple-system, sans-serif;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
      backdrop-filter: blur(8px);
      transition: transform 0.15s ease, color 0.15s ease;
    }
    #fxStandaloneSupportBtn:hover { color: #ffffff; }
    #fxStandaloneSupportBtn:active { transform: scale(0.95); }

    #fxStandaloneDonateOverlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: rgba(0, 0, 0, 0.82);
      backdrop-filter: blur(4px);
      align-items: center;
      justify-content: center;
      padding: 14px;
      font-family: system-ui, -apple-system, sans-serif;
    }
    #fxStandaloneDonateOverlay.open { display: flex; }

    .fx-donate-card {
      background: #151921;
      border: 1px solid #222733;
      color: #f3f4f6;
      width: 100%;
      max-width: 430px;
      max-height: 92vh;
      overflow-y: auto;
      border-radius: 22px;
      padding: 20px;
      position: relative;
      box-shadow: 0 24px 50px rgba(0, 0, 0, 0.65);
    }

    .fx-donate-close {
      position: absolute;
      top: 14px;
      right: 14px;
      width: 32px;
      height: 32px;
      border-radius: 999px;
      border: 1px solid #222733;
      background: #0b0e14;
      color: #9ca3af;
      font-size: 18px;
      line-height: 1;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .fx-donate-close:hover { color: #ffffff; }

    .fx-donate-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin: 16px 0 14px;
    }

    .fx-donate-tab {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 6px;
      border-radius: 14px;
      border: 1px solid #222733;
      background: #0b0e14;
      color: #d1d5db;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .fx-donate-qr-box {
      background: #0b0e14;
      border: 1px solid rgba(236, 72, 153, 0.45);
      border-radius: 16px;
      padding: 16px;
      text-align: center;
    }

    .fx-donate-qr-frame {
      width: 190px;
      height: 190px;
      margin: 12px auto;
      background: #ffffff;
      border-radius: 14px;
      padding: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }
    .fx-donate-qr-frame img {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }

    .fx-donate-addr-box {
      margin-top: 12px;
      background: #151921;
      border: 1px solid #222733;
      border-radius: 12px;
      padding: 10px;
    }
    .fx-donate-addr-text {
      margin: 6px 0 10px;
      padding: 8px;
      border-radius: 8px;
      background: #0b0e14;
      border: 1px solid #222733;
      color: #e5e7eb;
      font-family: monospace;
      font-size: 11px;
      word-break: break-all;
      user-select: all;
    }
    .fx-donate-copy-btn {
      width: 100%;
      padding: 9px 12px;
      border: none;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    .fx-section-box {
      margin-top: 14px;
      background: #0b0e14;
      border: 1px solid #222733;
      border-radius: 16px;
      padding: 13px;
    }

    .fx-section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
    }

    .fx-section-title {
      font-size: 13px;
      font-weight: 800;
      color: #f3f4f6;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .fx-pill-btn {
      padding: 4px 9px;
      border-radius: 999px;
      border: 1px solid #2a3344;
      background: #151921;
      color: #34d399;
      font-size: 10.5px;
      font-weight: 700;
      cursor: pointer;
    }

    .fx-pill-btn:hover {
      border-color: #34d399;
      color: #ffffff;
    }

    .fx-timer-banner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: linear-gradient(135deg, rgba(16, 185, 129, 0.14), rgba(11, 14, 20, 0.95));
      border: 1px solid rgba(52, 211, 153, 0.35);
      border-radius: 14px;
      padding: 11px 12px;
      cursor: pointer;
    }

    .fx-timer-clock {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 18px;
      font-weight: 800;
      color: #6ee7b7;
      letter-spacing: 0.5px;
    }

    .fx-pkg-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 8px;
    }

    .fx-pkg-card {
      background: #151921;
      border: 1px solid #222733;
      border-radius: 14px;
      padding: 10px 8px;
      text-align: center;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 6px;
      transition: border-color 0.15s, transform 0.12s;
    }

    .fx-pkg-card.selected {
      border-color: #34d399;
      box-shadow: 0 0 0 1px rgba(52, 211, 153, 0.3);
    }

    .fx-pkg-days { font-size: 11px; font-weight: 700; color: #9ca3af; }
    .fx-pkg-usd { font-size: 16px; font-weight: 800; color: #ffffff; }
    .fx-pkg-sub { font-size: 10px; color: #6ee7b7; }

    .fx-input {
      width: 100%;
      background: #151921;
      border: 1px solid #222733;
      border-radius: 10px;
      padding: 8px 10px;
      color: #f3f4f6;
      font-size: 12px;
      outline: none;
    }

    .fx-input:focus { border-color: #34d399; }

    .fx-action-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }

    .fx-btn-pay {
      padding: 9px 10px;
      border-radius: 11px;
      border: none;
      background: #10b981;
      color: #06140f;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    .fx-btn-due {
      padding: 9px 10px;
      border-radius: 11px;
      border: 1px solid rgba(245, 158, 11, 0.45);
      background: rgba(245, 158, 11, 0.16);
      color: #fcd34d;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    .fx-due-item {
      background: #151921;
      border: 1px solid #262d3d;
      border-radius: 13px;
      padding: 10px;
      margin-bottom: 8px;
    }

    .fx-due-item.locked {
      border-color: rgba(99, 102, 241, 0.4);
      background: rgba(30, 27, 75, 0.28);
      opacity: 0.92;
    }

    .fx-moral-box {
      background: rgba(245, 158, 11, 0.08);
      border: 1px solid rgba(245, 158, 11, 0.3);
      border-radius: 14px;
      padding: 11px 12px;
      margin-top: 14px;
      font-size: 11.5px;
      line-height: 1.5;
      color: #e5e7eb;
    }

    .p2p-phrase-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      margin-top: 8px;
    }

    .p2p-phrase-word {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 7px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 11px;
      color: var(--green);
      display: flex;
      gap: 4px;
      align-items: center;
    }

    .p2p-phrase-word span.idx {
      color: var(--text-2);
      font-size: 10px;
    }
  </style>
</head>
<body>
  <div class="app-wrapper">
    <div class="app-shell" id="appShell">

      <div id="toastContainer" class="toast-container"></div>

      <input type="file" id="galleryFileInput" accept="image/*" class="hidden" />
      <input type="file" id="docFileInput" accept="*/*" class="hidden" />
      <input type="file" id="profilePhotoInput" accept="image/*" class="hidden" />
      <input type="file" id="qrGalleryFileInput" accept="image/*" class="hidden" />
      <input type="file" id="blogPostImageInput" accept="image/*" class="hidden" />

      <!-- ==================== MAIN TOP HEADER ==================== -->
      <header class="top-header" id="mainHeader">
        <div class="brand-row">
          <div class="brand-title">
            <span>P2P</span>
            <span class="brand-badge" id="liveNetBadge">Real P2P + Mesh</span>
          </div>
          <div class="header-actions" style="padding-right: 78px;">
            <button type="button" class="icon-btn" id="btnOpenOfflinePacketModal" title="Offline Packet / Outbox">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            </button>
            <button type="button" class="icon-btn" id="btnOpenTopology" title="Mesh Topology">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="5" r="3"/><circle cx="5" cy="19" r="3"/><circle cx="19" cy="19" r="3"/><line x1="10.5" y1="7.5" x2="6.5" y2="16.5"/><line x1="13.5" y1="7.5" x2="17.5" y2="16.5"/><line x1="8" y1="19" x2="16" y2="19"/></svg>
            </button>
          </div>
        </div>

        <div class="mesh-bar">
          <button type="button" class="mesh-pill net-online" id="pill-netstatus" title="Internet / Real P2P Status">
            <span class="status-dot"></span>
            <span id="netStatusText">Net Online</span>
          </button>
          <button type="button" class="mesh-pill active" data-transport="bt" id="pill-bt">
            <span class="status-dot"></span>
            <span>BT Mesh</span>
          </button>
          <button type="button" class="mesh-pill active" data-transport="wifi" id="pill-wifi">
            <span class="status-dot"></span>
            <span>Wi-Fi Direct</span>
          </button>
          <button type="button" class="mesh-pill active" data-transport="p2p" id="pill-p2p">
            <span class="status-dot"></span>
            <span>P2P Net</span>
          </button>
          <button type="button" class="mesh-pill" id="btnInspectNodes" style="margin-left:auto; color:#00a884;">
            <span id="activeNodeCount">100 Nodes</span>
          </button>
        </div>
      </header>

      <!-- ==================== TAB 1: CHATS ==================== -->
      <main id="tab-chats" class="tab-panel">
        <div class="search-box-wrap">
          <div class="search-input-container">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input type="text" id="chatSearchInput" placeholder="Search name, @handle, or number..." />
          </div>
        </div>

        <div class="filter-chips" id="chatFilterChips">
          <button type="button" class="chip active" data-filter="all">All</button>
          <button type="button" class="chip" data-filter="unread">Unread</button>
          <button type="button" class="chip" data-filter="favourites">Favourites</button>
          <button type="button" class="chip" data-filter="groups">Groups</button>
        </div>

        <div id="chatListContainer"></div>

        <button type="button" class="fab-btn" id="btnAddPeerFab" title="New Mesh Peer">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/><line x1="12" y1="7" x2="12" y2="13"/><line x1="9" y1="10" x2="15" y2="10"/></svg>
        </button>
      </main>

      <!-- ==================== TAB 2: UPDATES ==================== -->
      <main id="tab-updates" class="tab-panel hidden">
        <div style="padding:14px 16px;">
          <div class="updates-composer-bar">
            <div class="flex items-center gap-2 min-w-0 flex-1" id="updatesComposerPrompt" style="cursor:pointer;">
              <img id="updatesMyAvatar" class="avatar" src="" alt="Me" style="width:38px; height:38px;" />
              <div class="min-w-0">
                <div style="font-size:13.5px; font-weight:700;">Publish Blog / Channel Post</div>
                <div class="truncate" style="font-size:11.5px; color:var(--text-2);" id="myStatusTextPreview">Share articles, photos, links &amp; status updates</div>
              </div>
            </div>
            <button type="button" class="updates-plus-btn" id="btnOpenBlogComposer" title="Create New Post">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            </button>
          </div>

          <div class="status-strip" id="statusStripContainer"></div>

          <div class="filter-chips" id="blogFilterChips" style="padding:0 0 10px 0;">
            <button type="button" class="chip active" data-bfilter="all">All Posts</button>
            <button type="button" class="chip" data-bfilter="promo">Links &amp; Promo</button>
            <button type="button" class="chip" data-bfilter="photo">Photo Stories</button>
            <button type="button" class="chip" data-bfilter="mine">My Posts</button>
          </div>

          <div id="blogFeedContainer"></div>
        </div>
      </main>

      <!-- ==================== TAB 3: COMMUNITIES ==================== -->
      <main id="tab-communities" class="tab-panel hidden">
        <div style="padding:14px 16px;">
          <div class="chat-row" id="btnCreateNewGroup" style="padding:10px 4px; border-bottom:1px solid var(--border);">
            <div class="avatar" style="border-radius:14px; background:var(--pill-active); color:var(--green);">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            </div>
            <div class="chat-meta">
              <div class="chat-name">New Multi-Hop Mesh Group</div>
              <div class="chat-preview">Chain nearby phones over BT, Wi-Fi &amp; Internet</div>
            </div>
          </div>
          <div style="font-size:12px; font-weight:700; color:var(--text-2); margin:14px 0 8px;">YOUR MESH COMMUNITIES &amp; GROUPS</div>
          <div id="communitiesListContainer"></div>
        </div>
      </main>

      <!-- ==================== TAB 4: CALLS ==================== -->
      <main id="tab-calls" class="tab-panel hidden">
        <div style="padding:14px 16px;">
          <div style="display:grid; grid-template-columns:repeat(4,1fr); gap:8px; margin-bottom:16px;">
            <button type="button" class="btn-secondary" id="btnQuickAudioCall" style="flex-direction:column; padding:11px 4px; border-radius:16px;">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
              <span style="font-size:11px;">Call</span>
            </button>
            <button type="button" class="btn-secondary" id="btnScheduleCall" style="flex-direction:column; padding:11px 4px; border-radius:16px;">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
              <span style="font-size:11px;">Schedule</span>
            </button>
            <button type="button" class="btn-secondary" id="btnOpenKeypad" style="flex-direction:column; padding:11px 4px; border-radius:16px;">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><circle cx="8" cy="5" r="1.5"/><circle cx="12" cy="5" r="1.5"/><circle cx="16" cy="5" r="1.5"/><circle cx="8" cy="10" r="1.5"/><circle cx="12" cy="10" r="1.5"/><circle cx="16" cy="10" r="1.5"/><circle cx="8" cy="15" r="1.5"/><circle cx="12" cy="15" r="1.5"/><circle cx="16" cy="15" r="1.5"/><circle cx="12" cy="20" r="1.5"/></svg>
              <span style="font-size:11px;">Keypad</span>
            </button>
            <button type="button" class="btn-secondary" id="btnQuickVideoCall" style="flex-direction:column; padding:11px 4px; border-radius:16px;">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><polygon points="23 7 16 12 23 17 23 7"/><rect x="1" y="5" width="15" height="14" rx="2" ry="2"/></svg>
              <span style="font-size:11px;">Video</span>
            </button>
          </div>
          <div style="font-size:12px; font-weight:700; color:var(--text-2); margin-bottom:8px;">RECENT P2P CALL LOGS</div>
          <div id="callLogsContainer"></div>
        </div>
      </main>

      <!-- ==================== TAB 5: YOU ==================== -->
      <main id="tab-you" class="tab-panel hidden">
        <div class="profile-banner">
          <div style="width:100%; display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
            <span class="verified-pill" id="livePeerIdBadge">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="20 6 9 17 4 12"/></svg>
              <span>Peer Ready</span>
            </span>
            <div style="display:flex; gap:8px;">
              <button type="button" class="icon-btn" id="btnProfileShareIcon" style="background:var(--surface-2);" title="Share Identity Card">
                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
              </button>
            </div>
          </div>

          <div id="profileStatusBubble" style="background:var(--surface-2); border:1px solid var(--border); padding:5px 14px; border-radius:99px; font-size:12px; color:var(--text-2); margin-bottom:10px; cursor:pointer;">
            Right now I'm on P2P...
          </div>

          <div style="position:relative; cursor:pointer;" id="btnChangeAvatar">
            <img id="profileAvatarImg" src="" alt="Profile" style="width:86px; height:86px; border-radius:50%; object-fit:cover; border:2px solid var(--green);" />
            <span style="position:absolute; bottom:0; right:0; width:28px; height:28px; border-radius:50%; background:var(--green); color:#ffffff; display:flex; align-items:center; justify-content:center; box-shadow:0 2px 8px rgba(0,0,0,0.5);">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
            </span>
          </div>

          <h2 id="profileDisplayName" style="font-size:20px; font-weight:700; margin-top:10px;">Md Sohan (#01)</h2>
          <div style="display:flex; align-items:center; gap:8px; margin-top:4px; font-size:12.5px;">
            <span id="profileHandleText" style="color:var(--green); font-family:monospace; font-weight:600;">@mdsohan</span>
            <span style="color:var(--text-2);">•</span>
            <span id="profilePhoneText" style="color:var(--text-2);">+880 1700-000001</span>
          </div>
          <div id="profilePeerAddressLine" style="margin-top:6px; font-size:11px; color:var(--text-2); font-family:monospace;">P2P ID: initializing...</div>
        </div>

        <div>
          <div class="settings-section-label">Identity &amp; Mesh Security</div>

          <div class="settings-row" id="rowEditProfile">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Account &amp; Custom Number</div>
              <div style="font-size:12px; color:var(--text-2);">Edit display name, @handle &amp; searchable number</div>
            </div>
          </div>

          <div class="settings-row" id="rowDirectP2pConnect">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#25d366" stroke-width="2"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Direct Internet P2P Peer Link</div>
              <div style="font-size:12px; color:var(--text-2);" id="directP2pSubtitle">Connect live over WebRTC Peer ID with another device</div>
            </div>
          </div>

          <div class="settings-row" id="rowQrIdentity">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><path d="M14 14h3v3h-3zM18 18h3v3h-3z"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">QR Code &amp; Instant Peer Scanner</div>
              <div style="font-size:12px; color:var(--text-2);">Show offline QR card or scan from camera/gallery</div>
            </div>
          </div>

          <div class="settings-row" id="rowBackupKey">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">12-Word Phrase Key (E2EE &amp; Recovery)</div>
              <div style="font-size:12px; color:var(--text-2);">Encrypts messages &amp; restores your account on any device</div>
            </div>
          </div>

          <div class="settings-row" id="rowBlockedContacts">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#f15c6d" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Privacy &amp; Blocked Contacts</div>
              <div style="font-size:12px; color:var(--text-2);" id="blockedCountSubtitle">0 contacts blocked</div>
            </div>
          </div>

          <div class="settings-row" id="rowMeshSettings">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M1.42 9a16 16 0 0 1 21.16 0"/><path d="M8.53 16.11a6 6 0 0 1 6.95 0"/><line x1="12" y1="20" x2="12.01" y2="20"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Mesh &amp; Connectivity Settings</div>
              <div style="font-size:12px; color:var(--text-2);" id="meshSettingsSubtitle">BT Mesh • Wi-Fi Direct • P2P Net</div>
            </div>
          </div>

          <div class="settings-row" id="rowRestoreSampleContacts">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Restore 100 Mesh Nodes &amp; Chats</div>
              <div style="font-size:12px; color:var(--text-2);">Reload Nodes #01–#100, chats, media &amp; call history</div>
            </div>
          </div>

          <div class="settings-section-label">Multi-Account &amp; Session</div>

          <div class="settings-row" id="rowSwitchAccount">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="8.5" cy="7" r="4"/><polyline points="17 11 19 13 23 9"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Switch or Add Account</div>
              <div style="font-size:12px; color:var(--text-2);" id="savedAccountsSubtitle">Manage multiple local identities or log in with 12-word phrase</div>
            </div>
          </div>

          <div class="settings-row" id="rowLogoutAccount">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#f15c6d" stroke-width="2"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:700; color:var(--danger);">Log Out</div>
              <div style="font-size:12px; color:var(--text-2);">Sign out of current session to switch or create new ID</div>
            </div>
          </div>

          <div class="settings-section-label">App Information &amp; Legal</div>

          <div class="settings-row" id="rowAboutApp">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600; display:flex; align-items:center; gap:6px;">
                <span>About P2P</span>
                <span style="font-size:10px; background:var(--pill-active); color:var(--green); padding:1px 6px; border-radius:99px; border:1px solid rgba(0,168,132,0.35);">VERIFIED</span>
              </div>
              <div style="font-size:12px; color:var(--text-2);">Version 2.5.0 • Real P2P + Offline Outbox + Mesh</div>
            </div>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
          </div>

          <div class="settings-row" id="rowTermsLegal">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
            <div class="flex-1">
              <div style="font-size:14.5px; font-weight:600;">Terms &amp; Conditions, Privacy &amp; Safety</div>
              <div style="font-size:12px; color:var(--text-2);">Licenses, zero-server disclaimers &amp; security guidelines</div>
            </div>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#8696a0" stroke-width="2"><polyline points="9 18 15 12 9 6"/></svg>
          </div>
        </div>
      </main>

      <!-- ==================== BOTTOM NAVIGATION BAR ==================== -->
      <nav class="bottom-nav" id="bottomNav">
        <button type="button" class="nav-item active" data-tab="chats">
          <div class="nav-pill">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
            <span class="nav-badge" id="navUnreadBadge">2</span>
          </div>
          <span class="nav-label">Chats</span>
        </button>

        <button type="button" class="nav-item" data-tab="updates">
          <div class="nav-pill">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="3"/></svg>
          </div>
          <span class="nav-label">Updates</span>
        </button>

        <button type="button" class="nav-item" data-tab="communities">
          <div class="nav-pill">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
          </div>
          <span class="nav-label">Communities</span>
        </button>

        <button type="button" class="nav-item" data-tab="calls">
          <div class="nav-pill">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          </div>
          <span class="nav-label">Calls</span>
        </button>

        <button type="button" class="nav-item" data-tab="you">
          <div class="nav-pill">
            <img id="navYouAvatar" src="" alt="You" style="width:22px; height:22px; border-radius:50%; object-fit:cover;" />
          </div>
          <span class="nav-label">You</span>
        </button>
      </nav>

      <!-- ==================== FULLSCREEN LOGIN / ACCOUNT SWITCHER VIEW ==================== -->
      <section id="authOverlayView" class="fullscreen-view hidden" style="z-index:55; overflow-y:auto; padding:24px 18px 36px; background:linear-gradient(180deg, #0d1f1b 0%, var(--bg) 45%);">
        <div style="text-align:center; margin-top:10px; margin-bottom:20px;">
          <div style="width:62px; height:62px; border-radius:20px; background:var(--pill-active); border:1px solid rgba(0,168,132,0.45); color:var(--green); display:inline-flex; align-items:center; justify-content:center; margin-bottom:10px;">
            <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="5" r="3"/><circle cx="5" cy="19" r="3"/><circle cx="19" cy="19" r="3"/><line x1="10.5" y1="7.5" x2="6.5" y2="16.5"/><line x1="13.5" y1="7.5" x2="17.5" y2="16.5"/><line x1="8" y1="19" x2="16" y2="19"/></svg>
          </div>
          <h1 style="font-size:24px; font-weight:800;">P2P Login</h1>
          <p style="font-size:12.5px; color:var(--text-2); margin-top:4px;">Real P2P Chat &amp; Calls • 12-Word Phrase Identity</p>
        </div>

        <div style="background:var(--surface); border:1px solid var(--border); border-radius:18px; padding:14px; margin-bottom:14px;">
          <div style="font-size:11.5px; font-weight:700; color:var(--green); text-transform:uppercase; margin-bottom:8px;">Saved Local Device Accounts</div>
          <div id="savedAccountsListContainer"></div>
        </div>

        <div style="background:var(--surface); border:1px solid var(--border); border-radius:18px; padding:14px; margin-bottom:14px;">
          <div style="font-size:13px; font-weight:700; margin-bottom:10px;">Create New Mesh Account (Generates 12-Word Phrase)</div>
          <div class="form-group">
            <label class="form-label">Display Name</label>
            <input type="text" id="authNewName" class="form-input" placeholder="e.g. Jordan Vance" />
          </div>
          <div class="form-group">
            <label class="form-label">Unique @handle</label>
            <input type="text" id="authNewHandle" class="form-input" placeholder="e.g. @jordan_mesh" />
          </div>
          <div class="form-group">
            <label class="form-label">Custom Searchable Number</label>
            <input type="text" id="authNewPhone" class="form-input" placeholder="e.g. +880 1711-000000" />
          </div>
          <button type="button" class="btn-primary" id="btnAuthCreateAccount">Create &amp; Log In</button>
        </div>

        <div style="background:var(--surface); border:1px solid var(--border); border-radius:18px; padding:14px;">
          <div style="font-size:13px; font-weight:700; margin-bottom:6px;">Log In with 12-Word Phrase Key</div>
          <p style="font-size:11.5px; color:var(--text-2); margin-bottom:8px;">Enter your 12-word phrase key to log in and restore your full account.</p>
          <textarea id="authImportKeyInput" rows="3" class="form-input" style="font-family:monospace; font-size:12px; margin-bottom:10px; resize:none;" placeholder="word1 word2 word3 word4 word5 word6 word7 word8 word9 word10 word11 word12"></textarea>
          <button type="button" class="btn-secondary" id="btnAuthImportKey">Log In with 12-Word Phrase</button>
        </div>
      </section>

      <!-- ==================== FULLSCREEN CHAT CONVERSATION VIEW ==================== -->
      <section id="chatView" class="fullscreen-view chat-wallpaper hidden">
        <div class="chat-header">
          <button type="button" class="icon-btn" id="btnBackFromChat" title="Back">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
          </button>

          <div id="chatHeaderProfileTrigger" class="flex items-center gap-2 flex-1 min-w-0" style="cursor:pointer;">
            <img id="activeChatAvatar" src="" alt="Avatar" class="avatar" style="width:38px; height:38px;" />
            <div class="flex-1 min-w-0">
              <div id="activeChatName" class="truncate" style="font-size:15px; font-weight:700;">Contact Name</div>
              <div id="activeChatSubtitle" class="truncate" style="font-size:11px; color:var(--green);">Real P2P + Offline Outbox • Seen Stops Relay</div>
            </div>
          </div>

          <button type="button" class="icon-btn" id="btnChatVideoCall" title="Video Call">
            <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="23 7 16 12 23 17 23 7"/><rect x="1" y="5" width="15" height="14" rx="2" ry="2"/></svg>
          </button>
          <button type="button" class="icon-btn" id="btnChatAudioCall" title="Voice Call">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          </button>
          <button type="button" class="icon-btn" id="btnChatMoreMenu" title="More Options">
            <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="5" r="1.5"/><circle cx="12" cy="12" r="1.5"/><circle cx="12" cy="19" r="1.5"/></svg>
          </button>

          <div id="chatDropdownMenu" class="dropdown-menu hidden">
            <button type="button" class="dropdown-item" id="menuConnectPeerId">
              <span>Link Live Peer ID</span>
            </button>
            <button type="button" class="dropdown-item" id="menuViewContactInfo">
              <span>View Contact &amp; Media</span>
            </button>
            <button type="button" class="dropdown-item" id="menuToggleFavourite">
              <span id="menuFavLabel">Add to Favourites</span>
            </button>
            <button type="button" class="dropdown-item" id="menuClearChat">
              <span>Clear Messages</span>
            </button>
            <button type="button" class="dropdown-item" id="menuBlockToggle" style="color:var(--danger);">
              <span id="menuBlockLabel">Block Contact</span>
            </button>
          </div>
        </div>

        <div id="messagesContainer" class="messages-area"></div>

        <div id="chatBlockedFooter" class="blocked-banner hidden">
          You blocked this contact. <strong style="color:var(--green);">Tap to unblock</strong>
        </div>

        <div id="chatComposerBar" class="chat-composer">
          <div class="composer-pill">
            <input type="text" id="messageInput" placeholder="Type message (works online & offline)..." autocomplete="off" />
            <span id="recordingTimerBadge" class="hidden" style="color:var(--danger); font-size:12px; font-weight:700; font-family:monospace;">0:00</span>
            <button type="button" class="icon-btn" id="btnOpenAttach" style="width:32px; height:32px; color:var(--text-2);" title="Attach">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"/></svg>
            </button>
            <button type="button" class="icon-btn" id="btnChatCamera" style="width:32px; height:32px; color:var(--text-2);" title="Camera">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
            </button>
          </div>
          <button type="button" class="send-mic-btn" id="btnSendOrMic" title="Send or Record Voice">
            <svg id="iconMic" width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="23"/><line x1="8" y1="23" x2="16" y2="23"/></svg>
            <svg id="iconSend" class="hidden" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          </button>
        </div>
      </section>

      <!-- ==================== FULLSCREEN CONTACT INFO & SHARED MEDIA GALLERY ==================== -->
      <section id="contactInfoView" class="fullscreen-view hidden" style="z-index:35; overflow-y:auto;">
        <div class="chat-header">
          <button type="button" class="icon-btn" id="btnCloseContactInfo">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
          </button>
          <span style="font-size:16px; font-weight:700;">Contact Info &amp; Shared Media</span>
        </div>

        <div style="padding:20px 16px; display:flex; flex-direction:column; align-items:center; text-align:center; border-bottom:1px solid var(--border); background:var(--surface);">
          <img id="infoAvatar" src="" alt="Avatar" style="width:88px; height:88px; border-radius:50%; object-fit:cover; border:2px solid var(--green);" />
          <h2 id="infoName" style="font-size:20px; font-weight:700; margin-top:10px;">Name</h2>
          <div id="infoHandlePhone" style="font-size:13px; color:var(--green); font-family:monospace; margin-top:3px;">@handle • +880...</div>
          <div id="infoHops" style="font-size:12px; color:var(--text-2); margin-top:4px;">Direct P2P Mesh Node</div>

          <div style="display:grid; grid-template-columns:repeat(3,1fr); gap:10px; width:100%; margin-top:16px;">
            <button type="button" class="btn-secondary" id="btnInfoAudioCall">Audio Call</button>
            <button type="button" class="btn-secondary" id="btnInfoVideoCall">Video Call</button>
            <button type="button" class="btn-secondary" id="btnInfoSearchChat">Message</button>
          </div>
        </div>

        <div style="padding:14px 16px;">
          <div style="font-size:12px; font-weight:700; color:var(--text-2); margin-bottom:10px;">SHARED MEDIA, DOCS &amp; AUDIO</div>
          <div class="filter-chips" style="padding:0 0 12px 0;" id="galleryFilterTabs">
            <button type="button" class="chip active" data-gfilter="all">All</button>
            <button type="button" class="chip" data-gfilter="media">Photos &amp; Media</button>
            <button type="button" class="chip" data-gfilter="docs">Docs &amp; APK</button>
            <button type="button" class="chip" data-gfilter="links">Links &amp; Audio</button>
          </div>
          <div id="sharedGalleryContainer"></div>
        </div>

        <div style="padding:10px 16px 32px;">
          <button type="button" class="btn-danger" id="btnInfoBlockAction">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/></svg>
            <span id="btnInfoBlockText">Block Contact</span>
          </button>
        </div>
      </section>

      <!-- ==================== ACTIVE VOICE / VIDEO CALL OVERLAY ==================== -->
      <section id="activeCallView" class="fullscreen-view hidden" style="z-index:50; background:linear-gradient(180deg, #0c221d 0%, var(--bg) 100%); justify-content:space-between; padding:36px 20px 44px; text-align:center;">
        <div>
          <span id="callModeBadge" class="brand-badge" style="font-size:11px; padding:4px 12px;">ENCRYPTED P2P VOICE CALL</span>
          <div style="margin-top:26px;">
            <img id="callPeerAvatar" src="" alt="Peer" style="width:96px; height:96px; border-radius:50%; object-fit:cover; border:3px solid var(--green); margin:0 auto;" />
            <h2 id="callPeerName" style="font-size:22px; font-weight:700; margin-top:14px;">Peer Name</h2>
            <p id="callTimerText" style="font-size:14px; color:var(--green); margin-top:6px; font-family:monospace;">Connecting via P2P...</p>
          </div>
          <div id="videoPreviewBox" class="hidden" style="margin:18px auto 0; width:100%; max-width:300px; height:190px; border-radius:18px; background:#050a0d; border:1px solid var(--border); display:flex; align-items:center; justify-content:center; overflow:hidden;">
            <video id="callLocalVideo" autoplay muted playsinline style="width:100%; height:100%; object-fit:cover;"></video>
          </div>
        </div>

        <div style="display:flex; align-items:center; justify-content:center; gap:20px;">
          <button type="button" class="icon-btn" id="btnToggleMuteCall" style="width:54px; height:54px; background:var(--surface-2);">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/></svg>
          </button>
          <button type="button" class="icon-btn" id="btnEndCall" style="width:64px; height:64px; background:var(--danger); color:#fff;">
            <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3"><path d="M10.68 13.31a16 16 0 0 0 3.41 2.6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.42 19.42 0 0 1-3.33-2.67m-2.67-3.34a19.79 19.79 0 0 1-3.07-8.63A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91"/><line x1="23" y1="1" x2="1" y2="23"/></svg>
          </button>
          <button type="button" class="icon-btn" id="btnToggleSpeakerCall" style="width:54px; height:54px; background:var(--surface-2);">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/></svg>
          </button>
        </div>
      </section>

      <!-- ==================== MODALS ==================== -->

      <!-- Direct Internet P2P Peer Link Modal -->
      <div id="modalDirectPeer" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:16px; color:var(--green);">Real Internet P2P Link</strong>
            <button type="button" class="icon-btn" data-close-modal="modalDirectPeer">✕</button>
          </div>
          <p style="font-size:12px; color:var(--text-2); margin-bottom:10px; line-height:1.45;">
            When internet is connected, your device gets a live Peer ID below. Share it with another phone/browser or paste their Peer ID to send encrypted real-time messages directly.
          </p>
          <div class="legal-block">
            <h4>Your Live Peer ID</h4>
            <div id="myLivePeerIdBox" style="font-family:monospace; font-size:12px; color:#25d366; word-break:break-all; margin-bottom:8px;">Connecting...</div>
            <button type="button" class="btn-secondary" id="btnCopyLivePeerId">Copy My Peer ID</button>
          </div>
          <div class="form-group">
            <label class="form-label">Connect to Remote Peer ID</label>
            <input type="text" id="remotePeerIdInput" class="form-input" style="font-family:monospace;" placeholder="Paste friend's Peer ID..." />
          </div>
          <button type="button" class="btn-primary" id="btnConnectRemotePeer">Connect &amp; Start Live Chat</button>
        </div>
      </div>

      <!-- Offline Outbox & Packet Transfer Modal -->
      <div id="modalOfflinePacket" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:16px; color:var(--green);">Offline Outbox &amp; Packet Sync</strong>
            <button type="button" class="icon-btn" data-close-modal="modalOfflinePacket">✕</button>
          </div>
          <p style="font-size:12px; color:var(--text-2); margin-bottom:10px; line-height:1.45;">
            When internet is off, outgoing messages wait in your offline queue and send automatically once internet returns—or you can copy/paste a portable Mesh Packet between devices offline.
          </p>
          <div class="legal-block">
            <h4>Queued Offline Messages</h4>
            <p id="offlineQueueSummaryText">0 queued messages waiting for network.</p>
            <button type="button" class="btn-secondary" id="btnFlushOfflineQueueNow" style="margin-top:8px;">Flush / Sync Queue Now</button>
          </div>
          <div class="form-group">
            <label class="form-label">Export Latest Chat Packet (Offline Transfer)</label>
            <textarea id="exportPacketBox" rows="3" class="form-input" style="font-family:monospace; font-size:11px; resize:none;" readonly></textarea>
            <button type="button" class="btn-secondary" id="btnCopyPacketJson" style="margin-top:6px;">Copy Packet</button>
          </div>
          <div class="form-group">
            <label class="form-label">Import / Receive Packet from Another Device</label>
            <textarea id="importPacketBox" rows="3" class="form-input" style="font-family:monospace; font-size:11px; resize:none;" placeholder="Paste P2P packet here..."></textarea>
            <button type="button" class="btn-primary" id="btnImportPacketJson" style="margin-top:6px;">Receive &amp; Decrypt Packet</button>
          </div>
        </div>
      </div>

      <div id="modalAttach" class="modal-backdrop hidden">
        <div class="modal-card">
          <div class="attach-grid">
            <button type="button" class="attach-item" id="attGallery">
              <div class="attach-circle" style="background:#7f66ff;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
              </div>
              <span>Gallery</span>
            </button>
            <button type="button" class="attach-item" id="attCamera">
              <div class="attach-circle" style="background:#ff2e74;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
              </div>
              <span>Camera</span>
            </button>
            <button type="button" class="attach-item" id="attLocation">
              <div class="attach-circle" style="background:#00a884;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              </div>
              <span>Location</span>
            </button>
            <button type="button" class="attach-item" id="attContact">
              <div class="attach-circle" style="background:#009de2;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
              </div>
              <span>Contact</span>
            </button>
            <button type="button" class="attach-item" id="attDocument">
              <div class="attach-circle" style="background:#5157ae;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
              </div>
              <span>Document</span>
            </button>
            <button type="button" class="attach-item" id="attPoll">
              <div class="attach-circle" style="background:#ffbc38;">
                <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
              </div>
              <span>Poll</span>
            </button>
          </div>
        </div>
      </div>

      <div id="modalCamera" class="modal-backdrop hidden">
        <div class="modal-card" style="text-align:center;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:15px;">Mesh Camera Capture</strong>
            <button type="button" class="icon-btn" data-close-modal="modalCamera">✕</button>
          </div>
          <div style="width:100%; height:240px; background:#050a0d; border-radius:16px; overflow:hidden; position:relative; display:flex; align-items:center; justify-content:center; border:1px solid var(--border);">
            <video id="cameraVideoEl" autoplay playsinline style="width:100%; height:100%; object-fit:cover;"></video>
            <div id="cameraFallbackNotice" class="hidden" style="padding:16px; color:var(--text-2); font-size:12px;">
              Camera preview standby — tap <strong>Capture &amp; Send Photo</strong> to generate a stamped P2P snapshot.
            </div>
          </div>
          <button type="button" class="btn-primary" id="btnCaptureSnapshot" style="margin-top:12px;">Capture &amp; Send Photo</button>
        </div>
      </div>

      <div id="modalQrCode" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px; color:var(--green);">Mesh QR Identity</strong>
            <button type="button" class="icon-btn" data-close-modal="modalQrCode">✕</button>
          </div>

          <div style="display:grid; grid-template-columns:1fr 1fr; gap:6px; background:var(--bg); padding:4px; border-radius:14px; border:1px solid var(--border); margin-bottom:14px;">
            <button type="button" id="qrSubTabMy" class="chip active" style="padding:8px; border-radius:10px;">My Code</button>
            <button type="button" id="qrSubTabScan" class="chip" style="padding:8px; border-radius:10px;">Scan Code</button>
          </div>

          <div id="qrViewMy" style="text-align:center;">
            <div style="background:var(--bg); border:1px solid var(--border); border-radius:20px; padding:16px;">
              <img id="qrAvatarPreview" src="" alt="Me" style="width:52px; height:52px; border-radius:50%; object-fit:cover; border:2px solid var(--green); margin:0 auto;" />
              <div id="qrNamePreview" style="font-size:16px; font-weight:700; margin-top:6px;">Md Sohan (#01)</div>
              <div id="qrHandlePreview" style="font-size:12px; color:var(--green); font-family:monospace;">@mdsohan</div>
              <div id="qrPhonePreview" style="font-size:11px; color:var(--text-2); margin-bottom:12px;">+880 1700-000001</div>

              <div style="display:inline-block; background:#ffffff; padding:12px; border-radius:16px;">
                <canvas id="myQrCanvas" width="180" height="180" style="display:block;"></canvas>
              </div>
              <p style="font-size:11px; color:var(--text-2); margin-top:10px;">
                Offline cryptographic QR code containing your identity &amp; live Peer ID.
              </p>
            </div>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:12px;">
              <button type="button" class="btn-primary" id="btnSaveQrPng">Download QR PNG</button>
              <button type="button" class="btn-secondary" id="btnCopyMyLink">Copy My Link</button>
            </div>
          </div>

          <div id="qrViewScan" class="hidden" style="text-align:center;">
            <div style="width:100%; height:210px; background:#050a0d; border-radius:18px; overflow:hidden; position:relative; display:flex; align-items:center; justify-content:center; border:1px solid var(--border);">
              <video id="qrScanVideo" autoplay playsinline style="width:100%; height:100%; object-fit:cover;"></video>
              <div id="qrScanFallback" class="hidden" style="padding:16px; color:var(--text-2); font-size:12px;">
                Camera scanner standby. Pick a QR image from your gallery or tap a quick peer below.
              </div>
              <div style="position:absolute; width:140px; height:140px; border:2px solid var(--green); border-radius:16px; pointer-events:none;"></div>
            </div>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:12px;">
              <button type="button" class="btn-secondary" id="btnScanFromGallery" style="color:var(--green); border-color:rgba(0,168,132,0.45);">Scan from Gallery</button>
              <button type="button" class="btn-primary" id="btnDemoQrScan">Quick Scan Peer</button>
            </div>
          </div>
        </div>
      </div>

      <div id="modalAddPeer" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Connect New Mesh / P2P Peer</strong>
            <button type="button" class="icon-btn" data-close-modal="modalAddPeer">✕</button>
          </div>
          <div class="form-group">
            <label class="form-label">Peer Display Name</label>
            <input type="text" id="newPeerName" class="form-input" placeholder="e.g. Friend Sohan" />
          </div>
          <div class="form-group">
            <label class="form-label">Unique @handle</label>
            <input type="text" id="newPeerHandle" class="form-input" placeholder="e.g. @friend_p2p" />
          </div>
          <div class="form-group">
            <label class="form-label">Custom Searchable Number</label>
            <input type="text" id="newPeerPhone" class="form-input" placeholder="e.g. +880 1719-000105" />
          </div>
          <div class="form-group">
            <label class="form-label">Remote Peer ID (Optional for Live Internet P2P)</label>
            <input type="text" id="newPeerRemoteId" class="form-input" style="font-family:monospace;" placeholder="Paste friend's live Peer ID if online" />
          </div>
          <button type="button" class="btn-primary" id="btnConfirmAddPeer">Connect &amp; Start Chat</button>
        </div>
      </div>

      <div id="modalEditProfile" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Edit Decentralized Profile</strong>
            <button type="button" class="icon-btn" data-close-modal="modalEditProfile">✕</button>
          </div>
          <div class="form-group">
            <label class="form-label">Display Name</label>
            <input type="text" id="editNameInput" class="form-input" />
          </div>
          <div class="form-group">
            <label class="form-label">Unique @handle (1 per user)</label>
            <input type="text" id="editHandleInput" class="form-input" />
          </div>
          <div class="form-group">
            <label class="form-label">Custom Searchable Phone Number</label>
            <input type="text" id="editPhoneInput" class="form-input" />
          </div>
          <div class="form-group">
            <label class="form-label">Status Bio</label>
            <input type="text" id="editStatusInput" class="form-input" />
          </div>
          <button type="button" class="btn-primary" id="btnSaveProfile">Save Changes Locally</button>
        </div>
      </div>

      <div id="modalEncryptedKey" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:16px; color:var(--green);" id="keyModalTitle">12-Word Phrase Key</strong>
            <button type="button" class="icon-btn" data-close-modal="modalEncryptedKey">✕</button>
          </div>
          <p style="font-size:12px; color:var(--text-2); margin-bottom:8px; line-height:1.45;">
            Decentralized single key: Used for AES-GCM encryption and account restore on any device.
          </p>

          <div id="youPhraseWordsGrid" class="p2p-phrase-grid"></div>

          <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:12px;">
            <button type="button" class="btn-primary" id="btnCopyEncryptedKey">Copy 12 Words</button>
            <button type="button" class="btn-secondary" id="btnSaveEncryptedKeyFile">Save .txt Backup</button>
          </div>

          <div style="margin-top:12px; padding-top:10px; border-top:1px solid var(--border);">
            <label class="form-label">Restore / Log In with 12-Word Phrase Key</label>
            <textarea id="encryptedKeyBox" rows="3" class="form-input" style="font-family:monospace; font-size:12px; resize:none;" placeholder="Enter 12 words separated by spaces..."></textarea>
            <button type="button" class="btn-secondary" id="btnApplyRestoreKey" style="margin-top:8px;">Restore Account from 12-Word Phrase</button>
          </div>
        </div>
      </div>

      <div id="modalMeshSettings" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:16px; color:var(--green);">Mesh &amp; Connectivity Settings</strong>
            <button type="button" class="icon-btn" data-close-modal="modalMeshSettings">✕</button>
          </div>
          <p style="font-size:12px; color:var(--text-2); margin-bottom:12px;">
            Toggle transport channels. When internet is connected, messages send via live P2P/WebRTC; when offline, messages queue locally and can also move via offline packets.
          </p>
          <div style="display:flex; flex-direction:column; gap:8px;">
            <button type="button" class="btn-secondary" id="modalToggleBt" style="justify-content:space-between;">
              <span>Bluetooth Low Energy (BT Mesh)</span>
              <span id="modalBtState" style="color:var(--green); font-weight:700;">ON</span>
            </button>
            <button type="button" class="btn-secondary" id="modalToggleWifi" style="justify-content:space-between;">
              <span>Wi-Fi Direct Local Peer Link</span>
              <span id="modalWifiState" style="color:var(--green); font-weight:700;">ON</span>
            </button>
            <button type="button" class="btn-secondary" id="modalToggleP2p" style="justify-content:space-between;">
              <span>P2P Internet / WebRTC Relay</span>
              <span id="modalP2pState" style="color:var(--green); font-weight:700;">ON</span>
            </button>
          </div>
          <button type="button" class="btn-primary" data-close-modal="modalMeshSettings" style="margin-top:14px;">Save &amp; Close</button>
        </div>
      </div>

      <div id="modalTopology" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <strong style="font-size:16px; color:var(--green);">Real P2P + Mesh Relay Engine</strong>
            <button type="button" class="icon-btn" data-close-modal="modalTopology">✕</button>
          </div>
          <p style="font-size:12px; color:var(--text-2); margin-bottom:12px;">
            Uses real internet P2P connections when online, queues messages safely when offline, and halts remaining relays once seen.
          </p>
          <div style="background:var(--bg); border:1px solid var(--border); border-radius:14px; padding:12px; font-size:12px; display:flex; flex-direction:column; gap:8px;">
            <div class="flex justify-between"><span>Network State</span><span style="color:var(--green);" id="topoNetState">Checking...</span></div>
            <div class="flex justify-between"><span>Source Node</span><span style="color:var(--green);">#01 (You - @mdsohan)</span></div>
            <div class="flex justify-between"><span>Offline Outbox Queue</span><span style="color:var(--green);" id="topoOutboxCount">0 Queued</span></div>
            <div class="flex justify-between"><span>Encryption</span><span style="color:var(--green);">AES-GCM (12-Word Key)</span></div>
            <div class="flex justify-between"><span>Active Relay Paths</span><span style="color:var(--green);" id="topoPendingRelayCount">0 Active</span></div>
          </div>
          <button type="button" class="btn-primary" data-close-modal="modalTopology" style="margin-top:14px;">Done</button>
        </div>
      </div>

      <div id="modalNewGroup" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Create Mesh Group</strong>
            <button type="button" class="icon-btn" data-close-modal="modalNewGroup">✕</button>
          </div>
          <div class="form-group">
            <label class="form-label">Group Subject</label>
            <input type="text" id="newGroupNameInput" class="form-input" placeholder="e.g. Local Mesh Relay Squad" />
          </div>
          <button type="button" class="btn-primary" id="btnConfirmCreateGroup">Create Group</button>
        </div>
      </div>

      <div id="modalPoll" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Create P2P Poll</strong>
            <button type="button" class="icon-btn" data-close-modal="modalPoll">✕</button>
          </div>
          <div class="form-group">
            <label class="form-label">Question</label>
            <input type="text" id="pollQuestionInput" class="form-input" placeholder="Ask a question..." />
          </div>
          <div class="form-group">
            <label class="form-label">Option 1</label>
            <input type="text" id="pollOpt1Input" class="form-input" placeholder="Yes, connect via Mesh" />
          </div>
          <div class="form-group">
            <label class="form-label">Option 2</label>
            <input type="text" id="pollOpt2Input" class="form-input" placeholder="Use Wi-Fi Direct" />
          </div>
          <button type="button" class="btn-primary" id="btnSendPoll">Send Poll</button>
        </div>
      </div>

      <div id="modalKeypad" class="modal-backdrop hidden">
        <div class="modal-card" style="text-align:center;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
            <strong style="font-size:15px;">Mesh P2P Dialer</strong>
            <button type="button" class="icon-btn" data-close-modal="modalKeypad">✕</button>
          </div>
          <input type="text" id="keypadInput" class="form-input" style="text-align:center; font-size:18px; font-weight:700; margin-bottom:12px;" placeholder="+880 17XX-XXXXXX or @handle" />
          <div style="display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-bottom:12px;" id="keypadGrid"></div>
          <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
            <button type="button" class="btn-primary" id="btnKeypadAudioCall">Voice Call</button>
            <button type="button" class="btn-secondary" id="btnKeypadVideoCall">Video Call</button>
          </div>
        </div>
      </div>

      <div id="modalBlockedList" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Blocked Contacts</strong>
            <button type="button" class="icon-btn" data-close-modal="modalBlockedList">✕</button>
          </div>
          <div id="blockedModalItems"></div>
        </div>
      </div>

      <div id="modalAboutApp" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">About P2P</strong>
            <button type="button" class="icon-btn" data-close-modal="modalAboutApp">✕</button>
          </div>

          <div style="text-align:center; padding:12px 8px 16px;">
            <h3 style="font-size:19px; font-weight:800;">P2P</h3>
            <div style="font-size:12px; color:var(--text-2); margin-top:2px;">Real P2P Chat &amp; Calls • Version 2.5.0</div>
          </div>

          <div class="legal-block">
            <h4>Internet + Offline Dual Mode</h4>
            <p>When internet is active, messages route over live peer-to-peer WebRTC/PeerJS connections and cross-tab channels. When offline, messages save locally in your outbox queue and sync when online or via portable packets.</p>
          </div>

          <div class="legal-block">
            <h4>Seen-Stop Relay Control</h4>
            <p>Once a message is delivered/seen by the recipient, remaining relay loops stop automatically.</p>
          </div>

          <button type="button" class="btn-primary" data-close-modal="modalAboutApp" style="margin-top:6px;">Close</button>
        </div>
      </div>

      <div id="modalTermsLegal" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px;">Terms &amp; Conditions, Privacy &amp; Safety</strong>
            <button type="button" class="icon-btn" data-close-modal="modalTermsLegal">✕</button>
          </div>

          <div class="warning-banner">
            <strong>Self-Custody Warning:</strong> Keep your <strong>12-Word Phrase Key</strong> safe. Clearing browser/app data without your 12-word phrase will erase local keys.
          </div>

          <div class="legal-block">
            <h4>1. Local Storage &amp; Encryption</h4>
            <p>Chats, keys, and outbox queues are stored locally on your device and encrypted using keys derived from your 12-word phrase.</p>
          </div>

          <div class="legal-block">
            <h4>2. Direct Peer Connections</h4>
            <p>Live internet peer connections use WebRTC/PeerJS between connected peers without storing chat history on external servers.</p>
          </div>

          <button type="button" class="btn-primary" data-close-modal="modalTermsLegal" style="margin-top:6px;">I Understand &amp; Accept</button>
        </div>
      </div>

      <div id="modalLightbox" class="modal-backdrop hidden" style="background:rgba(0,0,0,0.94); z-index:90;">
        <div style="width:100%; max-width:420px; text-align:center;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
            <span id="lightboxTitle" style="font-size:13px; color:var(--text-1);">Shared Photo</span>
            <button type="button" class="icon-btn" data-close-modal="modalLightbox">✕</button>
          </div>
          <img id="lightboxImg" src="" alt="Preview" style="max-width:100%; max-height:74vh; border-radius:14px; object-fit:contain;" />
        </div>
      </div>

      <div id="modalCreateBlogPost" class="modal-backdrop hidden">
        <div class="modal-card">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong style="font-size:16px; color:var(--green);">New Blog / Channel Post</strong>
            <button type="button" class="icon-btn" data-close-modal="modalCreateBlogPost">✕</button>
          </div>

          <div class="form-group">
            <label class="form-label">Channel or Author Name</label>
            <input type="text" id="blogChannelInput" class="form-input" placeholder="e.g. Mesh Dispatch or your name" />
          </div>

          <div class="form-group">
            <label class="form-label">Headline / Title</label>
            <input type="text" id="blogTitleInput" class="form-input" placeholder="e.g. Offline P2P Relay Notes" />
          </div>

          <div class="form-group">
            <label class="form-label">Post Content / Article</label>
            <textarea id="blogBodyInput" rows="4" class="form-input" style="resize:none;" placeholder="Write your blog update, announcement, or promotion..."></textarea>
          </div>

          <div class="form-group">
            <label class="form-label">Photo (Upload or Image URL)</label>
            <div style="display:flex; gap:8px;">
              <input type="text" id="blogImageUrlInput" class="form-input" placeholder="https://... or upload image" />
              <button type="button" class="btn-secondary" id="btnPickBlogImageFile" style="width:auto; white-space:nowrap;">Upload</button>
            </div>
            <div id="blogComposerImgPreviewWrap" class="hidden" style="margin-top:8px; position:relative;">
              <img id="blogComposerImgPreview" src="" alt="Preview" style="width:100%; max-height:140px; border-radius:12px; object-fit:cover; border:1px solid var(--border);" />
              <button type="button" id="btnClearBlogComposerImg" class="chip" style="margin-top:6px; color:var(--danger);">Remove Image</button>
            </div>
          </div>

          <div class="form-group">
            <label class="form-label">Website / Promotion Link (Optional)</label>
            <input type="text" id="blogLinkUrlInput" class="form-input" placeholder="https://example.org/project" />
          </div>

          <div class="form-group">
            <label class="form-label">Tags (comma separated)</label>
            <input type="text" id="blogTagsInput" class="form-input" placeholder="mesh, p2p, blog" />
          </div>

          <div class="form-group" style="display:flex; align-items:center; gap:8px;">
            <input type="checkbox" id="blogAlsoSetStatusCheck" checked style="width:16px; height:16px; accent-color:#00a884;" />
            <label for="blogAlsoSetStatusCheck" style="font-size:12px; color:var(--text-2); cursor:pointer;">Also update my Status strip with this post</label>
          </div>

          <button type="button" class="btn-primary" id="btnPublishBlogPost">Publish Post to Feed</button>
        </div>
      </div>

      <div id="fxUsdDetailModal" class="modal-backdrop hidden" style="z-index:10002;">
        <div class="modal-card" style="background:#151921; border-color:#262f40; color:#f3f4f6;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
            <strong id="fxDetailModalTitle" style="font-size:15px; color:#6ee7b7;">Dollar Package &amp; Due Details</strong>
            <button type="button" class="icon-btn" id="fxCloseDetailModalBtn" style="color:#9ca3af;">✕</button>
          </div>
          <div id="fxDetailModalBody" style="font-size:12.5px; line-height:1.55; color:#d1d5db;"></div>
          <button type="button" class="btn-primary" id="fxDoneDetailModalBtn" style="margin-top:14px;">Close Details</button>
        </div>
      </div>

    </div>
  </div>

  <button type="button" id="fxStandaloneSupportBtn" onclick="openStandaloneDonateModal()">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="rgba(251, 113, 133, 0.35)" stroke="#fb7185" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7Z"></path>
    </svg>
    <span>Support</span>
  </button>

  <div id="fxStandaloneDonateOverlay" onclick="if(event.target === this) closeStandaloneDonateModal()">
    <div class="fx-donate-card">
      <button type="button" class="fx-donate-close" onclick="closeStandaloneDonateModal()" aria-label="Close">&times;</button>

      <div style="text-align: center;">
        <div style="font-size: 19px; font-weight: 800; color: #fb7185;">&#10084;&#65039; Support &amp; Dollar Recharge</div>
        <div style="font-size: 12px; color: #9ca3af; margin-top: 4px;">USD ($) Packages • Self &amp; Friend Recharge • Due &amp; 30-Day TxnID Lock</div>
      </div>

      <div class="fx-donate-tabs">
        <button type="button" id="fx-tab-bkash" class="fx-donate-tab" onclick="selectStandaloneDonate('bkash')">
          <span style="font-size: 14px; font-weight: 800; color: #f472b6;">QR</span>
          <span>bKash</span>
        </button>
        <button type="button" id="fx-tab-btc" class="fx-donate-tab" onclick="selectStandaloneDonate('btc')">
          <span style="font-size: 16px; font-weight: 800; color: #fbbf24;">&#8383;</span>
          <span>BTC</span>
        </button>
        <button type="button" id="fx-tab-trc20" class="fx-donate-tab" onclick="selectStandaloneDonate('trc20')">
          <span style="font-size: 16px; font-weight: 800; color: #34d399;">&#8366;</span>
          <span>USD TRC20</span>
        </button>
      </div>

      <div id="fx-qr-card" class="fx-donate-qr-box">
        <span id="fx-qr-badge" style="display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 11px; font-weight: 700; background: rgba(236, 72, 153, 0.16); color: #f9a8d4;">
          bKash Payment
        </span>

        <div class="fx-donate-qr-frame">
          <img id="fx-qr-img" src="https://lh3.googleusercontent.com/d/1GLKY3ibK-VjkvwCi4UdoVgged4k2x_0z" alt="Donation QR Code">
        </div>

        <div id="fx-qr-caption" style="font-size: 12px; font-weight: 600; color: #f9a8d4;">
          Scan QR code with bKash app to donate
        </div>

        <div id="fx-addr-wrap" class="fx-donate-addr-box" style="display: none;">
          <div style="font-size: 10px; text-transform: uppercase; letter-spacing: 0.06em; color: #9ca3af;">Wallet Address</div>
          <div id="fx-addr-val" class="fx-donate-addr-text">bc1qc0wpz2lwsfq7497jexe5uz2uzxd4hz2wjns8w6</div>
          <button type="button" id="fx-copy-addr-btn" class="fx-donate-copy-btn" onclick="copyStandaloneDonateAddress()">
            <span id="fx-copy-addr-text">Copy Address</span>
          </button>
        </div>
      </div>

      <div class="fx-section-box">
        <div class="fx-timer-banner" id="fxTimerDetailTrigger" title="Tap for full timer & package details">
          <div>
            <div style="font-size:10px; font-weight:800; text-transform:uppercase; color:#6ee7b7;">Active Package Timer (Tap for Details)</div>
            <div id="fxLiveCountdownClock" class="fx-timer-clock">00:00:00</div>
            <div id="fxActivePkgMeta" style="font-size:11px; color:#9ca3af; margin-top:2px;">No active dollar package • Tap to inspect</div>
          </div>
          <div style="text-align:right;">
            <div style="font-size:10px; color:#9ca3af;">Open Due ($)</div>
            <div id="fxTotalOpenDueUsd" style="font-size:15px; font-weight:800; color:#fbbf24;">$0.00</div>
            <div style="font-size:10px; color:#34d399; font-weight:700;">Details ↗</div>
          </div>
        </div>
      </div>

      <div class="fx-section-box">
        <div class="fx-section-head">
          <div class="fx-section-title">
            <span>💵 Dollar Recharge &amp; Packages ($)</span>
          </div>
          <button type="button" class="fx-pill-btn" id="fxUseMyPhoneBtn">Use My Number</button>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-bottom:8px;">
          <div>
            <label class="form-label" style="font-size:10.5px;">Recipient Mobile Number</label>
            <input type="tel" id="fxRecipientPhoneInput" class="fx-input" placeholder="+880 1700-000001" />
          </div>
          <div>
            <label class="form-label" style="font-size:10.5px;">Self or Friend / Peer</label>
            <select id="fxFriendSelect" class="fx-input">
              <option value="__self__">Self (My Number)</option>
            </select>
          </div>
        </div>

        <div style="margin-bottom:8px;">
          <label class="form-label" style="font-size:10.5px;">Recipient / Friend Name or @handle</label>
          <input type="text" id="fxRecipientLabelInput" class="fx-input" placeholder="e.g. Self or Friend @node02" />
        </div>

        <div class="fx-pkg-grid">
          <button type="button" class="fx-pkg-card selected" data-fx-days="1" data-fx-usd="1" data-fx-title="1 Day (24h)">
            <span class="fx-pkg-days">1 Day (24h)</span>
            <span class="fx-pkg-usd">$1.00</span>
            <span class="fx-pkg-sub">24h Timer</span>
          </button>
          <button type="button" class="fx-pkg-card" data-fx-days="7" data-fx-usd="5" data-fx-title="7 Days (168h)">
            <span class="fx-pkg-days">7 Days (168h)</span>
            <span class="fx-pkg-usd">$5.00</span>
            <span class="fx-pkg-sub">168h Timer</span>
          </button>
          <button type="button" class="fx-pkg-card" data-fx-days="30" data-fx-usd="10" data-fx-title="30 Days (720h)">
            <span class="fx-pkg-days">30 Days (720h)</span>
            <span class="fx-pkg-usd">$10.00</span>
            <span class="fx-pkg-sub">720h Timer</span>
          </button>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:8px;">
          <div>
            <label class="form-label" style="font-size:10.5px;">Custom Amount ($ USD)</label>
            <input type="number" step="0.5" min="0.5" id="fxCustomUsdInput" class="fx-input" value="1.00" />
          </div>
          <div>
            <label class="form-label" style="font-size:10.5px;">Duration (Days)</label>
            <input type="number" min="1" max="365" id="fxCustomDaysInput" class="fx-input" value="1" />
          </div>
        </div>

        <div class="fx-action-row">
          <button type="button" class="fx-btn-pay" id="fxPayNowUsdBtn">Pay Now ($)</button>
          <button type="button" class="fx-btn-due" id="fxTakeDueUsdBtn">Take Due ($)</button>
        </div>
      </div>

      <div class="fx-section-box">
        <div class="fx-section-head">
          <div class="fx-section-title">
            <span>📋 Due History &amp; 30-Day TxnID Lock</span>
          </div>
          <div style="display:flex; gap:5px;">
            <button type="button" class="fx-pill-btn" id="fxOpenDueDetailsBtn">Full History</button>
            <button type="button" class="fx-pill-btn" id="fxSim30dBtn">+30d Test</button>
          </div>
        </div>
        <p style="font-size:11px; color:#9ca3af; margin-bottom:8px;">
          Paste a payment <strong>TxnID</strong> on any due item and press <strong>OK</strong>. It locks for <strong>30 days</strong>, moves to the <strong>bottom</strong>, and auto-clears after 30 days.
        </p>

        <div id="fxPendingDuesContainer" style="max-height:220px; overflow-y:auto;"></div>

        <div style="margin-top:10px; padding-top:8px; border-top:1px solid #1e2533;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
            <span style="font-size:10.5px; font-weight:800; text-transform:uppercase; color:#a5b4fc;">
              Bottom Locked Queue (30-Day Auto-Clear)
            </span>
            <span id="fxLockedCountBadge" style="font-size:10.5px; color:#9ca3af;">0 locked</span>
          </div>
          <div id="fxLockedDuesContainer" style="max-height:170px; overflow-y:auto;"></div>
        </div>
      </div>

      <div class="fx-moral-box">
        <div style="font-weight:800; color:#fcd34d; margin-bottom:5px;">🤝 Moral &amp; Religious Responsibility Note</div>
        <p style="margin-bottom:6px;">
          <strong style="color:#ffffff;">Islamic Perspective:</strong> Fulfilling a debt or due trust (<em>amanah</em>) is a serious moral and religious duty. Do not delay payment when able, remembering accountability before Allah and the obligation of repaying what you owe.
        </p>
        <p>
          <strong style="color:#ffffff;">Other Faiths &amp; Human Conscience:</strong> Across all faiths and human traditions, honoring commitments and returning fair dues are hallmarks of integrity and compassion. Stay honest and fulfill your responsibility with conscience.
        </p>
      </div>
    </div>
  </div>

  <script>
    const FX_STANDALONE_METHODS = {
      bkash: {
        badge: 'bKash Payment',
        badgeBg: 'rgba(236, 72, 153, 0.16)',
        badgeColor: '#f9a8d4',
        borderColor: 'rgba(236, 72, 153, 0.45)',
        caption: 'Scan QR code with bKash app to pay in USD ($)',
        captionColor: '#f9a8d4',
        activeBg: 'rgba(236, 72, 153, 0.16)',
        activeBorder: '#ec4899',
        copyBg: '',
        copyColor: '',
        qrUrl: 'https://lh3.googleusercontent.com/d/1GLKY3ibK-VjkvwCi4UdoVgged4k2x_0z',
        address: ''
      },
      btc: {
        badge: 'Bitcoin (BTC) Network',
        badgeBg: 'rgba(245, 158, 11, 0.16)',
        badgeColor: '#fcd34d',
        borderColor: 'rgba(245, 158, 11, 0.45)',
        caption: 'Scan QR code to pay in USD ($) via Bitcoin (BTC)',
        captionColor: '#fcd34d',
        activeBg: 'rgba(245, 158, 11, 0.16)',
        activeBorder: '#f59e0b',
        copyBg: '#f59e0b',
        copyColor: '#0f172a',
        qrUrl: 'https://lh3.googleusercontent.com/d/11-ekkLv0DP2YIARhJ1XHsHeGmRf2FCoy',
        address: 'bc1qc0wpz2lwsfq7497jexe5uz2uzxd4hz2wjns8w6'
      },
      trc20: {
        badge: 'USDT (TRC20) Network',
        badgeBg: 'rgba(16, 185, 129, 0.16)',
        badgeColor: '#6ee7b7',
        borderColor: 'rgba(16, 185, 129, 0.45)',
        caption: 'Scan QR code to pay via USD TRC20 ($)',
        captionColor: '#6ee7b7',
        activeBg: 'rgba(16, 185, 129, 0.16)',
        activeBorder: '#10b981',
        copyBg: '#10b981',
        copyColor: '#0f172a',
        qrUrl: 'https://lh3.googleusercontent.com/d/1B8EthaS9HWSha3BbVUO8MeI0uWvmceCM',
        address: 'THPuv9YF53Y2AZ9ZHDPLQqUCDex2s8UCHF'
      }
    };

    let fxActiveDonateKey = 'bkash';

    function openStandaloneDonateModal() {
      selectStandaloneDonate('bkash');
      if (typeof window.__fxRefreshDonateModalUI === 'function') {
        window.__fxRefreshDonateModalUI();
      }
      document.getElementById('fxStandaloneDonateOverlay').classList.add('open');
    }

    function closeStandaloneDonateModal() {
      document.getElementById('fxStandaloneDonateOverlay').classList.remove('open');
    }

    function selectStandaloneDonate(key) {
      fxActiveDonateKey = key;
      const cfg = FX_STANDALONE_METHODS[key];
      if (!cfg) return;

      ['bkash', 'btc', 'trc20'].forEach(k => {
        const btn = document.getElementById('fx-tab-' + k);
        if (!btn) return;
        if (k === key) {
          btn.style.background = cfg.activeBg;
          btn.style.borderColor = cfg.activeBorder;
          btn.style.color = '#ffffff';
        } else {
          btn.style.background = '#0b0e14';
          btn.style.borderColor = '#222733';
          btn.style.color = '#d1d5db';
        }
      });

      const card = document.getElementById('fx-qr-card');
      card.style.borderColor = cfg.borderColor;

      const badge = document.getElementById('fx-qr-badge');
      badge.textContent = cfg.badge;
      badge.style.background = cfg.badgeBg;
      badge.style.color = cfg.badgeColor;

      document.getElementById('fx-qr-img').src = cfg.qrUrl;

      const cap = document.getElementById('fx-qr-caption');
      cap.textContent = cfg.caption;
      cap.style.color = cfg.captionColor;

      const addrWrap = document.getElementById('fx-addr-wrap');
      if (cfg.address) {
        addrWrap.style.display = 'block';
        document.getElementById('fx-addr-val').textContent = cfg.address;
        const copyBtn = document.getElementById('fx-copy-addr-btn');
        copyBtn.style.background = cfg.copyBg;
        copyBtn.style.color = cfg.copyColor;
        document.getElementById('fx-copy-addr-text').textContent = 'Copy Address';
      } else {
        addrWrap.style.display = 'none';
      }
    }

    function copyStandaloneDonateAddress() {
      const cfg = FX_STANDALONE_METHODS[fxActiveDonateKey];
      if (!cfg || !cfg.address) return;

      const done = () => {
        const el = document.getElementById('fx-copy-addr-text');
        if (!el) return;
        el.textContent = 'Copied!';
        setTimeout(() => { el.textContent = 'Copy Address'; }, 2000);
      };

      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(cfg.address).then(done).catch(() => fallbackStandaloneCopy(cfg.address, done));
      } else {
        fallbackStandaloneCopy(cfg.address, done);
      }
    }

    function fallbackStandaloneCopy(text, cb) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        if (cb) cb();
      } catch (e) {}
      document.body.removeChild(ta);
    }

    (function initP2PApp() {
      const STORAGE_KEY = 'p2p_messenger_real_v25_state';
      const USD_WALLET_STORAGE_PREFIX = 'p2p_usd_wallet_v1_';
      const USD_ACTIVE_PHRASE_KEY = 'p2p_usd_active_phrase_v1';
      const PHRASE_VAULT_PREFIX = 'p2p_phrase_account_v1_';
      const CHANNEL_NAME = 'p2p_real_mesh_channel_v1';
      const THIRTY_DAYS_MS = 30 * 24 * 60 * 60 * 1000;
      const TOTAL_MESH_NODES = 100;

      let memoryFallbackStorage = null;
      const relayTimers = {};
      let peerInstance = null;
      let myLivePeerId = '';
      const activePeerConnections = {};
      const broadcastChannel = ('BroadcastChannel' in window) ? new BroadcastChannel(CHANNEL_NAME) : null;

      const PHRASE_WORD_POOL = [
        'amber', 'anchor', 'breeze', 'cedar', 'cloud', 'comet', 'delta', 'ember',
        'falcon', 'harbor', 'horizon', 'island', 'jasmine', 'lantern', 'lotus', 'mango',
        'meadow', 'mist', 'orbit', 'pearl', 'prairie', 'quartz', 'river', 'solar',
        'summit', 'timber', 'valley', 'willow', 'zephyr', 'beacon', 'canyon', 'dawn',
        'fable', 'grove', 'haven', 'jade', 'kestrel', 'lumen', 'maple', 'nova'
      ];

      function isInternetConnected() {
        return typeof navigator !== 'undefined' ? navigator.onLine !== false : true;
      }

      function readStorage() {
        try {
          if (window.localStorage) return window.localStorage.getItem(STORAGE_KEY);
        } catch (e) {}
        return memoryFallbackStorage;
      }

      function writeStorage(val) {
        memoryFallbackStorage = val;
        try {
          if (window.localStorage) window.localStorage.setItem(STORAGE_KEY, val);
        } catch (e) {}
      }

      function readLocalItem(k) {
        try {
          if (window.localStorage) return window.localStorage.getItem(k);
        } catch (e) {}
        return null;
      }

      function writeLocalItem(k, v) {
        try {
          if (window.localStorage) window.localStorage.setItem(k, v);
        } catch (e) {}
      }

      function generateTwelveWordPhrase() {
        const words = [];
        for (let i = 0; i < 12; i++) {
          words.push(PHRASE_WORD_POOL[Math.floor(Math.random() * PHRASE_WORD_POOL.length)]);
        }
        return words.join(' ');
      }

      function normalizePhrase(raw) {
        return String(raw || '').trim().toLowerCase().replace(/\s+/g, ' ');
      }

      function isValidTwelveWordPhrase(raw) {
        return normalizePhrase(raw).split(' ').filter(Boolean).length === 12;
      }

      // ==================== REAL AES-GCM ENCRYPTION FROM 12-WORD PHRASE ====================
      async function deriveAesKeyFromPhrase(phrase) {
        const cleanPhrase = normalizePhrase(phrase || defaultProfilePrimary.phraseKey);
        if (!window.crypto || !window.crypto.subtle) return null;
        const enc = new TextEncoder();
        const keyMaterial = await window.crypto.subtle.importKey(
          'raw',
          enc.encode(cleanPhrase),
          { name: 'PBKDF2' },
          false,
          ['deriveKey']
        );
        return window.crypto.subtle.deriveKey(
          {
            name: 'PBKDF2',
            salt: enc.encode('p2p-real-mesh-salt-v1'),
            iterations: 100000,
            hash: 'SHA-256'
          },
          keyMaterial,
          { name: 'AES-GCM', length: 256 },
          false,
          ['encrypt', 'decrypt']
        );
      }

      async function encryptPayloadWithPhrase(obj, phrase) {
        const plainStr = JSON.stringify(obj);
        const key = await deriveAesKeyFromPhrase(phrase);
        if (!key) {
          return { cipher: btoa(unescape(encodeURIComponent(plainStr))), iv: 'fallback', raw: obj };
        }
        const iv = window.crypto.getRandomValues(new Uint8Array(12));
        const cipherBuf = await window.crypto.subtle.encrypt(
          { name: 'AES-GCM', iv },
          key,
          new TextEncoder().encode(plainStr)
        );
        const cipherB64 = btoa(String.fromCharCode(...new Uint8Array(cipherBuf)));
        const ivB64 = btoa(String.fromCharCode(...iv));
        return { cipher: cipherB64, iv: ivB64 };
      }

      async function decryptPayloadWithPhrase(envelope, phrase) {
        if (!envelope) return null;
        if (envelope.raw) return envelope.raw;
        const key = await deriveAesKeyFromPhrase(phrase);
        if (!key) {
          return JSON.parse(decodeURIComponent(escape(atob(envelope.cipher))));
        }
        const iv = Uint8Array.from(atob(envelope.iv), c => c.charCodeAt(0));
        const data = Uint8Array.from(atob(envelope.cipher), c => c.charCodeAt(0));
        const plainBuf = await window.crypto.subtle.decrypt({ name: 'AES-GCM', iv }, key, data);
        return JSON.parse(new TextDecoder().decode(plainBuf));
      }

      function makeSvgAvatar(initials, bgHex, fgHex) {
        const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><rect width="120" height="120" rx="60" fill="${bgHex}"/><text x="50%" y="54%" dominant-baseline="middle" text-anchor="middle" fill="${fgHex}" font-family="sans-serif" font-weight="700" font-size="40">${initials}</text></svg>`;
        return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
      }

      function makeSampleMediaCard(title, subtitle, accentHex) {
        const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="480" height="320"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#111b21"/><stop offset="100%" stop-color="#0a332c"/></linearGradient></defs><rect width="480" height="320" fill="url(#g)"/><circle cx="240" cy="116" r="42" fill="${accentHex}" opacity="0.22"/><text x="240" y="124" text-anchor="middle" fill="${accentHex}" font-family="sans-serif" font-size="26" font-weight="700">P2P</text><text x="240" y="190" text-anchor="middle" fill="#e9edef" font-family="sans-serif" font-size="20" font-weight="700">${title}</text><text x="240" y="220" text-anchor="middle" fill="#8696a0" font-family="sans-serif" font-size="13">${subtitle}</text></svg>`;
        return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
      }

      const defaultProfilePrimary = {
        id: 'acc_primary',
        name: 'Md Sohan (#01)',
        handle: '@mdsohan',
        phone: '+880 1700-000001',
        status: "Right now I'm on P2P...",
        phraseKey: 'anchor river solar falcon beacon harbor comet delta jade maple dawn orbit',
        avatar: makeSvgAvatar('01', '#0a332c', '#00a884')
      };

      const defaultProfileSecondary = {
        id: 'acc_work',
        name: 'Mesh Relay Node 02',
        handle: '@sohan_relay',
        phone: '+880 1811-009988',
        status: 'Offline Mesh Relay Active',
        phraseKey: 'breeze cedar cloud ember horizon island lantern lotus meadow mist pearl quartz',
        avatar: makeSvgAvatar('MR', '#1d3557', '#64b5f6')
      };

      function buildSeededChats() {
        const list = [
          {
            id: 'chat_100',
            name: 'Target Node #100',
            handle: '@node100',
            phone: '+880 1700-000100',
            remotePeerId: '',
            avatar: makeSvgAvatar('#100', '#0a332c', '#25d366'),
            isGroup: false,
            pinned: true,
            favourite: true,
            unread: 1,
            nodeNumber: 100,
            hops: 'Real P2P + Multi-hop Mesh',
            lastTime: '5:02 pm',
            messages: [
              { id: 'm100_1', sender: 'peer', type: 'text', text: 'Send any message—if internet is on it routes over live P2P/tabs; if offline it queues locally and syncs automatically or via offline packet.', time: '5:02 pm', status: 'read', hopCount: 1, relayActive: false, seenByPeer: true }
            ]
          },
          {
            id: 'chat_2',
            name: 'Node #02 • Sarah Jenkins',
            handle: '@node02',
            phone: '+880 1700-000002',
            remotePeerId: '',
            avatar: makeSvgAvatar('#02', '#263849', '#64b5f6'),
            isGroup: false,
            pinned: true,
            favourite: true,
            unread: 1,
            nodeNumber: 2,
            hops: 'Direct P2P / BT Mesh',
            lastTime: '4:59 pm',
            messages: [
              { id: 'm2_1', sender: 'peer', type: 'text', text: 'Ready for live P2P or offline queued messaging anytime.', time: '4:59 pm', status: 'read', hopCount: 1, relayActive: false, seenByPeer: true }
            ]
          },
          {
            id: 'chat_4',
            name: '100-Node Mesh Squad',
            handle: '@mesh100',
            phone: '+880 1614-556677',
            remotePeerId: '',
            avatar: makeSvgAvatar('M100', '#3d2c2e', '#ffb703'),
            isGroup: true,
            pinned: false,
            favourite: false,
            unread: 0,
            nodeNumber: 100,
            hops: 'Multi-hop Mesh Group',
            lastTime: 'Yesterday',
            messages: [
              { id: 'm100g_1', sender: 'peer', type: 'text', text: 'Welcome to the P2P Mesh Group.', time: 'Yesterday', status: 'read', hopCount: 1, relayActive: false, seenByPeer: true }
            ]
          },
          {
            id: 'chat_5',
            name: 'ME (Node #01)',
            handle: '@mdsohan',
            phone: '+880 1700-000001',
            remotePeerId: '',
            avatar: makeSvgAvatar('01', '#0a332c', '#00a884'),
            isGroup: false,
            pinned: false,
            favourite: false,
            unread: 0,
            nodeNumber: 1,
            hops: 'Local Vault • Encrypted',
            lastTime: 'Yesterday',
            messages: [
              { id: 'm1_1', sender: 'me', type: 'text', text: 'Personal encrypted notes & offline test pad.', time: 'Yesterday', status: 'read', hopCount: 0, relayActive: false, seenByPeer: true }
            ]
          }
        ];

        for (let n = 3; n <= TOTAL_MESH_NODES - 1; n++) {
          const pad = String(n).padStart(2, '0');
          list.push({
            id: `node_${n}`,
            name: `Node #${pad}`,
            handle: `@node${pad}`,
            phone: `+880 1700-${String(n).padStart(6, '0')}`,
            remotePeerId: '',
            avatar: makeSvgAvatar(`#${pad}`, '#1a2730', '#8696a0'),
            isGroup: false,
            pinned: false,
            favourite: false,
            unread: 0,
            nodeNumber: n,
            hops: 'Mesh Peer',
            lastTime: 'Mesh',
            messages: []
          });
        }

        return list;
      }

      const defaultCalls = [
        { id: 'c1', name: 'Target Node #100', handle: '@node100', phone: '+880 1700-000100', type: 'outgoing', mode: 'Voice', time: 'Today, 5:02 pm', missed: false },
        { id: 'c2', name: 'Node #02 • Sarah Jenkins', handle: '@node02', phone: '+880 1700-000002', type: 'missed', mode: 'Voice', time: 'Today, 4:40 pm', missed: true }
      ];

      function createFreshState() {
        return {
          isLoggedIn: true,
          profile: { ...defaultProfilePrimary },
          savedAccounts: [
            { ...defaultProfilePrimary },
            { ...defaultProfileSecondary }
          ],
          transports: { bt: true, wifi: true, p2p: true },
          blockedIds: [],
          seenMeshMessageIds: [],
          relayQueue: [],
          offlineOutbox: [],
          chats: buildSeededChats(),
          calls: JSON.parse(JSON.stringify(defaultCalls)),
          blogPosts: [
            {
              id: 'bp_1',
              authorName: 'Md Sohan (#01)',
              handle: '@mdsohan',
              channel: 'P2P Core Channel',
              avatar: makeSvgAvatar('01', '#0a332c', '#00a884'),
              title: 'Real Internet P2P + Offline Queue Active',
              body: 'When internet is connected, messages route over live peer links and tabs. When offline, they stay in your outbox queue and deliver automatically or via portable packets.',
              imageUrl: makeSampleMediaCard('Real P2P Feed', 'Online P2P + Offline Queue', '#00a884'),
              linkUrl: 'https://example.org/p2p-mesh',
              tags: ['p2p', 'real', 'offline'],
              time: 'Today, 5:10 pm',
              likes: 4,
              likedByMe: false,
              loves: 3,
              lovedByMe: false,
              isMine: true
            }
          ]
        };
      }

      function loadState() {
        try {
          const raw = readStorage();
          if (raw) {
            const parsed = JSON.parse(raw);
            if (parsed && parsed.profile && Array.isArray(parsed.chats)) {
              if (!parsed.profile.phraseKey || !isValidTwelveWordPhrase(parsed.profile.phraseKey)) {
                parsed.profile.phraseKey = defaultProfilePrimary.phraseKey;
              } else {
                parsed.profile.phraseKey = normalizePhrase(parsed.profile.phraseKey);
              }
              if (parsed.chats.length === 0) parsed.chats = buildSeededChats();
              if (!Array.isArray(parsed.savedAccounts) || parsed.savedAccounts.length === 0) {
                parsed.savedAccounts = [{ ...parsed.profile }, { ...defaultProfileSecondary }];
              }
              if (!Array.isArray(parsed.calls) || parsed.calls.length === 0) {
                parsed.calls = JSON.parse(JSON.stringify(defaultCalls));
              }
              if (!Array.isArray(parsed.blogPosts)) parsed.blogPosts = createFreshState().blogPosts;
              if (!Array.isArray(parsed.blockedIds)) parsed.blockedIds = [];
              if (!Array.isArray(parsed.seenMeshMessageIds)) parsed.seenMeshMessageIds = [];
              if (!Array.isArray(parsed.relayQueue)) parsed.relayQueue = [];
              if (!Array.isArray(parsed.offlineOutbox)) parsed.offlineOutbox = [];
              if (!parsed.transports) parsed.transports = { bt: true, wifi: true, p2p: true };
              if (typeof parsed.isLoggedIn !== 'boolean') parsed.isLoggedIn = true;
              return parsed;
            }
          }
        } catch (e) {}
        return createFreshState();
      }

      let state = loadState();
      let activeTab = 'chats';
      let activeFilter = 'all';
      let blogFilter = 'all';
      let pendingBlogImageData = '';
      let searchQuery = '';
      let currentChatId = null;
      let galleryFilter = 'all';
      let isRecording = false;
      let recSeconds = 0;
      let recInterval = null;
      let callSeconds = 0;
      let callInterval = null;
      let activeMediaStream = null;
      let callMuted = false;
      let callSpeaker = true;

      // ==================== USD WALLET & 12-WORD PHRASE ====================
      function savePhraseAccountSnapshot(phrase, profileObj, walletObj) {
        const norm = normalizePhrase(phrase);
        if (!isValidTwelveWordPhrase(norm)) return;
        const snapshot = {
          phrase: norm,
          profile: { ...profileObj, phraseKey: norm },
          wallet: walletObj || loadUsdWallet(norm, true),
          updatedAt: Date.now()
        };
        writeLocalItem(PHRASE_VAULT_PREFIX + encodeURIComponent(norm), JSON.stringify(snapshot));
      }

      function loadPhraseAccountSnapshot(phrase) {
        const norm = normalizePhrase(phrase);
        if (!isValidTwelveWordPhrase(norm)) return null;
        try {
          const raw = readLocalItem(PHRASE_VAULT_PREFIX + encodeURIComponent(norm));
          if (raw) return JSON.parse(raw);
        } catch (e) {}
        return null;
      }

      function createDefaultUsdWallet(phrase) {
        return {
          phrase: normalizePhrase(phrase),
          activeTimer: null,
          pendingDues: [],
          lockedDues: [],
          history: []
        };
      }

      function loadUsdWallet(phrase, createIfMissing = true) {
        const norm = normalizePhrase(phrase);
        if (!norm) return null;
        try {
          const raw = readLocalItem(USD_WALLET_STORAGE_PREFIX + encodeURIComponent(norm));
          if (raw) {
            const parsed = JSON.parse(raw);
            return Object.assign(createDefaultUsdWallet(norm), parsed, { phrase: norm });
          }
          if (createIfMissing) {
            const fresh = createDefaultUsdWallet(norm);
            saveUsdWallet(fresh);
            return fresh;
          }
        } catch (e) {}
        return createDefaultUsdWallet(norm);
      }

      function saveUsdWallet(walletObj = usdWallet) {
        if (!walletObj || !walletObj.phrase) return;
        const norm = normalizePhrase(walletObj.phrase);
        walletObj.phrase = norm;
        writeLocalItem(USD_WALLET_STORAGE_PREFIX + encodeURIComponent(norm), JSON.stringify(walletObj));
        writeLocalItem(USD_ACTIVE_PHRASE_KEY, norm);
        if (state && state.profile) {
          savePhraseAccountSnapshot(norm, state.profile, walletObj);
        }
      }

      let activePhrase = normalizePhrase(state.profile.phraseKey || readLocalItem(USD_ACTIVE_PHRASE_KEY) || '');
      if (!isValidTwelveWordPhrase(activePhrase)) activePhrase = defaultProfilePrimary.phraseKey;
      state.profile.phraseKey = activePhrase;
      let usdWallet = loadUsdWallet(activePhrase, true);
      saveUsdWallet(usdWallet);

      function purgeExpiredThirtyDayDues(now = Date.now()) {
        if (!Array.isArray(usdWallet.lockedDues)) usdWallet.lockedDues = [];
        const before = usdWallet.lockedDues.length;
        usdWallet.lockedDues = usdWallet.lockedDues.filter(item => Number(item.lockExpiresAt || 0) > now);
        if (usdWallet.lockedDues.length !== before) {
          saveUsdWallet(usdWallet);
          return true;
        }
        return false;
      }

      function formatUsdDuration(ms) {
        if (ms <= 0) return '00:00:00';
        const totalSec = Math.floor(ms / 1000);
        const days = Math.floor(totalSec / 86400);
        const hours = Math.floor((totalSec % 86400) / 3600);
        const mins = Math.floor((totalSec % 3600) / 60);
        const secs = totalSec % 60;
        const hh = String(hours).padStart(2, '0');
        const mm = String(mins).padStart(2, '0');
        const ss = String(secs).padStart(2, '0');
        return days > 0 ? `${days}d ${hh}:${mm}:${ss}` : `${hh}:${mm}:${ss}`;
      }

      function populateFriendDropdown() {
        const sel = document.getElementById('fxFriendSelect');
        if (!sel) return;
        const prevVal = sel.value || '__self__';
        const peerOpts = state.chats
          .filter(c => !c.isGroup && c.id !== 'chat_5')
          .slice(0, 12)
          .map(c => `<option value="${esc(c.id)}">${esc(c.name)} (${esc(c.phone)})</option>`);
        sel.innerHTML = `<option value="__self__">Self • ${esc(state.profile.name)} (${esc(state.profile.phone)})</option>` + peerOpts.join('');
        if ([...sel.options].some(o => o.value === prevVal)) sel.value = prevVal;
      }

      function renderYouPhraseKeyGrid() {
        const grid = document.getElementById('youPhraseWordsGrid');
        if (!grid) return;
        const words = normalizePhrase(state.profile.phraseKey || activePhrase).split(' ').filter(Boolean);
        grid.innerHTML = words.map((w, i) => `
          <div class="p2p-phrase-word">
            <span class="idx">${i + 1}.</span>
            <span>${esc(w)}</span>
          </div>
        `).join('');
      }

      function loginOrRestoreWithTwelveWordPhrase(rawPhrase) {
        const norm = normalizePhrase(rawPhrase);
        if (!isValidTwelveWordPhrase(norm)) {
          showToast('Please enter a valid 12-word phrase key');
          return false;
        }
        const snap = loadPhraseAccountSnapshot(norm);
        const matchedAccount = state.savedAccounts.find(a => normalizePhrase(a.phraseKey) === norm);

        if (snap && snap.profile) {
          state.profile = { ...snap.profile, phraseKey: norm };
        } else if (matchedAccount) {
          state.profile = { ...matchedAccount, phraseKey: norm };
        } else {
          const firstWord = norm.split(' ')[0] || 'peer';
          const cap = firstWord.charAt(0).toUpperCase() + firstWord.slice(1);
          state.profile = {
            id: 'acc_' + Date.now(),
            name: `${cap} Node`,
            handle: `@${firstWord}_node`,
            phone: '+880 1700-' + String(Math.floor(100000 + Math.random() * 899999)),
            status: 'Restored via 12-Word Phrase',
            phraseKey: norm,
            avatar: makeSvgAvatar(cap.slice(0, 2).toUpperCase(), '#0a332c', '#00a884')
          };
        }

        activePhrase = norm;
        usdWallet = (snap && snap.wallet)
          ? Object.assign(createDefaultUsdWallet(norm), snap.wallet, { phrase: norm })
          : loadUsdWallet(norm, true);

        state.isLoggedIn = true;
        saveState();
        saveUsdWallet(usdWallet);
        updateNetworkAndTransportUI();
        renderChats();
        renderUpdates();
        renderCommunities();
        renderCalls();
        refreshDonateModalUI();
        showToast('Account logged in & restored via 12-word phrase!');
        return true;
      }

      function tickUsdCountdown(now = Date.now()) {
        const autoCleared = purgeExpiredThirtyDayDues(now);
        const clockEl = document.getElementById('fxLiveCountdownClock');
        const metaEl = document.getElementById('fxActivePkgMeta');
        const dueTotalEl = document.getElementById('fxTotalOpenDueUsd');

        const openDueSum = (usdWallet.pendingDues || []).reduce((acc, d) => acc + Number(d.usd || 0), 0);
        if (dueTotalEl) dueTotalEl.textContent = `$${openDueSum.toFixed(2)}`;

        const t = usdWallet.activeTimer;
        if (t && Number(t.expiresAt) > now) {
          if (clockEl) clockEl.textContent = formatUsdDuration(Number(t.expiresAt) - now);
          if (metaEl) {
            const tag = t.mode === 'due' ? 'DUE ACTIVE' : 'PAID ACTIVE';
            metaEl.textContent = `$${Number(t.usd).toFixed(2)} • ${t.title} (${tag}) • ${t.recipientPhone}`;
          }
        } else {
          if (t && Number(t.expiresAt) <= now) {
            usdWallet.activeTimer = null;
            saveUsdWallet(usdWallet);
          }
          if (clockEl) clockEl.textContent = '00:00:00';
          if (metaEl) metaEl.textContent = 'No active dollar package • Select $1, $5, $10 or custom $';
        }

        if (autoCleared) renderUsdDuesAndLockedLists();
      }

      function renderUsdDuesAndLockedLists() {
        const now = Date.now();
        purgeExpiredThirtyDayDues(now);
        const pendingBox = document.getElementById('fxPendingDuesContainer');
        const lockedBox = document.getElementById('fxLockedDuesContainer');
        const lockedBadge = document.getElementById('fxLockedCountBadge');

        const pending = usdWallet.pendingDues || [];
        const locked = usdWallet.lockedDues || [];
        if (lockedBadge) lockedBadge.textContent = `${locked.length} locked`;

        if (pendingBox) {
          if (pending.length === 0) {
            pendingBox.innerHTML = `<div style="padding:12px; text-align:center; font-size:11.5px; color:#9ca3af; background:#151921; border:1px dashed #262d3d; border-radius:12px;">No open dollar dues. Tap <strong>Take Due ($)</strong> above to create a due entry.</div>`;
          } else {
            pendingBox.innerHTML = pending.map(d => `
              <div class="fx-due-item" data-fx-inspect-due="${esc(d.id)}">
                <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:8px;">
                  <div>
                    <div style="font-size:12.5px; font-weight:800; color:#fcd34d;">$${Number(d.usd).toFixed(2)} — ${esc(d.title)}</div>
                    <div style="font-size:11px; color:#d1d5db; margin-top:2px;">To: <strong>${esc(d.recipientLabel || 'Self')}</strong> • <span style="font-family:monospace;">${esc(d.recipientPhone)}</span></div>
                    <div style="font-size:10px; color:#9ca3af; margin-top:2px;">Via ${esc((d.method || 'bkash').toUpperCase())} • ${new Date(d.createdAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })} • <span style="color:#6ee7b7; text-decoration:underline; cursor:pointer;">Tap for details</span></div>
                  </div>
                </div>
                <div style="display:flex; gap:6px; margin-top:8px;" onclick="event.stopPropagation();">
                  <input type="text" id="fxTxnInput_${esc(d.id)}" class="fx-input" style="font-family:monospace; padding:7px 9px;" placeholder="Paste TxnID / payment hash..." />
                  <button type="button" class="fx-btn-pay fx-submit-txn-btn" data-fx-due-id="${esc(d.id)}" style="width:auto; padding:7px 14px; flex-shrink:0;">OK</button>
                </div>
              </div>
            `).join('');
          }
        }

        if (lockedBox) {
          if (locked.length === 0) {
            lockedBox.innerHTML = `<div style="padding:10px; text-align:center; font-size:11px; color:#6b7280; background:#151921; border-radius:12px;">Submitted TxnID items lock here at the bottom for 30 days before auto-clearing.</div>`;
          } else {
            lockedBox.innerHTML = locked.map(item => {
              const remMs = Math.max(0, Number(item.lockExpiresAt || 0) - now);
              const daysLeft = Math.max(1, Math.ceil(remMs / (24 * 60 * 60 * 1000)));
              return `
                <div class="fx-due-item locked" data-fx-inspect-locked="${esc(item.id)}" style="cursor:pointer;">
                  <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                    <div class="min-w-0">
                      <div style="font-size:12px; font-weight:800; color:#c7d2fe;">$${Number(item.usd).toFixed(2)} • ${esc(item.title)}</div>
                      <div class="truncate" style="font-size:10.5px; color:#9ca3af; font-family:monospace;">TxnID: ${esc(item.txnId)} • ${esc(item.recipientPhone)}</div>
                    </div>
                    <span style="font-size:10.5px; font-weight:800; color:#a5b4fc; background:rgba(99,102,241,0.18); padding:3px 8px; border-radius:99px; white-space:nowrap;">${daysLeft}d lock</span>
                  </div>
                </div>
              `;
            }).join('');
          }
        }
      }

      function openUsdDetailModal(titleText, htmlBody) {
        document.getElementById('fxDetailModalTitle').textContent = titleText;
        document.getElementById('fxDetailModalBody').innerHTML = htmlBody;
        document.getElementById('fxUsdDetailModal').classList.remove('hidden');
      }

      function closeUsdDetailModal() {
        document.getElementById('fxUsdDetailModal').classList.add('hidden');
      }

      function refreshDonateModalUI() {
        populateFriendDropdown();
        const phoneInp = document.getElementById('fxRecipientPhoneInput');
        const labelInp = document.getElementById('fxRecipientLabelInput');
        if (phoneInp && !phoneInp.value) phoneInp.value = state.profile.phone || '+880 1700-000001';
        if (labelInp && !labelInp.value) labelInp.value = `Self (${state.profile.handle || '@mdsohan'})`;
        renderUsdDuesAndLockedLists();
        tickUsdCountdown();
      }

      window.__fxRefreshDonateModalUI = refreshDonateModalUI;

      function getSelectedUsdPackageValues() {
        const usdVal = parseFloat(document.getElementById('fxCustomUsdInput').value);
        const daysVal = parseInt(document.getElementById('fxCustomDaysInput').value, 10);
        const cleanUsd = !isNaN(usdVal) && usdVal > 0 ? Number(usdVal.toFixed(2)) : 1.00;
        const cleanDays = !isNaN(daysVal) && daysVal > 0 ? Math.min(365, daysVal) : 1;
        const activeCard = document.querySelector('.fx-pkg-card.selected');
        const cardTitle = activeCard ? activeCard.getAttribute('data-fx-title') : '';
        const title = (cardTitle && cleanDays === parseInt(activeCard.getAttribute('data-fx-days'), 10))
          ? cardTitle
          : `${cleanDays} ${cleanDays === 1 ? 'Day' : 'Days'} (${cleanDays * 24}h)`;
        return { usd: cleanUsd, days: cleanDays, title };
      }

      function applyUsdRechargeAction(mode) {
        const { usd, days, title } = getSelectedUsdPackageValues();
        const recipientPhone = (document.getElementById('fxRecipientPhoneInput').value || state.profile.phone || '').trim();
        const recipientLabel = (document.getElementById('fxRecipientLabelInput').value || 'Self').trim();
        if (!recipientPhone) {
          showToast('Enter a recipient mobile number ($ recharge)');
          return;
        }
        const now = Date.now();
        const baseStart = (usdWallet.activeTimer && Number(usdWallet.activeTimer.expiresAt) > now)
          ? Number(usdWallet.activeTimer.expiresAt)
          : now;
        usdWallet.activeTimer = {
          title, days, usd, recipientPhone, recipientLabel,
          method: fxActiveDonateKey, mode, startedAt: now,
          expiresAt: baseStart + days * 24 * 60 * 60 * 1000
        };
        const entryId = 'usd_' + now + '_' + Math.random().toString(36).slice(2, 6);
        if (mode === 'due') {
          usdWallet.pendingDues.unshift({
            id: entryId, title, days, usd, recipientPhone, recipientLabel,
            method: fxActiveDonateKey, createdAt: now
          });
          showToast(`$${usd.toFixed(2)} Due started for ${recipientPhone} (${title})`);
        } else {
          showToast(`$${usd.toFixed(2)} Paid recharge started for ${recipientPhone} (${title})`);
        }
        usdWallet.history.unshift({
          id: entryId, kind: mode === 'due' ? 'DUE_CREATED' : 'PAID_RECHARGE',
          title, usd, recipientPhone, recipientLabel, method: fxActiveDonateKey, mode, ts: now
        });
        if (usdWallet.history.length > 50) usdWallet.history = usdWallet.history.slice(0, 50);
        saveUsdWallet(usdWallet);
        renderUsdDuesAndLockedLists();
        tickUsdCountdown(now);
      }

      function saveState(broadcastSync = false) {
        try {
          if (!state.profile.phraseKey || !isValidTwelveWordPhrase(state.profile.phraseKey)) {
            state.profile.phraseKey = activePhrase;
          } else {
            state.profile.phraseKey = normalizePhrase(state.profile.phraseKey);
          }
          const idx = state.savedAccounts.findIndex(a => a.handle.toLowerCase() === state.profile.handle.toLowerCase());
          if (idx !== -1) state.savedAccounts[idx] = { ...state.profile };
          else state.savedAccounts.unshift({ ...state.profile });
          writeStorage(JSON.stringify(state));
          savePhraseAccountSnapshot(state.profile.phraseKey, state.profile, usdWallet);
          if (broadcastSync && broadcastChannel) {
            broadcastChannel.postMessage({ type: 'STATE_UPDATED', senderHandle: state.profile.handle, ts: Date.now() });
          }
        } catch (e) {}
      }

      // ==================== REAL INTERNET P2P (PEERJS / WEBRTC) + OFFLINE OUTBOX ====================
      function initLivePeerConnection() {
        if (!isInternetConnected() || !state.transports.p2p || typeof Peer === 'undefined') {
          updateNetworkAndTransportUI();
          return;
        }
        if (peerInstance && !peerInstance.destroyed) return;

        const cleanHandle = (state.profile.handle || 'peer').replace(/[^a-zA-Z0-9]/g, '').toLowerCase();
        const savedId = readLocalItem('p2p_custom_peer_id_' + cleanHandle);
        const desiredId = savedId || `p2p-${cleanHandle}-${Math.random().toString(36).slice(2, 7)}`;

        try {
          peerInstance = new Peer(desiredId);
          peerInstance.on('open', (id) => {
            myLivePeerId = id;
            writeLocalItem('p2p_custom_peer_id_' + cleanHandle, id);
            updateNetworkAndTransportUI();
            flushOfflineOutboxWhenOnline();
          });

          peerInstance.on('connection', (conn) => {
            wirePeerDataChannel(conn);
          });

          peerInstance.on('error', () => {
            updateNetworkAndTransportUI();
          });
        } catch (e) {
          updateNetworkAndTransportUI();
        }
      }

      function wirePeerDataChannel(conn) {
        if (!conn || !conn.peer) return;
        activePeerConnections[conn.peer] = conn;

        conn.on('data', async (packet) => {
          if (!packet) return;
          if (packet.kind === 'SEEN_ACK' && packet.messageId) {
            stopAllRelaysForMessage(packet.messageId, false);
            saveState();
            if (currentChatId) renderMessages();
            renderChats();
            return;
          }

          if (packet.kind === 'ENCRYPTED_CHAT_MSG') {
            try {
              const decrypted = await decryptPayloadWithPhrase(packet.payload, state.profile.phraseKey);
              if (!decrypted || !decrypted.id) return;
              if (state.seenMeshMessageIds.includes(decrypted.id)) return;
              state.seenMeshMessageIds.push(decrypted.id);

              let targetChat = state.chats.find(c => c.remotePeerId === conn.peer) || state.chats.find(c => c.id === 'chat_100');
              if (!targetChat) return;

              const incomingMsg = {
                ...decrypted,
                sender: 'peer',
                time: nowTime(),
                status: 'read',
                relayActive: false,
                seenByPeer: true
              };
              targetChat.messages.push(incomingMsg);
              targetChat.lastTime = incomingMsg.time;
              if (currentChatId !== targetChat.id) {
                targetChat.unread = (targetChat.unread || 0) + 1;
              }
              saveState();
              renderChats();
              if (currentChatId === targetChat.id) renderMessages();
              playTone(720, 0.1);
              showToast(`New P2P message from ${targetChat.name}`);

              if (conn.open) {
                conn.send({ kind: 'SEEN_ACK', messageId: decrypted.id });
              }
            } catch (e) {}
          }
        });
      }

      async function sendRealInternetPeerMessage(chat, msgObj) {
        if (!isInternetConnected() || !state.transports.p2p) return false;
        initLivePeerConnection();
        if (!peerInstance || peerInstance.destroyed) return false;

        const targetPeerId = chat.remotePeerId;
        if (!targetPeerId) return false;

        try {
          const encrypted = await encryptPayloadWithPhrase(msgObj, state.profile.phraseKey);
          let conn = activePeerConnections[targetPeerId];
          if (!conn || !conn.open) {
            conn = peerInstance.connect(targetPeerId, { reliable: true });
            wirePeerDataChannel(conn);
          }

          return await new Promise((resolve) => {
            const done = (ok) => resolve(ok);
            if (conn.open) {
              conn.send({ kind: 'ENCRYPTED_CHAT_MSG', payload: encrypted });
              done(true);
            } else {
              conn.once('open', () => {
                conn.send({ kind: 'ENCRYPTED_CHAT_MSG', payload: encrypted });
                done(true);
              });
              setTimeout(() => done(false), 3000);
            }
          });
        } catch (e) {
          return false;
        }
      }

      function flushOfflineOutboxWhenOnline() {
        if (!isInternetConnected()) return;
        if (!Array.isArray(state.offlineOutbox) || state.offlineOutbox.length === 0) return;

        const remaining = [];
        state.offlineOutbox.forEach(item => {
          const chat = state.chats.find(c => c.id === item.chatId);
          if (!chat) return;
          const m = chat.messages.find(x => x.id === item.message.id);
          if (m) {
            m.status = 'delivered';
            m.offlineQueued = false;
            m.hopCount = Math.max(1, (m.hopCount || 1) + 1);
          }
          if (chat.remotePeerId && state.transports.p2p) {
            sendRealInternetPeerMessage(chat, item.message);
          }
        });

        const flushedCount = state.offlineOutbox.length;
        state.offlineOutbox = remaining;
        saveState(true);
        renderChats();
        if (currentChatId) renderMessages();
        updateNetworkAndTransportUI();
        if (flushedCount > 0) {
          showToast(`Internet connected: ${flushedCount} queued offline message(s) synced!`);
        }
      }

      if (broadcastChannel) {
        broadcastChannel.onmessage = async (ev) => {
          const data = ev && ev.data;
          if (!data || data.senderHandle === state.profile.handle) return;
          const freshState = loadState();
          if (freshState && Array.isArray(freshState.chats)) {
            state.chats = freshState.chats;
            state.seenMeshMessageIds = freshState.seenMeshMessageIds || state.seenMeshMessageIds;
            renderChats();
            if (currentChatId) renderMessages();
          }
        };
      }

      window.addEventListener('online', () => {
        updateNetworkAndTransportUI();
        initLivePeerConnection();
        flushOfflineOutboxWhenOnline();
      });

      window.addEventListener('offline', () => {
        updateNetworkAndTransportUI();
        showToast('Offline mode: messages will queue locally until online or packet sync');
      });

      function updateTopologyPendingCount() {
        const el = document.getElementById('topoPendingRelayCount');
        if (el) {
          const activeCount = (state.relayQueue || []).filter(r => r.active).length;
          el.textContent = activeCount > 0 ? `${activeCount} Active` : '0 Active (Stopped on Seen)';
        }
        const outEl = document.getElementById('topoOutboxCount');
        if (outEl) outEl.textContent = `${(state.offlineOutbox || []).length} Queued`;
        const netEl = document.getElementById('topoNetState');
        if (netEl) netEl.textContent = isInternetConnected() ? 'Online (Live P2P Ready)' : 'Offline (Local Queue Mode)';
      }

      function stopAllRelaysForMessage(messageId, purgeAudio = false) {
        if (relayTimers[messageId]) {
          clearInterval(relayTimers[messageId]);
          delete relayTimers[messageId];
        }
        state.relayQueue = (state.relayQueue || []).map(r =>
          r.messageId === messageId ? { ...r, active: false, stoppedAt: Date.now() } : r
        );
        state.chats.forEach(c => {
          c.messages.forEach(m => {
            if (m.id === messageId) {
              m.relayActive = false;
              m.seenByPeer = true;
              m.status = 'read';
              if (purgeAudio && m.type === 'audio') {
                m.type = 'text';
                m.text = 'Voice relay purged after seen (loop/memory freed)';
                m.purged = true;
              }
            }
          });
        });
        updateTopologyPendingCount();
      }

      function simulateMeshPropagationToTarget(chat, msg) {
        const targetNodeNum = chat.nodeNumber || 100;
        const hopsNeeded = Math.max(1, Math.min(25, Math.ceil(targetNodeNum / 4)));
        let currentHop = 1;
        msg.hopCount = currentHop;
        msg.relayActive = true;
        msg.seenByPeer = false;

        if (relayTimers[msg.id]) clearInterval(relayTimers[msg.id]);

        relayTimers[msg.id] = setInterval(() => {
          const qEntry = (state.relayQueue || []).find(r => r.messageId === msg.id);
          if (!qEntry || !qEntry.active) {
            clearInterval(relayTimers[msg.id]);
            delete relayTimers[msg.id];
            return;
          }
          if (currentHop < hopsNeeded) {
            currentHop += 1;
            msg.hopCount = currentHop;
            qEntry.hopCount = currentHop;
            saveState();
            if (currentChatId === chat.id) renderMessages();
          } else {
            clearInterval(relayTimers[msg.id]);
            delete relayTimers[msg.id];
            const wasAudio = msg.type === 'audio';
            stopAllRelaysForMessage(msg.id, wasAudio);
            saveState(true);
            if (currentChatId === chat.id) renderMessages();
            renderChats();
            showToast(`Delivered & seen • Remaining relays stopped!`);
          }
        }, 420);
      }

      function esc(str) {
        return String(str || '').replace(/[&<>"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]));
      }

      function nowTime() {
        return new Date().toLocaleTimeString([], { hour: 'numeric', minute: '2-digit' }).toLowerCase();
      }

      function showToast(msg) {
        const box = document.getElementById('toastContainer');
        if (!box) return;
        const el = document.createElement('div');
        el.className = 'toast-pill';
        el.innerHTML = `<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#00a884" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg><span>${esc(msg)}</span>`;
        box.appendChild(el);
        setTimeout(() => {
          el.style.opacity = '0';
          el.style.transition = 'opacity 0.25s';
          setTimeout(() => el.remove(), 260);
        }, 2600);
      }

      function playTone(freq = 520, dur = 0.14) {
        try {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          const ctx = new AudioCtx();
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.value = freq;
          gain.gain.setValueAtTime(0.08, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + dur);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start();
          osc.stop(ctx.currentTime + dur);
        } catch (e) {}
      }

      function stopStreams() {
        if (activeMediaStream) {
          try { activeMediaStream.getTracks().forEach(t => t.stop()); } catch (e) {}
          activeMediaStream = null;
        }
      }

      function resetScrollLocks() {
        document.body.style.overflow = 'hidden';
      }

      function openModal(id) {
        const el = document.getElementById(id);
        if (el) el.classList.remove('hidden');
        if (id === 'modalTopology') updateTopologyPendingCount();
      }

      function closeModal(id) {
        const el = document.getElementById(id);
        if (el) el.classList.add('hidden');
        if (id === 'modalCamera' || id === 'modalQrCode') stopStreams();
        resetScrollLocks();
      }

      document.querySelectorAll('.modal-backdrop').forEach(backdrop => {
        backdrop.addEventListener('click', (e) => {
          if (e.target === backdrop) closeModal(backdrop.id);
        });
      });

      document.querySelectorAll('[data-close-modal]').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          closeModal(btn.getAttribute('data-close-modal'));
        });
      });

      document.addEventListener('click', (e) => {
        const menu = document.getElementById('chatDropdownMenu');
        if (menu && !menu.classList.contains('hidden') && !e.target.closest('#chatDropdownMenu') && !e.target.closest('#btnChatMoreMenu')) {
          menu.classList.add('hidden');
        }
      });

      function copyTextToClipboard(str) {
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(str).catch(() => {});
          }
        } catch (e) {}
        try {
          const ta = document.createElement('textarea');
          ta.value = str;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
        } catch (e) {}
      }

      function syncProfileUI() {
        document.getElementById('profileDisplayName').textContent = state.profile.name;
        document.getElementById('profileHandleText').textContent = state.profile.handle;
        document.getElementById('profilePhoneText').textContent = state.profile.phone;
        document.getElementById('profileStatusBubble').textContent = state.profile.status;
        document.getElementById('profileAvatarImg').src = state.profile.avatar;
        document.getElementById('navYouAvatar').src = state.profile.avatar;
        document.getElementById('updatesMyAvatar').src = state.profile.avatar;
        document.getElementById('myStatusTextPreview').textContent = state.profile.status;
        document.getElementById('blockedCountSubtitle').textContent = `${state.blockedIds.length} contact${state.blockedIds.length === 1 ? '' : 's'} blocked`;
        document.getElementById('savedAccountsSubtitle').textContent = `${state.savedAccounts.length} saved local account${state.savedAccounts.length === 1 ? '' : 's'} • 12-word phrase login`;

        const peerIdTxt = myLivePeerId ? `Live P2P ID: ${myLivePeerId}` : (isInternetConnected() ? 'P2P ID: connecting...' : 'Offline Mode (Local Queue Active)');
        document.getElementById('profilePeerAddressLine').textContent = peerIdTxt;
        document.getElementById('myLivePeerIdBox').textContent = myLivePeerId || (isInternetConnected() ? 'Initializing WebRTC Peer ID...' : 'No internet — connect internet for live Peer ID');
        document.getElementById('directP2pSubtitle').textContent = myLivePeerId ? `ID: ${myLivePeerId}` : 'Connect live over WebRTC Peer ID with another device';

        const activeTransports = [];
        if (state.transports.bt) activeTransports.push('BT Mesh');
        if (state.transports.wifi) activeTransports.push('Wi-Fi Direct');
        if (state.transports.p2p) activeTransports.push('P2P Net');
        document.getElementById('meshSettingsSubtitle').textContent = activeTransports.length ? activeTransports.join(' • ') : 'All transports paused';
        updateTopologyPendingCount();
        populateFriendDropdown();
        renderYouPhraseKeyGrid();
      }

      function updateNetworkAndTransportUI() {
        const online = isInternetConnected();
        const netPill = document.getElementById('pill-netstatus');
        const netText = document.getElementById('netStatusText');
        const badge = document.getElementById('liveNetBadge');
        if (netPill) {
          netPill.classList.toggle('net-online', online);
          netPill.classList.toggle('net-offline', !online);
        }
        if (netText) netText.textContent = online ? 'Net Online' : 'Offline Queue';
        if (badge) badge.textContent = online ? 'Live P2P + Mesh' : 'Offline Mode';

        ['bt', 'wifi', 'p2p'].forEach(key => {
          const pill = document.getElementById('pill-' + key);
          if (pill) pill.classList.toggle('active', !!state.transports[key]);
        });
        const btState = document.getElementById('modalBtState');
        const wifiState = document.getElementById('modalWifiState');
        const p2pState = document.getElementById('modalP2pState');
        if (btState) btState.textContent = state.transports.bt ? 'ON' : 'OFF';
        if (wifiState) wifiState.textContent = state.transports.wifi ? 'ON' : 'OFF';
        if (p2pState) p2pState.textContent = state.transports.p2p ? 'ON' : 'OFF';
        const activeCount = Object.values(state.transports).filter(Boolean).length;
        const totalPeerNodes = Math.max(TOTAL_MESH_NODES, state.chats.length);
        document.getElementById('activeNodeCount').textContent = activeCount > 0 ? `${totalPeerNodes} Nodes` : 'Paused';
        syncProfileUI();
      }

      function restoreSampleContacts() {
        Object.keys(relayTimers).forEach(k => {
          clearInterval(relayTimers[k]);
          delete relayTimers[k];
        });
        state.chats = buildSeededChats();
        state.calls = JSON.parse(JSON.stringify(defaultCalls));
        state.seenMeshMessageIds = [];
        state.relayQueue = [];
        state.offlineOutbox = [];
        saveState(true);
        updateNetworkAndTransportUI();
        renderChats();
        renderUpdates();
        renderCommunities();
        renderCalls();
        showToast('100 Mesh Nodes (#01–#100), chats & call logs restored!');
      }

      // ==================== RENDERING TABS ====================
      function getLastMsgSummary(chat) {
        if (!chat.messages || chat.messages.length === 0) return 'Tap to send message (online P2P or offline queue)';
        const m = chat.messages[chat.messages.length - 1];
        if (m.type === 'image') return 'Photo';
        if (m.type === 'doc') return (m.fileName || 'Document');
        if (m.type === 'audio') return 'Voice message (' + (m.duration || '0:08') + ')';
        if (m.type === 'location') return 'Live GPS Location';
        if (m.type === 'contact') return 'Contact: ' + m.contactName;
        if (m.type === 'poll') return 'Poll: ' + m.question;
        return m.text || '';
      }

      function renderChats() {
        const container = document.getElementById('chatListContainer');
        const q = searchQuery.trim().toLowerCase();

        const filtered = state.chats.filter(c => {
          if (activeFilter === 'unread' && (!c.unread || c.unread <= 0)) return false;
          if (activeFilter === 'favourites' && !c.favourite) return false;
          if (activeFilter === 'groups' && !c.isGroup) return false;
          if (q) {
            const hay = `${c.name} ${c.handle} ${c.phone}`.toLowerCase();
            if (!hay.includes(q)) return false;
          }
          return true;
        });

        const totalUnread = state.chats.reduce((acc, c) => acc + (c.unread || 0), 0);
        const badge = document.getElementById('navUnreadBadge');
        badge.textContent = totalUnread;
        badge.classList.toggle('hidden', totalUnread === 0);

        if (filtered.length === 0) {
          container.innerHTML = `<div style="padding:32px 20px; text-align:center; color:var(--text-2); font-size:13px;">No matching peers found.<br/><button type="button" class="chip active" id="btnEmptyRestoreChats" style="margin-top:12px;">Restore 100 Mesh Nodes</button></div>`;
          return;
        }

        container.innerHTML = filtered.map(c => {
          const isBlocked = state.blockedIds.includes(c.id);
          return `
            <div class="chat-row" data-open-chat="${esc(c.id)}">
              <img class="avatar" src="${esc(c.avatar)}" alt="${esc(c.name)}" />
              <div class="chat-meta">
                <div class="chat-top">
                  <div class="chat-name truncate">
                    <span class="truncate">${esc(c.name)}</span>
                    ${c.remotePeerId ? '<span style="font-size:10px; color:#25d366; background:rgba(37,211,102,0.14); padding:1px 6px; border-radius:99px;">P2P Linked</span>' : ''}
                    ${isBlocked ? '<span style="font-size:10px; color:#f15c6d; background:rgba(241,92,109,0.14); padding:1px 6px; border-radius:99px;">Blocked</span>' : ''}
                  </div>
                  <span class="chat-time ${c.unread > 0 ? 'unread' : ''}">${esc(c.lastTime || '')}</span>
                </div>
                <div class="chat-bottom">
                  <div class="chat-preview truncate">
                    <span style="color:#53bdeb;">✓✓</span>
                    <span class="truncate">${esc(getLastMsgSummary(c))}</span>
                  </div>
                  ${c.unread > 0 ? `<span class="unread-badge">${c.unread}</span>` : ''}
                </div>
              </div>
            </div>
          `;
        }).join('');
      }

      function sanitizeHttpUrl(raw) {
        const trimmed = String(raw || '').trim();
        if (!trimmed) return '';
        const withProto = /^https?:\/\//i.test(trimmed) ? trimmed : 'https://' + trimmed;
        try {
          const u = new URL(withProto);
          if (u.protocol === 'http:' || u.protocol === 'https:') return u.toString();
        } catch (e) {}
        return '';
      }

      function renderUpdates() {
        const strip = document.getElementById('statusStripContainer');
        const feed = document.getElementById('blogFeedContainer');
        if (!strip || !feed) return;

        const statusPeers = [
          { id: 'st_me', name: 'My Status', avatar: state.profile.avatar, isCreate: true },
          ...state.chats.filter(c => !c.isGroup).slice(0, 12).map(c => ({
            id: c.id,
            name: c.name.split(' ')[0] + (c.nodeNumber ? ` #${c.nodeNumber}` : ''),
            avatar: c.avatar,
            isCreate: false
          }))
        ];

        strip.innerHTML = statusPeers.map(s => `
          <div class="status-chip-card" data-status-id="${esc(s.id)}" data-status-create="${s.isCreate ? '1' : '0'}">
            <div class="status-ring"><img src="${esc(s.avatar)}" alt="${esc(s.name)}" /></div>
            <span class="truncate" style="width:100%; font-size:11px; font-weight:600; color:${s.isCreate ? 'var(--green)' : 'var(--text-1)'};">${esc(s.name)}</span>
          </div>
        `).join('');

        const posts = state.blogPosts.filter(p => {
          if (blogFilter === 'promo') return !!(p.linkUrl && p.linkUrl.trim());
          if (blogFilter === 'photo') return !!(p.imageUrl && p.imageUrl.trim());
          if (blogFilter === 'mine') return !!p.isMine || p.handle === state.profile.handle;
          return true;
        });

        if (posts.length === 0) {
          feed.innerHTML = `<div style="padding:28px 16px; text-align:center; color:var(--text-2); font-size:13px; background:var(--surface); border:1px solid var(--border); border-radius:16px;">No blog or channel posts in this filter yet. Tap <strong>+</strong> above to publish the first post!</div>`;
          return;
        }

        feed.innerHTML = posts.map(p => {
          const safeUrl = sanitizeHttpUrl(p.linkUrl);
          const tagsHtml = Array.isArray(p.tags) && p.tags.length > 0
            ? `<div class="blog-tag-row">${p.tags.map(t => `<span class="blog-tag">#${esc(t)}</span>`).join('')}</div>`
            : '';
          const imgHtml = p.imageUrl ? `<img class="blog-post-img" src="${esc(p.imageUrl)}" alt="${esc(p.title || 'Post image')}" data-lightbox="${esc(p.imageUrl)}" />` : '';
          const linkHtml = safeUrl ? `<a class="blog-promo-link" href="${esc(safeUrl)}" target="_blank" rel="noopener noreferrer"><span class="truncate">${esc(safeUrl)}</span><span>Visit ↗</span></a>` : '';
          const canDelete = !!p.isMine || p.handle === state.profile.handle;

          return `
            <article class="blog-post-card">
              <div class="blog-post-header">
                <div class="flex items-center gap-2 min-w-0">
                  <img src="${esc(p.avatar || state.profile.avatar)}" alt="${esc(p.authorName)}" style="width:36px; height:36px; border-radius:50%; object-fit:cover; border:1px solid var(--border);" />
                  <div class="min-w-0">
                    <div class="truncate" style="font-size:13.5px; font-weight:700;">${esc(p.channel || p.authorName)}</div>
                    <div class="truncate" style="font-size:11px; color:var(--text-2);">${esc(p.authorName)} (${esc(p.handle)}) • ${esc(p.time)}</div>
                  </div>
                </div>
                ${canDelete ? `<button type="button" class="icon-btn" data-delete-post="${esc(p.id)}" style="width:30px; height:30px; color:var(--text-2);" title="Delete post">✕</button>` : ''}
              </div>
              ${p.title ? `<div class="blog-post-title">${esc(p.title)}</div>` : ''}
              ${p.body ? `<div class="blog-post-body">${esc(p.body)}</div>` : ''}
              ${imgHtml}
              ${linkHtml}
              ${tagsHtml}
              <div class="blog-post-footer">
                <div class="flex items-center gap-2">
                  <button type="button" class="blog-action-btn ${p.likedByMe ? 'liked' : ''}" data-like-post="${esc(p.id)}"><span>👍</span><span>Like ${p.likes || 0}</span></button>
                  <button type="button" class="blog-action-btn ${p.lovedByMe ? 'loved' : ''}" data-love-post="${esc(p.id)}"><span>❤️</span><span>Love ${p.loves || 0}</span></button>
                </div>
                <button type="button" class="blog-action-btn" data-share-post="${esc(p.id)}"><span>Share</span></button>
              </div>
            </article>
          `;
        }).join('');
      }

      function openBlogComposerModal() {
        pendingBlogImageData = '';
        document.getElementById('blogChannelInput').value = `${state.profile.name} Channel`;
        document.getElementById('blogTitleInput').value = '';
        document.getElementById('blogBodyInput').value = '';
        document.getElementById('blogImageUrlInput').value = '';
        document.getElementById('blogLinkUrlInput').value = '';
        document.getElementById('blogTagsInput').value = 'p2p, blog';
        document.getElementById('blogAlsoSetStatusCheck').checked = true;
        document.getElementById('blogComposerImgPreviewWrap').classList.add('hidden');
        document.getElementById('blogComposerImgPreview').src = '';
        openModal('modalCreateBlogPost');
      }

      function renderCommunities() {
        const box = document.getElementById('communitiesListContainer');
        const groups = state.chats.filter(c => c.isGroup);
        box.innerHTML = groups.map(g => `
          <div class="chat-row" style="padding:10px 0;" data-open-chat="${esc(g.id)}">
            <img class="avatar" src="${esc(g.avatar)}" style="border-radius:14px;" />
            <div class="chat-meta">
              <div class="chat-name">${esc(g.name)}</div>
              <div class="chat-preview">${esc(getLastMsgSummary(g))}</div>
            </div>
          </div>
        `).join('');
      }

      function renderCalls() {
        const box = document.getElementById('callLogsContainer');
        box.innerHTML = state.calls.map(call => `
          <div class="chat-row" style="padding:10px 0;">
            <div class="avatar">${esc(call.name.slice(0, 2).toUpperCase())}</div>
            <div class="chat-meta">
              <div class="chat-name" style="color:${call.missed ? 'var(--danger)' : 'var(--text-1)'};">${esc(call.name)}</div>
              <div class="chat-preview">
                <span style="color:${call.missed ? 'var(--danger)' : 'var(--green)'};">${call.missed ? '↙' : '↗'}</span>
                <span>${esc(call.time)} (${esc(call.mode)})</span>
              </div>
            </div>
            <button type="button" class="icon-btn" data-call-peer="${esc(call.name)}" data-call-mode="${esc(call.mode)}" style="color:var(--green);">
              <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
            </button>
          </div>
        `).join('');
      }

      // ==================== CHAT CONVERSATION ====================
      function openChat(chatId) {
        const chat = state.chats.find(c => c.id === chatId);
        if (!chat) return;
        currentChatId = chatId;
        chat.unread = 0;

        chat.messages.forEach(m => {
          if (m.relayActive) stopAllRelaysForMessage(m.id, m.type === 'audio');
        });

        saveState(true);
        renderChats();

        document.getElementById('activeChatAvatar').src = chat.avatar;
        document.getElementById('activeChatName').textContent = chat.name;
        document.getElementById('activeChatSubtitle').textContent = isInternetConnected()
          ? 'Internet Online • Live P2P + Mesh Ready'
          : 'Offline Mode • Queued Locally (Seen Stops Relay)';
        document.getElementById('menuFavLabel').textContent = chat.favourite ? 'Remove from Favourites' : 'Add to Favourites';

        updateChatBlockStateUI();
        renderMessages();
        document.getElementById('chatView').classList.remove('hidden');
        resetScrollLocks();
      }

      function updateChatBlockStateUI() {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        const isBlocked = state.blockedIds.includes(chat.id);
        document.getElementById('chatBlockedFooter').classList.toggle('hidden', !isBlocked);
        document.getElementById('chatComposerBar').classList.toggle('hidden', isBlocked);
        document.getElementById('menuBlockLabel').textContent = isBlocked ? `Unblock ${chat.name}` : `Block ${chat.name}`;
      }

      function renderMessages() {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        const container = document.getElementById('messagesContainer');

        let html = `
          <div class="encryption-notice">
            ${isInternetConnected() ? 'Internet connected: routes via live P2P / cross-tab & mesh.' : 'Offline mode: saved in local outbox queue & ready for packet/online sync.'} Seen stops remaining relays.
          </div>
        `;

        html += chat.messages.map(m => {
          const cls = m.sender === 'me' ? 'msg-bubble msg-out' : 'msg-bubble msg-in';
          let body = '';

          if (m.type === 'image') {
            body = `<img src="${esc(m.imageUrl)}" alt="Photo" data-lightbox="${esc(m.imageUrl)}" style="width:100%; max-height:220px; border-radius:10px; object-fit:cover; cursor:pointer; margin-bottom:4px;" />${m.caption ? `<div>${esc(m.caption)}</div>` : ''}`;
          } else if (m.type === 'doc') {
            body = `<div style="display:flex; align-items:center; gap:10px; background:rgba(0,0,0,0.22); padding:8px 10px; border-radius:10px;"><span style="font-size:16px; font-weight:800; color:var(--green);">DOC</span><div style="min-width:0;"><div class="truncate" style="font-weight:700; font-size:13px;">${esc(m.fileName)}</div><div style="font-size:11px; color:var(--text-2);">${esc(m.fileSize || 'Local File')}</div></div></div>`;
          } else if (m.type === 'audio') {
            body = `<div style="display:flex; align-items:center; gap:10px; min-width:190px;"><button type="button" data-play-audio="${esc(m.id)}" style="width:34px; height:34px; border-radius:50%; border:none; background:var(--green); color:#ffffff; font-weight:800; cursor:pointer;">▶</button><div style="flex:1;"><div style="height:4px; background:rgba(255,255,255,0.25); border-radius:99px; overflow:hidden;"><div id="audioBar_${esc(m.id)}" style="width:25%; height:100%; background:var(--green); transition:width 0.3s;"></div></div><div style="font-size:10px; color:var(--text-2); margin-top:4px;">Voice Note • ${esc(m.duration || '0:06')}</div></div></div>`;
          } else if (m.type === 'location') {
            body = `<div style="background:rgba(0,0,0,0.22); padding:9px 11px; border-radius:10px;"><div style="font-weight:700; color:var(--green); font-size:13px;">Live GPS Coordinates</div><div style="font-size:11.5px; margin-top:2px;">${esc(m.coords)}</div></div>`;
          } else if (m.type === 'contact') {
            body = `<div style="background:rgba(0,0,0,0.22); padding:9px 11px; border-radius:10px;"><div style="font-weight:700; font-size:13px;">${esc(m.contactName)}</div><div style="font-size:11px; color:var(--green); font-family:monospace;">${esc(m.contactHandle)} • ${esc(m.contactPhone)}</div></div>`;
          } else if (m.type === 'poll') {
            body = `<div style="min-width:210px;"><div style="font-weight:700; margin-bottom:6px;">Poll: ${esc(m.question)}</div>${(m.options || []).map((opt, idx) => `<button type="button" data-vote-msg="${esc(m.id)}" data-vote-idx="${idx}" style="width:100%; text-align:left; background:rgba(0,0,0,0.24); border:1px solid rgba(255,255,255,0.12); color:var(--text-1); padding:6px 10px; border-radius:8px; margin-bottom:5px; font-size:12.5px; cursor:pointer; display:flex; justify-content:space-between;"><span>${esc(opt.label)}</span><strong style="color:var(--green);">${opt.votes}</strong></button>`).join('')}</div>`;
          } else {
            body = `<div>${esc(m.text)}</div>`;
          }

          const routeLabel = m.offlineQueued ? 'Queued Offline' : (isInternetConnected() ? `Online P2P • Hop ${m.hopCount || 1}` : `Local Mesh • Hop ${m.hopCount || 1}`);
          const relayStateLabel = m.relayActive
            ? `<button type="button" data-mark-seen="${esc(m.id)}" style="background:rgba(0,168,132,0.16); color:var(--green); border:1px solid rgba(0,168,132,0.4); border-radius:99px; padding:1px 7px; font-size:10px; font-weight:700; cursor:pointer;">Relaying... (Stop Now)</button>`
            : `<span style="color:var(--green);">Seen • Relays Off</span>`;

          return `
            <div class="${cls}">
              ${body}
              <div class="mesh-relay-tag">
                <span>${esc(routeLabel)}</span>
                ${m.sender === 'me' ? relayStateLabel : ''}
              </div>
              <div class="msg-footer">
                <span>${esc(m.time)}</span>
                ${m.sender === 'me' ? `<span style="color:${m.offlineQueued ? '#ffd279' : '#53bdeb'};">${m.offlineQueued ? '🕒' : '✓✓'}</span>` : ''}
              </div>
            </div>
          `;
        }).join('');

        container.innerHTML = html;
        container.scrollTop = container.scrollHeight;
      }

      async function pushMessageToCurrentChat(msgObj) {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        if (state.blockedIds.includes(chat.id)) {
          showToast('Unblock this contact first to send messages');
          return;
        }

        const msgId = 'mesh_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7);
        if (!Array.isArray(state.seenMeshMessageIds)) state.seenMeshMessageIds = [];
        if (state.seenMeshMessageIds.includes(msgId)) return;
        state.seenMeshMessageIds.push(msgId);

        const onlineNow = isInternetConnected();
        const fullMsg = {
          id: msgId,
          sender: 'me',
          time: nowTime(),
          status: onlineNow ? 'delivered' : 'queued',
          offlineQueued: !onlineNow,
          hopCount: 1,
          relayActive: true,
          seenByPeer: false,
          ...msgObj
        };

        chat.messages.push(fullMsg);
        chat.lastTime = fullMsg.time;

        if (!onlineNow) {
          state.offlineOutbox.push({ chatId: chat.id, message: fullMsg, queuedAt: Date.now() });
        }

        state.relayQueue.push({
          messageId: msgId,
          chatId: chat.id,
          type: fullMsg.type,
          hopCount: 1,
          active: true
        });

        saveState(true);
        renderMessages();
        renderChats();
        updateTopologyPendingCount();
        playTone(660, 0.08);

        if (onlineNow && chat.remotePeerId) {
          const sentLive = await sendRealInternetPeerMessage(chat, fullMsg);
          if (sentLive) {
            stopAllRelaysForMessage(msgId, false);
            saveState(true);
            renderMessages();
            showToast('Sent live over Internet P2P!');
            return;
          }
        }

        simulateMeshPropagationToTarget(chat, fullMsg);
      }

      function toggleBlockContact(chatId) {
        const chat = state.chats.find(c => c.id === chatId);
        if (!chat) return;
        const idx = state.blockedIds.indexOf(chatId);
        if (idx === -1) {
          state.blockedIds.push(chatId);
          showToast(`${chat.name} has been blocked`);
        } else {
          state.blockedIds.splice(idx, 1);
          showToast(`${chat.name} has been unblocked`);
        }
        saveState();
        syncProfileUI();
        renderChats();
        if (currentChatId === chatId) updateChatBlockStateUI();
        if (!document.getElementById('contactInfoView').classList.contains('hidden')) {
          updateContactInfoBlockButton(chat);
        }
      }

      function openContactInfo() {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        document.getElementById('infoAvatar').src = chat.avatar;
        document.getElementById('infoName').textContent = chat.name;
        document.getElementById('infoHandlePhone').textContent = `${chat.handle} • ${chat.phone}`;
        document.getElementById('infoHops').textContent = chat.remotePeerId ? `Live Peer ID: ${chat.remotePeerId}` : chat.hops;
        updateContactInfoBlockButton(chat);
        galleryFilter = 'all';
        document.querySelectorAll('#galleryFilterTabs .chip').forEach(ch => ch.classList.toggle('active', ch.getAttribute('data-gfilter') === 'all'));
        renderSharedGallery();
        document.getElementById('contactInfoView').classList.remove('hidden');
      }

      function updateContactInfoBlockButton(chat) {
        const isBlocked = state.blockedIds.includes(chat.id);
        document.getElementById('btnInfoBlockText').textContent = isBlocked ? `Unblock ${chat.name}` : `Block ${chat.name}`;
      }

      function renderSharedGallery() {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        const box = document.getElementById('sharedGalleryContainer');
        const items = chat.messages.filter(m => {
          if (galleryFilter === 'media') return m.type === 'image';
          if (galleryFilter === 'docs') return m.type === 'doc';
          if (galleryFilter === 'links') return m.type === 'audio' || m.type === 'location' || m.type === 'contact';
          return ['image', 'doc', 'audio', 'location', 'contact'].includes(m.type);
        });

        if (items.length === 0) {
          box.innerHTML = `<div style="padding:24px; text-align:center; color:var(--text-2); font-size:12.5px; background:var(--surface); border-radius:14px;">No shared files in this category yet.</div>`;
          return;
        }

        if (galleryFilter === 'media') {
          box.innerHTML = `<div class="media-grid">${items.map(m => `<img class="media-thumb" src="${esc(m.imageUrl)}" data-lightbox="${esc(m.imageUrl)}" />`).join('')}</div>`;
        } else {
          box.innerHTML = items.map(m => {
            if (m.type === 'image') {
              return `<div class="chat-row" style="padding:8px 0;" data-lightbox="${esc(m.imageUrl)}"><img src="${esc(m.imageUrl)}" style="width:44px; height:44px; border-radius:8px; object-fit:cover;" /><div class="chat-meta"><div class="chat-name">Shared Photo</div><div class="chat-preview">${esc(m.time)}</div></div></div>`;
            }
            if (m.type === 'doc') {
              return `<div class="chat-row" style="padding:8px 0;"><div class="avatar" style="border-radius:10px; font-size:12px;">DOC</div><div class="chat-meta"><div class="chat-name">${esc(m.fileName)}</div><div class="chat-preview">${esc(m.fileSize || 'Document')} • ${esc(m.time)}</div></div></div>`;
            }
            return `<div class="chat-row" style="padding:8px 0;"><div class="avatar" style="border-radius:10px; font-size:12px;">FILE</div><div class="chat-meta"><div class="chat-name">${esc(m.type.toUpperCase())}</div><div class="chat-preview">${esc(m.duration || m.coords || m.contactName || m.time)}</div></div></div>`;
          }).join('');
        }
      }

      // ==================== QR CODE & SCANNER ====================
      function buildQrPayload() {
        const obj = {
          name: state.profile.name,
          handle: state.profile.handle,
          phone: state.profile.phone,
          peerId: myLivePeerId || ''
        };
        return 'MESH-QR:' + btoa(unescape(encodeURIComponent(JSON.stringify(obj))));
      }

      function drawOfflineQrMatrix(canvasId, text) {
        const canvas = document.getElementById(canvasId);
        if (!canvas) return;
        const ctx = canvas.getContext('2d');
        const N = 25;
        const cell = Math.floor(canvas.width / N);
        const pad = Math.floor((canvas.width - cell * N) / 2);

        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        const grid = Array.from({ length: N }, () => Array(N).fill(null));
        const finder = (r0, c0) => {
          for (let r = -1; r <= 7; r++) {
            for (let c = -1; c <= 7; c++) {
              const rr = r0 + r, cc = c0 + c;
              if (rr < 0 || rr >= N || cc < 0 || cc >= N) continue;
              const inside = r >= 0 && r <= 6 && c >= 0 && c <= 6;
              const border = r === 0 || r === 6 || c === 0 || c === 6;
              const core = r >= 2 && r <= 4 && c >= 2 && c <= 4;
              grid[rr][cc] = inside && (border || core) ? 1 : 0;
            }
          }
        };
        finder(0, 0);
        finder(0, N - 7);
        finder(N - 7, 0);

        let h = 2166136261;
        for (let i = 0; i < text.length; i++) {
          h ^= text.charCodeAt(i);
          h = Math.imul(h, 16777619);
        }

        let k = 0;
        for (let r = 0; r < N; r++) {
          for (let c = 0; c < N; c++) {
            if (grid[r][c] !== null) continue;
            const code = text.charCodeAt(k % text.length);
            grid[r][c] = ((h >>> (k % 24)) ^ (code * (r + 5)) ^ (c * 13)) & 1;
            k++;
          }
        }

        ctx.fillStyle = '#0b141a';
        for (let r = 0; r < N; r++) {
          for (let c = 0; c < N; c++) {
            if (grid[r][c] === 1) ctx.fillRect(pad + c * cell, pad + r * cell, cell, cell);
          }
        }
      }

      function openQrModal(subTab = 'my') {
        document.getElementById('qrAvatarPreview').src = state.profile.avatar;
        document.getElementById('qrNamePreview').textContent = state.profile.name;
        document.getElementById('qrHandlePreview').textContent = state.profile.handle;
        document.getElementById('qrPhonePreview').textContent = state.profile.phone;
        drawOfflineQrMatrix('myQrCanvas', buildQrPayload());
        switchQrSubTab(subTab);
        openModal('modalQrCode');
      }

      async function switchQrSubTab(tab) {
        const isMy = tab === 'my';
        document.getElementById('qrViewMy').classList.toggle('hidden', !isMy);
        document.getElementById('qrViewScan').classList.toggle('hidden', isMy);
        document.getElementById('qrSubTabMy').classList.toggle('active', isMy);
        document.getElementById('qrSubTabScan').classList.toggle('active', !isMy);

        if (isMy) {
          stopStreams();
        } else {
          const video = document.getElementById('qrScanVideo');
          const fallback = document.getElementById('qrScanFallback');
          try {
            if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
              activeMediaStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
              video.srcObject = activeMediaStream;
              video.classList.remove('hidden');
              fallback.classList.add('hidden');
            } else {
              throw new Error('No camera API');
            }
          } catch (e) {
            video.classList.add('hidden');
            fallback.classList.remove('hidden');
          }
        }
      }

      function connectPeerFromQr(peer) {
        closeModal('modalQrCode');
        const handle = peer.handle.startsWith('@') ? peer.handle : '@' + peer.handle;
        let existing = state.chats.find(c => c.handle.toLowerCase() === handle.toLowerCase());
        if (!existing) {
          existing = {
            id: 'qr_' + Date.now(),
            name: peer.name,
            handle,
            phone: peer.phone,
            remotePeerId: peer.peerId || '',
            avatar: makeSvgAvatar(peer.name.slice(0, 2).toUpperCase(), '#0a332c', '#00a884'),
            isGroup: false,
            pinned: false,
            favourite: false,
            unread: 0,
            nodeNumber: 101,
            hops: 'QR Direct P2P',
            lastTime: nowTime(),
            messages: []
          };
          state.chats.unshift(existing);
        } else if (peer.peerId) {
          existing.remotePeerId = peer.peerId;
        }
        saveState();
        renderChats();
        openChat(existing.id);
        showToast(`Connected with ${existing.name} (${existing.handle})!`);
      }

      // ==================== MULTI-ACCOUNT AUTH ====================
      function renderSavedAccountsList() {
        const box = document.getElementById('savedAccountsListContainer');
        if (!state.savedAccounts || state.savedAccounts.length === 0) {
          box.innerHTML = `<div style="font-size:12px; color:var(--text-2); padding:8px 0;">No saved accounts yet.</div>`;
          return;
        }
        box.innerHTML = state.savedAccounts.map((acc, index) => {
          const isCurrent = state.isLoggedIn && acc.handle.toLowerCase() === state.profile.handle.toLowerCase();
          return `
            <div class="flex items-center justify-between" style="padding:9px 4px; border-bottom:1px solid rgba(34,46,53,0.55);">
              <div class="flex items-center gap-2 min-w-0 flex-1" style="cursor:pointer;" data-login-acc-idx="${index}">
                <img src="${esc(acc.avatar)}" style="width:40px; height:40px; border-radius:50%; object-fit:cover; border:1.5px solid var(--green);" />
                <div class="min-w-0">
                  <div class="truncate" style="font-size:14px; font-weight:700;">${esc(acc.name)}</div>
                  <div class="truncate" style="font-size:11px; color:var(--green); font-family:monospace;">${esc(acc.handle)} • ${esc(acc.phone)}</div>
                </div>
              </div>
              <button type="button" class="chip ${isCurrent ? '' : 'active'}" data-login-acc-idx="${index}">${isCurrent ? 'Active' : 'Log In'}</button>
            </div>
          `;
        }).join('');
      }

      function openAuthView(isLogoutAction = false) {
        if (isLogoutAction) {
          state.isLoggedIn = false;
          saveState();
          showToast('Logged out of current session');
        }
        renderSavedAccountsList();
        document.getElementById('authOverlayView').classList.remove('hidden');
      }

      // ==================== CALLS & CAMERA ====================
      async function openCameraModal() {
        if (!currentChatId && state.chats.length > 0) currentChatId = state.chats[0].id;
        openModal('modalCamera');
        const video = document.getElementById('cameraVideoEl');
        const fallback = document.getElementById('cameraFallbackNotice');
        try {
          if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
            activeMediaStream = await navigator.mediaDevices.getUserMedia({ video: true });
            video.srcObject = activeMediaStream;
            video.classList.remove('hidden');
            fallback.classList.add('hidden');
          } else {
            throw new Error('No camera API');
          }
        } catch (err) {
          video.classList.add('hidden');
          fallback.classList.remove('hidden');
        }
      }

      async function startCall(peerName, mode = 'Voice') {
        callMuted = false;
        callSpeaker = true;
        document.getElementById('callPeerName').textContent = peerName;
        document.getElementById('callPeerAvatar').src = makeSvgAvatar(peerName.slice(0, 2).toUpperCase(), '#0a332c', '#00a884');
        document.getElementById('callModeBadge').textContent = `ENCRYPTED P2P ${mode.toUpperCase()} CALL`;
        document.getElementById('callTimerText').textContent = '00:00 • P2P Connected';

        const videoBox = document.getElementById('videoPreviewBox');
        if (mode === 'Video') {
          videoBox.classList.remove('hidden');
          try {
            if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
              activeMediaStream = await navigator.mediaDevices.getUserMedia({ video: true });
              document.getElementById('callLocalVideo').srcObject = activeMediaStream;
            }
          } catch (e) {}
        } else {
          videoBox.classList.add('hidden');
        }

        state.calls.unshift({
          id: 'call_' + Date.now(), name: peerName, handle: '@peer', phone: '',
          type: 'outgoing', mode, time: 'Just now', missed: false
        });
        saveState();

        callSeconds = 0;
        clearInterval(callInterval);
        callInterval = setInterval(() => {
          callSeconds++;
          const m = String(Math.floor(callSeconds / 60)).padStart(2, '0');
          const s = String(callSeconds % 60).padStart(2, '0');
          document.getElementById('callTimerText').textContent = `${m}:${s} • Encrypted P2P`;
        }, 1000);

        playTone(580, 0.16);
        document.getElementById('activeCallView').classList.remove('hidden');
      }

      function endActiveCall() {
        clearInterval(callInterval);
        stopStreams();
        document.getElementById('activeCallView').classList.add('hidden');
        renderCalls();
        showToast('P2P Call ended');
      }

      // ==================== BIND LISTENERS ====================
      document.getElementById('pill-netstatus').addEventListener('click', () => {
        if (isInternetConnected()) {
          initLivePeerConnection();
          flushOfflineOutboxWhenOnline();
          showToast('Internet is Online — Live P2P & sync active');
        } else {
          openOfflinePacketModal();
        }
      });

      function openOfflinePacketModal() {
        const qLen = (state.offlineOutbox || []).length;
        document.getElementById('offlineQueueSummaryText').textContent = `${qLen} queued message(s) waiting for internet or manual packet sync.`;
        const targetChat = state.chats.find(c => c.id === currentChatId) || state.chats[0];
        const pkt = {
          from: state.profile.handle,
          chatId: targetChat ? targetChat.id : 'chat_100',
          messages: targetChat ? targetChat.messages.slice(-5) : []
        };
        document.getElementById('exportPacketBox').value = JSON.stringify(pkt);
        document.getElementById('importPacketBox').value = '';
        openModal('modalOfflinePacket');
      }

      document.getElementById('btnOpenOfflinePacketModal').addEventListener('click', openOfflinePacketModal);

      document.getElementById('btnFlushOfflineQueueNow').addEventListener('click', () => {
        if (!isInternetConnected()) {
          showToast('Still offline — use Copy/Import Packet below to transfer offline');
          return;
        }
        flushOfflineOutboxWhenOnline();
        openOfflinePacketModal();
      });

      document.getElementById('btnCopyPacketJson').addEventListener('click', () => {
        copyTextToClipboard(document.getElementById('exportPacketBox').value);
        showToast('Portable P2P packet copied');
      });

      document.getElementById('btnImportPacketJson').addEventListener('click', () => {
        try {
          const raw = document.getElementById('importPacketBox').value.trim();
          const pkt = JSON.parse(raw);
          if (!pkt || !Array.isArray(pkt.messages)) {
            showToast('Invalid packet format');
            return;
          }
          const chat = state.chats.find(c => c.id === pkt.chatId) || state.chats[0];
          let added = 0;
          pkt.messages.forEach(m => {
            if (m && m.id && !state.seenMeshMessageIds.includes(m.id)) {
              state.seenMeshMessageIds.push(m.id);
              chat.messages.push({ ...m, sender: m.sender === 'me' ? 'peer' : m.sender, offlineQueued: false, relayActive: false, seenByPeer: true });
              added++;
            }
          });
          saveState(true);
          renderChats();
          if (currentChatId === chat.id) renderMessages();
          closeModal('modalOfflinePacket');
          showToast(`Received ${added} message(s) from offline packet!`);
        } catch (e) {
          showToast('Could not parse packet JSON');
        }
      });

      document.getElementById('rowDirectP2pConnect').addEventListener('click', () => {
        initLivePeerConnection();
        syncProfileUI();
        openModal('modalDirectPeer');
      });

      document.getElementById('menuConnectPeerId').addEventListener('click', () => {
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        initLivePeerConnection();
        syncProfileUI();
        openModal('modalDirectPeer');
      });

      document.getElementById('btnCopyLivePeerId').addEventListener('click', () => {
        if (!myLivePeerId) {
          showToast('Peer ID not ready yet');
          return;
        }
        copyTextToClipboard(myLivePeerId);
        showToast('Live Peer ID copied!');
      });

      document.getElementById('btnConnectRemotePeer').addEventListener('click', () => {
        const remoteId = document.getElementById('remotePeerIdInput').value.trim();
        if (!remoteId) {
          showToast('Enter a remote Peer ID');
          return;
        }
        initLivePeerConnection();
        let targetChat = state.chats.find(c => c.id === currentChatId) || state.chats[0];
        targetChat.remotePeerId = remoteId;
        if (peerInstance && !peerInstance.destroyed) {
          const conn = peerInstance.connect(remoteId, { reliable: true });
          wirePeerDataChannel(conn);
        }
        saveState();
        renderChats();
        closeModal('modalDirectPeer');
        openChat(targetChat.id);
        showToast(`Linked live Peer ID to ${targetChat.name}`);
      });

      document.querySelectorAll('[data-transport]').forEach(pill => {
        pill.addEventListener('click', () => {
          const t = pill.getAttribute('data-transport');
          state.transports[t] = !state.transports[t];
          saveState();
          updateNetworkAndTransportUI();
          if (t === 'p2p' && state.transports.p2p) initLivePeerConnection();
          showToast(`${t.toUpperCase()} ${state.transports[t] ? 'Enabled' : 'Paused'}`);
        });
      });

      document.getElementById('btnOpenTopology').addEventListener('click', () => openModal('modalTopology'));
      document.getElementById('btnInspectNodes').addEventListener('click', () => openModal('modalTopology'));
      document.getElementById('rowMeshSettings').addEventListener('click', () => {
        updateNetworkAndTransportUI();
        openModal('modalMeshSettings');
      });
      document.getElementById('modalToggleBt').addEventListener('click', () => {
        state.transports.bt = !state.transports.bt;
        saveState();
        updateNetworkAndTransportUI();
      });
      document.getElementById('modalToggleWifi').addEventListener('click', () => {
        state.transports.wifi = !state.transports.wifi;
        saveState();
        updateNetworkAndTransportUI();
      });
      document.getElementById('modalToggleP2p').addEventListener('click', () => {
        state.transports.p2p = !state.transports.p2p;
        saveState();
        updateNetworkAndTransportUI();
        if (state.transports.p2p) initLivePeerConnection();
      });
      document.getElementById('rowRestoreSampleContacts').addEventListener('click', restoreSampleContacts);

      document.querySelectorAll('#bottomNav .nav-item').forEach(btn => {
        btn.addEventListener('click', () => {
          const tab = btn.getAttribute('data-tab');
          activeTab = tab;
          document.querySelectorAll('#bottomNav .nav-item').forEach(b => b.classList.toggle('active', b === btn));
          ['chats', 'updates', 'communities', 'calls', 'you'].forEach(t => {
            document.getElementById('tab-' + t).classList.toggle('hidden', t !== tab);
          });
          if (tab === 'chats') renderChats();
          if (tab === 'updates') renderUpdates();
          if (tab === 'communities') renderCommunities();
          if (tab === 'calls') renderCalls();
          if (tab === 'you') syncProfileUI();
        });
      });

      document.getElementById('chatSearchInput').addEventListener('input', (e) => {
        searchQuery = e.target.value;
        renderChats();
      });

      document.querySelectorAll('#chatFilterChips .chip').forEach(ch => {
        ch.addEventListener('click', () => {
          activeFilter = ch.getAttribute('data-filter');
          document.querySelectorAll('#chatFilterChips .chip').forEach(c => c.classList.toggle('active', c === ch));
          renderChats();
        });
      });

      document.getElementById('chatListContainer').addEventListener('click', (e) => {
        if (e.target.closest('#btnEmptyRestoreChats')) {
          restoreSampleContacts();
          return;
        }
        const row = e.target.closest('[data-open-chat]');
        if (row) openChat(row.getAttribute('data-open-chat'));
      });

      document.getElementById('btnAddPeerFab').addEventListener('click', () => {
        document.getElementById('newPeerName').value = '';
        document.getElementById('newPeerHandle').value = '';
        document.getElementById('newPeerPhone').value = '';
        document.getElementById('newPeerRemoteId').value = '';
        openModal('modalAddPeer');
      });

      document.getElementById('btnConfirmAddPeer').addEventListener('click', () => {
        const name = document.getElementById('newPeerName').value.trim();
        let handle = document.getElementById('newPeerHandle').value.trim();
        const phone = document.getElementById('newPeerPhone').value.trim() || '+880 1700-000000';
        const remotePeerId = document.getElementById('newPeerRemoteId').value.trim();
        if (!name) {
          showToast('Please enter a peer display name');
          return;
        }
        if (!handle) handle = '@' + name.toLowerCase().replace(/[^a-z0-9]/g, '') + '_p2p';
        if (!handle.startsWith('@')) handle = '@' + handle;

        const newChat = {
          id: 'peer_' + Date.now(), name, handle, phone, remotePeerId,
          avatar: makeSvgAvatar(name.slice(0, 2).toUpperCase(), '#0a332c', '#00a884'),
          isGroup: false, pinned: false, favourite: false, unread: 0,
          nodeNumber: 102, hops: remotePeerId ? 'Live Internet P2P' : 'Local Mesh / Queue',
          lastTime: nowTime(), messages: []
        };
        state.chats.unshift(newChat);
        saveState();
        renderChats();
        closeModal('modalAddPeer');
        openChat(newChat.id);
        showToast(`Connected ${name}`);
      });

      document.getElementById('btnBackFromChat').addEventListener('click', () => {
        document.getElementById('chatView').classList.add('hidden');
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        currentChatId = null;
        renderChats();
      });

      document.getElementById('chatHeaderProfileTrigger').addEventListener('click', openContactInfo);
      document.getElementById('menuViewContactInfo').addEventListener('click', () => {
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        openContactInfo();
      });

      document.getElementById('btnChatMoreMenu').addEventListener('click', (e) => {
        e.stopPropagation();
        document.getElementById('chatDropdownMenu').classList.toggle('hidden');
      });

      document.getElementById('menuToggleFavourite').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        chat.favourite = !chat.favourite;
        saveState();
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        showToast(chat.favourite ? 'Added to Favourites' : 'Removed from Favourites');
      });

      document.getElementById('menuClearChat').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (!chat) return;
        chat.messages = [];
        saveState(true);
        renderMessages();
        renderChats();
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        showToast('Messages cleared');
      });

      document.getElementById('menuBlockToggle').addEventListener('click', () => {
        document.getElementById('chatDropdownMenu').classList.add('hidden');
        if (currentChatId) toggleBlockContact(currentChatId);
      });

      document.getElementById('chatBlockedFooter').addEventListener('click', () => {
        if (currentChatId) toggleBlockContact(currentChatId);
      });

      const msgInput = document.getElementById('messageInput');
      const iconMic = document.getElementById('iconMic');
      const iconSend = document.getElementById('iconSend');

      function updateSendMicButton() {
        const hasText = msgInput.value.trim().length > 0;
        iconMic.classList.toggle('hidden', hasText || isRecording);
        iconSend.classList.toggle('hidden', !hasText && !isRecording);
      }

      msgInput.addEventListener('input', updateSendMicButton);
      msgInput.addEventListener('keydown', (e) => {
        if (e.key === 'Enter' && msgInput.value.trim()) {
          e.preventDefault();
          const txt = msgInput.value.trim();
          msgInput.value = '';
          updateSendMicButton();
          pushMessageToCurrentChat({ type: 'text', text: txt });
        }
      });

      document.getElementById('btnSendOrMic').addEventListener('click', () => {
        const txt = msgInput.value.trim();
        if (txt) {
          msgInput.value = '';
          updateSendMicButton();
          pushMessageToCurrentChat({ type: 'text', text: txt });
          return;
        }

        if (!isRecording) {
          isRecording = true;
          recSeconds = 0;
          document.getElementById('btnSendOrMic').classList.add('recording');
          document.getElementById('recordingTimerBadge').classList.remove('hidden');
          document.getElementById('recordingTimerBadge').textContent = '0:00';
          iconMic.classList.add('hidden');
          iconSend.classList.remove('hidden');
          recInterval = setInterval(() => {
            recSeconds++;
            const m = Math.floor(recSeconds / 60);
            const s = String(recSeconds % 60).padStart(2, '0');
            document.getElementById('recordingTimerBadge').textContent = `${m}:${s}`;
          }, 1000);
          showToast('Recording voice note...');
        } else {
          isRecording = false;
          clearInterval(recInterval);
          const dur = `0:${String(Math.max(1, recSeconds)).padStart(2, '0')}`;
          document.getElementById('btnSendOrMic').classList.remove('recording');
          document.getElementById('recordingTimerBadge').classList.add('hidden');
          updateSendMicButton();
          pushMessageToCurrentChat({ type: 'audio', duration: dur });
        }
      });

      document.getElementById('messagesContainer').addEventListener('click', (e) => {
        const seenBtn = e.target.closest('[data-mark-seen]');
        if (seenBtn) {
          const mid = seenBtn.getAttribute('data-mark-seen');
          stopAllRelaysForMessage(mid, true);
          saveState(true);
          renderMessages();
          renderChats();
          showToast('Marked as Seen — remaining relays stopped!');
          return;
        }

        const lb = e.target.closest('[data-lightbox]');
        if (lb) {
          document.getElementById('lightboxImg').src = lb.getAttribute('data-lightbox');
          openModal('modalLightbox');
          return;
        }

        const playBtn = e.target.closest('[data-play-audio]');
        if (playBtn) {
          const mid = playBtn.getAttribute('data-play-audio');
          const bar = document.getElementById('audioBar_' + mid);
          if (bar) bar.style.width = '100%';
          playTone(540, 0.25);
          showToast('Playing voice note');
          return;
        }

        const voteBtn = e.target.closest('[data-vote-msg]');
        if (voteBtn) {
          const mid = voteBtn.getAttribute('data-vote-msg');
          const idx = parseInt(voteBtn.getAttribute('data-vote-idx'), 10);
          const chat = state.chats.find(c => c.id === currentChatId);
          const m = chat && chat.messages.find(x => x.id === mid);
          if (m && m.options && m.options[idx]) {
            m.options[idx].votes += 1;
            saveState(true);
            renderMessages();
            showToast('Vote recorded');
          }
        }
      });

      document.getElementById('btnOpenAttach').addEventListener('click', () => openModal('modalAttach'));
      document.getElementById('btnChatCamera').addEventListener('click', openCameraModal);
      document.getElementById('attCamera').addEventListener('click', () => { closeModal('modalAttach'); openCameraModal(); });

      document.getElementById('btnCaptureSnapshot').addEventListener('click', () => {
        const video = document.getElementById('cameraVideoEl');
        let imgUrl = makeSampleMediaCard('P2P Camera Snapshot', nowTime(), '#25d366');
        try {
          if (!video.classList.contains('hidden') && video.videoWidth > 0) {
            const c = document.createElement('canvas');
            c.width = video.videoWidth;
            c.height = video.videoHeight;
            c.getContext('2d').drawImage(video, 0, 0);
            imgUrl = c.toDataURL('image/jpeg', 0.82);
          }
        } catch (e) {}
        closeModal('modalCamera');
        pushMessageToCurrentChat({ type: 'image', imageUrl: imgUrl, caption: 'Camera Photo' });
      });

      document.getElementById('attGallery').addEventListener('click', () => {
        closeModal('modalAttach');
        document.getElementById('galleryFileInput').value = '';
        document.getElementById('galleryFileInput').click();
      });

      document.getElementById('galleryFileInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => pushMessageToCurrentChat({ type: 'image', imageUrl: ev.target.result, caption: file.name });
        reader.readAsDataURL(file);
      });

      document.getElementById('attDocument').addEventListener('click', () => {
        closeModal('modalAttach');
        document.getElementById('docFileInput').value = '';
        document.getElementById('docFileInput').click();
      });

      document.getElementById('docFileInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const kb = Math.max(1, Math.round(file.size / 1024));
        pushMessageToCurrentChat({ type: 'doc', fileName: file.name, fileSize: `${kb} KB` });
      });

      document.getElementById('attLocation').addEventListener('click', () => {
        closeModal('modalAttach');
        if (navigator.geolocation) {
          navigator.geolocation.getCurrentPosition(
            (pos) => pushMessageToCurrentChat({ type: 'location', coords: `Lat ${pos.coords.latitude.toFixed(5)}, Lng ${pos.coords.longitude.toFixed(5)}` }),
            () => pushMessageToCurrentChat({ type: 'location', coords: 'Lat 23.8103, Lng 90.4125 (Mesh GPS)' })
          );
        } else {
          pushMessageToCurrentChat({ type: 'location', coords: 'Lat 23.8103, Lng 90.4125 (Mesh GPS)' });
        }
      });

      document.getElementById('attContact').addEventListener('click', () => {
        closeModal('modalAttach');
        pushMessageToCurrentChat({
          type: 'contact', contactName: state.profile.name,
          contactHandle: state.profile.handle, contactPhone: state.profile.phone
        });
      });

      document.getElementById('attPoll').addEventListener('click', () => {
        closeModal('modalAttach');
        document.getElementById('pollQuestionInput').value = '';
        document.getElementById('pollOpt1Input').value = '';
        document.getElementById('pollOpt2Input').value = '';
        openModal('modalPoll');
      });

      document.getElementById('btnSendPoll').addEventListener('click', () => {
        const q = document.getElementById('pollQuestionInput').value.trim();
        const o1 = document.getElementById('pollOpt1Input').value.trim() || 'Option A';
        const o2 = document.getElementById('pollOpt2Input').value.trim() || 'Option B';
        if (!q) { showToast('Please enter a poll question'); return; }
        closeModal('modalPoll');
        pushMessageToCurrentChat({ type: 'poll', question: q, options: [{ label: o1, votes: 0 }, { label: o2, votes: 0 }] });
      });

      document.getElementById('btnCloseContactInfo').addEventListener('click', () => document.getElementById('contactInfoView').classList.add('hidden'));
      document.getElementById('btnInfoAudioCall').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (chat) startCall(chat.name, 'Voice');
      });
      document.getElementById('btnInfoVideoCall').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        if (chat) startCall(chat.name, 'Video');
      });
      document.getElementById('btnInfoSearchChat').addEventListener('click', () => document.getElementById('contactInfoView').classList.add('hidden'));
      document.getElementById('btnInfoBlockAction').addEventListener('click', () => {
        if (currentChatId) toggleBlockContact(currentChatId);
      });

      document.querySelectorAll('#galleryFilterTabs .chip').forEach(ch => {
        ch.addEventListener('click', () => {
          galleryFilter = ch.getAttribute('data-gfilter');
          document.querySelectorAll('#galleryFilterTabs .chip').forEach(c => c.classList.toggle('active', c === ch));
          renderSharedGallery();
        });
      });

      document.getElementById('sharedGalleryContainer').addEventListener('click', (e) => {
        const lb = e.target.closest('[data-lightbox]');
        if (lb) {
          document.getElementById('lightboxImg').src = lb.getAttribute('data-lightbox');
          openModal('modalLightbox');
        }
      });

      document.getElementById('btnQuickAudioCall').addEventListener('click', () => startCall('Target Node #100', 'Voice'));
      document.getElementById('btnQuickVideoCall').addEventListener('click', () => startCall('Target Node #100', 'Video'));
      document.getElementById('btnChatAudioCall').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        startCall(chat ? chat.name : 'Mesh Peer', 'Voice');
      });
      document.getElementById('btnChatVideoCall').addEventListener('click', () => {
        const chat = state.chats.find(c => c.id === currentChatId);
        startCall(chat ? chat.name : 'Mesh Peer', 'Video');
      });
      document.getElementById('btnScheduleCall').addEventListener('click', () => showToast('Scheduled encrypted P2P mesh call reminder'));

      const keypadGrid = document.getElementById('keypadGrid');
      const keypadInput = document.getElementById('keypadInput');
      ['1','2','3','4','5','6','7','8','9','*','0','#'].forEach(k => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'btn-secondary';
        b.style.padding = '12px';
        b.style.fontSize = '16px';
        b.style.fontWeight = '700';
        b.textContent = k;
        b.addEventListener('click', () => { keypadInput.value += k; playTone(440, 0.05); });
        keypadGrid.appendChild(b);
      });

      document.getElementById('btnOpenKeypad').addEventListener('click', () => { keypadInput.value = ''; openModal('modalKeypad'); });
      document.getElementById('btnKeypadAudioCall').addEventListener('click', () => {
        const target = keypadInput.value.trim() || '+880 1700-000100';
        closeModal('modalKeypad');
        startCall(target, 'Voice');
      });
      document.getElementById('btnKeypadVideoCall').addEventListener('click', () => {
        const target = keypadInput.value.trim() || '+880 1700-000100';
        closeModal('modalKeypad');
        startCall(target, 'Video');
      });

      document.getElementById('callLogsContainer').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-call-peer]');
        if (btn) startCall(btn.getAttribute('data-call-peer'), btn.getAttribute('data-call-mode') || 'Voice');
      });

      document.getElementById('btnToggleMuteCall').addEventListener('click', () => {
        callMuted = !callMuted;
        showToast(callMuted ? 'Microphone muted' : 'Microphone unmuted');
      });
      document.getElementById('btnToggleSpeakerCall').addEventListener('click', () => {
        callSpeaker = !callSpeaker;
        showToast(callSpeaker ? 'Speaker ON' : 'Earpiece ON');
      });
      document.getElementById('btnEndCall').addEventListener('click', endActiveCall);

      document.getElementById('btnCreateNewGroup').addEventListener('click', () => {
        document.getElementById('newGroupNameInput').value = '';
        openModal('modalNewGroup');
      });
      document.getElementById('btnConfirmCreateGroup').addEventListener('click', () => {
        const name = document.getElementById('newGroupNameInput').value.trim();
        if (!name) { showToast('Enter a group name'); return; }
        const grp = {
          id: 'grp_' + Date.now(), name, handle: '@meshgroup', phone: '', remotePeerId: '',
          avatar: makeSvgAvatar(name.slice(0, 2).toUpperCase(), '#0a332c', '#00a884'),
          isGroup: true, pinned: false, favourite: false, unread: 0,
          nodeNumber: 100, hops: 'Multi-hop Group', lastTime: nowTime(),
          messages: [{ id: 'gm_' + Date.now(), sender: 'peer', type: 'text', text: `Created group "${name}"`, time: nowTime(), status: 'read', hopCount: 1, relayActive: false, seenByPeer: true }]
        };
        state.chats.unshift(grp);
        saveState();
        renderCommunities();
        renderChats();
        closeModal('modalNewGroup');
        showToast(`Group "${name}" created`);
      });

      document.getElementById('btnOpenBlogComposer').addEventListener('click', openBlogComposerModal);
      document.getElementById('updatesComposerPrompt').addEventListener('click', openBlogComposerModal);

      document.getElementById('statusStripContainer').addEventListener('click', (e) => {
        const card = e.target.closest('[data-status-id]');
        if (!card) return;
        if (card.getAttribute('data-status-create') === '1') openBlogComposerModal();
        else {
          const sid = card.getAttribute('data-status-id');
          if (state.chats.some(c => c.id === sid)) openChat(sid);
        }
      });

      document.querySelectorAll('#blogFilterChips .chip').forEach(ch => {
        ch.addEventListener('click', () => {
          blogFilter = ch.getAttribute('data-bfilter');
          document.querySelectorAll('#blogFilterChips .chip').forEach(c => c.classList.toggle('active', c === ch));
          renderUpdates();
        });
      });

      document.getElementById('btnPickBlogImageFile').addEventListener('click', () => {
        document.getElementById('blogPostImageInput').value = '';
        document.getElementById('blogPostImageInput').click();
      });

      document.getElementById('blogPostImageInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          pendingBlogImageData = ev.target.result;
          document.getElementById('blogImageUrlInput').value = file.name;
          document.getElementById('blogComposerImgPreview').src = pendingBlogImageData;
          document.getElementById('blogComposerImgPreviewWrap').classList.remove('hidden');
        };
        reader.readAsDataURL(file);
      });

      document.getElementById('btnClearBlogComposerImg').addEventListener('click', () => {
        pendingBlogImageData = '';
        document.getElementById('blogImageUrlInput').value = '';
        document.getElementById('blogComposerImgPreview').src = '';
        document.getElementById('blogComposerImgPreviewWrap').classList.add('hidden');
      });

      document.getElementById('btnPublishBlogPost').addEventListener('click', () => {
        const channel = document.getElementById('blogChannelInput').value.trim() || `${state.profile.name} Channel`;
        const title = document.getElementById('blogTitleInput').value.trim();
        const body = document.getElementById('blogBodyInput').value.trim();
        const urlInputVal = document.getElementById('blogImageUrlInput').value.trim();
        const linkUrl = document.getElementById('blogLinkUrlInput').value.trim();
        const tagsRaw = document.getElementById('blogTagsInput').value.trim();
        const alsoStatus = document.getElementById('blogAlsoSetStatusCheck').checked;

        let finalImageUrl = pendingBlogImageData;
        if (!finalImageUrl && urlInputVal && /^https?:\/\//i.test(urlInputVal)) {
          finalImageUrl = urlInputVal;
        }

        if (!title && !body && !finalImageUrl && !linkUrl) {
          showToast('Please write a headline, post body, photo, or link');
          return;
        }

        const tags = tagsRaw ? tagsRaw.split(',').map(t => t.trim().replace(/^#/, '')).filter(Boolean).slice(0, 6) : [];
        const newPost = {
          id: 'bp_' + Date.now(), authorName: state.profile.name, handle: state.profile.handle,
          channel, avatar: state.profile.avatar, title: title || channel, body,
          imageUrl: finalImageUrl, linkUrl, tags, time: `Today, ${nowTime()}`,
          likes: 0, likedByMe: false, loves: 0, lovedByMe: false, isMine: true
        };

        state.blogPosts.unshift(newPost);
        if (alsoStatus) state.profile.status = title || body || `Posted in ${channel}`;
        saveState(true);
        syncProfileUI();
        renderUpdates();
        closeModal('modalCreateBlogPost');
        showToast('Blog / channel post published!');
      });

      document.getElementById('blogFeedContainer').addEventListener('click', (e) => {
        const lb = e.target.closest('[data-lightbox]');
        if (lb) {
          document.getElementById('lightboxImg').src = lb.getAttribute('data-lightbox');
          openModal('modalLightbox');
          return;
        }

        const delBtn = e.target.closest('[data-delete-post]');
        if (delBtn) {
          const pid = delBtn.getAttribute('data-delete-post');
          state.blogPosts = state.blogPosts.filter(p => p.id !== pid);
          saveState(true);
          renderUpdates();
          showToast('Post removed');
          return;
        }

        const likeBtn = e.target.closest('[data-like-post]');
        if (likeBtn) {
          const pid = likeBtn.getAttribute('data-like-post');
          const p = state.blogPosts.find(x => x.id === pid);
          if (p) {
            p.likedByMe = !p.likedByMe;
            p.likes = Math.max(0, (p.likes || 0) + (p.likedByMe ? 1 : -1));
            saveState(true);
            renderUpdates();
          }
          return;
        }

        const loveBtn = e.target.closest('[data-love-post]');
        if (loveBtn) {
          const pid = loveBtn.getAttribute('data-love-post');
          const p = state.blogPosts.find(x => x.id === pid);
          if (p) {
            p.lovedByMe = !p.lovedByMe;
            p.loves = Math.max(0, (p.loves || 0) + (p.lovedByMe ? 1 : -1));
            saveState(true);
            renderUpdates();
          }
          return;
        }

        const shareBtn = e.target.closest('[data-share-post]');
        if (shareBtn) {
          const pid = shareBtn.getAttribute('data-share-post');
          const p = state.blogPosts.find(x => x.id === pid);
          if (p) {
            const summary = `${p.title}${p.body ? ' — ' + p.body : ''}${p.linkUrl ? ' ' + p.linkUrl : ''}`;
            copyTextToClipboard(summary);
            showToast('Post copied to clipboard');
          }
        }
      });

      document.getElementById('btnChangeAvatar').addEventListener('click', () => {
        document.getElementById('profilePhotoInput').value = '';
        document.getElementById('profilePhotoInput').click();
      });

      document.getElementById('profilePhotoInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          state.profile.avatar = ev.target.result;
          saveState();
          syncProfileUI();
          showToast('Profile photo updated');
        };
        reader.readAsDataURL(file);
      });

      document.getElementById('rowEditProfile').addEventListener('click', () => {
        document.getElementById('editNameInput').value = state.profile.name;
        document.getElementById('editHandleInput').value = state.profile.handle;
        document.getElementById('editPhoneInput').value = state.profile.phone;
        document.getElementById('editStatusInput').value = state.profile.status;
        openModal('modalEditProfile');
      });

      document.getElementById('btnSaveProfile').addEventListener('click', () => {
        const name = document.getElementById('editNameInput').value.trim();
        let handle = document.getElementById('editHandleInput').value.trim();
        const phone = document.getElementById('editPhoneInput').value.trim();
        const status = document.getElementById('editStatusInput').value.trim();
        if (!name) { showToast('Display name cannot be empty'); return; }
        if (!handle) handle = '@peer';
        if (!handle.startsWith('@')) handle = '@' + handle;
        handle = handle.replace(/\s+/g, '_').toLowerCase();

        state.profile.name = name;
        state.profile.handle = handle;
        state.profile.phone = phone || state.profile.phone;
        state.profile.status = status || state.profile.status;
        saveState();
        syncProfileUI();
        closeModal('modalEditProfile');
        showToast('Profile saved');
      });

      document.getElementById('rowQrIdentity').addEventListener('click', () => openQrModal('my'));
      document.getElementById('btnProfileShareIcon').addEventListener('click', () => openQrModal('my'));
      document.getElementById('qrSubTabMy').addEventListener('click', () => switchQrSubTab('my'));
      document.getElementById('qrSubTabScan').addEventListener('click', () => switchQrSubTab('scan'));

      document.getElementById('btnSaveQrPng').addEventListener('click', () => {
        const canvas = document.getElementById('myQrCanvas');
        const link = document.createElement('a');
        link.download = `${state.profile.handle.replace('@', '')}-p2p-qr.png`;
        link.href = canvas.toDataURL('image/png');
        link.click();
        showToast('QR code downloaded as PNG');
      });

      document.getElementById('btnCopyMyLink').addEventListener('click', () => {
        copyTextToClipboard(myLivePeerId || buildQrPayload());
        showToast('Copied your P2P identity / Peer ID');
      });

      document.getElementById('btnScanFromGallery').addEventListener('click', () => {
        document.getElementById('qrGalleryFileInput').value = '';
        document.getElementById('qrGalleryFileInput').click();
      });

      document.getElementById('qrGalleryFileInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        connectPeerFromQr({ name: 'Scanned QR Peer', handle: '@qr_peer', phone: '+880 1700-000103', peerId: '' });
      });

      document.getElementById('btnDemoQrScan').addEventListener('click', () => {
        connectPeerFromQr({ name: 'Node #103 • Aria Chen', handle: '@node103', phone: '+880 1700-000103', peerId: '' });
      });

      document.getElementById('rowBackupKey').addEventListener('click', () => {
        renderYouPhraseKeyGrid();
        document.getElementById('encryptedKeyBox').value = '';
        openModal('modalEncryptedKey');
      });

      document.getElementById('btnCopyEncryptedKey').addEventListener('click', () => {
        const phraseText = normalizePhrase(state.profile.phraseKey || activePhrase);
        copyTextToClipboard(phraseText);
        showToast('12-word phrase copied');
      });

      document.getElementById('btnSaveEncryptedKeyFile').addEventListener('click', () => {
        const phraseText = normalizePhrase(state.profile.phraseKey || activePhrase);
        const blob = new Blob([phraseText], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `${state.profile.handle.replace('@', '')}-12word-phrase.txt`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Saved 12-word phrase .txt file');
      });

      document.getElementById('btnApplyRestoreKey').addEventListener('click', () => {
        const val = document.getElementById('encryptedKeyBox').value.trim();
        if (loginOrRestoreWithTwelveWordPhrase(val)) {
          closeModal('modalEncryptedKey');
        }
      });

      document.getElementById('rowSwitchAccount').addEventListener('click', () => openAuthView(false));
      document.getElementById('rowLogoutAccount').addEventListener('click', () => openAuthView(true));

      document.getElementById('savedAccountsListContainer').addEventListener('click', (e) => {
        const el = e.target.closest('[data-login-acc-idx]');
        if (!el) return;
        const idx = parseInt(el.getAttribute('data-login-acc-idx'), 10);
        const acc = state.savedAccounts[idx];
        if (!acc) return;

        const targetPhrase = isValidTwelveWordPhrase(acc.phraseKey) ? normalizePhrase(acc.phraseKey) : generateTwelveWordPhrase();
        const snap = loadPhraseAccountSnapshot(targetPhrase);

        state.profile = snap && snap.profile ? { ...snap.profile, phraseKey: targetPhrase } : { ...acc, phraseKey: targetPhrase };
        activePhrase = targetPhrase;
        usdWallet = (snap && snap.wallet)
          ? Object.assign(createDefaultUsdWallet(targetPhrase), snap.wallet, { phrase: targetPhrase })
          : loadUsdWallet(targetPhrase, true);

        state.isLoggedIn = true;
        saveState();
        saveUsdWallet(usdWallet);
        updateNetworkAndTransportUI();
        renderChats();
        renderUpdates();
        renderCommunities();
        renderCalls();
        refreshDonateModalUI();
        document.getElementById('authOverlayView').classList.add('hidden');
        showToast(`Logged in as ${state.profile.name}`);
      });

      document.getElementById('btnAuthCreateAccount').addEventListener('click', () => {
        const name = document.getElementById('authNewName').value.trim();
        let handle = document.getElementById('authNewHandle').value.trim();
        const phone = document.getElementById('authNewPhone').value.trim() || '+880 1700-000000';
        if (!name) { showToast('Please enter a display name'); return; }
        if (!handle) handle = '@' + name.toLowerCase().replace(/[^a-z0-9]/g, '') + '_p2p';
        if (!handle.startsWith('@')) handle = '@' + handle;
        handle = handle.replace(/\s+/g, '_').toLowerCase();

        const generatedPhrase = generateTwelveWordPhrase();
        const newAcc = {
          id: 'acc_' + Date.now(), name, handle, phone,
          status: 'Active on P2P', phraseKey: generatedPhrase,
          avatar: makeSvgAvatar(name.slice(0, 2).toUpperCase(), '#0a332c', '#00a884')
        };
        state.profile = { ...newAcc };
        activePhrase = generatedPhrase;
        usdWallet = createDefaultUsdWallet(generatedPhrase);
        state.savedAccounts.unshift({ ...newAcc });
        state.isLoggedIn = true;
        saveState();
        saveUsdWallet(usdWallet);
        updateNetworkAndTransportUI();
        renderChats();
        renderUpdates();
        renderCommunities();
        renderCalls();
        refreshDonateModalUI();
        document.getElementById('authOverlayView').classList.add('hidden');
        showToast(`Created ${name} • 12-word phrase ready in You tab`);
      });

      document.getElementById('btnAuthImportKey').addEventListener('click', () => {
        const raw = document.getElementById('authImportKeyInput').value.trim();
        if (loginOrRestoreWithTwelveWordPhrase(raw)) {
          document.getElementById('authOverlayView').classList.add('hidden');
        }
      });

      document.getElementById('rowBlockedContacts').addEventListener('click', () => {
        const box = document.getElementById('blockedModalItems');
        if (state.blockedIds.length === 0) {
          box.innerHTML = `<div style="padding:18px; text-align:center; color:var(--text-2); font-size:13px;">No contacts are currently blocked.</div>`;
        } else {
          box.innerHTML = state.blockedIds.map(id => {
            const c = state.chats.find(x => x.id === id);
            const label = c ? `${c.name} (${c.handle})` : id;
            return `<div class="flex items-center justify-between" style="padding:10px 0; border-bottom:1px solid var(--border);"><span style="font-size:13.5px; font-weight:600;">${esc(label)}</span><button type="button" class="chip active" data-unblock-id="${esc(id)}">Unblock</button></div>`;
          }).join('');
        }
        openModal('modalBlockedList');
      });

      document.getElementById('blockedModalItems').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-unblock-id]');
        if (btn) {
          toggleBlockContact(btn.getAttribute('data-unblock-id'));
          closeModal('modalBlockedList');
        }
      });

      document.getElementById('rowAboutApp').addEventListener('click', () => openModal('modalAboutApp'));
      document.getElementById('rowTermsLegal').addEventListener('click', () => openModal('modalTermsLegal'));

      // ==================== DOLLAR RECHARGE, DUE & 30-DAY LOCK LISTENERS ====================
      document.querySelectorAll('.fx-pkg-card').forEach(card => {
        card.addEventListener('click', () => {
          document.querySelectorAll('.fx-pkg-card').forEach(c => c.classList.remove('selected'));
          card.classList.add('selected');
          const usd = card.getAttribute('data-fx-usd');
          const days = card.getAttribute('data-fx-days');
          document.getElementById('fxCustomUsdInput').value = Number(usd).toFixed(2);
          document.getElementById('fxCustomDaysInput').value = days;
        });
      });

      document.getElementById('fxUseMyPhoneBtn').addEventListener('click', () => {
        document.getElementById('fxFriendSelect').value = '__self__';
        document.getElementById('fxRecipientPhoneInput').value = state.profile.phone || '+880 1700-000001';
        document.getElementById('fxRecipientLabelInput').value = `Self (${state.profile.handle || '@mdsohan'})`;
        showToast('Filled your mobile number');
      });

      document.getElementById('fxFriendSelect').addEventListener('change', (e) => {
        const val = e.target.value;
        if (val === '__self__') {
          document.getElementById('fxRecipientPhoneInput').value = state.profile.phone || '+880 1700-000001';
          document.getElementById('fxRecipientLabelInput').value = `Self (${state.profile.handle || '@mdsohan'})`;
        } else {
          const peer = state.chats.find(c => c.id === val);
          if (peer) {
            document.getElementById('fxRecipientPhoneInput').value = peer.phone || '';
            document.getElementById('fxRecipientLabelInput').value = `${peer.name} (${peer.handle})`;
          }
        }
      });

      document.getElementById('fxPayNowUsdBtn').addEventListener('click', () => applyUsdRechargeAction('paid'));
      document.getElementById('fxTakeDueUsdBtn').addEventListener('click', () => applyUsdRechargeAction('due'));

      document.getElementById('fxPendingDuesContainer').addEventListener('click', (e) => {
        const okBtn = e.target.closest('.fx-submit-txn-btn');
        if (okBtn) {
          const dueId = okBtn.getAttribute('data-fx-due-id');
          const inp = document.getElementById('fxTxnInput_' + dueId);
          const txnId = inp ? inp.value.trim() : '';
          if (!txnId) {
            showToast('Please paste or type a TxnID before pressing OK');
            return;
          }
          const idx = (usdWallet.pendingDues || []).findIndex(d => d.id === dueId);
          if (idx === -1) return;
          const dueItem = usdWallet.pendingDues.splice(idx, 1)[0];
          const now = Date.now();
          const lockedEntry = Object.assign({}, dueItem, {
            txnId,
            paidAt: now,
            lockExpiresAt: now + THIRTY_DAYS_MS
          });
          usdWallet.lockedDues.push(lockedEntry);
          usdWallet.history.unshift({
            id: 'tx_' + now + '_' + Math.random().toString(36).slice(2, 5),
            kind: 'DUE_LOCKED_30D',
            title: dueItem.title,
            usd: dueItem.usd,
            recipientPhone: dueItem.recipientPhone,
            recipientLabel: dueItem.recipientLabel,
            txnId,
            lockExpiresAt: lockedEntry.lockExpiresAt,
            ts: now
          });
          saveUsdWallet(usdWallet);
          renderUsdDuesAndLockedLists();
          tickUsdCountdown(now);
          showToast(`TxnID saved: $${Number(dueItem.usd).toFixed(2)} locked at bottom for 30 days`);
          return;
        }

        const card = e.target.closest('[data-fx-inspect-due]');
        if (card) {
          const dueId = card.getAttribute('data-fx-inspect-due');
          const item = (usdWallet.pendingDues || []).find(d => d.id === dueId);
          if (item) {
            openUsdDetailModal(
              `Open Due: $${Number(item.usd).toFixed(2)} (${item.title})`,
              `<p><strong>Recipient:</strong> ${esc(item.recipientLabel || 'Self')} (${esc(item.recipientPhone)})</p>
               <p><strong>Package:</strong> ${esc(item.title)} • $${Number(item.usd).toFixed(2)} USD</p>
               <p><strong>Method:</strong> ${esc((item.method || 'bkash').toUpperCase())}</p>
               <p><strong>Created:</strong> ${new Date(item.createdAt).toLocaleString()}</p>
               <p style="margin-top:8px; color:#fcd34d;">Enter a TxnID and press <strong>OK</strong> to lock this entry for 30 days at the bottom, after which it auto-clears.</p>`
            );
          }
        }
      });

      document.getElementById('fxLockedDuesContainer').addEventListener('click', (e) => {
        const card = e.target.closest('[data-fx-inspect-locked]');
        if (!card) return;
        const lid = card.getAttribute('data-fx-inspect-locked');
        const item = (usdWallet.lockedDues || []).find(x => x.id === lid);
        if (!item) return;
        openUsdDetailModal(
          `30-Day Locked Entry: $${Number(item.usd).toFixed(2)}`,
          `<p><strong>Recipient:</strong> ${esc(item.recipientLabel || 'Self')} (${esc(item.recipientPhone)})</p>
           <p><strong>Package:</strong> ${esc(item.title)} • $${Number(item.usd).toFixed(2)} USD</p>
           <p><strong>TxnID:</strong> <span style="font-family:monospace; color:#a5b4fc;">${esc(item.txnId)}</span></p>
           <p><strong>Paid / Locked At:</strong> ${new Date(item.paidAt).toLocaleString()}</p>
           <p><strong>Auto-Clear Date (30d):</strong> ${new Date(item.lockExpiresAt).toLocaleString()}</p>`
        );
      });

      document.getElementById('fxTimerDetailTrigger').addEventListener('click', () => {
        const t = usdWallet.activeTimer;
        const now = Date.now();
        const openDueSum = (usdWallet.pendingDues || []).reduce((acc, d) => acc + Number(d.usd || 0), 0);
        const lockedSum = (usdWallet.lockedDues || []).reduce((acc, d) => acc + Number(d.usd || 0), 0);
        const timerHtml = t && Number(t.expiresAt) > now
          ? `<p><strong>Status:</strong> Active (${t.mode === 'due' ? 'Due' : 'Paid'})</p>
             <p><strong>Amount:</strong> $${Number(t.usd).toFixed(2)} USD • <strong>Package:</strong> ${esc(t.title)}</p>
             <p><strong>Recipient:</strong> ${esc(t.recipientLabel)} (${esc(t.recipientPhone)})</p>
             <p><strong>Remaining:</strong> ${formatUsdDuration(Number(t.expiresAt) - now)}</p>
             <p><strong>Expires At:</strong> ${new Date(Number(t.expiresAt)).toLocaleString()}</p>`
          : `<p><strong>Status:</strong> No active countdown timer running right now.</p>`;

        openUsdDetailModal(
          'Dollar Package Timer & Due Summary',
          `${timerHtml}
           <hr style="border-color:#262f40; margin:10px 0;"/>
           <p><strong>Open Unpaid Due Total:</strong> $${openDueSum.toFixed(2)} (${(usdWallet.pendingDues || []).length} items)</p>
           <p><strong>30-Day Locked Total:</strong> $${lockedSum.toFixed(2)} (${(usdWallet.lockedDues || []).length} items)</p>`
        );
      });

      document.getElementById('fxOpenDueDetailsBtn').addEventListener('click', () => {
        const hist = usdWallet.history || [];
        const rows = hist.length === 0
          ? '<p>No dollar recharge or due history recorded yet.</p>'
          : hist.slice(0, 20).map(h => `
              <div style="padding:8px; border:1px solid #262f40; border-radius:10px; margin-bottom:7px; background:#0b0e14;">
                <div style="font-weight:700; color:#fff;">${esc(h.kind)} — $${Number(h.usd).toFixed(2)} (${esc(h.title)})</div>
                <div style="font-size:11px; color:#9ca3af;">${esc(h.recipientLabel || 'Self')} • ${esc(h.recipientPhone)}${h.txnId ? ' • TxnID: ' + esc(h.txnId) : ''}</div>
                <div style="font-size:10px; color:#6ee7b7;">${new Date(h.ts).toLocaleString()}</div>
              </div>
            `).join('');
        openUsdDetailModal('Full Dollar Recharge & Due History', rows);
      });

      document.getElementById('fxSim30dBtn').addEventListener('click', () => {
        const now = Date.now();
        if (!usdWallet.lockedDues || usdWallet.lockedDues.length === 0) {
          showToast('Submit a TxnID on a due item first to test 30-day auto-clear');
          return;
        }
        usdWallet.lockedDues.forEach(item => {
          item.lockExpiresAt = now - 1000;
        });
        purgeExpiredThirtyDayDues(now);
        renderUsdDuesAndLockedLists();
        tickUsdCountdown(now);
        showToast('Simulated 30 days elapsed: expired locked due items auto-cleared!');
      });

      document.getElementById('fxCloseDetailModalBtn').addEventListener('click', closeUsdDetailModal);
      document.getElementById('fxDoneDetailModalBtn').addEventListener('click', closeUsdDetailModal);

      setInterval(() => tickUsdCountdown(Date.now()), 1000);

      // ==================== INITIAL BOOT ====================
      updateNetworkAndTransportUI();
      renderChats();
      renderUpdates();
      renderCommunities();
      renderCalls();
      refreshDonateModalUI();
      initLivePeerConnection();
      flushOfflineOutboxWhenOnline();
      if (!state.isLoggedIn) {
        openAuthView(false);
      }
    })();
  </script>
</body>
</html>
