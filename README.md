"/* RexoGBT - Brutalist High-Contrast Dark Theme */
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Space+Grotesk:wght@600;700&display=swap');

:root {
  --bg: #050505;
  --surface: #121212;
  --surface-hover: #1a1a1a;
  --border: #262626;
  --border-hover: #3a3a3a;
  --primary: #f5d300;
  --primary-hover: #ffea00;
  --text: #ffffff;
  --text-dim: #a3a3a3;
  --text-faint: #5a5a5a;
}

html, body, #root, .App {
  background: var(--bg);
  color: var(--text);
  height: 100%;
  margin: 0;
  font-family: 'JetBrains Mono', monospace;
}

.font-display { font-family: 'Space Grotesk', sans-serif; letter-spacing: -0.04em; }
.font-mono { font-family: 'JetBrains Mono', monospace; }

::-webkit-scrollbar { width: 8px; height: 8px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--border); }
::-webkit-scrollbar-thumb:hover { background: var(--primary); }
::selection { background: var(--primary); color: #000; }

.rexo-shell {
  display: grid;
  grid-template-columns: 280px 1fr;
  height: 100vh;
  background: var(--bg);
}

@media (max-width: 768px) {
  .rexo-shell { grid-template-columns: 1fr; }
  .rexo-sidebar { display: none !important; }
}

.rexo-sidebar {
  border-right: 1px solid var(--border);
  background: var(--bg);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.rexo-sidebar-header {
  padding: 20px 16px;
  border-bottom: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.rexo-logo-row { display: flex; align-items: baseline; gap: 10px; }

.rexo-logo {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700;
  font-size: 22px;
  letter-spacing: -0.04em;
  color: var(--text);
}

.rexo-logo .accent { color: var(--primary); }

.rexo-tag {
  font-size: 9px;
  color: var(--text-faint);
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

.rexo-status-dot {
  display: inline-block;
  width: 6px; height: 6px;
  background: var(--primary);
  margin-right: 6px;
  box-shadow: 0 0 8px var(--primary);
  animation: pulse 2s infinite;
}

@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }

.rexo-new-chat-btn {
  background: var(--primary);
  color: #000;
  border: none;
  padding: 12px 16px;
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  cursor: pointer;
  transition: background 0.15s ease;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-radius: 0;
}

.rexo-new-chat-btn:hover { background: var(--primary-hover); }

.rexo-sessions-title {
  font-size: 10px;
  letter-spacing: 0.2em;
  color: var(--text-faint);
  padding: 18px 16px 8px;
  text-transform: uppercase;
  border-bottom: 1px solid var(--border);
}

.rexo-sessions-list { flex: 1; overflow-y: auto; padding: 8px 0; }

.rexo-session-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 16px;
  border-left: 2px solid transparent;
  cursor: pointer;
  font-size: 13px;
  color: var(--text-dim);
  transition: all 0.12s ease;
}

.rexo-session-item:hover {
  background: var(--surface);
  color: var(--text);
  border-left-color: var(--border);
}

.rexo-session-item.active {
  background: var(--surface);
  color: var(--primary);
  border-left-color: var(--primary);
}

.rexo-session-item .title {
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  padding-right: 8px;
}

.rexo-session-delete {
  opacity: 0;
  background: none;
  border: none;
  color: var(--text-faint);
  cursor: pointer;
  padding: 4px;
  transition: opacity 0.15s, color 0.15s;
}

.rexo-session-item:hover .rexo-session-delete { opacity: 1; }
.rexo-session-delete:hover { color: var(--primary); }

.rexo-empty-sessions {
  padding: 20px 16px;
  color: var(--text-faint);
  font-size: 11px;
  text-align: center;
  letter-spacing: 0.1em;
}

.rexo-sidebar-footer {
  padding: 12px 16px;
  border-top: 1px solid var(--border);
  font-size: 9px;
  color: var(--text-faint);
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: flex;
  justify-content: space-between;
}

.rexo-main {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
  background:
    radial-gradient(circle at 100% 0%, rgba(245, 211, 0, 0.04), transparent 40%),
    var(--bg);
}

.rexo-topbar {
  position: absolute;
  top: 0; left: 0; right: 0;
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 10;
  pointer-events: none;
}

.rexo-topbar > * { pointer-events: auto; }

.rexo-lang-switcher { position: relative; }

.rexo-lang-trigger {
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text);
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.15em;
  padding: 8px 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  text-transform: uppercase;
  border-radius: 0;
  transition: border-color 0.15s, color 0.15s;
}

.rexo-lang-trigger:hover { border-color: var(--primary); color: var(--primary); }

.rexo-lang-menu {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  background: var(--surface);
  border: 1px solid var(--border);
  min-width: 180px;
  z-index: 50;
}

.rexo-lang-option {
  padding: 10px 14px;
  font-size: 12px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--border);
  color: var(--text-dim);
  transition: all 0.1s;
}

.rexo-lang-option:last-child { border-bottom: none; }
.rexo-lang-option:hover { background: var(--surface-hover); color: var(--primary); }
.rexo-lang-option.active { color: var(--primary); }
.rexo-lang-option .code { font-weight: 700; letter-spacing: 0.1em; }

