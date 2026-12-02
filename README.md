<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>PASTEL ARCHIVE</title>

  <!-- Mona & MonaS 웹폰트 -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/mona.css" />
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/MonadABXY/mona-font/web/monas.css" />
  <!-- TRPG 로그 본문 가독성 격리용 Pretendard -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css" />

  <style>
    :root {
      --bg-pink: #F4B2BC;
      --pink-light: #FCE4E8;
      --pink-card: #FFF7F8;
      --white-pure: #FFFFFF;
      --rose: #E394A1;
      --rose-bright: #E26D85;
      --rose-deep: #C95B6E;
      --border-pink: #E394A1;
      --cocoa: #4A252C;
      --cocoa-soft: #7E565E;

      --ui-font: 'Mona', 'Mona12', 'Mona16', 'MonaS', '모나', '모나12', '모나S', sans-serif;
      --log-font: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    /* UI 전역 Mona / MonaS 폰트 적용 */
    html, body, button, input, textarea, select, h1, h2, h3, p, span, div, label, strong, td, th {
      font-family: var(--ui-font) !important;
      color: var(--cocoa);
    }

    /* TRPG 로그 본문 영역은 Pretendard 폰트 격리 */
    .trpg-log-isolated,
    .trpg-log-isolated * {
      font-family: var(--log-font) !important;
      letter-spacing: -0.01em;
    }

    body {
      margin: 0;
      padding: 16px;
      background-color: var(--bg-pink);
      background-image: radial-gradient(rgba(255, 255, 255, 0.3) 1.5px, transparent 1.5px);
      background-size: 20px 20px;
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* 에디터 / 보기 전용 UI 제어 */
    body:not(.is-editor) .editor-only {
      display: none !important;
    }

    body.is-editor .viewer-only {
      display: none !important;
    }

    /* 순수 CSS 분홍색 세모 도형 (이모지 및 유니코드 화살표 완전 배제) */
    .css-tri-left {
      display: inline-block;
      width: 0;
      height: 0;
      border-style: solid;
      border-width: 5px 8px 5px 0;
      border-color: transparent var(--rose-bright) transparent transparent;
      vertical-align: middle;
      transition: border-color 0.15s ease;
    }

    .css-tri-right {
      display: inline-block;
      width: 0;
      height: 0;
      border-style: solid;
      border-width: 5px 0 5px 8px;
      border-color: transparent transparent transparent var(--rose-bright);
      vertical-align: middle;
      transition: border-color 0.15s ease;
    }

    .css-tri-left.lg {
      border-width: 7px 11px 7px 0;
    }

    .css-tri-right.lg {
      border-width: 7px 0 7px 11px;
    }

    .retro-btn:hover .css-tri-left,
    .cal-nav-btn:hover .css-tri-left,
    .pink-cycle-btn:hover .css-tri-left {
      border-color: transparent var(--white-pure) transparent transparent;
    }

    .retro-btn:hover .css-tri-right,
    .cal-nav-btn:hover .css-tri-right,
    .pink-cycle-btn:hover .css-tri-right {
      border-color: transparent transparent transparent var(--white-pure);
    }

    /* 공통 레트로 컨테이너 및 버튼 */
    .retro-box {
      background-color: var(--white-pure);
      border: 2px solid var(--border-pink);
      border-radius: 16px;
      box-shadow: 4px 4px 0px rgba(201, 91, 110, 0.24);
    }

    .retro-subcard {
      background-color: var(--pink-card);
      border: 1.5px dashed var(--border-pink);
      border-radius: 12px;
    }

    .retro-btn {
      background-color: var(--white-pure);
      border: 1.5px solid var(--border-pink);
      border-radius: 11px;
      box-shadow: 2px 2px 0px rgba(201, 91, 110, 0.24);
      color: var(--cocoa);
      cursor: pointer;
      font-weight: 700;
      font-size: 12.5px;
      padding: 6px 13px;
      min-height: 34px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: transform 0.14s ease, background-color 0.16s ease, color 0.16s ease;
      user-select: none;
    }

    .retro-btn:hover {
      background-color: var(--rose);
      color: var(--white-pure);
      border-color: var(--rose-deep);
      transform: translate(-1px, -1px);
    }

    .retro-btn:active {
      transform: translate(1px, 1px);
    }

    .retro-btn-active {
      background-color: var(--rose-deep) !important;
      color: var(--white-pure) !important;
      border-color: var(--rose-deep) !important;
    }

    .badge-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 10px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.04em;
      background: var(--pink-light);
      color: var(--rose-deep);
      border: 1px solid var(--border-pink);
    }

    .retro-input, .retro-textarea, .retro-select {
      width: 100%;
      padding: 8px 11px;
      border: 1.5px solid var(--border-pink);
      border-radius: 10px;
      background: var(--white-pure);
      font-size: 13.5px;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .retro-input:focus, .retro-textarea:focus, .retro-select:focus {
      border-color: var(--rose-deep);
      box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.7);
    }

    ::-webkit-scrollbar { width: 7px; height: 7px; }
    ::-webkit-scrollbar-track { background: #FFF2F5; border-radius: 999px; }
    ::-webkit-scrollbar-thumb { background: #E394A1; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #C95B6E; }

    /* =====================================================================
       전역 PNG 스티커 레이어 (편집 모드 ON 시 모든 화면에서 자유 배치 가능)
       ===================================================================== */
    .global-sticker-stage {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 120;
      overflow: hidden;
    }

    .png-sticker {
      position: absolute;
      pointer-events: auto;
      user-select: none;
      touch-action: none;
      transform-origin: center center;
      background: transparent !important;
      border: none !important;
    }

    body.is-editor .png-sticker {
      cursor: grab;
    }

    body:not(.is-editor) .png-sticker {
      pointer-events: none;
    }

    .png-sticker img {
      display: block;
      width: 100%;
      height: auto;
      background: transparent !important;
      border: none !important;
      filter: drop-shadow(0 4px 6px rgba(74, 37, 44, 0.2));
      pointer-events: none;
    }

    body.is-editor .png-sticker.selected {
      outline: 1.5px dashed var(--rose-deep);
      outline-offset: 4px;
      z-index: 130;
    }

    .sticker-resize-handle {
      display: none;
      position: absolute;
      right: -14px;
      bottom: -14px;
      width: 28px;
      height: 28px;
      background: var(--rose-deep);
      border: 2px solid var(--white-pure);
      border-radius: 50%;
      cursor: nwse-resize;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.24);
      z-index: 135;
      align-items: center;
      justify-content: center;
      color: var(--white-pure);
      font-size: 12px;
      font-weight: 700;
      touch-action: none;
    }

    body.is-editor .png-sticker.selected .sticker-resize-handle {
      display: flex;
    }

    .floating-sticker-toolbar {
      position: fixed;
      top: 62px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 175;
      display: none;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      padding: 8px 14px;
      background: var(--white-pure);
      border: 2px solid var(--rose-deep);
      border-radius: 13px;
      box-shadow: 4px 4px 0px rgba(201, 91, 110, 0.3);
      font-size: 12px;
    }

    body.is-editor .floating-sticker-toolbar.active {
      display: flex;
    }

    /* 파일 드래그 앤 드롭 안내 오버레이 */
    .drop-zone-overlay {
      position: fixed;
      inset: 14px;
      z-index: 240;
      background: rgba(255, 247, 248, 0.9);
      border: 3px dashed var(--rose-deep);
      border-radius: 20px;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 8px;
      pointer-events: none;
      text-align: center;
      padding: 20px;
    }

    .drop-zone-overlay.active {
      display: flex;
    }

    /* =====================================================================
       상단 우측 유틸리티 & 서버 저장 상태 / 편집 모드 바
       ===================================================================== */
    .utility-header {
      max-width: 1200px;
      margin: 0 auto 12px auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      position: relative;
      z-index: 140;
    }

    .mode-indicator {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 12px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.9);
      border: 1.5px solid var(--border-pink);
      font-size: 11.5px;
      font-weight: 700;
      color: var(--cocoa);
    }

    body.is-editor .mode-indicator {
      background: var(--rose-deep);
      color: var(--white-pure);
      border-color: var(--white-pure);
    }

    .server-sync-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 11px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.92);
      border: 1.5px solid var(--border-pink);
      font-size: 11px;
      font-weight: 700;
      color: var(--cocoa-soft);
    }

    .sync-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #66BB6A;
      display: inline-block;
    }

    .sync-dot.syncing {
      background: #FFA726;
    }

    .sync-dot.error {
      background: #EF5350;
    }

    .utility-right-group {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 7px;
      margin-left: auto;
    }

    /* =====================================================================
       1. 초기 메인 화면 (PNG 원본 비율 가변 프로필 + 가로 버튼 3개 + 반투명 원형 캘린더)
       ===================================================================== */
    .gate-stage {
      max-width: 780px;
      min-height: calc(100vh - 96px);
      margin: 0 auto;
      padding: 10px 14px 68px 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      background: transparent;
      position: relative;
      z-index: 20;
    }

    .gate-avatar-wrap {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background: transparent;
      border: none;
      border-radius: 0;
      box-shadow: none;
      margin-bottom: 14px;
      max-width: 100%;
      transition: transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    body.is-editor .gate-avatar-wrap {
      cursor: pointer;
    }

    body.is-editor .gate-avatar-wrap:hover {
      transform: scale(1.03);
    }

    .gate-avatar-wrap img {
      display: block;
      width: auto;
      height: auto;
      max-width: min(320px, 86vw);
      max-height: 280px;
      object-fit: contain;
      background: transparent;
      filter: drop-shadow(0 6px 14px rgba(201, 91, 110, 0.28));
    }

    .gate-avatar-hover {
      position: absolute;
      inset: 0;
      border-radius: 14px;
      background: rgba(74, 37, 44, 0.48);
      color: var(--white-pure);
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      transition: opacity 0.2s ease;
    }

    body.is-editor .gate-avatar-wrap:hover .gate-avatar-hover {
      opacity: 1;
    }

    .gate-title-area {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      margin-bottom: 4px;
      width: 100%;
    }

    .gate-title-display {
      margin: 0;
      font-size: 23px;
      font-weight: 700;
      color: var(--white-pure);
      text-shadow: 0 2px 6px rgba(201, 91, 110, 0.52);
      padding: 4px 12px;
      border-radius: 12px;
    }

    .gate-subtitle-display {
      margin: 0 0 18px 0;
      font-size: 12.5px;
      font-weight: 700;
      color: var(--white-pure);
      text-shadow: 0 1px 4px rgba(201, 91, 110, 0.45);
    }

    .gate-nav-buttons {
      display: flex;
      flex-direction: row;
      flex-wrap: wrap;
      justify-content: center;
      align-items: center;
      gap: 14px;
      width: 100%;
      margin-bottom: 22px;
    }

    .gate-rect-btn {
      min-width: 124px;
      padding: 11px 22px;
      border-radius: 14px;
      background: linear-gradient(180deg, #FFFFFF 0%, #FCE4E8 100%);
      border: 2px solid var(--rose-deep);
      box-shadow: 3px 3px 0px rgba(201, 91, 110, 0.34);
      color: var(--rose-deep);
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 0.02em;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      white-space: nowrap;
      transition: transform 0.16s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.16s ease, color 0.16s ease, box-shadow 0.16s ease;
    }

    .gate-rect-btn:hover {
      background: linear-gradient(180deg, #E394A1 0%, #C95B6E 100%);
      color: var(--white-pure);
      border-color: var(--white-pure);
      transform: translateY(-3px);
      box-shadow: 4px 6px 0px rgba(201, 91, 110, 0.42);
    }

    .gate-rect-btn:active {
      transform: translate(1px, 1px);
      box-shadow: 2px 2px 0px rgba(201, 91, 110, 0.34);
    }

    @media (max-width: 480px) {
      .gate-nav-buttons { gap: 9px; }
      .gate-rect-btn { min-width: 94px; padding: 10px 13px; font-size: 13px; }
    }

    /* =====================================================================
       미니 기념일 & 디데이 캘린더 (반투명 원형 마커)
       ===================================================================== */
    .mini-calendar-card {
      width: 100%;
      max-width: 348px;
      background: rgba(255, 255, 255, 0.97);
      border: 2px solid var(--border-pink);
      border-radius: 15px;
      box-shadow: 4px 4px 0px rgba(201, 91, 110, 0.26);
      padding: 12px 13px;
      text-align: left;
    }

    .cal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 8px;
      padding-bottom: 6px;
      border-bottom: 1.5px dashed var(--border-pink);
    }

    .cal-nav-btn {
      width: 26px;
      height: 26px;
      border-radius: 8px;
      border: 1px solid var(--border-pink);
      background: var(--pink-card);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      transition: background-color 0.14s ease;
    }

    .cal-nav-btn:hover {
      background: var(--rose-deep);
    }

    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 3px;
      text-align: center;
    }

    .cal-weekday {
      font-size: 10px;
      font-weight: 700;
      color: var(--cocoa-soft);
      padding: 2px 0;
    }

    .cal-day {
      position: relative;
      height: 30px;
      border-radius: 8px;
      font-size: 11.5px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      color: var(--cocoa);
      background: transparent;
      transition: background-color 0.14s ease;
    }

    .cal-day:hover {
      background: rgba(252, 228, 232, 0.65);
    }

    .cal-day.is-empty {
      cursor: default;
      pointer-events: none;
    }

    .cal-day-circle {
      position: absolute;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      z-index: 1;
      pointer-events: none;
      transition: transform 0.15s ease;
    }

    .cal-day:hover .cal-day-circle {
      transform: scale(1.1);
    }

    .cal-day-num {
      position: relative;
      z-index: 2;
      line-height: 1;
    }

    .cal-day.is-today .cal-day-num {
      text-decoration: underline;
      text-underline-offset: 2px;
      color: var(--rose-deep);
    }

    .cal-day.is-selected {
      outline: 1.5px solid var(--rose-deep);
      outline-offset: -1px;
    }

    .cal-event-footer {
      margin-top: 9px;
      padding-top: 8px;
      border-top: 1.5px dashed var(--border-pink);
      font-size: 11.5px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .dday-pill {
      display: inline-flex;
      align-items: center;
      padding: 1px 7px;
      border-radius: 999px;
      font-size: 10.5px;
      font-weight: 700;
      letter-spacing: 0.02em;
      white-space: nowrap;
    }

    .cal-upcoming-box {
      margin-top: 4px;
      padding-top: 6px;
      border-top: 1px dotted var(--border-pink);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .cal-upcoming-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      font-size: 11px;
      padding: 3px 6px;
      border-radius: 7px;
      background: var(--pink-card);
      cursor: pointer;
    }

    .cal-upcoming-row:hover {
      background: var(--pink-light);
    }

    /* =====================================================================
       2. 플로팅 BGM 위젯 (MP3 + YouTube 링크 재생 + 드래그 + 축소/확대)
       ===================================================================== */
    .bgm-window {
      position: fixed;
      bottom: 18px;
      left: 18px;
      width: 294px;
      z-index: 155;
      background: var(--white-pure);
      border: 2px solid var(--border-pink);
      border-radius: 14px;
      box-shadow: 4px 4px 0px rgba(201, 91, 110, 0.28);
      overflow: hidden;
      transition: width 0.2s ease;
    }

    .bgm-window.hidden-window {
      display: none;
    }

    .bgm-window.minimized {
      width: 266px;
    }

    .bgm-titlebar {
      background: linear-gradient(90deg, #E394A1 0%, #F4B2BC 100%);
      padding: 6px 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      cursor: move;
      user-select: none;
      color: var(--white-pure);
      font-size: 11.5px;
      font-weight: 700;
    }

    .bgm-titlebar span {
      color: var(--white-pure);
    }

    .bgm-window:not(.minimized) .bgm-titlebar {
      border-bottom: 1.5px solid var(--border-pink);
    }

    .bgm-mini-controls {
      display: none;
      align-items: center;
      gap: 5px;
      flex: 1;
      min-width: 0;
    }

    .bgm-window.minimized .bgm-title-label {
      display: none;
    }

    .bgm-window.minimized .bgm-mini-controls {
      display: flex;
    }

    .bgm-mini-title {
      flex: 1;
      min-width: 0;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      font-size: 11.5px;
      color: var(--white-pure);
    }

    .bgm-win-btn {
      min-width: 22px;
      height: 22px;
      padding: 0 5px;
      border-radius: 6px;
      border: 1px solid rgba(255, 255, 255, 0.88);
      background: rgba(255, 255, 255, 0.28);
      color: var(--white-pure);
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .bgm-win-btn:hover {
      background: var(--white-pure);
      color: var(--rose-deep);
    }

    .bgm-body {
      padding: 12px;
    }

    .bgm-window.minimized .bgm-body {
      display: none;
    }

    .cd-stage {
      position: relative;
      width: 164px;
      height: 122px;
      margin: 0 auto 10px auto;
      display: flex;
      align-items: center;
    }

    @keyframes spinDisc {
      from { transform: translateY(-50%) rotate(0deg); }
      to { transform: translateY(-50%) rotate(360deg); }
    }

    .cd-disc {
      position: absolute;
      right: 12px;
      top: 50%;
      transform: translateY(-50%);
      width: 104px;
      height: 104px;
      border-radius: 50%;
      background:
        radial-gradient(circle at center, transparent 14px, rgba(255,255,255,0.65) 15px, transparent 17px),
        conic-gradient(from 30deg, #FCE4E8, #FFFFFF, #F4B2BC, #E6D8FA, #FCE4E8, #FFFFFF, #F4B2BC);
      border: 2px solid var(--border-pink);
      box-shadow: 0 3px 8px rgba(74, 37, 44, 0.14);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: right 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
      z-index: 1;
    }

    .cd-stage.is-playing .cd-disc {
      right: -4px;
      animation: spinDisc 4.5s linear infinite;
    }

    .cd-disc-center {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: var(--white-pure);
      border: 2.5px solid var(--bg-pink);
    }

    .cd-cover-box {
      position: relative;
      z-index: 2;
      width: 114px;
      height: 114px;
      border-radius: 10px;
      background: var(--pink-light);
      border: 2px solid var(--border-pink);
      overflow: hidden;
    }

    body.is-editor .cd-cover-box {
      cursor: pointer;
    }

    .cd-cover-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .cd-cover-hover {
      position: absolute;
      inset: 0;
      background: rgba(74, 37, 44, 0.48);
      color: var(--white-pure);
      font-size: 10.5px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      transition: opacity 0.2s ease;
    }

    body.is-editor .cd-cover-box:hover .cd-cover-hover {
      opacity: 1;
    }

    .yt-badge-tag {
      position: absolute;
      top: 5px;
      left: 5px;
      padding: 1px 6px;
      border-radius: 6px;
      background: var(--rose-deep);
      color: var(--white-pure);
      font-size: 9.5px;
      font-weight: 700;
      border: 1px solid var(--white-pure);
    }

    /* 브라우저 정책상 YouTube IFrame API가 정상 재생되도록 실제 뷰포트 모서리에 2x2px로 마운트 */
    #yt-live-player-mount {
      position: fixed;
      bottom: 2px;
      right: 2px;
      width: 2px;
      height: 2px;
      opacity: 0.02;
      overflow: hidden;
      pointer-events: none;
      z-index: 1;
    }

    .retro-range {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 5px;
      background: var(--pink-light);
      border-radius: 999px;
      border: 1px solid var(--border-pink);
      outline: none;
      cursor: pointer;
    }

    .retro-range::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 13px;
      height: 13px;
      border-radius: 50%;
      background: var(--rose-deep);
      border: 2px solid var(--white-pure);
      cursor: pointer;
    }

    .playlist-box {
      max-height: 98px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 4px;
      margin-top: 8px;
    }

    .playlist-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 4px 8px;
      border-radius: 8px;
      border: 1px solid var(--bg-pink);
      background: var(--white-pure);
      font-size: 11.5px;
      cursor: pointer;
    }

    .playlist-item.active {
      background: var(--pink-light);
      border-color: var(--rose-deep);
      font-weight: 700;
      color: var(--rose-deep);
    }

    /* =====================================================================
       3. 서브 페이지 상단 네비게이션 바
       ===================================================================== */
    .subpage-shell {
      max-width: 1180px;
      margin: 0 auto 60px auto;
      position: relative;
      z-index: 20;
    }

    .subpage-nav {
      padding: 10px 14px;
      margin-bottom: 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--white-pure);
    }

    /* =====================================================================
       4. TRPG 로그 카테고리 (책장 뷰 / 개별 로그 리더 뷰 분리)
       ===================================================================== */
    .bookshelf-cabinet {
      background: linear-gradient(180deg, #FFF7F8 0%, #FCE4E8 100%);
      border: 2px solid var(--border-pink);
      border-radius: 14px;
      padding: 18px 16px 0 16px;
      overflow-x: auto;
    }

    .books-row {
      display: flex;
      align-items: flex-end;
      flex-wrap: wrap;
      gap: 12px;
      min-height: 174px;
      padding: 10px 8px 0 8px;
    }

    .shelf-plank {
      height: 15px;
      background: linear-gradient(180deg, #F4B2BC 0%, #E394A1 100%);
      border-top: 2px solid var(--white-pure);
      border-radius: 0 0 10px 10px;
      margin: 0 -16px;
    }

    .book-spine {
      width: 58px;
      height: 158px;
      border-radius: 7px 7px 2px 2px;
      border: 2px solid rgba(74, 37, 44, 0.22);
      box-shadow: -2px 0 0 rgba(255, 255, 255, 0.6) inset, 2px 2px 5px rgba(74, 37, 44, 0.12);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 9px 4px;
      transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.22s ease;
      user-select: none;
      flex-shrink: 0;
    }

    .book-spine:hover {
      transform: translateY(-12px) rotate(-1.5deg);
      box-shadow: 0 10px 16px rgba(201, 91, 110, 0.28);
    }

    .book-spine-band {
      width: 100%;
      height: 4px;
      background: rgba(255, 255, 255, 0.78);
      border-radius: 2px;
    }

    .book-spine-title {
      writing-mode: vertical-rl;
      text-orientation: upright;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 1px;
      max-height: 104px;
      overflow: hidden;
      text-overflow: ellipsis;
      line-height: 1.1;
    }

    .book-spine-tag {
      font-size: 9px;
      background: rgba(255, 255, 255, 0.92);
      color: var(--cocoa);
      padding: 1px 4px;
      border-radius: 5px;
      font-weight: 700;
      max-width: 48px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .add-book-slot {
      width: 56px;
      height: 148px;
      border: 2px dashed var(--border-pink);
      border-radius: 7px;
      background: rgba(255, 255, 255, 0.85);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      cursor: pointer;
      color: var(--rose-deep);
      font-size: 11px;
      font-weight: 700;
      flex-shrink: 0;
      transition: transform 0.16s ease, background-color 0.16s ease;
    }

    .add-book-slot:hover {
      background: var(--white-pure);
      transform: translateY(-5px);
    }

    .color-swatch-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 7px;
      margin-top: 4px;
    }

    .color-swatch {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 2px solid var(--white-pure);
      box-shadow: 0 0 0 1.5px var(--border-pink);
      cursor: pointer;
    }

    .log-stage-wrapper {
      position: relative;
      border: 2px solid var(--border-pink);
      border-radius: 14px;
      background: var(--white-pure);
      overflow: hidden;
    }

    .log-canvas-container {
      position: relative;
      max-height: 660px;
      overflow-y: auto;
      overflow-x: hidden;
      padding: 18px;
      background: var(--white-pure);
      transition: background-color 0.25s ease, color 0.25s ease;
    }

    .log-canvas-container.dark-mode {
      background: #1F1D22;
      color: #F4EFF2;
    }

    /* 코코포리아 주사위 판정 및 /SYSTEM 명령어 가운데 정렬 회색칸 */
    .cocoforia-system-box {
      margin: 10px auto;
      padding: 10px 18px;
      max-width: 92%;
      background-color: #F0F1F4;
      border: 1px solid #D5D7DE;
      border-radius: 10px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
    }

    .dark-mode .cocoforia-system-box {
      background-color: #2B2D35;
      border-color: #424552;
    }

    .cocoforia-system-line {
      position: relative;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 3px 8px;
      border-radius: 6px;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .cocoforia-system-line:hover {
      background-color: rgba(180, 185, 200, 0.22);
    }

    .cocoforia-system-text {
      font-size: 13px;
      font-weight: 600;
      color: #555966;
      line-height: 1.55;
      white-space: pre-wrap;
      word-break: keep-all;
      padding: 1px 6px;
      border-radius: 4px;
    }

    .dark-mode .cocoforia-system-text {
      color: #C7CBD6;
    }

    .log-merged-block {
      display: flex;
      align-items: flex-start;
      gap: 13px;
      padding: 14px 15px;
      margin-bottom: 10px;
      background-color: rgba(255, 247, 248, 0.85);
      border: 1px solid rgba(227, 148, 161, 0.45);
      border-radius: 12px;
    }

    .dark-mode .log-merged-block {
      background-color: rgba(255, 255, 255, 0.04);
      border-color: rgba(255, 255, 255, 0.14);
    }

    .log-char-avatar {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      border: 2px solid var(--bg-pink);
      background: var(--pink-light);
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 15px;
      color: var(--rose-deep);
      overflow: hidden;
      margin-top: 2px;
    }

    .log-char-avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .log-merged-lines {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-top: 6px;
    }

    .log-line-item {
      position: relative;
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 8px;
      padding: 5px 8px;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .log-line-item:hover {
      background-color: rgba(244, 178, 188, 0.24);
    }

    .log-line-text {
      font-size: 14.5px;
      line-height: 1.72;
      white-space: pre-wrap;
      word-break: keep-all;
      padding: 1px 4px;
      border-radius: 4px;
      flex: 1;
    }

    .dark-mode .log-line-text {
      color: #F4EFF2;
    }

    .comment-circle-marker {
      flex-shrink: 0;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: linear-gradient(135deg, #F4B2BC 0%, #C95B6E 100%);
      border: 2px solid var(--white-pure);
      box-shadow: 0 2px 5px rgba(201, 91, 110, 0.42);
      padding: 0;
      cursor: pointer;
      margin-top: 4px;
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .comment-circle-marker:hover {
      transform: scale(1.3);
      background: var(--rose-deep);
    }

    .hl-yellow { background-color: rgba(255, 241, 118, 0.68); color: #3E3320 !important; }
    .hl-pink   { background-color: rgba(244, 178, 188, 0.62); color: #4A252C !important; }
    .hl-mint   { background-color: rgba(167, 243, 208, 0.65); color: #1E3F33 !important; }
    .hl-purple { background-color: rgba(221, 214, 254, 0.72); color: #2E234E !important; }

    .dark-mode .hl-yellow { background-color: rgba(255, 238, 88, 0.34); color: #FFFDE7 !important; }
    .dark-mode .hl-pink   { background-color: rgba(244, 143, 177, 0.35); color: #FCE4E8 !important; }
    .dark-mode .hl-mint   { background-color: rgba(110, 231, 183, 0.32); color: #ECFDF5 !important; }
    .dark-mode .hl-purple { background-color: rgba(196, 181, 253, 0.36); color: #F5F3FF !important; }

    /* 공통 댓글/대댓글 스레드 UI */
    .ebook-action-popover {
      position: fixed;
      z-index: 165;
      background: var(--white-pure);
      border: 2px solid var(--border-pink);
      border-radius: 14px;
      box-shadow: 5px 5px 0px rgba(201, 91, 110, 0.3);
      padding: 12px 14px;
      width: min(370px, calc(100vw - 24px));
      max-height: 76vh;
      overflow-y: auto;
      display: none;
    }

    .ebook-action-popover.open {
      display: block;
    }

    .hl-dot-btn {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 1.5px solid rgba(74, 37, 44, 0.25);
      cursor: pointer;
    }

    .thread-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin: 8px 0;
      max-height: 230px;
      overflow-y: auto;
    }

    .thread-comment-box {
      background: var(--pink-card);
      border: 1px solid var(--bg-pink);
      border-radius: 10px;
      padding: 7px 10px;
      font-size: 12.5px;
      text-align: left;
    }

    .cmt-author-badge {
      display: inline-block;
      font-size: 10.5px;
      font-weight: 700;
      padding: 1px 6px;
      border-radius: 6px;
      background: var(--pink-light);
      color: var(--rose-deep);
      border: 1px solid var(--border-pink);
      margin-bottom: 3px;
    }

    .cmt-author-badge.is-member {
      background: var(--rose-deep);
      color: var(--white-pure);
      border-color: var(--rose-deep);
    }

    .thread-replies-list {
      margin-top: 6px;
      padding-left: 10px;
      border-left: 2px solid var(--rose);
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .thread-reply-item {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 6px;
      background: var(--white-pure);
      border: 1px solid var(--pink-light);
      border-radius: 7px;
      padding: 4px 8px;
      font-size: 12px;
      color: var(--cocoa-soft);
    }

    /* 캐릭터 프로필 크롭/확대 모달 내부 */
    .crop-stage-box {
      position: relative;
      width: 260px;
      height: 260px;
      margin: 0 auto 12px auto;
      border-radius: 14px;
      border: 2px solid var(--border-pink);
      background: var(--pink-light);
      overflow: hidden;
      cursor: grab;
      touch-action: none;
      user-select: none;
    }

    .crop-stage-box:active {
      cursor: grabbing;
    }

    .crop-guide-ring {
      position: absolute;
      inset: 14px;
      border-radius: 50%;
      border: 2px dashed rgba(255, 255, 255, 0.92);
      box-shadow: 0 0 0 999px rgba(74, 37, 44, 0.35);
      pointer-events: none;
    }

    .crop-guide-ring.square-guide {
      border-radius: 12px;
    }

    /* =====================================================================
       5. 스탠딩 카테고리 (데스크탑 2단 레이아웃)
       ===================================================================== */
    .standing-desktop-split {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    @media (min-width: 920px) {
      .standing-desktop-split {
        display: grid;
        grid-template-columns: 1.08fr 0.92fr;
        align-items: start;
        gap: 20px;
      }
    }

    .standing-left-col {
      display: flex;
      flex-direction: column;
    }

    .standing-right-col {
      display: flex;
      flex-direction: column;
      gap: 14px;
      min-width: 0;
    }

    .char-select-stage {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      min-height: 490px;
      padding: 18px 10px 12px 10px;
      margin-bottom: 10px;
      background: linear-gradient(180deg, #FFFFFF 0%, #FFF7F8 65%, #FCE4E8 100%);
      border: 1.5px solid var(--pink-light);
      border-radius: 16px;
      overflow: hidden;
    }

    .pink-cycle-btn {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      background: var(--white-pure);
      border: 2px solid var(--rose-bright);
      box-shadow: 0 4px 10px rgba(226, 109, 133, 0.28);
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      z-index: 25;
      transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.18s ease;
    }

    .pink-cycle-btn:hover {
      background: var(--rose-bright);
      transform: scale(1.1);
    }

    .standing-carousel-track {
      flex: 1;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      position: relative;
      min-height: 460px;
    }

    .standing-side-slot {
      width: 24%;
      max-width: 175px;
      min-height: 290px;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      cursor: pointer;
      opacity: 0.38;
      filter: blur(2.5px);
      transform: scale(0.76);
      transform-origin: bottom center;
      transition: all 0.42s cubic-bezier(0.22, 1, 0.36, 1);
      user-select: none;
      background: transparent !important;
      border: none !important;
      z-index: 5;
    }

    .standing-side-slot:hover {
      opacity: 0.66;
      filter: blur(1px);
      transform: scale(0.81) translateY(-4px);
    }

    .standing-side-slot.is-empty {
      visibility: hidden;
      pointer-events: none;
    }

    .standing-side-slot img {
      width: auto;
      max-width: 100%;
      max-height: 280px;
      object-fit: contain;
      background: transparent !important;
      border: none !important;
      pointer-events: none;
    }

    @keyframes standingSlideFromRight {
      0% { opacity: 0.25; transform: translateX(48px) scale(0.88); filter: blur(2px); }
      100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
    }

    @keyframes standingSlideFromLeft {
      0% { opacity: 0.25; transform: translateX(-48px) scale(0.88); filter: blur(2px); }
      100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
    }

    @keyframes standingPopDefault {
      0% { opacity: 0.3; transform: scale(0.91) translateY(10px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }

    @keyframes idleBreathing {
      0%, 100% { transform: translateY(0px) scale(1); }
      50% { transform: translateY(-6px) scale(1.01); }
    }

    .standing-center-slot {
      width: 52%;
      max-width: 390px;
      min-height: 460px;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      z-index: 15;
      background: transparent !important;
      border: none !important;
      transition: all 0.42s cubic-bezier(0.22, 1, 0.36, 1);
    }

    body.is-editor .standing-center-slot {
      cursor: pointer;
    }

    .standing-center-slot.anim-next {
      animation: standingSlideFromRight 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .standing-center-slot.anim-prev {
      animation: standingSlideFromLeft 0.42s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .standing-center-slot.anim-pop {
      animation: standingPopDefault 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .standing-center-slot img {
      width: auto;
      max-width: 100%;
      max-height: 460px;
      object-fit: contain;
      background: transparent !important;
      border: none !important;
      filter: drop-shadow(0 12px 20px rgba(201, 91, 110, 0.24));
      animation: idleBreathing 4.2s ease-in-out infinite;
    }

    .standing-dots-bar {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      margin-bottom: 4px;
    }

    .standing-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: rgba(201, 91, 110, 0.3);
      border: 1px solid var(--border-pink);
      cursor: pointer;
      padding: 0;
      transition: transform 0.16s ease, background-color 0.16s ease;
    }

    .standing-dot.active {
      background: var(--rose-deep);
      transform: scale(1.32);
    }

    .standing-viewer-single-box {
      width: 100%;
      padding: 16px 18px;
      background-color: var(--pink-card);
      border: 2px solid var(--border-pink);
      border-radius: 14px;
      box-shadow: 3px 3px 0px rgba(201, 91, 110, 0.2);
      text-align: center;
    }

    .standing-viewer-name {
      margin: 0 0 10px 0;
      padding-bottom: 8px;
      border-bottom: 1.5px dashed var(--border-pink);
      font-size: 17px;
      font-weight: 700;
      color: var(--rose-deep);
    }

    .standing-viewer-three-lines {
      margin: 0;
      font-size: 13.5px;
      line-height: 1.75;
      color: var(--cocoa);
      white-space: pre-line;
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    @media (max-width: 720px) {
      .char-select-stage { min-height: 360px; padding: 14px 6px 10px 6px; }
      .standing-carousel-track { min-height: 335px; }
      .standing-side-slot { width: 21%; min-height: 200px; }
      .standing-side-slot img { max-height: 195px; }
      .standing-center-slot { width: 58%; min-height: 335px; }
      .standing-center-slot img { max-height: 335px; }
      .pink-cycle-btn { width: 40px; height: 40px; }
    }

    /* =====================================================================
       6. 갤러리 카테고리
       ===================================================================== */
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 14px;
    }

    .gallery-card {
      background: var(--white-pure);
      border: 1.5px solid var(--border-pink);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 3px 3px 0px rgba(201, 91, 110, 0.22);
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      display: flex;
      flex-direction: column;
    }

    .gallery-card:hover {
      transform: translateY(-4px);
      box-shadow: 4px 6px 0px rgba(201, 91, 110, 0.34);
    }

    .gallery-thumb-wrap {
      width: 100%;
      aspect-ratio: 1 / 1;
      background: var(--pink-light);
      overflow: hidden;
    }

    .gallery-thumb-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .gallery-card-footer {
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 5px;
      flex: 1;
      justify-content: space-between;
    }

    .gallery-caption {
      font-size: 12.5px;
      line-height: 1.45;
      color: var(--cocoa);
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    /* 모달 & 라이트박스 */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(74, 37, 44, 0.48);
      backdrop-filter: blur(3px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 190;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 480px;
      padding: 20px;
      max-height: 90vh;
      overflow-y: auto;
    }

    .lightbox-card {
      width: 100%;
      max-width: 780px;
      padding: 18px;
      max-height: 92vh;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .lightbox-card img {
      max-width: 100%;
      max-height: 56vh;
      object-fit: contain;
      border-radius: 10px;
      border: 2px solid var(--border-pink);
      background: var(--pink-card);
    }

    /* 토스트 알림 */
    .toast-wrap {
      position: fixed;
      bottom: 18px;
      right: 18px;
      z-index: 260;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
    }

    .toast-item {
      background: var(--white-pure);
      border: 2px solid var(--border-pink);
      box-shadow: 4px 4px 0px rgba(201, 91, 110, 0.32);
      border-radius: 12px;
      padding: 9px 14px;
      font-size: 12.5px;
      font-weight: 700;
      color: var(--cocoa);
    }
  </style>
</head>
<body>

  <!-- 토스트 알림 -->
  <div id="toast-wrap" class="toast-wrap"></div>

  <!-- 파일 드래그 앤 드롭 안내 오버레이 -->
  <div id="global-drop-overlay" class="drop-zone-overlay">
    <span class="badge-pill" style="font-size:13px; padding:4px 14px;">FILE DROP</span>
    <strong id="drop-overlay-title" style="font-size:18px; color:#C95B6E;">파일을 여기에 놓아 추가하세요</strong>
    <p id="drop-overlay-desc" style="margin:0; font-size:13px; color:#7E565E;">코코포리아 로그(.html), 갤러리 이미지, 또는 편집 모드 PNG 스티커를 지원합니다.</p>
  </div>

  <!-- 전역 PNG 스티커 스테이지 (편집 모드 ON 시 어느 화면에서나 자유 배치 가능) -->
  <div id="global-sticker-stage" class="global-sticker-stage"></div>

  <!-- 선택된 스티커 회전/삭제 플로팅 툴바 -->
  <div id="floating-sticker-toolbar" class="floating-sticker-toolbar editor-only">
    <strong style="color:#C95B6E;">선택된 스티커:</strong>
    <label style="display:flex; align-items:center; gap:5px;">
      회전:
      <input type="range" id="sticker-rotate-range" min="-180" max="180" value="0" style="width:95px; accent-color:#C95B6E;" />
      <span id="sticker-rotate-val" style="min-width:34px;">0°</span>
    </label>
    <button type="button" id="sticker-delete-btn" class="retro-btn" style="padding:3px 10px; min-height:26px; color:#C95B6E;">스티커 삭제</button>
    <button type="button" id="sticker-done-btn" class="retro-btn" style="padding:3px 10px; min-height:26px;">선택 해제</button>
  </div>

  <!-- 브라우저 정책상 YouTube IFrame API 정상 재생을 위한 2x2px 실제 뷰포트 마운트 -->
  <div id="yt-live-player-mount">
    <div id="yt-iframe-target"></div>
  </div>

  <!-- =====================================================================
       플로팅 BGM 위젯 (MP3 + YouTube 링크 재생 + 드래그 이동 + 축소/확대)
       ===================================================================== -->
  <div id="bgm-floating-window" class="bgm-window">
    <div id="bgm-window-titlebar" class="bgm-titlebar">
      <span class="bgm-title-label">♪ BGM PLAYER</span>

      <div class="bgm-mini-controls">
        <span id="bgm-mini-track-title" class="bgm-mini-title">♪ 연분홍 오르골 데모</span>
        <button type="button" id="bgm-mini-play-btn" class="bgm-win-btn" title="재생/정지">재생</button>
      </div>

      <div style="display:flex; gap:4px; flex-shrink:0;">
        <button type="button" id="bgm-minimize-btn" class="bgm-win-btn" title="축소 / 확대 토글">-</button>
        <button type="button" id="bgm-close-btn" class="bgm-win-btn" title="닫기">×</button>
      </div>
    </div>

    <div class="bgm-body">
      <div id="cd-stage" class="cd-stage">
        <div class="cd-disc">
          <div class="cd-disc-center"></div>
        </div>
        <div id="cd-cover-box" class="cd-cover-box" title="에디터 모드에서 앨범 자켓 변경 가능">
          <img id="cd-cover-img" src="" alt="Album Cover" />
          <span id="cd-yt-badge" class="yt-badge-tag" style="display:none;">YOUTUBE</span>
          <div class="cd-cover-hover editor-only">자켓 변경</div>
        </div>
      </div>

      <audio id="bgm-audio" preload="metadata"></audio>
      <input type="file" id="multi-mp3-input" accept="audio/*" multiple style="display:none;" />
      <input type="file" id="track-cover-input" accept="image/*" style="display:none;" />

      <div style="background:#FCE4E8; border:1px solid #E394A1; border-radius:9px; padding:6px 9px; margin-bottom:8px;">
        <div id="current-track-title" style="font-size:12px; font-weight:700; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">
          ♪ 연분홍 오르골 데모
        </div>
        <div style="margin-top:5px;">
          <input type="range" id="cd-seek-bar" class="retro-range" min="0" max="100" value="0" />
          <div style="display:flex; justify-content:space-between; font-size:10px; color:#7E565E; margin-top:2px;">
            <span id="cd-cur-time">00:00</span>
            <span id="cd-tot-time">00:16</span>
          </div>
        </div>
      </div>

      <div style="display:flex; align-items:center; gap:5px; margin-bottom:8px;">
        <button type="button" id="cd-prev-btn" class="retro-btn" style="padding:4px 10px; min-height:28px;" title="이전 곡">
          <span class="css-tri-left"></span><span class="css-tri-left"></span>
        </button>
        <button type="button" id="cd-play-btn" class="retro-btn retro-btn-active" style="flex:1; padding:4px 8px; min-height:28px; font-size:11.5px;">재생</button>
        <button type="button" id="cd-next-btn" class="retro-btn" style="padding:4px 10px; min-height:28px;" title="다음 곡">
          <span class="css-tri-right"></span><span class="css-tri-right"></span>
        </button>
      </div>

      <div style="display:flex; align-items:center; gap:6px; margin-bottom:8px;">
        <span style="font-size:10.5px; font-weight:700; color:#7E565E;">VOL</span>
        <input type="range" id="cd-vol-bar" class="retro-range" min="0" max="1" step="0.05" value="0.7" />
      </div>

      <!-- 에디터 모드 전용: MP3 파일 추가 / YouTube 링크 추가 / 자켓 변경 -->
      <div class="editor-only" style="display:flex; flex-direction:column; gap:5px;">
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:5px;">
          <button type="button" id="add-tracks-btn" class="retro-btn" style="padding:4px 6px; min-height:28px; font-size:11px; background:#FFF;">+ MP3 추가</button>
          <button type="button" id="open-yt-add-btn" class="retro-btn" style="padding:4px 6px; min-height:28px; font-size:11px; background:#FFF;">+ 유튜브 링크</button>
        </div>
        <button type="button" id="change-cover-btn" class="retro-btn" style="padding:4px 6px; min-height:26px; font-size:11px; background:#FFF;">앨범 자켓 변경</button>
      </div>

      <div id="playlist-container" class="playlist-box"></div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: 원격 서버 직접 저장 연동 설정 모달 (에디터 전용)
       ===================================================================== -->
  <div id="server-config-modal" class="modal-backdrop">
    <div class="retro-box modal-card" style="max-width:440px;">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:12px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">서버 직접 저장 연동 설정</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeServerConfigModal()">×</button>
      </div>

      <p style="margin:0 0 10px 0; font-size:12px; color:#7E565E; line-height:1.5;">
        모든 변경 사항은 내장 서버 데이터베이스(IndexedDB)에 즉시 자동 저장됩니다. 외부 개인 서버 REST API 주소를 입력하면 변경 즉시 원격 서버로도 직접 동기화됩니다.
      </p>

      <form id="server-config-form" style="display:flex; flex-direction:column; gap:10px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">원격 서버 API 엔드포인트 URL (선택)</label>
          <input type="url" id="server-endpoint-input" class="retro-input" placeholder="https://your-server.example.com/api/archive" />
        </div>
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">인증 토큰 / API Key (선택)</label>
          <input type="password" id="server-token-input" class="retro-input" placeholder="Bearer 토큰 입력" />
        </div>
        <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="pullFromRemoteServer()">서버에서 불러오기</button>
          <div style="display:flex; gap:8px;">
            <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeServerConfigModal()">닫기</button>
            <button type="submit" class="retro-btn retro-btn-active">저장 및 동기화</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: YouTube 링크 BGM 추가 모달 (에디터 전용)
       ===================================================================== -->
  <div id="yt-add-modal" class="modal-backdrop">
    <div class="retro-box modal-card" style="max-width:410px;">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:12px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">유튜브 링크 BGM 추가</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeYtAddModal()">×</button>
      </div>

      <form id="yt-add-form" style="display:flex; flex-direction:column; gap:10px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">유튜브 URL *</label>
          <input type="url" id="yt-url-input" class="retro-input" placeholder="https://www.youtube.com/watch?v=... 또는 https://youtu.be/..." required />
        </div>
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">트랙 제목 표시명 (비워두면 자동 추출)</label>
          <input type="text" id="yt-title-input" class="retro-input" placeholder="예: 세션 메인 테마 BGM" />
        </div>
        <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeYtAddModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">트랙 추가</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 0: 로그인 / 회원가입 모달
       ===================================================================== -->
  <div id="auth-modal" class="modal-backdrop">
    <div class="retro-box modal-card" style="max-width:400px;">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:12px;">
        <h3 id="auth-modal-title" style="margin:0; font-size:16px; color:#C95B6E;">회원 로그인</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeAuthModal()">×</button>
      </div>

      <div style="display:flex; gap:6px; margin-bottom:12px;">
        <button type="button" id="auth-tab-login" class="retro-btn retro-btn-active" style="flex:1;" onclick="switchAuthTab('login')">로그인</button>
        <button type="button" id="auth-tab-signup" class="retro-btn" style="flex:1;" onclick="switchAuthTab('signup')">회원가입</button>
      </div>

      <form id="auth-form" style="display:flex; flex-direction:column; gap:10px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">아이디 *</label>
          <input type="text" id="auth-id-input" class="retro-input" placeholder="아이디 입력" required />
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">비밀번호 *</label>
          <input type="password" id="auth-pw-input" class="retro-input" placeholder="비밀번호 입력" required />
        </div>

        <div id="auth-nickname-field" style="display:none;">
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">닉네임 (댓글 및 프로필에 표시) *</label>
          <input type="text" id="auth-nick-input" class="retro-input" placeholder="예: 물깨" maxlength="20" />
        </div>

        <div style="background:#FFF7F8; border:1px dashed #E394A1; border-radius:8px; padding:7px 10px; font-size:11px; color:#7E565E;">
          기본 테스트 계정: 아이디 <strong>admin</strong> / 비밀번호 <strong>1234</strong>
        </div>

        <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeAuthModal()">취소</button>
          <button type="submit" id="auth-submit-btn" class="retro-btn retro-btn-active">로그인</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 1: TRPG 로그 책 추가 / 수정 + 전용 노래 동시 추가 모달
       ===================================================================== -->
  <div id="trpg-book-modal" class="modal-backdrop">
    <div class="retro-box modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:14px;">
        <h3 id="trpg-modal-heading" style="margin:0; font-size:16px; color:#C95B6E;">새 TRPG 로그 책 꽂기</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeTrpgBookModal()">×</button>
      </div>

      <form id="trpg-book-form" style="display:flex; flex-direction:column; gap:12px;">
        <input type="hidden" id="trpg-edit-book-id" value="" />

        <div id="trpg-file-field-wrap">
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">1. 코코포리아 HTML 로그 파일 (.html) *</label>
          <input type="file" id="trpg-book-file" accept=".html,.htm" class="retro-input" />
          <div id="trpg-dropped-file-notice" style="display:none; margin-top:4px; font-size:11.5px; font-weight:700; color:#C95B6E;"></div>
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">2. 책 제목 (시나리오명) *</label>
          <input type="text" id="trpg-book-title" class="retro-input" placeholder="예: 로트카・볼테라의 사랑의 방정식" required />
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div>
            <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">3. 시스템 / 태그</label>
            <input type="text" id="trpg-book-tag" class="retro-input" value="CoC 7판" placeholder="예: CoC 7판" />
          </div>
          <div>
            <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">4. 책등 색상 선택</label>
            <div style="display:flex; align-items:center; gap:8px;">
              <input type="color" id="trpg-book-color-picker" value="#F4B2BC" style="width:42px; height:34px; border:1.5px solid #E394A1; border-radius:8px; background:#FFF; cursor:pointer; padding:2px;" />
              <span id="trpg-book-color-hex" style="font-size:12px; font-weight:700; color:#7E565E;">#F4B2BC</span>
            </div>
          </div>
        </div>

        <div>
          <span style="display:block; font-size:11.5px; color:#7E565E; margin-bottom:4px;">파스텔 책등 프리셋:</span>
          <div id="trpg-color-presets" class="color-swatch-row"></div>
        </div>

        <!-- 로그 추가 시 전용 BGM 선택 또는 새 노래 동시 등록 -->
        <div class="retro-subcard" style="padding:11px 12px;">
          <label style="display:block; font-size:12px; font-weight:700; color:#C95B6E; margin-bottom:6px;">5. 이 로그와 함께 재생할 전용 BGM 설정</label>

          <div style="display:flex; flex-wrap:wrap; gap:5px; margin-bottom:8px;">
            <button type="button" id="bgm-mode-existing-btn" class="retro-btn retro-btn-active" style="padding:3px 9px; min-height:26px; font-size:11px;" onclick="switchBookBgmMode('existing')">기존 트랙 선택</button>
            <button type="button" id="bgm-mode-youtube-btn" class="retro-btn" style="padding:3px 9px; min-height:26px; font-size:11px;" onclick="switchBookBgmMode('youtube')">+ 새 유튜브 링크</button>
            <button type="button" id="bgm-mode-mp3-btn" class="retro-btn" style="padding:3px 9px; min-height:26px; font-size:11px;" onclick="switchBookBgmMode('mp3')">+ 새 MP3 파일</button>
          </div>

          <div id="book-bgm-existing-panel">
            <select id="trpg-book-bgm-select" class="retro-select">
              <option value="">지정 없음 (현재 BGM 유지)</option>
            </select>
          </div>

          <div id="book-bgm-youtube-panel" style="display:none; flex-direction:column; gap:6px;">
            <input type="url" id="book-new-yt-url" class="retro-input" style="padding:6px 9px; font-size:12.5px;" placeholder="유튜브 URL (https://youtu.be/...)" />
            <input type="text" id="book-new-yt-title" class="retro-input" style="padding:6px 9px; font-size:12.5px;" placeholder="곡 제목 (비워두면 자동 추출)" />
          </div>

          <div id="book-bgm-mp3-panel" style="display:none; flex-direction:column; gap:6px;">
            <input type="file" id="book-new-mp3-file" accept="audio/*" class="retro-input" style="padding:6px 9px; font-size:12px;" />
            <input type="text" id="book-new-mp3-title" class="retro-input" style="padding:6px 9px; font-size:12.5px;" placeholder="곡 제목 (비워두면 파일명 사용)" />
          </div>
        </div>

        <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFFFFF;" onclick="closeTrpgBookModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">저장하기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 2: 캐릭터 프로필 사진 자르기 & 확대(Crop & Zoom) 모달
       ===================================================================== -->
  <div id="avatar-crop-modal" class="modal-backdrop">
    <div class="retro-box modal-card" style="max-width:380px; text-align:center;">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:12px;">
        <h3 id="crop-modal-title" style="margin:0; font-size:15.5px; color:#C95B6E;">프로필 사진 자르기 및 확대</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeAvatarCropModal()">×</button>
      </div>

      <p style="margin:0 0 10px 0; font-size:12px; color:#7E565E;">이미지를 드래그하여 위치를 맞추고 슬라이더로 확대/축소하세요.</p>

      <div id="crop-stage-box" class="crop-stage-box">
        <canvas id="crop-preview-canvas" width="260" height="260"></canvas>
        <div id="crop-guide-ring" class="crop-guide-ring"></div>
      </div>

      <div style="display:flex; align-items:center; gap:8px; margin-bottom:10px; padding:0 8px;">
        <span style="font-size:11.5px; font-weight:700; color:#7E565E;">확대</span>
        <input type="range" id="crop-zoom-range" class="retro-range" min="1" max="3" step="0.05" value="1" />
        <span id="crop-zoom-val" style="font-size:11.5px; font-weight:700; min-width:36px;">1.0x</span>
      </div>

      <div style="display:flex; justify-content:center; gap:8px; margin-bottom:14px;">
        <button type="button" id="crop-guide-circle-btn" class="retro-btn retro-btn-active" style="padding:4px 10px; min-height:28px; font-size:11.5px;">원형 가이드</button>
        <button type="button" id="crop-guide-square-btn" class="retro-btn" style="padding:4px 10px; min-height:28px; font-size:11.5px;">사각형 가이드</button>
      </div>

      <div style="display:flex; justify-content:flex-end; gap:8px;">
        <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeAvatarCropModal()">취소</button>
        <button type="button" id="crop-apply-btn" class="retro-btn retro-btn-active">자르기 적용</button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 3: e-Book 대사 형광펜 & 닉네임 표시 댓글/대댓글 스레드 팝오버
       ===================================================================== -->
  <div id="ebook-popover" class="ebook-action-popover">
    <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1px dashed #E394A1; padding-bottom:7px; margin-bottom:8px;">
      <span style="font-size:12.5px; font-weight:700; color:#C95B6E;">형광펜 및 대사 댓글 스레드</span>
      <button type="button" style="border:none; background:none; cursor:pointer; font-size:15px; font-weight:700; color:#7E565E;" onclick="closeEbookPopover()">×</button>
    </div>

    <div style="display:flex; align-items:center; gap:7px; margin-bottom:10px;">
      <span style="font-size:11.5px; color:#7E565E; font-weight:700;">형광펜:</span>
      <button type="button" class="hl-dot-btn" style="background:#FFF176;" title="연노랑" onclick="applyLineHighlight('yellow')"></button>
      <button type="button" class="hl-dot-btn" style="background:#F4B2BC;" title="연분홍" onclick="applyLineHighlight('pink')"></button>
      <button type="button" class="hl-dot-btn" style="background:#A7F3D0;" title="연민트" onclick="applyLineHighlight('mint')"></button>
      <button type="button" class="hl-dot-btn" style="background:#DDD6FE;" title="연보라" onclick="applyLineHighlight('purple')"></button>
      <button type="button" class="retro-btn" style="padding:2px 8px; font-size:11px; min-height:24px; background:#FFF;" onclick="applyLineHighlight('')">지우기</button>
    </div>

    <div id="popover-thread-list" class="thread-list"></div>

    <div id="popover-author-hint" style="font-size:11px; color:#7E565E; margin-bottom:5px;">
      작성자: 방문자
    </div>

    <form id="line-comment-form" style="display:flex; gap:6px;">
      <input type="text" id="line-comment-input" class="retro-input" style="padding:6px 10px; font-size:12.5px;" placeholder="이 대사에 새 댓글 남기기..." required />
      <button type="submit" class="retro-btn retro-btn-active" style="padding:6px 12px; font-size:12px; white-space:nowrap;">등록</button>
    </form>
  </div>

  <!-- =====================================================================
       MODAL 4: 새 스탠딩(개인/페어) 추가 모달
       ===================================================================== -->
  <div id="standing-modal" class="modal-backdrop">
    <div class="retro-box modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:14px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">새 스탠딩 백업 등록</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeStandingModal()">×</button>
      </div>

      <form id="standing-form" style="display:flex; flex-direction:column; gap:11px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">분류 선택 *</label>
          <select id="standing-type-select" class="retro-select">
            <option value="solo">개인 스탠딩 (Solo)</option>
            <option value="pair">페어 스탠딩 (Pair)</option>
          </select>
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">캐릭터 / 페어 이름 *</label>
          <input type="text" id="standing-name-input" class="retro-input" placeholder="예: 시온 / 시온 & 연화" required />
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">투명 PNG 스탠딩 이미지</label>
          <input type="file" id="standing-image-input" accept="image/png,image/*" class="retro-input" />
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">세줄 소개 (보기 모드에서 3줄까지 표시)</label>
          <textarea id="standing-bio-input" class="retro-textarea" rows="3" placeholder="첫째 줄 소개&#10;둘째 줄 소개&#10;셋째 줄 소개"></textarea>
        </div>

        <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeStandingModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">등록하기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 5: 스탠딩 전용 시나리오 책 추가 모달
       ===================================================================== -->
  <div id="standing-book-modal" class="modal-backdrop">
    <div class="retro-box modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:14px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">다녀온 시나리오 책 추가</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeStandingBookModal()">×</button>
      </div>

      <form id="standing-book-form" style="display:flex; flex-direction:column; gap:11px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">시나리오 제목 *</label>
          <input type="text" id="st-book-title" class="retro-input" placeholder="예: 굿바이, 나의 여름" required />
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div>
            <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">엔딩 / 태그</label>
            <input type="text" id="st-book-tag" class="retro-input" value="생환" placeholder="예: END A / 생환" />
          </div>
          <div>
            <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">책 색깔 선택</label>
            <input type="color" id="st-book-color" value="#F4B2BC" style="width:100%; height:34px; border:1.5px solid #E394A1; border-radius:8px; background:#FFF; cursor:pointer; padding:2px;" />
          </div>
        </div>

        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">한줄 메모 / 후기</label>
          <textarea id="st-book-memo" class="retro-textarea" rows="3" placeholder="엔딩 요약이나 세션 메모를 입력하세요."></textarea>
        </div>

        <div style="display:flex; justify-content:flex-end; gap:8px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeStandingBookModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">책장에 꽂기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 6: 갤러리 사진 업로드 & 라이트박스
       ===================================================================== -->
  <div id="gallery-add-modal" class="modal-backdrop">
    <div class="retro-box modal-card">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:14px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">갤러리 사진 등록</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeGalleryAddModal()">×</button>
      </div>

      <form id="gallery-add-form" style="display:flex; flex-direction:column; gap:11px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">이미지 선택 (다중 선택 가능) *</label>
          <input type="file" id="gallery-file-input" accept="image/*" multiple class="retro-input" required />
        </div>
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">짧은 캡션 (1~2줄)</label>
          <textarea id="gallery-caption-input" class="retro-textarea" rows="2" maxlength="120" placeholder="사진에 대한 1~2줄 설명을 적어주세요."></textarea>
        </div>
        <div style="display:flex; justify-content:flex-end; gap:8px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeGalleryAddModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">업로드</button>
        </div>
      </form>
    </div>
  </div>

  <div id="gallery-lightbox-modal" class="modal-backdrop" onclick="if(event.target===this) closeGalleryLightbox()">
    <div class="retro-box lightbox-card">
      <div style="width:100%; display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
        <span class="badge-pill">GALLERY VIEW</span>
        <button type="button" class="retro-btn" style="padding:3px 10px; min-height:28px;" onclick="closeGalleryLightbox()">× 닫기</button>
      </div>

      <img id="lightbox-img" src="" alt="Gallery Large View" />

      <div style="width:100%; max-width:580px; margin-top:12px;">
        <p id="lightbox-caption-readonly" style="margin:6px 0 0 0; font-size:13.5px; line-height:1.55; color:#4A252C;"></p>
        <div class="editor-only" style="margin-top:8px;">
          <textarea id="lightbox-caption-edit" class="retro-textarea" rows="2" style="text-align:center; font-size:13.5px;" placeholder="1~2줄 글 입력..."></textarea>
          <div style="display:flex; justify-content:center; gap:8px; margin-top:8px;">
            <button type="button" class="retro-btn retro-btn-active" onclick="saveLightboxCaption()">글 저장</button>
            <button type="button" class="retro-btn" style="background:#FFF; color:#C95B6E;" onclick="deleteCurrentGalleryItem()">삭제</button>
          </div>
        </div>

        <div class="retro-subcard" style="padding:12px 14px; margin-top:14px; text-align:left;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
            <span class="badge-pill">GALLERY COMMENTS (<span id="gallery-cmt-count">0</span>)</span>
            <span id="gallery-cmt-author-hint" style="font-size:11px; color:#7E565E;">작성자: 방문자</span>
          </div>

          <div id="gallery-thread-list" class="thread-list"></div>

          <form id="gallery-comment-form" style="display:flex; gap:6px; margin-top:6px;">
            <input type="text" id="gallery-comment-input" class="retro-input" style="padding:6px 10px; font-size:12.5px;" placeholder="이 사진에 댓글 남기기..." required />
            <button type="submit" class="retro-btn retro-btn-active" style="padding:6px 12px; font-size:12px; white-space:nowrap;">등록</button>
          </form>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL 7: 홈페이지 프로필 제목/소개글 수정 모달 (에디터 전용)
       ===================================================================== -->
  <div id="home-profile-modal" class="modal-backdrop">
    <div class="retro-box modal-card" style="max-width:410px;">
      <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1.5px dashed #E394A1; padding-bottom:10px; margin-bottom:14px;">
        <h3 style="margin:0; font-size:16px; color:#C95B6E;">메인 프로필 정보 수정</h3>
        <button type="button" class="retro-btn" style="padding:3px 9px; min-height:28px;" onclick="closeHomeProfileModal()">×</button>
      </div>

      <form id="home-profile-form" style="display:flex; flex-direction:column; gap:11px;">
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">홈페이지 제목 *</label>
          <input type="text" id="home-title-edit-input" class="retro-input" maxlength="40" required />
        </div>
        <div>
          <label style="display:block; font-size:12px; font-weight:700; margin-bottom:4px;">한줄 소개글</label>
          <input type="text" id="home-subtitle-edit-input" class="retro-input" maxlength="80" placeholder="예: TRPG LOG / CHARACTER STANDING / GALLERY" />
        </div>
        <div style="display:flex; justify-content:flex-end; gap:8px; margin-top:4px;">
          <button type="button" class="retro-btn" style="background:#FFF;" onclick="closeHomeProfileModal()">취소</button>
          <button type="submit" class="retro-btn retro-btn-active">적용</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       상단 유틸리티 & 서버 저장 상태 / 편집 모드 토글 바
       ===================================================================== -->
  <header class="utility-header">
    <div style="display:flex; align-items:center; flex-wrap:wrap; gap:7px;">
      <div id="mode-indicator-badge" class="mode-indicator">보기 전용 모드</div>
      <div class="server-sync-pill" title="모든 데이터는 IndexedDB 및 연동 서버에 자동 저장됩니다">
        <span id="server-sync-dot" class="sync-dot"></span>
        <span id="server-sync-text">서버 저장됨</span>
      </div>
    </div>

    <div class="utility-right-group">
      <input type="file" id="global-png-sticker-input" accept="image/png" style="display:none;" />

      <button type="button" id="add-global-sticker-btn" class="retro-btn retro-btn-active editor-only">+ PNG 스티커</button>
      <button type="button" id="open-server-config-btn" class="retro-btn editor-only">서버 연동 설정</button>
      <button type="button" id="toggle-bgm-window-btn" class="retro-btn retro-btn-active">♪ BGM</button>

      <button type="button" id="toggle-editor-mode-btn" class="retro-btn" style="display:none;">편집 모드 OFF</button>
      <button type="button" id="auth-header-btn" class="retro-btn">로그인</button>
    </div>
  </header>

  <!-- =====================================================================
       VIEW 0: 초기 메인 화면
       ===================================================================== -->
  <section id="home-gate-view" class="gate-stage">
    <input type="file" id="gate-profile-photo-input" accept="image/png" style="display:none;" />

    <div id="gate-avatar-box" class="gate-avatar-wrap" title="에디터 모드에서 클릭하여 PNG 프로필 이미지 변경">
      <img id="gate-avatar-img" src="" alt="Profile PNG" />
      <div class="gate-avatar-hover">PNG 변경</div>
    </div>

    <div class="gate-title-area">
      <h1 id="gate-title-text" class="gate-title-display">PASTEL ARCHIVE</h1>
      <button type="button" id="gate-profile-edit-btn" class="retro-btn editor-only" style="padding:3px 9px; min-height:28px; font-size:11px;" onclick="openHomeProfileModal()">수정</button>
    </div>

    <p id="gate-subtitle-text" class="gate-subtitle-display">TRPG LOG / CHARACTER STANDING / GALLERY</p>

    <div class="gate-nav-buttons">
      <button type="button" class="gate-rect-btn" onclick="openSubCategory('trpg')">TRPG 로그</button>
      <button type="button" class="gate-rect-btn" onclick="openSubCategory('standing')">스탠딩</button>
      <button type="button" class="gate-rect-btn" onclick="openSubCategory('gallery')">갤러리</button>
    </div>

    <!-- 컴팩트 기념일 & D-Day 캘린더 -->
    <div class="mini-calendar-card">
      <div class="cal-header">
        <button type="button" class="cal-nav-btn" onclick="changeCalendarMonth(-1)" title="이전 달">
          <span class="css-tri-left"></span>
        </button>
        <strong id="cal-month-label" style="font-size:12.5px; color:#C95B6E;">2026.12</strong>
        <button type="button" class="cal-nav-btn" onclick="changeCalendarMonth(1)" title="다음 달">
          <span class="css-tri-right"></span>
        </button>
      </div>

      <div class="cal-grid" style="margin-bottom:3px;">
        <div class="cal-weekday" style="color:#C95B6E;">SUN</div>
        <div class="cal-weekday">MON</div>
        <div class="cal-weekday">TUE</div>
        <div class="cal-weekday">WED</div>
        <div class="cal-weekday">THU</div>
        <div class="cal-weekday">FRI</div>
        <div class="cal-weekday" style="color:#6A7EC8;">SAT</div>
      </div>

      <div id="cal-days-grid" class="cal-grid"></div>

      <div class="cal-event-footer">
        <div style="display:flex; justify-content:space-between; align-items:center; gap:6px;">
          <span id="cal-selected-date-label" style="font-weight:700; color:#C95B6E;">2026-12-03</span>
          <button type="button" id="cal-edit-toggle-btn" class="retro-btn editor-only" style="padding:2px 8px; min-height:22px; font-size:10.5px;" onclick="toggleCalendarEditForm()">+ 일정 편집</button>
        </div>

        <div id="cal-event-display" style="color:#4A252C; line-height:1.45;">등록된 기념일이 없습니다.</div>

        <div id="cal-upcoming-list" class="cal-upcoming-box"></div>

        <form id="cal-editor-form" class="editor-only" style="display:none; flex-direction:column; gap:6px; margin-top:4px; padding-top:8px; border-top:1.5px dotted #E394A1;">
          <input type="text" id="cal-event-title-input" class="retro-input" style="padding:5px 8px; font-size:11.5px;" placeholder="기념일 제목 (예: 시온 생일)" required />
          <input type="text" id="cal-event-memo-input" class="retro-input" style="padding:5px 8px; font-size:11.5px;" placeholder="간단한 메모 (선택)" />

          <div style="display:flex; align-items:center; justify-content:space-between; gap:6px;">
            <span style="font-size:11px; font-weight:700; color:#7E565E;">원형 색상:</span>
            <div style="display:flex; align-items:center; gap:5px;">
              <div id="cal-color-presets" style="display:flex; gap:4px;"></div>
              <input type="color" id="cal-event-color-input" value="#F4B2BC" style="width:26px; height:24px; border:1px solid #E394A1; border-radius:6px; padding:1px; background:#FFF; cursor:pointer;" />
            </div>
          </div>

          <div style="display:flex; align-items:center; gap:12px; font-size:11px; font-weight:700; color:#4A252C;">
            <label style="display:inline-flex; align-items:center; gap:4px; cursor:pointer;">
              <input type="checkbox" id="cal-event-repeat-input" style="accent-color:#C95B6E;" />
              <span>매년 반복</span>
            </label>
            <label style="display:inline-flex; align-items:center; gap:4px; cursor:pointer;">
              <input type="checkbox" id="cal-event-dday-input" checked style="accent-color:#C95B6E;" />
              <span>D-Day 표시</span>
            </label>
          </div>

          <div style="display:flex; justify-content:flex-end; gap:5px; margin-top:2px;">
            <button type="button" class="retro-btn" style="padding:2px 8px; min-height:24px; font-size:10.5px; color:#C95B6E;" onclick="deleteCurrentCalendarEvent()">삭제</button>
            <button type="submit" class="retro-btn retro-btn-active" style="padding:2px 10px; min-height:24px; font-size:10.5px;">저장</button>
          </div>
        </form>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       SUB-PAGES CONTAINER (카테고리 진입 후 표시)
       ===================================================================== -->
  <div id="subpages-container" class="subpage-shell" style="display:none;">

    <nav class="retro-box subpage-nav">
      <button type="button" class="retro-btn" onclick="returnToHomeGate()">
        <span class="css-tri-left"></span>
        <span>메인</span>
      </button>

      <div style="display:flex; flex-wrap:wrap; gap:8px;">
        <button type="button" class="retro-btn sub-cat-tab" data-cat="trpg" onclick="openSubCategory('trpg')">TRPG 로그</button>
        <button type="button" class="retro-btn sub-cat-tab" data-cat="standing" onclick="openSubCategory('standing')">스탠딩</button>
        <button type="button" class="retro-btn sub-cat-tab" data-cat="gallery" onclick="openSubCategory('gallery')">갤러리</button>
      </div>
    </nav>

    <!-- ===================================================================
         CATEGORY 1: TRPG 로그 (책장 뷰 / 개별 로그 리더 뷰)
         =================================================================== -->
    <section id="cat-view-trpg" style="display:none; flex-direction:column; gap:16px;">

      <!-- 1-A. 책장 화면 -->
      <div id="trpg-bookshelf-panel" class="retro-box" style="padding:18px;">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:12px;">
          <div>
            <span class="badge-pill">TRPG BOOKSHELF</span>
            <h2 style="margin:4px 0 0 0; font-size:17px;">세션 로그 책장 (<span id="trpg-book-count">0</span>권)</h2>
          </div>
          <div class="editor-only" style="display:flex; align-items:center; gap:8px;">
            <span style="font-size:11.5px; color:#7E565E;">.html 파일을 화면에 끌어다 놓아도 추가됩니다</span>
            <button type="button" class="retro-btn retro-btn-active" onclick="openTrpgBookModal()">+ 새 로그 책 추가</button>
          </div>
        </div>

        <div class="bookshelf-cabinet">
          <div id="trpg-bookshelf-row" class="books-row"></div>
          <div class="shelf-plank"></div>
        </div>
      </div>

      <!-- 1-B. 선택한 로그 리더 화면 -->
      <div id="trpg-reader-panel" class="retro-box" style="display:none; padding:16px;">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; border-bottom:2px dotted #E394A1; padding-bottom:12px; margin-bottom:12px;">
          <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
            <button type="button" class="retro-btn" onclick="backToTrpgBookshelf()">
              <span class="css-tri-left"></span>
              <span>책장</span>
            </button>
            <div>
              <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap; margin-bottom:4px;">
                <span id="viewer-book-tag" class="badge-pill">CoC 7판</span>
                <span id="viewer-book-bgm-pill" class="badge-pill" style="background:#FFF; display:none;">♪ 지정 BGM</span>
              </div>
              <h3 id="viewer-book-title" style="margin:0; font-size:18px;">로트카・볼테라의 사랑의 방정식</h3>
            </div>
          </div>

          <div style="display:flex; flex-wrap:wrap; gap:6px;">
            <button type="button" class="retro-btn editor-only" onclick="openEditCurrentTrpgBookModal()">책 정보/지정 BGM 수정</button>
            <button type="button" id="toggle-dark-log-btn" class="retro-btn">다크모드</button>
            <button type="button" id="delete-trpg-book-btn" class="retro-btn editor-only" style="color:#C95B6E;">책 삭제</button>
          </div>
        </div>

        <div class="retro-subcard editor-only" style="padding:10px 12px; margin-bottom:12px;">
          <div style="font-size:12px; font-weight:700; color:#C95B6E; margin-bottom:8px;">등장인물 프로필 설정 (사진 업로드 시 자르기/확대 가능)</div>
          <div id="character-avatar-list" style="display:flex; flex-wrap:wrap; gap:8px;"></div>
        </div>

        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px;">
          <div id="log-tab-filters" style="display:flex; flex-wrap:wrap; gap:6px;"></div>
        </div>

        <div class="log-stage-wrapper">
          <div id="log-canvas-container" class="log-canvas-container trpg-log-isolated">
            <div id="log-entries-container"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         CATEGORY 2: 스탠딩 (데스크탑 2단: 좌측 스탠딩 / 우측 프로필+세줄소개+책장+댓글)
         =================================================================== -->
    <section id="cat-view-standing" style="display:none; flex-direction:column; gap:16px;">
      <div class="retro-box" style="padding:18px;">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; border-bottom:1.5px dashed #E394A1; padding-bottom:12px; margin-bottom:14px;">
          <div style="display:flex; gap:8px;">
            <button type="button" id="subtab-solo-btn" class="retro-btn retro-btn-active" onclick="switchStandingSubType('solo')">개인 스탠딩</button>
            <button type="button" id="subtab-pair-btn" class="retro-btn" onclick="switchStandingSubType('pair')">페어 스탠딩</button>
          </div>

          <button type="button" class="retro-btn retro-btn-active editor-only" onclick="openStandingModal()">+ 새 스탠딩 추가</button>
        </div>

        <div id="standing-empty-msg" style="display:none; text-align:center; padding:48px 16px; color:#7E565E;">
          등록된 스탠딩이 없습니다.
        </div>

        <div id="standing-active-content" class="standing-desktop-split">
          <div class="standing-left-col">
            <div class="char-select-stage">
              <button type="button" class="pink-cycle-btn" onclick="cycleStanding(-1)" title="이전 스탠딩으로 넘기기">
                <span class="css-tri-left lg"></span>
              </button>

              <div class="standing-carousel-track">
                <div id="standing-prev-slot" class="standing-side-slot" onclick="cycleStanding(-1)" title="이전 스탠딩 보기">
                  <img id="standing-prev-img" src="" alt="Previous Standing" />
                </div>

                <div id="standing-center-slot" class="standing-center-slot" title="스탠딩 캐릭터">
                  <input type="file" id="standing-replace-img-input" accept="image/png,image/*" style="display:none;" />
                  <img id="standing-center-img" src="" alt="Selected Standing" />
                </div>

                <div id="standing-next-slot" class="standing-side-slot" onclick="cycleStanding(1)" title="다음 스탠딩 보기">
                  <img id="standing-next-img" src="" alt="Next Standing" />
                </div>
              </div>

              <button type="button" class="pink-cycle-btn" onclick="cycleStanding(1)" title="다음 스탠딩으로 넘기기">
                <span class="css-tri-right lg"></span>
              </button>
            </div>

            <div id="standing-dots-bar" class="standing-dots-bar"></div>
          </div>

          <div class="standing-right-col">
            <div class="standing-viewer-single-box viewer-only">
              <h3 id="standing-viewer-name-text" class="standing-viewer-name">시온 (Sion)</h3>
              <p id="standing-viewer-bio-text" class="standing-viewer-three-lines"></p>
            </div>

            <div class="retro-subcard editor-only" style="padding:14px;">
              <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px;">
                <span id="standing-type-badge" class="badge-pill">SOLO CHARACTER</span>
                <div style="display:flex; gap:6px;">
                  <button type="button" class="retro-btn" style="padding:4px 10px; min-height:28px; font-size:11.5px;" onclick="document.getElementById('standing-replace-img-input').click()">이미지 교체</button>
                  <button type="button" class="retro-btn" style="padding:4px 10px; min-height:28px; font-size:11.5px; color:#C95B6E;" onclick="deleteCurrentStanding()">스탠딩 삭제</button>
                </div>
              </div>

              <div style="margin-bottom:10px;">
                <label style="display:block; font-size:11.5px; font-weight:700; color:#7E565E; margin-bottom:4px;">캐릭터 / 페어 이름</label>
                <input type="text" id="standing-detail-name" class="retro-input" style="font-weight:700;" />
              </div>

              <div>
                <label style="display:block; font-size:11.5px; font-weight:700; color:#7E565E; margin-bottom:4px;">세줄 소개 (보기 모드에서 3줄까지 표시)</label>
                <textarea id="standing-detail-bio" class="retro-textarea" rows="3"></textarea>
              </div>
            </div>

            <div class="retro-subcard" style="padding:12px 14px;">
              <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:8px; margin-bottom:8px;">
                <div>
                  <span class="badge-pill">SCENARIO ARCHIVE</span>
                  <h3 style="margin:4px 0 0 0; font-size:15px;">다녀온 시나리오 책장 (<span id="standing-book-count">0</span>권)</h3>
                </div>
                <button type="button" class="retro-btn retro-btn-active editor-only" style="padding:4px 10px; min-height:28px; font-size:11.5px;" onclick="openStandingBookModal()">+ 시나리오 추가</button>
              </div>

              <div class="bookshelf-cabinet">
                <div id="standing-bookshelf-row" class="books-row" style="min-height:136px;"></div>
                <div class="shelf-plank"></div>
              </div>

              <div id="standing-book-memo-card" style="background:#FFF; border:1.5px solid #E394A1; border-radius:10px; padding:10px 12px; margin-top:10px; display:none;">
                <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:6px;">
                  <div>
                    <span id="st-selected-book-tag" class="badge-pill">생환</span>
                    <strong id="st-selected-book-title" style="font-size:14px; margin-left:6px;">시나리오 제목</strong>
                  </div>
                  <button type="button" class="retro-btn editor-only" style="padding:2px 8px; min-height:24px; font-size:11px; color:#C95B6E;" onclick="deleteSelectedStandingBook()">삭제</button>
                </div>
                <p id="st-selected-book-memo" style="margin:0; font-size:12.5px; line-height:1.55; color:#4A252C; white-space:pre-wrap;"></p>
              </div>
            </div>

            <div class="retro-subcard" style="padding:12px 14px;">
              <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                <span class="badge-pill">CHARACTER COMMENTS (<span id="standing-cmt-count">0</span>)</span>
                <span id="standing-cmt-author-hint" style="font-size:11px; color:#7E565E;">작성자: 방문자</span>
              </div>

              <div id="standing-thread-list" class="thread-list"></div>

              <form id="standing-comment-form" style="display:flex; gap:6px; margin-top:6px;">
                <input type="text" id="standing-comment-input" class="retro-input" style="padding:6px 10px; font-size:12.5px;" placeholder="이 캐릭터에게 댓글 남기기..." required />
                <button type="submit" class="retro-btn retro-btn-active" style="padding:6px 12px; font-size:12px; white-space:nowrap;">등록</button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================
         CATEGORY 3: 갤러리
         =================================================================== -->
    <section id="cat-view-gallery" style="display:none; flex-direction:column; gap:16px;">
      <div class="retro-box" style="padding:16px;">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:10px; border-bottom:1.5px dashed #E394A1; padding-bottom:12px; margin-bottom:14px;">
          <div>
            <span class="badge-pill">GALLERY ARCHIVE</span>
            <h2 style="margin:4px 0 0 0; font-size:16.5px;">갤러리 (<span id="gallery-count">0</span>장)</h2>
          </div>
          <div class="editor-only" style="display:flex; align-items:center; gap:8px;">
            <span style="font-size:11.5px; color:#7E565E;">이미지 파일을 끌어다 놓아도 업로드됩니다</span>
            <button type="button" class="retro-btn retro-btn-active" onclick="openGalleryAddModal()">+ 사진 올리기</button>
          </div>
        </div>

        <div id="gallery-grid" class="gallery-grid"></div>
      </div>
    </section>
  </div>

  <!-- =====================================================================
       VANILLA JAVASCRIPT APPLICATION LOGIC
       ===================================================================== -->
  <script>
    // =====================================================================
    // 1. 공통 유틸리티 (이모티콘 미사용 + HTML 엔티티 디코더 + RGBA 변환)
    // =====================================================================
    function showToast(msg) {
      const wrap = document.getElementById('toast-wrap');
      const item = document.createElement('div');
      item.className = 'toast-item';
      item.textContent = msg;
      wrap.appendChild(item);
      setTimeout(() => {
        item.style.opacity = '0';
        item.style.transform = 'translateY(8px)';
        item.style.transition = 'all 0.25s ease';
        setTimeout(() => item.remove(), 260);
      }, 2600);
    }

    const _entityDecoderTextarea = document.createElement('textarea');
    function decodeHtmlEntities(str) {
      if (!str) return '';
      let current = String(str);
      for (let i = 0; i < 2; i++) {
        _entityDecoderTextarea.innerHTML = current;
        const next = _entityDecoderTextarea.value;
        if (next === current) break;
        current = next;
      }
      return current;
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function hexToRgba(hex, alpha = 0.45) {
      if (!hex || !hex.startsWith('#') || hex.length < 7) {
        return `rgba(244, 178, 188, ${alpha})`;
      }
      const r = parseInt(hex.slice(1, 3), 16);
      const g = parseInt(hex.slice(3, 5), 16);
      const b = parseInt(hex.slice(5, 7), 16);
      return `rgba(${r}, ${g}, ${b}, ${alpha})`;
    }

    function formatTime(sec) {
      if (!isFinite(sec) || sec < 0) return '00:00';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    function getContrastColor(hex) {
      if (!hex || !hex.startsWith('#') || hex.length < 7) return '#4A252C';
      const r = parseInt(hex.slice(1, 3), 16);
      const g = parseInt(hex.slice(3, 5), 16);
      const b = parseInt(hex.slice(5, 7), 16);
      const yiq = (r * 299 + g * 587 + b * 114) / 1000;
      return yiq >= 135 ? '#4A252C' : '#FFFFFF';
    }

    function processImageFile(file, maxWidth = 640, quality = 0.88) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = (e) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement('canvas');
            let w = img.width;
            let h = img.height;
            if (w > maxWidth) {
              h = Math.round((h * maxWidth) / w);
              w = maxWidth;
            }
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, w, h);
            ctx.drawImage(img, 0, 0, w, h);
            const isPng = file.type === 'image/png' || file.name.toLowerCase().endsWith('.png');
            resolve(isPng ? canvas.toDataURL('image/png') : canvas.toDataURL('image/jpeg', quality));
          };
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    function fileToDataUrl(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = (e) => resolve(e.target.result);
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    // =====================================================================
    // 2. 서버 직접 저장 엔진 (IndexedDB 대용량 DB + 원격 REST API 동기화)
    // =====================================================================
    const IDB_NAME = 'trpg_archive_server_db';
    const IDB_VERSION = 1;
    const IDB_STORE = 'archive_state_store';
    const SERVER_CONFIG_KEY = 'pastel_archive_remote_server_cfg_v1';

    let idbInstance = null;
    let serverSaveTimer = null;

    function openArchiveDatabase() {
      return new Promise((resolve, reject) => {
        if (idbInstance) {
          resolve(idbInstance);
          return;
        }
        const req = indexedDB.open(IDB_NAME, IDB_VERSION);
        req.onupgradeneeded = (ev) => {
          const db = ev.target.result;
          if (!db.objectStoreNames.contains(IDB_STORE)) {
            db.createObjectStore(IDB_STORE, { keyPath: 'key' });
          }
        };
        req.onsuccess = (ev) => {
          idbInstance = ev.target.result;
          resolve(idbInstance);
        };
        req.onerror = (ev) => reject(ev.target.error);
      });
    }

    async function dbPut(key, value) {
      const db = await openArchiveDatabase();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_STORE, 'readwrite');
        tx.objectStore(IDB_STORE).put({ key, value, updatedAt: Date.now() });
        tx.oncomplete = () => resolve();
        tx.onerror = (e) => reject(e.target.error);
      });
    }

    async function dbGet(key) {
      const db = await openArchiveDatabase();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_STORE, 'readonly');
        const req = tx.objectStore(IDB_STORE).get(key);
        req.onsuccess = () => resolve(req.result ? req.result.value : null);
        req.onerror = (e) => reject(e.target.error);
      });
    }

    function setSyncStatusUi(state, text) {
      const dot = document.getElementById('server-sync-dot');
      const label = document.getElementById('server-sync-text');
      if (!dot || !label) return;
      dot.classList.remove('syncing', 'error');
      if (state === 'syncing') dot.classList.add('syncing');
      if (state === 'error') dot.classList.add('error');
      label.textContent = text;
    }

    function getRemoteServerConfig() {
      try {
        return JSON.parse(localStorage.getItem(SERVER_CONFIG_KEY) || '{}');
      } catch (e) {
        return {};
      }
    }

    function scheduleServerSave(immediate = false) {
      setSyncStatusUi('syncing', '서버 저장 중...');
      if (serverSaveTimer) clearTimeout(serverSaveTimer);
      serverSaveTimer = setTimeout(async () => {
        try {
          const snapshot = {
            homeGate: {
              avatar: document.getElementById('gate-avatar-img').src,
              title: document.getElementById('gate-title-text').textContent.trim() || 'PASTEL ARCHIVE',
              subtitle: document.getElementById('gate-subtitle-text').textContent.trim()
            },
            calendarEvents,
            bgmTracks: tracks.map(t => ({
              id: t.id,
              title: t.title,
              sourceType: t.sourceType,
              youtubeId: t.youtubeId || '',
              audioUrl: t.sourceType === 'audio' && t.audioUrl && t.audioUrl.startsWith('data:') ? t.audioUrl : '',
              coverUrl: t.coverUrl || DEFAULT_COVER_SVG
            })),
            trpgBooks,
            standings,
            galleryItems,
            globalStickers
          };

          await dbPut('main_archive_state', snapshot);

          const cfg = getRemoteServerConfig();
          if (cfg.endpoint) {
            const headers = { 'Content-Type': 'application/json' };
            if (cfg.token) headers['Authorization'] = `Bearer ${cfg.token}`;
            const res = await fetch(cfg.endpoint, {
              method: 'PUT',
              headers,
              body: JSON.stringify(snapshot)
            });
            if (!res.ok) throw new Error(`HTTP ${res.status}`);
            setSyncStatusUi('ok', '원격 서버 동기화됨');
          } else {
            setSyncStatusUi('ok', '서버 저장됨');
          }
        } catch (err) {
          console.error(err);
          setSyncStatusUi('error', '서버 동기화 오류');
        }
      }, immediate ? 20 : 250);
    }

    document.getElementById('open-server-config-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      const cfg = getRemoteServerConfig();
      document.getElementById('server-endpoint-input').value = cfg.endpoint || '';
      document.getElementById('server-token-input').value = cfg.token || '';
      document.getElementById('server-config-modal').classList.add('open');
    });

    function closeServerConfigModal() {
      document.getElementById('server-config-modal').classList.remove('open');
    }

    document.getElementById('server-config-form').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const endpoint = document.getElementById('server-endpoint-input').value.trim();
      const token = document.getElementById('server-token-input').value.trim();
      localStorage.setItem(SERVER_CONFIG_KEY, JSON.stringify({ endpoint, token }));
      closeServerConfigModal();
      scheduleServerSave(true);
      showToast('서버 연동 설정이 저장되었습니다.');
    });

    async function pullFromRemoteServer() {
      const endpoint = document.getElementById('server-endpoint-input').value.trim();
      const token = document.getElementById('server-token-input').value.trim();
      if (!endpoint) {
        showToast('원격 서버 API URL을 먼저 입력해 주세요.');
        return;
      }
      try {
        setSyncStatusUi('syncing', '서버 데이터 수신 중...');
        const headers = {};
        if (token) headers['Authorization'] = `Bearer ${token}`;
        const res = await fetch(endpoint, { method: 'GET', headers });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const snapshot = await res.json();
        await applyArchiveSnapshot(snapshot);
        await dbPut('main_archive_state', snapshot);
        setSyncStatusUi('ok', '원격 서버에서 복원됨');
        closeServerConfigModal();
        showToast('원격 서버 데이터를 성공적으로 불러왔습니다.');
      } catch (err) {
        setSyncStatusUi('error', '수신 실패');
        showToast('원격 서버에서 데이터를 가져오지 못했습니다.');
      }
    }

    // =====================================================================
    // 공용 댓글/대댓글 스레드 정규화 및 렌더링 헬퍼
    // =====================================================================
    function normalizeComments(comments) {
      if (!Array.isArray(comments)) return [];
      return comments.map((c, idx) => {
        if (typeof c === 'string') {
          return { id: `cmt-legacy-${idx}-${Date.now()}`, author: '방문자', isMember: false, text: c, replies: [] };
        }
        const normReplies = Array.isArray(c.replies)
          ? c.replies.map(r => (typeof r === 'string'
              ? { author: '방문자', isMember: false, text: r }
              : { author: r.author || '방문자', isMember: Boolean(r.isMember), text: r.text || '' }))
          : [];
        return {
          id: c.id || `cmt-${idx}-${Date.now()}`,
          author: c.author || '방문자',
          isMember: Boolean(c.isMember),
          text: c.text || '',
          replies: normReplies
        };
      });
    }

    function countTotalComments(comments) {
      if (!Array.isArray(comments)) return 0;
      return comments.reduce((acc, c) => acc + 1 + (Array.isArray(c.replies) ? c.replies.length : 0), 0);
    }

    function renderCommentThreadUI(containerEl, commentsArray, stateHolder, onMutate) {
      containerEl.innerHTML = '';
      if (!commentsArray.length) {
        containerEl.innerHTML = `<div style="font-size:11.5px; color:#7E565E; text-align:center; padding:8px 0;">아직 등록된 댓글이 없습니다.</div>`;
        return;
      }

      commentsArray.forEach((cmt, cIdx) => {
        const box = document.createElement('div');
        box.className = 'thread-comment-box';

        const repliesHtml = (cmt.replies || []).map((rep, rIdx) => `
          <div class="thread-reply-item">
            <div style="flex:1;">
              <span class="cmt-author-badge ${rep.isMember ? 'is-member' : ''}">${escapeHtml(rep.author)}</span>
              <div>└ ${escapeHtml(rep.text)}</div>
            </div>
            ${isEditorMode ? `<button type="button" data-cidx="${cIdx}" data-ridx="${rIdx}" class="del-reply-btn" style="border:none; background:none; color:#C95B6E; cursor:pointer; font-size:11px; font-weight:700;">×</button>` : ''}
          </div>
        `).join('');

        const isReplyingHere = stateHolder.replyTargetId === cmt.id;

        box.innerHTML = `
          <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:6px;">
            <div style="flex:1;">
              <span class="cmt-author-badge ${cmt.isMember ? 'is-member' : ''}">${escapeHtml(cmt.author)}</span>
              <div style="line-height:1.45; word-break:break-word;">${escapeHtml(cmt.text)}</div>
            </div>
            <div style="display:flex; gap:4px; flex-shrink:0;">
              <button type="button" data-cmtid="${cmt.id}" class="toggle-reply-form-btn" style="border:1px solid #E394A1; background:#FFF; border-radius:6px; padding:1px 6px; font-size:10.5px; color:#C95B6E; cursor:pointer; font-weight:700;">답글</button>
              ${isEditorMode ? `<button type="button" data-cidx="${cIdx}" class="del-root-cmt-btn" style="border:none; background:none; color:#C95B6E; cursor:pointer; font-size:12px; font-weight:700;">×</button>` : ''}
            </div>
          </div>
          ${repliesHtml ? `<div class="thread-replies-list">${repliesHtml}</div>` : ''}
          ${isReplyingHere ? `
            <form class="reply-submit-form" data-cidx="${cIdx}" style="display:flex; gap:5px; margin-top:6px;">
              <input type="text" class="retro-input reply-text-input" style="padding:4px 8px; font-size:11.5px;" placeholder="답글 입력..." required />
              <button type="submit" class="retro-btn retro-btn-active" style="padding:3px 9px; min-height:26px; font-size:11px;">등록</button>
            </form>
          ` : ''}
        `;
        containerEl.appendChild(box);
      });

      containerEl.querySelectorAll('.toggle-reply-form-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const cmtId = btn.dataset.cmtid;
          stateHolder.replyTargetId = stateHolder.replyTargetId === cmtId ? null : cmtId;
          renderCommentThreadUI(containerEl, commentsArray, stateHolder, onMutate);
        });
      });

      containerEl.querySelectorAll('.reply-submit-form').forEach(form => {
        form.addEventListener('submit', (e) => {
          e.preventDefault();
          const cIdx = parseInt(form.dataset.cidx, 10);
          const val = form.querySelector('.reply-text-input').value.trim();
          if (!val) return;
          commentsArray[cIdx].replies.push({
            author: currentUser ? currentUser.nickname : '방문자',
            isMember: Boolean(currentUser),
            text: val
          });
          stateHolder.replyTargetId = null;
          onMutate();
          showToast('답글이 등록되었습니다.');
        });
      });

      containerEl.querySelectorAll('.del-root-cmt-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          if (!isEditorMode) return;
          const cIdx = parseInt(btn.dataset.cidx, 10);
          commentsArray.splice(cIdx, 1);
          onMutate();
        });
      });

      containerEl.querySelectorAll('.del-reply-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          if (!isEditorMode) return;
          const cIdx = parseInt(btn.dataset.cidx, 10);
          const rIdx = parseInt(btn.dataset.ridx, 10);
          commentsArray[cIdx].replies.splice(rIdx, 1);
          onMutate();
        });
      });
    }

    // =====================================================================
    // 3. 회원가입 / 로그인 & 보기 전용 / 에디터 모드 권한 관리
    // =====================================================================
    const USERS_STORAGE_KEY = 'pastel_archive_users_v4';
    const SESSION_STORAGE_KEY = 'pastel_archive_session_v4';

    let registeredUsers = [];
    let currentUser = null;
    let isEditorMode = false;
    let authModalMode = 'login';

    function loadAuthState() {
      try {
        const savedUsers = JSON.parse(localStorage.getItem(USERS_STORAGE_KEY) || '[]');
        if (Array.isArray(savedUsers) && savedUsers.length > 0) {
          registeredUsers = savedUsers;
        } else {
          registeredUsers = [{ id: 'admin', pw: '1234', nickname: '서고 관리자' }];
          localStorage.setItem(USERS_STORAGE_KEY, JSON.stringify(registeredUsers));
        }
      } catch (e) {
        registeredUsers = [{ id: 'admin', pw: '1234', nickname: '서고 관리자' }];
      }

      try {
        const savedSession = JSON.parse(localStorage.getItem(SESSION_STORAGE_KEY) || 'null');
        if (savedSession && savedSession.id) {
          currentUser = savedSession;
        }
      } catch (e) {
        currentUser = null;
      }

      isEditorMode = false;
      syncAuthAndModeUi();
    }

    function syncAuthAndModeUi() {
      const authBtn = document.getElementById('auth-header-btn');
      const editorToggleBtn = document.getElementById('toggle-editor-mode-btn');
      const modeBadge = document.getElementById('mode-indicator-badge');

      if (currentUser) {
        authBtn.textContent = `${currentUser.nickname} (로그아웃)`;
        editorToggleBtn.style.display = 'inline-flex';
        if (isEditorMode) {
          document.body.classList.add('is-editor');
          editorToggleBtn.textContent = '편집 모드 ON';
          editorToggleBtn.classList.add('retro-btn-active');
          modeBadge.textContent = `에디터 모드 (${currentUser.nickname})`;
        } else {
          document.body.classList.remove('is-editor');
          editorToggleBtn.textContent = '편집 모드 OFF';
          editorToggleBtn.classList.remove('retro-btn-active');
          modeBadge.textContent = `보기 전용 (${currentUser.nickname})`;
        }
      } else {
        isEditorMode = false;
        document.body.classList.remove('is-editor');
        authBtn.textContent = '로그인';
        editorToggleBtn.style.display = 'none';
        modeBadge.textContent = '보기 전용 모드';
      }

      if (!isEditorMode) {
        selectedStickerId = null;
        updateStickerToolbar();
        const calForm = document.getElementById('cal-editor-form');
        if (calForm) calForm.style.display = 'none';
      }
      renderGlobalStickers();
      renderTrpgBookshelf();
      renderStandingSection('none');
      updateAllAuthorHints();
    }

    function updateAllAuthorHints() {
      const authorLabel = currentUser
        ? `작성자: ${currentUser.nickname} (회원)`
        : '작성자: 방문자';

      const popHint = document.getElementById('popover-author-hint');
      if (popHint) popHint.textContent = authorLabel;
      const stHint = document.getElementById('standing-cmt-author-hint');
      if (stHint) stHint.textContent = authorLabel;
      const galHint = document.getElementById('gallery-cmt-author-hint');
      if (galHint) galHint.textContent = authorLabel;
    }

    document.getElementById('auth-header-btn').addEventListener('click', () => {
      if (currentUser) {
        currentUser = null;
        isEditorMode = false;
        localStorage.removeItem(SESSION_STORAGE_KEY);
        syncAuthAndModeUi();
        showToast('로그아웃되었습니다. 보기 전용 모드로 전환됩니다.');
      } else {
        openAuthModal('login');
      }
    });

    document.getElementById('toggle-editor-mode-btn').addEventListener('click', () => {
      if (!currentUser) return;
      isEditorMode = !isEditorMode;
      syncAuthAndModeUi();
      showToast(isEditorMode ? '에디터 모드가 활성화되었습니다. 어디서나 PNG 스티커와 콘텐츠를 편집할 수 있습니다.' : '보기 전용 모드로 전환되었습니다.');
    });

    function openAuthModal(mode = 'login') {
      switchAuthTab(mode);
      document.getElementById('auth-form').reset();
      document.getElementById('auth-modal').classList.add('open');
    }

    function closeAuthModal() {
      document.getElementById('auth-modal').classList.remove('open');
    }

    function switchAuthTab(mode) {
      authModalMode = mode;
      const isSignup = mode === 'signup';
      document.getElementById('auth-modal-title').textContent = isSignup ? '새 회원 가입' : '회원 로그인';
      document.getElementById('auth-tab-login').classList.toggle('retro-btn-active', !isSignup);
      document.getElementById('auth-tab-signup').classList.toggle('retro-btn-active', isSignup);
      document.getElementById('auth-nickname-field').style.display = isSignup ? 'block' : 'none';
      document.getElementById('auth-nick-input').required = isSignup;
      document.getElementById('auth-submit-btn').textContent = isSignup ? '가입 및 로그인' : '로그인';
    }

    document.getElementById('auth-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const idVal = document.getElementById('auth-id-input').value.trim();
      const pwVal = document.getElementById('auth-pw-input').value.trim();
      const nickVal = document.getElementById('auth-nick-input').value.trim();

      if (authModalMode === 'signup') {
        if (registeredUsers.some(u => u.id === idVal)) {
          showToast('이미 사용 중인 아이디입니다.');
          return;
        }
        const newUser = { id: idVal, pw: pwVal, nickname: nickVal || idVal };
        registeredUsers.push(newUser);
        localStorage.setItem(USERS_STORAGE_KEY, JSON.stringify(registeredUsers));

        currentUser = { id: newUser.id, nickname: newUser.nickname };
        isEditorMode = true;
        localStorage.setItem(SESSION_STORAGE_KEY, JSON.stringify(currentUser));
        closeAuthModal();
        syncAuthAndModeUi();
        showToast(`환영합니다, ${currentUser.nickname}님! 에디터 모드가 켜졌습니다.`);
      } else {
        const matched = registeredUsers.find(u => u.id === idVal && u.pw === pwVal);
        if (!matched) {
          showToast('아이디 또는 비밀번호가 일치하지 않습니다.');
          return;
        }
        currentUser = { id: matched.id, nickname: matched.nickname };
        isEditorMode = true;
        localStorage.setItem(SESSION_STORAGE_KEY, JSON.stringify(currentUser));
        closeAuthModal();
        syncAuthAndModeUi();
        showToast(`${currentUser.nickname}님으로 로그인되었습니다.`);
      }
    });

    // =====================================================================
    // 4. 전역 PNG 스티커 시스템 (편집 모드 ON 시 모든 화면에서 자유 부착)
    // =====================================================================
    const SAMPLE_PNG_STICKER = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="160" height="160" viewBox="0 0 160 160">
        <path d="M80 22 C94 4, 130 14, 130 42 C130 70, 80 102, 80 102 C80 102, 30 70, 30 42 C30 14, 66 4, 80 22 Z" fill="#F4B2BC" stroke="#FFFFFF" stroke-width="4"/>
        <rect x="24" y="114" width="112" height="24" rx="12" fill="#FFFFFF" stroke="#F4B2BC" stroke-width="2"/>
        <text x="80" y="130" font-size="11" font-weight="bold" text-anchor="middle" fill="#C95B6E">PASTEL NOTE</text>
      </svg>
    `);

    let globalStickers = [
      { id: 'gstk-init-1', viewKey: 'main', src: SAMPLE_PNG_STICKER, x: 42, y: 84, width: 108, rotate: -7 }
    ];
    let selectedStickerId = null;
    let activeScreenContext = 'main'; // 'main' | 'trpg_shelf' | 'trpg_reader:{bookId}' | 'standing' | 'gallery'

    function getCurrentStickerContextKey() {
      return activeScreenContext;
    }

    async function addPngStickerFromFile(file, dropX = null, dropY = null) {
      if (!isEditorMode) return;
      const isPng = file.type === 'image/png' || file.name.toLowerCase().endsWith('.png');
      if (!isPng) {
        showToast('스티커는 투명 배경을 지원하는 PNG(.png) 파일만 등록할 수 있습니다.');
        return;
      }
      try {
        const dataUrl = await processImageFile(file, 440, 0.92);
        const startX = dropX !== null ? Math.max(10, dropX - 60) : Math.round(window.innerWidth * 0.42 + (Math.random() * 60 - 30));
        const startY = dropY !== null ? Math.max(60, dropY - 60) : Math.round(140 + Math.random() * 80);

        const newStk = {
          id: `gstk-${Date.now()}-${Math.random().toString(36).slice(2, 5)}`,
          viewKey: getCurrentStickerContextKey(),
          src: dataUrl,
          x: startX,
          y: startY,
          width: 126,
          rotate: 0
        };
        globalStickers.push(newStk);
        selectedStickerId = newStk.id;
        renderGlobalStickers();
        updateStickerToolbar();
        scheduleServerSave();
        showToast('현재 화면에 PNG 스티커가 부착되었습니다.');
      } catch (err) {
        showToast('스티커 이미지를 처리하지 못했습니다.');
      }
    }

    const globalPngStickerInput = document.getElementById('global-png-sticker-input');
    document.getElementById('add-global-sticker-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      globalPngStickerInput.click();
    });

    globalPngStickerInput.addEventListener('change', async (e) => {
      const file = e.target.files && e.target.files[0];
      if (file) {
        await addPngStickerFromFile(file);
        globalPngStickerInput.value = '';
      }
    });

    function getTouchDistance(t1, t2) {
      return Math.hypot(t2.clientX - t1.clientX, t2.clientY - t1.clientY);
    }

    function getTouchAngle(t1, t2) {
      return (Math.atan2(t2.clientY - t1.clientY, t2.clientX - t1.clientX) * 180) / Math.PI;
    }

    function renderGlobalStickers() {
      const stage = document.getElementById('global-sticker-stage');
      if (!stage) return;
      const ctxKey = getCurrentStickerContextKey();
      const visibleList = globalStickers.filter(s => s.viewKey === ctxKey);

      stage.innerHTML = '';
      visibleList.forEach(stk => {
        const el = document.createElement('div');
        el.className = `png-sticker ${isEditorMode && stk.id === selectedStickerId ? 'selected' : ''}`;
        el.style.left = `${stk.x}px`;
        el.style.top = `${stk.y}px`;
        el.style.width = `${stk.width}px`;
        el.style.transform = `rotate(${stk.rotate || 0}deg)`;

        el.innerHTML = `
          <img src="${stk.src}" alt="Sticker" />
          <div class="sticker-resize-handle" title="크기 조절">+</div>
        `;

        if (isEditorMode) {
          const startDragOrPinch = (ev) => {
            if (!isEditorMode) return;
            if (ev.target.classList.contains('sticker-resize-handle')) return;
            ev.stopPropagation();
            if (ev.type === 'touchstart') ev.preventDefault();

            selectedStickerId = stk.id;
            renderGlobalStickers();
            updateStickerToolbar();

            let isPinching = ev.touches && ev.touches.length === 2;
            let startDist = isPinching ? getTouchDistance(ev.touches[0], ev.touches[1]) : 0;
            let startAngle = isPinching ? getTouchAngle(ev.touches[0], ev.touches[1]) : 0;
            let origWidth = stk.width;
            let origRotate = stk.rotate || 0;

            const firstPt = ev.touches ? ev.touches[0] : ev;
            let startX = firstPt.clientX;
            let startY = firstPt.clientY;
            let origX = stk.x;
            let origY = stk.y;

            const onMove = (moveEv) => {
              if (moveEv.type === 'touchmove') moveEv.preventDefault();
              const activeEl = stage.querySelector('.png-sticker.selected');

              if (moveEv.touches && moveEv.touches.length === 2) {
                if (!isPinching) {
                  isPinching = true;
                  startDist = getTouchDistance(moveEv.touches[0], moveEv.touches[1]);
                  startAngle = getTouchAngle(moveEv.touches[0], moveEv.touches[1]);
                  origWidth = stk.width;
                  origRotate = stk.rotate || 0;
                }
                const curDist = getTouchDistance(moveEv.touches[0], moveEv.touches[1]);
                const curAngle = getTouchAngle(moveEv.touches[0], moveEv.touches[1]);
                const scale = curDist / Math.max(1, startDist);
                stk.width = Math.min(440, Math.max(46, Math.round(origWidth * scale)));
                stk.rotate = Math.round(origRotate + (curAngle - startAngle));
                if (activeEl) {
                  activeEl.style.width = `${stk.width}px`;
                  activeEl.style.transform = `rotate(${stk.rotate}deg)`;
                }
                updateStickerToolbar();
                return;
              }

              if (isPinching) return;
              const pt = moveEv.touches ? moveEv.touches[0] : moveEv;
              stk.x = Math.min(window.innerWidth - 30, Math.max(0, origX + (pt.clientX - startX)));
              stk.y = Math.min(window.innerHeight - 30, Math.max(0, origY + (pt.clientY - startY)));
              if (activeEl) {
                activeEl.style.left = `${stk.x}px`;
                activeEl.style.top = `${stk.y}px`;
              }
            };

            const onEnd = () => {
              window.removeEventListener('mousemove', onMove);
              window.removeEventListener('mouseup', onEnd);
              window.removeEventListener('touchmove', onMove);
              window.removeEventListener('touchend', onEnd);
              scheduleServerSave();
            };

            window.addEventListener('mousemove', onMove);
            window.addEventListener('mouseup', onEnd);
            window.addEventListener('touchmove', onMove, { passive: false });
            window.addEventListener('touchend', onEnd);
          };

          el.addEventListener('mousedown', startDragOrPinch);
          el.addEventListener('touchstart', startDragOrPinch, { passive: false });

          const handle = el.querySelector('.sticker-resize-handle');
          const startResize = (ev) => {
            if (!isEditorMode) return;
            ev.stopPropagation();
            if (ev.type === 'touchstart') ev.preventDefault();

            const pt = ev.touches ? ev.touches[0] : ev;
            const startX = pt.clientX;
            const origW = stk.width;

            const onResizeMove = (moveEv) => {
              if (moveEv.type === 'touchmove') moveEv.preventDefault();
              const cur = moveEv.touches ? moveEv.touches[0] : moveEv;
              const nextW = Math.min(440, Math.max(46, origW + (cur.clientX - startX)));
              stk.width = nextW;
              const activeEl = stage.querySelector('.png-sticker.selected');
              if (activeEl) activeEl.style.width = `${nextW}px`;
            };

            const onResizeEnd = () => {
              window.removeEventListener('mousemove', onResizeMove);
              window.removeEventListener('mouseup', onResizeEnd);
              window.removeEventListener('touchmove', onResizeMove);
              window.removeEventListener('touchend', onResizeEnd);
              scheduleServerSave();
            };

            window.addEventListener('mousemove', onResizeMove);
            window.addEventListener('mouseup', onResizeEnd);
            window.addEventListener('touchmove', onResizeMove, { passive: false });
            window.addEventListener('touchend', onResizeEnd);
          };

          handle.addEventListener('mousedown', startResize);
          handle.addEventListener('touchstart', startResize, { passive: false });
        }

        stage.appendChild(el);
      });
    }

    document.addEventListener('mousedown', (e) => {
      if (!e.target.closest('.png-sticker') && !e.target.closest('#floating-sticker-toolbar') && selectedStickerId) {
        selectedStickerId = null;
        renderGlobalStickers();
        updateStickerToolbar();
      }
    });

    function updateStickerToolbar() {
      const toolbar = document.getElementById('floating-sticker-toolbar');
      const stk = globalStickers.find(s => s.id === selectedStickerId && s.viewKey === getCurrentStickerContextKey());
      if (!stk || !isEditorMode) {
        toolbar.classList.remove('active');
        return;
      }
      toolbar.classList.add('active');
      document.getElementById('sticker-rotate-range').value = stk.rotate || 0;
      document.getElementById('sticker-rotate-val').textContent = `${stk.rotate || 0}°`;
    }

    document.getElementById('sticker-rotate-range').addEventListener('input', (e) => {
      if (!isEditorMode) return;
      const stk = globalStickers.find(s => s.id === selectedStickerId);
      if (stk) {
        stk.rotate = parseInt(e.target.value, 10);
        document.getElementById('sticker-rotate-val').textContent = `${stk.rotate}°`;
        renderGlobalStickers();
      }
    });
    document.getElementById('sticker-rotate-range').addEventListener('change', () => scheduleServerSave());

    document.getElementById('sticker-delete-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      globalStickers = globalStickers.filter(s => s.id !== selectedStickerId);
      selectedStickerId = null;
      renderGlobalStickers();
      updateStickerToolbar();
      scheduleServerSave();
      showToast('스티커를 삭제했습니다.');
    });

    document.getElementById('sticker-done-btn').addEventListener('click', () => {
      selectedStickerId = null;
      renderGlobalStickers();
      updateStickerToolbar();
    });

    // =====================================================================
    // 5. 초기 메인 화면 PNG 전용 가변 프로필 & 반투명 원형 캘린더
    // =====================================================================
    const CAL_COLOR_PRESETS = ['#F4B2BC', '#E26D85', '#CE93D8', '#90CAF9', '#A5D6A7', '#FFD54F'];

    const DEFAULT_GATE_AVATAR_PNG = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="180" height="180" viewBox="0 0 180 180">
        <circle cx="90" cy="90" r="78" fill="#FFFFFF" stroke="#E394A1" stroke-width="4"/>
        <circle cx="90" cy="70" r="30" fill="#F4B2BC"/>
        <path d="M40 150 C40 112, 140 112, 140 150 Z" fill="#F4B2BC"/>
        <polygon points="90,56 94,66 105,66 96,72 99,82 90,76 81,82 84,72 75,66 86,66" fill="#FFFFFF"/>
      </svg>
    `);

    const DEFAULT_CALENDAR_EVENTS = [
      { id: 'ev-1', date: '2026-12-03', title: '아카이브 서고 개관일', memo: '연분홍 개인 홈페이지 오픈', color: '#E26D85', repeatAnnual: true, showDday: true },
      { id: 'ev-2', date: '2026-12-14', title: '시온 & 연화 캠페인 기념일', memo: '로트카・볼테라 엔딩', color: '#CE93D8', repeatAnnual: true, showDday: true },
      { id: 'ev-3', date: '2026-12-25', title: '겨울 특별 세션 예정일', memo: '밤 9시 코코포리아 집합', color: '#90CAF9', repeatAnnual: false, showDday: true }
    ];

    let calendarEvents = [];
    let calViewYear = 2026;
    let calViewMonth = 11;
    let calSelectedDate = '2026-12-03';

    function getTodayDateParts() {
      const now = new Date();
      return {
        year: now.getFullYear(),
        month: now.getMonth(),
        day: now.getDate(),
        key: `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`
      };
    }

    const gatePhotoInput = document.getElementById('gate-profile-photo-input');
    document.getElementById('gate-avatar-box').addEventListener('click', () => {
      if (!isEditorMode) return;
      gatePhotoInput.click();
    });

    gatePhotoInput.addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      if (!file || !isEditorMode) return;

      const isPngMime = file.type === 'image/png';
      const isPngExt = file.name.toLowerCase().endsWith('.png');
      if (!isPngMime && !isPngExt) {
        showToast('메인 프로필은 투명 PNG(.png) 파일만 업로드할 수 있습니다.');
        gatePhotoInput.value = '';
        return;
      }

      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const maxDim = 420;
          let w = img.width;
          let h = img.height;
          if (w > maxDim || h > maxDim) {
            const ratio = Math.min(maxDim / w, maxDim / h);
            w = Math.round(w * ratio);
            h = Math.round(h * ratio);
          }
          const canvas = document.createElement('canvas');
          canvas.width = w;
          canvas.height = h;
          const ctx = canvas.getContext('2d');
          ctx.clearRect(0, 0, w, h);
          ctx.drawImage(img, 0, 0, w, h);

          document.getElementById('gate-avatar-img').src = canvas.toDataURL('image/png');
          scheduleServerSave();
          showToast('PNG 프로필 이미지가 적용되었습니다.');
          gatePhotoInput.value = '';
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    });

    function openHomeProfileModal() {
      if (!isEditorMode) return;
      document.getElementById('home-title-edit-input').value = document.getElementById('gate-title-text').textContent;
      document.getElementById('home-subtitle-edit-input').value = document.getElementById('gate-subtitle-text').textContent;
      document.getElementById('home-profile-modal').classList.add('open');
    }

    function closeHomeProfileModal() {
      document.getElementById('home-profile-modal').classList.remove('open');
    }

    document.getElementById('home-profile-form').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const nextTitle = document.getElementById('home-title-edit-input').value.trim() || 'PASTEL ARCHIVE';
      const nextSub = document.getElementById('home-subtitle-edit-input').value.trim();
      document.getElementById('gate-title-text').textContent = nextTitle;
      document.getElementById('gate-subtitle-text').textContent = nextSub;
      scheduleServerSave();
      closeHomeProfileModal();
      showToast('메인 프로필 정보가 수정되었습니다.');
    });

    function initCalColorPresets() {
      const wrap = document.getElementById('cal-color-presets');
      const picker = document.getElementById('cal-event-color-input');
      wrap.innerHTML = '';
      CAL_COLOR_PRESETS.forEach(hex => {
        const dot = document.createElement('button');
        dot.type = 'button';
        dot.style.cssText = `width:18px; height:18px; border-radius:50%; border:1.5px solid #FFF; box-shadow:0 0 0 1px #E394A1; background:${hex}; cursor:pointer; padding:0;`;
        dot.addEventListener('click', () => {
          picker.value = hex;
        });
        wrap.appendChild(dot);
      });
    }

    function formatDateKey(y, mZeroIdx, d) {
      return `${y}-${String(mZeroIdx + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
    }

    function parseDateKeyLocal(dateStr) {
      const [y, m, d] = dateStr.split('-').map(Number);
      return new Date(y, m - 1, d);
    }

    function findEventForDate(dateKey) {
      const exact = calendarEvents.find(ev => ev.date === dateKey);
      if (exact) return exact;
      const md = dateKey.slice(5);
      return calendarEvents.find(ev => ev.repeatAnnual && ev.date.slice(5) === md) || null;
    }

    function computeDdayBadgeText(ev) {
      const now = new Date();
      const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const orig = parseDateKeyLocal(ev.date);
      let target = orig;

      if (ev.repeatAnnual) {
        const thisYearTarget = new Date(todayMidnight.getFullYear(), orig.getMonth(), orig.getDate());
        target = thisYearTarget >= todayMidnight
          ? thisYearTarget
          : new Date(todayMidnight.getFullYear() + 1, orig.getMonth(), orig.getDate());
      }

      const diffDays = Math.round((target - todayMidnight) / (1000 * 60 * 60 * 24));
      if (diffDays === 0) return 'D-Day';
      if (diffDays > 0) return `D-${diffDays}`;
      return `D+${Math.abs(diffDays)}`;
    }

    function changeCalendarMonth(delta) {
      calViewMonth += delta;
      if (calViewMonth < 0) {
        calViewMonth = 11;
        calViewYear -= 1;
      } else if (calViewMonth > 11) {
        calViewMonth = 0;
        calViewYear += 1;
      }
      renderMiniCalendar();
    }

    function renderMiniCalendar() {
      document.getElementById('cal-month-label').textContent = `${calViewYear}.${String(calViewMonth + 1).padStart(2, '0')}`;
      const grid = document.getElementById('cal-days-grid');
      grid.innerHTML = '';

      const firstDayOfWeek = new Date(calViewYear, calViewMonth, 1).getDay();
      const daysInMonth = new Date(calViewYear, calViewMonth + 1, 0).getDate();
      const todayKey = getTodayDateParts().key;

      for (let i = 0; i < firstDayOfWeek; i++) {
        const emptyCell = document.createElement('div');
        emptyCell.className = 'cal-day is-empty';
        grid.appendChild(emptyCell);
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const dateKey = formatDateKey(calViewYear, calViewMonth, day);
        const ev = findEventForDate(dateKey);
        const cell = document.createElement('div');
        const isSelected = dateKey === calSelectedDate;
        const isToday = dateKey === todayKey;

        cell.className = `cal-day ${isSelected ? 'is-selected' : ''} ${isToday ? 'is-today' : ''}`;

        if (ev) {
          const rgbaBg = hexToRgba(ev.color || '#F4B2BC', 0.48);
          cell.innerHTML = `
            <span class="cal-day-circle" style="background-color:${rgbaBg}; border:1px solid ${hexToRgba(ev.color || '#F4B2BC', 0.78)};"></span>
            <span class="cal-day-num">${day}</span>
          `;
          cell.title = `${ev.title}${ev.repeatAnnual ? ' (매년 반복)' : ''}`;
        } else {
          cell.innerHTML = `<span class="cal-day-num">${day}</span>`;
          cell.title = dateKey;
        }

        cell.addEventListener('click', () => {
          calSelectedDate = dateKey;
          renderMiniCalendar();
        });
        grid.appendChild(cell);
      }

      updateCalendarFooter();
    }

    function updateCalendarFooter() {
      document.getElementById('cal-selected-date-label').textContent = calSelectedDate;
      const ev = findEventForDate(calSelectedDate);
      const displayEl = document.getElementById('cal-event-display');

      if (ev) {
        const badgeBg = hexToRgba(ev.color || '#F4B2BC', 0.45);
        const ddayHtml = ev.showDday
          ? `<span class="dday-pill" style="background:${badgeBg}; color:#4A252C; border:1px solid ${ev.color || '#E394A1'};">${computeDdayBadgeText(ev)}</span>`
          : '';
        const repeatHtml = ev.repeatAnnual
          ? `<span style="font-size:10px; color:#C95B6E; font-weight:700;">[매년 반복]</span>`
          : '';
        displayEl.innerHTML = `
          <div style="display:flex; align-items:center; flex-wrap:wrap; gap:5px;">
            ${ddayHtml}
            <strong>${escapeHtml(ev.title)}</strong>
            ${repeatHtml}
          </div>
          ${ev.memo ? `<div style="color:#7E565E; font-size:11px; margin-top:2px;">${escapeHtml(ev.memo)}</div>` : ''}
        `;
      } else {
        displayEl.textContent = '등록된 기념일이 없습니다.';
      }

      document.getElementById('cal-event-title-input').value = ev ? ev.title : '';
      document.getElementById('cal-event-memo-input').value = ev ? (ev.memo || '') : '';
      document.getElementById('cal-event-color-input').value = ev ? (ev.color || '#F4B2BC') : '#F4B2BC';
      document.getElementById('cal-event-repeat-input').checked = ev ? Boolean(ev.repeatAnnual) : false;
      document.getElementById('cal-event-dday-input').checked = ev ? Boolean(ev.showDday) : true;

      const upcomingWrap = document.getElementById('cal-upcoming-list');
      upcomingWrap.innerHTML = '';
      const ddayEvents = calendarEvents.filter(item => item.showDday);
      ddayEvents.forEach(item => {
        const row = document.createElement('div');
        row.className = 'cal-upcoming-row';
        const circleBg = hexToRgba(item.color || '#F4B2BC', 0.5);
        row.innerHTML = `
          <div style="display:flex; align-items:center; gap:5px; min-width:0;">
            <span style="width:10px; height:10px; border-radius:50%; background:${circleBg}; border:1px solid ${item.color || '#E394A1'}; flex-shrink:0;"></span>
            <span style="overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-weight:700;">${escapeHtml(item.title)}</span>
          </div>
          <span class="dday-pill" style="background:${circleBg}; color:#4A252C;">${computeDdayBadgeText(item)}</span>
        `;
        row.addEventListener('click', () => {
          const d = parseDateKeyLocal(item.date);
          calViewYear = item.repeatAnnual ? getTodayDateParts().year : d.getFullYear();
          calViewMonth = d.getMonth();
          calSelectedDate = formatDateKey(calViewYear, calViewMonth, d.getDate());
          renderMiniCalendar();
        });
        upcomingWrap.appendChild(row);
      });
    }

    function toggleCalendarEditForm() {
      if (!isEditorMode) return;
      const form = document.getElementById('cal-editor-form');
      form.style.display = form.style.display === 'none' ? 'flex' : 'none';
    }

    document.getElementById('cal-editor-form').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const title = document.getElementById('cal-event-title-input').value.trim();
      const memo = document.getElementById('cal-event-memo-input').value.trim();
      const color = document.getElementById('cal-event-color-input').value;
      const repeatAnnual = document.getElementById('cal-event-repeat-input').checked;
      const showDday = document.getElementById('cal-event-dday-input').checked;
      if (!title) return;

      const existingIdx = calendarEvents.findIndex(ev =>
        ev.date === calSelectedDate || (ev.repeatAnnual && ev.date.slice(5) === calSelectedDate.slice(5))
      );

      if (existingIdx !== -1) {
        calendarEvents[existingIdx] = {
          ...calendarEvents[existingIdx],
          date: calSelectedDate,
          title,
          memo,
          color,
          repeatAnnual,
          showDday
        };
      } else {
        calendarEvents.push({
          id: `ev-${Date.now()}`,
          date: calSelectedDate,
          title,
          memo,
          color,
          repeatAnnual,
          showDday
        });
      }

      scheduleServerSave();
      document.getElementById('cal-editor-form').style.display = 'none';
      renderMiniCalendar();
      showToast(`${calSelectedDate} 일정이 서버에 저장되었습니다.`);
    });

    function deleteCurrentCalendarEvent() {
      if (!isEditorMode) return;
      const target = findEventForDate(calSelectedDate);
      if (target) {
        calendarEvents = calendarEvents.filter(ev => ev.id !== target.id);
        scheduleServerSave();
        document.getElementById('cal-editor-form').style.display = 'none';
        renderMiniCalendar();
        showToast('기념일 일정이 삭제되었습니다.');
      }
    }

    function openSubCategory(cat) {
      closeEbookPopover();
      selectedStickerId = null;
      updateStickerToolbar();

      document.getElementById('home-gate-view').style.display = 'none';
      document.getElementById('subpages-container').style.display = 'block';

      document.querySelectorAll('.sub-cat-tab').forEach(btn => {
        btn.classList.toggle('retro-btn-active', btn.dataset.cat === cat);
      });

      document.getElementById('cat-view-trpg').style.display = cat === 'trpg' ? 'flex' : 'none';
      document.getElementById('cat-view-standing').style.display = cat === 'standing' ? 'flex' : 'none';
      document.getElementById('cat-view-gallery').style.display = cat === 'gallery' ? 'flex' : 'none';

      if (cat === 'trpg') {
        activeScreenContext = isTrpgReaderOpen ? `trpg_reader:${currentTrpgBookId}` : 'trpg_shelf';
        renderTrpgBookshelf();
        if (isTrpgReaderOpen) {
          renderOpenedTrpgBook(true);
        }
      } else if (cat === 'standing') {
        activeScreenContext = 'standing';
        renderStandingSection('pop');
      } else if (cat === 'gallery') {
        activeScreenContext = 'gallery';
        renderGallerySection();
      }
      renderGlobalStickers();
    }

    function returnToHomeGate() {
      closeEbookPopover();
      selectedStickerId = null;
      updateStickerToolbar();
      activeScreenContext = 'main';
      document.getElementById('subpages-container').style.display = 'none';
      document.getElementById('home-gate-view').style.display = 'flex';
      renderGlobalStickers();
    }

    // =====================================================================
    // 6. 플로팅 BGM 위젯 (유튜브 링크 재생 오류 완전 해결 + MP3 재생)
    // =====================================================================
    const DEFAULT_COVER_SVG = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200">
        <defs>
          <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#FCE4E8"/>
            <stop offset="100%" stop-color="#F4B2BC"/>
          </linearGradient>
        </defs>
        <rect width="200" height="200" fill="url(#g)"/>
        <circle cx="100" cy="90" r="42" fill="#FFFFFF" opacity="0.9"/>
        <polygon points="100,66 106,82 123,82 109,92 114,108 100,98 86,108 91,92 77,82 94,82" fill="#F4B2BC"/>
        <text x="100" y="158" font-size="12" font-weight="bold" text-anchor="middle" fill="#C95B6E">MUSIC BOX</text>
      </svg>
    `);

    let demoMusicBoxUrl = null;
    function getDemoMusicBoxUrl() {
      if (demoMusicBoxUrl) return demoMusicBoxUrl;
      const sampleRate = 22050;
      const duration = 16;
      const numSamples = sampleRate * duration;
      const buffer = new ArrayBuffer(44 + numSamples * 2);
      const view = new DataView(buffer);

      const writeStr = (offset, str) => {
        for (let i = 0; i < str.length; i++) view.setUint8(offset + i, str.charCodeAt(i));
      };
      writeStr(0, 'RIFF');
      view.setUint32(4, 36 + numSamples * 2, true);
      writeStr(8, 'WAVE');
      writeStr(12, 'fmt ');
      view.setUint32(16, 16, true);
      view.setUint16(20, 1, true);
      view.setUint16(22, 1, true);
      view.setUint32(24, sampleRate, true);
      view.setUint32(28, sampleRate * 2, true);
      view.setUint16(32, 2, true);
      view.setUint16(34, 16, true);
      writeStr(36, 'data');
      view.setUint32(40, numSamples * 2, true);

      const notes = [
        523.25, 659.25, 783.99, 1046.50, 987.77, 783.99, 659.25, 587.33,
        440.00, 523.25, 659.25, 880.00, 783.99, 659.25, 523.25, 493.88,
        349.23, 440.00, 523.25, 698.46, 659.25, 523.25, 440.00, 392.00,
        392.00, 493.88, 587.33, 783.99, 659.25, 587.33, 523.25, 523.25
      ];
      const stepDur = duration / notes.length;

      for (let i = 0; i < numSamples; i++) {
        const t = i / sampleRate;
        const noteIdx = Math.min(notes.length - 1, Math.floor(t / stepDur));
        const localT = t - noteIdx * stepDur;
        const freq = notes[noteIdx];
        const env = Math.exp(-localT * 4.2);
        const wave = (Math.sin(2 * Math.PI * freq * t) + 0.35 * Math.sin(2 * Math.PI * freq * 2 * t)) * env * 0.22;
        const sample = Math.max(-1, Math.min(1, wave));
        view.setInt16(44 + i * 2, sample * 32767, true);
      }

      const blob = new Blob([view], { type: 'audio/wav' });
      demoMusicBoxUrl = URL.createObjectURL(blob);
      return demoMusicBoxUrl;
    }

    function extractYoutubeVideoId(url) {
      if (!url) return null;
      const trimmed = url.trim();
      try {
        if (/^https?:\/\//i.test(trimmed)) {
          const parsed = new URL(trimmed);
          const host = parsed.hostname.replace(/^www\./, '').toLowerCase();
          if (host === 'youtu.be') {
            const id = parsed.pathname.split('/').filter(Boolean)[0];
            if (id && /^[A-Za-z0-9_-]{11}$/.test(id)) return id;
          }
          if (host.endsWith('youtube.com')) {
            const vParam = parsed.searchParams.get('v');
            if (vParam && /^[A-Za-z0-9_-]{11}$/.test(vParam)) return vParam;
            const segments = parsed.pathname.split('/').filter(Boolean);
            if (segments.length >= 2 && ['shorts', 'embed', 'v', 'live'].includes(segments[0])) {
              if (/^[A-Za-z0-9_-]{11}$/.test(segments[1])) return segments[1];
            }
          }
        }
      } catch (e) {}

      const fallbackMatch = trimmed.match(/(?:v=|youtu\.be\/|embed\/|shorts\/|^)([A-Za-z0-9_-]{11})(?:[?&/#]|$)/);
      return fallbackMatch ? fallbackMatch[1] : null;
    }

    let tracks = [];
    let currentTrackIdx = 0;
    const bgmAudio = document.getElementById('bgm-audio');
    const cdStage = document.getElementById('cd-stage');
    const cdPlayBtn = document.getElementById('cd-play-btn');
    const bgmMiniPlayBtn = document.getElementById('bgm-mini-play-btn');
    const cdSeekBar = document.getElementById('cd-seek-bar');
    const cdVolBar = document.getElementById('cd-vol-bar');

    // YouTube IFrame API 제어기 (비동기 준비 상태 큐잉 및 재생 보장)
    let ytPlayer = null;
    let ytPlayerReady = false;
    let ytApiScriptRequested = false;
    let ytQueuedCommand = null;
    let ytProgressTimer = null;

    function loadYouTubeIframeApi() {
      if (window.YT && typeof window.YT.Player === 'function') {
        createYouTubePlayerInstance();
        return;
      }
      if (ytApiScriptRequested) return;
      ytApiScriptRequested = true;
      const script = document.createElement('script');
      script.src = 'https://www.youtube.com/iframe_api';
      script.async = true;
      document.head.appendChild(script);
    }

    window.onYouTubeIframeAPIReady = function () {
      createYouTubePlayerInstance();
    };

    function createYouTubePlayerInstance() {
      if (ytPlayer) return;
      ytPlayer = new YT.Player('yt-iframe-target', {
        height: '200',
        width: '200',
        videoId: ytQueuedCommand ? ytQueuedCommand.videoId : '',
        playerVars: {
          autoplay: ytQueuedCommand && ytQueuedCommand.autoPlay ? 1 : 0,
          controls: 0,
          disablekb: 1,
          fs: 0,
          rel: 0,
          playsinline: 1,
          origin: window.location.origin
        },
        events: {
          onReady: (ev) => {
            ytPlayerReady = true;
            const volPercent = Math.round(parseFloat(cdVolBar.value) * 100);
            ev.target.setVolume(volPercent);
            if (ytQueuedCommand) {
              const cmd = ytQueuedCommand;
              ytQueuedCommand = null;
              if (cmd.autoPlay) {
                ev.target.loadVideoById(cmd.videoId);
                ev.target.playVideo();
              } else {
                ev.target.cueVideoById(cmd.videoId);
              }
            }
          },
          onStateChange: (ev) => {
            const curTrk = tracks[currentTrackIdx];
            if (!curTrk || curTrk.sourceType !== 'youtube') return;

            if (ev.data === YT.PlayerState.PLAYING) {
              updateCdPlayUi(true);
              startYtProgressPoller();
            } else if (ev.data === YT.PlayerState.PAUSED) {
              updateCdPlayUi(false);
              stopYtProgressPoller();
            } else if (ev.data === YT.PlayerState.ENDED) {
              stopYtProgressPoller();
              loadTrack(currentTrackIdx + 1, true);
            }
          },
          onError: (ev) => {
            console.warn('YouTube Player Error:', ev.data);
            showToast('유튜브 영상 재생에 실패했습니다. 외부 재생이 허용된 링크인지 확인해 주세요.');
            updateCdPlayUi(false);
          }
        }
      });
    }

    function playOrCueYouTube(videoId, autoPlay) {
      if (!videoId) return;
      if (!ytPlayer || !ytPlayerReady) {
        ytQueuedCommand = { videoId, autoPlay };
        loadYouTubeIframeApi();
        return;
      }
      const volPercent = Math.round(parseFloat(cdVolBar.value) * 100);
      ytPlayer.setVolume(volPercent);
      if (autoPlay) {
        ytPlayer.loadVideoById(videoId);
        ytPlayer.playVideo();
      } else {
        ytPlayer.cueVideoById(videoId);
      }
    }

    function startYtProgressPoller() {
      stopYtProgressPoller();
      ytProgressTimer = setInterval(() => {
        if (!ytPlayer || !ytPlayerReady || typeof ytPlayer.getCurrentTime !== 'function') return;
        const cur = ytPlayer.getCurrentTime() || 0;
        const dur = ytPlayer.getDuration() || 0;
        if (dur > 0) {
          cdSeekBar.value = (cur / dur) * 100;
          document.getElementById('cd-cur-time').textContent = formatTime(cur);
          document.getElementById('cd-tot-time').textContent = formatTime(dur);
        }
      }, 450);
    }

    function stopYtProgressPoller() {
      if (ytProgressTimer) {
        clearInterval(ytProgressTimer);
        ytProgressTimer = null;
      }
    }

    function initDefaultTracksIfEmpty() {
      if (!tracks || tracks.length === 0) {
        tracks = [
          {
            id: 'track-demo-1',
            title: '연분홍 오르골 데모',
            sourceType: 'audio',
            audioUrl: getDemoMusicBoxUrl(),
            coverUrl: DEFAULT_COVER_SVG
          }
        ];
      } else {
        tracks = tracks.map(t => ({
          ...t,
          audioUrl: t.id === 'track-demo-1' ? getDemoMusicBoxUrl() : (t.audioUrl || '')
        }));
      }
      if (tracks.some(t => t.sourceType === 'youtube')) {
        loadYouTubeIframeApi();
      }
      loadTrack(0, false);
    }

    function loadTrack(idx, autoPlay = true) {
      if (!tracks.length) return;
      currentTrackIdx = (idx + tracks.length) % tracks.length;
      const trk = tracks[currentTrackIdx];

      document.getElementById('current-track-title').textContent = `♪ ${trk.title}`;
      document.getElementById('bgm-mini-track-title').textContent = `♪ ${trk.title}`;
      document.getElementById('cd-cover-img').src = trk.coverUrl || DEFAULT_COVER_SVG;
      document.getElementById('cd-yt-badge').style.display = trk.sourceType === 'youtube' ? 'inline-block' : 'none';
      cdSeekBar.value = 0;
      document.getElementById('cd-cur-time').textContent = '00:00';
      renderPlaylist();

      if (trk.sourceType === 'youtube') {
        bgmAudio.pause();
        stopYtProgressPoller();
        playOrCueYouTube(trk.youtubeId, autoPlay);
        if (autoPlay) updateCdPlayUi(true);
        else updateCdPlayUi(false);
      } else {
        stopYtProgressPoller();
        if (ytPlayer && ytPlayerReady && typeof ytPlayer.pauseVideo === 'function') {
          try { ytPlayer.pauseVideo(); } catch (e) {}
        }
        bgmAudio.src = trk.audioUrl || getDemoMusicBoxUrl();
        bgmAudio.volume = parseFloat(cdVolBar.value);
        if (autoPlay) {
          bgmAudio.play().then(() => updateCdPlayUi(true)).catch(() => updateCdPlayUi(false));
        } else {
          updateCdPlayUi(false);
        }
      }
    }

    function updateCdPlayUi(isPlaying) {
      if (isPlaying) {
        cdPlayBtn.textContent = '정지';
        bgmMiniPlayBtn.textContent = '정지';
        cdStage.classList.add('is-playing');
      } else {
        cdPlayBtn.textContent = '재생';
        bgmMiniPlayBtn.textContent = '재생';
        cdStage.classList.remove('is-playing');
      }
    }

    function toggleAudioPlayback() {
      const trk = tracks[currentTrackIdx];
      if (!trk) return;

      if (trk.sourceType === 'youtube') {
        if (!ytPlayer || !ytPlayerReady) {
          playOrCueYouTube(trk.youtubeId, true);
          updateCdPlayUi(true);
          return;
        }
        const st = ytPlayer.getPlayerState();
        if (st === YT.PlayerState.PLAYING) {
          ytPlayer.pauseVideo();
          updateCdPlayUi(false);
        } else {
          ytPlayer.playVideo();
          updateCdPlayUi(true);
        }
      } else {
        if (bgmAudio.paused) {
          bgmAudio.play().then(() => updateCdPlayUi(true));
        } else {
          bgmAudio.pause();
          updateCdPlayUi(false);
        }
      }
    }

    cdPlayBtn.addEventListener('click', toggleAudioPlayback);
    bgmMiniPlayBtn.addEventListener('click', toggleAudioPlayback);

    function renderPlaylist() {
      const container = document.getElementById('playlist-container');
      container.innerHTML = '';
      tracks.forEach((trk, idx) => {
        const item = document.createElement('div');
        item.className = `playlist-item ${idx === currentTrackIdx ? 'active' : ''}`;
        const tagPrefix = trk.sourceType === 'youtube' ? '[YT] ' : '';
        item.innerHTML = `
          <span style="overflow:hidden; text-overflow:ellipsis; white-space:nowrap; flex:1;">
            ${idx === currentTrackIdx ? '▶' : '♪'} ${tagPrefix}${escapeHtml(trk.title)}
          </span>
          ${tracks.length > 1 ? `<button type="button" class="editor-only" style="border:none; background:none; color:#C95B6E; cursor:pointer; font-weight:700;">×</button>` : ''}
        `;
        item.addEventListener('click', (e) => {
          if (e.target.tagName === 'BUTTON') {
            if (!isEditorMode) return;
            e.stopPropagation();
            tracks.splice(idx, 1);
            if (currentTrackIdx >= tracks.length) currentTrackIdx = 0;
            scheduleServerSave();
            loadTrack(currentTrackIdx, cdStage.classList.contains('is-playing'));
            return;
          }
          loadTrack(idx, true);
        });
        container.appendChild(item);
      });
    }

    document.getElementById('cd-prev-btn').addEventListener('click', () => loadTrack(currentTrackIdx - 1, true));
    document.getElementById('cd-next-btn').addEventListener('click', () => loadTrack(currentTrackIdx + 1, true));

    bgmAudio.addEventListener('loadedmetadata', () => {
      document.getElementById('cd-tot-time').textContent = formatTime(bgmAudio.duration);
    });
    bgmAudio.addEventListener('timeupdate', () => {
      const trk = tracks[currentTrackIdx];
      if (trk && trk.sourceType !== 'youtube' && bgmAudio.duration) {
        cdSeekBar.value = (bgmAudio.currentTime / bgmAudio.duration) * 100;
        document.getElementById('cd-cur-time').textContent = formatTime(bgmAudio.currentTime);
      }
    });
    bgmAudio.addEventListener('ended', () => loadTrack(currentTrackIdx + 1, true));

    cdSeekBar.addEventListener('input', () => {
      const trk = tracks[currentTrackIdx];
      if (!trk) return;
      if (trk.sourceType === 'youtube') {
        if (ytPlayer && ytPlayerReady && typeof ytPlayer.getDuration === 'function') {
          const dur = ytPlayer.getDuration();
          if (dur > 0) ytPlayer.seekTo((cdSeekBar.value / 100) * dur, true);
        }
      } else if (bgmAudio.duration) {
        bgmAudio.currentTime = (cdSeekBar.value / 100) * bgmAudio.duration;
      }
    });

    cdVolBar.addEventListener('input', () => {
      const val = parseFloat(cdVolBar.value);
      bgmAudio.volume = val;
      if (ytPlayer && ytPlayerReady && typeof ytPlayer.setVolume === 'function') {
        ytPlayer.setVolume(Math.round(val * 100));
      }
    });

    async function resolveYoutubeTitle(videoId, customTitle) {
      if (customTitle) return customTitle;
      try {
        const res = await fetch(`https://noembed.com/embed?url=https://www.youtube.com/watch?v=${videoId}`);
        if (res.ok) {
          const json = await res.json();
          if (json && json.title) return json.title;
        }
      } catch (e) {}
      return `YouTube BGM (${videoId})`;
    }

    const multiMp3Input = document.getElementById('multi-mp3-input');
    document.getElementById('add-tracks-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      multiMp3Input.click();
    });
    multiMp3Input.addEventListener('change', async (e) => {
      if (!isEditorMode) return;
      const files = Array.from(e.target.files || []);
      if (!files.length) return;
      const wasOnlyDemo = tracks.length === 1 && tracks[0].id === 'track-demo-1';
      if (wasOnlyDemo) tracks = [];

      for (const file of files) {
        const dataUrl = await fileToDataUrl(file);
        tracks.push({
          id: `trk-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          title: file.name.replace(/\.[^/.]+$/, ''),
          sourceType: 'audio',
          audioUrl: dataUrl,
          coverUrl: DEFAULT_COVER_SVG
        });
      }

      scheduleServerSave();
      loadTrack(wasOnlyDemo ? 0 : tracks.length - files.length, true);
      showToast(`${files.length}곡이 서버에 저장되고 재생됩니다.`);
      multiMp3Input.value = '';
    });

    document.getElementById('open-yt-add-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      document.getElementById('yt-add-form').reset();
      document.getElementById('yt-add-modal').classList.add('open');
    });

    function closeYtAddModal() {
      document.getElementById('yt-add-modal').classList.remove('open');
    }

    document.getElementById('yt-add-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const rawUrl = document.getElementById('yt-url-input').value.trim();
      const customTitle = document.getElementById('yt-title-input').value.trim();
      const videoId = extractYoutubeVideoId(rawUrl);

      if (!videoId) {
        showToast('올바른 유튜브 영상 주소를 입력해 주세요.');
        return;
      }

      const resolvedTitle = await resolveYoutubeTitle(videoId, customTitle);
      const wasOnlyDemo = tracks.length === 1 && tracks[0].id === 'track-demo-1';
      if (wasOnlyDemo) tracks = [];

      const newYtTrack = {
        id: `yt-${videoId}-${Date.now()}`,
        title: resolvedTitle,
        sourceType: 'youtube',
        youtubeId: videoId,
        audioUrl: '',
        coverUrl: `https://img.youtube.com/vi/${videoId}/mqdefault.jpg`
      };
      tracks.push(newYtTrack);
      scheduleServerSave();
      closeYtAddModal();
      loadTrack(tracks.length - 1, true);
      showToast(`유튜브 트랙 '${resolvedTitle}' 재생을 시작합니다.`);
    });

    const trackCoverInput = document.getElementById('track-cover-input');
    document.getElementById('change-cover-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      trackCoverInput.click();
    });
    document.getElementById('cd-cover-box').addEventListener('click', () => {
      if (!isEditorMode) return;
      trackCoverInput.click();
    });
    trackCoverInput.addEventListener('change', async (e) => {
      if (!isEditorMode) return;
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      try {
        tracks[currentTrackIdx].coverUrl = await processImageFile(file, 320, 0.85);
        scheduleServerSave();
        loadTrack(currentTrackIdx, cdStage.classList.contains('is-playing'));
        showToast('앨범 자켓이 변경되었습니다.');
      } catch (err) {
        showToast('이미지 처리에 실패했습니다.');
      } finally {
        trackCoverInput.value = '';
      }
    });

    const bgmWindow = document.getElementById('bgm-floating-window');
    const bgmMinimizeBtn = document.getElementById('bgm-minimize-btn');

    document.getElementById('toggle-bgm-window-btn').addEventListener('click', () => {
      bgmWindow.classList.toggle('hidden-window');
    });
    document.getElementById('bgm-close-btn').addEventListener('click', () => {
      bgmWindow.classList.add('hidden-window');
    });
    bgmMinimizeBtn.addEventListener('click', () => {
      bgmWindow.classList.toggle('minimized');
      bgmMinimizeBtn.textContent = bgmWindow.classList.contains('minimized') ? '+' : '-';
    });

    (function enableBgmWindowDrag() {
      const bar = document.getElementById('bgm-window-titlebar');
      let dragging = false;
      let startX = 0, startY = 0, origLeft = 0, origTop = 0;

      const onStart = (ev) => {
        if (ev.target.closest('button')) return;
        dragging = true;
        const rect = bgmWindow.getBoundingClientRect();
        bgmWindow.style.left = `${rect.left}px`;
        bgmWindow.style.top = `${rect.top}px`;
        bgmWindow.style.bottom = 'auto';
        bgmWindow.style.right = 'auto';

        const pt = ev.touches ? ev.touches[0] : ev;
        startX = pt.clientX;
        startY = pt.clientY;
        origLeft = rect.left;
        origTop = rect.top;
      };

      const onMove = (ev) => {
        if (!dragging) return;
        if (ev.type === 'touchmove') ev.preventDefault();
        const pt = ev.touches ? ev.touches[0] : ev;
        const nextLeft = Math.min(window.innerWidth - 80, Math.max(0, origLeft + (pt.clientX - startX)));
        const nextTop = Math.min(window.innerHeight - 36, Math.max(0, origTop + (pt.clientY - startY)));
        bgmWindow.style.left = `${nextLeft}px`;
        bgmWindow.style.top = `${nextTop}px`;
      };

      const onEnd = () => { dragging = false; };

      bar.addEventListener('mousedown', onStart);
      bar.addEventListener('touchstart', onStart, { passive: true });
      window.addEventListener('mousemove', onMove);
      window.addEventListener('touchmove', onMove, { passive: false });
      window.addEventListener('mouseup', onEnd);
      window.addEventListener('touchend', onEnd);
    })();

    // =====================================================================
    // 7. TRPG 로그 카테고리 (책장 뷰 <-> 리더 뷰 전환 + 동시 노래 등록)
    // =====================================================================
    const SPINE_COLOR_PRESETS = ['#F4B2BC', '#FAD2E1', '#E2D1F9', '#C8E7DF', '#FFF1D0', '#CDE4F7', '#F9C6C9', '#D8E2DC'];

    const DEFAULT_TRPG_BOOKS = [
      {
        id: 'trpg-book-1',
        title: '로트카・볼테라의 사랑의 방정식',
        tag: 'CoC 7판',
        spineColor: '#F4B2BC',
        assignedBgmId: 'track-demo-1',
        avatars: {},
        entries: [
          { id: 'ln-sys-0', tab: 'main', speaker: 'SYSTEM', isSystem: true, color: '#6E7382', text: '/SYSTEM : 시나리오 [로트카・볼테라의 사랑의 방정식] 세션을 시작합니다.', highlight: '', comments: [] },
          { id: 'ln-1', tab: 'main', speaker: 'KP', isSystem: false, color: '#C95B6E', text: '연분홍빛 벚꽃 잎이 흩날리는 온실 안, 두 사람의 그림자가 유리창 너머로 길게 드리워집니다.', highlight: '', comments: [] },
          { id: 'ln-2', tab: 'main', speaker: 'KP', isSystem: false, color: '#C95B6E', text: '테이블 위에는 오래된 연구 일지와 붉은 리본으로 묶인 은빛 열쇠가 놓여 있습니다.', highlight: '', comments: [] },
          { id: 'ln-dice-1', tab: 'main', speaker: '시온', isSystem: true, color: '#5C6BC0', text: 'CCB<=75 【자료조사】 (1D100<=75) ＞ 24 ＞ 성공', highlight: '', comments: [] },
          {
            id: 'ln-3', tab: 'main', speaker: '시온', isSystem: false, color: '#5C6BC0',
            text: '「포식자와 피식자의 개체 수 방정식이라... 결국 서로가 없으면 존재할 수 없다는 뜻이잖아.」',
            highlight: 'pink',
            comments: [
              {
                id: 'cmt-1',
                author: '서고 관리자',
                isMember: true,
                text: '가장 좋아하는 대사입니다.',
                replies: [
                  { author: '방문자', isMember: false, text: '연출과 대사 분위기가 정말 잘 어울려요.' }
                ]
              }
            ]
          },
          { id: 'ln-4', tab: 'main', speaker: '시온', isSystem: false, color: '#5C6BC0', text: '「그렇다면 내가 먼저 손을 내밀겠어. 이번에는 절대 놓치지 않아.」', highlight: '', comments: [] },
          { id: 'ln-5', tab: 'main', speaker: '연화', isSystem: false, color: '#D81B60', text: '「바보 같은 소리 하지 마, 시온. 나 역시 끝까지 네 곁을 지키는 쪽을 택할 거니까.」', highlight: 'yellow', comments: [] },
          { id: 'ln-6', tab: '잡담', speaker: '시온 PL', isSystem: false, color: '#78909C', text: '대사를 클릭하거나 우측의 분홍 원형 점을 누르면 형광펜과 댓글/대댓글 창이 열립니다.', highlight: '', comments: [] }
        ]
      },
      {
        id: 'trpg-book-2',
        title: 'プルガトリウムの夜 / Rewind',
        tag: 'CoC 7판',
        spineColor: '#E2D1F9',
        assignedBgmId: '',
        avatars: {},
        entries: [
          { id: 'ln-20', tab: 'main', speaker: 'SYSTEM', isSystem: true, color: '#6E7382', text: '/SYSTEM : 배경 BGM이 전환되었습니다.', highlight: '', comments: [] },
          { id: 'ln-21', tab: 'main', speaker: 'KP', isSystem: false, color: '#6A1B9A', text: '밤의 장막이 내려앉은 연옥의 거리. 태엽 시계의 초침이 거꾸로 돌아가기 시작합니다.', highlight: '', comments: [] },
          { id: 'ln-22', tab: 'main', speaker: '카구라', isSystem: false, color: '#283593', text: '「되감긴 시간 속에서라도, 반드시 그날의 진실을 찾아내겠어.」', highlight: 'purple', comments: [] },
          { id: 'ln-23', tab: 'main', speaker: '미오', isSystem: false, color: '#AD1457', text: '「혼자서는 보내지 않아요. 제 손도 꼭 잡고 가셔야 해요.」', highlight: '', comments: [] }
        ]
      }
    ];

    let trpgBooks = [];
    let currentTrpgBookId = null;
    let isTrpgReaderOpen = false;
    let currentTrpgTabFilter = 'ALL';
    let activePopoverLineId = null;
    let isDarkLogMode = false;
    let pendingDroppedHtmlFile = null;
    let bookBgmInputMode = 'existing'; // 'existing' | 'youtube' | 'mp3'

    function isCocoforiaSystemOrDice(speaker, text) {
      const sp = decodeHtmlEntities(speaker || '').trim().toLowerCase();
      const tx = decodeHtmlEntities(text || '').trim();

      if (sp === 'system' || sp === '시스템') return true;
      if (/^\/system\b/i.test(tx)) return true;

      if (/^(?:ccb|cc|cbr|res|choice|far|b|r|s|x|\d+d\d+|1d\d+|2d\d+|3d\d+|4d\d+|6d\d+|10d\d+)/i.test(tx)) return true;
      if (/\(\d+d\d+(?:<=|>=|<|>|=)?\d*\)\s*[＞>]/i.test(tx)) return true;
      if (/[＞>]\s*(?:성공|실패|결정적\s*성공|치명적\s*실패|크리티컬|펌블|대성공|대실패|成功|失敗|決定的成功|致命的失敗)/i.test(tx)) return true;

      return false;
    }

    function getCurrentTrpgBook() {
      return trpgBooks.find(b => b.id === currentTrpgBookId) || trpgBooks[0];
    }

    function playAssignedBookBgm(book) {
      if (!book || !book.assignedBgmId) return;
      const targetIdx = tracks.findIndex(t => t.id === book.assignedBgmId);
      if (targetIdx !== -1) {
        const isAlreadyPlayingThis = targetIdx === currentTrackIdx && cdStage.classList.contains('is-playing');
        if (!isAlreadyPlayingThis) {
          loadTrack(targetIdx, true);
          showToast(`지정 BGM '${tracks[targetIdx].title}' 재생을 시작합니다.`);
        }
      }
    }

    function openTrpgBookReader(bookId) {
      currentTrpgBookId = bookId;
      isTrpgReaderOpen = true;
      currentTrpgTabFilter = 'ALL';
      selectedStickerId = null;
      updateStickerToolbar();
      closeEbookPopover();

      activeScreenContext = `trpg_reader:${bookId}`;
      document.getElementById('trpg-bookshelf-panel').style.display = 'none';
      document.getElementById('trpg-reader-panel').style.display = 'block';
      renderOpenedTrpgBook(true);
      renderGlobalStickers();
    }

    function backToTrpgBookshelf() {
      isTrpgReaderOpen = false;
      selectedStickerId = null;
      updateStickerToolbar();
      closeEbookPopover();

      activeScreenContext = 'trpg_shelf';
      document.getElementById('trpg-reader-panel').style.display = 'none';
      document.getElementById('trpg-bookshelf-panel').style.display = 'block';
      renderTrpgBookshelf();
      renderGlobalStickers();
    }

    function renderTrpgBookshelf() {
      const row = document.getElementById('trpg-bookshelf-row');
      if (!row) return;
      document.getElementById('trpg-book-count').textContent = trpgBooks.length;
      row.innerHTML = '';

      trpgBooks.forEach(book => {
        const spine = document.createElement('div');
        spine.className = 'book-spine';
        const bg = book.spineColor || '#F4B2BC';
        spine.style.backgroundColor = bg;
        spine.style.color = getContrastColor(bg);
        spine.title = `${book.title} (${book.tag}) - 클릭하여 열람`;

        spine.innerHTML = `
          <div class="book-spine-band"></div>
          <div class="book-spine-title" style="color:${getContrastColor(bg)};">${escapeHtml(book.title)}</div>
          <div class="book-spine-tag">${escapeHtml(book.tag || 'TRPG')}</div>
        `;
        spine.addEventListener('click', () => {
          openTrpgBookReader(book.id);
        });
        row.appendChild(spine);
      });

      if (isEditorMode) {
        const addSlot = document.createElement('div');
        addSlot.className = 'add-book-slot';
        addSlot.innerHTML = `<span style="font-size:18px;">+</span><span>책 추가</span>`;
        addSlot.addEventListener('click', () => openTrpgBookModal());
        row.appendChild(addSlot);
      }
    }

    function initSpineColorPresets() {
      const wrap = document.getElementById('trpg-color-presets');
      const picker = document.getElementById('trpg-book-color-picker');
      const hexLabel = document.getElementById('trpg-book-color-hex');

      wrap.innerHTML = '';
      SPINE_COLOR_PRESETS.forEach(hex => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'color-swatch';
        btn.style.backgroundColor = hex;
        btn.addEventListener('click', () => {
          picker.value = hex;
          hexLabel.textContent = hex.toUpperCase();
        });
        wrap.appendChild(btn);
      });

      picker.addEventListener('input', () => {
        hexLabel.textContent = picker.value.toUpperCase();
      });
    }

    function switchBookBgmMode(mode) {
      bookBgmInputMode = mode;
      document.getElementById('bgm-mode-existing-btn').classList.toggle('retro-btn-active', mode === 'existing');
      document.getElementById('bgm-mode-youtube-btn').classList.toggle('retro-btn-active', mode === 'youtube');
      document.getElementById('bgm-mode-mp3-btn').classList.toggle('retro-btn-active', mode === 'mp3');

      document.getElementById('book-bgm-existing-panel').style.display = mode === 'existing' ? 'block' : 'none';
      document.getElementById('book-bgm-youtube-panel').style.display = mode === 'youtube' ? 'flex' : 'none';
      document.getElementById('book-bgm-mp3-panel').style.display = mode === 'mp3' ? 'flex' : 'none';
    }

    function populateBookBgmSelectOptions(selectedId = '') {
      const selectEl = document.getElementById('trpg-book-bgm-select');
      selectEl.innerHTML = `<option value="">지정 없음 (현재 BGM 유지)</option>`;
      tracks.forEach(trk => {
        const opt = document.createElement('option');
        opt.value = trk.id;
        opt.textContent = `${trk.sourceType === 'youtube' ? '[YouTube] ' : '[MP3] '}${trk.title}`;
        if (trk.id === selectedId) opt.selected = true;
        selectEl.appendChild(opt);
      });
    }

    function openTrpgBookModal(droppedFile = null) {
      if (!isEditorMode) return;
      pendingDroppedHtmlFile = droppedFile || null;

      document.getElementById('trpg-modal-heading').textContent = '새 TRPG 로그 책 꽂기';
      document.getElementById('trpg-edit-book-id').value = '';
      document.getElementById('trpg-file-field-wrap').style.display = 'block';
      document.getElementById('trpg-book-form').reset();
      document.getElementById('trpg-book-color-picker').value = '#F4B2BC';
      document.getElementById('trpg-book-color-hex').textContent = '#F4B2BC';

      const droppedNotice = document.getElementById('trpg-dropped-file-notice');
      if (pendingDroppedHtmlFile) {
        document.getElementById('trpg-book-file').required = false;
        droppedNotice.style.display = 'block';
        droppedNotice.textContent = `드롭된 로그 파일 준비됨: ${pendingDroppedHtmlFile.name}`;
        document.getElementById('trpg-book-title').value = pendingDroppedHtmlFile.name.replace(/\.[^/.]+$/, '').replace(/[_-]/g, ' ');
      } else {
        document.getElementById('trpg-book-file').required = true;
        droppedNotice.style.display = 'none';
      }

      switchBookBgmMode('existing');
      populateBookBgmSelectOptions('');
      document.getElementById('trpg-book-modal').classList.add('open');
    }

    function openEditCurrentTrpgBookModal() {
      if (!isEditorMode) return;
      const book = getCurrentTrpgBook();
      if (!book) return;
      pendingDroppedHtmlFile = null;

      document.getElementById('trpg-modal-heading').textContent = '책 제목 · 책등 색상 · 지정 BGM 수정';
      document.getElementById('trpg-edit-book-id').value = book.id;
      document.getElementById('trpg-file-field-wrap').style.display = 'none';
      document.getElementById('trpg-book-file').required = false;
      document.getElementById('trpg-book-title').value = book.title;
      document.getElementById('trpg-book-tag').value = book.tag;
      document.getElementById('trpg-book-color-picker').value = book.spineColor || '#F4B2BC';
      document.getElementById('trpg-book-color-hex').textContent = (book.spineColor || '#F4B2BC').toUpperCase();

      switchBookBgmMode('existing');
      populateBookBgmSelectOptions(book.assignedBgmId || '');
      document.getElementById('trpg-book-modal').classList.add('open');
    }

    function closeTrpgBookModal() {
      document.getElementById('trpg-book-modal').classList.remove('open');
      pendingDroppedHtmlFile = null;
    }

    document.getElementById('trpg-book-file').addEventListener('change', (e) => {
      const f = e.target.files && e.target.files[0];
      if (f) {
        pendingDroppedHtmlFile = null;
        document.getElementById('trpg-dropped-file-notice').style.display = 'none';
        if (!document.getElementById('trpg-book-title').value.trim()) {
          document.getElementById('trpg-book-title').value = f.name.replace(/\.[^/.]+$/, '').replace(/[_-]/g, ' ');
        }
      }
    });

    function parseCocoforiaHtml(htmlText) {
      const parser = new DOMParser();
      const doc = parser.parseFromString(htmlText, 'text/html');
      const pTags = doc.querySelectorAll('p');
      const entries = [];

      pTags.forEach((p, idx) => {
        const spans = p.querySelectorAll('span');
        let tab = 'main';
        let speaker = 'System';
        let text = '';
        let color = '#4A252C';

        if (spans.length >= 3) {
          tab = decodeHtmlEntities(spans[0].textContent).replace(/[\[\]]/g, '').trim() || 'main';
          speaker = decodeHtmlEntities(spans[1].textContent).trim() || 'System';
          color = spans[1].style.color || p.style.color || '#4A252C';
          const parts = [];
          for (let i = 2; i < spans.length; i++) {
            const tempEl = document.createElement('div');
            tempEl.innerHTML = spans[i].innerHTML.replace(/<br\s*\/?>/gi, '\n');
            parts.push(decodeHtmlEntities(tempEl.textContent));
          }
          text = parts.join(' ').trim();
        } else if (spans.length === 2) {
          speaker = decodeHtmlEntities(spans[0].textContent).trim();
          color = spans[0].style.color || p.style.color || '#4A252C';
          const tempEl = document.createElement('div');
          tempEl.innerHTML = spans[1].innerHTML.replace(/<br\s*\/?>/gi, '\n');
          text = decodeHtmlEntities(tempEl.textContent).trim();
        } else {
          const raw = decodeHtmlEntities(p.textContent).trim();
          if (!raw) return;
          color = p.style.color || '#4A252C';
          const match = raw.match(/^(?:\[([^\]]+)\]\s*)?([^:：]+)\s*[:：]\s*(.+)$/);
          if (match) {
            tab = (match[1] || 'main').trim();
            speaker = match[2].trim();
            text = match[3].trim();
          } else {
            text = raw;
          }
        }

        if (text) {
          const sysFlag = isCocoforiaSystemOrDice(speaker, text);
          entries.push({
            id: `ln-${Date.now()}-${idx}`,
            tab,
            speaker,
            isSystem: sysFlag,
            color,
            text,
            highlight: '',
            comments: []
          });
        }
      });
      return entries;
    }

    async function resolveBookModalAssignedBgmId() {
      if (bookBgmInputMode === 'existing') {
        return document.getElementById('trpg-book-bgm-select').value;
      }

      if (bookBgmInputMode === 'youtube') {
        const rawUrl = document.getElementById('book-new-yt-url').value.trim();
        const customTitle = document.getElementById('book-new-yt-title').value.trim();
        if (!rawUrl) return '';
        const videoId = extractYoutubeVideoId(rawUrl);
        if (!videoId) {
          showToast('올바른 유튜브 URL이 아니어서 BGM 지정은 건너뛰었습니다.');
          return '';
        }
        const resolvedTitle = await resolveYoutubeTitle(videoId, customTitle);
        const wasOnlyDemo = tracks.length === 1 && tracks[0].id === 'track-demo-1';
        if (wasOnlyDemo) tracks = [];

        const newId = `yt-${videoId}-${Date.now()}`;
        tracks.push({
          id: newId,
          title: resolvedTitle,
          sourceType: 'youtube',
          youtubeId: videoId,
          audioUrl: '',
          coverUrl: `https://img.youtube.com/vi/${videoId}/mqdefault.jpg`
        });
        renderPlaylist();
        return newId;
      }

      if (bookBgmInputMode === 'mp3') {
        const mp3File = document.getElementById('book-new-mp3-file').files && document.getElementById('book-new-mp3-file').files[0];
        if (!mp3File) return '';
        const customTitle = document.getElementById('book-new-mp3-title').value.trim();
        const resolvedTitle = customTitle || mp3File.name.replace(/\.[^/.]+$/, '');
        const dataUrl = await fileToDataUrl(mp3File);
        const wasOnlyDemo = tracks.length === 1 && tracks[0].id === 'track-demo-1';
        if (wasOnlyDemo) tracks = [];

        const newId = `trk-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`;
        tracks.push({
          id: newId,
          title: resolvedTitle,
          sourceType: 'audio',
          audioUrl: dataUrl,
          coverUrl: DEFAULT_COVER_SVG
        });
        renderPlaylist();
        return newId;
      }

      return '';
    }

    document.getElementById('trpg-book-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const editId = document.getElementById('trpg-edit-book-id').value;
      const title = document.getElementById('trpg-book-title').value.trim();
      const tag = document.getElementById('trpg-book-tag').value.trim() || 'TRPG';
      const spineColor = document.getElementById('trpg-book-color-picker').value;
      const assignedBgmId = await resolveBookModalAssignedBgmId();

      if (editId) {
        const book = trpgBooks.find(b => b.id === editId);
        if (book) {
          book.title = title;
          book.tag = tag;
          book.spineColor = spineColor;
          book.assignedBgmId = assignedBgmId;
          scheduleServerSave();
          closeTrpgBookModal();
          renderTrpgBookshelf();
          if (isTrpgReaderOpen) renderOpenedTrpgBook(true);
          showToast('책 정보 및 지정 BGM이 서버에 저장되었습니다.');
        }
        return;
      }

      const fileInput = document.getElementById('trpg-book-file');
      const targetFile = pendingDroppedHtmlFile || (fileInput.files && fileInput.files[0]);
      if (!targetFile) {
        showToast('코코포리아 HTML 파일을 선택해 주세요.');
        return;
      }

      const reader = new FileReader();
      reader.onload = (ev) => {
        const entries = parseCocoforiaHtml(ev.target.result);
        if (!entries.length) {
          showToast('HTML 파일에서 대사 로그를 찾지 못했습니다.');
          return;
        }
        const newBook = {
          id: `trpg-book-${Date.now()}`,
          title,
          tag,
          spineColor,
          assignedBgmId,
          avatars: {},
          entries
        };
        trpgBooks.push(newBook);
        scheduleServerSave();
        closeTrpgBookModal();
        openTrpgBookReader(newBook.id);
        showToast(`'${title}' 책이 책장에 추가되었습니다.`);
      };
      reader.readAsText(targetFile, 'UTF-8');
    });

    document.getElementById('delete-trpg-book-btn').addEventListener('click', () => {
      if (!isEditorMode) return;
      if (trpgBooks.length <= 1) {
        showToast('최소 1권의 책은 남겨두어야 합니다.');
        return;
      }
      const book = getCurrentTrpgBook();
      trpgBooks = trpgBooks.filter(b => b.id !== book.id);
      currentTrpgBookId = trpgBooks[0].id;
      scheduleServerSave();
      backToTrpgBookshelf();
      showToast(`'${book.title}' 책을 삭제했습니다.`);
    });

    // 캐릭터 프로필 사진 크롭 / 확대 모달
    let cropState = {
      speaker: '',
      img: null,
      zoom: 1,
      offsetX: 0,
      offsetY: 0,
      baseScale: 1
    };

    const cropCanvas = document.getElementById('crop-preview-canvas');
    const cropCtx = cropCanvas.getContext('2d');
    const cropZoomRange = document.getElementById('crop-zoom-range');
    const cropZoomVal = document.getElementById('crop-zoom-val');

    function openAvatarCropModal(speaker, file) {
      if (!isEditorMode) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          const canvasSize = 260;
          const baseScale = Math.max(canvasSize / img.width, canvasSize / img.height);
          cropState = { speaker, img, zoom: 1, offsetX: 0, offsetY: 0, baseScale };
          cropZoomRange.value = '1';
          cropZoomVal.textContent = '1.0x';
          document.getElementById('crop-modal-title').textContent = `'${speaker}' 프로필 자르기/확대`;
          document.getElementById('avatar-crop-modal').classList.add('open');
          drawCropPreview();
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function closeAvatarCropModal() {
      document.getElementById('avatar-crop-modal').classList.remove('open');
      cropState.img = null;
    }

    function drawCropPreview() {
      if (!cropState.img) return;
      const size = 260;
      const scale = cropState.baseScale * cropState.zoom;
      const drawW = cropState.img.width * scale;
      const drawH = cropState.img.height * scale;

      const maxPanX = Math.max(0, (drawW - size) / 2);
      const maxPanY = Math.max(0, (drawH - size) / 2);
      cropState.offsetX = Math.min(maxPanX, Math.max(-maxPanX, cropState.offsetX));
      cropState.offsetY = Math.min(maxPanY, Math.max(-maxPanY, cropState.offsetY));

      const x = (size - drawW) / 2 + cropState.offsetX;
      const y = (size - drawH) / 2 + cropState.offsetY;

      cropCtx.clearRect(0, 0, size, size);
      cropCtx.drawImage(cropState.img, x, y, drawW, drawH);
    }

    cropZoomRange.addEventListener('input', () => {
      cropState.zoom = parseFloat(cropZoomRange.value);
      cropZoomVal.textContent = `${cropState.zoom.toFixed(1)}x`;
      drawCropPreview();
    });

    (function enableCropStageDrag() {
      const box = document.getElementById('crop-stage-box');
      let dragging = false;
      let startX = 0, startY = 0, origOx = 0, origOy = 0;

      const onDown = (ev) => {
        if (!cropState.img) return;
        dragging = true;
        const pt = ev.touches ? ev.touches[0] : ev;
        startX = pt.clientX;
        startY = pt.clientY;
        origOx = cropState.offsetX;
        origOy = cropState.offsetY;
      };

      const onMove = (ev) => {
        if (!dragging) return;
        if (ev.type === 'touchmove') ev.preventDefault();
        const pt = ev.touches ? ev.touches[0] : ev;
        cropState.offsetX = origOx + (pt.clientX - startX);
        cropState.offsetY = origOy + (pt.clientY - startY);
        drawCropPreview();
      };

      const onUp = () => { dragging = false; };

      box.addEventListener('mousedown', onDown);
      box.addEventListener('touchstart', onDown, { passive: true });
      window.addEventListener('mousemove', onMove);
      window.addEventListener('touchmove', onMove, { passive: false });
      window.addEventListener('mouseup', onUp);
      window.addEventListener('touchend', onUp);
    })();

    document.getElementById('crop-guide-circle-btn').addEventListener('click', function () {
      document.getElementById('crop-guide-ring').classList.remove('square-guide');
      this.classList.add('retro-btn-active');
      document.getElementById('crop-guide-square-btn').classList.remove('retro-btn-active');
    });

    document.getElementById('crop-guide-square-btn').addEventListener('click', function () {
      document.getElementById('crop-guide-ring').classList.add('square-guide');
      this.classList.add('retro-btn-active');
      document.getElementById('crop-guide-circle-btn').classList.remove('retro-btn-active');
    });

    document.getElementById('crop-apply-btn').addEventListener('click', () => {
      if (!cropState.img || !cropState.speaker || !isEditorMode) return;
      const outCanvas = document.createElement('canvas');
      outCanvas.width = 200;
      outCanvas.height = 200;
      const outCtx = outCanvas.getContext('2d');
      outCtx.drawImage(cropCanvas, 0, 0, 200, 200);

      const book = getCurrentTrpgBook();
      book.avatars[cropState.speaker] = outCanvas.toDataURL('image/png');
      scheduleServerSave();
      closeAvatarCropModal();
      renderOpenedTrpgBook(false);
      showToast(`'${cropState.speaker}' 프로필 사진이 적용되었습니다.`);
    });

    function groupConsecutiveEntries(entries) {
      const groups = [];
      entries.forEach(entry => {
        const sysFlag = typeof entry.isSystem === 'boolean'
          ? entry.isSystem
          : isCocoforiaSystemOrDice(entry.speaker, entry.text);

        const last = groups[groups.length - 1];
        if (sysFlag) {
          if (last && last.isSystem && last.tab === entry.tab) {
            last.items.push(entry);
          } else {
            groups.push({
              isSystem: true,
              tab: entry.tab,
              speaker: entry.speaker,
              color: entry.color,
              items: [entry]
            });
          }
        } else {
          if (last && !last.isSystem && last.speaker === entry.speaker && last.tab === entry.tab) {
            last.items.push(entry);
          } else {
            groups.push({
              isSystem: false,
              tab: entry.tab,
              speaker: entry.speaker,
              color: entry.color,
              items: [entry]
            });
          }
        }
      });
      return groups;
    }

    function renderOpenedTrpgBook(triggerBgm = false) {
      const book = getCurrentTrpgBook();
      if (!book) return;

      document.getElementById('viewer-book-title').textContent = book.title;
      document.getElementById('viewer-book-tag').textContent = book.tag;

      const bgmPill = document.getElementById('viewer-book-bgm-pill');
      const assignedTrack = book.assignedBgmId ? tracks.find(t => t.id === book.assignedBgmId) : null;
      if (assignedTrack) {
        bgmPill.style.display = 'inline-flex';
        bgmPill.textContent = `♪ ${assignedTrack.title}`;
      } else {
        bgmPill.style.display = 'none';
      }

      if (triggerBgm && document.getElementById('cat-view-trpg').style.display !== 'none' && isTrpgReaderOpen) {
        playAssignedBookBgm(book);
      }

      const speakerMap = new Map();
      book.entries.forEach(en => {
        const isPureSystem = (en.speaker || '').trim().toUpperCase() === 'SYSTEM';
        if (!isPureSystem && !speakerMap.has(en.speaker)) {
          speakerMap.set(en.speaker, en.color);
        }
      });

      const avatarList = document.getElementById('character-avatar-list');
      avatarList.innerHTML = '';
      speakerMap.forEach((color, speaker) => {
        const av = book.avatars[speaker];
        const card = document.createElement('div');
        card.style.cssText = 'display:flex; align-items:center; gap:7px; background:#FFF; border:1.5px solid #F4B2BC; border-radius:10px; padding:5px 9px;';
        card.innerHTML = `
          ${av
            ? `<img src="${av}" style="width:30px; height:30px; border-radius:50%; object-fit:cover; border:1.5px solid #E394A1;" />`
            : `<div style="width:30px; height:30px; border-radius:50%; background:#FCE4E8; display:flex; align-items:center; justify-content:center; font-size:12px; font-weight:700; color:${color};">${escapeHtml(speaker.slice(0, 1))}</div>`
          }
          <div>
            <div style="font-size:12px; font-weight:700; color:${color}; max-width:100px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">${escapeHtml(speaker)}</div>
            <label style="font-size:10.5px; color:#C95B6E; cursor:pointer; font-weight:700;">
              [사진 자르기/설정]
              <input type="file" accept="image/*" style="display:none;" />
            </label>
          </div>
        `;
        card.querySelector('input[type="file"]').addEventListener('change', (e) => {
          const f = e.target.files && e.target.files[0];
          if (f) {
            openAvatarCropModal(speaker, f);
            e.target.value = '';
          }
        });
        avatarList.appendChild(card);
      });

      const tabs = ['ALL', ...new Set(book.entries.map(e => e.tab))];
      const filterWrap = document.getElementById('log-tab-filters');
      filterWrap.innerHTML = '';
      tabs.forEach(t => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `retro-btn ${currentTrpgTabFilter === t ? 'retro-btn-active' : ''}`;
        btn.style.cssText = 'padding:4px 10px; font-size:12px; min-height:30px;';
        btn.textContent = t === 'ALL' ? '전체' : `[${t}]`;
        btn.addEventListener('click', () => {
          currentTrpgTabFilter = t;
          closeEbookPopover();
          renderOpenedTrpgBook(false);
        });
        filterWrap.appendChild(btn);
      });

      const filtered = currentTrpgTabFilter === 'ALL'
        ? book.entries
        : book.entries.filter(e => e.tab === currentTrpgTabFilter);
      const merged = groupConsecutiveEntries(filtered);

      const container = document.getElementById('log-entries-container');
      container.innerHTML = merged.map(block => {
        if (block.isSystem) {
          const sysLinesHtml = block.items.map(item => {
            const hlClass = item.highlight ? `hl-${item.highlight}` : '';
            const totalCmt = countTotalComments(item.comments);
            const circleMarkerHtml = totalCmt > 0
              ? `<button type="button" class="comment-circle-marker" data-line-id="${item.id}" title="댓글 ${totalCmt}개 보기"></button>`
              : '';
            const cleanText = decodeHtmlEntities(item.text);
            const showSpeakerPrefix = item.speaker && item.speaker.toUpperCase() !== 'SYSTEM' && !cleanText.startsWith(item.speaker);
            const displayLine = showSpeakerPrefix ? `[${item.speaker}] ${cleanText}` : cleanText;

            return `
              <div class="cocoforia-system-line log-line-item" data-line-id="${item.id}">
                <span class="cocoforia-system-text ${hlClass}">${escapeHtml(displayLine)}</span>
                ${circleMarkerHtml}
              </div>
            `;
          }).join('');

          return `
            <div class="cocoforia-system-box">
              ${sysLinesHtml}
            </div>
          `;
        }

        const av = book.avatars[block.speaker];
        const avHtml = av
          ? `<img src="${av}" alt="${escapeHtml(block.speaker)}" />`
          : `<span>${escapeHtml(block.speaker.slice(0, 1))}</span>`;

        const linesHtml = block.items.map(item => {
          const hlClass = item.highlight ? `hl-${item.highlight}` : '';
          const totalCmt = countTotalComments(item.comments);
          const circleMarkerHtml = totalCmt > 0
            ? `<button type="button" class="comment-circle-marker" data-line-id="${item.id}" title="댓글 ${totalCmt}개 보기"></button>`
            : '';

          return `
            <div class="log-line-item" data-line-id="${item.id}">
              <span class="log-line-text ${hlClass}">${escapeHtml(decodeHtmlEntities(item.text))}</span>
              ${circleMarkerHtml}
            </div>
          `;
        }).join('');

        return `
          <div class="log-merged-block">
            <div class="log-char-avatar" style="border-color:${block.color || '#F4B2BC'};">${avHtml}</div>
            <div style="flex:1; min-width:0;">
              <div style="display:flex; align-items:center; gap:6px;">
                <span style="font-size:11px; padding:1px 7px; border-radius:6px; background:rgba(244,178,188,0.28); color:#7E565E; font-weight:600;">${escapeHtml(block.tab)}</span>
                <strong style="font-size:14px; color:${block.color || '#4A252C'};">${escapeHtml(block.speaker)}</strong>
              </div>
              <div class="log-merged-lines">${linesHtml}</div>
            </div>
          </div>
        `;
      }).join('');

      container.querySelectorAll('.log-line-item').forEach(lineEl => {
        lineEl.addEventListener('click', (e) => {
          e.stopPropagation();
          openEbookPopover(lineEl.dataset.lineId, lineEl);
        });
      });
    }

    const ebookPopover = document.getElementById('ebook-popover');
    const logPopoverReplyState = { replyTargetId: null };

    function openEbookPopover(lineId, targetEl) {
      activePopoverLineId = lineId;
      logPopoverReplyState.replyTargetId = null;
      updateAllAuthorHints();
      renderPopoverThreadList();

      const rect = targetEl.getBoundingClientRect();
      const top = Math.min(window.innerHeight - 290, Math.max(12, rect.bottom + 6));
      const left = Math.min(window.innerWidth - 382, Math.max(12, rect.left));
      ebookPopover.style.top = `${top}px`;
      ebookPopover.style.left = `${left}px`;
      ebookPopover.classList.add('open');
      document.getElementById('line-comment-input').value = '';
    }

    function closeEbookPopover() {
      ebookPopover.classList.remove('open');
      activePopoverLineId = null;
      logPopoverReplyState.replyTargetId = null;
    }

    function renderPopoverThreadList() {
      const listEl = document.getElementById('popover-thread-list');
      if (!activePopoverLineId) return;
      const book = getCurrentTrpgBook();
      const entry = book.entries.find(en => en.id === activePopoverLineId);
      if (!entry) return;
      entry.comments = normalizeComments(entry.comments);

      renderCommentThreadUI(listEl, entry.comments, logPopoverReplyState, () => {
        scheduleServerSave();
        renderOpenedTrpgBook(false);
        renderPopoverThreadList();
      });
    }

    function applyLineHighlight(colorKey) {
      if (!activePopoverLineId) return;
      const book = getCurrentTrpgBook();
      const entry = book.entries.find(en => en.id === activePopoverLineId);
      if (entry) {
        entry.highlight = colorKey;
        scheduleServerSave();
        renderOpenedTrpgBook(false);
      }
    }

    document.getElementById('line-comment-form').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!activePopoverLineId) return;
      const text = document.getElementById('line-comment-input').value.trim();
      if (!text) return;
      const book = getCurrentTrpgBook();
      const entry = book.entries.find(en => en.id === activePopoverLineId);
      if (entry) {
        entry.comments = normalizeComments(entry.comments);
        entry.comments.push({
          id: `cmt-${Date.now()}`,
          author: currentUser ? currentUser.nickname : '방문자',
          isMember: Boolean(currentUser),
          text,
          replies: []
        });
        document.getElementById('line-comment-input').value = '';
        scheduleServerSave();
        renderOpenedTrpgBook(false);
        renderPopoverThreadList();
        showToast('댓글이 서버에 등록되었습니다.');
      }
    });

    document.addEventListener('click', (e) => {
      if (!e.target.closest('#ebook-popover') && !e.target.closest('.log-line-item')) {
        closeEbookPopover();
      }
    });

    document.getElementById('toggle-dark-log-btn').addEventListener('click', function () {
      isDarkLogMode = !isDarkLogMode;
      const canvas = document.getElementById('log-canvas-container');
      canvas.classList.toggle('dark-mode', isDarkLogMode);
      this.textContent = isDarkLogMode ? '라이트모드' : '다크모드';
    });

    // =====================================================================
    // 8. 스탠딩 카테고리
    // =====================================================================
    const SAMPLE_SOLO_STANDING_1 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="280" height="480" viewBox="0 0 280 480">
        <circle cx="140" cy="96" r="46" fill="#F4B2BC"/>
        <path d="M88 92 C88 40, 192 40, 192 92 L200 144 L80 144 Z" fill="#5C474C"/>
        <path d="M90 160 L190 160 L212 420 L68 420 Z" fill="#FFF7F8"/>
        <path d="M124 160 L140 202 L156 160 Z" fill="#F4B2BC"/>
        <text x="140" y="295" font-size="14" font-weight="bold" text-anchor="middle" fill="#C95B6E">CHARACTER 01</text>
      </svg>
    `);

    const SAMPLE_SOLO_STANDING_2 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="280" height="480" viewBox="0 0 280 480">
        <circle cx="140" cy="96" r="46" fill="#CE93D8"/>
        <path d="M88 92 C88 40, 192 40, 192 92 L204 172 L76 172 Z" fill="#4A252C"/>
        <path d="M90 160 L190 160 L208 420 L72 420 Z" fill="#F3E5F5"/>
        <path d="M124 160 L140 202 L156 160 Z" fill="#E394A1"/>
        <text x="140" y="295" font-size="14" font-weight="bold" text-anchor="middle" fill="#8E24AA">CHARACTER 02</text>
      </svg>
    `);

    const SAMPLE_SOLO_STANDING_3 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="280" height="480" viewBox="0 0 280 480">
        <circle cx="140" cy="96" r="46" fill="#90CAF9"/>
        <path d="M88 92 C88 40, 192 40, 192 92 L196 135 L84 135 Z" fill="#37474F"/>
        <path d="M90 160 L190 160 L210 420 L70 420 Z" fill="#E3F2FD"/>
        <path d="M124 160 L140 202 L156 160 Z" fill="#F4B2BC"/>
        <text x="140" y="295" font-size="14" font-weight="bold" text-anchor="middle" fill="#1E88E5">CHARACTER 03</text>
      </svg>
    `);

    const SAMPLE_PAIR_STANDING = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="380" height="480" viewBox="0 0 380 480">
        <circle cx="128" cy="105" r="42" fill="#F4B2BC"/>
        <path d="M80 165 L176 165 L192 420 L64 420 Z" fill="#FFF7F8"/>
        <circle cx="252" cy="112" r="40" fill="#E394A1"/>
        <path d="M206 170 L298 170 L314 420 L190 420 Z" fill="#FCE4E8"/>
        <text x="190" y="295" font-size="14" font-weight="bold" text-anchor="middle" fill="#C95B6E">PAIR STANDING</text>
      </svg>
    `);

    const DEFAULT_STANDINGS = [
      {
        id: 'st-solo-1',
        type: 'solo',
        name: '시온 (Sion)',
        image: SAMPLE_SOLO_STANDING_1,
        bio: '은빛 회중시계를 지닌 고요한 기록관.\n차분한 말투 뒤에 다정한 온기를 품고 있습니다.\nCoC 7판 주력 탐색자입니다.',
        books: [
          { id: 'sb-1', title: '로트카・볼테라의 사랑의 방정식', tag: '생환', color: '#F4B2BC', memo: '온실의 마지막 페이지를 함께 완성하고 무사히 귀환했습니다.' },
          { id: 'sb-2', title: '별빛이 내리는 도서관', tag: 'END A', color: '#E2D1F9', memo: '잊혀진 기억의 책을 복원한 세션.' }
        ],
        comments: [
          { id: 'scmt-1', author: '방문자', isMember: false, text: '분위기와 색감이 정말 잘 어울리는 탐색자예요.', replies: [] }
        ]
      },
      {
        id: 'st-solo-2',
        type: 'solo',
        name: '연화 (Yeonhwa)',
        image: SAMPLE_SOLO_STANDING_2,
        bio: '붉은 동백 머리핀을 꽂은 온실의 정원사.\n봄바람처럼 부드럽지만 결정적인 순간에 강단 있습니다.\n식물학과 응급처치에 능숙합니다.',
        books: [
          { id: 'sb-3', title: '벚꽃 흩날리는 정원의 약속', tag: '완전 생환', color: '#FAD2E1', memo: '온실의 열쇠를 지켜낸 첫 번째 캠페인 기록.' }
        ],
        comments: []
      },
      {
        id: 'st-solo-3',
        type: 'solo',
        name: '카구라 (Kagura)',
        image: SAMPLE_SOLO_STANDING_3,
        bio: '밤의 연옥을 거니는 태엽 시계공.\n과거와 현재의 경계에서 진실을 추적합니다.\n냉철한 추리력과 관찰안을 지녔습니다.',
        books: [
          { id: 'sb-4', title: 'プルガトリウムの夜', tag: 'END 1', color: '#CDE4F7', memo: '되감긴 시계바늘 끝에서 새벽을 맞이한 기록.' }
        ],
        comments: []
      },
      {
        id: 'st-pair-1',
        type: 'pair',
        name: '시온 & 연화 페어',
        image: SAMPLE_PAIR_STANDING,
        bio: '온실과 서고를 오가는 2인 페어.\n서로의 빈자리를 채워주며 여러 시나리오를 함께 걸어왔습니다.\n연분홍 리본과 은빛 열쇠가 상징입니다.',
        books: [
          { id: 'sb-5', title: '로트카・볼테라의 사랑의 방정식', tag: '페어 생환', color: '#FAD2E1', memo: '두 탐색자의 서사가 가장 깊게 맞닿았던 대표 페어 세션.' }
        ],
        comments: []
      }
    ];

    let standings = [];
    let currentStandingSubType = 'solo';
    let currentStandingId = 'st-solo-1';
    let selectedStandingBookId = null;
    const standingReplyState = { replyTargetId: null };

    function getFilteredStandings() {
      return standings.filter(s => s.type === currentStandingSubType);
    }

    function getCurrentStanding() {
      const list = getFilteredStandings();
      if (!list.length) return null;
      return list.find(s => s.id === currentStandingId) || list[0];
    }

    function switchStandingSubType(type) {
      currentStandingSubType = type;
      document.getElementById('subtab-solo-btn').classList.toggle('retro-btn-active', type === 'solo');
      document.getElementById('subtab-pair-btn').classList.toggle('retro-btn-active', type === 'pair');
      const list = getFilteredStandings();
      currentStandingId = list.length ? list[0].id : null;
      selectedStandingBookId = null;
      standingReplyState.replyTargetId = null;
      renderStandingSection('pop');
    }

    function cycleStanding(dir) {
      const list = getFilteredStandings();
      if (list.length <= 1) return;
      const idx = list.findIndex(s => s.id === currentStandingId);
      const nextIdx = (idx + dir + list.length) % list.length;
      currentStandingId = list[nextIdx].id;
      selectedStandingBookId = null;
      standingReplyState.replyTargetId = null;
      renderStandingSection(dir > 0 ? 'next' : 'prev');
    }

    function selectStandingByIndex(idx) {
      const list = getFilteredStandings();
      if (!list[idx]) return;
      const curIdx = list.findIndex(s => s.id === currentStandingId);
      if (curIdx === idx) return;
      currentStandingId = list[idx].id;
      selectedStandingBookId = null;
      standingReplyState.replyTargetId = null;
      renderStandingSection(idx > curIdx ? 'next' : 'prev');
    }

    function renderStandingSection(animDir = 'none') {
      const list = getFilteredStandings();
      const emptyEl = document.getElementById('standing-empty-msg');
      const contentEl = document.getElementById('standing-active-content');

      if (!list.length) {
        emptyEl.style.display = 'block';
        contentEl.style.display = 'none';
        return;
      }

      emptyEl.style.display = 'none';
      contentEl.style.display = '';

      const curIdx = Math.max(0, list.findIndex(s => s.id === currentStandingId));
      const st = list[curIdx];
      currentStandingId = st.id;

      const prevSlot = document.getElementById('standing-prev-slot');
      const nextSlot = document.getElementById('standing-next-slot');
      const centerSlot = document.getElementById('standing-center-slot');

      if (list.length >= 2) {
        const prevIdx = (curIdx - 1 + list.length) % list.length;
        const nextIdx = (curIdx + 1) % list.length;
        prevSlot.classList.remove('is-empty');
        nextSlot.classList.remove('is-empty');
        document.getElementById('standing-prev-img').src = list[prevIdx].image;
        document.getElementById('standing-next-img').src = list[nextIdx].image;
      } else {
        prevSlot.classList.add('is-empty');
        nextSlot.classList.add('is-empty');
      }

      document.getElementById('standing-center-img').src = st.image;
      centerSlot.classList.remove('anim-next', 'anim-prev', 'anim-pop');
      if (animDir !== 'none') {
        void centerSlot.offsetWidth;
        centerSlot.classList.add(animDir === 'next' ? 'anim-next' : animDir === 'prev' ? 'anim-prev' : 'anim-pop');
      }

      const dotsBar = document.getElementById('standing-dots-bar');
      dotsBar.innerHTML = '';
      list.forEach((item, i) => {
        const dot = document.createElement('button');
        dot.type = 'button';
        dot.className = `standing-dot ${i === curIdx ? 'active' : ''}`;
        dot.title = item.name;
        dot.addEventListener('click', () => selectStandingByIndex(i));
        dotsBar.appendChild(dot);
      });

      document.getElementById('standing-viewer-name-text').textContent = st.name;
      document.getElementById('standing-viewer-bio-text').textContent = st.bio || '등록된 세줄 소개가 없습니다.';

      document.getElementById('standing-type-badge').textContent = st.type === 'solo' ? 'SOLO CHARACTER' : 'PAIR STANDING';
      document.getElementById('standing-detail-name').value = st.name;
      document.getElementById('standing-detail-bio').value = st.bio || '';

      document.getElementById('standing-book-count').textContent = st.books.length;
      const shelfRow = document.getElementById('standing-bookshelf-row');
      shelfRow.innerHTML = '';

      st.books.forEach(bk => {
        const spine = document.createElement('div');
        spine.className = 'book-spine';
        spine.style.height = '130px';
        spine.style.width = '50px';
        const bg = bk.color || '#F4B2BC';
        spine.style.backgroundColor = bg;
        spine.style.color = getContrastColor(bg);
        if (bk.id === selectedStandingBookId) {
          spine.style.transform = 'translateY(-10px)';
          spine.style.boxShadow = '0 6px 14px rgba(201,91,110,0.34)';
        }

        spine.innerHTML = `
          <div class="book-spine-band"></div>
          <div class="book-spine-title" style="max-height:82px; font-size:11px; color:${getContrastColor(bg)};">${escapeHtml(bk.title)}</div>
          <div class="book-spine-tag">${escapeHtml(bk.tag || '기록')}</div>
        `;
        spine.addEventListener('click', () => {
          selectedStandingBookId = bk.id;
          renderStandingSection('none');
        });
        shelfRow.appendChild(spine);
      });

      if (isEditorMode) {
        const addSlot = document.createElement('div');
        addSlot.className = 'add-book-slot';
        addSlot.style.height = '122px';
        addSlot.style.width = '48px';
        addSlot.innerHTML = `<span style="font-size:16px;">+</span><span>추가</span>`;
        addSlot.addEventListener('click', openStandingBookModal);
        shelfRow.appendChild(addSlot);
      }

      const memoCard = document.getElementById('standing-book-memo-card');
      const selBook = st.books.find(b => b.id === selectedStandingBookId) || st.books[0];
      if (selBook) {
        selectedStandingBookId = selBook.id;
        memoCard.style.display = 'block';
        document.getElementById('st-selected-book-tag').textContent = selBook.tag || '시나리오';
        document.getElementById('st-selected-book-title').textContent = selBook.title;
        document.getElementById('st-selected-book-memo').textContent = selBook.memo || '작성된 메모가 없습니다.';
      } else {
        memoCard.style.display = 'none';
      }

      st.comments = normalizeComments(st.comments);
      document.getElementById('standing-cmt-count').textContent = countTotalComments(st.comments);
      updateAllAuthorHints();
      renderCommentThreadUI(
        document.getElementById('standing-thread-list'),
        st.comments,
        standingReplyState,
        () => {
          scheduleServerSave();
          renderStandingSection('none');
        }
      );
    }

    document.getElementById('standing-comment-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const st = getCurrentStanding();
      if (!st) return;
      const inputEl = document.getElementById('standing-comment-input');
      const text = inputEl.value.trim();
      if (!text) return;

      st.comments = normalizeComments(st.comments);
      st.comments.push({
        id: `scmt-${Date.now()}`,
        author: currentUser ? currentUser.nickname : '방문자',
        isMember: Boolean(currentUser),
        text,
        replies: []
      });
      inputEl.value = '';
      scheduleServerSave();
      renderStandingSection('none');
      showToast('스탠딩에 댓글이 등록되었습니다.');
    });

    document.getElementById('standing-detail-name').addEventListener('input', (e) => {
      if (!isEditorMode) return;
      const st = getCurrentStanding();
      if (st) {
        st.name = e.target.value;
        document.getElementById('standing-viewer-name-text').textContent = st.name;
        scheduleServerSave();
      }
    });
    document.getElementById('standing-detail-bio').addEventListener('input', (e) => {
      if (!isEditorMode) return;
      const st = getCurrentStanding();
      if (st) {
        st.bio = e.target.value;
        document.getElementById('standing-viewer-bio-text').textContent = st.bio;
        scheduleServerSave();
      }
    });

    document.getElementById('standing-center-slot').addEventListener('click', () => {
      if (!isEditorMode) return;
      document.getElementById('standing-replace-img-input').click();
    });
    document.getElementById('standing-replace-img-input').addEventListener('change', async (e) => {
      if (!isEditorMode) return;
      const file = e.target.files && e.target.files[0];
      const st = getCurrentStanding();
      if (!file || !st) return;
      try {
        st.image = await processImageFile(file, 760, 0.92);
        scheduleServerSave();
        renderStandingSection('pop');
        showToast('스탠딩 이미지가 교체되었습니다.');
      } catch (err) {
        showToast('이미지 처리에 실패했습니다.');
      } finally {
        e.target.value = '';
      }
    });

    function openStandingModal() {
      if (!isEditorMode) return;
      document.getElementById('standing-form').reset();
      document.getElementById('standing-type-select').value = currentStandingSubType;
      document.getElementById('standing-modal').classList.add('open');
    }
    function closeStandingModal() {
      document.getElementById('standing-modal').classList.remove('open');
    }

    document.getElementById('standing-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const type = document.getElementById('standing-type-select').value;
      const name = document.getElementById('standing-name-input').value.trim();
      const bio = document.getElementById('standing-bio-input').value.trim();
      const file = document.getElementById('standing-image-input').files[0];

      let imgUrl = type === 'solo' ? SAMPLE_SOLO_STANDING_1 : SAMPLE_PAIR_STANDING;
      if (file) {
        imgUrl = await processImageFile(file, 760, 0.92);
      }

      const newSt = {
        id: `st-${Date.now()}`,
        type,
        name,
        image: imgUrl,
        bio,
        books: [],
        comments: []
      };
      standings.push(newSt);
      currentStandingSubType = type;
      currentStandingId = newSt.id;
      selectedStandingBookId = null;

      scheduleServerSave();
      closeStandingModal();
      switchStandingSubType(type);
      showToast(`'${name}' 스탠딩이 등록되었습니다.`);
    });

    function deleteCurrentStanding() {
      if (!isEditorMode) return;
      const st = getCurrentStanding();
      if (!st) return;
      standings = standings.filter(s => s.id !== st.id);
      const rem = getFilteredStandings();
      currentStandingId = rem.length ? rem[0].id : null;
      selectedStandingBookId = null;
      scheduleServerSave();
      renderStandingSection('pop');
      showToast('스탠딩을 삭제했습니다.');
    }

    function openStandingBookModal() {
      if (!isEditorMode) return;
      if (!getCurrentStanding()) return;
      document.getElementById('standing-book-form').reset();
      document.getElementById('st-book-color').value = '#F4B2BC';
      document.getElementById('standing-book-modal').classList.add('open');
    }
    function closeStandingBookModal() {
      document.getElementById('standing-book-modal').classList.remove('open');
    }

    document.getElementById('standing-book-form').addEventListener('submit', (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const st = getCurrentStanding();
      if (!st) return;
      const newBk = {
        id: `sb-${Date.now()}`,
        title: document.getElementById('st-book-title').value.trim(),
        tag: document.getElementById('st-book-tag').value.trim() || '시나리오',
        color: document.getElementById('st-book-color').value,
        memo: document.getElementById('st-book-memo').value.trim()
      };
      st.books.push(newBk);
      selectedStandingBookId = newBk.id;
      scheduleServerSave();
      closeStandingBookModal();
      renderStandingSection('none');
      showToast('시나리오 책이 추가되었습니다.');
    });

    function deleteSelectedStandingBook() {
      if (!isEditorMode) return;
      const st = getCurrentStanding();
      if (!st || !selectedStandingBookId) return;
      st.books = st.books.filter(b => b.id !== selectedStandingBookId);
      selectedStandingBookId = st.books.length ? st.books[0].id : null;
      scheduleServerSave();
      renderStandingSection('none');
      showToast('시나리오 책을 삭제했습니다.');
    }

    // =====================================================================
    // 9. 갤러리 카테고리 (드래그 앤 드롭 다중 이미지 업로드 지원)
    // =====================================================================
    const SAMPLE_GALLERY_1 = "data:image/svg+xml;utf8," + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" width="400" height="400" viewBox="0 0 400 400">
        <rect width="400" height="400" fill="#FCE4E8"/>
        <circle cx="200" cy="175" r="78" fill="#FFFFFF" stroke="#E394A1" stroke-width="5"/>
        <polygon points="200,126 212,158 246,158 218,178 228,210 200,190 172,210 182,178 154,158 188,158" fill="#F4B2BC"/>
        <text x="200" y="305" font-size="18" font-weight="bold" text-anchor="middle" fill="#C95B6E">SESSION ILLUSTRATION</text>
      </svg>
    `);

    const DEFAULT_GALLERY_ITEMS = [
      {
        id: 'gal-1',
        image: SAMPLE_GALLERY_1,
        caption: '첫 번째 캠페인 완주 기념으로 남긴 연분홍 테마 일러스트입니다.\n따뜻했던 온실의 기억을 담았습니다.',
        comments: [
          { id: 'gcmt-1', author: '서고 관리자', isMember: true, text: '파스텔 톤 분위기가 포근하게 잘 담겼습니다.', replies: [] }
        ]
      }
    ];

    let galleryItems = [];
    let currentLightboxId = null;
    const galleryReplyState = { replyTargetId: null };

    async function addGalleryImagesFromFiles(files, caption = '') {
      if (!isEditorMode) return;
      const imageFiles = Array.from(files).filter(f => f.type.startsWith('image/'));
      if (!imageFiles.length) return;

      for (const f of imageFiles) {
        const dataUrl = await processImageFile(f, 840, 0.88);
        galleryItems.unshift({
          id: `gal-${Date.now()}-${Math.random().toString(36).slice(2, 5)}`,
          image: dataUrl,
          caption: caption || f.name.replace(/\.[^/.]+$/, '')
        });
      }
      scheduleServerSave();
      renderGallerySection();
      showToast(`${imageFiles.length}장의 사진이 갤러리에 추가되었습니다.`);
    }

    function renderGallerySection() {
      document.getElementById('gallery-count').textContent = galleryItems.length;
      const grid = document.getElementById('gallery-grid');
      grid.innerHTML = '';

      if (!galleryItems.length) {
        grid.innerHTML = `<div style="grid-column:1/-1; text-align:center; padding:42px; color:#7E565E;">등록된 사진이 없습니다.</div>`;
        return;
      }

      galleryItems.forEach(item => {
        item.comments = normalizeComments(item.comments);
        const totalCmt = countTotalComments(item.comments);

        const card = document.createElement('div');
        card.className = 'gallery-card';
        card.innerHTML = `
          <div class="gallery-thumb-wrap">
            <img src="${item.image}" alt="Gallery Photo" />
          </div>
          <div class="gallery-card-footer">
            <div class="gallery-caption">${escapeHtml(item.caption || '등록된 캡션이 없습니다.')}</div>
            <div style="display:flex; justify-content:flex-end;">
              <span class="badge-pill" style="font-size:10px; padding:1px 8px;">댓글 ${totalCmt}</span>
            </div>
          </div>
        `;
        card.addEventListener('click', () => openGalleryLightbox(item.id));
        grid.appendChild(card);
      });
    }

    function openGalleryAddModal() {
      if (!isEditorMode) return;
      document.getElementById('gallery-add-form').reset();
      document.getElementById('gallery-add-modal').classList.add('open');
    }
    function closeGalleryAddModal() {
      document.getElementById('gallery-add-modal').classList.remove('open');
    }

    document.getElementById('gallery-add-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!isEditorMode) return;
      const files = Array.from(document.getElementById('gallery-file-input').files || []);
      const caption = document.getElementById('gallery-caption-input').value.trim();
      if (!files.length) return;

      await addGalleryImagesFromFiles(files, caption);
      closeGalleryAddModal();
    });

    function openGalleryLightbox(itemId) {
      const item = galleryItems.find(g => g.id === itemId);
      if (!item) return;
      currentLightboxId = itemId;
      galleryReplyState.replyTargetId = null;

      document.getElementById('lightbox-img').src = item.image;
      document.getElementById('lightbox-caption-readonly').textContent = item.caption || '등록된 글이 없습니다.';
      document.getElementById('lightbox-caption-edit').value = item.caption || '';

      renderLightboxComments();
      document.getElementById('gallery-lightbox-modal').classList.add('open');
    }

    function renderLightboxComments() {
      const item = galleryItems.find(g => g.id === currentLightboxId);
      if (!item) return;
      item.comments = normalizeComments(item.comments);
      document.getElementById('gallery-cmt-count').textContent = countTotalComments(item.comments);
      updateAllAuthorHints();

      renderCommentThreadUI(
        document.getElementById('gallery-thread-list'),
        item.comments,
        galleryReplyState,
        () => {
          scheduleServerSave();
          renderLightboxComments();
          renderGallerySection();
        }
      );
    }

    document.getElementById('gallery-comment-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const item = galleryItems.find(g => g.id === currentLightboxId);
      if (!item) return;
      const inputEl = document.getElementById('gallery-comment-input');
      const text = inputEl.value.trim();
      if (!text) return;

      item.comments = normalizeComments(item.comments);
      item.comments.push({
        id: `gcmt-${Date.now()}`,
        author: currentUser ? currentUser.nickname : '방문자',
        isMember: Boolean(currentUser),
        text,
        replies: []
      });
      inputEl.value = '';
      scheduleServerSave();
      renderLightboxComments();
      renderGallerySection();
      showToast('갤러리 댓글이 등록되었습니다.');
    });

    function closeGalleryLightbox() {
      document.getElementById('gallery-lightbox-modal').classList.remove('open');
      currentLightboxId = null;
      galleryReplyState.replyTargetId = null;
    }

    function saveLightboxCaption() {
      if (!isEditorMode) return;
      const item = galleryItems.find(g => g.id === currentLightboxId);
      if (!item) return;
      item.caption = document.getElementById('lightbox-caption-edit').value.trim();
      document.getElementById('lightbox-caption-readonly').textContent = item.caption || '등록된 글이 없습니다.';
      scheduleServerSave();
      renderGallerySection();
      showToast('사진 글이 저장되었습니다.');
    }

    function deleteCurrentGalleryItem() {
      if (!isEditorMode) return;
      if (!currentLightboxId) return;
      galleryItems = galleryItems.filter(g => g.id !== currentLightboxId);
      scheduleServerSave();
      closeGalleryLightbox();
      renderGallerySection();
      showToast('갤러리 사진을 삭제했습니다.');
    }

    // =====================================================================
    // 10. 전역 파일 드래그 앤 드롭 핸들러 (로그 HTML / 갤러리 이미지 / 편집모드 PNG 스티커)
    // =====================================================================
    (function setupGlobalDragAndDrop() {
      const overlay = document.getElementById('global-drop-overlay');
      const titleEl = document.getElementById('drop-overlay-title');
      const descEl = document.getElementById('drop-overlay-desc');
      let dragDepth = 0;

      function hasFiles(e) {
        return e.dataTransfer && Array.from(e.dataTransfer.types || []).includes('Files');
      }

      function updateOverlayMessage() {
        if (activeScreenContext === 'gallery') {
          titleEl.textContent = '갤러리에 사진 추가하기';
          descEl.textContent = isEditorMode
            ? '이미지 파일을 놓으면 갤러리에 즉시 업로드됩니다.'
            : '편집 모드(편집 모드 ON)를 켠 뒤 이미지를 끌어다 놓아 주세요.';
        } else if (activeScreenContext === 'trpg_shelf') {
          titleEl.textContent = 'TRPG 로그(.html) 또는 PNG 스티커 추가';
          descEl.textContent = isEditorMode
            ? '코코포리아 .html 파일은 책 추가 모달로, .png 파일은 스티커로 부착됩니다.'
            : '편집 모드(편집 모드 ON)를 켠 뒤 파일을 끌어다 놓아 주세요.';
        } else {
          titleEl.textContent = isEditorMode
            ? '현재 화면에 투명 PNG 스티커 붙이기'
            : '편집 모드(편집 모드 ON)에서 파일 드래그 추가 가능';
          descEl.textContent = '코코포리아 .html 로그 파일, 갤러리 이미지, 또는 .png 스티커 파일을 끌어다 놓으세요.';
        }
      }

      window.addEventListener('dragenter', (e) => {
        if (!hasFiles(e)) return;
        e.preventDefault();
        dragDepth += 1;
        updateOverlayMessage();
        overlay.classList.add('active');
      });

      window.addEventListener('dragover', (e) => {
        if (!hasFiles(e)) return;
        e.preventDefault();
      });

      window.addEventListener('dragleave', (e) => {
        if (!hasFiles(e)) return;
        dragDepth = Math.max(0, dragDepth - 1);
        if (dragDepth === 0) overlay.classList.remove('active');
      });

      window.addEventListener('drop', async (e) => {
        if (!hasFiles(e)) return;
        e.preventDefault();
        dragDepth = 0;
        overlay.classList.remove('active');

        const files = Array.from(e.dataTransfer.files || []);
        if (!files.length) return;

        if (!isEditorMode) {
          showToast('편집 모드 ON 상태에서 파일을 끌어다 놓아 추가할 수 있습니다.');
          return;
        }

        const htmlFile = files.find(f => /\.html?$/i.test(f.name) || f.type === 'text/html');
        if (htmlFile) {
          if (activeScreenContext !== 'trpg_shelf' && !activeScreenContext.startsWith('trpg_reader')) {
            openSubCategory('trpg');
          }
          if (isTrpgReaderOpen) {
            backToTrpgBookshelf();
          }
          openTrpgBookModal(htmlFile);
          showToast(`'${htmlFile.name}' 로그 파일이 인식되었습니다. 책 정보를 입력해 주세요.`);
          return;
        }

        const imageFiles = files.filter(f => f.type.startsWith('image/'));
        if (imageFiles.length > 0) {
          if (activeScreenContext === 'gallery') {
            await addGalleryImagesFromFiles(imageFiles);
            return;
          }
          const pngFiles = imageFiles.filter(f => f.type === 'image/png' || f.name.toLowerCase().endsWith('.png'));
          if (pngFiles.length > 0) {
            for (const pf of pngFiles) {
              await addPngStickerFromFile(pf, e.clientX, e.clientY);
            }
          } else {
            openSubCategory('gallery');
            await addGalleryImagesFromFiles(imageFiles);
          }
        }
      });
    })();

    // =====================================================================
    // 11. 초기 부팅 & IndexedDB 서버 상태 복원
    // =====================================================================
    async function applyArchiveSnapshot(data) {
      if (data && data.homeGate) {
        document.getElementById('gate-avatar-img').src = data.homeGate.avatar || DEFAULT_GATE_AVATAR_PNG;
        document.getElementById('gate-title-text').textContent = data.homeGate.title || 'PASTEL ARCHIVE';
        document.getElementById('gate-subtitle-text').textContent = data.homeGate.subtitle || 'TRPG LOG / CHARACTER STANDING / GALLERY';
      } else {
        document.getElementById('gate-avatar-img').src = DEFAULT_GATE_AVATAR_PNG;
      }

      if (data && Array.isArray(data.calendarEvents) && data.calendarEvents.length) {
        calendarEvents = data.calendarEvents;
      } else {
        calendarEvents = JSON.parse(JSON.stringify(DEFAULT_CALENDAR_EVENTS));
      }

      if (data && Array.isArray(data.trpgBooks) && data.trpgBooks.length) {
        trpgBooks = data.trpgBooks;
      } else {
        trpgBooks = JSON.parse(JSON.stringify(DEFAULT_TRPG_BOOKS));
      }
      currentTrpgBookId = trpgBooks[0].id;

      if (data && Array.isArray(data.standings) && data.standings.length) {
        standings = data.standings;
      } else {
        standings = JSON.parse(JSON.stringify(DEFAULT_STANDINGS));
      }
      currentStandingId = standings[0].id;

      if (data && Array.isArray(data.galleryItems)) {
        galleryItems = data.galleryItems;
      } else {
        galleryItems = JSON.parse(JSON.stringify(DEFAULT_GALLERY_ITEMS));
      }

      if (data && Array.isArray(data.globalStickers)) {
        globalStickers = data.globalStickers;
      }

      if (data && Array.isArray(data.bgmTracks) && data.bgmTracks.length) {
        tracks = data.bgmTracks;
      }
    }

    async function bootstrapApp() {
      initSpineColorPresets();
      initCalColorPresets();

      const today = getTodayDateParts();
      calViewYear = today.year;
      calViewMonth = today.month;
      calSelectedDate = today.key;

      let loadedSnapshot = null;
      try {
        loadedSnapshot = await dbGet('main_archive_state');
      } catch (err) {
        console.warn('IndexedDB load warning:', err);
      }

      await applyArchiveSnapshot(loadedSnapshot);

      initDefaultTracksIfEmpty();
      loadAuthState();
      renderMiniCalendar();
      renderTrpgBookshelf();
      renderStandingSection('none');
      renderGallerySection();
      renderGlobalStickers();

      if (!loadedSnapshot) {
        scheduleServerSave(true);
      } else {
        const cfg = getRemoteServerConfig();
        setSyncStatusUi('ok', cfg.endpoint ? '원격 서버 연동됨' : '서버 저장됨');
      }
    }

    bootstrapApp();
  </script>
</body>
</html>
