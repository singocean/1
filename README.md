// ==UserScript==
// @name         全自动流程
// @namespace    https://www.duanwuqiufenmao.top
// @version      1
// @description  全自动流程（紧凑面板，少挡页面）
// @author      1
// @match        https://www.duanwuqiufenmao.top/*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=duanwuqiufenmao.top
// @grant        none
// @run-at       document-start
// ==/UserScript==
(function () {
    "use strict";

    const CHAT_USER_API_RE = /\/api\/user\/([^/?#]+)/;
    let currentChatUserId = "";
    let chatPopoverEnhanceTimer = 0;
    let chatUserIdByName = new Map();
    let chatUserExpFetchGen = 0;
    let chatPopoverWatchTimer = 0;
    let runtimeReady = false;

    // 不在 document-start 安装网络 hook，避免干扰站点签名密钥注册
    // 创建全局样式标签
    function createStyle() {
        const style = document.createElement("style");
        style.textContent = `
        .trigger-btn {
            position: fixed;
            left: 10px;
            bottom: 10px;
            z-index: 99998;
            width: auto;
            min-width: 52px;
            padding: 0 10px;
            height: 26px;
            border-radius: 13px;
            border: none;
            background: rgba(255, 86, 34, 0.88);
            color: #fff;
            font-size: 11px;
            font-family: "Microsoft Yahei", sans-serif;
            cursor: pointer;
            transition: 0.15s;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.22);
            backdrop-filter: blur(4px);
        }
        .trigger-btn:hover {
            background: rgba(255, 69, 16, 0.95);
        }
        .auto-boss-card {
            width: 210px;
            max-height: min(72vh, 420px);
            overflow-x: hidden;
            overflow-y: auto;
            background: rgba(22, 24, 35, 0.92);
            border: 1px solid rgba(255, 78, 28, 0.22);
            border-radius: 8px;
            padding: 7px 8px;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.28);
            color: #fff;
            font-family: "Microsoft Yahei", sans-serif;
            position: fixed;
            left: 10px;
            bottom: 42px;
            z-index: 99999;
            display: none;
            box-sizing: border-box;
            backdrop-filter: blur(8px);
        }
        .auto-boss-card * {
            box-sizing: border-box;
        }
        .auto-boss-card .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 5px;
            cursor: move;
            user-select: none;
            gap: 4px;
        }
        .auto-boss-card .card-title {
            font-size: 11px;
            font-weight: 600;
            color: #ff7836;
            display: flex;
            align-items: center;
            gap: 3px;
            margin: 4px 0 3px;
        }
        .auto-boss-card .card-header .card-title {
            margin: 0;
            flex: 1;
        }
        .auto-boss-card .card-title::before {
            content: "";
            width: 2px;
            height: 10px;
            background: #ff7836;
            border-radius: 1px;
        }
        .auto-boss-card .header-actions {
            display: flex;
            align-items: center;
            gap: 3px;
            flex-shrink: 0;
        }
        .auto-boss-card .fold-btn,
        .auto-boss-card .config-btn,
        .auto-boss-card .close-btn {
            width: 18px;
            height: 18px;
            border-radius: 4px;
            border: 1px solid rgba(255,255,255,0.15);
            background: transparent;
            color: #aaa;
            font-size: 10px;
            line-height: 16px;
            cursor: pointer;
            text-align: center;
            padding: 0;
        }
        .auto-boss-card .config-btn {
            font-size: 11px;
        }
        .auto-boss-card .fold-btn:hover,
        .auto-boss-card .config-btn:hover,
        .auto-boss-card .close-btn:hover {
            background: rgba(255,80,30,0.18);
            color: #ff7836;
            border-color: rgba(255,120,54,0.45);
        }
        .auto-boss-card .login-section.is-collapsed {
            display: none;
        }
        .auto-boss-card .input-item {
            margin-bottom: 4px;
        }
        .auto-boss-card .input-item-password {
            position: relative;
        }
        .auto-boss-card .input-item-password input {
            padding-right: 24px;
        }
        .auto-boss-card .pwd-toggle {
            position: absolute;
            right: 4px;
            top: 50%;
            transform: translateY(-50%);
            width: 18px;
            height: 18px;
            border: none;
            border-radius: 3px;
            background: transparent;
            color: #888;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0;
        }
        .auto-boss-card .pwd-toggle:hover {
            color: #ff7836;
        }
        .auto-boss-card .pwd-toggle svg {
            width: 12px;
            height: 12px;
        }
        .auto-boss-card .input-item input,
        .auto-boss-card .input-item select {
            width: 100%;
            height: 24px;
            background: rgba(39, 42, 56, 0.9);
            border: 1px solid #383C4E;
            border-radius: 4px;
            padding: 0 6px;
            color: #eee;
            font-size: 10px;
            outline: none;
        }
        .auto-boss-card .input-item input::placeholder {
            color: #666;
            font-size: 10px;
        }
        .auto-boss-card .login-btn-group {
            display: grid;
            grid-template-columns: 1fr auto;
            grid-template-rows: 22px 22px;
            gap: 4px;
            margin: 5px 0 6px;
        }
        .auto-boss-card .btn {
            width: 100%;
            height: 22px;
            border-radius: 4px;
            border: none;
            font-size: 10px;
            cursor: pointer;
            transition: background 0.15s;
        }
        .auto-boss-card .btn-sm {
            width: auto;
            min-width: 44px;
            height: 20px;
            font-size: 9px;
            padding: 0 5px;
            align-self: center;
            justify-self: end;
        }
        .auto-boss-card .btn-primary {
            background: #ff5622;
            color: #fff;
        }
        .auto-boss-card .btn-primary:hover {
            background: #ff4510;
        }
        .auto-boss-card .btn-outline {
            background: transparent;
            border: 1px solid #ff7836;
            color: #ff7836;
        }
        .auto-boss-card .btn-gray {
            background: #333747;
            color: #bbb;
        }
        .auto-boss-card .boss-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 4px;
            margin-bottom: 5px;
            margin-top: 2px;
        }
        .auto-boss-card .boss-grid-row2 {
            grid-template-columns: repeat(3, 1fr);
            margin-top: 0;
            margin-bottom: 5px;
        }
        .auto-boss-card .boss-grid-row3 {
            grid-template-columns: repeat(3, 1fr);
            margin-top: 0;
            margin-bottom: 5px;
        }
        .auto-boss-card .boss-grid-row4 {
            grid-template-columns: 1fr;
            margin-top: 0;
            margin-bottom: 5px;
        }
        .auto-boss-card .chest-opts {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4px;
            margin-bottom: 5px;
        }
        .auto-boss-card .chest-opts label {
            display: flex;
            align-items: center;
            gap: 3px;
            font-size: 9px;
            color: #999;
        }
        .auto-boss-card .chest-opts input {
            flex: 1;
            min-width: 0;
            height: 20px;
            background: rgba(39, 42, 56, 0.9);
            border: 1px solid #383C4E;
            border-radius: 4px;
            padding: 0 4px;
            color: #eee;
            font-size: 10px;
        }
        .auto-boss-card .boss-btn {
            height: 24px;
            padding: 0 2px;
            background: rgba(39, 42, 56, 0.9);
            border: 1px solid #383C4E;
            border-radius: 4px;
            color: #eee;
            font-size: 9px;
            cursor: pointer;
            transition: 0.15s;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .auto-boss-card .boss-btn:hover {
            border-color: #ff7836;
            background: rgba(255, 86, 34, 0.12);
        }
        .auto-boss-card .boss-btn:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }
        .auto-boss-card .boss-btn.boss-toggle {
            background: rgba(55, 58, 72, 0.95);
            border: 2px solid #5c6070;
            color: #9aa3b5;
        }
        .auto-boss-card .boss-btn.boss-toggle.is-on {
            border-color: #ffc107;
            box-shadow: 0 0 0 1px rgba(255, 193, 7, 0.35);
            color: #ffe082;
            background: rgba(255, 193, 7, 0.1);
        }
        .auto-boss-card .boss-btn.boss-toggle.is-on:hover {
            border-color: #ffca28;
            background: rgba(255, 193, 7, 0.16);
        }
        .auto-boss-card .boss-btn.boss-toggle.is-off:hover {
            border-color: #7a8094;
            color: #c5cad6;
        }
        .auto-boss-card .stop-btn {
            width: 100%;
            height: 22px;
            margin-bottom: 4px;
            border-radius: 4px;
            border: 1px solid rgba(255, 68, 68, 0.45);
            background: rgba(255, 68, 68, 0.1);
            color: #ff8888;
            font-size: 10px;
            cursor: pointer;
            display: none;
        }
        .auto-boss-card .stop-btn.is-visible {
            display: block;
        }
        .auto-boss-card .run-log {
            max-height: 52px;
            overflow-y: auto;
            margin-top: 4px;
            padding: 4px 5px;
            border-radius: 4px;
            background: rgba(18, 20, 28, 0.85);
            border: 1px solid #2a2e3d;
            font-size: 9px;
            line-height: 1.35;
            color: #9aa3b5;
        }
        .auto-boss-card .run-log .log-ok { color: #7dffb3; }
        .auto-boss-card .run-log .log-warn { color: #ffd27d; }
        .auto-boss-card .run-log .log-err { color: #ff8a8a; }
        .auto-boss-card .chest-loot {
            margin-bottom: 4px;
            padding: 5px 6px;
            border-radius: 4px;
            background: rgba(18, 20, 28, 0.85);
            border: 1px solid #2a2e3d;
        }
        .auto-boss-card .chest-loot-head {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 4px;
            font-size: 9px;
            color: #ff9830;
            font-weight: 600;
        }
        .auto-boss-card .chest-loot-meta {
            color: #888;
            font-weight: 400;
            font-size: 8px;
        }
        .auto-boss-card .chest-loot-empty {
            font-size: 9px;
            color: #666;
            line-height: 1.35;
        }
        .auto-boss-card .chest-loot-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 3px;
            margin-bottom: 3px;
        }
        .auto-boss-card .chest-loot-tag {
            display: inline-block;
            padding: 1px 5px;
            border-radius: 3px;
            background: rgba(255, 152, 48, 0.14);
            border: 1px solid rgba(255, 152, 48, 0.22);
            color: #ffd9a8;
            font-size: 8px;
            line-height: 1.35;
        }
        .auto-boss-card .chest-loot-tag .r {
            color: #ffab40;
            margin-right: 2px;
            font-style: normal;
        }
        .auto-boss-card .chest-loot-tag .v {
            color: #7dffb3;
            font-weight: 600;
            margin-left: 2px;
        }
        .auto-boss-card .chest-loot-tag .v.na {
            color: #888;
            font-weight: 400;
        }
        .auto-boss-card .chest-loot-valuation {
            color: #7dffb3;
            font-size: 8px;
            font-weight: 600;
            margin-bottom: 3px;
        }
        .auto-boss-card .chest-loot-detail {
            max-height: 36px;
            overflow-y: auto;
            font-size: 8px;
            color: #8a93a8;
            line-height: 1.35;
        }
        .auto-boss-card .chest-loot-line {
            margin-bottom: 2px;
            word-break: break-all;
        }
        html.dwqfm-terr-calm .terr-map-card {
            box-shadow: none !important;
            transition: none !important;
        }
        html.dwqfm-terr-calm .terr-map-card:hover:not(.locked) {
            box-shadow: none !important;
        }
        html.dwqfm-terr-calm .terr-slot-card {
            transition: none !important;
        }
        html.dwqfm-terr-calm .terr-slot-card.attacked-today {
            box-shadow: none !important;
        }
        html.dwqfm-terr-calm .terr-map-header,
        html.dwqfm-terr-calm .terr-slot-grid {
            background: transparent !important;
        }
        html.dwqfm-terr-calm .terr-my-card {
            background: rgba(0, 0, 0, 0.03) !important;
            border-left-color: #bdbdbd !important;
        }
        html.dwqfm-terr-calm .log-win,
        html.dwqfm-terr-calm .log-lose,
        html.dwqfm-terr-calm .log-neutral {
            background: rgba(0, 0, 0, 0.04) !important;
        }
        html.dwqfm-terr-calm .terr-map-level {
            background: rgba(0, 0, 0, 0.06) !important;
            color: #666 !important;
        }
        html.dwqfm-terr-calm .terr-summary strong {
            color: #333 !important;
            font-size: 16px !important;
        }
        html.dwqfm-terr-hide-locked .terr-map-card.locked {
            display: none !important;
        }
        html.dwqfm-terr-protect-10m .terr-map-card[data-dwqfm-empty="1"] {
            display: none !important;
        }
        html.dwqfm-terr-protect-10m .terr-slot-card.dwqfm-protect-soon {
            border-color: #ff9800 !important;
            box-shadow: 0 0 0 2px rgba(255, 152, 0, 0.22) !important;
        }
        html.dwqfm-terr-protect-10m .terr-slot-card.dwqfm-can-attack,
        html.dwqfm-terr-protect-10m .terr-slot-card.dwqfm-empty-slot {
            border-color: #43a047 !important;
            box-shadow: 0 0 0 2px rgba(67, 160, 71, 0.28) !important;
        }
        html.dwqfm-terr-protect-10m .terr-slot-empty .terr-empty-text {
            color: #2e7d32 !important;
            font-weight: 700 !important;
        }
        html.dwqfm-terr-protect-10m .terr-protect-badge {
            color: #e65100 !important;
            font-weight: 700 !important;
        }
        html.dwqfm-terr-attackable-only .terr-slot-card.is-mine,
        html.dwqfm-terr-attackable-only .terr-slot-card.attacked-today,
        html.dwqfm-terr-attackable-only .terr-slot-card:has(.terr-protect-badge) {
            display: none !important;
        }
        html.dwqfm-terr-hide-logs .terr-logs {
            display: none !important;
        }
        html.dwqfm-terr-compact .terr-slot-grid {
            grid-template-columns: 1fr !important;
            gap: 6px !important;
            padding: 8px !important;
        }
        html.dwqfm-terr-compact .terr-map-list {
            gap: 6px !important;
        }
        html.dwqfm-terr-compact .terr-map-header {
            padding: 10px 12px !important;
        }
        html.dwqfm-terr-compact .terr-defense-count {
            display: none !important;
        }
        html.dwqfm-terr-compact.dwqfm-terr-hide-gang .terr-occupier-gang {
            display: none !important;
        }
        html.dwqfm-terr-compact .terr-slot-reward {
            opacity: 0.75;
        }
        html.dwqfm-terr-select-mode .terr-slot-card.dwqfm-terr-selected,
        .terr-slot-card.dwqfm-terr-selected {
            border-color: #9c27b0 !important;
            box-shadow: 0 0 0 2px rgba(156, 39, 176, 0.5) !important;
        }
        .terr-protect-badge .dwqfm-protect-live {
            display: block;
            margin-top: 2px;
            color: #00bcd4;
            font-size: 11px;
            font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
            font-weight: 700;
            letter-spacing: 0.02em;
            white-space: nowrap;
        }
        .terr-protect-badge .dwqfm-protect-live.is-ready {
            color: #43a047;
        }
        .dwqfm-terr-select-hint {
            position: fixed;
            top: 8px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 99990;
            padding: 4px 12px;
            border-radius: 999px;
            background: rgba(156, 39, 176, 0.92);
            color: #fff;
            font-size: 11px;
            font-family: "Microsoft Yahei", sans-serif;
            pointer-events: none;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.18);
        }
        .dwqfm-protect-empty {
            grid-column: 1 / -1;
            padding: 12px;
            text-align: center;
            color: #888;
            font-size: 12px;
        }
        .dwqfm-auc-dm-btn {
            background: rgba(64, 158, 255, 0.12);
            border: 1px solid rgba(64, 158, 255, 0.45);
            border-radius: 6px;
            color: #409eff;
            cursor: pointer;
            font-size: 12px;
            font-weight: 600;
            padding: 5px 12px;
            transition: background 0.15s, border-color 0.15s;
        }
        .dwqfm-auc-dm-btn:hover:not(:disabled) {
            background: rgba(64, 158, 255, 0.22);
            border-color: #409eff;
        }
        .dwqfm-auc-dm-btn:disabled {
            cursor: not-allowed;
            opacity: 0.45;
        }
        .dwqfm-auc-btn-row {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            justify-content: flex-end;
        }
        .auc-item.dwqfm-auc-hidden {
            display: none !important;
        }
        .dwqfm-auc-filter-summary {
            background: rgba(255, 152, 0, 0.1);
            border: 1px solid rgba(255, 152, 0, 0.28);
            border-radius: 8px;
            color: #ffb74d;
            font-size: 11px;
            margin-bottom: 8px;
            padding: 6px 10px;
        }
        .auto-boss-settings-modal .settings-auction-types {
            display: grid;
            gap: 4px 8px;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            margin-top: 4px;
        }
        .auto-boss-settings-overlay {
            position: fixed;
            inset: 0;
            z-index: 100001;
            background: rgba(0, 0, 0, 0.58);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 12px;
            font-family: "Microsoft Yahei", sans-serif;
        }
        .auto-boss-settings-overlay.is-open {
            display: flex;
        }
        .auto-boss-settings-modal {
            width: min(360px, calc(100vw - 24px));
            max-height: min(82vh, 540px);
            background: rgba(22, 24, 35, 0.98);
            border: 1px solid rgba(255, 120, 54, 0.35);
            border-radius: 10px;
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.45);
            color: #e8eaef;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }
        .auto-boss-settings-modal .settings-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px 12px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
            background: rgba(255, 86, 34, 0.08);
        }
        .auto-boss-settings-modal .settings-header span {
            font-size: 13px;
            font-weight: 600;
            color: #ff9830;
        }
        .auto-boss-settings-modal .settings-close {
            width: 22px;
            height: 22px;
            border: none;
            border-radius: 4px;
            background: transparent;
            color: #aaa;
            cursor: pointer;
            font-size: 16px;
            line-height: 1;
        }
        .auto-boss-settings-modal .settings-close:hover {
            color: #ff7836;
            background: rgba(255, 120, 54, 0.12);
        }
        .auto-boss-settings-modal .settings-body {
            flex: 1;
            overflow-y: auto;
            padding: 10px 12px 6px;
        }
        .auto-boss-settings-modal .settings-section {
            margin-bottom: 12px;
            padding-bottom: 10px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.06);
        }
        .auto-boss-settings-modal .settings-section:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }
        .auto-boss-settings-modal .settings-section-title {
            font-size: 11px;
            font-weight: 600;
            color: #ff9830;
            margin-bottom: 8px;
        }
        .auto-boss-settings-modal .settings-field {
            margin-bottom: 8px;
        }
        .auto-boss-settings-modal .settings-field label {
            display: block;
            font-size: 10px;
            color: #b8bfcc;
            margin-bottom: 3px;
        }
        .auto-boss-settings-modal .settings-field input[type="number"],
        .auto-boss-settings-modal .settings-field input[type="text"],
        .auto-boss-settings-modal .settings-field textarea {
            width: 100%;
            height: 26px;
            background: rgba(39, 42, 56, 0.95);
            border: 1px solid #383c4e;
            border-radius: 4px;
            padding: 0 8px;
            color: #eee;
            font-size: 11px;
            outline: none;
        }
        .auto-boss-settings-modal .settings-check {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 10px;
            color: #c5cad6;
            cursor: pointer;
            margin-bottom: 6px;
        }
        .auto-boss-settings-modal .settings-check input {
            accent-color: #ff7836;
        }
        .auto-boss-settings-modal .settings-hint {
            display: block;
            margin-top: 3px;
            font-size: 9px;
            color: #6f7788;
            line-height: 1.35;
        }
        .auto-boss-settings-modal .settings-attack-lock-panel .settings-attack-lock-field {
            margin-top: 4px;
        }
        .auto-boss-settings-modal .settings-attack-lock-panel .settings-attack-lock-field input {
            width: 100%;
            box-sizing: border-box;
            padding: 5px 8px;
            border: 1px solid rgba(255, 255, 255, 0.12);
            border-radius: 4px;
            background: rgba(0, 0, 0, 0.25);
            color: #e8ecf3;
            font-size: 11px;
        }
        .auto-boss-settings-modal .settings-footer {
            display: flex;
            justify-content: flex-end;
            gap: 8px;
            padding: 10px 12px;
            border-top: 1px solid rgba(255, 255, 255, 0.08);
        }
        .auto-boss-settings-modal .settings-footer .btn {
            min-width: 64px;
            height: 28px;
            border-radius: 4px;
            border: none;
            font-size: 11px;
            cursor: pointer;
        }
        .chat-user-tip-button {
            background: rgb(255, 215, 0);
            border: 0;
            border-radius: 7px;
            color: #1f2329;
            cursor: pointer;
            font: inherit;
            font-size: 15px;
            font-weight: 700;
            height: 44px;
            padding: 0 16px;
        }
        .chat-user-tip-button:hover,
        .chat-user-tip-button:active {
            background: #ffd700;
            box-shadow: 0 0 12px rgba(255, 215, 0, 0.75);
        }
        .dwqfm-chat-user-exp {
            font: inherit;
            color: inherit;
            font-weight: inherit;
            font-variant-numeric: tabular-nums;
        }
        .dwqfm-room-host-tag {
            display: inline-block;
            margin-left: 6px;
            padding: 1px 6px;
            border-radius: 999px;
            background: rgba(124, 92, 255, 0.16);
            border: 1px solid rgba(157, 107, 255, 0.28);
            color: #d8c4ff;
            font-size: 10px;
            line-height: 1.35;
            vertical-align: middle;
            white-space: nowrap;
        }
        .tip-modal-mask {
            position: fixed;
            inset: 0;
            z-index: 1000000;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(0, 0, 0, 0.45);
        }
        .tip-modal {
            width: 320px;
            padding: 18px;
            border-radius: 12px;
            background: #fff;
            color: #1f2329;
            box-shadow: 0 18px 48px rgba(0, 0, 0, 0.25);
            font: 14px/1.5 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        }
        .tip-modal h3 { margin: 0 0 14px; font-size: 18px; }
        .tip-modal-balance {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            margin-bottom: 12px;
            padding: 8px 10px;
            border-radius: 8px;
            background: #fff9db;
            color: #5c4a00;
            font-size: 13px;
        }
        .tip-modal-balance strong {
            font-size: 16px;
            color: #1f2329;
            font-variant-numeric: tabular-nums;
        }
        .tip-modal-balance.is-loading strong { opacity: 0.45; }
        .tip-modal label { display: block; margin-bottom: 6px; font-weight: 700; }
        .tip-modal input {
            box-sizing: border-box;
            width: 100%;
            height: 40px;
            padding: 0 10px;
            border: 1px solid #dcdfe6;
            border-radius: 8px;
            font: inherit;
            outline: none;
        }
        .tip-modal-error {
            min-height: 20px;
            margin-top: 8px;
            color: #d93025;
            font-size: 13px;
        }
        .tip-modal-actions {
            display: flex;
            justify-content: flex-end;
            gap: 8px;
            margin-top: 14px;
        }
        .tip-modal-actions button {
            height: 36px;
            padding: 0 14px;
            border: 0;
            border-radius: 8px;
            cursor: pointer;
            font: inherit;
            font-weight: 700;
        }
        .tip-modal-cancel { background: #f0f1f3; color: #1f2329; }
        .tip-modal-confirm { background: #ffd700; color: #1f2329; }
        .tip-modal-confirm:disabled,
        .tip-modal-cancel:disabled { cursor: not-allowed; opacity: 0.6; }
    `;
        (document.head || document.documentElement).appendChild(style);
    }
    createStyle();

    function appendToBody(node) {
        const root = document.body || document.documentElement;
        root.appendChild(node);
        return node;
    }

    /**
     * 通用 DOM 元素创建
     * @param {string} tag - 标签名，如 'div'、'button'
     * @param {Object} [options] - 配置项
     * @param {string} [options.className] - CSS 类名
     * @param {string} [options.text] - 文本内容
     * @param {Object} [options.attrs] - 元素属性，如 { type, placeholder }
     * @param {HTMLElement[]} [options.children] - 子元素列表
     * @param {Function} [options.onClick] - 点击事件
     * @returns {HTMLElement}
     */
    function createEl(
        tag,
        { className, text, attrs, children = [], onClick } = {},
    ) {
        const el = document.createElement(tag);
        if (className) el.className = className;
        if (text != null) el.textContent = text;
        if (attrs) Object.assign(el, attrs);
        if (onClick) el.onclick = onClick;
        el.append(...children);
        return el;
    }

    /**
     * 创建面板内通用按钮
     * @param {string} text - 按钮文字
     * @param {string} cls - 按钮样式类，如 btn-primary
     * @returns {HTMLButtonElement}
     */
    function createBtn(text, cls) {
        return createEl("button", { className: `btn ${cls}`, text });
    }

    /**
     * 创建输入框行
     * @param {string} placeholder - 占位提示文字
     * @param {string} [type='text'] - 输入框类型
     * @param {string} [name=''] - 表单 name / id
     * @returns {HTMLDivElement}
     */
    function createInput(placeholder, type = "text", name = "") {
        const attrs = { type, placeholder };
        if (name) {
            attrs.name = name;
            attrs.id = name;
        }
        return createEl("div", {
            className: "input-item",
            children: [createEl("input", { attrs })],
        });
    }

    /**
     * 创建带显示/隐藏切换的密码输入框
     * @param {string} placeholder - 占位提示文字
     * @param {string} [name=''] - 表单 name / id
     * @returns {HTMLDivElement}
     */
    function createPasswordInput(placeholder, name = "") {
        const attrs = { type: "password", placeholder, autocomplete: "current-password" };
        if (name) {
            attrs.name = name;
            attrs.id = name;
        }
        const input = createEl("input", { attrs });
        const toggleBtn = createEl("button", {
            className: "pwd-toggle",
            attrs: { type: "button", title: "显示密码" },
        });
        const eyeOpen =
            '<svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M12 4.5C7 4.5 2.73 7.61 1 12c1.73 4.39 6 7.5 11 7.5s9.27-3.11 11-7.5c-1.73-4.39-6-7.5-11-7.5zm0 12.5a5 5 0 1 1 0-10 5 5 0 0 1 0 10zm0-8a3 3 0 1 0 0 6 3 3 0 0 0 0-6z"/></svg>';
        const eyeClosed =
            '<svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M12 6.5c2.5 0 4.65 1.05 6.22 2.72l-1.42 1.42A6.9 6.9 0 0 0 12 8.5c-2.2 0-4.16 1.02-5.45 2.62L5.13 9.7C6.87 7.58 9.27 6.5 12 6.5zM2.39 3.73 3.8 5.14l14.36 14.36-1.41 1.41L2.39 3.73zM9.88 11.22l1.56 1.56a2 2 0 0 0 2.74 2.74l1.56 1.56A4 4 0 0 1 9.88 11.22zm-2.6-2.6 1.53 1.53A6.9 6.9 0 0 0 5.5 12c1.22 3.1 4.12 5.5 7.5 5.5 1.12 0 2.18-.24 3.14-.67l1.52 1.52A11.8 11.8 0 0 1 12 18.5C7 18.5 2.73 15.39 1 11c.64-1.62 1.7-3.04 3.05-4.13L7.28 8.62zM12 10a2 2 0 0 1 2 2c0 .36-.1.7-.26 1l2.09 2.09A4 4 0 0 0 12 8a4 4 0 0 0-4 4c0 .77.22 1.49.6 2.1l1.52-1.52A2 2 0 0 1 12 10z"/></svg>';
        toggleBtn.innerHTML = eyeOpen;

        toggleBtn.onclick = () => {
            const visible = input.type === "text";
            input.type = visible ? "password" : "text";
            toggleBtn.innerHTML = visible ? eyeOpen : eyeClosed;
            toggleBtn.title = visible ? "显示密码" : "隐藏密码";
        };

        return createEl("div", {
            className: "input-item input-item-password",
            children: [input, toggleBtn],
        });
    }

    /**
     * 创建账号下拉选择框
     * @returns {{ wrap: HTMLDivElement, select: HTMLSelectElement }}
     */
    function createAccountSelect() {
        const sel = createEl("select", {
            attrs: { id: "auto-boss-account-select", name: "accountSelect" },
        });
        return { wrap: createEl("div", { className: "input-item", children: [sel] }), select: sel };
    }

    const STORAGE_KEY = "auto-boss-accounts";

    /**
     * 从本地缓存读取已保存的账号数据
     * @returns {Record<string, string>}
     */
    function getSavedAccounts() {
        try {
            return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
        } catch {
            return {};
        }
    }

    /**
     * 写入账号数据到本地缓存
     * @param {Record<string, string>} accounts
     */
    function setSavedAccounts(accounts) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(accounts));
    }

    /**
     * 渲染账号下拉选项
     * @param {HTMLSelectElement} select
     * @param {Record<string, string>} accounts
     */
    function renderAccountOptions(select, accounts) {
        if (!select) return;
        select.innerHTML = "";
        const accountList = Object.keys(accounts);
        if (!accountList.length) {
            select.appendChild(
                createEl("option", {
                    text: "暂无已保存账号",
                    attrs: { value: "", disabled: true, selected: true },
                }),
            );
            return;
        }
        accountList.forEach((account) => {
            select.appendChild(
                createEl("option", { text: account, attrs: { value: account } }),
            );
        });
    }

    /**
     * 初始化账号：从本地缓存加载并渲染下拉框
     * @param {HTMLSelectElement} select
     * @returns {Record<string, string>}
     */
    function initAccounts(select) {
        const accounts = getSavedAccounts();
        renderAccountOptions(select, accounts);
        return accounts;
    }

    /**
     * 保存账号到本地缓存并更新下拉框
     * @param {HTMLSelectElement} select
     * @param {HTMLInputElement} accountInput
     * @param {HTMLInputElement} passwordInput
     */
    function saveAccount(select, accountInput, passwordInput) {
        const account = accountInput?.value?.trim?.() || "";
        const password = passwordInput?.value || "";
        if (!account) {
            alert("请输入游戏账号");
            return;
        }

        const accounts = getSavedAccounts();
        accounts[account] = password;
        setSavedAccounts(accounts);
        renderAccountOptions(select, accounts);
        if (select) select.value = account;
    }

    /**
     * 删除当前选中的账号
     * @param {HTMLSelectElement} select
     * @param {HTMLInputElement} accountInput
     * @param {HTMLInputElement} passwordInput
     */
    function deleteSelectedAccount(select, accountInput, passwordInput) {
        const account = select?.value;
        if (!account) {
            alert("请先选择要删除的账号");
            return;
        }
        if (!confirm(`确定要删除账号「${account}」吗？`)) return;

        const accounts = getSavedAccounts();
        delete accounts[account];
        setSavedAccounts(accounts);
        renderAccountOptions(select, accounts);

        if (accountInput?.value === account) {
            if (accountInput) accountInput.value = "";
            if (passwordInput) passwordInput.value = "";
        }
    }

    /**
     * 清除本地缓存的账号数据
     * @param {HTMLSelectElement} select
     * @param {HTMLInputElement} accountInput
     * @param {HTMLInputElement} passwordInput
     */
    function clearAccounts(select, accountInput, passwordInput) {
        if (!confirm("确定要清除所有已保存的账号吗？此操作不可恢复。")) return;

        localStorage.removeItem(STORAGE_KEY);
        renderAccountOptions(select, {});
        if (accountInput) accountInput.value = "";
        if (passwordInput) passwordInput.value = "";
    }

    /**
     * 填充当前选中的账号和密码
     * @param {HTMLSelectElement} select
     * @param {HTMLInputElement} accountInput
     * @param {HTMLInputElement} passwordInput
     */
    function fillSelectedAccount(select, accountInput, passwordInput) {
        const account = select?.value;
        if (!account) return;
        if (accountInput) accountInput.value = account;
        if (passwordInput) passwordInput.value = getSavedAccounts()?.[account] || "";
    }

    /**
     * 使固定定位元素可拖动
     * @param {HTMLElement} el - 要移动的元素
     * @param {HTMLElement} [handle=el] - 拖动手柄区域
     * @param {Object} [options={}]
     * @param {string} [options.ignore=''] - 命中该选择器时不启动拖动
     */
    function makeDraggable(el, handle = el, { ignore = "" } = {}) {
        let suppressNextClick = false;

        handle.addEventListener("mousedown", (e) => {
            if (e.button !== 0) return;
            if (ignore && e.target?.closest?.(ignore)) return;

            const rect = el.getBoundingClientRect();
            const offsetX = e.clientX - rect.left;
            const offsetY = e.clientY - rect.top;
            const startX = e.clientX;
            const startY = e.clientY;

            const onMove = (ev) => {
                if (Math.abs(ev.clientX - startX) < 4 && Math.abs(ev.clientY - startY) < 4) {
                    return;
                }
                suppressNextClick = true;
                let left = ev.clientX - offsetX;
                let top = ev.clientY - offsetY;
                left = Math.max(0, Math.min(left, window.innerWidth - el.offsetWidth));
                top = Math.max(0, Math.min(top, window.innerHeight - el.offsetHeight));
                el.style.left = `${left}px`;
                el.style.top = `${top}px`;
            };

            const onUp = () => {
                document.removeEventListener("mousemove", onMove);
                document.removeEventListener("mouseup", onUp);
            };

            document.addEventListener("mousemove", onMove);
            document.addEventListener("mouseup", onUp);
        });

        handle.addEventListener(
            "click",
            (e) => {
                if (!suppressNextClick) return;
                suppressNextClick = false;
                e.preventDefault();
                e.stopPropagation();
            },
            true,
        );
    }

    const POSITION_KEY = "auto-boss-panel-pos";
    const LOGIN_COLLAPSED_KEY = "auto-boss-login-collapsed";
    const SETTINGS_KEY = "auto-boss-settings";
    const CHEST_OPT_KEY = "auto-boss-chest-options";

    const DEFAULT_SETTINGS = {
        chest: { openCount: 0, delayMs: 3200, valueByAuction: true, valueDelayMs: 280 },
        realm: { targetStamina: 50, challengeDelayMs: 1000 },
        boss: { challengeDelayMs: 1000 },
        abyss: { loopMs: 2000 },
        dungeon: {
            loopMs: 2000,
            autoStamina: true,
            maxSupplyAttempts: 40,
            useSleepMs: 1200,
            autoSwitchDungeon: true,
            storageStaminaTarget: 100,
            maxStaminaOverflow: 10,
            ledgerReconcileMs: 60000,
            ledgerDriftThreshold: 5,
        },
        territory: {
            protectMaxMinutes: 10,
            autoStamina: true,
            showOccupierGang: true,
            compactSingleColumn: true,
            autoRefreshOnProtectToast: true,
            protectDataRefreshSeconds: 60,
            autoAttack: false,
            attackTargets: "",
            attackCheckMs: 200,
            attackRetryMs: 1500,
            autoExpandMaps: true,
            timeAdvanceSeconds: 3,
            timeAdvancePageClock: false,
            autoConfirmReplaceTerritory: true,
        },
        beads: {
            useDelayMs: 600,
            mergeDelayMs: 650,
            unloadDelayMs: 650,
            unloadTypes: { 剑君: true, 菜菜: true, 月璇: true, 帅帅: true, 血灵: true, 教主: true },
            unloadLevels: { 1: true, 2: true, 3: true, 4: true, 5: true },
        },
        casino: { loopMs: 1200, clickCooldownMs: 1000, lossLimit: 1000, blacklistEnabled: true, blacklistUserIds: "" },
        tower: {
            loopMs: 2500,
            autoExpPotion: true,
            clickDelayMs: 500,
            battleWaitMs: 2000,
            expUseDelayMs: 1000,
        },
        auction: {
            dmButton: true,
            filterEnabled: true,
            hiddenTypes: {
                equipment: true,
                outfit: false,
                zodiac_core: false,
                consumable: false,
                bead: false,
                skill_book: false,
                weapon_book: false,
                chest: false,
                weapon: false,
                material: false,
                other: false,
            },
        },
        enhance: {
            quickTip: true,
            chatUserExp: true,
            lobbyHost: true,
        },
    };

    function loadAppSettings() {
        let saved = {};
        try {
            saved = JSON.parse(localStorage.getItem(SETTINGS_KEY) || "{}");
        } catch {
            saved = {};
        }
        let legacyChest = {};
        try {
            legacyChest = JSON.parse(localStorage.getItem(CHEST_OPT_KEY) || "{}");
        } catch {
            legacyChest = {};
        }
        return {
            chest: { ...DEFAULT_SETTINGS.chest, ...saved.chest, ...legacyChest },
            realm: { ...DEFAULT_SETTINGS.realm, ...saved.realm },
            boss: { ...DEFAULT_SETTINGS.boss, ...saved.boss },
            abyss: { ...DEFAULT_SETTINGS.abyss, ...saved.abyss },
            dungeon: { ...DEFAULT_SETTINGS.dungeon, ...saved.dungeon },
            territory: { ...DEFAULT_SETTINGS.territory, ...saved.territory },
            beads: {
                ...DEFAULT_SETTINGS.beads,
                ...saved.beads,
                unloadTypes: {
                    ...DEFAULT_SETTINGS.beads.unloadTypes,
                    ...saved.beads?.unloadTypes,
                },
                unloadLevels: {
                    ...DEFAULT_SETTINGS.beads.unloadLevels,
                    ...saved.beads?.unloadLevels,
                },
            },
            casino: {
                loopMs: saved.casino?.loopMs ?? DEFAULT_SETTINGS.casino.loopMs,
                clickCooldownMs:
                    saved.casino?.clickCooldownMs ?? DEFAULT_SETTINGS.casino.clickCooldownMs,
                lossLimit:
                    saved.casino?.lossLimit ?? DEFAULT_SETTINGS.casino.lossLimit,
                blacklistEnabled:
                    saved.casino?.blacklistEnabled ?? DEFAULT_SETTINGS.casino.blacklistEnabled,
                blacklistUserIds:
                    saved.casino?.blacklistUserIds ?? DEFAULT_SETTINGS.casino.blacklistUserIds,
            },
            tower: { ...DEFAULT_SETTINGS.tower, ...saved.tower },
            auction: {
                ...DEFAULT_SETTINGS.auction,
                ...saved.auction,
                hiddenTypes: {
                    ...DEFAULT_SETTINGS.auction.hiddenTypes,
                    ...saved.auction?.hiddenTypes,
                },
            },
            enhance: {
                quickTip: saved.enhance?.quickTip ?? DEFAULT_SETTINGS.enhance.quickTip,
                chatUserExp: saved.enhance?.chatUserExp ?? DEFAULT_SETTINGS.enhance.chatUserExp,
                lobbyHost: saved.enhance?.lobbyHost ?? DEFAULT_SETTINGS.enhance.lobbyHost,
            },
        };
    }

    function saveAppSettings(settings) {
        localStorage.setItem(SETTINGS_KEY, JSON.stringify(settings));
        localStorage.setItem(CHEST_OPT_KEY, JSON.stringify(settings.chest));
    }

    let appSettings = loadAppSettings();
    runtimeReady = true;
    const settingsForm = {};

    const TERRITORY_ATTACK_UNLOCK_KEY = "dwqfm_terr_attack_unlock";
    const TERRITORY_ATTACK_HASH_KEY = "dwqfm_terr_attack_pass_hash";
    const TERRITORY_AUTO_ATTACK_DEFAULT_HASH =
        "db4ec5513be49c6b5e0dc0f1ca4f9dd3acc75bedd7ca3c4a9050097b1f68ecb5";

    async function territorySha256Hex(text) {
        const buf = new TextEncoder().encode(String(text));
        const hash = await crypto.subtle.digest("SHA-256", buf);
        return Array.from(new Uint8Array(hash))
            .map((b) => b.toString(16).padStart(2, "0"))
            .join("");
    }

    function territoryGetAttackPasswordHash() {
        return localStorage.getItem(TERRITORY_ATTACK_HASH_KEY) || TERRITORY_AUTO_ATTACK_DEFAULT_HASH;
    }

    function territoryIsAutoAttackUnlocked() {
        try {
            return sessionStorage.getItem(TERRITORY_ATTACK_UNLOCK_KEY) === "1";
        } catch {
            return false;
        }
    }

    function territorySetAutoAttackUnlocked(unlocked) {
        try {
            if (unlocked) sessionStorage.setItem(TERRITORY_ATTACK_UNLOCK_KEY, "1");
            else sessionStorage.removeItem(TERRITORY_ATTACK_UNLOCK_KEY);
        } catch {
            /* ignore */
        }
    }

    async function territoryVerifyAttackPassword(password) {
        const hash = await territorySha256Hex(password);
        return hash === territoryGetAttackPasswordHash();
    }

    function territoryAutoAttackEnabled() {
        return territoryIsAutoAttackUnlocked() && !!appSettings.territory.autoAttack;
    }

    function territorySelectionEnabled() {
        return territoryIsAutoAttackUnlocked();
    }

    function settingsNum(value, min = 0, step = 1) {
        return createEl("input", {
            attrs: { type: "number", min: String(min), step: String(step), value: String(value) },
        });
    }

    function settingsTextarea(value, rows = 3) {
        const el = createEl("textarea", {
            attrs: { rows: String(rows), placeholder: "每行一个或逗号分隔" },
        });
        el.value = String(value ?? "");
        return el;
    }

    function settingsSection(title, fields) {
        return createEl("div", {
            className: "settings-section",
            children: [
                createEl("div", { className: "settings-section-title", text: title }),
                ...fields,
            ],
        });
    }

    function settingsField(label, input, hint) {
        return createEl("div", {
            className: "settings-field",
            children: [
                createEl("label", { text: label }),
                input,
                hint ? createEl("span", { className: "settings-hint", text: hint }) : null,
            ].filter(Boolean),
        });
    }

    function settingsCheck(label, checked, key) {
        const input = createEl("input", { attrs: { type: "checkbox" } });
        input.checked = !!checked;
        settingsForm[key] = input;
        return createEl("label", {
            className: "settings-check",
            children: [input, document.createTextNode(label)],
        });
    }

    function bindSettingsInput(key, input) {
        settingsForm[key] = input;
        return input;
    }

    function populateSettingsForm() {
        const s = appSettings;
        Object.entries(settingsForm).forEach(([key, el]) => {
            if (!el) return;
            const parts = key.split(".");
            let val = s;
            for (const p of parts) val = val?.[p];
            if (el.type === "checkbox") el.checked = !!val;
            else el.value = String(val ?? "");
        });
    }

    function readSettingsForm() {
        const next = JSON.parse(JSON.stringify(DEFAULT_SETTINGS));
        Object.entries(settingsForm).forEach(([key, el]) => {
            if (!el) return;
            const parts = key.split(".");
            let target = next;
            for (let i = 0; i < parts.length - 1; i++) {
                target = target[parts[i]];
            }
            const last = parts[parts.length - 1];
            if (el.type === "checkbox") target[last] = el.checked;
            else if (el.type === "number") target[last] = Number(el.value);
            else target[last] = el.value;
        });
        next.chest.delayMs = Math.max(1500, Number(next.chest.delayMs) || 3200);
        next.chest.openCount = Math.max(0, Number(next.chest.openCount) || 0);
        next.chest.valueDelayMs = Math.max(100, Number(next.chest.valueDelayMs) || 280);
        next.dungeon.loopMs = Math.max(500, Number(next.dungeon.loopMs) || 2000);
        next.abyss.loopMs = Math.max(500, Number(next.abyss.loopMs) || 2000);
        next.casino.loopMs = Math.max(500, Number(next.casino.loopMs) || 1200);
        next.casino.lossLimit = Math.max(0, Number(next.casino.lossLimit) || 0);
        next.dungeon.maxSupplyAttempts = Math.max(1, Number(next.dungeon.maxSupplyAttempts) || 40);
        next.dungeon.storageStaminaTarget = Math.max(1, Number(next.dungeon.storageStaminaTarget) || 100);
        next.dungeon.maxStaminaOverflow = Math.max(0, Number(next.dungeon.maxStaminaOverflow) || 10);
        next.dungeon.ledgerReconcileMs = Math.max(5000, Number(next.dungeon.ledgerReconcileMs) || 60000);
        next.dungeon.ledgerDriftThreshold = Math.max(1, Number(next.dungeon.ledgerDriftThreshold) || 5);
        next.territory.protectMaxMinutes = Math.max(1, Number(next.territory.protectMaxMinutes) || 10);
        next.territory.protectDataRefreshSeconds = Math.max(
            15,
            Number(next.territory.protectDataRefreshSeconds) || 60,
        );
        next.territory.attackCheckMs = Math.max(100, Number(next.territory.attackCheckMs) || 200);
        next.territory.attackRetryMs = Math.max(1500, Number(next.territory.attackRetryMs) || 1500);
        next.territory.timeAdvanceSeconds = Math.max(
            0,
            Math.min(60, Number(next.territory.timeAdvanceSeconds) || 0),
        );
        next.tower.loopMs = Math.max(800, Number(next.tower.loopMs) || 2500);
        next.tower.clickDelayMs = Math.max(200, Number(next.tower.clickDelayMs) || 500);
        next.tower.battleWaitMs = Math.max(800, Number(next.tower.battleWaitMs) || 2000);
        next.tower.expUseDelayMs = Math.max(400, Number(next.tower.expUseDelayMs) || 1000);
        next.beads.useDelayMs = Math.max(200, Number(next.beads.useDelayMs) || 600);
        next.beads.mergeDelayMs = Math.max(200, Number(next.beads.mergeDelayMs) || 650);
        next.beads.unloadDelayMs = Math.max(200, Number(next.beads.unloadDelayMs) || 650);
        if (!territoryIsAutoAttackUnlocked()) {
            next.territory.autoAttack = false;
        }
        return next;
    }

    function applySettingsToRuntime() {
        if (casinoHosting) {
            setCasinoUi(true);
            renderCasinoFloatToggle();
            if (casinoIntervalId) {
                clearInterval(casinoIntervalId);
                casinoIntervalId = null;
                startCasinoHosting();
            }
        }
        if (dungeonHosting) {
            stopDungeonLoop();
            startDungeonHosting();
        }
        if (abyssHosting) {
            stopAbyssLoop();
            startAbyssHosting();
        }
        if (territoryFocusActive) {
            territoryApplyBodyClasses(true);
            territoryApplyTimeAdvance();
            territoryStartProtectLiveTimer();
            territoryStartMapsFetchTimer();
            territoryStartAutoAttackWatcher();
            refreshTerritoryBtnLabel();
        }
        if (towerHosting) {
            stopTowerLoop();
            startTowerHosting();
        }
        syncAuctionFeature();
        syncSiteEnhancements();
    }
    const settingsModal = createEl("div", { className: "auto-boss-settings-modal" });
    const settingsOverlay = createEl("div", { className: "auto-boss-settings-overlay" });
    const settingsBody = createEl("div", { className: "settings-body" });

    settingsBody.appendChild(
        settingsSection("宝箱", [
            settingsField(
                "开箱次数",
                bindSettingsInput("chest.openCount", settingsNum(appSettings.chest.openCount, 0, 1)),
                "0 表示开到经验不足为止",
            ),
            settingsField(
                "开箱间隔（毫秒）",
                bindSettingsInput("chest.delayMs", settingsNum(appSettings.chest.delayMs, 1500, 100)),
            ),
            settingsCheck(
                "连开结束后按拍卖行最低价估值",
                appSettings.chest.valueByAuction,
                "chest.valueByAuction",
            ),
            settingsField(
                "查价间隔（毫秒）",
                bindSettingsInput("chest.valueDelayMs", settingsNum(appSettings.chest.valueDelayMs, 100, 50)),
                "逐个产物查询拍卖最低价，避免请求过快",
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("境界修炼", [
            settingsField(
                "补体力目标",
                bindSettingsInput("realm.targetStamina", settingsNum(appSettings.realm.targetStamina, 1, 1)),
            ),
            settingsField(
                "挑战间隔（毫秒）",
                bindSettingsInput("realm.challengeDelayMs", settingsNum(appSettings.realm.challengeDelayMs, 500, 100)),
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("帮派 BOSS", [
            settingsField(
                "挑战间隔（毫秒）",
                bindSettingsInput("boss.challengeDelayMs", settingsNum(appSettings.boss.challengeDelayMs, 500, 100)),
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("深渊托管", [
            settingsField(
                "循环间隔（毫秒）",
                bindSettingsInput("abyss.loopMs", settingsNum(appSettings.abyss.loopMs, 500, 100)),
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("秘境托管", [
            settingsCheck(
                "战前自动补体力（背包→商店，按所需智能选道具）",
                appSettings.dungeon.autoStamina,
                "dungeon.autoStamina",
            ),
            settingsField(
                "循环间隔（毫秒）",
                bindSettingsInput("dungeon.loopMs", settingsNum(appSettings.dungeon.loopMs, 500, 100)),
            ),
            settingsField(
                "单次最多补体次数",
                bindSettingsInput(
                    "dungeon.maxSupplyAttempts",
                    settingsNum(appSettings.dungeon.maxSupplyAttempts, 1, 1),
                ),
            ),
            settingsField(
                "每次使用道具后等待（毫秒）",
                bindSettingsInput("dungeon.useSleepMs", settingsNum(appSettings.dungeon.useSleepMs, 500, 100)),
            ),
            settingsCheck(
                "次数耗尽后补体力并切换最高难度副本",
                appSettings.dungeon.autoSwitchDungeon,
                "dungeon.autoSwitchDungeon",
            ),
            settingsField(
                "次数耗尽储备体力目标",
                bindSettingsInput(
                    "dungeon.storageStaminaTarget",
                    settingsNum(appSettings.dungeon.storageStaminaTarget, 1, 1),
                ),
                "切换副本前尽量补到此体力，控制溢出",
            ),
            settingsField(
                "储备补体允许溢出",
                bindSettingsInput(
                    "dungeon.maxStaminaOverflow",
                    settingsNum(appSettings.dungeon.maxStaminaOverflow, 0, 1),
                ),
                "例如目标 100 时最多补到 110；仅房主可切换副本",
            ),
            settingsField(
                "体力账本校准间隔（毫秒）",
                bindSettingsInput(
                    "dungeon.ledgerReconcileMs",
                    settingsNum(appSettings.dungeon.ledgerReconcileMs, 5000, 1000),
                ),
                "与 API 体力差超过阈值或超时后自动校准",
            ),
            settingsField(
                "体力账本允许偏差",
                bindSettingsInput(
                    "dungeon.ledgerDriftThreshold",
                    settingsNum(appSettings.dungeon.ledgerDriftThreshold, 1, 1),
                ),
                "本地账本与 API 差值超过此值时拉回 API",
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("抢地盘", [
            settingsCheck("自动补体力", appSettings.territory.autoStamina, "territory.autoStamina"),
            settingsCheck("显示占领帮派", appSettings.territory.showOccupierGang, "territory.showOccupierGang"),
            settingsCheck("单列显示地盘", appSettings.territory.compactSingleColumn, "territory.compactSingleColumn"),
            settingsCheck(
                "保护期提示时自动刷新",
                appSettings.territory.autoRefreshOnProtectToast,
                "territory.autoRefreshOnProtectToast",
            ),
            settingsField(
                "重新筛选间隔（秒）",
                bindSettingsInput(
                    "territory.protectDataRefreshSeconds",
                    settingsNum(appSettings.territory.protectDataRefreshSeconds, 15, 5),
                ),
                "定期重新加载地盘列表，更新保护剩余时间",
            ),
            settingsField(
                "保护时间筛选（分钟）",
                bindSettingsInput(
                    "territory.protectMaxMinutes",
                    settingsNum(appSettings.territory.protectMaxMinutes, 1, 1),
                ),
                "只显示保护剩余 ≤ 此分钟数的可打地盘",
            ),
            ...(() => {
                const territoryAttackLockPanel = createEl("div", {
                    className: "settings-attack-lock-panel",
                });
                const territoryAttackSettingsPanel = createEl("div", {
                    className: "settings-attack-unlocked-panel",
                });
                territoryAttackSettingsPanel.append(
                    settingsCheck(
                        "自动攻打选定地盘",
                        appSettings.territory.autoAttack,
                        "territory.autoAttack",
                    ),
                    settingsCheck(
                        "更换地盘自动点继续",
                        appSettings.territory.autoConfirmReplaceTerritory !== false,
                        "territory.autoConfirmReplaceTerritory",
                    ),
                    settingsField(
                        "攻打地盘名称",
                        bindSettingsInput(
                            "territory.attackTargets",
                            settingsTextarea(appSettings.territory.attackTargets, 4),
                        ),
                        "Shift+点击地盘选中（紫框）；未选中时可在此填写名称作备用",
                    ),
                    settingsCheck(
                        "自动展开地图区域",
                        appSettings.territory.autoExpandMaps,
                        "territory.autoExpandMaps",
                    ),
                    settingsField(
                        "攻打检测间隔（毫秒）",
                        bindSettingsInput(
                            "territory.attackCheckMs",
                            settingsNum(appSettings.territory.attackCheckMs, 100, 50),
                        ),
                        "扫描页面、检测「攻打」按钮出现的频率",
                    ),
                    settingsField(
                        "攻打重试间隔（毫秒）",
                        bindSettingsInput(
                            "territory.attackRetryMs",
                            settingsNum(appSettings.territory.attackRetryMs, 200, 100),
                        ),
                        "同一地盘点击「攻打」后，再次点击前的最短等待（如服务端拒绝保护期中）",
                    ),
                    settingsField(
                        "时间提前量（秒）",
                        bindSettingsInput(
                            "territory.timeAdvanceSeconds",
                            settingsNum(appSettings.territory.timeAdvanceSeconds, 0, 1),
                        ),
                        "提前 N 秒判定可打；配合下方选项可让页面「攻打」按钮也提前出现",
                    ),
                    settingsCheck(
                        "加速页面倒计时（攻打按钮提前出现）",
                        appSettings.territory.timeAdvancePageClock,
                        "territory.timeAdvancePageClock",
                    ),
                );

                function refreshTerritoryAttackLockPanel() {
                    const unlocked = territoryIsAutoAttackUnlocked();
                    territoryAttackSettingsPanel.hidden = !unlocked;
                    territoryAttackLockPanel.replaceChildren();
                    territoryAttackLockPanel.hidden = unlocked;

                    if (!unlocked) {
                        const pwInput = createEl("input", {
                            attrs: {
                                type: "password",
                                autocomplete: "off",
                            },
                        });
                        const tryUnlock = async () => {
                            const value = pwInput.value;
                            if (!value) return;
                            const ok = await territoryVerifyAttackPassword(value);
                            pwInput.value = "";
                            if (!ok) return;
                            territorySetAutoAttackUnlocked(true);
                            populateSettingsForm();
                            refreshTerritoryAttackLockPanel();
                            territorySyncAttackLockState();
                        };
                        pwInput.addEventListener("keydown", (e) => {
                            if (e.key === "Enter") {
                                e.preventDefault();
                                void tryUnlock();
                            }
                        });
                        territoryAttackLockPanel.appendChild(
                            createEl("div", {
                                className: "settings-field settings-attack-lock-field",
                                children: [pwInput],
                            }),
                        );
                    }
                }

                window.refreshTerritoryAttackLockPanel = refreshTerritoryAttackLockPanel;
                refreshTerritoryAttackLockPanel();
                return [territoryAttackLockPanel, territoryAttackSettingsPanel];
            })(),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("斗塔爬塔", [
            settingsCheck(
                "无经验加成时自动使用经验水",
                appSettings.tower.autoExpPotion,
                "tower.autoExpPotion",
            ),
            settingsField(
                "循环间隔（毫秒）",
                bindSettingsInput("tower.loopMs", settingsNum(appSettings.tower.loopMs, 800, 100)),
            ),
            settingsField(
                "点击楼层后等待（毫秒）",
                bindSettingsInput("tower.clickDelayMs", settingsNum(appSettings.tower.clickDelayMs, 200, 100)),
            ),
            settingsField(
                "战斗弹窗关闭前等待（毫秒）",
                bindSettingsInput("tower.battleWaitMs", settingsNum(appSettings.tower.battleWaitMs, 800, 100)),
            ),
            settingsField(
                "使用经验水后等待（毫秒）",
                bindSettingsInput("tower.expUseDelayMs", settingsNum(appSettings.tower.expUseDelayMs, 400, 100)),
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("魂珠", [
            settingsField(
                "使用间隔（毫秒）",
                bindSettingsInput("beads.useDelayMs", settingsNum(appSettings.beads.useDelayMs, 200, 50)),
            ),
            settingsField(
                "合成间隔（毫秒）",
                bindSettingsInput("beads.mergeDelayMs", settingsNum(appSettings.beads.mergeDelayMs, 200, 50)),
            ),
            settingsField(
                "卸载间隔（毫秒）",
                bindSettingsInput("beads.unloadDelayMs", settingsNum(appSettings.beads.unloadDelayMs, 200, 50)),
            ),
            createEl("div", {
                className: "settings-field",
                children: [
                    createEl("label", { text: "卸载魂珠种类" }),
                    createEl("div", {
                        className: "settings-auction-types",
                        children: ["剑君", "菜菜", "月璇", "帅帅", "血灵", "教主"].map((name) =>
                            settingsCheck(
                                name,
                                appSettings.beads.unloadTypes?.[name],
                                `beads.unloadTypes.${name}`,
                            ),
                        ),
                    }),
                    createEl("span", {
                        className: "settings-hint",
                        text: "仅卸载勾选的魂珠种类",
                    }),
                ],
            }),
            createEl("div", {
                className: "settings-field",
                children: [
                    createEl("label", { text: "卸载魂珠等级" }),
                    createEl("div", {
                        className: "settings-auction-types",
                        children: [1, 2, 3, 4, 5].map((level) =>
                            settingsCheck(
                                `${level}级`,
                                appSettings.beads.unloadLevels?.[level],
                                `beads.unloadLevels.${level}`,
                            ),
                        ),
                    }),
                    createEl("span", {
                        className: "settings-hint",
                        text: "仅卸载勾选等级的已镶嵌魂珠",
                    }),
                ],
            }),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("赌场（比大小）", [
            settingsField(
                "循环间隔（毫秒）",
                bindSettingsInput("casino.loopMs", settingsNum(appSettings.casino.loopMs, 500, 100)),
                "底注由建房输入或结算自动识别，非固定值",
            ),
            settingsField(
                "点击冷却（毫秒）",
                bindSettingsInput(
                    "casino.clickCooldownMs",
                    settingsNum(appSettings.casino.clickCooldownMs, 500, 100),
                ),
            ),
            settingsField(
                "亏损上限（经验）",
                bindSettingsInput(
                    "casino.lossLimit",
                    settingsNum(appSettings.casino.lossLimit, 0, 100),
                ),
                "本场托管累计净亏损达此值时自动退出房间并关闭托管；填 0 表示不限制",
            ),
            settingsCheck(
                "启用黑名单自动踢人",
                appSettings.casino.blacklistEnabled,
                "casino.blacklistEnabled",
            ),
            settingsField(
                "黑名单用户 ID",
                bindSettingsInput(
                    "casino.blacklistUserIds",
                    settingsTextarea(appSettings.casino.blacklistUserIds, 3),
                ),
                "仅房主生效；房间玩家列表「踢出」旁可点「黑」一键加入黑名单",
            ),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("站点增强", [
            settingsCheck("聊天快速打赏", appSettings.enhance.quickTip, "enhance.quickTip"),
            settingsCheck("聊天弹窗准确经验", appSettings.enhance.chatUserExp, "enhance.chatUserExp"),
            settingsCheck("大厅显示房主", appSettings.enhance.lobbyHost, "enhance.lobbyHost"),
        ]),
    );
    settingsBody.appendChild(
        settingsSection("拍卖行", [
            settingsCheck(
                "购买旁显示私信按钮",
                appSettings.auction.dmButton,
                "auction.dmButton",
            ),
            settingsCheck("启用物品种类过滤", appSettings.auction.filterEnabled, "auction.filterEnabled"),
            createEl("div", {
                className: "settings-field",
                children: [
                    createEl("label", { text: "隐藏以下种类" }),
                    createEl("div", {
                        className: "settings-auction-types",
                        children: [
                            ["equipment", "装备"],
                            ["outfit", "时装"],
                            ["zodiac_core", "称号"],
                            ["consumable", "消耗品"],
                            ["bead", "魂珠"],
                            ["skill_book", "技能书"],
                            ["weapon_book", "武器书"],
                            ["chest", "宝箱"],
                            ["weapon", "武器"],
                            ["material", "材料"],
                            ["other", "其他/未识别"],
                        ].map(([key, label]) =>
                            settingsCheck(
                                label,
                                appSettings.auction.hiddenTypes[key],
                                `auction.hiddenTypes.${key}`,
                            ),
                        ),
                    }),
                    createEl("span", {
                        className: "settings-hint",
                        text: "勾选后在拍卖列表中隐藏对应种类，默认隐藏装备",
                    }),
                ],
            }),
        ]),
    );

    const settingsCloseBtn = createEl("button", {
        className: "settings-close",
        text: "×",
        attrs: { type: "button", title: "关闭" },
    });
    const settingsCancelBtn = createBtn("取消", "btn-gray");
    const settingsSaveBtn = createBtn("保存", "btn-primary");

    settingsModal.appendChild(
        createEl("div", {
            className: "settings-header",
            children: [
                createEl("span", { text: "功能配置" }),
                settingsCloseBtn,
            ],
        }),
    );
    settingsModal.appendChild(settingsBody);
    settingsModal.appendChild(
        createEl("div", {
            className: "settings-footer",
            children: [settingsCancelBtn, settingsSaveBtn],
        }),
    );
    settingsOverlay.appendChild(settingsModal);
    appendToBody(settingsOverlay);

    function openSettingsModal() {
        populateSettingsForm();
        window.refreshTerritoryAttackLockPanel?.();
        settingsOverlay.classList.add("is-open");
    }

    function closeSettingsModal() {
        settingsOverlay.classList.remove("is-open");
    }

    settingsCloseBtn.onclick = closeSettingsModal;
    settingsCancelBtn.onclick = closeSettingsModal;
    settingsOverlay.addEventListener("click", (e) => {
        if (e.target === settingsOverlay) closeSettingsModal();
    });
    settingsSaveBtn.onclick = () => {
        appSettings = readSettingsForm();
        saveAppSettings(appSettings);
        applySettingsToRuntime();
        closeSettingsModal();
        log("配置已保存", "ok");
    };

    const triggerBtn = createEl("button", {
        className: "trigger-btn",
        text: "挂机",
        attrs: { title: "打开/关闭挂机面板" },
    });
    appendToBody(triggerBtn);

    const foldBtn = createEl("button", {
        className: "fold-btn",
        text: "▾",
        attrs: { type: "button", title: "收起/展开账号区" },
    });
    const configBtn = createEl("button", {
        className: "config-btn",
        text: "⚙",
        attrs: { type: "button", title: "功能配置" },
    });
    const closeBtn = createEl("button", {
        className: "close-btn",
        text: "×",
        attrs: { type: "button", title: "关闭面板" },
    });
    const card = createEl("div", { className: "auto-boss-card" });

    const cardHeader = createEl("div", {
        className: "card-header",
        children: [
            createEl("div", { className: "card-title", text: "全自动" }),
            createEl("div", {
                className: "header-actions",
                children: [foldBtn, configBtn, closeBtn],
            }),
        ],
    });
    card.appendChild(cardHeader);

    const loginSection = createEl("div", { className: "login-section" });
    card.appendChild(loginSection);

    const accountInputWrap = createInput("账号", "text", "auto-boss-account");
    const passwordInputWrap = createPasswordInput("密码", "auto-boss-password");
    const accountInput = accountInputWrap.querySelector("input");
    const passwordInput = passwordInputWrap.querySelector("input");
    const { wrap: accountSelectWrap, select: accountSelect } = createAccountSelect();

    loginSection.appendChild(accountInputWrap);
    loginSection.appendChild(passwordInputWrap);
    loginSection.appendChild(accountSelectWrap);
    initAccounts(accountSelect);

    const autoLoginBtn = createBtn("自动登录", "btn-primary");
    const saveAccBtn = createBtn("保存账号", "btn-outline");
    const deleteAccBtn = createBtn("删除", "btn-gray btn-sm");
    const clearCacheBtn = createBtn("清缓存", "btn-gray btn-sm");
    loginSection.appendChild(
        createEl("div", {
            className: "login-btn-group",
            children: [autoLoginBtn, deleteAccBtn, saveAccBtn, clearCacheBtn],
        }),
    );

    card.appendChild(
        createEl("div", { className: "card-title", text: "功能" }),
    );

    const bossList = [
        "BOSS",
        "境界",
        "宝箱",
    ];
    const bossButtons = bossList.map((name) =>
        createEl("button", {
            className: "boss-btn",
            text: name,
            onClick: () => executeFunction(name),
        }),
    );
    const abyssBtn = createEl("button", {
        className: "boss-btn boss-toggle is-off",
        text: "深渊",
        attrs: { type: "button", title: "深渊组队托管（点击开关，黄=激活）" },
    });
    const dungeonBtn = createEl("button", {
        className: "boss-btn boss-toggle is-off",
        text: "秘境",
        attrs: { type: "button", title: "组队秘境托管（点击开关，黄=激活）" },
    });
    const territoryBtn = createEl("button", {
        className: "boss-btn boss-toggle is-off",
        text: "地盘",
        attrs: {
            type: "button",
            title: "抢地盘（筛选、补体力等）",
        },
    });
    const towerBtn = createEl("button", {
        className: "boss-btn boss-toggle is-off",
        text: "爬塔",
        attrs: { type: "button", title: "斗塔自动升级（免费次数+还魂丹，黄=激活）" },
    });
    card.appendChild(
        createEl("div", {
            className: "boss-grid",
            children: [...bossButtons, abyssBtn],
        }),
    );
    card.appendChild(
        createEl("div", {
            className: "boss-grid boss-grid-row2",
            children: [dungeonBtn, territoryBtn, towerBtn],
        }),
    );
    const useBeadBtn = createEl("button", {
        className: "boss-btn",
        text: "用魂珠",
        attrs: { type: "button", title: "背包内魂珠类物品全部自动使用" },
        onClick: () => executeFunction("用魂珠"),
    });
    const mergeBeadBtn = createEl("button", {
        className: "boss-btn",
        text: "合魂珠",
        attrs: { type: "button", title: "武器页魂珠系统：全部类型逐级合成到最高" },
        onClick: () => executeFunction("合魂珠"),
    });
    const unloadBeadBtn = createEl("button", {
        className: "boss-btn",
        text: "卸魂珠",
        attrs: {
            type: "button",
            title: "武器页批量卸载已镶嵌魂珠（按配置的种类与等级筛选）",
        },
        onClick: () => executeFunction("卸魂珠"),
    });
    const extraTaskButtons = [useBeadBtn, mergeBeadBtn, unloadBeadBtn];
    card.appendChild(
        createEl("div", {
            className: "boss-grid boss-grid-row3",
            children: extraTaskButtons,
        }),
    );
    const casinoBtn = createEl("button", {
        className: "boss-btn boss-toggle is-off",
        text: "赌场",
        attrs: { type: "button", title: "比大小托管：房主开局/队员自动准备提交" },
    });
    card.appendChild(
        createEl("div", {
            className: "boss-grid boss-grid-row4",
            children: [casinoBtn],
        }),
    );

    const chestLootMeta = createEl("span", { className: "chest-loot-meta", text: "" });
    const chestLootTags = createEl("div", { className: "chest-loot-tags" });
    const chestLootDetail = createEl("div", { className: "chest-loot-detail" });
    const chestLootBox = createEl("div", {
        className: "chest-loot",
        children: [
            createEl("div", {
                className: "chest-loot-head",
                children: [
                    createEl("span", { text: "宝箱产物" }),
                    chestLootMeta,
                ],
            }),
            chestLootTags,
            chestLootDetail,
        ],
    });
    card.appendChild(chestLootBox);

    const stopBtn = createBtn("停止", "btn-gray");
    stopBtn.className = "stop-btn";
    card.appendChild(stopBtn);

    const logBox = createEl("div", { className: "run-log" });
    card.appendChild(logBox);

    appendToBody(card);

    function applyLoginCollapsed(collapsed) {
        loginSection.classList.toggle("is-collapsed", collapsed);
        foldBtn.textContent = collapsed ? "▸" : "▾";
        foldBtn.title = collapsed ? "展开账号区" : "收起账号区";
        localStorage.setItem(LOGIN_COLLAPSED_KEY, collapsed ? "1" : "0");
    }

    let loginCollapsed = localStorage.getItem(LOGIN_COLLAPSED_KEY) === "1";
    applyLoginCollapsed(loginCollapsed);

    foldBtn.onclick = (e) => {
        e.stopPropagation();
        loginCollapsed = !loginCollapsed;
        applyLoginCollapsed(loginCollapsed);
    };

    try {
        const pos = JSON.parse(localStorage.getItem(POSITION_KEY) || "null");
        if (pos && Number.isFinite(pos.left) && Number.isFinite(pos.top)) {
            card.style.left = `${pos.left}px`;
            card.style.top = `${pos.top}px`;
            card.style.bottom = "auto";
        }
    } catch {
        /* default bottom-left */
    }

    makeDraggable(card, cardHeader, { ignore: ".close-btn, .fold-btn, .config-btn" });

    const savePanelPos = () => {
        const rect = card.getBoundingClientRect();
        localStorage.setItem(
            POSITION_KEY,
            JSON.stringify({ left: Math.round(rect.left), top: Math.round(rect.top) }),
        );
        card.style.bottom = "auto";
    };
    document.addEventListener("mouseup", () => {
        if (getComputedStyle(card).display !== "none") savePanelPos();
    });

    function ensurePanelInView() {
        const rect = card.getBoundingClientRect();
        const w = rect.width || 210;
        const h = rect.height || 200;
        let left = Number.isFinite(rect.left) ? rect.left : 10;
        let top = Number.isFinite(rect.top) ? rect.top : window.innerHeight - h - 42;
        left = Math.max(8, Math.min(left, window.innerWidth - w - 8));
        top = Math.max(8, Math.min(top, window.innerHeight - h - 8));
        card.style.left = `${Math.round(left)}px`;
        card.style.top = `${Math.round(top)}px`;
        card.style.bottom = "auto";
    }

    function setPanelOpen(open) {
        card.style.display = open ? "block" : "none";
        triggerBtn.textContent = open ? "收起" : "挂机";
        triggerBtn.title = open ? "收起挂机面板" : "打开挂机面板";
        if (open) {
            requestAnimationFrame(() => ensurePanelInView());
        }
    }

    // ============ 显示隐藏逻辑 ============
    triggerBtn.onclick = () => {
        setPanelOpen(getComputedStyle(card).display === "none");
    };
    closeBtn.onclick = () => setPanelOpen(false);
    configBtn.onclick = (e) => {
        e.stopPropagation();
        openSettingsModal();
    };

    // 示例业务点击
    autoLoginBtn.onclick = () => {
        autoLogin(accountInput?.value || "", passwordInput?.value || "");
    };
    saveAccBtn.onclick = () => {
        saveAccount(accountSelect, accountInput, passwordInput);
    };
    deleteAccBtn.onclick = () => {
        deleteSelectedAccount(accountSelect, accountInput, passwordInput);
    };
    clearCacheBtn.onclick = () => {
        clearAccounts(accountSelect, accountInput, passwordInput);
    };
    let selectValueBeforeClick = "";
    accountSelect.addEventListener("mousedown", () => {
        selectValueBeforeClick = accountSelect?.value || "";
    });
    accountSelect.addEventListener("change", () => {
        fillSelectedAccount(accountSelect, accountInput, passwordInput);
    });
    accountSelect.addEventListener("mouseup", () => {
        if (accountSelect?.value && accountSelect.value === selectValueBeforeClick) {
            fillSelectedAccount(accountSelect, accountInput, passwordInput);
        }
    });

    let taskRunning = false;
    let stopRequested = false;
    let sleepTimer = 0;
    let sleepResolve = null;
    let chestSessionRecords = [];
    let chestValuationCache = new Map();
    let chestLastValuation = { total: 0, items: [] };
    const CHEST_AUCTION_KEYWORD_ALIASES = ["菜菜", "教主", "月璇", "帅帅", "血灵", "剑君"];
    let dungeonHosting = false;
    let dungeonIntervalId = null;
    let dungeonTickRunning = false;
    let dungeonRefillBusy = false;
    let dungeonStaminaCache = { at: 0, value: null };
    const DUNGEON_STAMINA_LEDGER_KEY = "auto-boss-dungeon-stamina-ledger";
    let dungeonStaminaLedger = loadDungeonStaminaLedger();
    let dungeonPostBattleRefillTimer = 0;
    let dungeonStaminaApiBusy = false;
    let dungeonStaminaMapCache = { at: 0, map: {} };
    let dungeonSwitchBusy = false;
    let dungeonMemberSwitchWarnAt = 0;
    const DUNGEON_STAMINA_FALLBACK = {
        bronze: 20,
        silver: 20,
        gold: 25,
        platinum: 30,
        diamond: 35,
        master: 40,
        legend: 50,
    };
    const DUNGEON_TIER_CN_FALLBACK = {
        青铜: 20,
        白银: 20,
        黄金: 25,
        铂金: 30,
        钻石: 35,
        大师: 40,
        传说: 50,
    };
    const TEAM_DUNGEON_KEY_ORDER = Object.keys(DUNGEON_STAMINA_FALLBACK);
    let abyssHosting = false;
    let abyssIntervalId = null;
    let abyssTickRunning = false;
    let towerHosting = false;
    let towerIntervalId = null;
    let towerTickRunning = false;
    let towerPendingExpRefill = false;
    let casinoHosting = false;
    let casinoIntervalId = null;
    let casinoActiveStake = null;
    let casinoLastActionAt = 0;
    let casinoLastActionKey = "";
    const CASINO_TOGGLE_ID = "qpet-dice-host-auto-loop-toggle";
    const CASINO_STYLE_ID = "qpet-dice-host-auto-loop-style";
    const CASINO_PANEL_ID = "qpet-dice-rival-stats-panel";
    const CASINO_PANEL_TOGGLE_ID = "qpet-dice-rival-stats-toggle";
    const CASINO_PANEL_STATE_KEY = "qpet-dice-rival-stats-panel-state";
    const CASINO_SORT_MODE_KEY = "qpet-dice-rival-stats-sort-mode";
    const CASINO_SORT_DIRECTION_KEY = "qpet-dice-rival-stats-sort-direction";
    const CASINO_VIEW_MODE_KEY = "qpet-dice-rival-stats-view-mode";
    const CASINO_STATS_KEY = "qpet-dice-rival-stats";
    const CASINO_MAX_RANK_COUNT = 30;
    const CASINO_MAX_SIGNATURES = 200;
    const CASINO_SORT_OPTIONS = [
        { key: "plays", label: "总场次" },
        { key: "wins", label: "胜场" },
        { key: "losses", label: "负场" },
        { key: "net", label: "盈利" },
    ];
    const CASINO_VIEW_OPTIONS = [
        { key: "today", label: "今日" },
        { key: "lifetime", label: "累计" },
    ];
    let casinoDragState = null;
    let casinoCachedSelfName = "";
    let casinoStatsEventsBound = false;
    let casinoSessionSelf = createCasinoSelfBucket();
    let casinoRoomPlayerRegistry = new Map();
    let casinoCurrentRoomId = "";
    let casinoBlacklistButtonObserver = null;
    let tipSubmitting = false;
    let lobbyRoomHostByName = new Map();
    let lobbyRoomHostById = new Map();
    let lobbyHostObserver = null;
    let lobbyHostRefreshTimer = 0;
    const AUCTION_LISTINGS_RE = /\/api\/qpet\/auction\/listings(?:\?|$)/;
    const AUCTION_TYPE_LABELS = {
        equipment: "装备",
        outfit: "时装",
        zodiac_core: "称号",
        consumable: "消耗品",
        bead: "魂珠",
        skill_book: "技能书",
        weapon_book: "武器书",
        chest: "宝箱",
        weapon: "武器",
        material: "材料",
        other: "其他",
    };
    const AUCTION_TYPE_CN_MAP = {
        装备: "equipment",
        时装: "outfit",
        称号: "zodiac_core",
        消耗品: "consumable",
        魂珠: "bead",
        技能书: "skill_book",
        武器书: "weapon_book",
        宝箱: "chest",
        武器: "weapon",
        材料: "material",
    };
    let auctionListingsById = new Map();
    let auctionListingsByKey = new Map();
    let auctionEnhanceTimer = 0;
    let auctionPageObserver = null;
    let auctionListingInterceptInstalled = false;
    const TERRITORY_PENDING_KEY = "auto-boss-territory-pending";
    const TERRITORY_EXPANDED_KEY = "auto-boss-territory-expanded";
    const TERRITORY_SELECTED_KEY = "auto-boss-territory-selected";
    const TERRITORY_END_TIMES_KEY = "auto-boss-territory-end-times";
    const DUNGEON_PENDING_KEY = "auto-boss-dungeon-pending";
    const ABYSS_PENDING_KEY = "auto-boss-abyss-pending";
    const TOWER_PENDING_KEY = "auto-boss-tower-pending";
    let territoryFocusActive = false;
    let territoryRefillBusy = false;
    let territoryFilterTimer = 0;
    let territoryRefreshTimer = 0;
    let territoryPageObserver = null;
    let territoryToastObserver = null;
    let territoryClickBound = false;
    let territoryLastSoftRefreshAt = 0;
    let territorySoftRefreshBusy = false;
    let territoryRouteTimer = 0;
    let territoryRouteOnPop = null;
    let territoryLastRoute = "";
    let territoryOrigPushState = null;
    let territoryOrigReplaceState = null;
    let territoryHistoryPatched = false;
    let territoryAttackTimer = 0;
    let territoryAttackScheduleTimer = 0;
    let territoryAttackObserver = null;
    let territoryReplaceConfirmObserver = null;
    let territoryAttackBusy = false;
    const territoryLastAttackAt = new Map();
    const territoryRefillCooldownUntil = new Map();
    const territoryLastWakeAt = new Map();
    const territoryScheduledSlotTimers = new Map();
    let territorySelectedNames = new Set();
    let territorySelectClickBound = false;
    const TERRITORY_MAPS_RE = /\/qpet\/territory\/maps(?:\?|$|\/)/;
    const TERRITORY_DEFAULT_PROTECT_HOURS = 2;
    const territorySlotEndTimes = new Map();
    let territoryTimeAdvanceMs = 0;
    let territoryPageClockHookInstalled = false;
    let territoryNativeDate = null;
    let territoryRealNow = null;
    let territoryServerTimeOffset = 0;
    let territoryProtectLiveTimer = 0;
    let territoryMapsFetchTimer = 0;
    let territoryMapsFetchBusy = false;
    const TERRITORY_BODY = document.documentElement;
    const TERRITORY_API = "https://api.duanwuqiufenmao.top/api";
    const TERRITORY_STAMINA_ITEMS = [
        { itemId: "stamina_bread", name: "体力面包", restore: 10 },
        { itemId: "stamina_small", name: "小瓶体力药水", restore: 20 },
        { itemId: "stamina_medium", name: "中瓶体力药水", restore: 50 },
        { itemId: "stamina_large", name: "大瓶体力药水", restore: 100 },
    ];

    /**
     * 通用获取 DOM 元素
     * @param {string} selector - 选择器
     * @param {boolean} [all=false] - 是否获取全部
     * @param {boolean} [last=false] - 是否获取最后一个
     * @returns {HTMLElement|NodeListOf<HTMLElement>|null}
     */
    function getEl(selector, all = false, last = false) {
        const list = document.querySelectorAll(selector);
        if (last) return list[list.length - 1] ?? null;
        if (all) return list;
        return list[0] ?? null;
    }

    function log(text, type = "ok") {
        const line = createEl("div", {
            className: `log-${type}`,
            text: `[${new Date().toLocaleTimeString("zh-CN", { hour12: false })}] ${text}`,
        });
        logBox.appendChild(line);
        while (logBox.childElementCount > 40) logBox.firstElementChild?.remove();
        logBox.scrollTop = logBox.scrollHeight;
    }

    function isToggleActive() {
        return abyssHosting || dungeonHosting || territoryFocusActive || casinoHosting || towerHosting;
    }

    function refreshToggleUi() {
        const anyToggle = isToggleActive();
        stopBtn.classList.toggle("is-visible", taskRunning || anyToggle);
        bossButtons.forEach((btn) => {
            btn.disabled = taskRunning || anyToggle;
        });
        extraTaskButtons.forEach((btn) => {
            btn.disabled = taskRunning || anyToggle;
        });
        const toggles = [abyssBtn, dungeonBtn, territoryBtn, towerBtn, casinoBtn];
        toggles.forEach((btn) => {
            btn.disabled = taskRunning || (anyToggle && !btn.classList.contains("is-on"));
        });
    }

    function setTaskUi(running) {
        taskRunning = running;
        refreshToggleUi();
        if (!running) {
            stopRequested = false;
            stopBtn.disabled = false;
        }
    }

    function setAbyssUi(active) {
        abyssHosting = active;
        abyssBtn.classList.toggle("is-on", active);
        abyssBtn.classList.toggle("is-off", !active);
        abyssBtn.textContent = active ? "深渊·开" : "深渊";
        refreshToggleUi();
    }

    function setDungeonUi(active) {
        dungeonHosting = active;
        dungeonBtn.classList.toggle("is-on", active);
        dungeonBtn.classList.toggle("is-off", !active);
        dungeonBtn.textContent = active ? "秘境·开" : "秘境";
        refreshToggleUi();
    }

    function loadTerritorySelectedNames() {
        try {
            const saved = JSON.parse(localStorage.getItem(TERRITORY_SELECTED_KEY) || "[]");
            return new Set(Array.isArray(saved) ? saved.filter(Boolean) : []);
        } catch {
            return new Set();
        }
    }

    function saveTerritorySelectedNames() {
        localStorage.setItem(TERRITORY_SELECTED_KEY, JSON.stringify([...territorySelectedNames]));
    }

    territorySelectedNames = loadTerritorySelectedNames();
    if (!territorySelectionEnabled()) {
        territorySelectedNames.clear();
        saveTerritorySelectedNames();
    }

    function parseTerritoryAttackTargets() {
        if (!territorySelectionEnabled()) return [];
        const fromClick = [...territorySelectedNames];
        if (fromClick.length) return fromClick;
        return String(appSettings.territory.attackTargets || "")
            .split(/[\n,，;；]+/)
            .map((item) => item.trim())
            .filter(Boolean);
    }

    function refreshTerritoryBtnLabel() {
        if (!territoryFocusActive) {
            territoryBtn.textContent = "地盘";
            territoryBtn.title = territorySelectionEnabled()
                ? "抢地盘：Shift+点击选中地盘（紫框），出现「攻打」后自动点击"
                : "抢地盘（筛选、补体力等）";
            return;
        }
        territoryBtn.title = territorySelectionEnabled()
            ? "抢地盘：Shift+点击选中地盘（紫框），出现「攻打」后自动点击"
            : "抢地盘（筛选、补体力等）";
        territoryBtn.textContent =
            territoryAutoAttackEnabled() && parseTerritoryAttackTargets().length
                ? `地盘·打(${parseTerritoryAttackTargets().length})`
                : "地盘·开";
    }

    function setTerritoryUi(active) {
        territoryFocusActive = active;
        territoryBtn.classList.toggle("is-on", active);
        territoryBtn.classList.toggle("is-off", !active);
        refreshTerritoryBtnLabel();
        refreshToggleUi();
    }

    function setTowerUi(active) {
        towerHosting = active;
        towerBtn.classList.toggle("is-on", active);
        towerBtn.classList.toggle("is-off", !active);
        towerBtn.textContent = active ? "爬塔·开" : "爬塔";
        refreshToggleUi();
    }

    function setCasinoUi(active) {
        casinoHosting = active;
        casinoBtn.classList.toggle("is-on", active);
        casinoBtn.classList.toggle("is-off", !active);
        updateCasinoBtnLabel();
        refreshToggleUi();
        if (active) {
            renderCasinoFloatToggle();
        }
        updateCasinoOverlayVisibility();
    }

    function updateCasinoBtnLabel() {
        if (!casinoHosting) {
            casinoBtn.textContent = "赌场";
            return;
        }
        if (document.querySelector(".room-view .player-item.is-me")) {
            casinoBtn.textContent = isCasinoHostRoomView() ? "赌场·房主" : "赌场·队员";
            return;
        }
        casinoBtn.textContent = "赌场·开";
    }

    function readCasinoStake() {
        if (Number.isFinite(casinoActiveStake) && casinoActiveStake > 0) return casinoActiveStake;
        return resolveCasinoStakeFromPage();
    }

    function formatCasinoStakeText() {
        const stake = readCasinoStake();
        return stake ? `${stake} 经验` : "待识别";
    }

    function parseCasinoProfitFromResultText(resultText) {
        const text = String(resultText || "").trim();
        if (!text) return null;
        if (/平局|平手|无胜负/.test(text)) return 0;

        let match = text.match(/[+＋]\s*(\d+)\s*经验/);
        if (match) return Number(match[1]);
        match = text.match(/获得\s*(\d+)\s*经验/);
        if (match) return Number(match[1]);
        match = text.match(/[-－]\s*(\d+)\s*经验/);
        if (match) return -Number(match[1]);
        match = text.match(/失去\s*(\d+)\s*经验/);
        if (match) return -Number(match[1]);
        match = text.match(/经验\s*([-－+＋])\s*(\d+)/);
        if (match) {
            const value = Number(match[2]);
            if (!Number.isFinite(value)) return null;
            return match[1] === "-" || match[1] === "－" ? -value : value;
        }
        return null;
    }

    function readCasinoCreateRoomBetFromDom() {
        const dialogs = document.querySelectorAll(".el-dialog, .el-overlay-dialog");
        for (const dialog of dialogs) {
            if (dialog.offsetParent === null && getComputedStyle(dialog).display === "none") continue;
            const labels = dialog.querySelectorAll("label, .el-form-item__label");
            for (const label of labels) {
                if (!/赌注/.test(label.textContent || "")) continue;
                const formItem = label.closest(".el-form-item");
                const input = formItem?.querySelector(".el-input__inner, input[type='number']");
                const value = Number(input?.value);
                if (Number.isFinite(value) && value >= 10) return Math.round(value);
            }
            for (const input of dialog.querySelectorAll(".el-input-number .el-input__inner")) {
                const value = Number(input.value);
                if (Number.isFinite(value) && value >= 10 && value <= 1000000) return Math.round(value);
            }
        }
        return null;
    }

    function parseCasinoNumberToken(text) {
        const match = String(text || "").match(/([\d,，]+)/);
        if (!match) return null;
        const value = Number(match[1].replace(/[,，]/g, ""));
        return Number.isFinite(value) ? Math.round(value) : null;
    }

    function readCasinoRoomBetFromDom() {
        const fromCreate = readCasinoCreateRoomBetFromDom();
        if (fromCreate) return fromCreate;

        const betPatterns = [
            /底注\s*[:：]?\s*([\d,，]+)/,
            /赌注\s*[:：]?\s*([\d,，]+)/,
            /下注\s*[:：]?\s*([\d,，]+)/,
        ];
        const roomRoots = [
            document.querySelector(".room-view .room-header"),
            document.querySelector(".room-view .room-info"),
            document.querySelector(".room-main"),
            document.querySelector(".room-content"),
        ].filter(Boolean);

        for (const root of roomRoots) {
            const text = casinoTextOf(root);
            for (const pattern of betPatterns) {
                const match = text.match(pattern);
                if (!match) continue;
                const value = parseCasinoNumberToken(match[1]);
                if (value != null && value >= 10 && value <= 1000000) return value;
            }
        }

        for (const node of document.querySelectorAll(
            ".rooms-list .room-info, .game-lobby-shell .room-info",
        )) {
            const text = casinoTextOf(node);
            for (const pattern of betPatterns) {
                const match = text.match(pattern);
                if (!match) continue;
                const value = parseCasinoNumberToken(match[1]);
                if (value != null && value >= 10 && value <= 1000000) return value;
            }
            const expMatch = text.match(/(?:底注|赌注)\s*经验\s*([\d,，]+)/);
            if (expMatch) {
                const value = parseCasinoNumberToken(expMatch[1]);
                if (value != null && value >= 10 && value <= 1000000) return value;
            }
        }
        return null;
    }

    function resolveCasinoStakeFromPage() {
        const fromRoom = readCasinoRoomBetFromDom();
        if (fromRoom) {
            casinoActiveStake = fromRoom;
            return fromRoom;
        }
        if (Number.isFinite(casinoActiveStake) && casinoActiveStake > 0) return casinoActiveStake;
        return null;
    }

    function inferCasinoStakeFromProfit(selfProfit, players, selfPlayer) {
        const profit = Number(selfProfit);
        if (!Number.isFinite(profit) || !selfPlayer || !players?.length) return null;
        if (players.length === 2) return Math.abs(profit);

        const maxTotal = Math.max(...players.map((item) => item.total));
        const winners = players.filter((item) => item.total === maxTotal);
        const losersCount = players.length - winners.length;
        const selfWon = winners.some((item) => item.name === selfPlayer.name);

        if (profit < 0 && losersCount > 0) return Math.abs(profit);
        if (profit > 0 && selfWon && losersCount > 0 && winners.length > 0) {
            return Math.round((Math.abs(profit) * winners.length) / losersCount);
        }
        if (profit === 0 && players.length === 2) {
            return Math.abs(profit);
        }
        return null;
    }

    function reconcileCasinoStakeForStats(roomStake, selfProfit, players, selfPlayer) {
        const inferred = inferCasinoStakeFromProfit(selfProfit, players, selfPlayer);
        const room = Number(roomStake);
        const profit = Number(selfProfit);

        if (Number.isFinite(inferred) && inferred > 0) {
            if (!Number.isFinite(room) || room <= 0) return inferred;
            if (!Number.isFinite(profit) || profit === 0) return room;
            if (room > Math.abs(profit) * 3) return inferred;
            return room;
        }
        if (Number.isFinite(room) && room > 0) return Math.round(room);
        return null;
    }

    function resolveCasinoBetAmountForStats({ resultText = "", players = [], selfPlayer = null } = {}) {
        const selfProfit = parseCasinoProfitFromResultText(resultText);
        const roomStake = readCasinoRoomBetFromDom();
        const stake = reconcileCasinoStakeForStats(roomStake, selfProfit, players, selfPlayer);
        if (Number.isFinite(casinoActiveStake) && casinoActiveStake > 0 && !stake) {
            return casinoActiveStake;
        }
        if (stake) casinoActiveStake = stake;
        return stake;
    }

    stopBtn.onclick = () => {
        if (casinoHosting) {
            stopCasinoHosting("比大小托管已停止");
            return;
        }
        if (territoryFocusActive) {
            stopTerritoryFocus("抢地盘简洁模式已停止");
            return;
        }
        if (abyssHosting) {
            stopAbyssHosting("深渊托管已停止");
            return;
        }
        if (dungeonHosting) {
            stopDungeonHosting("秘境托管已停止");
            return;
        }
        if (towerHosting) {
            stopTowerHosting("斗塔托管已停止");
            return;
        }
        if (!taskRunning) return;
        if (stopRequested) return;
        stopRequested = true;
        stopBtn.disabled = true;
        abortPendingSleep();
        log("正在停止，请稍候…", "warn");
    };

    function shouldStop() {
        return stopRequested;
    }

    function abortPendingSleep() {
        if (sleepTimer) {
            clearTimeout(sleepTimer);
            sleepTimer = 0;
        }
        if (sleepResolve) {
            const done = sleepResolve;
            sleepResolve = null;
            done();
        }
    }

    /**
     * 可中断延时
     * @param {number} ms - 延时毫秒；-1/-2 为随机短延时
     */
    function sleep(ms) {
        if (ms === -1) ms = Math.floor(Math.random() * 301 + 500);
        if (ms === -2) ms = Math.floor(Math.random() * 201 + 200);
        return new Promise((resolve) => {
            if (shouldStop()) {
                resolve();
                return;
            }
            sleepResolve = resolve;
            sleepTimer = window.setTimeout(() => {
                sleepTimer = 0;
                sleepResolve = null;
                resolve();
            }, ms);
        });
    }

    function safeClick(el) {
        el?.click?.();
    }

    function domClick(el) {
        if (!el || el.disabled) return false;
        el.dispatchEvent(new MouseEvent("mousedown", { bubbles: true, cancelable: true }));
        el.dispatchEvent(new MouseEvent("mouseup", { bubbles: true, cancelable: true }));
        const clickEvt = new MouseEvent("click", { bubbles: true, cancelable: true });
        el.dispatchEvent(clickEvt);
        // 若捕获阶段监听器已 preventDefault，不再 native click，避免攻打等按钮被连点两次
        if (!clickEvt.defaultPrevented) el.click?.();
        return true;
    }

    function navigateToPath(path) {
        const target = `${location.origin}${path}`;
        if (location.pathname === path) return;
        if (history.pushState) {
            history.pushState(null, "", target);
            window.dispatchEvent(new PopStateEvent("popstate", { state: history.state }));
            return;
        }
        location.assign(target);
    }

    function isInventoryPage() {
        return /\/qpet\/inventory\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    function isWeaponsPage() {
        return /\/qpet\/weapons\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    async function gotoInventoryPage() {
        if (isInventoryPage() && (getEl(".inv-grid") || getEl(".empty-text"))) return true;
        const onQpet = /\/qpet\//.test(location.pathname);
        if (!onQpet && !(await gotoQpetHome())) return false;
        else if (!onQpet) await sleep(800);
        if (clickSidebarItemAny("背包")) {
            await sleep(1200);
            if (await waitForEl(".inv-grid, .empty-text", 12000)) return true;
        }
        log("正在直达背包页…", "warn");
        navigateToPath("/qpet/inventory");
        await sleep(1500);
        return !!(await waitForEl(".inv-grid, .empty-text", 12000));
    }

    async function gotoWeaponsPage() {
        if (isWeaponsPage()) return true;
        const onQpet = /\/qpet\//.test(location.pathname);
        if (!onQpet && !(await gotoQpetHome())) return false;
        else if (!onQpet) await sleep(800);
        if (clickSidebarItemAny("武器")) {
            await sleep(1200);
            if (await waitForEl(".weapon-tab-btn, .weapon-page", 12000)) return true;
        }
        log("正在直达武器页…", "warn");
        navigateToPath("/qpet/weapons");
        await sleep(1500);
        return isWeaponsPage();
    }

    function isPremiumUser() {
        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            if (!info.isPremium) return false;
            if (info.premiumExpiresAt) return new Date(info.premiumExpiresAt) > new Date();
            return true;
        } catch {
            return false;
        }
    }

    const BEAD_USE_DELAY_MS = () => appSettings.beads.useDelayMs;
    const BEAD_MERGE_DELAY_MS = () => appSettings.beads.mergeDelayMs;
    const BEAD_UNLOAD_DELAY_MS = () => appSettings.beads.unloadDelayMs;
    const BEAD_TYPES = ["剑君", "菜菜", "月璇", "帅帅", "血灵", "教主"];
    const BEAD_MERGE_RULES = {
        1: { needed: 3, from: 0 },
        2: { needed: 3, from: 1 },
        3: { needed: 3, from: 2 },
        4: { needed: 3, from: 3 },
        5: { needed: 6, from: 4 },
    };

    function scrapeInvCards() {
        return Array.from(document.querySelectorAll(".inv-grid > div"))
            .map((card) => {
                const name = card.querySelector(".inv-item-name")?.textContent?.trim() || "";
                const typeText = card.querySelector(".inv-item-type")?.textContent?.trim() || "";
                const qtyEl = card.querySelector(".inv-item-qty");
                return {
                    name,
                    typeText,
                    quantity: qtyEl ? parseQty(qtyEl.textContent) : 1,
                    useBtn: !!card.querySelector(".inv-btn-use"),
                };
            })
            .filter((item) => item.name);
    }

    function findInvCardByName(name) {
        return scrapeInvCards().find((item) => item.name === name) || null;
    }

    function getInvUseButton(name) {
        for (const card of document.querySelectorAll(".inv-grid > div")) {
            const nameEl = card.querySelector(".inv-item-name");
            if (!nameEl || nameEl.textContent.trim() !== name) continue;
            return card.querySelector(".inv-btn-use");
        }
        return null;
    }

    function ensureInvAllTab() {
        const allTab = Array.from(document.querySelectorAll(".inv-tabs > *")).find((tab) =>
            tab.textContent.replace(/\d+/g, "").includes("全部"),
        );
        if (allTab) domClick(allTab);
    }

    async function dismissDangerConfirm() {
        await sleep(200);
        const msgBox = document.querySelector(".el-message-box");
        if (!msgBox || !isVisibleEl(msgBox)) return false;
        const text = msgBox.textContent || "";
        if (!text.includes("洗髓丹") && !text.includes("重置")) return false;
        const cancelBtn = msgBox.querySelector(
            ".el-message-box__btns .el-button--default, .el-message-box__btns button:first-child",
        );
        if (cancelBtn) domClick(cancelBtn);
        return true;
    }

    async function confirmUseDialogWithQty(qty) {
        await sleep(280);
        const useForm = document.querySelector(".use-form");
        if (!useForm || !isVisibleEl(useForm)) return false;
        const input = useForm.querySelector("input[type='number']");
        if (input) {
            setInputValue(input, String(qty));
            await sleep(100);
        }
        const confirmBtn = useForm.querySelector(".inv-btn-confirm");
        if (!confirmBtn || confirmBtn.disabled) return false;
        domClick(confirmBtn);
        await sleep(320);
        return true;
    }

    async function clickUseInvOnce(name, tryDialogQty) {
        if (shouldStop()) return { ok: false, message: "已停止" };
        const card = findInvCardByName(name);
        const btn = getInvUseButton(name);
        if (!card || !btn || btn.disabled) return { ok: false, message: "找不到使用按钮" };
        const beforeQty = card.quantity;
        if (!domClick(btn)) return { ok: false, message: "点击失败" };
        if (await dismissDangerConfirm()) return { ok: false, message: "已取消危险操作" };
        let dialogUsed = false;
        if (tryDialogQty && tryDialogQty > 1) {
            dialogUsed = await confirmUseDialogWithQty(tryDialogQty);
        }
        await sleep(350);
        const after = findInvCardByName(name);
        const afterQty = after ? after.quantity : 0;
        if (afterQty < beforeQty) {
            return { ok: true, used: beforeQty - afterQty, message: `已使用 ${beforeQty - afterQty} 个` };
        }
        if (dialogUsed) return { ok: true, used: tryDialogQty, message: "已确认使用" };
        if (beforeQty === 1 || !tryDialogQty) return { ok: true, used: 1, message: "已使用 1 个" };
        return { ok: false, message: "数量未变化" };
    }

    async function useInvByClicks(name, targetQty, delayMs) {
        targetQty = Math.max(1, Number(targetQty) || 1);
        const card = findInvCardByName(name);
        if (!card) return { ok: false, used: 0, message: "物品不存在" };
        targetQty = Math.min(targetQty, card.quantity);
        let used = 0;
        if (isPremiumUser() && targetQty > 1) {
            const batch = await clickUseInvOnce(name, targetQty);
            if (batch.ok) {
                const after = findInvCardByName(name);
                used = after ? Math.max(0, card.quantity - after.quantity) : targetQty;
                return { ok: true, used: used || targetQty, message: batch.message };
            }
        }
        let guard = targetQty + 3;
        while (used < targetQty && guard-- > 0) {
            if (shouldStop()) break;
            const current = findInvCardByName(name);
            if (!current || !current.quantity) break;
            const once = await clickUseInvOnce(name, 0);
            if (!once.ok) {
                return used > 0
                    ? { ok: true, used, message: `已使用 ${used} 个，停止：${once.message}` }
                    : { ok: false, used: 0, message: once.message };
            }
            const next = findInvCardByName(name);
            const delta = current.quantity - (next ? next.quantity : 0);
            used += delta > 0 ? delta : 1;
            if (used < targetQty) await sleep(delayMs);
        }
        return { ok: used > 0, used, message: used > 0 ? `共使用 ${used} 个` : "未能使用" };
    }

    async function ensureBeadsTab() {
        const beadsTab = Array.from(document.querySelectorAll(".weapon-tab-btn")).find((btn) =>
            btn.textContent.includes("魂珠"),
        );
        if (beadsTab && !beadsTab.classList.contains("active")) {
            domClick(beadsTab);
            await sleep(600);
        }
        return !!beadsTab;
    }

    async function waitForBeadPanel(timeout = 12000) {
        const start = Date.now();
        while (Date.now() - start < timeout) {
            if (shouldStop()) return false;
            if (document.querySelector(".bead-bag-grid")) return true;
            if (document.querySelector(".bead-loading")) {
                await sleep(200);
                continue;
            }
            await sleep(150);
        }
        return !!document.querySelector(".bead-bag-grid");
    }

    function scrapeBeadBag() {
        return Array.from(document.querySelectorAll(".bead-bag-row"))
            .map((row) => {
                const name = row.querySelector(".bead-bag-name")?.textContent?.trim() || "";
                const items = Array.from(row.querySelectorAll(".bead-bag-item"));
                const fragments = items[0] ? parseQty(items[0].textContent) : 0;
                const levels = {};
                items.slice(1).forEach((item) => {
                    const match = item.textContent.match(/(\d+)级×(\d+)/);
                    if (match) levels[Number(match[1])] = Number(match[2]);
                });
                return { name, fragments, levels };
            })
            .filter((item) => BEAD_TYPES.includes(item.name));
    }

    function getBeadMaterialCount(bead, fromLevel) {
        if (!bead) return 0;
        if (fromLevel === 0) return bead.fragments;
        return bead.levels[fromLevel] || 0;
    }

    function canMergeBeadAtLevel(bead, targetLevel) {
        const rule = BEAD_MERGE_RULES[targetLevel];
        if (!rule || !bead) return false;
        return getBeadMaterialCount(bead, rule.from) >= rule.needed;
    }

    function beadHasMergeable(bead) {
        return [1, 2, 3, 4, 5].some((lv) => canMergeBeadAtLevel(bead, lv));
    }

    function selectBeadType(type) {
        const btn = Array.from(document.querySelectorAll(".bead-type-btn")).find((el) =>
            el.textContent.trim().startsWith(type),
        );
        return domClick(btn);
    }

    function selectBeadTargetLevel(level) {
        const btn = Array.from(document.querySelectorAll(".bead-lv-btn")).find((el) =>
            el.textContent.trim().startsWith(String(level)),
        );
        return domClick(btn);
    }

    function getBeadMergeButton() {
        return document.querySelector(".bead-merge-btn:not(.bead-auto-merge-btn)");
    }

    function getBeadAutoMergeButton() {
        return document.querySelector(".bead-auto-merge-btn");
    }

    async function mergeBeadOnceAtLevel(type, targetLevel, delayMs) {
        if (shouldStop()) return { ok: false, message: "已停止" };
        if (!selectBeadType(type)) return { ok: false, message: "找不到魂珠类型" };
        await sleep(150);
        if (!selectBeadTargetLevel(targetLevel)) return { ok: false, message: "找不到目标等级" };
        await sleep(200);
        const mergeBtn = getBeadMergeButton();
        if (!mergeBtn || mergeBtn.disabled) return { ok: false, message: "材料不足" };
        domClick(mergeBtn);
        await sleep(Math.max(delayMs, 450));
        return { ok: true, count: 1 };
    }

    async function tryVipAutoMergeBead(type, delayMs) {
        if (!isPremiumUser()) return null;
        for (let level = 5; level >= 1; level--) {
            if (shouldStop()) return null;
            if (!selectBeadType(type)) return null;
            await sleep(150);
            if (!selectBeadTargetLevel(level)) continue;
            await sleep(250);
            const autoBtn = getBeadAutoMergeButton();
            if (autoBtn && !autoBtn.disabled && isVisibleEl(autoBtn)) {
                domClick(autoBtn);
                await sleep(Math.max(delayMs, 700));
                return { ok: true, count: 1, message: `会员一键合成（目标 ${level} 级）` };
            }
        }
        return null;
    }

    async function mergeBeadToMaxLevel(type, delayMs) {
        const vipResult = await tryVipAutoMergeBead(type, delayMs);
        if (vipResult) return vipResult;
        let total = 0;
        const maxOps = 600;
        while (total < maxOps) {
            if (shouldStop()) break;
            let roundMerged = false;
            for (let level = 1; level <= 5; level++) {
                if (shouldStop()) break;
                while (total < maxOps) {
                    if (shouldStop()) break;
                    const result = await mergeBeadOnceAtLevel(type, level, delayMs);
                    if (!result.ok) break;
                    total += 1;
                    roundMerged = true;
                    await sleep(delayMs);
                }
            }
            if (!roundMerged) break;
        }
        return {
            ok: total > 0,
            count: total,
            message: total > 0 ? `逐级合成 ${total} 次` : "材料不足，无法继续",
        };
    }

    async function executeUseInventoryBeads() {
        if (!(await gotoInventoryPage())) {
            log("未能进入背包页", "err");
            return;
        }
        ensureInvAllTab();
        await sleep(300);
        if (!(await waitForEl(".inv-grid, .empty-text", 10000))) {
            log("未找到背包列表", "err");
            return;
        }
        const targets = scrapeInvCards().filter(
            (item) => item.typeText.includes("魂珠") && item.useBtn && item.quantity > 0,
        );
        if (!targets.length) {
            log("背包中没有可使用的魂珠", "warn");
            return;
        }
        log(`找到 ${targets.length} 种魂珠，开始自动使用…`, "ok");
        for (let i = 0; i < targets.length; i++) {
            if (shouldStop()) return;
            const target = targets[i];
            log(`使用：${target.name} x${target.quantity}`, "ok");
            const outcome = await useInvByClicks(target.name, target.quantity, BEAD_USE_DELAY_MS());
            log(
                outcome.ok ? `${target.name}：${outcome.message}` : `${target.name} 失败：${outcome.message}`,
                outcome.ok ? "ok" : "err",
            );
            if (i < targets.length - 1) await sleep(BEAD_USE_DELAY_MS());
        }
    }

    async function executeMergeBeads() {
        if (!(await gotoWeaponsPage())) {
            log("未能进入武器页", "err");
            return;
        }
        if (!(await ensureBeadsTab()) || !(await waitForBeadPanel())) {
            log("未能打开魂珠系统，请手动切到魂珠标签后重试", "err");
            return;
        }
        let beads = scrapeBeadBag();
        if (!beads.length) {
            await sleep(800);
            beads = scrapeBeadBag();
        }
        const targets = beads.filter((bead) => beadHasMergeable(bead));
        if (!targets.length) {
            log("没有可合成的魂珠材料", "warn");
            return;
        }
        log(`可合成 ${targets.length} 种魂珠，开始逐级合成…`, "ok");
        for (let i = 0; i < targets.length; i++) {
            if (shouldStop()) return;
            const target = targets[i];
            log(`合成：${target.name}`, "ok");
            const outcome = await mergeBeadToMaxLevel(target.name, BEAD_MERGE_DELAY_MS());
            log(
                outcome.ok ? `${target.name}：${outcome.message}` : `${target.name}：${outcome.message}`,
                outcome.ok ? "ok" : "warn",
            );
            if (i < targets.length - 1) await sleep(BEAD_MERGE_DELAY_MS());
        }
    }

    async function ensureWeaponsLibraryTab() {
        const tabs = Array.from(document.querySelectorAll(".weapon-tab-btn"));
        const libTab = tabs.find((btn) => !btn.textContent.includes("魂珠"));
        if (libTab && !libTab.classList.contains("active")) {
            domClick(libTab);
            await sleep(600);
        }
        return !!libTab || !!document.querySelector(".lib-list, .lib-card");
    }

    function scrapeWeaponName(card) {
        const nameEl = card.querySelector(
            ".lib-card-name, .lib-name, .weapon-name, .card-title, h3, h4",
        );
        const name =
            nameEl?.textContent?.trim() ||
            card.getAttribute("data-weapon-name") ||
            card.getAttribute("data-name") ||
            "";
        return name.replace(/\s+/g, " ").trim();
    }

    function parseBeadSlot(slotEl) {
        const text = [
            slotEl.textContent,
            slotEl.getAttribute("title"),
            slotEl.getAttribute("aria-label"),
        ]
            .filter(Boolean)
            .join(" ");
        const beadType = BEAD_TYPES.find((type) => text.includes(type));
        if (!beadType) return null;
        let level = null;
        const lvMatch = text.match(/(\d)\s*级|Lv\.?\s*(\d)|等级\s*(\d)/i);
        if (lvMatch) level = Number(lvMatch[1] || lvMatch[2] || lvMatch[3]);
        if (!level || level < 1 || level > 5) {
            const cls = Array.from(slotEl.classList).find((item) => /^wbs-lv-(\d)$/.test(item));
            if (cls) level = Number(cls.match(/\d+/)[0]);
        }
        if (!level || level < 1 || level > 5) {
            const lvEl = slotEl.querySelector("[class*='lv'], [class*='level']");
            const lvText = lvEl?.textContent || "";
            const innerMatch = lvText.match(/(\d)/);
            if (innerMatch) level = Number(innerMatch[1]);
        }
        return level ? { beadType, level } : null;
    }

    function scrapeWeaponBeads() {
        return Array.from(document.querySelectorAll(".lib-list .lib-card.lib-card-owned")).flatMap(
            (card) => {
                const weaponName = scrapeWeaponName(card);
                if (!weaponName) return [];
                const slots = card.querySelectorAll(".weapon-bead-slots .wbs-filled, .wbs-filled");
                return Array.from(slots)
                    .map((slot) => {
                        const parsed = parseBeadSlot(slot);
                        if (!parsed) return null;
                        return {
                            weaponName,
                            beadType: parsed.beadType,
                            level: parsed.level,
                        };
                    })
                    .filter(Boolean);
            },
        );
    }

    function getBeadUnloadFilters() {
        const types = BEAD_TYPES.filter((type) => appSettings.beads.unloadTypes?.[type]);
        const levels = [1, 2, 3, 4, 5].filter((level) => appSettings.beads.unloadLevels?.[level]);
        return { types, levels };
    }

    function filterWeaponBeadTargets(items) {
        const { types, levels } = getBeadUnloadFilters();
        return items.filter(
            (item) => types.includes(item.beadType) && levels.includes(item.level),
        );
    }

    async function removeWeaponBeadApi(weaponName, beadType) {
        const resp = await territoryRequestJson("POST", "/qpet/beads/remove", {
            weaponName,
            beadType,
        });
        const ok = resp?.success !== false;
        return { ok, message: resp?.message || "已卸载" };
    }

    async function clickRemoveWeaponBeadSlot(weaponName, beadType, level) {
        const cards = Array.from(document.querySelectorAll(".lib-list .lib-card.lib-card-owned"));
        for (const card of cards) {
            if (scrapeWeaponName(card) !== weaponName) continue;
            const slots = card.querySelectorAll(".weapon-bead-slots .wbs-filled, .wbs-filled");
            for (const slot of slots) {
                const parsed = parseBeadSlot(slot);
                if (!parsed || parsed.beadType !== beadType || parsed.level !== level) continue;
                const removeBtn = slot.querySelector(".wbs-remove");
                if (removeBtn && domClick(removeBtn)) return { ok: true, message: "已点击卸载" };
            }
        }
        return { ok: false, message: "未找到卸载按钮" };
    }

    async function executeUnloadWeaponBeads() {
        if (!(await gotoWeaponsPage())) {
            log("未能进入武器页", "err");
            return;
        }
        if (
            !(await ensureWeaponsLibraryTab()) ||
            !(await waitForEl(".lib-list, .lib-card", 10000))
        ) {
            log("未能打开武器库，请手动切到武器列表后重试", "err");
            return;
        }
        await sleep(400);

        const { types, levels } = getBeadUnloadFilters();
        if (!types.length) {
            log("未勾选任何魂珠种类，请在配置中勾选", "warn");
            return;
        }
        if (!levels.length) {
            log("未勾选任何魂珠等级，请在配置中勾选", "warn");
            return;
        }

        let targets = filterWeaponBeadTargets(scrapeWeaponBeads());
        if (!targets.length) {
            await sleep(800);
            targets = filterWeaponBeadTargets(scrapeWeaponBeads());
        }
        if (!targets.length) {
            log("没有符合配置的已镶嵌魂珠", "warn");
            return;
        }

        log(`找到 ${targets.length} 个待卸载魂珠，开始批量卸载…`, "ok");
        const delayMs = BEAD_UNLOAD_DELAY_MS();
        let removed = 0;
        for (let i = 0; i < targets.length; i++) {
            if (shouldStop()) return;
            const target = targets[i];
            log(`卸载：${target.weaponName} · ${target.beadType} ${target.level}级`, "ok");
            let outcome = { ok: false, message: "未知错误" };
            try {
                outcome = await removeWeaponBeadApi(target.weaponName, target.beadType);
            } catch (err) {
                outcome = { ok: false, message: err.message || String(err) };
            }
            if (!outcome.ok) {
                try {
                    outcome = await clickRemoveWeaponBeadSlot(
                        target.weaponName,
                        target.beadType,
                        target.level,
                    );
                } catch (err) {
                    outcome = { ok: false, message: err.message || String(err) };
                }
            }
            if (outcome.ok) {
                removed += 1;
                log(`${target.weaponName}：${outcome.message}`, "ok");
            } else {
                log(`${target.weaponName} 失败：${outcome.message}`, "err");
            }
            if (i < targets.length - 1) await sleep(delayMs);
        }
        log(
            removed ? `完成，共卸载 ${removed}/${targets.length} 个` : "未能卸载任何魂珠",
            removed ? "ok" : "warn",
        );
    }

    function setInputValue(input, value) {
        if (!input) return;
        input.value = value;
        input.dispatchEvent(new Event("input", { bubbles: true }));
    }

    function isLogin() {
        return getEl(".user-guest-card button")?.textContent?.includes("登录") ?? false;
    }

    function keydownEvent(key) {
        document.dispatchEvent(new KeyboardEvent("keydown", { key, bubbles: true }));
    }

    async function closeDialogs(times = 2) {
        for (let i = 0; i < times; i++) {
            keydownEvent("Escape");
            await sleep(-2);
        }
    }

    function clickSidebarItem(groupIndex, labelIncludes) {
        const group = getEl(".qpet-sidebar .nav-card .nav-group", true)?.[groupIndex];
        const items = group?.querySelectorAll?.(".nav-grid-item");
        if (!items?.length) return false;
        for (const item of items) {
            if (item?.querySelector?.(".ngi-label")?.textContent?.includes(labelIncludes)) {
                safeClick(item);
                return true;
            }
        }
        return false;
    }

    function clickTerritoryNavItem() {
        const groups = getEl(".qpet-sidebar .nav-card .nav-group", true);
        if (!groups?.length) return false;
        for (const group of groups) {
            const items = group.querySelectorAll?.(".nav-grid-item");
            if (!items?.length) continue;
            for (const item of items) {
                const label = item?.querySelector?.(".ngi-label")?.textContent?.trim() || "";
                if (label === "抢地盘" || label === "地盘") {
                    safeClick(item);
                    return true;
                }
            }
        }
        return false;
    }

    function clickSidebarItemAny(labelIncludes) {
        const groups = getEl(".qpet-sidebar .nav-card .nav-group", true);
        if (!groups?.length) return false;
        for (const group of groups) {
            const items = group.querySelectorAll?.(".nav-grid-item");
            if (!items?.length) continue;
            for (const item of items) {
                if (item?.querySelector?.(".ngi-label")?.textContent?.includes(labelIncludes)) {
                    safeClick(item);
                    return true;
                }
            }
        }
        return false;
    }

    async function waitForEl(selector, timeout = 15000) {
        const start = Date.now();
        while (Date.now() - start < timeout) {
            if (shouldStop()) return null;
            const el = getEl(selector);
            if (el) return el;
            await sleep(200);
        }
        return null;
    }

    async function gotoQpetHome() {
        safeClick(getEl(".main-nav .nav-item", true)?.[4]);
        await sleep(1000);
        return !shouldStop();
    }

    function parseQty(text) {
        const raw = String(text || "");
        if (/免费/.test(raw)) return 0;
        const num = parseInt(raw.replace(/[^\d]/g, ""), 10);
        return Number.isNaN(num) ? 0 : num;
    }

    function isVisibleEl(el) {
        if (!el) return false;
        const style = getComputedStyle(el);
        if (style.display === "none" || style.visibility === "hidden" || style.opacity === "0") return false;
        return !!(el.offsetWidth || el.offsetHeight || el.getClientRects().length);
    }

    function isChestPage() {
        return /\/qpet\/collection-chest/.test(location.pathname);
    }

    function getChestPhase() {
        const el = getEl(".stage-mini");
        const match = el?.className?.match(/phase-(\w+)/);
        return match ? match[1] : "unknown";
    }

    function isChestIdle() {
        return getChestPhase() === "idle";
    }

    function getChestToastMessage() {
        const msg = getEl(".el-message--warning .el-message__content, .el-message--error .el-message__content");
        if (!msg || !isVisibleEl(msg.closest(".el-message") || msg)) return "";
        return msg.textContent?.trim() || "";
    }

    function isDuplicateChestError(text) {
        return /duplicate entry|uq_exhibition_hall_chest_requests|请求重复|重复提交/i.test(text || "");
    }

    function getChestOpenButton() {
        return getEl(".collection-chest-page .open-btn") || getEl(".open-btn");
    }

    function scrapeChestStats() {
        const stats = { todayCount: 0, nextCost: 0, availableExp: 0 };
        getEl(".hero-stats .stat-chip", true)?.forEach?.((chip) => {
            const label = chip.querySelector("span")?.textContent?.trim() || "";
            const valueEl = chip.querySelector("strong, b");
            const value = valueEl ? parseQty(valueEl.textContent) : parseQty(chip.textContent);
            if (label.includes("今日已开")) stats.todayCount = value;
            if (label.includes("下次消耗")) stats.nextCost = value;
            if (label.includes("可用经验")) stats.availableExp = value;
        });
        return stats;
    }

    function scrapeChestDrops() {
        const cards = getEl(".collection-chest-page .drop-card, .drop-grid .drop-card", true);
        if (!cards?.length) return [];
        return Array.from(cards)
            .map((card) => {
                const body = card.querySelector(".drop-body") || card;
                const rarityMatch = card.className.match(/rarity-([a-z0-9_-]+)/i);
                const name = body.querySelector("strong")?.textContent?.trim() || "";
                const typeLabel = body.querySelector("span")?.textContent?.trim() || "";
                const quantity = parseQty(body.querySelector("em")?.textContent) || 1;
                return {
                    name,
                    typeLabel,
                    quantity,
                    rarity: rarityMatch ? rarityMatch[1] : "",
                };
            })
            .filter((item) => item.name);
    }

    function formatChestDrops(drops) {
        if (!drops?.length) return "无掉落";
        return drops.map((d) => `${d.name}x${d.quantity}`).join("、");
    }

    function normalizeChestAuctionText(text) {
        return String(text || "").replace(/\s+/g, " ").trim();
    }

    function buildChestAuctionSearchKeywords(itemName) {
        const name = String(itemName || "").trim();
        const keywords = [];
        if (name) keywords.push(name);
        const compact = name.replace(/-/g, "");
        if (compact && compact !== name) keywords.push(compact);
        if (name.includes("碎片")) {
            const alias = CHEST_AUCTION_KEYWORD_ALIASES.find((keyword) => name.includes(keyword));
            if (alias) keywords.push(`${alias}碎片`);
        }
        return [...new Set(keywords.filter(Boolean))];
    }

    function chestListingMatchesDrop(listing, dropName) {
        const listingName = normalizeChestAuctionText(listing?.item_name || listing?.itemName || "")
            .replace(/\[.*?\]\s*/g, "");
        const targetName = normalizeChestAuctionText(dropName);
        if (!listingName || !targetName) return false;

        const listingCore = listingName.replace(/[-\s]/g, "");
        const targetCore = targetName.replace(/[-\s]/g, "");
        const similar =
            listingCore.includes(targetCore) ||
            targetCore.includes(listingCore) ||
            listingName.includes(targetName) ||
            targetName.includes(listingName);
        if (!similar) return false;

        const requiredTokens = [
            "碎片",
            "小瓶",
            "中瓶",
            "大瓶",
            "面包",
            "挑战书",
            "还魂丹",
            "鲜花",
            "药水",
            "经验水",
        ];
        for (const token of requiredTokens) {
            if (targetName.includes(token) && !listingName.includes(token)) return false;
        }
        return true;
    }

    async function fetchChestAuctionListings(keyword) {
        const params = new URLSearchParams({
            page: "1",
            pageSize: "30",
            sortBy: "price",
            order: "ASC",
            keyword: String(keyword || "").trim(),
        });
        const resp = await territoryRequestJson("GET", `/qpet/auction/listings?${params.toString()}`);
        return resp?.data?.listings || [];
    }

    async function fetchChestAuctionLowestPrice(itemName) {
        const keywords = buildChestAuctionSearchKeywords(itemName);
        for (const keyword of keywords) {
            const listings = await fetchChestAuctionListings(keyword);
            for (const listing of listings) {
                if (!chestListingMatchesDrop(listing, itemName)) continue;
                const price = Number(listing.price);
                if (Number.isFinite(price) && price >= 0) return price;
            }
        }
        return null;
    }

    async function valueChestAggregatedDrops(aggregated) {
        if (!appSettings.chest.valueByAuction || !aggregated?.length) {
            chestLastValuation = { total: 0, items: [] };
            return chestLastValuation;
        }

        const items = [];
        let total = 0;
        const delayMs = Math.max(100, Number(appSettings.chest.valueDelayMs) || 280);

        for (const drop of aggregated) {
            if (shouldStop()) break;
            const cacheKey = `${drop.name}|${drop.typeLabel || ""}`;
            let unitPrice = chestValuationCache.get(cacheKey);
            if (unitPrice === undefined) {
                try {
                    unitPrice = await fetchChestAuctionLowestPrice(drop.name);
                } catch (err) {
                    unitPrice = null;
                    log(`查价失败「${drop.name}」：${err?.message || err}`, "warn");
                }
                chestValuationCache.set(cacheKey, unitPrice);
                await sleep(delayMs);
            }

            const qty = Number(drop.quantity) || 1;
            const lineValue = unitPrice != null && Number.isFinite(unitPrice) ? unitPrice * qty : null;
            if (lineValue != null) total += lineValue;
            items.push({
                ...drop,
                unitPrice: unitPrice != null ? unitPrice : null,
                lineValue,
            });
        }

        chestLastValuation = { total, items };
        return chestLastValuation;
    }

    function formatChestValuationTag(item) {
        const rarity = item.rarity ? `<i class="r">${item.rarity}</i>` : "";
        const type = item.typeLabel ? `${item.typeLabel} ` : "";
        const qty = Number(item.quantity) || 1;
        let valueHtml = "";
        if (item.unitPrice != null && Number.isFinite(item.unitPrice)) {
            const lineValue = item.lineValue != null ? item.lineValue : item.unitPrice * qty;
            valueHtml = `<b class="v">@${item.unitPrice}${qty > 1 ? `=${lineValue}` : ""}</b>`;
        } else if (appSettings.chest.valueByAuction) {
            valueHtml = '<b class="v na">暂无市价</b>';
        }
        return `<span class="chest-loot-tag">${rarity}${type}${item.name} x${qty}${valueHtml}</span>`;
    }

    function aggregateChestDrops(records) {
        const map = new Map();
        for (const record of records) {
            for (const drop of record.drops || []) {
                const key = `${drop.name}|${drop.rarity || ""}|${drop.typeLabel || ""}`;
                const prev = map.get(key) || {
                    name: drop.name,
                    typeLabel: drop.typeLabel || "",
                    rarity: drop.rarity || "",
                    quantity: 0,
                };
                prev.quantity += Number(drop.quantity) || 1;
                map.set(key, prev);
            }
        }
        return Array.from(map.values()).sort((a, b) => {
            if (b.quantity !== a.quantity) return b.quantity - a.quantity;
            return a.name.localeCompare(b.name, "zh-CN");
        });
    }

    function renderChestLoot(records, opened, totalExp, valuation = null) {
        if (!chestLootTags || !chestLootDetail) return;
        const list = records || [];
        const aggregated = aggregateChestDrops(list);
        const val = valuation || chestLastValuation;
        const hasValuation = !!(
            appSettings.chest.valueByAuction &&
            val?.items?.length &&
            val.items.some((item) => item.unitPrice != null)
        );

        if (chestLootMeta) {
            if (!opened) {
                chestLootMeta.textContent = "";
            } else {
                const kinds = aggregated.length;
                const totalItems = aggregated.reduce((sum, item) => sum + item.quantity, 0);
                let meta = `${opened}次 · ${totalExp}EXP · ${kinds}种${totalItems}个`;
                if (hasValuation && val.total > 0) {
                    meta += ` · 估值约 ${val.total} EXP`;
                }
                chestLootMeta.textContent = meta;
            }
        }

        if (!list.length) {
            chestLootTags.innerHTML = "";
            chestLootDetail.innerHTML = '<div class="chest-loot-empty">暂无产物，点「宝箱」连开后显示</div>';
            return;
        }

        if (!aggregated.length) {
            chestLootTags.innerHTML = '<span class="chest-loot-empty">已开但未识别到掉落</span>';
        } else if (hasValuation) {
            const valMap = new Map(val.items.map((item) => [`${item.name}|${item.rarity || ""}|${item.typeLabel || ""}`, item]));
            chestLootTags.innerHTML = aggregated
                .map((item) => {
                    const key = `${item.name}|${item.rarity || ""}|${item.typeLabel || ""}`;
                    return formatChestValuationTag(valMap.get(key) || item);
                })
                .join("");
        } else {
            chestLootTags.innerHTML = aggregated
                .map((item) => {
                    const rarity = item.rarity
                        ? `<i class="r">${item.rarity}</i>`
                        : "";
                    const type = item.typeLabel ? `${item.typeLabel} ` : "";
                    return `<span class="chest-loot-tag">${rarity}${type}${item.name} x${item.quantity}</span>`;
                })
                .join("");
        }

        const valuationLine =
            hasValuation && val.total > 0
                ? `<div class="chest-loot-valuation">拍卖估值合计约 ${val.total} EXP（按匹配物品最低价）</div>`
                : "";
        chestLootDetail.innerHTML =
            valuationLine +
            list
                .slice()
                .reverse()
                .slice(0, 8)
                .map(
                    (record) =>
                        `<div class="chest-loot-line">#${record.index} -${record.cost}EXP ${formatChestDrops(record.drops)}</div>`,
                )
                .join("");
    }

    renderChestLoot([], 0, 0);

    function isChestOpenReady(btn) {
        if (!btn || btn.disabled || !isVisibleEl(btn)) return false;
        if (/开启中|揭晓中/.test(btn.textContent || "")) return false;
        return isChestIdle();
    }

    async function waitForChestOpen(beforeStats, timeout = 28000) {
        await sleep(1700);
        if (shouldStop()) return { ok: false, message: "已停止" };
        const start = Date.now();
        while (Date.now() - start < timeout) {
            if (shouldStop()) return { ok: false, message: "已停止" };
            const toast = getChestToastMessage();
            if (toast) {
                if (isDuplicateChestError(toast)) {
                    return { ok: false, message: "请求重复，请刷新页面后再试", duplicate: true };
                }
                return { ok: false, message: toast };
            }
            const stats = scrapeChestStats();
            if (stats.todayCount > beforeStats.todayCount) {
                await sleep(400);
                return { ok: true, drops: scrapeChestDrops() };
            }
            const btn = getChestOpenButton();
            if (isChestOpenReady(btn) && Date.now() - start > 5000) {
                return { ok: false, message: "开箱未完成，已停止避免重复点击" };
            }
            await sleep(220);
        }
        return { ok: false, message: "等待开箱结果超时" };
    }

    async function openChestOnce(delayMs) {
        if (shouldStop()) return { ok: false, message: "已停止" };
        const before = scrapeChestStats();
        if (before.nextCost > before.availableExp) {
            return { ok: false, message: `经验不足（需 ${before.nextCost}，可用 ${before.availableExp}）` };
        }
        const btn = getChestOpenButton();
        if (!isChestOpenReady(btn)) {
            return { ok: false, message: "开启按钮不可用，请等待动画结束" };
        }
        safeClick(btn);
        const result = await waitForChestOpen(before);
        if (!result.ok) return result;
        if (shouldStop()) {
            return { ok: true, drops: result.drops, cost: before.nextCost, stopped: true };
        }
        await sleep(delayMs);
        return { ok: true, drops: result.drops, cost: before.nextCost };
    }

    async function executeCollectionChest() {
        if (!(await gotoQpetHome())) return;
        if (!clickSidebarItemAny("宝箱")) {
            log("未找到「更多 → 宝箱」入口，尝试直达页面", "warn");
            location.assign(`${location.origin}/qpet/collection-chest`);
            await sleep(2000);
        } else {
            await sleep(1200);
        }
        if (shouldStop()) return;

        if (!(await waitForEl(".collection-chest-page"))) {
            log("未能进入典藏宝箱页", "err");
            return;
        }

        const openCount = Number(appSettings.chest.openCount) || 0;
        const delayMs = Math.max(1500, Number(appSettings.chest.delayMs) || 3200);
        const untilEmpty = openCount <= 0;
        const targetCount = untilEmpty ? Infinity : Math.max(1, openCount);
        const stats = scrapeChestStats();
        log(`今日 ${stats.todayCount} 次 · 下次 ${stats.nextCost || "免费"} EXP · 可用 ${stats.availableExp}`, "ok");

        if (stats.nextCost > stats.availableExp) {
            log(`经验不足，无法开箱（需 ${stats.nextCost}）`, "err");
            return;
        }

        let opened = 0;
        let totalExp = 0;
        chestSessionRecords = [];
        chestValuationCache = new Map();
        chestLastValuation = { total: 0, items: [] };
        renderChestLoot(chestSessionRecords, 0, 0);
        const summary = untilEmpty ? "连开到经验不足" : `连开 ${targetCount} 次`;
        log(`开始${summary}`, "ok");

        while (opened < targetCount) {
            if (shouldStop()) return;
            log(`第 ${opened + 1} 次开启…`, "ok");
            const outcome = await openChestOnce(delayMs);
            if (!outcome.ok) {
                log(outcome.message, "err");
                break;
            }
            opened += 1;
            totalExp += Number(outcome.cost) || 0;
            chestSessionRecords.push({
                index: opened,
                cost: outcome.cost || 0,
                drops: outcome.drops || [],
            });
            renderChestLoot(chestSessionRecords, opened, totalExp);
            log(`#${opened}：${formatChestDrops(outcome.drops)}`, "ok");
            if (outcome.stopped) break;
            const next = scrapeChestStats();
            if (next.nextCost > next.availableExp) {
                log("经验已不足，停止连开", "warn");
                break;
            }
        }

        renderChestLoot(chestSessionRecords, opened, totalExp);
        const aggregated = aggregateChestDrops(chestSessionRecords);
        if (aggregated.length) {
            log(`产物汇总：${formatChestDrops(aggregated)}`, "ok");
        }

        if (aggregated.length && appSettings.chest.valueByAuction) {
            log("正在按拍卖行最低价估值…", "ok");
            const valuation = await valueChestAggregatedDrops(aggregated);
            renderChestLoot(chestSessionRecords, opened, totalExp, valuation);
            const priced = valuation.items.filter((item) => item.unitPrice != null);
            if (priced.length) {
                const parts = priced.map((item) => {
                    const qty = Number(item.quantity) || 1;
                    const lineValue = item.lineValue != null ? item.lineValue : item.unitPrice * qty;
                    return `${item.name}x${qty}@${item.unitPrice}=${lineValue}`;
                });
                log(`估值明细：${parts.join("、")}`, "ok");
                if (valuation.total > 0) {
                    log(`拍卖估值合计约 ${valuation.total} EXP`, "ok");
                }
            } else {
                log("未查到可估值的拍卖最低价", "warn");
            }
        }

        log(`连开结束：${opened} 次，消耗约 ${totalExp} EXP`, "ok");
    }

    function loadDungeonStaminaLedger() {
        try {
            const raw = sessionStorage.getItem(DUNGEON_STAMINA_LEDGER_KEY);
            if (raw) return JSON.parse(raw);
        } catch {
            /* ignore */
        }
        return { value: null, updatedAt: 0, lastApiSyncAt: 0, lastApiValue: null };
    }

    function persistDungeonStaminaLedger() {
        sessionStorage.setItem(DUNGEON_STAMINA_LEDGER_KEY, JSON.stringify(dungeonStaminaLedger));
    }

    function getDungeonStaminaLedgerValue() {
        const value = dungeonStaminaLedger?.value;
        return value == null || !Number.isFinite(Number(value)) ? null : Number(value);
    }

    function setDungeonStaminaLedgerValue(value, source = "manual") {
        const num = Number(value);
        if (!Number.isFinite(num) || num < 0) return null;
        const rounded = Math.round(num);
        dungeonStaminaLedger.value = rounded;
        dungeonStaminaLedger.updatedAt = Date.now();
        dungeonStaminaLedger.source = source;
        dungeonStaminaCache = { at: Date.now(), value: rounded };
        persistDungeonStaminaLedger();
        return rounded;
    }

    function adjustDungeonStaminaLedger(delta, source = "adjust") {
        const base = getDungeonStaminaLedgerValue();
        if (base == null) return null;
        return setDungeonStaminaLedgerValue(Math.max(0, base + (Number(delta) || 0)), source);
    }

    function reconcileDungeonStaminaLedger(apiValue, { force = false } = {}) {
        const api = Number(apiValue);
        if (!Number.isFinite(api)) return getDungeonStaminaLedgerValue();

        const threshold = Math.max(1, Number(appSettings.dungeon.ledgerDriftThreshold) || 5);
        const reconcileMs = Math.max(5000, Number(appSettings.dungeon.ledgerReconcileMs) || 60000);
        const ledger = getDungeonStaminaLedgerValue();
        const now = Date.now();
        const drift = ledger == null ? Infinity : Math.abs(ledger - api);
        const apiStale = now - Number(dungeonStaminaLedger.lastApiSyncAt || 0) > reconcileMs;

        if (force || ledger == null || drift > threshold || apiStale) {
            dungeonStaminaLedger.value = api;
            dungeonStaminaLedger.updatedAt = now;
            dungeonStaminaLedger.lastApiSyncAt = now;
            dungeonStaminaLedger.lastApiValue = api;
            dungeonStaminaCache = { at: now, value: api };
            persistDungeonStaminaLedger();
            return api;
        }

        dungeonStaminaCache = { at: now, value: ledger };
        return ledger;
    }

    function applyDungeonStaminaLedgerFromCharacter(character, source = "api") {
        const stamina = Number(character?.stamina);
        if (!Number.isFinite(stamina)) return getDungeonStaminaLedgerValue();
        return setDungeonStaminaLedgerValue(stamina, source);
    }

    async function ensureDungeonStaminaLedgerBootstrapped(force = false) {
        if (!force && getDungeonStaminaLedgerValue() != null) return getDungeonStaminaLedgerValue();
        try {
            const character = await territoryFetchCharacter();
            return reconcileDungeonStaminaLedger(Number(character?.stamina || 0), { force: true });
        } catch {
            const dom = readSupplyStaminaFromDom();
            if (dom > 0) return setDungeonStaminaLedgerValue(dom, "dom-bootstrap");
            return null;
        }
    }

    function readSupplyStaminaText() {
        const text = getEl(".supply-stamina-info")?.textContent || "";
        const collapsed = getEl(".supply-toggle-stamina")?.textContent || "";
        return `${text} ${collapsed}`.trim();
    }

    function readSupplyStaminaFromDom() {
        const combined = readSupplyStaminaText();
        let match = combined.match(/(\d+)\s*\/\s*(\d+)/);
        if (match) return Number(match[1]);
        match = combined.match(/当前\s*(\d+)/);
        if (match) return Number(match[1]);
        const wapInfo = getEl(".wap-info")?.textContent || "";
        match = wapInfo.match(/体力[：:]\s*(\d+)/);
        if (match) return Number(match[1]);
        match = document.body.textContent.match(/当前\s*(\d+)\s*[,，]?\s*需要\s*(\d+)/);
        if (match) return Number(match[1]);
        return 0;
    }

    function readSupplyStaminaCapFromDom() {
        const combined = readSupplyStaminaText();
        let match = combined.match(/(\d+)\s*\/\s*(\d+)/);
        if (match) {
            const current = Number(match[1]);
            const second = Number(match[2]);
            if (Number.isFinite(second) && second > 0 && second >= current && second <= 200) {
                return second;
            }
        }
        match = combined.match(/上限\s*(\d+)/);
        if (match) return Number(match[1]);
        return 100;
    }

    function readSupplyRequiredFromDom() {
        const combined = readSupplyStaminaText();
        let match = combined.match(/消耗(\d+)体力/);
        if (match) return Number(match[1]);
        match = combined.match(/需要\s*(\d+)/);
        if (match) return Number(match[1]);
        match = document.body.textContent.match(/当前\s*(\d+)\s*[,，]?\s*需要\s*(\d+)/);
        if (match) return Number(match[2]);
        return 0;
    }

    function readSupplyStamina() {
        const dom = readSupplyStaminaFromDom();
        const ledger = getDungeonStaminaLedgerValue();
        if (dom > 0 && ledger != null) return Math.min(dom, ledger);
        if (dom > 0) return dom;
        if (ledger != null) return ledger;
        if (
            Date.now() - dungeonStaminaCache.at < 15000 &&
            dungeonStaminaCache.value !== null
        ) {
            return dungeonStaminaCache.value;
        }
        return 0;
    }

    async function syncDungeonStaminaFromApi(force = false) {
        if (
            !force &&
            Date.now() - dungeonStaminaCache.at < 2000 &&
            dungeonStaminaCache.value !== null &&
            getDungeonStaminaLedgerValue() != null
        ) {
            return getDungeonStaminaLedgerValue();
        }
        if (dungeonStaminaApiBusy) {
            return getDungeonStaminaLedgerValue() ?? dungeonStaminaCache.value ?? readSupplyStaminaFromDom();
        }
        dungeonStaminaApiBusy = true;
        try {
            const character = await territoryFetchCharacter();
            const stamina = Number(character?.stamina || 0);
            return reconcileDungeonStaminaLedger(stamina, { force });
        } catch {
            const dom = readSupplyStaminaFromDom();
            const ledger = getDungeonStaminaLedgerValue();
            if (dom > 0 && ledger != null) return Math.min(dom, ledger);
            if (dom > 0) return setDungeonStaminaLedgerValue(dom, "dom-fallback") ?? dom;
            if (ledger != null) return ledger;
            return 0;
        } finally {
            dungeonStaminaApiBusy = false;
        }
    }

    async function readTeamDungeonStaminaEffective(force = false, afterBattle = false) {
        const dom = readSupplyStaminaFromDom();
        const ledger = getDungeonStaminaLedgerValue();
        const reconcileMs = Math.max(5000, Number(appSettings.dungeon.ledgerReconcileMs) || 60000);
        const ledgerFresh =
            ledger != null && Date.now() - Number(dungeonStaminaLedger.updatedAt || 0) < reconcileMs;

        let api = null;
        if (force || !ledgerFresh || ledger == null) {
            api = await syncDungeonStaminaFromApi(force);
        }

        const candidates = [];
        if (ledger != null) candidates.push(ledger);
        if (dom > 0) candidates.push(dom);
        if (api != null && Number.isFinite(api) && api > 0) candidates.push(api);
        if (!candidates.length) return 0;

        if (afterBattle) return Math.min(...candidates);
        if (ledgerFresh && ledger != null) {
            return Math.min(...candidates);
        }
        return Math.min(...candidates);
    }

    async function readTeamDungeonStaminaConservative(force = false, afterBattle = false) {
        return readTeamDungeonStaminaEffective(force, afterBattle);
    }

    async function recordDungeonBattleStaminaSpent() {
        if (!dungeonHosting) return;
        const cost = await resolveDungeonRequiredStamina();
        if (!cost) return;
        if (getDungeonStaminaLedgerValue() == null) {
            await ensureDungeonStaminaLedgerBootstrapped(true);
        }
        const after = adjustDungeonStaminaLedger(-cost, "battle");
        if (after != null) log(`体力账本 -${cost} → ${after}`, "ok");
    }

    function syncDungeonStaminaLedgerFromDom(source = "dom") {
        const dom = readSupplyStaminaFromDom();
        if (dom > 0) return setDungeonStaminaLedgerValue(dom, source);
        return getDungeonStaminaLedgerValue();
    }

    function refreshSupplyStaminaDisplay() {
        syncDungeonStaminaLedgerFromDom("dom-refresh");
        return Promise.resolve();
    }

    function hasTeamDungeonInsufficientStaminaHint() {
        const text = document.body.textContent || "";
        return /体力不足|体力不够|体力耗尽/.test(text);
    }

    function readTeamDungeonStaminaFromPage(source = "dom") {
        return syncDungeonStaminaLedgerFromDom(source) ?? readSupplyStaminaFromDom();
    }

    function scheduleDungeonPostBattleRefill() {
        if (!dungeonHosting) return;
        clearTimeout(dungeonPostBattleRefillTimer);
        recordDungeonBattleStaminaSpent().catch(() => {});
        dungeonPostBattleRefillTimer = window.setTimeout(() => {
            maybeRefillTeamDungeonStamina({ afterBattle: true }).catch(() => {});
        }, 900);
    }

    function isTeamDungeonHosting() {
        return dungeonHosting || abyssHosting;
    }

    function findButtonBySpanText(text, selector = "button") {
        for (const btn of document.querySelectorAll(selector)) {
            const span = btn.querySelector("span");
            if (span && String(span.textContent || "").trim() === text) return btn;
        }
        return null;
    }

    function isDungeonPage() {
        return /\/qpet\/dungeon\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    async function gotoDungeonPage(pendingKey = DUNGEON_PENDING_KEY) {
        if (isDungeonPage() && (getEl(".dungeon-card") || getEl(".dungeon-mode-tabs"))) {
            return true;
        }

        const onQpet = /\/qpet\//.test(location.pathname);
        if (!onQpet) {
            if (!(await gotoQpetHome())) return false;
        } else if (!getEl(".qpet-sidebar")) {
            await sleep(800);
        }

        if (isDungeonPage()) {
            return !!(await waitForEl(".dungeon-card, .dungeon-mode-tabs", 10000));
        }

        if (clickSidebarItemAny("秘境")) {
            await sleep(1200);
            if (await waitForEl(".dungeon-card, .dungeon-mode-tabs", 12000)) return true;
        }

        log("正在直达秘境页…", "warn");
        sessionStorage.setItem(pendingKey, "1");
        location.assign(`${location.origin}/qpet/dungeon`);
        return false;
    }

    async function ensureTeamDungeonTab() {
        const teamTab = [...(getEl(".dungeon-mode-tab", true) || [])].find((tab) =>
            /组队/.test(tab.textContent || ""),
        );
        if (teamTab) safeClick(teamTab);
        await sleep(500);
    }

    function isAbyssRoomHost() {
        return !!document.querySelector("div.room-controls");
    }

    function updateAbyssBtnLabel() {
        if (!abyssHosting) {
            abyssBtn.textContent = "深渊";
            return;
        }
        abyssBtn.textContent = isAbyssRoomHost() ? "深渊·房主" : "深渊·队员";
    }

    async function abyssHostingTick() {
        if (!abyssHosting || !isDungeonPage()) return;
        if (isAbyssRoomHost()) runDungeonHostLoop();
        else runDungeonMemberLoop();
        updateAbyssBtnLabel();
    }

    function startAbyssHosting() {
        if (abyssIntervalId) clearInterval(abyssIntervalId);
        abyssIntervalId = window.setInterval(async () => {
            if (!abyssHosting || abyssTickRunning) return;
            abyssTickRunning = true;
            try {
                await abyssHostingTick();
            } catch (err) {
                log(`深渊托管异常：${err?.message || err}`, "err");
            } finally {
                abyssTickRunning = false;
            }
        }, appSettings.abyss.loopMs);
    }

    function stopAbyssLoop() {
        if (abyssIntervalId) {
            clearInterval(abyssIntervalId);
            abyssIntervalId = null;
        }
    }

    function stopAbyssHosting(message) {
        if (!abyssHosting) return;
        clearTimeout(dungeonPostBattleRefillTimer);
        dungeonPostBattleRefillTimer = 0;
        stopAbyssLoop();
        setAbyssUi(false);
        if (message) log(message, "warn");
    }

    async function toggleAbyssHosting() {
        if (taskRunning) {
            log("请先停止当前任务", "warn");
            return;
        }
        if (abyssHosting) {
            sessionStorage.removeItem(ABYSS_PENDING_KEY);
            stopAbyssHosting("深渊托管已关闭");
            return;
        }
        setAbyssUi(true);
        log("深渊托管已激活", "ok");

        if (!isDungeonPage() || !getEl(".dungeon-mode-tabs, .team-dungeon-section")) {
            log("正在跳转组队秘境…", "ok");
            abyssBtn.disabled = true;
            try {
                const ok = await gotoDungeonPage(ABYSS_PENDING_KEY);
                if (!ok) return;
                await sleep(600);
                await ensureTeamDungeonTab();
            } finally {
                refreshToggleUi();
            }
        } else {
            await ensureTeamDungeonTab();
        }
        startAbyssHosting();
        abyssHostingTick();
    }

    abyssBtn.onclick = () => {
        toggleAbyssHosting();
    };

    function buildDungeonStaminaMap() {
        const now = Date.now();
        if (now - dungeonStaminaMapCache.at < 5000 && Object.keys(dungeonStaminaMapCache.map).length) {
            return dungeonStaminaMapCache.map;
        }
        const map = {};
        document.querySelectorAll(".dungeon-card").forEach((card) => {
            const name = card.querySelector(".dungeon-name")?.textContent?.trim();
            const meta = card.querySelector(".dungeon-meta")?.textContent || "";
            const m = meta.match(/消耗(\d+)体力/);
            if (name && m) map[name] = Number(m[1]);
        });
        dungeonStaminaMapCache = { at: now, map };
        return map;
    }

    function matchDungeonCostByName(text, map) {
        if (!text) return 0;
        const normalized = text.replace(/秘境$/g, "").trim();
        for (const [name, cost] of Object.entries(map)) {
            const shortName = name.replace(/秘境$/g, "").trim();
            if (text.includes(name) || name.includes(normalized) || normalized.includes(shortName)) {
                return cost;
            }
        }
        return 0;
    }

    function collectDungeonRequiredStaminaCandidates() {
        const candidates = [];
        const push = (value) => {
            const n = Number(value);
            if (n > 0) candidates.push(n);
        };

        const roomRoot =
            document.querySelector(".room-main") ||
            document.querySelector(".room-content") ||
            document.querySelector(".room-info");
        if (roomRoot) {
            const inline = roomRoot.textContent.match(/消耗(\d+)体力/);
            if (inline) push(inline[1]);
            const title = document.querySelector(".room-title")?.textContent?.trim();
            push(matchDungeonCostByName(title, buildDungeonStaminaMap()));
        }

        const activeCard = document.querySelector(".dungeon-card:not(.locked)");
        if (activeCard) {
            const meta = activeCard.querySelector(".dungeon-meta")?.textContent || "";
            const m = meta.match(/消耗(\d+)体力/);
            if (m) push(m[1]);
        }

        const teamCounts = document.querySelector(".team-dungeon-remaining-list");
        if (teamCounts) {
            const highlighted = teamCounts.querySelector(
                ".team-dungeon-count:not(.locked):not(.exhausted)",
            );
            if (highlighted) {
                push(matchDungeonCostByName(highlighted.textContent, buildDungeonStaminaMap()));
            }
        }

        push(readSupplyRequiredFromDom());

        const roomHtml =
            document.querySelector(".room-view, .room-main, .room-content")?.innerHTML || "";
        for (const [key, cost] of Object.entries(DUNGEON_STAMINA_FALLBACK)) {
            if (roomHtml.includes(key)) push(cost);
        }
        const titleText = document.querySelector(".room-title")?.textContent || "";
        for (const [tier, cost] of Object.entries(DUNGEON_TIER_CN_FALLBACK)) {
            if (titleText.includes(tier)) push(cost);
        }

        return candidates;
    }

    function getDungeonRequiredStamina() {
        const candidates = collectDungeonRequiredStaminaCandidates();
        if (candidates.length) return Math.max(...candidates);
        return 20;
    }

    async function resolveDungeonRequiredStamina() {
        const domRequired = getDungeonRequiredStamina();
        const candidates = collectDungeonRequiredStaminaCandidates();
        try {
            const resp = await territoryRequestJson("GET", "/qpet/dungeon/status");
            const dungeons = resp?.data?.dungeons || resp?.dungeons || [];
            const title = document.querySelector(".room-title")?.textContent?.trim() || "";
            const roomHtml =
                document.querySelector(".room-view, .room-main, .room-content")?.innerHTML || "";

            for (const dungeon of dungeons) {
                const cost = Number(dungeon?.staminaCost);
                if (!cost) continue;
                const name = String(dungeon?.name || "").trim();
                const key = String(dungeon?.key || "");
                if (title && name && (title.includes(name) || name.includes(title.replace(/秘境$/g, "")))) {
                    candidates.push(cost);
                    continue;
                }
                if (key && (roomHtml.includes(key) || title.includes(key))) {
                    candidates.push(cost);
                }
            }
        } catch {
            /* DOM 解析已足够时忽略 API 失败 */
        }
        if (candidates.length) return Math.max(...candidates);
        return domRequired;
    }

    function isDungeonRoomHost() {
        if (document.querySelector("div.room-controls")) return true;
        if (!document.querySelector(".room-view, .room-main, .room-content")) return false;
        return !!findButtonBySpanText("开始游戏", "button.el-button.el-button--large");
    }

    function isInDungeonTeamContext() {
        return (
            isDungeonRoomHost() ||
            !!document.querySelector("div.player-item") ||
            !!document.querySelector(".room-view")
        );
    }

    function shouldAbortTeamDungeon() {
        return !isTeamDungeonHosting() || shouldStop();
    }

    function getTeamDungeonCountElements() {
        return [...document.querySelectorAll(".team-dungeon-remaining-list .team-dungeon-count")];
    }

    function getActiveTeamDungeonCountElement() {
        const items = getTeamDungeonCountElements();
        return (
            items.find(
                (el) =>
                    el.classList.contains("active") ||
                    el.classList.contains("selected") ||
                    el.classList.contains("current") ||
                    el.classList.contains("is-active"),
            ) ||
            items.find((el) => !el.classList.contains("locked") && !el.classList.contains("exhausted")) ||
            null
        );
    }

    function resolveCurrentDungeonKeyFromDom() {
        const tierToKey = {
            青铜: "bronze",
            白银: "silver",
            黄金: "gold",
            铂金: "platinum",
            钻石: "diamond",
            大师: "master",
            传说: "legend",
        };
        const text =
            getActiveTeamDungeonCountElement()?.textContent?.trim() ||
            document.querySelector(".room-title")?.textContent?.trim() ||
            "";
        for (const [tier, key] of Object.entries(tierToKey)) {
            if (text.includes(tier)) return key;
        }
        for (const key of Object.keys(DUNGEON_STAMINA_FALLBACK)) {
            if (text.includes(key)) return key;
        }
        return null;
    }

    function isCurrentTeamDungeonExhaustedDom() {
        const items = getTeamDungeonCountElements();
        if (!items.length) return false;
        const active = getActiveTeamDungeonCountElement();
        if (active?.classList.contains("exhausted")) return true;
        const playable = items.filter((el) => !el.classList.contains("locked"));
        return playable.length > 0 && playable.every((el) => el.classList.contains("exhausted"));
    }

    async function isCurrentDungeonRunsExhausted() {
        if (isCurrentTeamDungeonExhaustedDom()) return true;
        try {
            const resp = await territoryRequestJson("GET", "/qpet/dungeon/status");
            const dungeons = resp?.data?.dungeons || resp?.dungeons || [];
            const currentKey = resolveCurrentDungeonKeyFromDom();
            if (!currentKey) return false;
            const current = dungeons.find((dungeon) => dungeon.key === currentKey);
            if (!current) return false;
            if (current.ticketCost) {
                return Number(current.ticketCount || 0) < Number(current.ticketCost || 1);
            }
            return Number(current.dailyRemaining || 0) <= 0;
        } catch {
            return false;
        }
    }

    function matchTeamDungeonDomToApi(el, dungeons) {
        const text = (el?.textContent || "").replace(/\s+/g, " ").trim();
        if (!text || !dungeons?.length) return null;

        let best = null;
        let bestLen = 0;
        for (const dungeon of dungeons) {
            const name = String(dungeon?.name || "").trim();
            const short = name.replace(/秘境$/g, "").trim();
            for (const token of [name, short].filter(Boolean)) {
                if (token && text.includes(token) && token.length > bestLen) {
                    best = dungeon;
                    bestLen = token.length;
                }
            }
        }
        if (best) return best;

        for (const tier of Object.keys(DUNGEON_TIER_CN_FALLBACK)) {
            if (text.includes(tier)) {
                return dungeons.find((dungeon) => String(dungeon?.name || "").includes(tier)) || null;
            }
        }
        for (const key of TEAM_DUNGEON_KEY_ORDER) {
            if (text.includes(key)) {
                return dungeons.find((dungeon) => dungeon?.key === key) || null;
            }
        }
        return null;
    }

    function getTeamDungeonTierRankFromText(text) {
        const normalized = String(text || "").replace(/\s+/g, " ").trim();
        if (!normalized) return -1;
        for (let i = TEAM_DUNGEON_KEY_ORDER.length - 1; i >= 0; i -= 1) {
            if (normalized.includes(TEAM_DUNGEON_KEY_ORDER[i])) return i;
        }
        const tiers = Object.keys(DUNGEON_TIER_CN_FALLBACK);
        for (let i = tiers.length - 1; i >= 0; i -= 1) {
            if (normalized.includes(tiers[i])) return i;
        }
        return -1;
    }

    function getTeamDungeonDifficultyRank(dungeon, el, domIndex = 0) {
        if (dungeon?.key) {
            const keyIdx = TEAM_DUNGEON_KEY_ORDER.indexOf(String(dungeon.key));
            if (keyIdx >= 0) return keyIdx;
        }

        const textRank = getTeamDungeonTierRankFromText(dungeon?.name || el?.textContent || "");
        if (textRank >= 0) return textRank;

        const cost = Number(dungeon?.staminaCost);
        if (Number.isFinite(cost) && cost > 0) {
            let best = 0;
            for (let i = 0; i < TEAM_DUNGEON_KEY_ORDER.length; i += 1) {
                if (cost >= DUNGEON_STAMINA_FALLBACK[TEAM_DUNGEON_KEY_ORDER[i]]) best = i;
            }
            return best;
        }

        return domIndex;
    }

    function isTeamDungeonElementPlayable(el, dungeon) {
        if (!el || el.classList.contains("locked")) return false;
        if (dungeon) {
            if (dungeon.unlocked === false) return false;
            if (dungeon.ticketCost) {
                return Number(dungeon.ticketCount || 0) >= Number(dungeon.ticketCost || 1);
            }
            return Number(dungeon.dailyRemaining || 0) > 0;
        }
        return !el.classList.contains("exhausted");
    }

    async function switchToNextTeamDungeon() {
        if (!isDungeonRoomHost()) return false;
        const items = getTeamDungeonCountElements();
        if (!items.length) return false;

        let dungeons = [];
        try {
            const resp = await territoryRequestJson("GET", "/qpet/dungeon/status");
            dungeons = resp?.data?.dungeons || resp?.dungeons || [];
        } catch {
            /* 仅用 DOM 判断 */
        }

        const candidates = [];
        for (let index = 0; index < items.length; index += 1) {
            const el = items[index];
            const dungeon = matchTeamDungeonDomToApi(el, dungeons);
            if (!isTeamDungeonElementPlayable(el, dungeon)) continue;
            candidates.push({
                el,
                dungeon,
                rank: getTeamDungeonDifficultyRank(dungeon, el, index),
                index,
            });
        }
        if (!candidates.length) return false;

        candidates.sort((a, b) => b.rank - a.rank || b.index - a.index);
        const target = candidates[0];
        const active = getActiveTeamDungeonCountElement();
        if (
            active &&
            target.el === active &&
            !active.classList.contains("exhausted") &&
            isTeamDungeonElementPlayable(active, matchTeamDungeonDomToApi(active, dungeons))
        ) {
            return false;
        }

        safeClick(target.el);
        const label =
            target.dungeon?.name ||
            target.el.textContent?.trim() ||
            "最高难度副本";
        log(`切换副本：${label}（优先最高难度且有次数）`, "ok");
        await sleep(900);
        dungeonStaminaMapCache = { at: 0, map: {} };
        return true;
    }

    async function maybeHandleDungeonExhaustedRotation() {
        if (!dungeonHosting || dungeonSwitchBusy || !appSettings.dungeon.autoSwitchDungeon) return false;
        if (!(await isCurrentDungeonRunsExhausted())) return false;

        dungeonSwitchBusy = true;
        try {
            const activeName = getActiveTeamDungeonCountElement()?.textContent?.trim() || "当前副本";
            log(`「${activeName}」次数已尽`, "warn");

            if (appSettings.dungeon.autoStamina) {
                const cap = readSupplyStaminaCapFromDom();
                const storageTarget = Math.min(
                    cap,
                    Math.max(1, Number(appSettings.dungeon.storageStaminaTarget) || 100),
                );
                const stamina = await readTeamDungeonStaminaConservative(true);
                if (stamina < storageTarget) {
                    log(`储备体力至 ${storageTarget}（当前 ${stamina}）`, "ok");
                    await usePower(storageTarget, shouldAbortTeamDungeon);
                    await refreshSupplyStaminaDisplay();
                }
            }

            if (!isDungeonRoomHost()) {
                const now = Date.now();
                if (now - dungeonMemberSwitchWarnAt > 8000) {
                    dungeonMemberSwitchWarnAt = now;
                    log("当前为队员，切换副本需由房主操作", "warn");
                }
                return false;
            }

            const switched = await switchToNextTeamDungeon();
            if (!switched) {
                log("所有组队副本次数已尽，无法继续切换", "warn");
                stopDungeonHosting("组队副本次数均已用尽");
            }
            return true;
        } finally {
            dungeonSwitchBusy = false;
        }
    }

    async function maybeRefillTeamDungeonStamina({ afterBattle = false, target = null } = {}) {
        if (dungeonRefillBusy || !dungeonHosting || !appSettings.dungeon.autoStamina) return;
        const required = Number(target) || (await resolveDungeonRequiredStamina());
        if (!required) return;

        dungeonRefillBusy = true;
        try {
            let stamina = await readTeamDungeonStaminaConservative(!!afterBattle, afterBattle);
            const needRefill =
                stamina < required || (!afterBattle && hasTeamDungeonInsufficientStaminaHint());
            if (!needRefill) {
                if (afterBattle) await refreshSupplyStaminaDisplay();
                return;
            }
            const prefix = afterBattle ? "战后补体力" : "战前补体力";
            log(`${prefix} ${stamina}/${required}`, "warn");
            const ok = await usePower(required, shouldAbortTeamDungeon);
            if (ok) await refreshSupplyStaminaDisplay();
        } catch (err) {
            log(err?.message || "秘境补体力失败", "err");
        } finally {
            dungeonRefillBusy = false;
        }
    }

    function runDungeonHostLoop() {
        const returnBtn = findButtonBySpanText("返回房间", "button.el-button.el-button--primary");
        if (returnBtn) {
            returnBtn.click();
            scheduleDungeonPostBattleRefill();
            return;
        }
        const skipBtn = document.querySelector("button.playing-skip-btn.secondary");
        if (skipBtn) {
            skipBtn.click();
            return;
        }
        const startBtn = findButtonBySpanText("开始游戏", "button.el-button.el-button--large");
        if (startBtn) startBtn.click();
    }

    function runDungeonMemberLoop() {
        const returnBtn = findButtonBySpanText("返回房间", "button.el-button.el-button--primary");
        if (returnBtn) {
            returnBtn.click();
            scheduleDungeonPostBattleRefill();
            return;
        }
        const skipBtn = document.querySelector("button.playing-skip-btn.secondary");
        if (skipBtn) skipBtn.click();
        if (document.querySelector("span.status-badge.unready")) {
            const me = document.querySelector("div.player-item.is-me.clickable");
            if (me) me.click();
        }
    }

    function updateDungeonBtnLabel() {
        if (!dungeonHosting) {
            dungeonBtn.textContent = "秘境";
            return;
        }
        const role = isDungeonRoomHost() ? "房主" : "队员";
        const need = getDungeonRequiredStamina();
        const ledger = getDungeonStaminaLedgerValue();
        const dom = readSupplyStaminaFromDom();
        let stamina = 0;
        if (ledger != null && dom > 0) stamina = Math.min(ledger, dom);
        else if (ledger != null) stamina = ledger;
        else if (dom > 0) stamina = dom;
        else if (
            Date.now() - dungeonStaminaCache.at < 15000 &&
            dungeonStaminaCache.value !== null
        ) {
            stamina = dungeonStaminaCache.value;
        }
        const hint = stamina > 0 ? ` ${stamina}/${need}` : "";
        dungeonBtn.textContent = `秘境·${role}${hint}`;
    }

    async function dungeonHostingTick() {
        if (!dungeonHosting || !isDungeonPage()) return;

        if (await maybeHandleDungeonExhaustedRotation()) {
            updateDungeonBtnLabel();
            return;
        }

        if (isInDungeonTeamContext()) {
            await maybeRefillTeamDungeonStamina();
        }

        if (isDungeonRoomHost()) runDungeonHostLoop();
        else runDungeonMemberLoop();
        updateDungeonBtnLabel();
    }

    function startDungeonHosting() {
        if (dungeonIntervalId) clearInterval(dungeonIntervalId);
        dungeonIntervalId = window.setInterval(async () => {
            if (!dungeonHosting || dungeonTickRunning) return;
            dungeonTickRunning = true;
            try {
                await dungeonHostingTick();
            } catch (err) {
                log(`秘境托管异常：${err?.message || err}`, "err");
            } finally {
                dungeonTickRunning = false;
            }
        }, appSettings.dungeon.loopMs);
    }

    function stopDungeonLoop() {
        if (dungeonIntervalId) {
            clearInterval(dungeonIntervalId);
            dungeonIntervalId = null;
        }
    }

    function stopDungeonHosting(message) {
        if (!dungeonHosting) return;
        clearTimeout(dungeonPostBattleRefillTimer);
        dungeonPostBattleRefillTimer = 0;
        stopDungeonLoop();
        setDungeonUi(false);
        if (message) log(message, "warn");
    }

    async function toggleDungeonHosting() {
        if (taskRunning) {
            log("请先停止当前任务", "warn");
            return;
        }
        if (dungeonHosting) {
            sessionStorage.removeItem(DUNGEON_PENDING_KEY);
            stopDungeonHosting("秘境托管已关闭");
            return;
        }
        setDungeonUi(true);
        log("秘境托管已激活", "ok");

        if (!isDungeonPage() || !getEl(".dungeon-mode-tabs, .team-dungeon-section")) {
            log("正在跳转组队秘境…", "ok");
            dungeonBtn.disabled = true;
            try {
                const ok = await gotoDungeonPage(DUNGEON_PENDING_KEY);
                if (!ok) return;
                await sleep(600);
                await ensureTeamDungeonTab();
            } finally {
                refreshToggleUi();
            }
        } else {
            await ensureTeamDungeonTab();
        }
        await ensureDungeonStaminaLedgerBootstrapped();
        startDungeonHosting();
        dungeonHostingTick();
    }

    dungeonBtn.onclick = () => {
        toggleDungeonHosting();
    };

    function isTerritoryPage() {
        return /\/qpet\/territory\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    async function gotoTerritoryPage() {
        if (isTerritoryPage() && getEl(".terr-map-list")) return true;

        const onQpet = /\/qpet\//.test(location.pathname);
        if (!onQpet) {
            if (!(await gotoQpetHome())) return false;
        } else if (!getEl(".qpet-sidebar")) {
            await sleep(800);
        }

        if (isTerritoryPage()) {
            return !!(await waitForEl(".terr-map-list", 10000));
        }

        const clicked =
            clickTerritoryNavItem();
        if (clicked) {
            await sleep(1200);
            if (await waitForEl(".terr-map-list", 12000)) return true;
        }

        log("正在直达抢地盘页…", "warn");
        sessionStorage.setItem(TERRITORY_PENDING_KEY, "1");
        location.assign(`${location.origin}/qpet/territory`);
        return false;
    }

    function getTerritoryToken() {
        let raw = localStorage.getItem("user_token") || "";
        try {
            const parsed = JSON.parse(raw);
            if (typeof parsed === "string") raw = parsed;
            else if (parsed && typeof parsed === "object") {
                raw = parsed.token || parsed.accessToken || parsed.access_token || parsed.user_token || "";
            }
        } catch {
            /* plain string */
        }
        return String(raw).replace(/^Bearer\s+/i, "").trim();
    }

    function isUserLoggedIn() {
        return !!getTerritoryToken();
    }

    function openTerritorySigningDb() {
        return new Promise((resolve) => {
            const req = indexedDB.open("SigningKeyDB");
            req.onsuccess = () => resolve(req.result);
            req.onerror = () => resolve(null);
            req.onblocked = () => resolve(null);
        });
    }

    async function getTerritorySigningKey() {
        const db = await openTerritorySigningDb();
        if (!db) return null;
        try {
            return await new Promise((resolve) => {
                const tx = db.transaction("keys", "readonly");
                const req = tx.objectStore("keys").get("signing_private_key");
                req.onsuccess = () => resolve(req.result || null);
                req.onerror = () => resolve(null);
            });
        } finally {
            db.close();
        }
    }

    function territoryBufferToBase64Url(buffer) {
        const bytes = new Uint8Array(buffer);
        let text = "";
        for (const byte of bytes) text += String.fromCharCode(byte);
        return btoa(text).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
    }

    function territoryCreateNonce(length = 16) {
        const bytes = new Uint8Array(length);
        crypto.getRandomValues(bytes);
        return Array.from(bytes, (byte) => byte.toString(36)).join("").slice(0, length);
    }

    function territoryCollectSignParams(url, body) {
        let path = url;
        const params = {};
        try {
            const parsed = new URL(url);
            path = parsed.pathname;
            parsed.searchParams.forEach((value, key) => {
                params[key] = value;
            });
        } catch {
            const parts = String(url).split("?");
            path = parts[0];
            if (parts[1]) {
                parts[1].split("&").forEach((part) => {
                    const [key, value] = part.split("=");
                    if (key) params[decodeURIComponent(key)] = decodeURIComponent(value || "");
                });
            }
        }
        if (body && typeof body === "object") Object.assign(params, body);
        const cleanParams = {};
        Object.keys(params).forEach((key) => {
            const value = params[key];
            if (key !== "signature" && key !== "timestamp" && key !== "nonce" && value !== undefined && value !== null) {
                cleanParams[key] = value;
            }
        });
        return { path: path.replace(/\/+$/, "") || "/", params: cleanParams };
    }

    function territoryBuildSignText(method, path, params, timestamp, nonce) {
        const query = Object.keys(params)
            .sort()
            .map((key) => {
                const value = params[key];
                if (value === undefined || value === null) return null;
                if (typeof value === "object") return `${key}=${encodeURIComponent(JSON.stringify(value))}`;
                return `${key}=${encodeURIComponent(String(value))}`;
            })
            .filter(Boolean)
            .join("&");
        return `${method.toUpperCase()}${path}${query}${timestamp}${nonce}`;
    }

    async function territoryCreateSignHeaders(method, url, body) {
        const privateKey = await getTerritorySigningKey();
        if (!privateKey) throw new Error("未找到 API 签名密钥，请刷新并确认已登录");
        const timestamp = territoryRealNowMs();
        const nonce = territoryCreateNonce();
        const { path, params } = territoryCollectSignParams(url, body);
        const signText = territoryBuildSignText(method, path, params, timestamp, nonce);
        const signatureBuffer = await crypto.subtle.sign(
            { name: "ECDSA", hash: { name: "SHA-256" } },
            privateKey,
            new TextEncoder().encode(signText),
        );
        return {
            "x-api-signature": territoryBufferToBase64Url(signatureBuffer),
            "x-api-timestamp": String(timestamp),
            "x-api-nonce": nonce,
        };
    }

    async function territoryRequestJson(method, path, body) {
        const token = getTerritoryToken();
        if (!token) throw new Error("未登录，请先登录站点");
        const url = `${TERRITORY_API}${path}`;
        const signHeaders = await territoryCreateSignHeaders(method, url, body);
        const resp = await fetch(url, {
            method,
            headers: {
                Authorization: `Bearer ${token}`,
                "Content-Type": "application/json",
                ...signHeaders,
            },
            body: body ? JSON.stringify(body) : undefined,
            credentials: "include",
        });
        let data = null;
        try {
            data = await resp.json();
        } catch {
            data = null;
        }
        const message = (data && (data.message || data.error || data.msg)) || `请求失败 (${resp.status})`;
        if (!resp.ok) throw new Error(message);
        return data;
    }

    async function territoryFetchCharacter() {
        const resp = await territoryRequestJson("GET", "/qpet/character");
        return resp?.data || resp;
    }

    async function territoryFetchInventoryCounts() {
        const resp = await territoryRequestJson("GET", "/qpet/inventory");
        const counts = {};
        for (const row of resp?.data?.items || []) {
            if (TERRITORY_STAMINA_ITEMS.some((item) => item.itemId === row.item_id)) {
                counts[row.item_id] = Number(row.quantity || 0);
            }
        }
        return counts;
    }

    async function territoryFetchShopStatus() {
        const resp = await territoryRequestJson("GET", "/qpet/shop/status");
        return resp?.data || resp || {};
    }

    function territoryParseStaminaCost(mapCard) {
        const text = mapCard?.querySelector(".terr-map-stamina")?.textContent || "";
        const match = String(text).match(/(\d+)\s*体力/);
        return match ? Number(match[1]) : 20;
    }

    function territoryReadPageStamina() {
        const fromDom = readSupplyStaminaFromDom();
        if (fromDom > 0) return fromDom;
        const text = document.querySelector(".supply-toggle-stamina")?.textContent || "";
        const match = String(text).match(/当前\s*(\d+)/);
        return match ? Number(match[1]) : null;
    }

    async function territoryGetCurrentStamina() {
        const fromDom = readSupplyStaminaFromDom();
        if (fromDom > 0) return fromDom;
        const fromPage = territoryReadPageStamina();
        if (fromPage !== null && Number.isFinite(fromPage)) return fromPage;
        const character = await territoryFetchCharacter();
        return Number(character?.stamina || 0);
    }

    function territoryMarkRefillFailed(slotName) {
        if (!slotName) return;
        const cooldownMs = Math.max(
            10000,
            (Number(appSettings.territory.attackRetryMs) || 1500) * 3,
        );
        territoryRefillCooldownUntil.set(slotName, Date.now() + cooldownMs);
        log(`补体力失败，${slotName} 暂停自动攻打 ${Math.round(cooldownMs / 1000)} 秒`, "warn");
    }

    async function territoryRefillStamina(requiredCost, { quietIfEnough = false, slotName = "" } = {}) {
        if (!territoryFocusActive || !appSettings.territory.autoStamina) return true;
        if (territoryRefillBusy) return false;

        const target = Math.max(1, Number(requiredCost) || 20);
        territoryRefillBusy = true;

        try {
            let stamina = readSupplyStaminaFromDom();
            if (stamina <= 0) stamina = territoryReadPageStamina() ?? 0;
            if (stamina >= target) {
                if (!quietIfEnough) log(`体力充足 ${stamina}/${target}`, "ok");
                return true;
            }

            if (!quietIfEnough) log(`体力 ${stamina}/${target}，补充中…`, "warn");

            await ensureSupplyPanelOpen();
            const ok = await usePower(target, () => !territoryFocusActive);
            stamina = readSupplyStaminaFromDom() || territoryReadPageStamina() || 0;

            if (ok || stamina >= target) {
                log(`已补至 ${stamina}（需 ${target}）`, "ok");
                if (slotName) territoryRefillCooldownUntil.delete(slotName);
                return true;
            }

            log(`体力仍不足 ${stamina}/${target}`, "warn");
            if (slotName) territoryMarkRefillFailed(slotName);
            return false;
        } catch (err) {
            log(err?.message || "自动补体力失败", "err");
            if (slotName) territoryMarkRefillFailed(slotName);
            return false;
        } finally {
            territoryRefillBusy = false;
        }
    }

    function territoryIsFightBusy(btn) {
        return !!(btn?.disabled && /战斗中|占领中/.test(btn.textContent || ""));
    }

    function territoryTryConfirmReplaceDialog() {
        if (!territoryFocusActive || appSettings.territory.autoConfirmReplaceTerritory === false) {
            return false;
        }

        const msgBox =
            document.querySelector(".el-overlay.is-message-box .el-message-box") ||
            [...document.querySelectorAll(".el-message-box")].find(isVisibleEl);
        if (!msgBox || !isVisibleEl(msgBox)) return false;
        if (msgBox.dataset.dwqfmReplaceHandling) return false;

        const text = (msgBox.textContent || "").replace(/\s+/g, "");
        if (!text.includes("更换地盘") && !text.includes("占领新地盘后将自动放弃")) return false;

        const btns = msgBox.querySelectorAll(".el-message-box__btns button");
        for (const btn of btns) {
            const label = String(btn.textContent || "").replace(/\s/g, "");
            if (label === "继续") {
                msgBox.dataset.dwqfmReplaceHandling = "1";
                safeClick(btn);
                log("更换地盘确认：已自动点击继续", "ok");
                return true;
            }
        }

        const primary = msgBox.querySelector(".el-message-box__btns .el-button--primary");
        if (primary) {
            msgBox.dataset.dwqfmReplaceHandling = "1";
            safeClick(primary);
            log("更换地盘确认：已自动点击继续", "ok");
            return true;
        }
        return false;
    }

    function territoryStartReplaceConfirmWatcher() {
        territoryStopReplaceConfirmWatcher();
        if (!territoryFocusActive || appSettings.territory.autoConfirmReplaceTerritory === false) return;

        let replaceConfirmPending = false;
        territoryReplaceConfirmObserver = new MutationObserver(() => {
            if (replaceConfirmPending) return;
            replaceConfirmPending = true;
            window.requestAnimationFrame(() => {
                replaceConfirmPending = false;
                territoryTryConfirmReplaceDialog();
            });
        });
        territoryReplaceConfirmObserver.observe(document.body, {
            childList: true,
            subtree: true,
        });
    }

    function territoryStopReplaceConfirmWatcher() {
        territoryReplaceConfirmObserver?.disconnect();
        territoryReplaceConfirmObserver = null;
    }

    function territoryWatchFightThenRefill(btn, staminaCost) {
        if (btn?.dataset?.dwqfmFightWatch) return;
        if (btn) btn.dataset.dwqfmFightWatch = "1";
        const started = Date.now();
        let sawBusy = false;
        const poll = () => {
            if (!territoryFocusActive || Date.now() - started > 120000) {
                delete btn?.dataset?.dwqfmFightWatch;
                return;
            }
            territoryTryConfirmReplaceDialog();
            if (territoryIsFightBusy(btn)) {
                sawBusy = true;
                window.setTimeout(poll, 400);
                return;
            }
            if (!sawBusy) {
                window.setTimeout(poll, 200);
                return;
            }
            delete btn?.dataset?.dwqfmFightWatch;
            window.setTimeout(() => territoryRefillStamina(staminaCost), 600);
        };
        window.setTimeout(poll, 500);
    }

    function territoryApplyBodyClasses(active) {
        TERRITORY_BODY.classList.toggle("dwqfm-terr-select-mode", active);
        TERRITORY_BODY.classList.toggle("dwqfm-terr-calm", active);
        TERRITORY_BODY.classList.toggle("dwqfm-terr-hide-locked", active);
        TERRITORY_BODY.classList.toggle("dwqfm-terr-protect-10m", active);
        TERRITORY_BODY.classList.toggle("dwqfm-terr-attackable-only", false);
        TERRITORY_BODY.classList.toggle("dwqfm-terr-hide-logs", active);
        TERRITORY_BODY.classList.toggle(
            "dwqfm-terr-compact",
            active && appSettings.territory.compactSingleColumn !== false,
        );
        TERRITORY_BODY.classList.toggle(
            "dwqfm-terr-hide-gang",
            active && appSettings.territory.showOccupierGang === false,
        );
    }

    function territoryParseProtectMinutes(text) {
        const raw = String(text || "").replace(/\s+/g, "");
        if (!raw) return null;

        let match = raw.match(/(\d+)h(\d+)m/i);
        if (match) return Number(match[1]) * 60 + Number(match[2]);

        match = raw.match(/(\d+)小时(\d+)分钟/);
        if (match) return Number(match[1]) * 60 + Number(match[2]);

        match = raw.match(/(\d+)小时(\d+)分(\d+)秒/);
        if (match) return Number(match[1]) * 60 + Number(match[2]) + Number(match[3]) / 60;

        match = raw.match(/(\d+)小时/);
        if (match) return Number(match[1]) * 60;

        match = raw.match(/(\d+)分钟(\d+)秒/);
        if (match) return Number(match[1]) + Number(match[2]) / 60;

        match = raw.match(/(\d+)分钟/);
        if (match) return Number(match[1]);

        match = raw.match(/(\d+)m(\d+)s/i);
        if (match) return Number(match[1]) + Number(match[2]) / 60;

        match = raw.match(/(\d+)m/i);
        if (match) return Number(match[1]);

        match = raw.match(/(\d+)s/i);
        if (match) return Number(match[1]) / 60;

        match = raw.match(/还剩(\d+)/);
        if (match) return Number(match[1]);

        return null;
    }

    function territoryParseIsoTime(value) {
        if (!value) return null;
        const ms = new Date(String(value).replace(/-/g, "/")).getTime();
        return Number.isFinite(ms) ? ms : null;
    }

    function territoryParseSlotEndTime(slot) {
        if (!slot) return null;
        for (const key of [
            "protectUntil",
            "protectEndAt",
            "protectionEnd",
            "protectEndsAt",
            "protect_end_at",
        ]) {
            const ms = territoryParseIsoTime(slot[key]);
            if (ms) return ms;
        }
        const occupier = slot.occupier;
        if (occupier) {
            for (const key of ["protectUntil", "protectEndAt", "protectionEnd"]) {
                const ms = territoryParseIsoTime(occupier[key]);
                if (ms) return ms;
            }
            const occupiedAt = occupier.occupiedAt || occupier.occupied_at;
            const startMs = territoryParseIsoTime(occupiedAt);
            if (startMs) {
                const hours =
                    Number(slot.protectHours || slot.protectionHours || occupier.protectHours) ||
                    TERRITORY_DEFAULT_PROTECT_HOURS;
                return startMs + hours * 3600000;
            }
        }
        return null;
    }

    function territoryIngestMapsPayload(data) {
        const maps = data?.data?.maps;
        if (!Array.isArray(maps)) return;
        const seen = new Set();
        for (const map of maps) {
            for (const slot of map?.slots || []) {
                const name = slot?.name || slot?.slotName;
                if (!name) continue;
                seen.add(name);
                const endMs = territoryParseSlotEndTime(slot);
                if (endMs) territorySlotEndTimes.set(name, endMs);
                else territorySlotEndTimes.delete(name);
            }
        }
        for (const name of [...territorySlotEndTimes.keys()]) {
            if (!seen.has(name)) territorySlotEndTimes.delete(name);
        }
        territorySaveEndTimes();
        if (territoryFocusActive) territoryRescheduleSlotTimers();
    }

    function territorySaveEndTimes() {
        try {
            sessionStorage.setItem(
                TERRITORY_END_TIMES_KEY,
                JSON.stringify([...territorySlotEndTimes.entries()]),
            );
        } catch {
            /* ignore */
        }
    }

    function territoryLoadEndTimes() {
        try {
            const raw = JSON.parse(sessionStorage.getItem(TERRITORY_END_TIMES_KEY) || "[]");
            if (!Array.isArray(raw)) return;
            for (const row of raw) {
                if (!Array.isArray(row) || row.length < 2) continue;
                const endMs = Number(row[1]);
                if (row[0] && Number.isFinite(endMs)) territorySlotEndTimes.set(row[0], endMs);
            }
        } catch {
            /* ignore */
        }
    }

    function territoryClearSlotTimers() {
        for (const timerId of territoryScheduledSlotTimers.values()) {
            clearTimeout(timerId);
        }
        territoryScheduledSlotTimers.clear();
    }

    function territoryFindSlotCard(slotName) {
        for (const card of territoryCollectSlotCards()) {
            if (getTerritorySlotName(card) === slotName) return card;
        }
        return null;
    }

    function territoryCanWakeSlot(slotName) {
        const last = territoryLastWakeAt.get(slotName) || 0;
        return Date.now() - last >= 800;
    }

    async function territoryWakeSlotUi(card, slotName) {
        if (!card || !territoryCanWakeSlot(slotName)) return false;
        territoryLastWakeAt.set(slotName, Date.now());

        if (!(await territoryEnsureSlotVisible(card))) return false;

        const clickTarget =
            card.querySelector(".terr-occupier-info") ||
            card.querySelector(".terr-slot-name") ||
            card.querySelector(".terr-slot-main") ||
            card;
        domClick(clickTarget);
        await sleep(400);
        await closeDialogs(2);
        await sleep(300);
        return true;
    }

    async function territoryHandleSlotTimerDue(slotName) {
        if (!territoryFocusActive || !isTerritoryPage()) return;
        const card = territoryFindSlotCard(slotName);
        if (!card) {
            territoryScheduleAutoAttack();
            return;
        }
        log(`保护时间到：${slotName}，点击刷新地盘…`, "ok");
        await territoryWakeSlotUi(card, slotName);
        territoryScheduleAutoAttack();
    }

    function territoryRescheduleSlotTimers() {
        territoryClearSlotTimers();
        if (!territoryFocusActive || !territoryAutoAttackEnabled()) return;

        const targets = parseTerritoryAttackTargets();
        let scheduled = 0;
        for (const slotName of targets) {
            const endMs = territorySlotEndTimes.get(slotName);
            if (!endMs) continue;

            const delay = Math.max(0, endMs - territoryGetEffectiveNowMs());
            if (delay > 86400000) continue;

            if (delay === 0) {
                void territoryHandleSlotTimerDue(slotName);
                continue;
            }

            const timerId = window.setTimeout(() => {
                territoryScheduledSlotTimers.delete(slotName);
                void territoryHandleSlotTimerDue(slotName);
            }, delay);
            territoryScheduledSlotTimers.set(slotName, timerId);
            scheduled += 1;
        }

        if (scheduled > 0 && territoryFocusActive) {
            log(`已为 ${scheduled} 个选中地盘设置保护结束定时器`, "ok");
        }
    }

    function territoryRealNowMs() {
        return territoryRealNow ? territoryRealNow() : Date.now();
    }

    function territoryGetServerAlignedNowMs() {
        return territoryRealNowMs() + territoryServerTimeOffset;
    }

    function territoryGetEffectiveNowMs() {
        if (!territoryFocusActive) return territoryRealNowMs();
        if (territoryPageClockHookInstalled) return Date.now();
        const real = territoryRealNowMs();
        if (!territoryTimeAdvanceMs) return real;
        return real + territoryTimeAdvanceMs;
    }

    function territorySyncServerTimeFromResponse(resp) {
        const serverDate = resp?.headers?.get?.("Date");
        if (!serverDate) return;
        const serverMs = new Date(serverDate).getTime();
        if (!Number.isFinite(serverMs)) return;
        territoryServerTimeOffset = serverMs - territoryRealNowMs();
    }

    function territoryFormatRemainDuration(totalSec) {
        const sec = Math.max(0, Math.floor(totalSec));
        if (sec <= 0) return "可攻打";
        const h = Math.floor(sec / 3600);
        const m = Math.floor((sec % 3600) / 60);
        const s = sec % 60;
        if (h > 0) {
            return `${h}:${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
        }
        if (m > 0) {
            return `${m}:${String(s).padStart(2, "0")}`;
        }
        return `${s}秒`;
    }

    function territoryGetSlotRemainSeconds(slotName, { forAttack = false } = {}) {
        const endMs = territorySlotEndTimes.get(slotName);
        if (!endMs) return null;
        const now = forAttack ? territoryGetEffectiveNowMs() : territoryGetServerAlignedNowMs();
        return Math.max(0, Math.ceil((endMs - now) / 1000));
    }

    function territoryIsSlotAttackableByTime(slotName) {
        const remain = territoryGetSlotRemainSeconds(slotName, { forAttack: true });
        if (remain === null) return null;
        return remain <= 0;
    }

    function territorySlotSecondsUntilAttack(slotName) {
        return territoryGetSlotRemainSeconds(slotName, { forAttack: false });
    }

    async function territoryFetchMapsDataQuiet() {
        if (!territoryFocusActive || !isTerritoryPage() || territoryMapsFetchBusy) return;
        territoryMapsFetchBusy = true;
        try {
            const resp = await territoryRequestJson("GET", "/qpet/territory/maps");
            territoryIngestMapsPayload(resp);
            territorySyncProtectBadges();
            territoryScheduleFilter();
            territoryScheduleAutoAttack();
        } catch {
            /* 静默失败，继续用本地倒计时 */
        } finally {
            territoryMapsFetchBusy = false;
        }
    }

    function territorySyncProtectBadges() {
        if (!territoryFocusActive || !isTerritoryPage()) return;

        let needFilter = false;
        let needSoonFetch = false;

        for (const card of territoryCollectSlotCards()) {
            const badge = card.querySelector(".terr-protect-badge");
            if (!badge) continue;

            const slotName = getTerritorySlotName(card);
            const remainSec = slotName ? territoryGetSlotRemainSeconds(slotName) : null;
            const attackRemainSec = slotName
                ? territoryGetSlotRemainSeconds(slotName, { forAttack: true })
                : null;
            if (remainSec === null) continue;

            if (!badge.dataset.dwqfmOrigText) {
                badge.dataset.dwqfmOrigText = badge.textContent.trim();
            }

            let live = badge.querySelector(".dwqfm-protect-live");
            if (!live) {
                live = document.createElement("span");
                live.className = "dwqfm-protect-live";
                badge.appendChild(live);
            }

            const displayRemainSec =
                attackRemainSec !== null && territoryTimeAdvanceMs ? attackRemainSec : remainSec;
            const formatted = territoryFormatRemainDuration(displayRemainSec);
            live.textContent = displayRemainSec <= 0 ? "剩余 可攻打" : `剩余 ${formatted}`;
            live.classList.toggle("is-ready", displayRemainSec <= 0);

            const prev = Number(badge.dataset.dwqfmRemainSec || NaN);
            badge.dataset.dwqfmRemainSec = String(remainSec);
            const prevAttack = Number(badge.dataset.dwqfmAttackRemainSec || NaN);
            if (attackRemainSec !== null) {
                badge.dataset.dwqfmAttackRemainSec = String(attackRemainSec);
            }

            if (
                attackRemainSec !== null &&
                attackRemainSec <= 0 &&
                (prevAttack > 0 || (Number.isFinite(prevAttack) && prev > 0))
            ) {
                needFilter = true;
                void territoryWakeSlotUi(card, slotName);
            } else if (remainSec <= 0 && prev > 0) {
                needFilter = true;
                void territoryWakeSlotUi(card, slotName);
            }
            if (remainSec <= 60 && remainSec > 0) needSoonFetch = true;
            if (
                Number.isFinite(prev) &&
                remainSec <= appSettings.territory.protectMaxMinutes * 60 &&
                prev > appSettings.territory.protectMaxMinutes * 60
            ) {
                needFilter = true;
            }
        }

        if (needFilter) {
            territoryScheduleFilter();
            territoryScheduleAutoAttack();
        }
        if (needSoonFetch) {
            void territoryFetchMapsDataQuiet();
        }
    }

    function territoryStartProtectLiveTimer() {
        territoryStopProtectLiveTimer();
        territoryProtectLiveTimer = window.setInterval(() => {
            if (!territoryFocusActive || !isTerritoryPage()) return;
            territorySyncProtectBadges();
        }, 1000);
    }

    function territoryStopProtectLiveTimer() {
        clearInterval(territoryProtectLiveTimer);
        territoryProtectLiveTimer = 0;
    }

    function territoryStartMapsFetchTimer() {
        clearInterval(territoryMapsFetchTimer);
        const sec = Math.max(
            15,
            Number(appSettings.territory.protectDataRefreshSeconds) || 60,
        );
        territoryMapsFetchTimer = window.setInterval(() => {
            if (!territoryFocusActive || !isTerritoryPage()) return;
            void territoryFetchMapsDataQuiet();
        }, sec * 1000);
    }

    function territoryStopMapsFetchTimer() {
        clearInterval(territoryMapsFetchTimer);
        territoryMapsFetchTimer = 0;
    }

    function installTerritoryTimeAdvance(seconds) {
        territoryTimeAdvanceMs = Math.max(0, Math.min(60, Number(seconds) || 0)) * 1000;
    }

    function installTerritoryPageClockAdvance() {
        removeTerritoryPageClockAdvance();
        if (
            !territoryTimeAdvanceMs ||
            !appSettings.territory.timeAdvancePageClock ||
            !territoryFocusActive ||
            !isTerritoryPage() ||
            !isUserLoggedIn()
        ) {
            return;
        }

        territoryNativeDate = window.Date;
        territoryRealNow = territoryNativeDate.now.bind(territoryNativeDate);
        const advanceMs = territoryTimeAdvanceMs;

        function advancedNow() {
            return territoryRealNow() + advanceMs;
        }

        function PatchedDate(...args) {
            if (new.target === undefined) {
                return territoryNativeDate(advancedNow()).toString();
            }
            if (!args.length) {
                return new territoryNativeDate(advancedNow());
            }
            return new territoryNativeDate(...args);
        }

        PatchedDate.now = advancedNow;
        PatchedDate.parse = territoryNativeDate.parse.bind(territoryNativeDate);
        PatchedDate.UTC = territoryNativeDate.UTC.bind(territoryNativeDate);
        PatchedDate.prototype = territoryNativeDate.prototype;
        Object.setPrototypeOf(PatchedDate, territoryNativeDate);
        window.Date = PatchedDate;
        territoryPageClockHookInstalled = true;
    }

    function removeTerritoryPageClockAdvance() {
        if (!territoryPageClockHookInstalled || !territoryNativeDate) return;
        window.Date = territoryNativeDate;
        territoryPageClockHookInstalled = false;
        territoryNativeDate = null;
        territoryRealNow = null;
    }

    function territoryApplyTimeAdvance() {
        if (!territoryFocusActive || !isTerritoryPage()) {
            removeTerritoryPageClockAdvance();
            return;
        }
        if (!territoryIsAutoAttackUnlocked()) {
            installTerritoryTimeAdvance(0);
            removeTerritoryPageClockAdvance();
            return;
        }
        installTerritoryTimeAdvance(appSettings.territory.timeAdvanceSeconds);
        installTerritoryPageClockAdvance();
    }

    async function territoryRestoreExpandedMaps() {
        let names = [];
        try {
            const raw = sessionStorage.getItem(TERRITORY_EXPANDED_KEY);
            if (raw) {
                sessionStorage.removeItem(TERRITORY_EXPANDED_KEY);
                names = JSON.parse(raw);
            }
        } catch {
            names = [];
        }
        if (!Array.isArray(names) || !names.length) return;
        for (const name of names) {
            if (!name) continue;
            const header = [...document.querySelectorAll(".terr-map-card .terr-map-title")].find(
                (el) => el.textContent?.trim() === name,
            );
            header?.closest(".terr-map-header")?.click();
            await sleep(120);
        }
    }

    function territoryReloadProtectData(message) {
        if (!territoryFocusActive || !isTerritoryPage() || territorySoftRefreshBusy) return;
        const now = Date.now();
        if (now - territoryLastSoftRefreshAt < 10000) return;

        territorySoftRefreshBusy = true;
        territoryLastSoftRefreshAt = now;
        log(message || "正在刷新地盘保护时间…", "ok");

        const expandedNames = [...document.querySelectorAll(".terr-map-card.expanded .terr-map-title")]
            .map((el) => el.textContent?.trim())
            .filter(Boolean);
        sessionStorage.setItem(TERRITORY_PENDING_KEY, "1");
        if (expandedNames.length) {
            sessionStorage.setItem(TERRITORY_EXPANDED_KEY, JSON.stringify(expandedNames));
        }
        location.reload();
    }

    async function territorySoftRefresh(force = false) {
        if (!force) return;
        territoryReloadProtectData("保护期提示，正在刷新列表…");
    }

    function territoryWatchProtectToast() {
        if (territoryToastObserver) return;
        territoryToastObserver = new MutationObserver(() => {
            if (!territoryFocusActive || !appSettings.territory.autoRefreshOnProtectToast) return;
            for (const node of document.querySelectorAll(".el-message, .el-notification")) {
                const text = node.textContent || "";
                if (!/保护期/.test(text) || !/分钟/.test(text)) continue;
                if (node.dataset.dwqfmProtectToastHandled) continue;
                node.dataset.dwqfmProtectToastHandled = "1";
                log(text.trim(), "warn");
                territorySoftRefresh(true);
                break;
            }
        });
        territoryToastObserver.observe(document.body, { childList: true, subtree: true });
    }

    function territoryUnwatchProtectToast() {
        territoryToastObserver?.disconnect();
        territoryToastObserver = null;
    }

    function territorySlotVisible(card) {
        if (!card || card.style.display === "none") return false;
        return window.getComputedStyle(card).display !== "none";
    }

    function territoryIsEmptySlot(card) {
        return !!card.querySelector(".terr-slot-empty") || !card.classList.contains("occupied");
    }

    function territoryCollectSlotCards(root = document) {
        const cards = new Set(root.querySelectorAll(".terr-slot-card"));
        root.querySelectorAll(".terr-slot-empty").forEach((empty) => {
            const card = empty.closest(".terr-slot-card");
            if (card) cards.add(card);
        });
        return [...cards];
    }

    function territoryResetFilters() {
        document.querySelectorAll(".terr-slot-card").forEach((card) => {
            card.style.display = "";
            card.classList.remove("dwqfm-protect-soon", "dwqfm-can-attack", "dwqfm-empty-slot");
        });
        document.querySelectorAll(".terr-map-card").forEach((map) => {
            map.removeAttribute("data-dwqfm-empty");
        });
        document.querySelectorAll(".dwqfm-protect-empty").forEach((el) => el.remove());
    }

    function territoryFilterProtectSlots() {
        if (!territoryFocusActive) return;
        territoryResetFilters();

        let soonCount = 0;
        let emptyCount = 0;
        territoryCollectSlotCards().forEach((card) => {
            const slotName = getTerritorySlotName(card);
            const isSelected = territorySelectedNames.has(slotName);
            if (
                (card.classList.contains("is-mine") || card.classList.contains("attacked-today")) &&
                !isSelected
            ) {
                card.style.display = "none";
                return;
            }

            if (territoryIsEmptySlot(card)) {
                card.style.display = "";
                card.classList.add("dwqfm-empty-slot");
                const occupyBtn = card.querySelector(".wap-fight-btn");
                if (occupyBtn && !occupyBtn.disabled) card.classList.add("dwqfm-can-attack");
                emptyCount += 1;
                return;
            }

            const badge = card.querySelector(".terr-protect-badge");
            const fightBtn = card.querySelector(".wap-fight-btn");

            if (!badge) {
                card.style.display = "";
                if (fightBtn && !fightBtn.disabled) card.classList.add("dwqfm-can-attack");
                return;
            }

            let remainMin = null;
            const remainSec = slotName ? territoryGetSlotRemainSeconds(slotName) : null;
            if (remainSec !== null) {
                remainMin = remainSec / 60;
            } else {
                remainMin = territoryParseProtectMinutes(badge.textContent);
            }

            if (remainMin !== null && remainMin <= appSettings.territory.protectMaxMinutes) {
                card.style.display = "";
                card.classList.add("dwqfm-protect-soon");
                soonCount += 1;
            } else if (isSelected) {
                card.style.display = "";
            } else {
                card.style.display = "none";
            }
        });

        document.querySelectorAll(".terr-map-card").forEach((map) => {
            const grid = map.querySelector(".terr-slot-grid");
            if (!grid) return;
            const hasVisible = territoryCollectSlotCards(grid).some(territorySlotVisible);
            if (!hasVisible) map.setAttribute("data-dwqfm-empty", "1");
        });

        const expanded = document.querySelector(".terr-map-card.expanded .terr-slot-grid");
        if (
            expanded &&
            soonCount === 0 &&
            emptyCount === 0 &&
            !territoryCollectSlotCards(expanded).some(territorySlotVisible)
        ) {
            let hint = expanded.querySelector(".dwqfm-protect-empty");
            if (!hint) {
                hint = document.createElement("div");
                hint.className = "dwqfm-protect-empty";
                expanded.appendChild(hint);
            }
            hint.textContent = `当前区域无「保护剩余 ≤${appSettings.territory.protectMaxMinutes} 分钟」、可立即攻打或空地地盘`;
        }

        clearInterval(territoryRefreshTimer);
        const refreshMs = Math.max(
            15,
            Number(appSettings.territory.protectDataRefreshSeconds) || 60,
        ) * 1000;
        territoryRefreshTimer = window.setInterval(() => {
            territoryScheduleFilter();
        }, soonCount > 0 ? Math.min(5000, refreshMs) : refreshMs);
        territoryScheduleAutoAttack();
        territoryApplySelectionStyles();
    }

    function territoryAttachPageObserver() {
        territoryPageObserver?.disconnect();
        territoryPageObserver = new MutationObserver(() => territoryScheduleFilter());
        const root = document.querySelector(".content-panel") || document.body;
        territoryPageObserver.observe(root, { childList: true, subtree: true });
    }

    function territoryOnRouteChange() {
        if (!territoryFocusActive) return;
        const route = `${location.pathname}${location.search}${location.hash}`;
        const routeChanged = route !== territoryLastRoute;
        if (routeChanged) territoryLastRoute = route;
        if (!isTerritoryPage()) {
            removeTerritoryPageClockAdvance();
            return;
        }
        territoryApplyBodyClasses(true);
        territoryApplyTimeAdvance();
        territoryAttachPageObserver();
        territoryApplySelectionStyles();
        territoryRenderSelectHint();
        if (routeChanged) {
            territoryScheduleFilter();
            return;
        }
        const slots = document.querySelectorAll(".terr-slot-card");
        if (!slots.length) {
            territoryScheduleFilter();
            return;
        }
        const hasVisibleMine = [...slots].some(
            (card) =>
                (card.classList.contains("is-mine") || card.classList.contains("attacked-today")) &&
                card.style.display !== "none",
        );
        if (hasVisibleMine) territoryScheduleFilter();
    }

    function territoryInstallRouteWatcher() {
        if (territoryRouteTimer) return;
        territoryLastRoute = `${location.pathname}${location.search}${location.hash}`;
        territoryRouteOnPop = () => territoryOnRouteChange();
        window.addEventListener("popstate", territoryRouteOnPop);
        if (!territoryHistoryPatched) {
            territoryOrigPushState = history.pushState;
            territoryOrigReplaceState = history.replaceState;
            history.pushState = function (...args) {
                territoryOrigPushState.apply(history, args);
                territoryOnRouteChange();
            };
            history.replaceState = function (...args) {
                territoryOrigReplaceState.apply(history, args);
                territoryOnRouteChange();
            };
            territoryHistoryPatched = true;
        }
        territoryRouteTimer = window.setInterval(territoryOnRouteChange, 800);
    }

    function territoryUninstallRouteWatcher() {
        clearInterval(territoryRouteTimer);
        territoryRouteTimer = 0;
        if (territoryRouteOnPop) {
            window.removeEventListener("popstate", territoryRouteOnPop);
            territoryRouteOnPop = null;
        }
        if (territoryHistoryPatched) {
            history.pushState = territoryOrigPushState;
            history.replaceState = territoryOrigReplaceState;
            territoryHistoryPatched = false;
        }
    }

    async function territoryApplyFilterWhenReady(attempt = 0) {
        if (!territoryFocusActive || !isTerritoryPage()) return;
        territoryApplyBodyClasses(true);
        const slots = document.querySelectorAll(".terr-slot-card");
        if (!slots.length && attempt < 30) {
            await sleep(200);
            return territoryApplyFilterWhenReady(attempt + 1);
        }
        territoryFilterProtectSlots();
    }

    function territoryScheduleFilter() {
        if (!territoryFocusActive) return;
        clearTimeout(territoryFilterTimer);
        territoryFilterTimer = window.setTimeout(() => {
            territoryApplyFilterWhenReady(0);
        }, 80);
    }

    function territoryWatchPage() {
        territoryInstallRouteWatcher();
        territoryAttachPageObserver();
        territoryWatchProtectToast();
        territoryStartProtectLiveTimer();
        territoryStartMapsFetchTimer();
        territoryScheduleFilter();
        void territoryFetchMapsDataQuiet();
        if (territoryRefreshTimer) return;
        territoryRefreshTimer = window.setInterval(() => {
            if (!territoryFocusActive || !isTerritoryPage()) return;
            territoryScheduleFilter();
        }, Math.max(15, Number(appSettings.territory.protectDataRefreshSeconds) || 60) * 1000);
    }

    function territoryUnwatchPage() {
        clearTimeout(territoryFilterTimer);
        clearInterval(territoryRefreshTimer);
        territoryFilterTimer = 0;
        territoryRefreshTimer = 0;
        territoryStopProtectLiveTimer();
        territoryStopMapsFetchTimer();
        document.querySelectorAll(".dwqfm-protect-live").forEach((el) => el.remove());
        document.querySelectorAll(".terr-protect-badge[data-dwqfm-orig-text]").forEach((badge) => {
            delete badge.dataset.dwqfmOrigText;
            delete badge.dataset.dwqfmRemainSec;
        });
        territoryPageObserver?.disconnect();
        territoryPageObserver = null;
        territoryUnwatchProtectToast();
        territoryUninstallRouteWatcher();
    }

    function territoryCollapseAllMaps() {
        document.querySelectorAll(".terr-map-card.expanded .terr-map-header").forEach((header) => {
            header.click();
        });
    }

    function territoryOnFightClick(event) {
        if (!territoryFocusActive) return;

        const btn = event.target?.closest?.(".wap-fight-btn");
        if (!btn || btn.disabled) return;

        const mapCard = btn.closest(".terr-map-card");
        const staminaCost = territoryParseStaminaCost(mapCard);

        if (btn.dataset.dwqfmRefillRetrigger) {
            delete btn.dataset.dwqfmRefillRetrigger;
            territoryWatchFightThenRefill(btn, staminaCost);
            return;
        }

        if (btn.dataset.dwqfmRefillHandling) {
            event.preventDefault();
            event.stopImmediatePropagation();
            return;
        }

        const pageStamina = readSupplyStaminaFromDom() || territoryReadPageStamina();
        if (pageStamina !== null && pageStamina >= staminaCost) {
            territoryWatchFightThenRefill(btn, staminaCost);
            return;
        }

        event.preventDefault();
        event.stopImmediatePropagation();
        btn.dataset.dwqfmRefillHandling = "1";
        const slotName = getTerritorySlotName(btn.closest(".terr-slot-card"));

        (async () => {
            try {
                const stamina = pageStamina ?? (await territoryGetCurrentStamina());
                if (stamina < staminaCost) {
                    log(`体力 ${stamina}/${staminaCost}，攻打前补充…`, "warn");
                }
                const ok = await territoryRefillStamina(staminaCost, {
                    quietIfEnough: true,
                    slotName,
                });
                if (!ok) return;
                btn.dataset.dwqfmRefillRetrigger = "1";
                btn.click();
            } catch (err) {
                log(err?.message || "读取体力失败", "err");
                if (slotName) territoryMarkRefillFailed(slotName);
            } finally {
                delete btn.dataset.dwqfmRefillHandling;
            }
        })();
    }

    function territoryBindFightClick() {
        if (territoryClickBound) return;
        document.addEventListener("click", territoryOnFightClick, true);
        territoryClickBound = true;
    }

    function territoryUnbindFightClick() {
        if (!territoryClickBound) return;
        document.removeEventListener("click", territoryOnFightClick, true);
        territoryClickBound = false;
    }

    function getTerritorySlotName(card) {
        return card?.querySelector(".terr-slot-name")?.textContent?.trim() || "";
    }

    function territoryApplySelectionStyles() {
        document.querySelectorAll(".terr-slot-card").forEach((card) => {
            const name = getTerritorySlotName(card);
            const selected =
                territorySelectionEnabled() && !!name && territorySelectedNames.has(name);
            card.classList.toggle("dwqfm-terr-selected", selected);
        });
    }

    function territoryClearAllSelections(options = {}) {
        const {
            logMessage = "",
            silent = false,
            stopWatcher = true,
            clearTimers = true,
        } = options;
        const count = territorySelectedNames.size;
        territorySelectedNames.clear();
        saveTerritorySelectedNames();
        if (territoryFocusActive && isTerritoryPage()) {
            territoryApplySelectionStyles();
            territoryRenderSelectHint();
            refreshTerritoryBtnLabel();
        }
        if (clearTimers) territoryClearSlotTimers();
        if (stopWatcher) territoryStopAutoAttackWatcher();
        if (silent || !count) return;
        log(logMessage || `攻打完成，已取消 ${count} 个地盘选中`, "ok");
    }

    function territoryToggleSlotSelection(card) {
        if (!territorySelectionEnabled()) return;
        const name = getTerritorySlotName(card);
        if (!name) return;
        if (territorySelectedNames.has(name)) {
            territorySelectedNames.delete(name);
            log(`取消选中：${name}`, "warn");
        } else {
            territorySelectedNames.add(name);
            const remainSec = territorySlotSecondsUntilAttack(name);
            const badge = card.querySelector(".terr-protect-badge")?.textContent?.trim();
            const remain = badge ? territoryParseProtectMinutes(badge) : null;
            let timeHint = "，可立即攻打";
            if (remainSec !== null) {
                timeHint =
                    remainSec <= 0
                        ? "，保护已结束"
                        : `，约 ${remainSec} 秒后可攻打`;
            } else if (remain !== null) {
                timeHint = `，保护剩余约 ${remain} 分钟`;
            } else if (badge) {
                timeHint = `，${badge}`;
            }
            log(`已选中：${name}（紫框）${timeHint}`, "ok");
            void territoryEnsureSlotVisible(card);
        }
        saveTerritorySelectedNames();
        territoryApplySelectionStyles();
        territoryRenderSelectHint();
        refreshTerritoryBtnLabel();
        territoryRescheduleSlotTimers();
        territoryStartAutoAttackWatcher();
        territoryScheduleAutoAttack();
    }

    function territoryOnSlotSelectClick(event) {
        if (!territoryFocusActive || !isTerritoryPage() || !event.isTrusted) return;
        if (!territorySelectionEnabled()) return;
        if (!event.shiftKey) return;

        const card = event.target?.closest?.(".terr-slot-card");
        if (!card) return;

        event.preventDefault();
        event.stopImmediatePropagation();
        territoryToggleSlotSelection(card);
    }

    function territoryRenderSelectHint() {
        const id = "dwqfm-terr-select-hint";
        if (!territoryFocusActive || !isTerritoryPage() || !territorySelectionEnabled()) {
            document.getElementById(id)?.remove();
            return;
        }
        let el = document.getElementById(id);
        if (!el) {
            el = createEl("div", {
                attrs: { id },
                className: "dwqfm-terr-select-hint",
            });
            appendToBody(el);
        }
        const count = territorySelectedNames.size;
        el.textContent = count
            ? `Shift+点击选/取消地盘（已选 ${count} 个）· 普通点击不影响网页操作`
            : "Shift+点击地盘选中（紫框）· 普通点击可正常使用网页功能";
    }

    function territoryBindSlotSelection() {
        if (territorySelectClickBound) return;
        document.addEventListener("click", territoryOnSlotSelectClick, true);
        territorySelectClickBound = true;
    }

    function territoryUnbindSlotSelection() {
        if (!territorySelectClickBound) return;
        document.removeEventListener("click", territoryOnSlotSelectClick, true);
        territorySelectClickBound = false;
    }

    function territorySyncAttackLockState() {
        if (!territorySelectionEnabled()) {
            territorySelectedNames.clear();
            saveTerritorySelectedNames();
            territoryUnbindSlotSelection();
            territoryStopAutoAttackWatcher();
            if (territoryFocusActive && isTerritoryPage()) {
                document.querySelectorAll(".terr-slot-card.dwqfm-terr-selected").forEach((card) => {
                    card.classList.remove("dwqfm-terr-selected");
                });
            }
            document.getElementById("dwqfm-terr-select-hint")?.remove();
        } else if (territoryFocusActive && isTerritoryPage()) {
            territoryBindSlotSelection();
            territoryApplySelectionStyles();
            territoryRenderSelectHint();
        }
        refreshTerritoryBtnLabel();
    }

    function getTerritorySlotFightBtn(card) {
        const btn = card?.querySelector(".wap-fight-btn");
        if (!btn || btn.disabled || territoryIsFightBusy(btn)) return null;
        const label = String(btn.textContent || "").replace(/\s/g, "");
        if (!label.includes("攻打")) return null;
        return btn;
    }

    function territoryCanAutoAttackSlot(slotName) {
        const cooldownUntil = territoryRefillCooldownUntil.get(slotName) || 0;
        if (Date.now() < cooldownUntil) return false;
        const last = territoryLastAttackAt.get(slotName) || 0;
        const retryMs = Math.max(1500, Number(appSettings.territory.attackRetryMs) || 1500);
        return Date.now() - last >= retryMs;
    }

    async function territoryExpandMapsForTargets() {
        if (!appSettings.territory.autoExpandMaps) return;
        const targets = new Set(parseTerritoryAttackTargets());
        if (!targets.size) return;

        for (const map of document.querySelectorAll(".terr-map-card:not(.locked)")) {
            if (map.classList.contains("expanded")) continue;
            const header = map.querySelector(".terr-map-header");
            if (!header) continue;
            domClick(header);
            await sleep(120);
        }
    }

    async function territoryEnsureSlotVisible(card) {
        if (territorySlotVisible(card)) return true;
        const map = card.closest(".terr-map-card");
        if (!map || map.classList.contains("locked")) return false;
        if (!map.classList.contains("expanded")) {
            domClick(map.querySelector(".terr-map-header"));
            await sleep(180);
        }
        return territorySlotVisible(card);
    }

    async function territoryTryAutoAttack() {
        if (
            !territoryFocusActive ||
            !territoryAutoAttackEnabled() ||
            territoryAttackBusy ||
            !isTerritoryPage()
        ) {
            return;
        }

        const targets = parseTerritoryAttackTargets();
        if (!targets.length) return;

        const targetSet = new Set(targets);
        territoryAttackBusy = true;
        try {
            for (const card of territoryCollectSlotCards()) {
                if (shouldStop()) return;
                if (card.classList.contains("is-mine") || card.classList.contains("attacked-today")) {
                    continue;
                }

                const slotName = getTerritorySlotName(card);
                if (!slotName || !targetSet.has(slotName)) continue;

                if (!(await territoryEnsureSlotVisible(card))) continue;

                const attackableByTime = territoryIsSlotAttackableByTime(slotName);
                let fightBtn = getTerritorySlotFightBtn(card);

                if (!fightBtn && attackableByTime !== false) {
                    if (territoryCanWakeSlot(slotName)) {
                        await territoryWakeSlotUi(card, slotName);
                        fightBtn = getTerritorySlotFightBtn(card);
                    }
                }

                if (!fightBtn) {
                    if (attackableByTime === false) {
                        const remainSec = territorySlotSecondsUntilAttack(slotName);
                        if (remainSec !== null && remainSec <= 3) {
                            territoryScheduleAutoAttack();
                        }
                    }
                    continue;
                }
                if (attackableByTime === false) continue;
                if (!territoryCanAutoAttackSlot(slotName)) continue;

                const mapCard = card.closest(".terr-map-card");
                const staminaCost = territoryParseStaminaCost(mapCard);
                let stamina = readSupplyStaminaFromDom() || territoryReadPageStamina() || 0;
                if (stamina < staminaCost) {
                    log(`自动攻打 ${slotName}：体力 ${stamina}/${staminaCost}，先补充…`, "warn");
                    const ok = await territoryRefillStamina(staminaCost, {
                        quietIfEnough: true,
                        slotName,
                    });
                    if (!ok) continue;
                    stamina = readSupplyStaminaFromDom() || territoryReadPageStamina() || 0;
                    if (stamina < staminaCost) continue;
                }

                territoryLastAttackAt.set(slotName, Date.now());
                log(`自动攻打：${slotName}`, "ok");
                safeClick(fightBtn);
                territoryWatchFightThenRefill(fightBtn, staminaCost);
                break;
            }
        } finally {
            territoryAttackBusy = false;
        }
    }

    function territoryScheduleAutoAttack() {
        clearTimeout(territoryAttackScheduleTimer);
        territoryAttackScheduleTimer = window.setTimeout(() => {
            territoryTryAutoAttack();
        }, 0);
    }

    function territoryStartAutoAttackWatcher() {
        territoryStopAutoAttackWatcher();
        if (!territoryFocusActive || !territoryAutoAttackEnabled()) return;
        if (!parseTerritoryAttackTargets().length) return;

        let attackObserverPending = false;
        territoryAttackObserver = new MutationObserver(() => {
            if (attackObserverPending) return;
            attackObserverPending = true;
            window.requestAnimationFrame(() => {
                attackObserverPending = false;
                territoryScheduleAutoAttack();
            });
        });
        const root =
            document.querySelector(".terr-map-list") ||
            document.querySelector(".content-panel") ||
            document.body;
        territoryAttackObserver.observe(root, {
            childList: true,
            subtree: true,
            attributes: true,
            attributeFilter: ["class", "disabled"],
        });

        const intervalMs = Math.max(100, Number(appSettings.territory.attackCheckMs) || 200);
        territoryAttackTimer = window.setInterval(territoryScheduleAutoAttack, intervalMs);
        territoryScheduleAutoAttack();
    }

    function territoryStopAutoAttackWatcher() {
        clearTimeout(territoryAttackScheduleTimer);
        clearInterval(territoryAttackTimer);
        territoryAttackScheduleTimer = 0;
        territoryAttackTimer = 0;
        territoryAttackObserver?.disconnect();
        territoryAttackObserver = null;
        territoryAttackBusy = false;
    }

    function startTerritoryFocus() {
        territoryClearAllSelections({ silent: true, stopWatcher: false, clearTimers: false });
        territoryApplyBodyClasses(true);
        territoryApplyTimeAdvance();
        territoryWatchPage();
        territorySyncAttackLockState();
        territoryBindFightClick();
        territoryStartReplaceConfirmWatcher();
        territoryLoadEndTimes();
        territoryApplySelectionStyles();
        if (territorySelectionEnabled()) {
            territoryRenderSelectHint();
        }
        if (territoryAutoAttackEnabled() && parseTerritoryAttackTargets().length) {
            territoryExpandMapsForTargets();
        } else {
            territoryCollapseAllMaps();
        }
        territoryScheduleFilter();
        territoryRescheduleSlotTimers();
        territoryStartAutoAttackWatcher();
        refreshTerritoryBtnLabel();
        if (appSettings.territory.autoStamina) {
            void ensureSupplyPanelOpen();
        }
        if (territorySelectionEnabled()) {
            log("Shift+点击地盘选中（紫框）· 普通点击可正常使用网页功能", "ok");
        } else {
            log("抢地盘简洁模式已激活", "ok");
        }
        if (territorySlotEndTimes.size) {
            log(`已记录 ${territorySlotEndTimes.size} 个地盘保护结束时间，到期自动点击+ESC刷新`, "ok");
        }
        const advanceSec = Number(appSettings.territory.timeAdvanceSeconds) || 0;
        if (advanceSec > 0) {
            if (appSettings.territory.timeAdvancePageClock) {
                log(`时间提前 ${advanceSec} 秒：页面倒计时与自动攻打均提前`, "ok");
            } else {
                log(`时间提前 ${advanceSec} 秒：仅脚本自动攻打提前（页面按钮不变）`, "ok");
            }
        }
    }

    function stopTerritoryFocus(message) {
        if (!territoryFocusActive) return;
        const selectedCount = territorySelectedNames.size;
        territoryClearAllSelections({ silent: true, stopWatcher: false, clearTimers: false });
        territoryStopAutoAttackWatcher();
        territoryClearSlotTimers();
        territoryStopReplaceConfirmWatcher();
        territoryUnbindSlotSelection();
        territoryUnbindFightClick();
        removeTerritoryPageClockAdvance();
        setTerritoryUi(false);
        territoryApplyBodyClasses(false);
        territoryResetFilters();
        document.querySelectorAll(".terr-slot-card.dwqfm-terr-selected").forEach((card) => {
            card.classList.remove("dwqfm-terr-selected");
        });
        document.getElementById("dwqfm-terr-select-hint")?.remove();
        territoryUnwatchPage();
        if (selectedCount > 0) log(`已取消 ${selectedCount} 个地盘选中`, "ok");
        if (message) log(message, "warn");
    }

    async function toggleTerritoryFocus() {
        if (taskRunning) {
            log("请先停止当前任务", "warn");
            return;
        }
        if (territoryFocusActive) {
            sessionStorage.removeItem(TERRITORY_PENDING_KEY);
            stopTerritoryFocus("抢地盘简洁模式已关闭");
            return;
        }
        setTerritoryUi(true);

        if (!isTerritoryPage() || !getEl(".terr-map-list")) {
            log("正在跳转抢地盘…", "ok");
            territoryBtn.disabled = true;
            try {
                const ok = await gotoTerritoryPage();
                if (!ok) return;
            } finally {
                refreshToggleUi();
            }
        }
        startTerritoryFocus();
        const targets = parseTerritoryAttackTargets();
        if (targets.length && territoryAutoAttackEnabled()) {
            log(`抢地盘已激活，监控 ${targets.length} 个目标：${targets.join("、")}`, "ok");
        } else {
            log("抢地盘简洁模式已激活", "ok");
        }
    }

    territoryBtn.onclick = () => {
        toggleTerritoryFocus();
    };

    function isTowerPage() {
        return /\/qpet\/tower\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    async function gotoTowerPage(pendingKey = null) {
        if (isTowerPage() && getEl(".tower-grid, .tower-floor-btn")) return true;

        const onQpet = /\/qpet\//.test(location.pathname);
        if (!onQpet) {
            if (!(await gotoQpetHome())) return false;
        } else if (!getEl(".qpet-sidebar")) {
            await sleep(800);
        }

        if (isTowerPage()) {
            return !!(await waitForEl(".tower-grid, .tower-floor-btn", 10000));
        }

        if (clickSidebarItemAny("斗塔")) {
            await sleep(1200);
            if (await waitForEl(".tower-grid, .tower-floor-btn", 12000)) return true;
        }

        log("正在直达斗塔页…", "warn");
        if (pendingKey) sessionStorage.setItem(pendingKey, "1");
        location.assign(`${location.origin}/qpet/tower`);
        return false;
    }

    function hasTowerExpBuff() {
        return !!getEl(".char-buff-bar");
    }

    function getTowerAttemptInfo() {
        const freeText = getEl(".wap-info > strong:first-child")?.textContent?.trim();
        const hasFree = !!(freeText && freeText !== "0");
        const hasRevive = !!getEl(".revive-badge");
        return {
            available: hasFree || hasRevive,
            useRevive: !hasFree && hasRevive,
            freeRemaining: hasFree ? freeText : "0",
        };
    }

    async function towerUseExpPotion() {
        const cards = getEl(".inv-grid > .inv-card-consumable", true);
        if (!cards?.length) {
            log("背包里没有经验水", "err");
            return false;
        }
        for (const targetName of ["中瓶经验水", "小瓶经验水"]) {
            for (const card of cards) {
                const name = card.querySelector(".inv-item-name")?.textContent?.trim();
                if (name !== targetName) continue;
                const btn = card.querySelector(".inv-btn.inv-btn-use");
                if (btn && domClick(btn)) {
                    log(`已使用 ${targetName}`, "ok");
                    await sleep(appSettings.tower.expUseDelayMs);
                    return true;
                }
            }
        }
        log("背包里没有可用的经验水", "err");
        return false;
    }

    async function towerHostingTick() {
        if (!towerHosting) return;

        if (isInventoryPage() && towerPendingExpRefill) {
            const used = await towerUseExpPotion();
            towerPendingExpRefill = false;
            if (!used) {
                stopTowerHosting("经验水不足，斗塔托管已停止");
                return;
            }
            if (!(await gotoTowerPage())) {
                stopTowerHosting("跳转斗塔页失败，托管已停止");
            }
            return;
        }

        if (!isTowerPage()) return;

        if (appSettings.tower.autoExpPotion && !hasTowerExpBuff()) {
            log("经验加成已过期，去背包使用经验水…", "warn");
            towerPendingExpRefill = true;
            if (!(await gotoInventoryPage())) {
                towerPendingExpRefill = false;
                stopTowerHosting("跳转背包失败，斗塔托管已停止");
            }
            return;
        }

        const attempt = getTowerAttemptInfo();
        if (!attempt.available) {
            stopTowerHosting("免费次数与还魂丹均已用完，斗塔托管已停止");
            return;
        }

        const floorBtn = getEl(".tower-grid > button.tower-floor-btn:last-child");
        if (!floorBtn) {
            log("未找到斗塔挑战按钮", "warn");
            return;
        }

        safeClick(floorBtn);
        log(
            attempt.useRevive
                ? "斗塔挑战（还魂丹）"
                : `斗塔挑战（免费 ${attempt.freeRemaining} 次）`,
            "ok",
        );
        await sleep(appSettings.tower.clickDelayMs);

        if (attempt.useRevive) {
            const confirmBtn = getEl(".el-message-box .el-message-box__btns > button:last-child");
            if (confirmBtn) safeClick(confirmBtn);
            await sleep(400);
        }

        await sleep(appSettings.tower.battleWaitMs);

        if (getEl(".el-dialog.battle-dialog.battle-stage-dialog")) {
            await closeDialogs(2);
            await sleep(500);
        }
    }

    function startTowerHosting() {
        if (towerIntervalId) clearInterval(towerIntervalId);
        towerIntervalId = window.setInterval(async () => {
            if (!towerHosting || towerTickRunning) return;
            towerTickRunning = true;
            try {
                await towerHostingTick();
            } catch (err) {
                log(`斗塔托管异常：${err?.message || err}`, "err");
            } finally {
                towerTickRunning = false;
            }
        }, appSettings.tower.loopMs);
    }

    function stopTowerLoop() {
        if (towerIntervalId) {
            clearInterval(towerIntervalId);
            towerIntervalId = null;
        }
    }

    function stopTowerHosting(message) {
        if (!towerHosting) return;
        towerPendingExpRefill = false;
        stopTowerLoop();
        setTowerUi(false);
        if (message) log(message, "warn");
    }

    async function toggleTowerHosting() {
        if (taskRunning) {
            log("请先停止当前任务", "warn");
            return;
        }
        if (towerHosting) {
            sessionStorage.removeItem(TOWER_PENDING_KEY);
            stopTowerHosting("斗塔托管已关闭");
            return;
        }
        setTowerUi(true);
        log("斗塔托管已激活", "ok");

        if (!isTowerPage() || !getEl(".tower-grid, .tower-floor-btn")) {
            log("正在跳转斗塔页…", "ok");
            towerBtn.disabled = true;
            try {
                const ok = await gotoTowerPage(TOWER_PENDING_KEY);
                if (!ok) {
                    if (sessionStorage.getItem(TOWER_PENDING_KEY) === "1") return;
                    stopTowerHosting("未能进入斗塔页，托管已关闭");
                    return;
                }
            } finally {
                refreshToggleUi();
            }
        }
        startTowerHosting();
        towerHostingTick();
    }

    towerBtn.onclick = () => {
        toggleTowerHosting();
    };

    function isCasinoButtonEnabled(button) {
        if (!button || button.disabled || button.getAttribute("aria-disabled") === "true") {
            return false;
        }
        return !button.classList.contains("is-disabled");
    }

    function casinoClickWithCooldown(key, button) {
        const now = Date.now();
        if (
            !button ||
            !isCasinoButtonEnabled(button) ||
            (casinoLastActionKey === key && now - casinoLastActionAt < appSettings.casino.clickCooldownMs)
        ) {
            return false;
        }
        casinoLastActionKey = key;
        casinoLastActionAt = now;
        safeClick(button);
        return true;
    }

    function isCasinoHostRoomView() {
        return !!document.querySelector(".room-view .player-item.is-me.is-host");
    }

    function isCasinoInRoomView() {
        return !!document.querySelector(".room-view .player-item.is-me");
    }

    function runCasinoMemberLoop() {
        if (casinoClickWithCooldown("return-room", findCasinoReturnButton())) return true;
        if (casinoClickWithCooldown("submit-round", findCasinoSubmitButton())) return true;
        const me = document.querySelector(
            ".room-view .player-item.is-me.clickable, .room-view .player-item.is-me",
        );
        if (me && !me.classList.contains("is-ready")) {
            casinoClickWithCooldown("member-ready", me);
            return true;
        }
        return false;
    }

    function runCasinoHostLoop() {
        const stake = resolveCasinoStakeFromPage();
        if (stake && readCasinoHostExp() < stake) {
            stopCasinoHosting("经验不足，比大小托管已关闭");
            return;
        }
        if (stake && areCasinoPlayersReady() && readCasinoHostExp() >= stake) {
            if (casinoClickWithCooldown("start-game", findCasinoRoomStartButton())) return;
        }
        if (casinoClickWithCooldown("submit-round", findCasinoSubmitButton())) return;
        processCasinoMatchResult();
        casinoClickWithCooldown("return-room", findCasinoReturnButton());
    }

    function readCasinoHostExp() {
        const expNode = document.querySelector(
            ".room-view .players-section .player-item.is-me .player-exp-text",
        );
        const match = String(expNode?.textContent || "").match(/(\d+)/);
        return match ? Number(match[1]) : 0;
    }

    function areCasinoPlayersReady() {
        const players = Array.from(
            document.querySelectorAll(".room-view .players-section .players-list .player-item"),
        );
        return players.length >= 2 && players.every((player) => player.classList.contains("is-ready"));
    }

    function findCasinoRoomStartButton() {
        const button = document.querySelector(".room-view .room-controls .el-button");
        return button && isCasinoButtonEnabled(button) ? button : null;
    }

    function findCasinoSubmitButton() {
        const selectors = [
            ".game-view .game-actions .el-button",
            ".game-document .game-actions .el-button",
        ];
        for (const selector of selectors) {
            const buttons = Array.from(document.querySelectorAll(selector));
            const found = buttons.find(
                (button) => isCasinoButtonEnabled(button) && !button.closest(".result-info"),
            );
            if (found) return found;
        }
        return null;
    }

    function findCasinoReturnButton() {
        const selectors = [
            ".game-view .game-actions .result-info .el-button",
            ".game-document .game-actions .result-info .el-button",
            ".game-document .result-info .el-button",
        ];
        for (const selector of selectors) {
            const buttons = Array.from(document.querySelectorAll(selector));
            const found = buttons.find((button) => isCasinoButtonEnabled(button));
            if (found) return found;
        }
        return null;
    }

    function getCasinoLossLimit() {
        const limit = Number(appSettings.casino.lossLimit);
        return Number.isFinite(limit) && limit > 0 ? Math.round(limit) : 0;
    }

    function isCasinoBlacklistEnabled() {
        return !!appSettings.casino.blacklistEnabled;
    }

    function parseCasinoBlacklistUserIds(text) {
        const ids = new Set();
        String(text || "")
            .split(/[\s,，;；]+/)
            .map((part) => part.trim())
            .forEach((part) => {
                const num = Number(part);
                if (Number.isFinite(num) && num > 0) ids.add(Math.round(num));
            });
        return ids;
    }

    function readCasinoBlacklistUserIds() {
        return parseCasinoBlacklistUserIds(appSettings.casino.blacklistUserIds);
    }

    function formatCasinoBlacklistUserIds(ids) {
        return Array.from(ids)
            .sort((a, b) => a - b)
            .join("\n");
    }

    function rememberCasinoRoomPlayer(player) {
        const id = Number(player?.id);
        const username = String(player?.username || player?.nickname || "").trim();
        if (!Number.isFinite(id) || id <= 0 || !username) return;
        casinoRoomPlayerRegistry.set(username, id);
        casinoRoomPlayerRegistry.set(String(id), id);
    }

    function rememberCasinoRoomPlayers(players) {
        if (!Array.isArray(players)) return;
        players.forEach(rememberCasinoRoomPlayer);
    }

    function rememberCasinoRoomContext(room) {
        if (room?.id) casinoCurrentRoomId = String(room.id);
        rememberCasinoRoomPlayers(room?.players);
    }

    function resolveCasinoPlayerIdByUsername(username) {
        const key = String(username || "").trim();
        if (!key) return 0;
        const id = Number(casinoRoomPlayerRegistry.get(key));
        return Number.isFinite(id) && id > 0 ? Math.round(id) : 0;
    }

    function addPlayerToCasinoBlacklist(userId, username) {
        const id = Number(userId);
        if (!Number.isFinite(id) || id <= 0) {
            log(`加入黑名单失败：未识别 ${username || "该玩家"} 的用户 ID`, "err");
            return false;
        }
        const ids = readCasinoBlacklistUserIds();
        if (ids.has(id)) {
            log(`${username || `#${id}`} 已在赌场黑名单`, "warn");
            syncCasinoBlacklistButtons();
            return false;
        }
        ids.add(Math.round(id));
        appSettings.casino.blacklistUserIds = formatCasinoBlacklistUserIds(ids);
        if (!appSettings.casino.blacklistEnabled) {
            appSettings.casino.blacklistEnabled = true;
        }
        saveAppSettings(appSettings);
        const label = username || `#${id}`;
        log(`已加入赌场黑名单：${label} (#${id})`, "ok");
        syncCasinoBlacklistButtons();
        if (shouldHandleCasinoBlacklistKick()) {
            kickCasinoPlayerViaSocket(window.__dwqfmGameSocketIo, window.__dwqfmActiveGameSocket, {
                roomId: casinoCurrentRoomId,
                player: { id, username },
            });
        }
        return true;
    }

    function createCasinoBlacklistButton(playerId, username) {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "dwqfm-casino-black-btn";
        const blacklisted = playerId > 0 && isCasinoUserBlacklisted(playerId);
        btn.textContent = blacklisted ? "已黑" : "黑";
        btn.title = blacklisted ? "已在赌场黑名单" : "加入赌场黑名单";
        btn.disabled = blacklisted;
        if (playerId > 0) btn.dataset.playerId = String(playerId);
        if (username) btn.dataset.username = username;
        btn.addEventListener("click", (event) => {
            event.stopPropagation();
            event.preventDefault();
            const id =
                Number(btn.dataset.playerId) ||
                resolveCasinoPlayerIdByUsername(btn.dataset.username);
            addPlayerToCasinoBlacklist(id, btn.dataset.username || username);
        });
        return btn;
    }

    function syncCasinoBlacklistButtons() {
        if (!isCasinoHostRoomView()) {
            document.querySelectorAll(".dwqfm-casino-black-btn").forEach((el) => el.remove());
            return;
        }
        const items = document.querySelectorAll(".room-view .players-list .player-item");
        for (const item of items) {
            if (item.classList.contains("is-me")) continue;
            const username = item.querySelector(".player-nickname")?.textContent?.trim() || "";
            const kickBtn = Array.from(item.querySelectorAll("button")).find((btn) =>
                String(btn.textContent || "").includes("踢出"),
            );
            if (!kickBtn) continue;

            const playerId = resolveCasinoPlayerIdByUsername(username);
            let blackBtn = item.querySelector(".dwqfm-casino-black-btn");
            if (!blackBtn) {
                blackBtn = createCasinoBlacklistButton(playerId, username);
                kickBtn.insertAdjacentElement("afterend", blackBtn);
                continue;
            }
            const blacklisted = playerId > 0 && isCasinoUserBlacklisted(playerId);
            blackBtn.dataset.playerId = playerId > 0 ? String(playerId) : "";
            blackBtn.dataset.username = username;
            blackBtn.textContent = blacklisted ? "已黑" : "黑";
            blackBtn.title = blacklisted ? "已在赌场黑名单" : "加入赌场黑名单";
            blackBtn.disabled = blacklisted;
            if (kickBtn.nextElementSibling !== blackBtn) {
                kickBtn.insertAdjacentElement("afterend", blackBtn);
            }
        }
    }

    function installCasinoBlacklistButtonWatcher() {
        if (casinoBlacklistButtonObserver) return;
        const run = () => syncCasinoBlacklistButtons();
        casinoBlacklistButtonObserver = new MutationObserver(() => {
            window.requestAnimationFrame(run);
        });
        const observe = () => {
            const list = document.querySelector(".room-view .players-list");
            const target = list || document.body;
            if (!target) return;
            casinoBlacklistButtonObserver.observe(target, { childList: true, subtree: true });
            run();
        };
        if (document.body) observe();
        else document.addEventListener("DOMContentLoaded", observe, { once: true });
        window.setInterval(() => {
            if (document.querySelector(".room-view .players-list")) run();
        }, 1500);
    }

    function isCasinoUserBlacklisted(userId) {
        const id = Number(userId);
        if (!Number.isFinite(id) || id <= 0) return false;
        return readCasinoBlacklistUserIds().has(Math.round(id));
    }

    function getCasinoSelfUserId() {
        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            const id = Number(info.id || info.userId || info.user_id);
            return Number.isFinite(id) && id > 0 ? Math.round(id) : 0;
        } catch {
            return 0;
        }
    }

    function shouldHandleCasinoBlacklistKick() {
        return isCasinoBlacklistEnabled() && isCasinoHostRoomView();
    }

    function notifyCasinoPlayerJoined(socket, ws, payload) {
        const handler = window.__dwqfmOnCasinoPlayerJoined;
        if (typeof handler === "function") {
            handler(socket, ws, payload);
            return;
        }
        window.__dwqfmCasinoJoinQueue = window.__dwqfmCasinoJoinQueue || [];
        window.__dwqfmCasinoJoinQueue.push({ socket, ws, payload, at: Date.now() });
    }

    function flushCasinoPlayerJoinedQueue() {
        const queue = window.__dwqfmCasinoJoinQueue;
        if (!Array.isArray(queue) || !queue.length) return;
        const handler = window.__dwqfmOnCasinoPlayerJoined;
        if (typeof handler !== "function") return;
        const pending = queue.splice(0, queue.length);
        for (const item of pending) {
            if (Date.now() - item.at > 30000) continue;
            handler(item.socket, item.ws, item.payload);
        }
    }

    function emitCasinoSocketEvent(ws, eventName, payload) {
        if (!ws || ws.readyState !== WebSocket.OPEN) return false;
        ws.send(`42${JSON.stringify([eventName, payload])}`);
        return true;
    }

    function findCasinoPlayerKickButton(playerId, username) {
        const items = document.querySelectorAll(".room-view .players-list .player-item");
        for (const item of items) {
            if (item.classList.contains("is-me")) continue;
            const nick = item.querySelector(".player-nickname")?.textContent?.trim() || "";
            if (username && nick !== username) continue;
            const buttons = Array.from(item.querySelectorAll("button"));
            const kickBtn = buttons.find(
                (btn) =>
                    !btn.disabled &&
                    !btn.classList.contains("is-loading") &&
                    String(btn.textContent || "").includes("踢出"),
            );
            if (kickBtn) return kickBtn;
        }
        return null;
    }

    function kickCasinoPlayerViaDom(playerId, username, attempt = 0) {
        if (!isCasinoHostRoomView()) return false;
        const kickBtn = findCasinoPlayerKickButton(playerId, username);
        if (kickBtn) {
            safeClick(kickBtn);
            const label = username || `#${playerId}`;
            log(`黑名单：已点击踢出 ${label} (#${playerId})`, "warn");
            return true;
        }
        if (attempt < 8) {
            window.setTimeout(
                () => kickCasinoPlayerViaDom(playerId, username, attempt + 1),
                120 + attempt * 120,
            );
        }
        return false;
    }

    function kickCasinoPlayerViaSocket(socket, ws, payload) {
        const player = payload?.player;
        const playerId = Number(player?.id);
        const roomId = payload?.roomId;
        if (!playerId || !roomId) return false;

        const selfId = getCasinoSelfUserId();
        if (selfId && playerId === selfId) return false;
        if (!isCasinoUserBlacklisted(playerId)) return false;

        const kickPayload = {
            roomId,
            hostId: selfId,
            playerId,
        };
        const name = player?.username || player?.nickname || `#${playerId}`;
        const username = player?.username || player?.nickname || "";

        if (socket?.connected && typeof socket.emit === "function") {
            socket.emit("game_kick_player", kickPayload);
            log(`黑名单：已 emit 踢出 ${name} (#${playerId})`, "warn");
            kickCasinoPlayerViaDom(playerId, username);
            return true;
        }

        if (emitCasinoSocketEvent(ws, "game_kick_player", kickPayload)) {
            log(`黑名单：已 ws 踢出 ${name} (#${playerId})`, "warn");
            kickCasinoPlayerViaDom(playerId, username);
            return true;
        }

        if (kickCasinoPlayerViaDom(playerId, username)) return true;

        log(`黑名单踢人失败：未找到可用连接或踢出按钮（#${playerId}）`, "err");
        return false;
    }

    function processCasinoRoomSocketEvent(eventName, payload, socket, ws) {
        if (eventName === "game_player_joined") {
            if (payload?.roomId) casinoCurrentRoomId = String(payload.roomId);
            rememberCasinoRoomPlayer(payload?.player);
            syncCasinoBlacklistButtons();
            if (shouldHandleCasinoBlacklistKick()) {
                kickCasinoPlayerViaSocket(socket, ws, payload);
            }
            return;
        }
        if (eventName === "game_room_updated" || eventName === "game_room_joined") {
            rememberCasinoRoomContext(payload?.room);
            rememberLobbyRoomHosts([payload?.room].filter(Boolean));
            syncCasinoBlacklistButtons();
            return;
        }
        if (eventName === "game_rooms_list") {
            rememberLobbyRoomHosts(payload?.rooms);
            return;
        }
    }

    function handleCasinoPlayerJoinedPacket(socket, ws, payload) {
        processCasinoRoomSocketEvent("game_player_joined", payload, socket, ws);
    }

    function handleCasinoSocketIoMessage(socket, ws, rawData) {
        const raw = String(rawData || "");
        const events = ["game_player_joined", "game_room_updated", "game_room_joined", "game_rooms_list"];
        for (const eventName of events) {
            if (!raw.includes(`"${eventName}"`)) continue;
            const start = raw.indexOf(`["${eventName}"`);
            if (start < 0) continue;
            let packet;
            try {
                packet = JSON.parse(raw.slice(start));
            } catch {
                continue;
            }
            if (!Array.isArray(packet) || packet[0] !== eventName) continue;
            processCasinoRoomSocketEvent(eventName, packet[1], socket, ws);
        }
    }

    function bindCasinoBlacklistHandler() {
        window.__dwqfmOnCasinoPlayerJoined = handleCasinoPlayerJoinedPacket;
        flushCasinoPlayerJoinedQueue();
    }

    function patchCasinoSocketIoModuleSource(text) {
        const marker = "Object.assign(L,{Manager:F,Socket:ce,io:L,connect:L});export{";
        if (!text.includes(marker) || text.includes("__dwqfmWrapIo")) return text;
        const wrap = [
            "Object.assign(L,{Manager:F,Socket:ce,io:L,connect:L});",
            "function __dwqfmWrapIo(u,e){const s=L(u,e);",
            'if(s&&!s.__dwqfmCasinoWrapped){s.__dwqfmCasinoWrapped=!0;window.__dwqfmGameSocketIo=s;',
            'const oo=s.on.bind(s);s.on=function(ev,fn){if(ev==="game_player_joined"||ev==="game_room_updated"||ev==="game_room_joined"||ev==="game_rooms_list"||ev==="new_message"||ev==="batch_messages"||ev==="history_messages"||ev==="channel_history"||ev==="gang_history_messages"||ev==="new_gang_message"){return oo(ev,p=>{window.dispatchEvent(new CustomEvent(ev==="game_player_joined"||ev==="game_room_updated"||ev==="game_room_joined"||ev==="game_rooms_list"?"dwqfm-casino-room-event":"dwqfm-chat-user-event",{detail:{event:ev,payload:p,socket:s}}));return fn&&fn(p)})}return oo(ev,fn)};}',
            "return s}",
            "Object.assign(__dwqfmWrapIo,L);",
            "export{",
        ].join("");
        return text.replace(marker, wrap).replace(
            "L as connect,L as default,L as io",
            "__dwqfmWrapIo as connect,__dwqfmWrapIo as default,__dwqfmWrapIo as io",
        );
    }

    function installCasinoSocketInterceptor() {
        if (window.__dwqfmCasinoWsHook) return;
        window.__dwqfmCasinoWsHook = true;

        window.addEventListener("dwqfm-casino-room-event", (event) => {
            const detail = event?.detail || {};
            processCasinoRoomSocketEvent(detail.event, detail.payload, detail.socket, null);
        });

        if (!window.__dwqfmCasinoFetchHook && typeof window.fetch === "function") {
            window.__dwqfmCasinoFetchHook = true;
            const origFetch = window.fetch.bind(window);
            window.fetch = async function dwfmCasinoFetch(input, init) {
                const response = await origFetch(input, init);
                try {
                    const url = String(
                        typeof input === "string" ? input : input?.url || "",
                    );
                    if (!url.includes("DnBibYSk.js")) return response;
                    const text = await response.clone().text();
                    const patched = patchCasinoSocketIoModuleSource(text);
                    if (patched === text) return response;
                    return new Response(patched, {
                        status: response.status,
                        statusText: response.statusText,
                        headers: response.headers,
                    });
                } catch {
                    return response;
                }
            };
        }

        const OrigWebSocket = window.WebSocket;
        if (!OrigWebSocket) return;

        function trackGameSocket(ws, urlText) {
            if (ws.__dwqfmCasinoTracked) return;
            if (!/duanwuqiufenmao|socket\.io|\/socket\.io/i.test(urlText)) return;
            ws.__dwqfmCasinoTracked = true;
            window.__dwqfmActiveGameSocket = window.__dwqfmActiveGameSocket || ws;
            ws.addEventListener("message", (event) => {
                handleCasinoSocketIoMessage(window.__dwqfmGameSocketIo, ws, event.data);
            });
            ws.addEventListener("close", () => {
                if (window.__dwqfmActiveGameSocket === ws) {
                    window.__dwqfmActiveGameSocket = null;
                }
            });
        }

        if (!OrigWebSocket.prototype.__dwqfmCasinoMessageHook) {
            OrigWebSocket.prototype.__dwqfmCasinoMessageHook = true;
            const origAddEventListener = OrigWebSocket.prototype.addEventListener;
            OrigWebSocket.prototype.addEventListener = function casinoWsAddEventListener(
                type,
                listener,
                options,
            ) {
                if (type === "message" && typeof listener === "function") {
                    const wrapped = (event) => {
                        handleCasinoSocketIoMessage(
                            window.__dwqfmGameSocketIo,
                            this,
                            event?.data,
                        );
                        return listener.call(this, event);
                    };
                    return origAddEventListener.call(this, type, wrapped, options);
                }
                return origAddEventListener.call(this, type, listener, options);
            };
        }

        window.WebSocket = function DwfmCasinoWebSocket(url, protocols) {
            const ws =
                protocols !== undefined
                    ? new OrigWebSocket(url, protocols)
                    : new OrigWebSocket(url);
            trackGameSocket(ws, String(url || ""));
            return ws;
        };
        window.WebSocket.prototype = OrigWebSocket.prototype;
        Object.setPrototypeOf(window.WebSocket, OrigWebSocket);
        for (const key of Object.getOwnPropertyNames(OrigWebSocket)) {
            if (!(key in window.WebSocket)) {
                try {
                    window.WebSocket[key] = OrigWebSocket[key];
                } catch {
                    /* ignore */
                }
            }
        }
    }

    function resetCasinoSessionSelf() {
        casinoSessionSelf = createCasinoSelfBucket();
    }

    function isCasinoLossLimitReached() {
        const limit = getCasinoLossLimit();
        if (!limit) return false;
        return Number(casinoSessionSelf?.net) <= -limit;
    }

    function findCasinoLeaveRoomButton() {
        const selectors = [
            ".room-command-list .terminal-btn.danger",
            ".room-actions-card .terminal-btn.danger",
            ".room-view .room-actions .el-button",
            ".room-view .room-controls .el-button",
            ".room-view .room-header .el-button",
            ".game-lobby-shell .room-view button",
        ];
        for (const selector of selectors) {
            for (const btn of document.querySelectorAll(selector)) {
                if (!isCasinoButtonEnabled(btn)) continue;
                const text = casinoTextOf(btn);
                if (/离开房间|退出房间|返回大厅|^离开$|leave_room/i.test(text)) return btn;
            }
        }
        for (const label of ["离开房间", "退出房间", "返回大厅", "离开"]) {
            const btn = findButtonBySpanText(label);
            if (btn && isCasinoButtonEnabled(btn)) return btn;
        }
        return null;
    }

    function tryExitCasinoRoom() {
        return casinoClickWithCooldown("leave-room", findCasinoLeaveRoomButton());
    }

    function handleCasinoLossLimitReached() {
        const limit = getCasinoLossLimit();
        tryExitCasinoRoom();
        stopCasinoHosting(`累计净亏损已达 ${limit} 经验上限，已退出房间并关闭托管`);
    }

    function injectCasinoStyle() {
        if (document.getElementById(CASINO_STYLE_ID)) return;
        const style = document.createElement("style");
        style.id = CASINO_STYLE_ID;
        style.textContent = `
#${CASINO_TOGGLE_ID},
#${CASINO_PANEL_TOGGLE_ID} {
position: fixed;
right: 18px;
z-index: 2147483647;
border: none;
border-radius: 999px;
color: #fff;
font-size: 13px;
font-weight: 800;
cursor: pointer;
}
#${CASINO_TOGGLE_ID} {
bottom: 18px;
padding: 10px 14px;
background: linear-gradient(135deg, #b45309 0%, #f59e0b 100%);
box-shadow: 0 14px 30px rgba(180, 83, 9, 0.28);
}
#${CASINO_TOGGLE_ID}.is-off {
background: linear-gradient(135deg, #4b5563 0%, #6b7280 100%);
box-shadow: 0 14px 30px rgba(75, 85, 99, 0.28);
}
#${CASINO_PANEL_ID} {
position: fixed;
right: 18px;
bottom: 72px;
z-index: 2147483646;
width: min(520px, calc(100vw - 24px));
border: 1px solid rgba(148, 163, 184, 0.22);
border-radius: 18px;
background: linear-gradient(180deg, rgba(15, 23, 42, 0.96), rgba(30, 41, 59, 0.96));
color: #e2e8f0;
box-shadow: 0 18px 42px rgba(15, 23, 42, 0.34);
overflow: hidden;
backdrop-filter: blur(10px);
}
#${CASINO_PANEL_ID}.is-hidden,
#${CASINO_PANEL_TOGGLE_ID}.is-hidden,
#${CASINO_TOGGLE_ID}.dwqfm-casino-inactive,
#${CASINO_PANEL_ID}.dwqfm-casino-inactive,
#${CASINO_PANEL_TOGGLE_ID}.dwqfm-casino-inactive {
display: none;
}
.dwqfm-casino-black-btn {
margin-left: 6px;
padding: 0 8px;
min-height: 24px;
border: 1px solid rgba(239, 68, 68, 0.45);
border-radius: 4px;
background: rgba(127, 29, 29, 0.35);
color: #fecaca;
font-size: 12px;
font-weight: 700;
line-height: 22px;
cursor: pointer;
vertical-align: middle;
}
.dwqfm-casino-black-btn:hover:not(:disabled) {
background: rgba(185, 28, 28, 0.55);
color: #fff1f2;
}
.dwqfm-casino-black-btn:disabled {
opacity: 0.58;
cursor: default;
}
.qpet-rival-header {
display: flex;
align-items: center;
justify-content: space-between;
gap: 12px;
padding: 12px 14px;
background: rgba(255, 255, 255, 0.04);
cursor: move;
user-select: none;
}
.qpet-rival-title {
margin: 0;
font-size: 15px;
font-weight: 800;
color: #f8fafc;
}
.qpet-rival-actions {
display: flex;
gap: 8px;
}
.qpet-rival-action {
border: none;
background: rgba(148, 163, 184, 0.18);
color: #e2e8f0;
width: 28px;
height: 28px;
border-radius: 999px;
cursor: pointer;
font-size: 14px;
line-height: 1;
}
.qpet-rival-body {
padding: 12px 14px 14px;
}
.qpet-rival-toolbar {
display: flex;
justify-content: space-between;
align-items: center;
gap: 10px;
margin-bottom: 10px;
}
.qpet-rival-left {
display: flex;
flex-wrap: wrap;
align-items: center;
gap: 8px;
}
.qpet-rival-view {
display: flex;
gap: 6px;
}
.qpet-rival-view-btn {
border: none;
border-radius: 999px;
padding: 6px 10px;
background: rgba(148, 163, 184, 0.14);
color: #cbd5e1;
font-size: 12px;
font-weight: 700;
cursor: pointer;
}
.qpet-rival-view-btn.is-active {
background: rgba(16, 185, 129, 0.22);
color: #d1fae5;
}
.qpet-rival-actions-inline {
display: flex;
align-items: center;
gap: 6px;
}
.qpet-rival-sort {
display: flex;
flex-wrap: wrap;
gap: 6px;
}
.qpet-rival-sort-btn {
border: none;
border-radius: 999px;
padding: 6px 10px;
background: rgba(148, 163, 184, 0.14);
color: #cbd5e1;
font-size: 12px;
font-weight: 700;
cursor: pointer;
}
.qpet-rival-sort-btn.is-active {
background: rgba(245, 158, 11, 0.22);
color: #fef3c7;
}
.qpet-rival-clear {
border: none;
border-radius: 999px;
padding: 6px 10px;
background: rgba(248, 113, 113, 0.16);
color: #fecaca;
font-size: 12px;
font-weight: 700;
cursor: pointer;
}
.qpet-rival-refresh {
border: none;
border-radius: 999px;
padding: 6px 10px;
background: rgba(16, 185, 129, 0.16);
color: #d1fae5;
font-size: 12px;
font-weight: 700;
cursor: pointer;
}
.qpet-rival-direction {
border: none;
border-radius: 999px;
padding: 6px 10px;
background: rgba(59, 130, 246, 0.16);
color: #bfdbfe;
font-size: 12px;
font-weight: 700;
cursor: pointer;
}
.qpet-rival-summary {
margin-bottom: 8px;
color: #cbd5e1;
font-size: 12px;
}
.qpet-rival-self {
margin-bottom: 10px;
padding: 8px 10px;
border-radius: 12px;
background: rgba(59, 130, 246, 0.1);
border: 1px solid rgba(96, 165, 250, 0.24);
}
.qpet-rival-self-title {
font-size: 12px;
font-weight: 700;
color: #93c5fd;
margin-bottom: 4px;
}
.qpet-rival-self-line {
font-size: 12px;
color: #e2e8f0;
line-height: 1.45;
}
.qpet-rival-self-line .qpet-rival-net.is-positive {
color: #4ade80;
font-weight: 700;
}
.qpet-rival-self-line .qpet-rival-net.is-negative {
color: #f87171;
font-weight: 700;
}
.qpet-rival-table {
display: grid;
gap: 6px;
max-height: 446px;
overflow-y: auto;
padding-right: 4px;
}
.qpet-rival-row {
display: grid;
grid-template-columns: 34px minmax(110px, 1.4fr) 58px 92px 84px;
gap: 8px;
align-items: center;
padding: 8px 10px;
border-radius: 12px;
background: rgba(255, 255, 255, 0.04);
font-size: 12px;
}
.qpet-rival-row.is-head {
background: rgba(148, 163, 184, 0.12);
color: #f8fafc;
font-weight: 700;
}
.qpet-rival-name {
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;
}
.qpet-rival-net.is-positive {
color: #fde68a;
}
.qpet-rival-net.is-negative {
color: #fca5a5;
}
#${CASINO_PANEL_TOGGLE_ID} {
bottom: 72px;
width: 56px;
height: 56px;
background: linear-gradient(135deg, #0f172a 0%, #334155 100%);
box-shadow: 0 16px 36px rgba(15, 23, 42, 0.28);
}`;
        document.head.appendChild(style);
    }

    function casinoTextOf(node) {
        return node ? String(node.textContent || "").replace(/\s+/g, " ").trim() : "";
    }

    function normalizeCasinoPlayerName(name) {
        return casinoTextOf({ textContent: String(name || "") }).slice(0, 8);
    }

    function getCasinoSelfNameCandidates() {
        const candidates = [];
        const push = (name) => {
            const normalized = normalizeCasinoPlayerName(name);
            if (normalized && !candidates.includes(normalized)) candidates.push(normalized);
        };

        const nickname = document.querySelector(".room-view .player-item.is-me .player-nickname");
        if (nickname) push(nickname.textContent);

        const legacyName = document.querySelector(".room-view .player-item.is-me .player-name");
        if (legacyName) {
            push(legacyName.textContent);
            push(String(legacyName.textContent || "").replace(/房主|我|AI/g, ""));
        }

        if (casinoCachedSelfName) push(casinoCachedSelfName);

        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            push(info.nickname);
            push(info.username);
            push(info.name);
        } catch {
            /* ignore */
        }

        return candidates;
    }

    function findCasinoSelfPlayer(players) {
        const candidates = getCasinoSelfNameCandidates();
        if (!candidates.length) return null;
        return (
            players.find((player) => {
                const display = normalizeCasinoPlayerName(player.name);
                return candidates.some(
                    (self) =>
                        display === self ||
                        (display &&
                            self &&
                            (display.startsWith(self) || self.startsWith(display))),
                );
            }) || null
        );
    }

    function readCasinoStorage(key, fallback) {
        try {
            const raw = localStorage.getItem(key);
            if (raw === null) return fallback;
            return JSON.parse(raw);
        } catch {
            return fallback;
        }
    }

    function writeCasinoStorage(key, value) {
        try {
            localStorage.setItem(key, JSON.stringify(value));
        } catch {
            /* ignore */
        }
    }

    function getCasinoTodayKey() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, "0");
        const d = String(now.getDate()).padStart(2, "0");
        return `${y}-${m}-${d}`;
    }

    function readCasinoViewMode() {
        const mode = readCasinoStorage(CASINO_VIEW_MODE_KEY, "today");
        return CASINO_VIEW_OPTIONS.some((item) => item.key === mode) ? mode : "today";
    }

    function saveCasinoViewMode(mode) {
        writeCasinoStorage(CASINO_VIEW_MODE_KEY, mode);
    }

    function readCasinoSortMode() {
        const mode = readCasinoStorage(CASINO_SORT_MODE_KEY, "plays");
        return CASINO_SORT_OPTIONS.some((item) => item.key === mode) ? mode : "plays";
    }

    function saveCasinoSortMode(mode) {
        writeCasinoStorage(CASINO_SORT_MODE_KEY, mode);
    }

    function readCasinoSortDirection() {
        return readCasinoStorage(CASINO_SORT_DIRECTION_KEY, "desc") === "asc" ? "asc" : "desc";
    }

    function saveCasinoSortDirection(direction) {
        writeCasinoStorage(CASINO_SORT_DIRECTION_KEY, direction === "asc" ? "asc" : "desc");
    }

    function readCasinoPanelState() {
        const state = readCasinoStorage(CASINO_PANEL_STATE_KEY, {});
        return {
            x: Number.isFinite(Number(state?.x)) ? Number(state.x) : null,
            y: Number.isFinite(Number(state?.y)) ? Number(state.y) : null,
            collapsed: state?.collapsed === true,
            collapsedX: Number.isFinite(Number(state?.collapsedX)) ? Number(state.collapsedX) : null,
            collapsedY: Number.isFinite(Number(state?.collapsedY)) ? Number(state.collapsedY) : null,
        };
    }

    function saveCasinoPanelState(patch) {
        const next = { ...readCasinoPanelState(), ...patch };
        writeCasinoStorage(CASINO_PANEL_STATE_KEY, next);
        return next;
    }

    function readCasinoStatsStore() {
        const fallback = {
            lifetime: { opponents: {}, self: createCasinoSelfBucket() },
            today: { date: getCasinoTodayKey(), opponents: {}, self: createCasinoSelfBucket() },
            processedSignatures: [],
        };
        const value = readCasinoStorage(CASINO_STATS_KEY, fallback);
        const store = {
            lifetime: {
                opponents: value?.lifetime?.opponents || value?.opponents || {},
                self: { ...createCasinoSelfBucket(), ...(value?.lifetime?.self || {}) },
            },
            today: {
                date: value?.today?.date || getCasinoTodayKey(),
                opponents: value?.today?.opponents || {},
                self: { ...createCasinoSelfBucket(), ...(value?.today?.self || {}) },
            },
            processedSignatures: Array.isArray(value?.processedSignatures) ? value.processedSignatures : [],
        };
        if (store.today.date !== getCasinoTodayKey()) {
            store.today = {
                date: getCasinoTodayKey(),
                opponents: {},
                self: createCasinoSelfBucket(),
            };
        }
        return store;
    }

    function saveCasinoStatsStore(store) {
        writeCasinoStorage(CASINO_STATS_KEY, store);
    }

    function refreshCasinoSelfName() {
        const candidates = getCasinoSelfNameCandidates();
        if (candidates.length) casinoCachedSelfName = candidates[0];
        return casinoCachedSelfName;
    }

    function getCasinoSelfName() {
        refreshCasinoSelfName();
        return casinoCachedSelfName || getCasinoSelfNameCandidates()[0] || "";
    }

    function buildCasinoMatchSignature(players, resultText) {
        const names = players.map((player) => player.name).join("|");
        const totals = players.map((player) => player.total).join("|");
        return `${names}::${totals}::${resultText}`;
    }

    function parseCasinoGameResult() {
        const doc = document.querySelector(".game-document");
        if (!doc) return null;

        const resultNode = doc.querySelector(".result-info .result-value");
        if (!resultNode) return null;

        const resultText = casinoTextOf(resultNode);
        if (!resultText) return null;

        const names = Array.from(doc.querySelectorAll(".table-header .col-player")).map(
            (node, index) => casinoTextOf(node) || `玩家${index + 1}`,
        );
        const totals = Array.from(doc.querySelectorAll(".table-footer .col-player.total")).map(
            (node) => Number(casinoTextOf(node)) || 0,
        );
        const rows = Array.from(doc.querySelectorAll(".table-body .table-row"));

        if (names.length < 2 || names.length > 5 || totals.length !== names.length) return null;

        const players = names.map((name, index) => ({
            name: normalizeCasinoPlayerName(name),
            total: totals[index],
            dice: rows.map((row) => {
                const value = Number(casinoTextOf(row.querySelectorAll(".col-player")[index]));
                return Number.isFinite(value) ? value : 0;
            }),
        }));

        const selfPlayer = findCasinoSelfPlayer(players);

        return {
            players,
            resultText,
            signature: buildCasinoMatchSignature(players, resultText),
            betAmount: resolveCasinoBetAmountForStats({
                resultText,
                players,
                selfPlayer,
            }),
            selfProfit: parseCasinoProfitFromResultText(resultText),
            selfPlayer,
        };
    }

    function createCasinoOpponentBucket(name) {
        return { name, plays: 0, wins: 0, losses: 0, draws: 0, income: 0, expense: 0, net: 0 };
    }

    function createCasinoSelfBucket() {
        return { plays: 0, wins: 0, losses: 0, draws: 0, income: 0, expense: 0, net: 0 };
    }

    function getCasinoSelfStats(viewMode = readCasinoViewMode()) {
        const store = readCasinoStatsStore();
        return viewMode === "today" ? store.today.self : store.lifetime.self;
    }

    function formatCasinoSelfStatsHtml(selfStats, viewLabel, sessionStats = casinoSessionSelf, lossLimit = getCasinoLossLimit()) {
        const selfName = getCasinoSelfName() || "我";
        const netClass = selfStats.net > 0 ? "is-positive" : selfStats.net < 0 ? "is-negative" : "";
        const netText = `${selfStats.net > 0 ? "+" : ""}${selfStats.net}`;
        const sessionNetClass =
            sessionStats.net > 0 ? "is-positive" : sessionStats.net < 0 ? "is-negative" : "";
        const sessionNetText = `${sessionStats.net > 0 ? "+" : ""}${sessionStats.net}`;
        const limitText = lossLimit > 0 ? `${lossLimit}` : "未设置";
        const sessionLine = sessionStats.plays
            ? `本场：场次 ${sessionStats.plays} · 胜 ${sessionStats.wins} / 负 ${sessionStats.losses} / 平 ${sessionStats.draws} · 净盈亏 <span class="qpet-rival-net ${sessionNetClass}">${sessionNetText}</span> · 止损 ${limitText}`
            : `本场：暂无对局 · 止损 ${limitText}`;
        if (!selfStats.plays) {
            return `<div class="qpet-rival-self-title">我的收益（${viewLabel}）</div>
<div class="qpet-rival-self-line">${selfName}：暂无对局记录</div>
<div class="qpet-rival-self-line">${sessionLine}</div>`;
        }
        return `<div class="qpet-rival-self-title">我的收益（${viewLabel}）</div>
<div class="qpet-rival-self-line">${selfName}：场次 ${selfStats.plays} · 胜 ${selfStats.wins} / 负 ${selfStats.losses} / 平 ${selfStats.draws} · 盈利 +${selfStats.income} · 亏损 ${selfStats.expense} · 净盈亏 <span class="qpet-rival-net ${netClass}">${netText}</span></div>
<div class="qpet-rival-self-line">${sessionLine}</div>`;
    }

    function getCasinoPlayerProfit(player, players, stake) {
        const bet = Number(stake);
        if (!Number.isFinite(bet) || bet <= 0) return null;
        const maxTotal = Math.max(...players.map((item) => item.total));
        const winners = players.filter((item) => item.total === maxTotal);
        const losersCount = players.length - winners.length;
        if (!winners.length || !losersCount) return 0;
        if (player.total !== maxTotal) return -bet;
        if (players.length === 2 && winners.length > 1) return 0;
        return Math.floor((bet * losersCount) / winners.length);
    }

    function buildCasinoPlayerProfits(players, selfPlayer, selfProfit, stake) {
        if (!selfPlayer || !players?.length) return null;
        const effectiveStake = reconcileCasinoStakeForStats(stake, selfProfit, players, selfPlayer);
        const profits = new Map();

        if (selfProfit != null && Number.isFinite(selfProfit)) {
            profits.set(selfPlayer.name, selfProfit);
            const others = players.filter((player) => player.name !== selfPlayer.name);
            if (!others.length) return profits;
            if (selfProfit === 0) {
                for (const player of others) profits.set(player.name, 0);
                return profits;
            }

            if (players.length === 2) {
                profits.set(others[0].name, -selfProfit);
                return profits;
            }

            const weights = others.map((player) => {
                const raw = getCasinoPlayerProfit(player, players, effectiveStake);
                return {
                    player,
                    weight: raw == null ? 0 : Math.abs(raw) || 1,
                    sign: raw == null || raw === 0 ? 0 : raw > 0 ? 1 : -1,
                };
            });
            const targetTotal = -selfProfit;
            const positivePool = weights.filter((item) => item.sign > 0);
            const negativePool = weights.filter((item) => item.sign < 0);
            const zeroPool = weights.filter((item) => item.sign === 0);

            if (targetTotal > 0 && positivePool.length) {
                distributeCasinoProfitPool(profits, positivePool, targetTotal);
            } else if (targetTotal < 0 && negativePool.length) {
                distributeCasinoProfitPool(profits, negativePool, targetTotal);
            } else if (negativePool.length) {
                distributeCasinoProfitPool(profits, negativePool, targetTotal);
            } else if (positivePool.length) {
                distributeCasinoProfitPool(profits, positivePool, targetTotal);
            } else {
                for (const item of zeroPool) profits.set(item.player.name, 0);
            }
            return profits;
        }

        if (!effectiveStake) return null;
        for (const player of players) {
            profits.set(player.name, getCasinoPlayerProfit(player, players, effectiveStake));
        }
        return profits;
    }

    function distributeCasinoProfitPool(profits, pool, targetTotal) {
        const weightSum = pool.reduce((sum, item) => sum + item.weight, 0) || pool.length;
        let assigned = 0;
        pool.forEach((item, index) => {
            if (index === pool.length - 1) {
                profits.set(item.player.name, targetTotal - assigned);
                return;
            }
            const share = Math.trunc((targetTotal * item.weight) / weightSum);
            profits.set(item.player.name, share);
            assigned += share;
        });
    }

    function applyCasinoProfitToBucket(bucket, profit) {
        if (profit == null || !Number.isFinite(profit)) return;
        bucket.plays += 1;
        if (profit > 0) {
            bucket.wins += 1;
            bucket.income += profit;
        } else if (profit < 0) {
            bucket.losses += 1;
            bucket.expense += Math.abs(profit);
        } else {
            bucket.draws += 1;
        }
        bucket.net = bucket.income - bucket.expense;
    }

    function applyCasinoMatchToBucket(opponents, player, profit) {
        if (profit == null) return;
        const bucket = opponents[player.name] || createCasinoOpponentBucket(player.name);
        applyCasinoProfitToBucket(bucket, profit);
        opponents[player.name] = bucket;
    }

    function applyCasinoMatchToSelf(selfBucket, profit) {
        applyCasinoProfitToBucket(selfBucket, profit);
    }

    function resolveCasinoPlayerProfit(player, players, stake, selfPlayer, selfProfit) {
        const profits = buildCasinoPlayerProfits(players, selfPlayer, selfProfit, stake);
        if (!profits) return getCasinoPlayerProfit(player, players, stake);
        if (!profits.has(player.name)) return getCasinoPlayerProfit(player, players, stake);
        return profits.get(player.name);
    }

    function getCasinoRankedOpponents(
        sortMode = readCasinoSortMode(),
        sortDirection = readCasinoSortDirection(),
        viewMode = readCasinoViewMode(),
    ) {
        const store = readCasinoStatsStore();
        const factor = sortDirection === "asc" ? -1 : 1;
        const source = viewMode === "today" ? store.today.opponents : store.lifetime.opponents;
        const ranked = Object.values(source).sort((a, b) => {
            if (b[sortMode] !== a[sortMode]) return (b[sortMode] - a[sortMode]) * factor;
            if (b.plays !== a.plays) return (b.plays - a.plays) * factor;
            if (b.net !== a.net) return (b.net - a.net) * factor;
            if (b.wins !== a.wins) return (b.wins - a.wins) * factor;
            return a.name.localeCompare(b.name, "zh-CN");
        });
        return viewMode === "today" ? ranked : ranked.slice(0, CASINO_MAX_RANK_COUNT);
    }

    function processCasinoMatchResult() {
        const game = parseCasinoGameResult();
        if (!game) return false;

        const store = readCasinoStatsStore();
        if (store.processedSignatures.includes(game.signature)) return false;

        const selfPlayer = game.selfPlayer || findCasinoSelfPlayer(game.players);
        if (!selfPlayer) return false;

        const profitMap =
            buildCasinoPlayerProfits(
                game.players,
                selfPlayer,
                game.selfProfit,
                game.betAmount,
            ) || new Map();
        const selfProfit = profitMap.get(selfPlayer.name);
        if (selfProfit == null && !game.betAmount) return false;

        game.players
            .filter((player) => player.name !== selfPlayer.name)
            .forEach((player) => {
                const profit = profitMap.get(player.name);
                applyCasinoMatchToBucket(store.lifetime.opponents, player, profit);
                applyCasinoMatchToBucket(store.today.opponents, player, profit);
            });
        applyCasinoMatchToSelf(store.lifetime.self, selfProfit);
        applyCasinoMatchToSelf(store.today.self, selfProfit);
        applyCasinoMatchToSelf(casinoSessionSelf, selfProfit);

        store.processedSignatures = [game.signature, ...store.processedSignatures].slice(
            0,
            CASINO_MAX_SIGNATURES,
        );
        saveCasinoStatsStore(store);
        if (isCasinoStatsPanelExpanded()) {
            renderCasinoStatsPanel();
        }
        if (isCasinoLossLimitReached()) {
            handleCasinoLossLimitReached();
        }
        return true;
    }

    function updateCasinoOverlayVisibility() {
        const hostToggle = document.getElementById(CASINO_TOGGLE_ID);
        const panel = document.getElementById(CASINO_PANEL_ID);
        const panelToggle = document.getElementById(CASINO_PANEL_TOGGLE_ID);
        const hidden = !casinoHosting;

        for (const el of [hostToggle, panel, panelToggle]) {
            el?.classList.toggle("dwqfm-casino-inactive", hidden);
        }

        if (!hidden && (panel || panelToggle)) {
            applyCasinoPanelVisibility(readCasinoPanelState());
        }
    }

    function ensureCasinoFloatToggle() {
        let toggle = document.getElementById(CASINO_TOGGLE_ID);
        if (!toggle) {
            toggle = document.createElement("button");
            toggle.id = CASINO_TOGGLE_ID;
            toggle.type = "button";
            toggle.addEventListener("click", () => {
                toggleCasinoHosting();
            });
            document.body.appendChild(toggle);
        }
        return toggle;
    }

    function renderCasinoFloatToggle() {
        if (!document.body || !casinoHosting) {
            updateCasinoOverlayVisibility();
            return;
        }
        injectCasinoStyle();
        const toggle = ensureCasinoFloatToggle();
        toggle.classList.toggle("is-off", !casinoHosting);
        const stake = readCasinoStake();
        toggle.textContent = casinoHosting
            ? `比大小托管: 开${stake ? `·${stake}` : ""}`
            : "比大小托管: 关";
        updateCasinoOverlayVisibility();
    }

    function clampCasinoPanelPosition(panel, x, y) {
        const margin = 8;
        return {
            x: Math.min(Math.max(margin, x), window.innerWidth - panel.offsetWidth - margin),
            y: Math.min(Math.max(margin, y), window.innerHeight - panel.offsetHeight - margin),
        };
    }

    function applyCasinoPanelPosition(panel, state) {
        if (state.x == null || state.y == null) {
            panel.style.left = "";
            panel.style.top = "";
            panel.style.right = "18px";
            panel.style.bottom = "72px";
            return;
        }
        const next = clampCasinoPanelPosition(panel, state.x, state.y);
        panel.style.left = `${next.x}px`;
        panel.style.top = `${next.y}px`;
        panel.style.right = "auto";
        panel.style.bottom = "auto";
    }

    function applyCasinoTogglePosition(toggle, state) {
        if (state.collapsedX == null || state.collapsedY == null) {
            toggle.style.left = "";
            toggle.style.top = "";
            toggle.style.right = "18px";
            toggle.style.bottom = "72px";
            return;
        }
        const width = toggle.offsetWidth || 56;
        const height = toggle.offsetHeight || 56;
        const margin = 8;
        const x = Math.min(Math.max(margin, state.collapsedX), window.innerWidth - width - margin);
        const y = Math.min(Math.max(margin, state.collapsedY), window.innerHeight - height - margin);
        toggle.style.left = `${x}px`;
        toggle.style.top = `${y}px`;
        toggle.style.right = "auto";
        toggle.style.bottom = "auto";
    }

    function ensureCasinoStatsPanel() {
        let panel = document.getElementById(CASINO_PANEL_ID);
        let toggle = document.getElementById(CASINO_PANEL_TOGGLE_ID);

        if (!panel) {
            panel = document.createElement("section");
            panel.id = CASINO_PANEL_ID;
            panel.innerHTML = `
<div class="qpet-rival-header" data-role="drag-handle">
<h3 class="qpet-rival-title">赌场统计</h3>
<div class="qpet-rival-actions">
<button class="qpet-rival-action" type="button" data-action="collapse">−</button>
</div>
</div>
<div class="qpet-rival-body">
<div class="qpet-rival-toolbar">
<div class="qpet-rival-left">
<div class="qpet-rival-view"></div>
<div class="qpet-rival-sort"></div>
</div>
<div class="qpet-rival-actions-inline">
<button class="qpet-rival-direction" type="button" data-action="toggle-direction">降序</button>
<button class="qpet-rival-refresh" type="button" data-action="refresh-stats">刷新</button>
<button class="qpet-rival-clear" type="button" data-action="clear-stats">清空</button>
</div>
</div>
<div class="qpet-rival-summary"></div>
<div class="qpet-rival-self"></div>
<div class="qpet-rival-table"></div>
</div>`;
            document.body.appendChild(panel);
        }

        if (!toggle) {
            toggle = document.createElement("button");
            toggle.id = CASINO_PANEL_TOGGLE_ID;
            toggle.type = "button";
            toggle.textContent = "榜";
            toggle.addEventListener("click", () => {
                renderCasinoStatsPanel();
                const state = saveCasinoPanelState({ collapsed: false });
                applyCasinoPanelVisibility(state);
            });
            document.body.appendChild(toggle);
        }

        const title = panel.querySelector(".qpet-rival-title");
        if (title) title.textContent = "赌场统计";
        const body = panel.querySelector(".qpet-rival-body");
        if (body && !panel.querySelector(".qpet-rival-self")) {
            const summary = panel.querySelector(".qpet-rival-summary");
            const selfArea = document.createElement("div");
            selfArea.className = "qpet-rival-self";
            if (summary?.nextSibling) {
                body.insertBefore(selfArea, summary.nextSibling);
            } else {
                body.appendChild(selfArea);
            }
        }

        return { panel, toggle };
    }

    function applyCasinoPanelVisibility(state) {
        const { panel, toggle } = ensureCasinoStatsPanel();
        panel.classList.toggle("is-hidden", state.collapsed);
        toggle.classList.toggle("is-hidden", !state.collapsed);
        applyCasinoPanelPosition(panel, state);
        applyCasinoTogglePosition(toggle, state);
    }

    function isCasinoStatsPanelExpanded() {
        return readCasinoPanelState().collapsed !== true;
    }

    function renderCasinoStatsPanel() {
        if (!document.body || !casinoHosting) {
            updateCasinoOverlayVisibility();
            return;
        }
        injectCasinoStyle();
        const { panel } = ensureCasinoStatsPanel();
        const sortMode = readCasinoSortMode();
        const sortDirection = readCasinoSortDirection();
        const viewMode = readCasinoViewMode();
        const ranked = getCasinoRankedOpponents(sortMode, sortDirection, viewMode);
        const store = readCasinoStatsStore();
        const todayOpponentCount = Object.keys(store.today?.opponents || {}).length;
        const lifetimeOpponentCount = Object.keys(store.lifetime?.opponents || {}).length;
        const todayPositiveCount = Object.values(store.today?.opponents || {}).filter(
            (item) => Number(item?.net) > 0,
        ).length;
        const lifetimePositiveCount = Object.values(store.lifetime?.opponents || {}).filter(
            (item) => Number(item?.net) > 0,
        ).length;
        const selfStats = viewMode === "today" ? store.today.self : store.lifetime.self;
        const lossLimit = getCasinoLossLimit();
        const sessionNetText = `${casinoSessionSelf.net > 0 ? "+" : ""}${casinoSessionSelf.net}`;
        const summary = panel.querySelector(".qpet-rival-summary");
        const selfArea = panel.querySelector(".qpet-rival-self");
        const table = panel.querySelector(".qpet-rival-table");
        const view = panel.querySelector(".qpet-rival-view");
        const sort = panel.querySelector(".qpet-rival-sort");
        const directionButton = panel.querySelector('[data-action="toggle-direction"]');
        if (!summary || !selfArea || !table || !view || !sort || !directionButton) return;

        view.innerHTML = CASINO_VIEW_OPTIONS.map(
            (item) =>
                `<button class="qpet-rival-view-btn ${item.key === viewMode ? "is-active" : ""}" type="button" data-action="view" data-view="${item.key}">${item.label}</button>`,
        ).join("");

        sort.innerHTML = CASINO_SORT_OPTIONS.map(
            (item) =>
                `<button class="qpet-rival-sort-btn ${item.key === sortMode ? "is-active" : ""}" type="button" data-action="sort" data-sort="${item.key}">${item.label}</button>`,
        ).join("");
        directionButton.textContent = sortDirection === "asc" ? "升序" : "降序";

        const currentLabel =
            CASINO_SORT_OPTIONS.find((item) => item.key === sortMode)?.label || "总场次";
        const viewLabel = CASINO_VIEW_OPTIONS.find((item) => item.key === viewMode)?.label || "今日";
        const displayScope =
            viewMode === "today" ? "展示全部" : `展示前 ${CASINO_MAX_RANK_COUNT} 名`;
        const stakeText = casinoHosting ? `当前底注 ${formatCasinoStakeText()}` : "当前底注未识别";
        const selfNetText = selfStats.plays ? `${selfStats.net > 0 ? "+" : ""}${selfStats.net}` : "0";
        const lossLimitText = lossLimit > 0 ? `${lossLimit}` : "未设置";
        const blacklistCount = readCasinoBlacklistUserIds().size;
        const blacklistText = isCasinoBlacklistEnabled()
            ? `黑名单 ${blacklistCount} 人`
            : "黑名单未启用";
        summary.textContent = `${viewLabel}按${currentLabel}${sortDirection === "asc" ? "升序" : "降序"}，${displayScope}。本场盈亏 ${sessionNetText}（上限 ${lossLimitText}）；${blacklistText}；我的净盈亏 ${selfNetText}；今日对手 ${todayOpponentCount} 人，盈利为正 ${todayPositiveCount} 人；累计对手 ${lifetimeOpponentCount} 人，盈利为正 ${lifetimePositiveCount} 人。${stakeText}`;
        selfArea.innerHTML = formatCasinoSelfStatsHtml(selfStats, viewLabel, casinoSessionSelf, lossLimit);

        const rows = [
            `<div class="qpet-rival-row is-head">
<div>#</div>
<div>玩家</div>
<div>场次</div>
<div>胜 / 负 / 平</div>
<div>盈亏</div>
</div>`,
        ];

        if (!ranked.length) {
            rows.push(
                `<div class="qpet-rival-row"><div>—</div><div class="qpet-rival-name">暂无数据</div><div>0</div><div>0 / 0 / 0</div><div>0</div></div>`,
            );
        } else {
            ranked.forEach((item, index) => {
                const netClass = item.net > 0 ? "is-positive" : item.net < 0 ? "is-negative" : "";
                const medal = index === 0 ? "🥇 " : index === 1 ? "🥈 " : index === 2 ? "🥉 " : "";
                rows.push(
                    `<div class="qpet-rival-row">
<div>${index + 1}</div>
<div class="qpet-rival-name" title="${item.name}">${medal}${item.name}</div>
<div>${item.plays}</div>
<div>${item.wins} / ${item.losses} / ${item.draws}</div>
<div class="qpet-rival-net ${netClass}">${item.net > 0 ? "+" : ""}${item.net}</div>
</div>`,
                );
            });
        }

        table.innerHTML = rows.join("");
        applyCasinoPanelVisibility(readCasinoPanelState());
    }

    function bindCasinoStatsPanelEvents() {
        if (casinoStatsEventsBound) return;
        casinoStatsEventsBound = true;

        document.addEventListener(
            "click",
            (event) => {
                const panel = document.getElementById(CASINO_PANEL_ID);
                const refreshButton = event.target.closest('[data-action="refresh-stats"]');
                if (refreshButton && panel?.contains(refreshButton)) {
                    renderCasinoStatsPanel();
                    return;
                }

                const clearButton = event.target.closest('[data-action="clear-stats"]');
                if (clearButton && panel?.contains(clearButton)) {
                    const viewMode = readCasinoViewMode();
                    const viewLabel = viewMode === "today" ? "今日" : "累计";
                    if (window.confirm(`确定清空${viewLabel}战绩吗？（含我的收益与对手统计）`)) {
                        const store = readCasinoStatsStore();
                        if (viewMode === "today") {
                            store.today = {
                                date: getCasinoTodayKey(),
                                opponents: {},
                                self: createCasinoSelfBucket(),
                            };
                        } else {
                            store.lifetime = { opponents: {}, self: createCasinoSelfBucket() };
                        }
                        saveCasinoStatsStore(store);
                        renderCasinoStatsPanel();
                    }
                    return;
                }

                const viewButton = event.target.closest('[data-action="view"]');
                if (viewButton && panel?.contains(viewButton)) {
                    const viewMode = viewButton.getAttribute("data-view");
                    if (CASINO_VIEW_OPTIONS.some((item) => item.key === viewMode)) {
                        saveCasinoViewMode(viewMode);
                        renderCasinoStatsPanel();
                    }
                    return;
                }

                const sortButton = event.target.closest('[data-action="sort"]');
                if (sortButton && panel?.contains(sortButton)) {
                    const sortMode = sortButton.getAttribute("data-sort");
                    if (CASINO_SORT_OPTIONS.some((item) => item.key === sortMode)) {
                        saveCasinoSortMode(sortMode);
                        renderCasinoStatsPanel();
                    }
                    return;
                }

                const directionButton = event.target.closest('[data-action="toggle-direction"]');
                if (directionButton && panel?.contains(directionButton)) {
                    saveCasinoSortDirection(readCasinoSortDirection() === "asc" ? "desc" : "asc");
                    renderCasinoStatsPanel();
                    return;
                }

                const collapseButton = event.target.closest('[data-action="collapse"]');
                if (!collapseButton) return;
                const currentPanel = document.getElementById(CASINO_PANEL_ID);
                if (!currentPanel?.contains(collapseButton)) return;

                const rect = collapseButton.getBoundingClientRect();
                const state = saveCasinoPanelState({
                    collapsed: true,
                    collapsedX: rect.right - 56,
                    collapsedY: rect.top,
                });
                applyCasinoPanelVisibility(state);
            },
            true,
        );

        document.addEventListener(
            "pointerdown",
            (event) => {
                if (event.button !== 0) return;
                const panel = document.getElementById(CASINO_PANEL_ID);
                const handle = event.target.closest('[data-role="drag-handle"]');
                if (!panel || !handle || !panel.contains(handle)) return;
                const rect = panel.getBoundingClientRect();
                casinoDragState = {
                    panel,
                    offsetX: event.clientX - rect.left,
                    offsetY: event.clientY - rect.top,
                };
                panel.style.transition = "none";
                event.preventDefault();
            },
            true,
        );

        window.addEventListener(
            "pointermove",
            (event) => {
                if (!casinoDragState?.panel) return;
                const next = clampCasinoPanelPosition(
                    casinoDragState.panel,
                    event.clientX - casinoDragState.offsetX,
                    event.clientY - casinoDragState.offsetY,
                );
                casinoDragState.panel.style.left = `${next.x}px`;
                casinoDragState.panel.style.top = `${next.y}px`;
                casinoDragState.panel.style.right = "auto";
                casinoDragState.panel.style.bottom = "auto";
            },
            true,
        );

        const endCasinoDrag = () => {
            if (!casinoDragState?.panel) return;
            const rect = casinoDragState.panel.getBoundingClientRect();
            const next = clampCasinoPanelPosition(casinoDragState.panel, rect.left, rect.top);
            casinoDragState.panel.style.left = `${next.x}px`;
            casinoDragState.panel.style.top = `${next.y}px`;
            casinoDragState.panel.style.transition = "";
            saveCasinoPanelState({ x: next.x, y: next.y });
            casinoDragState = null;
        };

        window.addEventListener("pointerup", endCasinoDrag, true);
        window.addEventListener("pointercancel", endCasinoDrag, true);
        window.addEventListener("blur", endCasinoDrag);
    }

    function isAuctionPage() {
        return /\/qpet\/auction\/?(?:$|[?#])/.test(
            location.pathname + location.search + location.hash,
        );
    }

    function isAuctionDmEnabled() {
        return appSettings.auction?.dmButton !== false;
    }

    function isAuctionFilterEnabled() {
        return appSettings.auction?.filterEnabled !== false;
    }

    function isAuctionFeatureEnabled() {
        return isAuctionDmEnabled() || isAuctionFilterEnabled();
    }

    function normalizeAuctionItemType(raw) {
        const type = String(raw || "")
            .trim()
            .toLowerCase();
        if (!type) return "";
        if (type === "equip") return "equipment";
        return type;
    }

    function getAuctionItemTypeFromListing(listing) {
        if (!listing) return "";
        return normalizeAuctionItemType(
            listing.item_type ??
                listing.itemType ??
                listing.type ??
                listing.category ??
                listing.item_category ??
                "",
        );
    }

    function getAuctionItemTypeFromRow(row) {
        if (!row) return "";
        if (row.querySelector(".auc-outfit-affix-preview, .auc-equip-tag--outfit")) return "outfit";
        if (row.querySelector(".auc-equip-tags, .auc-equip-slot, .auc-equip-tag")) return "equipment";
        const typeText = normalizeAuctionText(row.querySelector(".auc-item-type")?.textContent || "");
        if (typeText && AUCTION_TYPE_CN_MAP[typeText]) return AUCTION_TYPE_CN_MAP[typeText];
        const nameText = normalizeAuctionText(row.querySelector(".auc-item-name")?.textContent || "");
        if (/^\[时装\]/.test(nameText)) return "outfit";
        if (/^\[称号\]/.test(nameText)) return "zodiac_core";
        return "";
    }

    function resolveAuctionItemType(row) {
        const listing = parseAuctionListingFromRow(row);
        return (
            getAuctionItemTypeFromListing(listing) ||
            getAuctionItemTypeFromRow(row) ||
            "other"
        );
    }

    function isAuctionTypeHidden(type) {
        if (!isAuctionFilterEnabled()) return false;
        const key = type || "other";
        const hidden = appSettings.auction?.hiddenTypes || DEFAULT_SETTINGS.auction.hiddenTypes;
        if (Object.prototype.hasOwnProperty.call(hidden, key)) return !!hidden[key];
        return !!hidden.other;
    }

    function applyAuctionRowFilter(row) {
        if (!row) return;
        const type = resolveAuctionItemType(row);
        row.dataset.dwqfmAucType = type;
        row.classList.toggle("dwqfm-auc-hidden", isAuctionTypeHidden(type));
    }

    function updateAuctionFilterSummary() {
        const existing = document.getElementById("dwqfm-auc-filter-summary");
        if (!isAuctionFilterEnabled() || !isAuctionPage()) {
            existing?.remove();
            return;
        }
        const rows = document.querySelectorAll(".auc-list .auc-item");
        const hiddenRows = [...rows].filter((row) => row.classList.contains("dwqfm-auc-hidden"));
        if (!hiddenRows.length) {
            existing?.remove();
            return;
        }
        const counts = {};
        hiddenRows.forEach((row) => {
            const type = row.dataset.dwqfmAucType || "other";
            counts[type] = (counts[type] || 0) + 1;
        });
        const parts = Object.entries(counts).map(
            ([type, count]) => `${AUCTION_TYPE_LABELS[type] || type} ${count}`,
        );
        let bar = existing;
        if (!bar) {
            bar = document.createElement("div");
            bar.id = "dwqfm-auc-filter-summary";
            bar.className = "dwqfm-auc-filter-summary";
            const list = document.querySelector(".auc-list");
            list?.parentElement?.insertBefore(bar, list);
        }
        bar.textContent = `已隐藏 ${hiddenRows.length} 条：${parts.join("，")}`;
    }

    function getAuctionRequestUrl(input) {
        if (typeof input === "string") return input;
        if (input instanceof URL) return input.href;
        if (input && typeof input.url === "string") return input.url;
        return "";
    }

    function getAuctionCurrentUserId() {
        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            const id = Number(info.id ?? info.userId ?? info.user_id ?? 0);
            return Number.isFinite(id) ? id : 0;
        } catch {
            return 0;
        }
    }

    function normalizeAuctionText(text) {
        return String(text || "").replace(/\s+/g, " ").trim();
    }

    function auctionListingKey(listing) {
        return [
            listing?.seller_nickname || "",
            listing?.item_name || "",
            Number(listing?.price || 0),
            Number(listing?.quantity || 1),
            listing?.created_at || "",
        ].join("|");
    }

    function getAuctionSellerId(listing) {
        if (!listing) return 0;
        const direct =
            listing.seller_id ??
            listing.sellerId ??
            listing.user_id ??
            listing.userId ??
            (typeof listing.seller === "number" ? listing.seller : null);
        const num = Number(direct);
        if (Number.isFinite(num) && num > 0) return num;
        if (listing.seller && typeof listing.seller === "object") {
            const nested = Number(listing.seller.id ?? listing.seller.userId ?? listing.seller.user_id ?? 0);
            if (Number.isFinite(nested) && nested > 0) return nested;
        }
        return 0;
    }

    function ingestAuctionListings(payload) {
        if (!isAuctionFeatureEnabled()) return;
        const listings = payload?.data?.listings ?? payload?.listings ?? [];
        if (!Array.isArray(listings)) return;
        for (const listing of listings) {
            if (!listing?.id) continue;
            auctionListingsById.set(String(listing.id), listing);
            auctionListingsByKey.set(auctionListingKey(listing), listing);
        }
        scheduleAuctionEnhance();
    }

    function parseAuctionListingFromRow(row) {
        const boundId = row.dataset.dwqfmListingId;
        if (boundId && auctionListingsById.has(boundId)) {
            return auctionListingsById.get(boundId);
        }

        const sellerText = row.querySelector(".auc-item-seller")?.textContent || "";
        const sellerNick = normalizeAuctionText(sellerText.split("·")[0]);
        const nameText = normalizeAuctionText(row.querySelector(".auc-item-name")?.textContent || "");
        const priceText = row.querySelector(".auc-item-price")?.textContent || "";
        const priceMatch = priceText.match(/(\d+)/);
        const totalPrice = priceMatch ? Number(priceMatch[1]) : 0;
        const qtyMatch = row.querySelector(".auc-item-qty")?.textContent?.match(/x(\d+)/i);
        const quantity = qtyMatch ? Number(qtyMatch[1]) : 1;
        const unitPrice = quantity > 0 ? Math.round(totalPrice / quantity) : totalPrice;

        for (const listing of auctionListingsById.values()) {
            const listingNick = normalizeAuctionText(listing.seller_nickname);
            const listingName = normalizeAuctionText(listing.item_name);
            const sameNick = listingNick && sellerNick && listingNick === sellerNick;
            const sameName =
                listingName &&
                nameText &&
                (nameText.includes(listingName) ||
                    listingName.includes(nameText.replace(/\[.*?\]\s*/g, "").trim()));
            const samePrice =
                Number(listing.price) === unitPrice ||
                Number(listing.price) * Number(listing.quantity || 1) === totalPrice;
            if (sameNick && sameName && samePrice) return listing;
        }

        return auctionListingsByKey.get(
            auctionListingKey({
                seller_nickname: sellerNick,
                item_name: nameText.replace(/\[.*?\]\s*/g, "").trim(),
                price: unitPrice,
                quantity,
            }),
        );
    }

    function openAuctionPrivateChat(userId, nickname) {
        const id = Number(userId);
        if (!Number.isFinite(id) || id <= 0) {
            window.alert("暂时无法获取卖家账号，请刷新拍卖列表后重试。");
            return;
        }
        location.assign(`${location.origin}/messages?userId=${encodeURIComponent(String(id))}`);
    }

    function wrapAuctionBuyButton(buyBtn) {
        if (!buyBtn || buyBtn.closest(".dwqfm-auc-btn-row")) return buyBtn?.parentElement || null;
        const row = document.createElement("div");
        row.className = "dwqfm-auc-btn-row";
        buyBtn.parentElement?.insertBefore(row, buyBtn);
        row.appendChild(buyBtn);
        return row;
    }

    function enhanceAuctionRow(row) {
        if (!isAuctionDmEnabled() || !row?.classList?.contains("auc-item")) return;
        const buyBtn = row.querySelector(".auc-buy-btn");
        if (!buyBtn || row.querySelector(".dwqfm-auc-dm-btn")) return;

        const listing = parseAuctionListingFromRow(row);
        const sellerId = getAuctionSellerId(listing);
        const sellerNick =
            listing?.seller_nickname ||
            normalizeAuctionText(row.querySelector(".auc-item-seller")?.textContent?.split("·")[0]);
        const selfId = getAuctionCurrentUserId();

        if (listing?.id) row.dataset.dwqfmListingId = String(listing.id);
        if (sellerId && selfId && sellerId === selfId) return;

        const btnRow = wrapAuctionBuyButton(buyBtn);
        if (!btnRow) return;

        const dmBtn = document.createElement("button");
        dmBtn.type = "button";
        dmBtn.className = "dwqfm-auc-dm-btn";
        dmBtn.textContent = "私信";
        dmBtn.title = sellerNick ? `私信卖家：${sellerNick}` : "私信卖家";
        dmBtn.disabled = !sellerId;
        dmBtn.addEventListener("click", (event) => {
            event.preventDefault();
            event.stopPropagation();
            openAuctionPrivateChat(sellerId, sellerNick);
        });
        btnRow.appendChild(dmBtn);
    }

    function enhanceAuctionList() {
        if (!isAuctionPage()) return;
        document.querySelectorAll(".auc-list .auc-item").forEach((row) => {
            if (isAuctionFilterEnabled()) applyAuctionRowFilter(row);
            else {
                row.classList.remove("dwqfm-auc-hidden");
                delete row.dataset.dwqfmAucType;
            }
            if (isAuctionDmEnabled() && !row.classList.contains("dwqfm-auc-hidden")) {
                enhanceAuctionRow(row);
            }
        });
        updateAuctionFilterSummary();
    }

    function scheduleAuctionEnhance() {
        if (!isAuctionFeatureEnabled()) return;
        clearTimeout(auctionEnhanceTimer);
        auctionEnhanceTimer = window.setTimeout(enhanceAuctionList, 80);
    }

    function removeAuctionEnhancements() {
        removeAuctionDmButtons();
        document.querySelectorAll(".auc-item.dwqfm-auc-hidden").forEach((row) => {
            row.classList.remove("dwqfm-auc-hidden");
            delete row.dataset.dwqfmAucType;
        });
        document.getElementById("dwqfm-auc-filter-summary")?.remove();
    }

    function removeAuctionDmButtons() {
        document.querySelectorAll(".dwqfm-auc-dm-btn").forEach((el) => el.remove());
        document.querySelectorAll(".dwqfm-auc-btn-row").forEach((row) => {
            const buy = row.querySelector(".auc-buy-btn");
            if (buy && row.parentElement) {
                row.parentElement.insertBefore(buy, row);
                row.remove();
            }
        });
        document.querySelectorAll(".auc-item[data-dwqfm-listing-id]").forEach((el) => {
            delete el.dataset.dwqfmListingId;
        });
    }

    function stopAuctionWatch() {
        clearTimeout(auctionEnhanceTimer);
        auctionEnhanceTimer = 0;
        auctionPageObserver?.disconnect();
        auctionPageObserver = null;
    }

    function startAuctionWatch() {
        if (auctionPageObserver) return;
        const boot = () => {
            const root = document.querySelector(".content-panel") || document.body;
            auctionPageObserver = new MutationObserver(() => scheduleAuctionEnhance());
            auctionPageObserver.observe(root, { childList: true, subtree: true });
            scheduleAuctionEnhance();
        };
        if (document.querySelector(".content-panel") || document.body) boot();
        else document.addEventListener("DOMContentLoaded", boot, { once: true });
    }

    function installAuctionListingIntercept() {
        if (auctionListingInterceptInstalled) return;
        auctionListingInterceptInstalled = true;

        if (typeof window.fetch === "function" && !window.__autoBossAuctionDmFetchPatched) {
            window.__autoBossAuctionDmFetchPatched = true;
            const rawFetch = window.fetch.bind(window);
            window.fetch = async function (...args) {
                const response = await rawFetch(...args);
                try {
                    const url = getAuctionRequestUrl(args[0]);
                    if (AUCTION_LISTINGS_RE.test(url)) {
                        response
                            .clone()
                            .json()
                            .then((data) => ingestAuctionListings(data))
                            .catch(() => {});
                    }
                } catch {
                    /* ignore */
                }
                return response;
            };
        }

        const Xhr = window.XMLHttpRequest;
        if (Xhr && !Xhr.prototype.__autoBossAuctionDmXhrPatched) {
            Xhr.prototype.__autoBossAuctionDmXhrPatched = true;
            const rawOpen = Xhr.prototype.open;
            const rawSend = Xhr.prototype.send;
            Xhr.prototype.open = function (method, url, ...rest) {
                this.__autoBossAuctionUrl = getAuctionRequestUrl(url);
                return rawOpen.call(this, method, url, ...rest);
            };
            Xhr.prototype.send = function (...args) {
                this.addEventListener("load", function () {
                    try {
                        if (!AUCTION_LISTINGS_RE.test(this.__autoBossAuctionUrl || "")) return;
                        const data = JSON.parse(this.responseText || "{}");
                        ingestAuctionListings(data);
                    } catch {
                        /* ignore */
                    }
                });
                return rawSend.apply(this, args);
            };
        }
    }

    function syncAuctionFeature() {
        installAuctionListingIntercept();
        if (!isAuctionFeatureEnabled()) {
            stopAuctionWatch();
            removeAuctionEnhancements();
            return;
        }
        startAuctionWatch();
        if (isAuctionPage()) scheduleAuctionEnhance();
    }

    function syncAuctionFeature() {
        installAuctionListingIntercept();
        if (!isAuctionFeatureEnabled()) {
            stopAuctionWatch();
            removeAuctionEnhancements();
            return;
        }
        startAuctionWatch();
        if (isAuctionPage()) scheduleAuctionEnhance();
    }

    function getRequestUrl(input) {
        if (typeof input === "string") return input;
        if (input instanceof URL) return input.href;
        if (input && typeof input.url === "string") return input.url;
        return "";
    }

    function normalizeChatUserId(userId) {
        return String(userId || "").trim();
    }

    function isNumericChatUserId(userId) {
        const id = normalizeChatUserId(userId);
        return /^\d+$/.test(id);
    }

    function extractChatUserIdFromUrl(url) {
        const match = String(url || "").match(CHAT_USER_API_RE);
        if (!match) return "";
        const userId = normalizeChatUserId(decodeURIComponent(match[1]));
        return isNumericChatUserId(userId) ? userId : "";
    }

    function rememberChatUserIdentity(userId, data) {
        const id = normalizeChatUserId(userId);
        if (!id) return;
        const payload = data?.data ?? data;
        const names = [payload?.nickname, payload?.username, payload?.name]
            .map((value) => String(value || "").trim().toLowerCase())
            .filter(Boolean);
        for (const name of names) chatUserIdByName.set(name, id);
    }

    function applyChatUserExpToPopover(popoverEl, userId, exp) {
        const id = normalizeChatUserId(userId);
        if (!popoverEl || !id || exp === null) return;
        popoverEl.setAttribute("data-dwqfm-chat-user-id", id);
        popoverEl.setAttribute("data-dwqfm-exp-loaded", id);
        popoverEl.setAttribute("data-dwqfm-exp-value", String(exp));
        popoverEl.setAttribute("data-dwqfm-exp-fetch-gen", "site");
        const hostInfo = findChatUserExpHost(popoverEl);
        if (!hostInfo) return;
        cleanupChatUserExpArtifacts(popoverEl);
        renderChatUserExpSuffix(hostInfo.host, hostInfo.mode, exp, false);
    }

    function ingestChatUserApiPayload(userId, data) {
        const id = normalizeChatUserId(userId);
        if (!isNumericChatUserId(id)) return;
        currentChatUserId = id;
        rememberChatUserIdentity(id, data);
        const exp = parseChatUserExperience(data);
        const popover = document.querySelector(".chat-user-popover");
        if (popover && resolveChatUserId(popover) === id && exp !== null) {
            applyChatUserExpToPopover(popover, id, exp);
            return;
        }
        queueChatPopoverEnhance();
    }

    async function captureChatUserApiResponse(url, responsePromise) {
        const userId = extractChatUserIdFromUrl(url);
        if (!userId) return;
        try {
            const resp = await responsePromise;
            if (!resp?.ok) return;
            const data = await resp.clone().json();
            ingestChatUserApiPayload(userId, data);
        } catch {
            /* ignore */
        }
    }

    function captureChatUserXhrResponse(xhr) {
        const userId = extractChatUserIdFromUrl(xhr.__dwqfmUserUrl);
        if (!userId || xhr.status < 200 || xhr.status >= 300) return;
        try {
            const data = JSON.parse(xhr.responseText || "null");
            ingestChatUserApiPayload(userId, data);
        } catch {
            /* ignore */
        }
    }

    function rememberChatUserIdFromUrl(url) {
        const userId = extractChatUserIdFromUrl(url);
        if (!userId) return;
        currentChatUserId = userId;
        queueChatPopoverEnhance();
    }

    function captureTerritoryMapsResponse(url, responsePromise) {
        if (!TERRITORY_MAPS_RE.test(url || "")) return;
        void responsePromise
            .then(async (resp) => {
                if (!resp?.ok) return;
                territorySyncServerTimeFromResponse(resp);
                const data = await resp.clone().json();
                territoryIngestMapsPayload(data);
                if (territoryFocusActive) {
                    territorySyncProtectBadges();
                    territoryScheduleAutoAttack();
                }
            })
            .catch(() => {});
    }

    function installEarlyNetworkHooks() {
        if (window.__dwqfmEarlyNetHook) return;
        window.__dwqfmEarlyNetHook = true;

        if (typeof window.fetch === "function" && !window.__dwqfmUserFetchHook) {
            window.__dwqfmUserFetchHook = true;
            const origFetch = window.fetch.bind(window);
            window.fetch = function (...args) {
                const url = getRequestUrl(args[0]);
                rememberChatUserIdFromUrl(url);
                const result = origFetch.apply(this, args);
                void captureChatUserApiResponse(url, result);
                captureTerritoryMapsResponse(url, result);
                return result;
            };
        }

        const Xhr = window.XMLHttpRequest;
        if (Xhr && !Xhr.prototype.__dwqfmUserXhrHook) {
            Xhr.prototype.__dwqfmUserXhrHook = true;
            const origOpen = Xhr.prototype.open;
            const origSend = Xhr.prototype.send;
            Xhr.prototype.open = function (method, url, ...rest) {
                this.__dwqfmUserUrl = getRequestUrl(url);
                rememberChatUserIdFromUrl(this.__dwqfmUserUrl);
                return origOpen.call(this, method, url, ...rest);
            };
            Xhr.prototype.send = function (...sendArgs) {
                this.addEventListener("load", function onLoad() {
                    this.removeEventListener("load", onLoad);
                    captureChatUserXhrResponse(this);
                    const xhrUrl = this.__dwqfmUserUrl || "";
                    if (TERRITORY_MAPS_RE.test(xhrUrl) && this.responseText) {
                        try {
                            const serverDate = this.getResponseHeader?.("Date");
                            if (serverDate) {
                                territorySyncServerTimeFromResponse({ headers: { get: () => serverDate } });
                            }
                            territoryIngestMapsPayload(JSON.parse(this.responseText));
                            if (territoryFocusActive) {
                                territorySyncProtectBadges();
                                territoryScheduleAutoAttack();
                            }
                        } catch {
                            /* ignore */
                        }
                    }
                });
                return origSend.apply(this, sendArgs);
            };
        }
    }

    function formatTipExp(value) {
        const num = Number(value);
        if (!Number.isFinite(num)) return "—";
        return num.toLocaleString("zh-CN");
    }

    function parseChatUserExperience(data) {
        const payload = data?.data ?? data;
        const candidates = [
            payload?.experience,
            payload?.user?.experience,
            payload?.profile?.experience,
            payload?.userInfo?.experience,
            data?.experience,
        ];
        for (const value of candidates) {
            const exp = Number(value);
            if (Number.isFinite(exp)) return exp;
        }
        return null;
    }

    function readLocalUserExperience() {
        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            const exp = Number(info.experience);
            return Number.isFinite(exp) ? exp : null;
        } catch {
            return null;
        }
    }

    function updateLocalUserExperience(nextExp) {
        try {
            const raw = localStorage.getItem("user_info");
            if (!raw) return;
            const info = JSON.parse(raw);
            info.experience = nextExp;
            localStorage.setItem("user_info", JSON.stringify(info));
        } catch {
            /* ignore */
        }
    }

    function readLocalUserId() {
        try {
            const info = JSON.parse(localStorage.getItem("user_info") || "{}");
            const id = Number(info.id ?? info.userId ?? info.user_id);
            return Number.isFinite(id) && id > 0 ? Math.round(id) : 0;
        } catch {
            return 0;
        }
    }

    async function fetchChatUserExperience(userId) {
        const id = normalizeChatUserId(userId);
        if (!id) return null;
        try {
            const data = await territoryRequestJson("GET", `/user/${encodeURIComponent(id)}`);
            rememberChatUserIdentity(id, data);
            return parseChatUserExperience(data);
        } catch {
            return null;
        }
    }

    async function fetchSelfExperienceBalance() {
        const local = readLocalUserExperience();
        try {
            const data = await territoryRequestJson("GET", "/user/profile");
            const remote = parseChatUserExperience(data);
            if (remote !== null) {
                updateLocalUserExperience(remote);
                return remote;
            }
        } catch {
            /* fallback */
        }
        if (local !== null) return local;
        throw new Error("无法读取经验余额");
    }

    async function tipUserFirstPost(userId, amount) {
        const postsResult = await territoryRequestJson(
            "GET",
            `/community/users/${encodeURIComponent(userId)}/posts?limit=20`,
        );
        const posts = postsResult?.data?.posts;
        if (!Array.isArray(posts) || posts.length === 0) {
            throw new Error("该玩家未发表文章，无法打赏");
        }
        const postId = posts[0]?.id;
        if (!postId) throw new Error("未找到可打赏的文章 ID");
        return territoryRequestJson("POST", `/community/posts/${encodeURIComponent(postId)}/tip`, {
            amount: Number(amount),
        });
    }

    function closeTipModal() {
        document.querySelectorAll(".tip-modal-mask").forEach((el) => el.remove());
    }

    function setTipModalBusy(modal, busy) {
        tipSubmitting = busy;
        const input = modal.querySelector(".tip-modal-input");
        const cancelBtn = modal.querySelector(".tip-modal-cancel");
        const confirmBtn = modal.querySelector(".tip-modal-confirm");
        if (input) input.disabled = busy;
        if (cancelBtn) cancelBtn.disabled = busy;
        if (confirmBtn) {
            confirmBtn.disabled = busy;
            confirmBtn.textContent = busy ? "打赏中…" : "确定";
        }
    }

    function openTipModal(userId) {
        closeTipModal();
        const mask = document.createElement("div");
        mask.className = "tip-modal-mask";
        const modal = document.createElement("div");
        modal.className = "tip-modal";
        modal.innerHTML = `
            <h3>打赏</h3>
            <div class="tip-modal-balance is-loading">
                <span>当前经验</span>
                <strong class="tip-modal-balance-value">加载中…</strong>
            </div>
            <label for="tip-modal-input">打赏经验</label>
            <input id="tip-modal-input" class="tip-modal-input" type="number" min="1" step="1" placeholder="请输入打赏经验" />
            <div class="tip-modal-error"></div>
            <div class="tip-modal-actions">
                <button type="button" class="tip-modal-cancel">取消</button>
                <button type="button" class="tip-modal-confirm">确定</button>
            </div>`;

        const balanceEl = modal.querySelector(".tip-modal-balance");
        const balanceValueEl = modal.querySelector(".tip-modal-balance-value");
        const input = modal.querySelector(".tip-modal-input");
        const errorEl = modal.querySelector(".tip-modal-error");
        const cancelBtn = modal.querySelector(".tip-modal-cancel");
        const confirmBtn = modal.querySelector(".tip-modal-confirm");
        let currentBalance = readLocalUserExperience();

        const renderBalance = (value, loading = false) => {
            balanceEl.classList.toggle("is-loading", loading);
            if (loading) {
                balanceValueEl.textContent = "加载中…";
                return;
            }
            if (value === null) {
                balanceValueEl.textContent = "—";
                return;
            }
            currentBalance = value;
            balanceValueEl.textContent = formatTipExp(value);
        };

        const refreshBalance = async () => {
            renderBalance(currentBalance, true);
            try {
                renderBalance(await fetchSelfExperienceBalance());
            } catch {
                renderBalance(readLocalUserExperience());
            }
        };

        void refreshBalance();

        const setError = (message) => {
            errorEl.textContent = message || "";
        };
        const tryClose = () => {
            if (!tipSubmitting) closeTipModal();
        };
        const submit = async () => {
            const amount = Number(input.value);
            if (!Number.isFinite(amount) || amount <= 0 || !Number.isInteger(amount)) {
                setError("请输入有效的整数经验");
                return;
            }
            if (currentBalance !== null && amount > currentBalance) {
                setError(`经验不足，当前余额 ${formatTipExp(currentBalance)}`);
                return;
            }
            try {
                setTipModalBusy(modal, true);
                setError("");
                await tipUserFirstPost(userId, amount);
                if (currentBalance !== null) {
                    updateLocalUserExperience(Math.max(0, currentBalance - amount));
                }
                closeTipModal();
            } catch (error) {
                setError(error instanceof Error ? error.message : String(error));
            } finally {
                setTipModalBusy(modal, false);
            }
        };

        cancelBtn.onclick = tryClose;
        mask.onclick = (event) => {
            if (event.target === mask) tryClose();
        };
        confirmBtn.onclick = () => void submit();
        input.addEventListener("keydown", (event) => {
            if (event.key === "Enter") {
                event.preventDefault();
                void submit();
            }
            if (event.key === "Escape") tryClose();
        });

        mask.appendChild(modal);
        (document.body || document.documentElement).appendChild(mask);
        setTimeout(() => input.focus(), 0);
    }

    function ensureChatTipButton(popoverEl, userId) {
        const actionsEl = popoverEl.querySelector(".chat-user-popover-actions");
        if (!actionsEl || !userId) return;
        let button = actionsEl.querySelector(".chat-user-tip-button");
        if (!button) {
            button = document.createElement("button");
            button.type = "button";
            button.className = "chat-user-tip-button";
            button.textContent = "打赏";
            button.addEventListener("click", (event) => {
                event.preventDefault();
                event.stopPropagation();
                openTipModal(button.getAttribute("data-tip-button-user-id") || currentChatUserId);
            });
            actionsEl.appendChild(button);
        }
        button.setAttribute("data-tip-button-user-id", userId);
    }

    function rememberChatMessageUser(message) {
        if (!message || typeof message !== "object") return;
        const id = normalizeChatUserId(message.userId);
        if (!isNumericChatUserId(id)) return;
        const names = [message.username, message.nickname, message.name]
            .map((value) => String(value || "").trim())
            .filter(Boolean);
        for (const name of names) {
            chatUserIdByName.set(name.toLowerCase(), id);
            const plain = name.replace(/[（(].+[)）]/u, "").trim().toLowerCase();
            if (plain) chatUserIdByName.set(plain, id);
        }
    }

    function rememberChatMessageUsers(payload) {
        if (Array.isArray(payload)) {
            payload.forEach(rememberChatMessageUser);
            return;
        }
        if (payload && typeof payload === "object") {
            if (Array.isArray(payload.messages)) payload.messages.forEach(rememberChatMessageUser);
            if (Array.isArray(payload.data)) payload.data.forEach(rememberChatMessageUser);
            rememberChatMessageUser(payload);
        }
    }

    function bindChatUserClickCapture() {
        if (window.__dwqfmChatUserClickHook) return;
        window.__dwqfmChatUserClickHook = true;
        document.addEventListener(
            "click",
            (event) => {
                const target = event.target instanceof Element ? event.target : null;
                const trigger = target?.closest?.(".username, .dingtalk-message-avatar");
                if (!trigger) return;
                const nameText =
                    trigger.querySelector?.(".nickname, strong")?.textContent?.trim() ||
                    trigger.textContent?.trim();
                const userId = lookupChatUserIdByName(nameText);
                if (!userId) return;
                currentChatUserId = userId;
                queueChatPopoverEnhance();
            },
            true,
        );
    }

    function installChatUserSocketHooks() {
        if (window.__dwqfmChatUserSocketHook) return;
        window.__dwqfmChatUserSocketHook = true;
        window.addEventListener("dwqfm-chat-user-event", (event) => {
            rememberChatMessageUsers(event?.detail?.payload);
        });
        bindChatUserClickCapture();
    }

    function getPopoverUserNames(popoverEl) {
        if (!popoverEl) return [];
        const names = [];
        for (const line of popoverEl.querySelectorAll(".chat-user-popover-main p")) {
            const groupMatch = line.textContent?.trim().match(/^群昵称：(.+)$/);
            if (groupMatch) names.push(groupMatch[1].trim());
        }
        const displayName = popoverEl.querySelector(".chat-user-popover-name strong")?.textContent?.trim();
        if (displayName) names.push(displayName);
        return [...new Set(names.filter(Boolean))];
    }

    function lookupChatUserIdByName(name) {
        const key = String(name || "").trim().toLowerCase();
        if (!key) return "";
        if (chatUserIdByName.has(key)) return chatUserIdByName.get(key);
        const plain = key.replace(/[（(].+[)）]/u, "").trim();
        if (plain && chatUserIdByName.has(plain)) return chatUserIdByName.get(plain);
        return "";
    }

    function resolveChatUserIdFromPopoverNames(popoverEl) {
        for (const name of getPopoverUserNames(popoverEl)) {
            const userId = lookupChatUserIdByName(name);
            if (userId) return userId;
        }
        return "";
    }

    function userIdMatchesPopoverNames(userId, popoverEl) {
        const id = normalizeChatUserId(userId);
        if (!isNumericChatUserId(id)) return false;
        const names = getPopoverUserNames(popoverEl);
        if (!names.length) return false;
        return names.some((name) => lookupChatUserIdByName(name) === id);
    }

    function resolveChatUserId(popoverEl) {
        if (!popoverEl) return "";
        const fromNames = resolveChatUserIdFromPopoverNames(popoverEl);
        if (fromNames) return fromNames;
        const stored = popoverEl.getAttribute("data-dwqfm-chat-user-id");
        if (isNumericChatUserId(stored) && userIdMatchesPopoverNames(stored, popoverEl)) {
            return normalizeChatUserId(stored);
        }
        if (stored) popoverEl.removeAttribute("data-dwqfm-chat-user-id");
        if (
            isNumericChatUserId(currentChatUserId) &&
            userIdMatchesPopoverNames(currentChatUserId, popoverEl)
        ) {
            return normalizeChatUserId(currentChatUserId);
        }
        return "";
    }

    function clearChatUserExpDisplay(popoverEl) {
        if (!popoverEl) return;
        popoverEl.removeAttribute("data-dwqfm-exp-loaded");
        popoverEl.removeAttribute("data-dwqfm-exp-value");
        popoverEl.removeAttribute("data-dwqfm-exp-fetch-gen");
        cleanupChatUserExpArtifacts(popoverEl);
        const levelLine = findChatUserLevelLine(popoverEl);
        if (levelLine) levelLine.textContent = getLevelLineBaseText(levelLine);
    }

    function findChatUserLevelLine(popoverEl) {
        const main = popoverEl.querySelector(".chat-user-popover-main");
        if (!main) return null;
        for (const line of main.querySelectorAll("p")) {
            const base = getLevelLineBaseText(line);
            if (base.startsWith("等级：")) return line;
        }
        return null;
    }

    function findChatUserExpHost(popoverEl) {
        const levelLine = findChatUserLevelLine(popoverEl);
        if (levelLine) return { host: levelLine, mode: "inline" };
        const main = popoverEl.querySelector(".chat-user-popover-main");
        if (!main) return null;
        for (const line of main.querySelectorAll("p")) {
            if (line.textContent?.trimStart().startsWith("地区：")) {
                return { host: line, mode: "after" };
            }
        }
        return { host: main, mode: "append" };
    }

    function getLevelLineBaseText(levelLine) {
        return String(levelLine?.textContent || "")
            .replace(/\s*·\s*经验.*$/u, "")
            .trim();
    }

    function cleanupChatUserExpArtifacts(popoverEl) {
        popoverEl?.querySelectorAll("p.dwqfm-chat-user-exp-line").forEach((el) => el.remove());
        popoverEl?.querySelectorAll(".dwqfm-chat-user-exp").forEach((el) => el.remove());
    }

    function renderChatUserExpSuffix(host, mode, exp, loading = false) {
        if (!host?.isConnected) return;
        if (mode === "inline") {
            const base = getLevelLineBaseText(host);
            if (!base.startsWith("等级：")) return;
            let suffix = loading ? " · 经验读取中…" : exp === null ? " · 经验读取失败" : ` · 经验 ${formatTipExp(exp)}`;
            host.textContent = base + suffix;
            return;
        }
        let line = null;
        if (mode === "after") {
            line = host.nextElementSibling?.matches?.("p.dwqfm-chat-user-exp-line")
                ? host.nextElementSibling
                : null;
            if (!line) {
                line = document.createElement("p");
                line.className = "dwqfm-chat-user-exp-line";
                host.insertAdjacentElement("afterend", line);
            }
        } else {
            line = host.querySelector("p.dwqfm-chat-user-exp-line");
            if (!line) {
                line = document.createElement("p");
                line.className = "dwqfm-chat-user-exp-line";
                host.appendChild(line);
            }
        }
        if (loading) line.textContent = "经验读取中…";
        else if (exp === null) line.textContent = "经验读取失败";
        else line.textContent = `经验 ${formatTipExp(exp)}`;
    }

    function rememberChatUserNamesForId(popoverEl, userId) {
        const id = normalizeChatUserId(userId);
        if (!isNumericChatUserId(id) || !popoverEl) return;
        const nameEl = popoverEl.querySelector(".chat-user-popover-name strong");
        if (nameEl?.textContent) {
            const displayName = nameEl.textContent.trim().toLowerCase();
            chatUserIdByName.set(displayName, id);
            const plain = displayName.replace(/[（(].+[)）]/u, "").trim();
            if (plain) chatUserIdByName.set(plain, id);
        }
        for (const line of popoverEl.querySelectorAll(".chat-user-popover-main p")) {
            const groupMatch = line.textContent?.trim().match(/^群昵称：(.+)$/);
            if (!groupMatch) continue;
            const groupName = groupMatch[1].trim().toLowerCase();
            chatUserIdByName.set(groupName, id);
            const plain = groupName.replace(/[（(].+[)）]/u, "").trim();
            if (plain) chatUserIdByName.set(plain, id);
        }
    }

    function repairChatUserExpDisplay(popoverEl) {
        const id = popoverEl?.getAttribute("data-dwqfm-exp-loaded");
        const raw = popoverEl?.getAttribute("data-dwqfm-exp-value");
        if (!id || raw === null || raw === "") return;
        const exp = Number(raw);
        if (!Number.isFinite(exp)) return;
        const hostInfo = findChatUserExpHost(popoverEl);
        if (!hostInfo) return;
        cleanupChatUserExpArtifacts(popoverEl);
        renderChatUserExpSuffix(hostInfo.host, hostInfo.mode, exp, false);
    }

    function ensureChatUserExpLine(popoverEl, userId) {
        const id = normalizeChatUserId(userId);
        if (!id) return;
        popoverEl.setAttribute("data-dwqfm-chat-user-id", id);
        rememberChatUserNamesForId(popoverEl, id);

        if (popoverEl.getAttribute("data-dwqfm-exp-loaded") === id) {
            repairChatUserExpDisplay(popoverEl);
            return;
        }

        const fetchGen = String(++chatUserExpFetchGen);
        popoverEl.setAttribute("data-dwqfm-exp-fetch-gen", fetchGen);
        popoverEl.removeAttribute("data-dwqfm-exp-loaded");
        popoverEl.removeAttribute("data-dwqfm-exp-value");

        const renderExp = (exp, loading = false) => {
            if (!popoverEl.isConnected) return;
            if (popoverEl.getAttribute("data-dwqfm-exp-fetch-gen") !== fetchGen) return;
            const hostInfo = findChatUserExpHost(popoverEl);
            if (!hostInfo) return;
            cleanupChatUserExpArtifacts(popoverEl);
            renderChatUserExpSuffix(hostInfo.host, hostInfo.mode, exp, loading);
            if (!loading && exp !== null) {
                popoverEl.setAttribute("data-dwqfm-exp-loaded", id);
                popoverEl.setAttribute("data-dwqfm-exp-value", String(exp));
            }
        };

        renderExp(null, true);
        fetchChatUserExperience(id)
            .then((exp) => {
                if (popoverEl.getAttribute("data-dwqfm-exp-loaded") === id) return;
                renderExp(exp);
            })
            .catch(() => {
                if (popoverEl.getAttribute("data-dwqfm-exp-loaded") === id) return;
                renderExp(null);
            });
    }

    function enhanceChatUserPopover(popoverEl) {
        if (!runtimeReady || !appSettings?.enhance) return;
        const userId = resolveChatUserId(popoverEl);
        if (!popoverEl || !userId) {
            clearChatUserExpDisplay(popoverEl);
            return;
        }
        currentChatUserId = userId;
        if (appSettings.enhance.chatUserExp) {
            if (popoverEl.getAttribute("data-dwqfm-exp-loaded") === userId) {
                repairChatUserExpDisplay(popoverEl);
            } else {
                ensureChatUserExpLine(popoverEl, userId);
            }
        }
        if (appSettings.enhance.quickTip) ensureChatTipButton(popoverEl, userId);
    }

    function enhanceAllChatUserPopovers() {
        document.querySelectorAll(".chat-user-popover").forEach(enhanceChatUserPopover);
    }

    function stopChatPopoverWatch() {
        if (!chatPopoverWatchTimer) return;
        window.clearInterval(chatPopoverWatchTimer);
        chatPopoverWatchTimer = 0;
    }

    function startChatPopoverWatch() {
        if (chatPopoverWatchTimer) return;
        chatPopoverWatchTimer = window.setInterval(() => {
            const popover = document.querySelector(".chat-user-popover");
            if (!popover) {
                stopChatPopoverWatch();
                return;
            }
            const userId = resolveChatUserId(popover);
            if (!userId) return;
            if (popover.getAttribute("data-dwqfm-exp-loaded") === userId) {
                repairChatUserExpDisplay(popover);
            }
            if (appSettings.enhance.quickTip) ensureChatTipButton(popover, userId);
        }, 120);
    }

    function queueChatPopoverEnhance() {
        if (!runtimeReady) return;
        if (chatPopoverEnhanceTimer) window.clearTimeout(chatPopoverEnhanceTimer);
        chatPopoverEnhanceTimer = window.setTimeout(() => {
            chatPopoverEnhanceTimer = 0;
            enhanceAllChatUserPopovers();
            startChatPopoverWatch();
        }, 30);
        for (const delay of [120, 350, 800, 1500]) {
            window.setTimeout(() => {
                if (document.querySelector(".chat-user-popover")) {
                    enhanceAllChatUserPopovers();
                    startChatPopoverWatch();
                }
            }, delay);
        }
    }

    function observeChatUserPopovers() {
        if (window.__dwqfmChatPopoverObserver) return;
        window.__dwqfmChatPopoverObserver = true;
        const observer = new MutationObserver((mutations) => {
            let shouldEnhance = false;
            for (const mutation of mutations) {
                if (mutation.type === "childList") {
                    for (const node of mutation.addedNodes) {
                        if (!(node instanceof HTMLElement)) continue;
                        if (
                            node.matches?.(".chat-user-popover") ||
                            node.querySelector?.(".chat-user-popover") ||
                            node.matches?.(".chat-user-popover-main") ||
                            node.querySelector?.(".chat-user-popover-main")
                        ) {
                            shouldEnhance = true;
                            break;
                        }
                    }
                }
                if (
                    mutation.type === "characterData" ||
                    (mutation.type === "childList" &&
                        (mutation.target instanceof HTMLElement) &&
                        (mutation.target.matches?.(".chat-user-popover") ||
                            mutation.target.matches?.(".chat-user-popover-main") ||
                            mutation.target.closest?.(".chat-user-popover")))
                ) {
                    shouldEnhance = true;
                }
                if (shouldEnhance) break;
            }
            if (shouldEnhance) queueChatPopoverEnhance();
        });
        observer.observe(document.documentElement, {
            childList: true,
            subtree: true,
            characterData: true,
        });
    }

    function resolveLobbyRoomHost(room) {
        const players = room?.players || [];
        const host = players.find((player) => player?.isHost) || players[0];
        return String(host?.username || host?.nickname || host?.name || "").trim();
    }

    function rememberLobbyRoomHosts(rooms) {
        if (!Array.isArray(rooms)) return;
        for (const room of rooms) {
            const hostName = resolveLobbyRoomHost(room);
            if (!hostName) continue;
            if (room?.id) lobbyRoomHostById.set(String(room.id), hostName);
            const name = String(room?.name || "").trim();
            if (name) lobbyRoomHostByName.set(name, hostName);
        }
        renderLobbyRoomHosts();
    }

    function extractLobbyRoomTitle(infoNode) {
        const text = casinoTextOf(infoNode);
        return text.replace(/房主[:：][^\s|｜]+/g, "").trim();
    }

    function renderLobbyRoomHosts() {
        if (!appSettings.enhance.lobbyHost) return;
        const nodes = document.querySelectorAll(".rooms-list .room-info, .game-lobby-shell .room-info");
        for (const info of nodes) {
            const title = extractLobbyRoomTitle(info);
            const host =
                lobbyRoomHostByName.get(title) ||
                lobbyRoomHostById.get(info.dataset?.roomId || info.getAttribute("data-room-id") || "");
            let tag = info.querySelector(".dwqfm-room-host-tag");
            if (!host) {
                tag?.remove();
                continue;
            }
            if (!tag) {
                tag = document.createElement("span");
                tag.className = "dwqfm-room-host-tag";
                info.appendChild(tag);
            }
            tag.textContent = `房主:${host}`;
        }
    }

    function requestLobbyRoomsRefresh() {
        const socket = window.__dwqfmGameSocketIo;
        if (!socket?.connected || typeof socket.emit !== "function") return;
        const userId = readLocalUserId();
        if (!userId) return;
        socket.emit("game_get_rooms", { userId, forceRefresh: true });
    }

    function observeLobbyRoomList() {
        if (lobbyHostObserver) return;
        const boot = () => {
            renderLobbyRoomHosts();
            requestLobbyRoomsRefresh();
        };
        lobbyHostObserver = new MutationObserver(() => {
            if (!document.querySelector(".rooms-list, .game-lobby-shell")) return;
            clearTimeout(lobbyHostRefreshTimer);
            lobbyHostRefreshTimer = window.setTimeout(() => {
                renderLobbyRoomHosts();
                requestLobbyRoomsRefresh();
            }, 300);
        });
        lobbyHostObserver.observe(document.documentElement, { childList: true, subtree: true });
        if (document.querySelector(".rooms-list, .game-lobby-shell")) boot();
        else document.addEventListener("DOMContentLoaded", boot, { once: true });
    }

    function syncSiteEnhancements() {
        if (!runtimeReady || !appSettings?.enhance) return;
        observeChatUserPopovers();
        queueChatPopoverEnhance();
        if (appSettings.enhance.lobbyHost) {
            observeLobbyRoomList();
            renderLobbyRoomHosts();
            requestLobbyRoomsRefresh();
        }
    }

    function initSiteEnhancements() {
        installEarlyNetworkHooks();
        installChatUserSocketHooks();
        syncSiteEnhancements();
    }

    function initAuctionFeature() {
        syncAuctionFeature();
    }

    function initCasinoUi() {
        installCasinoSocketInterceptor();
        bindCasinoBlacklistHandler();
        installCasinoBlacklistButtonWatcher();
        injectCasinoStyle();
        bindCasinoStatsPanelEvents();
        if (casinoHosting) {
            renderCasinoFloatToggle();
            if (isCasinoStatsPanelExpanded()) {
                renderCasinoStatsPanel();
            } else {
                applyCasinoPanelVisibility(readCasinoPanelState());
            }
        } else {
            updateCasinoOverlayVisibility();
        }
    }

    function runCasinoTick() {
        if (!casinoHosting) return;
        renderCasinoFloatToggle();
        updateCasinoBtnLabel();

        if (isCasinoLossLimitReached()) {
            handleCasinoLossLimitReached();
            return;
        }

        refreshCasinoSelfName();

        if (isCasinoHostRoomView()) {
            runCasinoHostLoop();
            return;
        }

        if (isCasinoInRoomView()) {
            runCasinoMemberLoop();
            processCasinoMatchResult();
            return;
        }

        if (casinoClickWithCooldown("submit-round", findCasinoSubmitButton())) return;
        processCasinoMatchResult();
        casinoClickWithCooldown("return-room", findCasinoReturnButton());
    }

    function casinoOnVisibilityChange() {
        if (!document.hidden && casinoHosting) {
            runCasinoTick();
        }
    }

    function startCasinoHosting() {
        if (casinoIntervalId) return;
        casinoIntervalId = window.setInterval(runCasinoTick, appSettings.casino.loopMs);
        document.addEventListener("visibilitychange", casinoOnVisibilityChange);
    }

    function stopCasinoHosting(message) {
        if (!casinoHosting && !casinoIntervalId) return;
        if (casinoIntervalId) {
            clearInterval(casinoIntervalId);
            casinoIntervalId = null;
        }
        document.removeEventListener("visibilitychange", casinoOnVisibilityChange);
        setCasinoUi(false);
        if (message) log(message, "warn");
    }

    function toggleCasinoHosting() {
        if (taskRunning) {
            log("请先停止当前任务", "warn");
            return;
        }
        if (casinoHosting) {
            stopCasinoHosting("比大小托管已关闭");
            return;
        }

        casinoActiveStake = null;
        resetCasinoSessionSelf();
        setCasinoUi(true);
        resolveCasinoStakeFromPage();
        const stake = readCasinoStake();
        const lossLimit = getCasinoLossLimit();
        log(
            `比大小托管已激活${stake ? `，底注 ${stake}` : "，底注待识别"}${lossLimit ? `，亏损上限 ${lossLimit}` : ""}${isCasinoBlacklistEnabled() ? `，黑名单 ${readCasinoBlacklistUserIds().size} 人` : ""}`,
            "ok",
        );
        renderCasinoStatsPanel();
        startCasinoHosting();
        runCasinoTick();
    }

    casinoBtn.onclick = () => {
        toggleCasinoHosting();
    };

    function findEnabledButton(buttons, fromEnd = false) {
        if (!buttons?.length) return null;
        const list = fromEnd ? [...buttons].reverse() : [...buttons];
        return list.find((btn) => !btn.disabled && !btn.hasAttribute("disabled")) || null;
    }

    function findBestStaminaSupplyButton(buttons, current, goal, cap) {
        if (!buttons?.length) return null;
        const stamina = Math.max(0, Number(current) || 0);
        const limit = Math.max(1, Number(cap) || 100);
        const target = Math.min(Math.max(1, Number(goal) || 1), limit);
        let bestBtn = null;
        let bestScore = Number.POSITIVE_INFINITY;
        buttons.forEach((btn, index) => {
            if (btn.disabled || btn.hasAttribute("disabled")) return;
            const item = TERRITORY_STAMINA_ITEMS[index];
            if (!item) return;
            const after = Math.min(stamina + item.restore, limit);
            const goalWaste = Math.max(0, after - target);
            const capWaste = Math.max(0, stamina + item.restore - limit);
            const score =
                after < target
                    ? 10000 - after
                    : goalWaste * 10 + capWaste * 100 + item.restore;
            if (score < bestScore) {
                bestScore = score;
                bestBtn = btn;
            }
        });
        return bestBtn || findEnabledButton(buttons, false);
    }

    function isSupplyPanelOpen() {
        return !!(
            getEl(".supply-stamina-info") ||
            getEl(".team-dungeon-supply-body") ||
            getEl(".supply-actions") ||
            getEl(".supply-panel-body") ||
            getEl("[class*='supply-body']")
        );
    }

    function findSupplyPanelToggle() {
        const byText = [...document.querySelectorAll("button, .supply-toggle, [class*='supply-toggle'], [class*='supply-header']")].find(
            (el) => isVisibleEl(el) && /补充体力|⚡\s*补充/.test(el.textContent || ""),
        );
        if (byText) return byText;

        const candidates = [
            getEl(".team-dungeon-supply-toggle"),
            getEl(".supply-toggle-stamina")?.closest(
                "button, .supply-toggle, [class*='supply-toggle'], [class*='supply-header']",
            ),
            getEl(".supply-toggle-stamina"),
        ];
        return candidates.find((el) => isVisibleEl(el)) || null;
    }

    async function ensureSupplyPanelOpen() {
        if (isSupplyPanelOpen()) return true;

        for (let attempt = 0; attempt < 3; attempt++) {
            const toggle = findSupplyPanelToggle();
            if (!toggle) return false;
            safeClick(toggle);
            await sleep(450);
            if (isSupplyPanelOpen()) return true;
        }
        return isSupplyPanelOpen();
    }

    /**
     * 补体力：仅通过页面补给按钮（背包优先，再购买）
     * @param {number} target - 目标体力
     * @returns {Promise<boolean>} 是否达到目标
     */
    async function usePower(target = 50, isAborted = shouldStop) {
        const cap = readSupplyStaminaCapFromDom();
        const goal = Math.min(Math.max(1, Number(target) || 20), cap);

        await ensureSupplyPanelOpen();
        let stamina = readTeamDungeonStaminaFromPage("dom-start");
        if (stamina >= goal) return true;

        let idleRounds = 0;
        for (let attempt = 0; attempt < appSettings.dungeon.maxSupplyAttempts; attempt++) {
            if (isAborted()) return false;
            stamina = readTeamDungeonStaminaFromPage("dom-loop");
            if (stamina >= goal) return true;

            const useBtns = getEl(
                ".supply-actions .supply-action-group:first-child .team-dungeon-mini-btn",
                true,
            );
            const useBtn = findBestStaminaSupplyButton(useBtns, stamina, goal, cap);
            if (useBtn) {
                idleRounds = 0;
                safeClick(useBtn);
                log(`使用体力道具（${stamina}/${goal}）`, "ok");
                await sleep(appSettings.dungeon.useSleepMs);
                continue;
            }

            const buyBtns = getEl(
                ".supply-actions .supply-action-group:last-child .team-dungeon-mini-btn",
                true,
            );
            const buyBtn = findBestStaminaSupplyButton(buyBtns, stamina, goal, cap);
            if (buyBtn) {
                idleRounds = 0;
                safeClick(buyBtn);
                log(`购买体力道具（${stamina}/${goal}）`, "ok");
                await sleep(appSettings.dungeon.useSleepMs);
                continue;
            }

            idleRounds += 1;
            if (idleRounds === 2) await ensureSupplyPanelOpen();
            if (idleRounds >= 6) {
                stamina = readTeamDungeonStaminaFromPage("dom-idle");
                log(`体力不足 ${stamina}/${goal}，补给已用尽`, "err");
                return stamina >= goal;
            }
            await sleep(500);
        }

        stamina = readTeamDungeonStaminaFromPage("dom-end");
        if (stamina >= goal) return true;
        log(`补体力超过 ${appSettings.dungeon.maxSupplyAttempts} 次仍未达标`, "warn");
        return stamina >= goal;
    }

    async function runTask(name, runner, { requireLogin = true } = {}) {
        if (taskRunning) {
            log("已有任务在运行", "warn");
            return;
        }
        if (requireLogin && isLogin()) {
            log("请先登录后再运行功能", "warn");
            return;
        }
        stopRequested = false;
        setTaskUi(true);
        log(`开始：${name}`, "ok");
        let outcome = "done";
        try {
            await runner();
            if (stopRequested) outcome = "stopped";
        } catch (err) {
            outcome = stopRequested ? "stopped" : "error";
            if (outcome === "error") {
                log(`${name} 失败：${err?.message || err}`, "err");
            }
        } finally {
            const wasStopped = stopRequested || outcome === "stopped";
            setTaskUi(false);
            if (wasStopped) {
                log(`${name} 已停止`, "warn");
                log("停止成功", "ok");
            } else if (outcome === "done") {
                log(`${name} 完成`, "ok");
            }
        }
    }

    async function autoLogin(account, password) {
        account = String(account || "").trim();
        password = String(password || "");
        if (!account || !password) {
            alert("请输入账号和密码");
            return;
        }

        await runTask(
            "自动登录",
            async () => {
            safeClick(getEl(".main-nav .nav-item", true)?.[0]);
            await sleep(1000);
            if (shouldStop()) return;

            if (isLogin()) {
                safeClick(getEl(".user-guest-card button"));
            } else {
                const logoutBtn = [...(getEl(".logged-actions button", true) || [])].find((btn) =>
                    /退出|登出/.test(btn.textContent || ""),
                );
                safeClick(logoutBtn || getEl(".logged-actions button", true)?.[3]);
                await sleep(500);
                safeClick(getEl(".el-overlay.is-message-box .el-message-box__btns button", true)?.[1]);
                await sleep(800);
                if (shouldStop()) return;
                safeClick(getEl(".user-guest-card button"));
            }

            await sleep(600);
            setInputValue(
                getEl(".form-body input.el-input__inner[type='text'][autocomplete='username']"),
                account,
            );
            setInputValue(
                getEl(".form-body input.el-input__inner[type='password'][autocomplete='current-password']"),
                password,
            );
            await sleep(400);
            safeClick(getEl(".agreement"));
            await sleep(100);
            safeClick(getEl(".submit-btn"));
            },
            { requireLogin: false },
        );
    }

    function executeFunction(functionName) {
        switch (functionName) {
            case "BOSS":
            case "帮派BOSS":
                runTask("帮派BOSS", executeHelpBoss);
                break;
            case "境界":
            case "境界修炼":
                runTask("境界修炼", executeHelpJingjie);
                break;
            case "宝箱":
            case "典藏宝箱":
                runTask("典藏宝箱", executeCollectionChest);
                break;
            case "用魂珠":
            case "魂珠使用":
                runTask("背包魂珠", executeUseInventoryBeads);
                break;
            case "合魂珠":
            case "魂珠合成":
                runTask("魂珠合成", executeMergeBeads);
                break;
            case "卸魂珠":
            case "魂珠卸载":
                runTask("魂珠卸载", executeUnloadWeaponBeads);
                break;
        }
    }

    async function executeHelpBoss() {
        if (!(await gotoQpetHome())) return;
        if (!clickSidebarItem(1, "帮派")) {
            log("未找到帮派入口", "err");
            return;
        }
        await sleep(1000);
        safeClick(getEl(".content-panel .gtab-bar .gtab-btn", true)?.[1]);
        await sleep(1000);
        if (shouldStop()) return;

        const bossCards = getEl(".boss-card-list .boss-card.boss-skill-done", true);
        if (bossCards?.length) {
            for (const item of bossCards) {
                if (shouldStop()) return;
                const costHint = item?.querySelector?.(".boss-action-row .boss-cost-hint")?.textContent;
                if (!costHint?.includes("首次免费")) continue;
                safeClick(item?.querySelector?.(".boss-action-row .wap-fight-btn.boss-fight-btn"));
                log("挑战免费 BOSS", "ok");
                await sleep(appSettings.boss.challengeDelayMs);
                await closeDialogs(2);
            }
        }

        const bookText = getEl(".boss-info-bar .bib-item:last-child b")?.textContent;
        const bookCount = parseInt(bookText, 10);
        if (!bookCount || bookCount <= 0) {
            log("无挑战书，跳过付费挑战", "warn");
            return;
        }

        for (let i = 0; i < bookCount; i++) {
            if (shouldStop()) return;
            const btn = getEl(".boss-card-list .boss-card.boss-skill-done", false, true)
                ?.querySelector?.(".boss-action-row .wap-fight-btn.boss-fight-btn");
            const label = btn?.textContent?.replace(/\s/g, "") || "";
            if (!btn || label.includes("今日已满")) break;
            safeClick(btn);
            log(`挑战书 ${i + 1}/${bookCount}`, "ok");
            await sleep(appSettings.boss.challengeDelayMs);
            await closeDialogs(2);
        }
    }

    async function executeHelpJingjie() {
        if (!(await gotoQpetHome())) return;
        if (!clickSidebarItem(0, "境界")) {
            log("未找到境界入口", "err");
            return;
        }
        await sleep(1000);

        const layerText = getEl(".realm-bar-row:first-child .realm-exp-text")?.textContent || "";
        const layer = parseInt(layerText.split("/")[0]?.match(/\d+/)?.[0] || "0", 10) || 0;
        log(`当前层数 ${layer}`, "ok");

        const powered = await usePower(appSettings.realm.targetStamina);
        if (!powered) return;
        if (shouldStop()) return;

        safeClick(getEl(".realm-bt-actions button"));
        await sleep(800);

        const sum = parseInt(getEl(".realm-section:last-child .wap-info strong")?.textContent, 10) || 0;
        const mountainCards = getEl(".mountain-card", true);
        const mountainIndex = layer >= 61 ? 2 : layer >= 31 ? 1 : 0;
        const mountainCard = mountainCards?.[mountainIndex] || mountainCards?.[0];
        const immortalCards = mountainCard?.querySelectorAll?.(".immortal-grid .immortal-card");

        if (!immortalCards?.length || !sum) {
            log("未找到可挑战的仙山卡片", "warn");
            return;
        }

        for (let i = sum - 1; i >= 0; i--) {
            if (shouldStop()) return;
            if (i === sum - 1) {
                const lastBtn = immortalCards[immortalCards.length - 1]?.querySelector?.(".immortal-actions button");
                const lastLabel = lastBtn?.querySelector?.("span")?.textContent?.replace(/\s/g, "") || "";
                if (lastLabel === "挑战") safeClick(lastBtn);
                else safeClick(immortalCards[immortalCards.length - 2]?.querySelector?.(".immortal-actions button"));
            } else {
                safeClick(immortalCards[i === 3 ? 2 : i]?.querySelector?.(".immortal-actions button"));
            }
            log(`境界挑战 ${sum - i}/${sum}`, "ok");
            await sleep(appSettings.realm.challengeDelayMs);
            await closeDialogs(2);
        }
    }

    function bootScript() {
        removeTerritoryPageClockAdvance();
        initSiteEnhancements();
        initAuctionFeature();
        bindCasinoBlacklistHandler();
        initCasinoUi();

        if (sessionStorage.getItem(TERRITORY_PENDING_KEY) === "1" && isTerritoryPage() && isUserLoggedIn()) {
            sessionStorage.removeItem(TERRITORY_PENDING_KEY);
            setTerritoryUi(true);
            const pendingTargets = parseTerritoryAttackTargets();
            if (pendingTargets.length && territoryAutoAttackEnabled()) {
                log(`抢地盘已激活，监控 ${pendingTargets.length} 个目标：${pendingTargets.join("、")}`, "ok");
            } else {
                log("抢地盘简洁模式已激活", "ok");
            }
            (async () => {
                await waitForEl(".terr-map-list", 15000);
                await territoryRestoreExpandedMaps();
                startTerritoryFocus();
            })();
        } else if (sessionStorage.getItem(TERRITORY_PENDING_KEY) === "1") {
            sessionStorage.removeItem(TERRITORY_PENDING_KEY);
        }

        if (sessionStorage.getItem(DUNGEON_PENDING_KEY) === "1" && isDungeonPage()) {
            sessionStorage.removeItem(DUNGEON_PENDING_KEY);
            setDungeonUi(true);
            log("秘境托管已激活", "ok");
            (async () => {
                await waitForEl(".dungeon-mode-tabs, .team-dungeon-section", 15000);
                await ensureTeamDungeonTab();
                await ensureDungeonStaminaLedgerBootstrapped();
                startDungeonHosting();
                dungeonHostingTick();
            })();
        }

        if (sessionStorage.getItem(ABYSS_PENDING_KEY) === "1" && isDungeonPage()) {
            sessionStorage.removeItem(ABYSS_PENDING_KEY);
            setAbyssUi(true);
            log("深渊托管已激活", "ok");
            (async () => {
                await waitForEl(".dungeon-mode-tabs, .team-dungeon-section", 15000);
                await ensureTeamDungeonTab();
                await ensureDungeonStaminaLedgerBootstrapped();
                startAbyssHosting();
                abyssHostingTick();
            })();
        }

        if (sessionStorage.getItem(TOWER_PENDING_KEY) === "1" && isTowerPage()) {
            sessionStorage.removeItem(TOWER_PENDING_KEY);
            setTowerUi(true);
            log("斗塔托管已激活", "ok");
            (async () => {
                await waitForEl(".tower-grid, .tower-floor-btn", 15000);
                startTowerHosting();
                towerHostingTick();
            })();
        }
    }

    if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", bootScript, { once: true });
    } else {
        bootScript();
    }
})();