.rexo-topbar-right {
  font-size: 10px;
  color: var(--text-faint);
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.rexo-chat-area {
  flex: 1;
  overflow-y: auto;
  padding: 80px 0 200px;
}

.rexo-chat-inner {
  max-width: 820px;
  margin: 0 auto;
  padding: 0 24px;
}

.rexo-empty {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 40px 0;
}

.rexo-empty-brand {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700;
  font-size: clamp(56px, 11vw, 120px);
  line-height: 0.9;
  letter-spacing: -0.06em;
  color: var(--text);
  margin: 0 0 16px;
}

.rexo-empty-brand .accent { color: var(--primary); }

.rexo-empty-sub {
  color: var(--text-dim);
  font-size: 14px;
  letter-spacing: 0.05em;
  margin-bottom: 48px;
  max-width: 480px;
}

.rexo-suggestions {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  width: 100%;
}

@media (max-width: 640px) {
  .rexo-suggestions { grid-template-columns: 1fr; }
}

.rexo-suggestion-card {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 20px;
  cursor: pointer;
  text-align: left;
  font-family: 'JetBrains Mono', monospace;
  color: var(--text);
  transition: all 0.2s ease;
  display: flex;
  flex-direction: column;
  gap: 8px;
  border-radius: 0;
}

.rexo-suggestion-card:hover {
  border-color: var(--primary);
  transform: translateY(-2px);
  background: var(--surface-hover);
}

.rexo-suggestion-title {
  color: var(--primary);
  font-weight: 700;
  font-size: 11px;
  letter-spacing: 0.2em;
}

.rexo-suggestion-body {
  color: var(--text-dim);
  font-size: 13px;
  line-height: 1.5;
}

.rexo-message {
  display: flex;
  flex-direction: column;
  margin-bottom: 28px;
  gap: 6px;
}

.rexo-msg-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--text-faint);
}

.rexo-msg-meta.user { color: var(--primary); }

.rexo-msg-badge {
  display: inline-block;
  width: 8px;
  height: 8px;
  background: currentColor;
}

.rexo-msg-content {
  font-size: 14px;
  line-height: 1.7;
  color: var(--text);
  white-space: pre-wrap;
  word-wrap: break-word;
}

.rexo-msg-content.user {
  background: rgba(245, 211, 0, 0.06);
  border-left: 2px solid var(--primary);
  padding: 14px 18px;
}

.rexo-msg-content.assistant { padding: 4px 0; }

.rexo-msg-content pre {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 14px;
  overflow-x: auto;
  font-size: 12px;
  margin: 12px 0;
}

.rexo-msg-content code {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 2px 6px;
  font-size: 12px;
}

.rexo-msg-content pre code { background: transparent; border: none; padding: 0; }

.rexo-cursor {
  display: inline-block;
  width: 8px;
  height: 14px;
  background: var(--primary);
  margin-left: 2px;
  vertical-align: middle;
  animation: blink 1s steps(2) infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  50.01%, 100% { opacity: 0; }
}

.rexo-msg-actions { margin-top: 8px; display: flex; gap: 8px; }

.rexo-copy-btn {
  background: transparent;
  border: 1px solid var(--border);
  color: var(--text-dim);
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  letter-spacing: 0.15em;
  padding: 4px 10px;
  cursor: pointer;
  text-transform: uppercase;
  transition: all 0.15s;
  border-radius: 0;
}

.rexo-copy-btn:hover { border-color: var(--primary); color: var(--primary); }

.rexo-thinking {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-dim);
  font-size: 12px;
  letter-spacing: 0.1em;
}

.rexo-thinking-dots { display: inline-flex; gap: 4px; }

.rexo-thinking-dots span {
  width: 6px;
  height: 6px;
  background: var(--primary);
  animation: bounce 1.2s infinite;
}

.rexo-thinking-dots span:nth-child(2) { animation-delay: 0.2s; }
.rexo-thinking-dots span:nth-child(3) { animation-delay: 0.4s; }

@keyframes bounce {
  0%, 80%, 100% { opacity: 0.3; transform: translateY(0); }
  40% { opacity: 1; transform: translateY(-4px); }
}

.rexo-input-area {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(180deg, transparent 0%, var(--bg) 30%);
  padding: 40px 24px 24px;
}

.rexo-input-wrap {
  max-width: 820px;
  margin: 0 auto;
  border: 1px solid var(--border);
  background: var(--surface);
  display: flex;
  align-items: flex-end;
  transition: border-color 0.2s;
}

.rexo-input-wrap:focus-within { border-color: var(--primary); }

.rexo-input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  color: var(--text);
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  padding: 16px 18px;
  resize: none;
  min-height: 24px;
  max-height: 200px;
  line-height: 1.5;
}

.rexo-input::placeholder { color: var(--text-faint); }

.rexo-send-btn {
  margin: 8px;
  background: var(--primary);
  color: #000;
  border: none;
  padding: 12px 18px;
  cursor: pointer;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  transition: background 0.15s;
  display: flex;
  align-items: center;
  gap: 6px;
  border-radius: 0;
}

.rexo-send-btn:hover:not(:disabled) { background: var(--primary-hover); }

.rexo-send-btn:disabled {
  background: var(--border);
  color: var(--text-faint);
  cursor: not-allowed;
}

.rexo-input-hint {
  max-width: 820px;
  margin: 8px auto 0;
  font-size: 10px;
  color: var(--text-faint);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  text-align: center;
}

[dir=\"rtl\"] .rexo-session-item { border-left: none; border-right: 2px solid transparent; }
[dir=\"rtl\"] .rexo-session-item.active { border-right-color: var(--primary); }
[dir=\"rtl\"] .rexo-msg-content.user { border-left: none; border-right: 2px solid var(--primary); }
[dir=\"rtl\"] .rexo-lang-menu { left: auto; right: 0; }
[dir=\"rtl\"] .rexo-sidebar { border-right: none; border-left: 1px solid var(--border); }
"
