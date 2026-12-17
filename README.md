<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>영어 읽기 & 발음 연습장</title>
  <!-- Tailwind CSS (UI 스타일링 전용) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    /* 깔끔하고 가독성 높은 기본 폰트 설정 (외부 폰트 로딩 지연 없이 즉시 렌더링) */
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
      background-color: #f8fafc;
      background-image: radial-gradient(#e0f2fe 1px, transparent 1px), radial-gradient(#fef3c7 1px, #f8fafc 1px);
      background-size: 28px 28px;
      background-position: 0 0, 14px 14px;
    }
    .font-en {
      font-family: "Nunito", "Segoe UI", "Helvetica Neue", Arial, sans-serif;
    }
    /* 단어 칩 터치 효과 */
    .word-chip {
      transition: transform 0.12s ease, background-color 0.12s ease, box-shadow 0.12s ease;
      -webkit-tap-highlight-color: transparent;
    }
    .word-chip:active {
      transform: scale(0.94);
    }
    .word-chip.active {
      background-color: #0ea5e9 !important;
      color: #ffffff !important;
      border-color: #0284c7 !important;
      transform: scale(1.06);
      box-shadow: 0 4px 12px rgba(14, 165, 233, 0.35);
    }
    /* 녹음 중 깜빡임 애니메이션 */
    @keyframes rec-pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(1.2); }
    }
    .rec-dot {
      animation: rec-pulse 1s infinite;
    }
    /* 인쇄 친화 스타일 */
    @media print {
      body { background: #ffffff !important; }
      header, .no-print { display: none !important; }
    }
  </style>
</head>
<body class="text-slate-800 pb-12 min-h-screen">

  <!-- 상단 헤더 -->
  <header class="bg-white/95 border-b border-sky-100 sticky top-0 z-30 shadow-sm">
    <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-2.5">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-sky-400 to-indigo-500 flex items-center justify-center text-white text-xl shadow-sm shrink-0">
          📖
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-tight">
            영어 읽기 & 발음 연습장
          </h1>
          <p class="text-xs text-slate-500 font-medium">
            사진 찍고 · 원어민 듣고 · 따라 읽으며 녹음해요
          </p>
        </div>
      </div>

      <span class="hidden sm:inline-flex items-center gap-1 text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1 rounded-full">
        <span>✓</span> 100% 무료
      </span>
    </div>
  </header>

  <!-- 메인 콘텐츠 -->
  <main class="max-w-3xl mx-auto px-4 pt-4 space-y-5">

    <!-- 비침습적 환경 안내 배너 -->
    <div class="no-print bg-amber-50/90 border border-amber-200 rounded-2xl px-4 py-2.5 text-xs sm:text-sm text-amber-900 flex items-start gap-2 shadow-sm">
      <span class="text-base leading-none mt-0.5">💡</span>
      <p class="leading-snug">
        미리보기 창에서 카메라나 마이크가 차단된다면, 이 <strong>HTML 파일을 다운로드</strong>해
        <strong>Chrome · Samsung Internet · Safari</strong>에서 직접 열어주세요. 모든 기능이 정상 작동합니다.
      </p>
    </div>

    <!-- ===================================== -->
    <!-- 1단계: 사진 찍기 / 불러오기 -->
    <!-- ===================================== -->
    <section class="bg-white rounded-3xl border border-sky-200/80 shadow-sm overflow-hidden">
      <div class="bg-sky-50/80 px-5 py-3 border-b border-sky-100 flex items-center justify-between flex-wrap gap-2">
        <div class="flex items-center gap-2">
          <span class="bg-sky-500 text-white text-xs font-extrabold px-2.5 py-1 rounded-full">1단계</span>
          <h2 class="text-base sm:text-lg font-extrabold text-slate-800">사진 찍기 / 불러오기</h2>
        </div>
        <button id="sampleBtn" type="button"
          class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 font-bold text-xs sm:text-sm px-3 py-1.5 rounded-xl transition active:scale-95">
          ✨ 샘플 문장 불러오기
        </button>
      </div>

      <div class="p-4 sm:p-5 space-y-4">
        <!-- 큰 터치 버튼 3종 -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <!-- 기본 카메라 앱 (후면 카메라 우선) -->
          <label class="cursor-pointer bg-sky-500 hover:bg-sky-600 text-white rounded-2xl p-4 flex items-center justify-center gap-2.5 shadow-sm transition active:scale-[0.98] min-h-[64px]">
            <input id="cameraInput" type="file" accept="image/*" capture="environment" class="hidden" />
            <span class="text-2xl">📷</span>
            <div class="text-left">
              <div class="font-extrabold text-sm sm:text-base leading-tight">카메라 찍기</div>
              <div class="text-[11px] text-sky-100">기기 카메라 열기</div>
            </div>
          </label>

          <!-- 갤러리 사진 선택 -->
          <label class="cursor-pointer bg-emerald-500 hover:bg-emerald-600 text-white rounded-2xl p-4 flex items-center justify-center gap-2.5 shadow-sm transition active:scale-[0.98] min-h-[64px]">
            <input id="galleryInput" type="file" accept="image/*" class="hidden" />
            <span class="text-2xl">🖼️</span>
            <div class="text-left">
              <div class="font-extrabold text-sm sm:text-base leading-tight">사진 불러오기</div>
              <div class="text-[11px] text-emerald-100">앨범에서 선택</div>
            </div>
          </label>

          <!-- 실시간 카메라 모달 -->
          <button id="liveCamBtn" type="button"
            class="bg-amber-400 hover:bg-amber-500 text-slate-900 rounded-2xl p-4 flex items-center justify-center gap-2.5 shadow-sm transition active:scale-[0.98] min-h-[64px]">
            <span class="text-2xl">📸</span>
            <div class="text-left">
              <div class="font-extrabold text-sm sm:text-base leading-tight">실시간 카메라</div>
              <div class="text-[11px] text-slate-800/80">화면 보며 촬영</div>
            </div>
          </button>
        </div>

        <!-- 카메라 오류 안내 (getUserMedia fallback) -->
        <div id="camFallbackBox" class="hidden bg-rose-50 border border-rose-200 rounded-2xl p-3.5 text-xs sm:text-sm text-rose-800">
          <strong>카메라를 열 수 없어요.</strong> 현재 미리보기 환경에서 차단되었거나 권한이 거부되었습니다.
          위 <strong>[사진 불러오기]</strong>를 이용하거나, HTML 파일을 기기에 저장해 브라우저에서 직접 열어주세요.
        </div>

        <!-- 이미지 자르기(Crop) & OCR 실행 영역 -->
        <div id="cropSection" class="hidden space-y-3 pt-1">
          <div class="flex items-center justify-between flex-wrap gap-2 text-xs sm:text-sm">
            <span class="font-bold text-slate-700">
              ✂️ 글자 부분만 손가락(마우스)으로 네모 드래그해 주세요!
            </span>
            <button id="clearImgBtn" type="button" class="text-xs font-bold text-slate-500 hover:text-rose-600 px-2 py-1 rounded-lg hover:bg-rose-50">
              사진 지우기 ✕
            </button>
          </div>

          <div class="bg-slate-900 rounded-2xl overflow-hidden flex items-center justify-center border border-slate-300 select-none touch-none">
            <canvas id="cropCanvas" class="max-w-full max-h-[340px] block cursor-crosshair touch-none"></canvas>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <button id="ocrCropBtn" type="button"
              class="bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-sm sm:text-base py-3.5 px-4 rounded-2xl shadow-sm transition active:scale-[0.98]">
              ✂️ 이 영역만 빠르게 인식
            </button>
            <button id="ocrFullBtn" type="button"
              class="bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-300 font-bold text-sm sm:text-base py-3.5 px-4 rounded-2xl transition active:scale-[0.98]">
              🖼️ 전체 인식
            </button>
          </div>

          <!-- OCR 진행률 & 경과 시간 -->
          <div id="ocrProgressBox" class="hidden bg-sky-50 border border-sky-200 rounded-2xl p-3.5 space-y-2">
            <div class="flex items-center justify-between text-xs sm:text-sm font-bold text-sky-900">
              <span id="ocrStatusText">인식 엔진을 불러오는 중...</span>
              <span id="ocrTimerText" class="tabular-nums">0.0초</span>
            </div>
            <div class="w-full h-3 bg-sky-200/70 rounded-full overflow-hidden">
              <div id="ocrBar" class="h-full bg-gradient-to-r from-sky-500 to-indigo-500 rounded-full transition-all duration-150" style="width: 0%;"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================== -->
    <!-- 2단계: 인식된 영어 듣기 -->
    <!-- ===================================== -->
    <section class="bg-white rounded-3xl border border-indigo-200/80 shadow-sm overflow-hidden">
      <div class="bg-indigo-50/80 px-5 py-3 border-b border-indigo-100 flex items-center justify-between flex-wrap gap-2">
        <div class="flex items-center gap-2">
          <span class="bg-indigo-500 text-white text-xs font-extrabold px-2.5 py-1 rounded-full">2단계</span>
          <h2 class="text-base sm:text-lg font-extrabold text-slate-800">인식된 영어 듣기</h2>
        </div>
        <button id="toggleEditBtn" type="button"
          class="text-xs sm:text-sm font-bold text-indigo-700 bg-white border border-indigo-200 hover:bg-indigo-50 px-3 py-1 rounded-xl transition">
          ✏️ 글자 직접 고치기
        </button>
      </div>

      <div class="p-4 sm:p-5 space-y-4">
        <!-- 속도 선택 버튼 -->
        <div class="flex flex-wrap items-center justify-between gap-2.5 bg-slate-50 border border-slate-200 rounded-2xl p-3">
          <div class="flex items-center gap-1.5 flex-wrap">
            <span class="text-xs sm:text-sm font-bold text-slate-600 mr-1">속도:</span>
            <button type="button" data-rate="0.7" class="rate-btn text-xs sm:text-sm font-bold px-3 py-2 rounded-xl border bg-white text-slate-700 border-slate-300">
              0.7x 천천히
            </button>
            <button type="button" data-rate="0.85" class="rate-btn text-xs sm:text-sm font-bold px-3 py-2 rounded-xl border bg-indigo-500 text-white border-indigo-600 shadow-sm">
              0.85x 보통느림
            </button>
            <button type="button" data-rate="1.0" class="rate-btn text-xs sm:text-sm font-bold px-3 py-2 rounded-xl border bg-white text-slate-700 border-slate-300">
              1.0x 보통
            </button>
          </div>
          <span id="voiceInfoLabel" class="text-[11px] font-medium text-slate-500">영어 음성 자동 선택</span>
        </div>

        <!-- 직접 입력/수정 박스 -->
        <div id="editBox" class="hidden space-y-2 bg-amber-50/70 border border-amber-200 rounded-2xl p-3.5">
          <textarea id="rawTextarea" rows="3"
            placeholder="영어 문장을 입력하거나 잘못 인식된 단어를 고쳐주세요."
            class="w-full font-en text-base p-3 rounded-xl border border-amber-300 bg-white focus:outline-none focus:ring-2 focus:ring-amber-400"></textarea>
          <div class="flex justify-end">
            <button id="applyTextBtn" type="button"
              class="bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm px-4 py-2 rounded-xl transition active:scale-95">
              ✅ 단어에 적용
            </button>
          </div>
        </div>

        <!-- 전체 듣기 / 멈추기 -->
        <div class="flex gap-2.5">
          <button id="readAllBtn" type="button"
            class="flex-1 bg-indigo-500 hover:bg-indigo-600 text-white font-extrabold text-base py-3.5 px-5 rounded-2xl shadow-sm transition active:scale-[0.98]">
            🔊 전체 문장 듣기
          </button>
          <button id="stopSpeakBtn" type="button"
            class="bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-base py-3.5 px-5 rounded-2xl transition active:scale-95">
            ⏹️ 멈춤
          </button>
        </div>

        <!-- 단어 칩 목록 -->
        <div class="space-y-2">
          <div class="flex items-center justify-between text-xs sm:text-sm">
            <span class="font-bold text-slate-600">👆 단어를 하나씩 눌러 발음을 들어보세요</span>
            <span id="wordCount" class="font-bold text-slate-500 bg-slate-100 px-2.5 py-0.5 rounded-full">0개</span>
          </div>
          <div id="wordChips"
            class="min-h-[96px] bg-slate-50 border-2 border-dashed border-slate-200 rounded-2xl p-3.5 flex flex-wrap gap-2 items-start content-start">
            <p class="text-sm text-slate-400 w-full text-center py-5">
              사진을 찍거나 위의 <strong>[✨ 샘플 문장 불러오기]</strong>를 눌러보세요!
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================== -->
    <!-- 3단계: 내 목소리 녹음 & 비교 -->
    <!-- ===================================== -->
    <section class="bg-white rounded-3xl border border-emerald-200/80 shadow-sm overflow-hidden">
      <div class="bg-emerald-50/80 px-5 py-3 border-b border-emerald-100 flex items-center justify-between flex-wrap gap-2">
        <div class="flex items-center gap-2">
          <span class="bg-emerald-500 text-white text-xs font-extrabold px-2.5 py-1 rounded-full">3단계</span>
          <h2 class="text-base sm:text-lg font-extrabold text-slate-800">내 목소리 녹음 & 비교</h2>
        </div>
        <span class="text-[11px] font-bold text-emerald-700">녹음은 기기 밖으로 전송되지 않아요</span>
      </div>

      <div class="p-4 sm:p-5 space-y-4">
        <!-- 현재 연습 중인 단어/문장 -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3 flex items-center justify-between gap-3">
          <div class="min-w-0">
            <div class="text-[11px] font-bold text-slate-500">따라 읽을 단어 / 문장</div>
            <div id="targetLabel" class="font-en text-sm sm:text-base font-extrabold text-slate-800 truncate">
              아직 선택된 문장이 없어요
            </div>
          </div>
          <button id="replayNativeBtn" type="button"
            class="shrink-0 bg-white hover:bg-sky-50 text-sky-700 border border-sky-200 font-bold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl transition active:scale-95">
            🔊 원어민 다시 듣기
          </button>
        </div>

        <!-- 큰 녹음 / 중지 버튼 -->
        <div class="flex gap-3">
          <button id="recordStartBtn" type="button"
            class="flex-1 bg-rose-500 hover:bg-rose-600 text-white font-extrabold text-base sm:text-lg py-4 rounded-2xl shadow-sm transition active:scale-[0.98] flex items-center justify-center gap-2">
            <span>🎤</span>
            <span>내 목소리 녹음하기</span>
          </button>
          <button id="recordStopBtn" type="button"
            class="flex-1 hidden bg-slate-800 hover:bg-slate-900 text-white font-extrabold text-base sm:text-lg py-4 rounded-2xl shadow-sm transition active:scale-[0.98] flex items-center justify-center gap-2.5">
            <span class="w-3 h-3 rounded-full bg-red-500 rec-dot"></span>
            <span>녹음 중지 (<span id="recTimer" class="tabular-nums">00:00</span>)</span>
          </button>
        </div>

        <!-- 녹음 재생 및 원어민 비교 영역 -->
        <div id="playbackBox" class="hidden bg-emerald-50/60 border border-emerald-200 rounded-2xl p-4 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-sm font-extrabold text-emerald-800">🎉 녹음 완료! 들어보고 비교해 보세요</span>
            <button id="clearRecBtn" type="button" class="text-xs font-bold text-slate-500 hover:text-rose-600">
              지우기 ✕
            </button>
          </div>
          <audio id="audioPlayer" controls class="w-full h-11 rounded-xl"></audio>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <button id="playMineBtn" type="button"
              class="bg-emerald-500 hover:bg-emerald-600 text-white font-bold text-sm sm:text-base py-3 rounded-xl transition active:scale-95">
              ▶️ 내 목소리 듣기
            </button>
            <button id="compareNativeBtn" type="button"
              class="bg-sky-500 hover:bg-sky-600 text-white font-bold text-sm sm:text-base py-3 rounded-xl transition active:scale-95">
              🔊 원어민 다시 듣기
            </button>
            <a id="downloadRecBtn" href="#" download="my-voice.webm"
              class="bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm sm:text-base py-3 rounded-xl transition active:scale-95 text-center">
              💾 녹음 저장
            </a>
          </div>
        </div>
      </div>
    </section>

    <footer class="text-center text-xs text-slate-400 pt-1">
      영어 읽기 & 발음 연습장 · 초등·중학생을 위한 100% 무료 학습 도구
    </footer>
  </main>

  <!-- 실시간 카메라 모달 -->
  <div id="liveCamModal" class="fixed inset-0 z-50 hidden bg-slate-950/90 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl overflow-hidden max-w-xl w-full shadow-2xl">
      <div class="bg-slate-900 text-white px-5 py-3 flex items-center justify-between">
        <span class="font-extrabold">📸 영어 책 촬영</span>
        <button id="closeCamModalBtn" type="button" class="text-2xl leading-none text-white/80 hover:text-white">&times;</button>
      </div>
      <div class="bg-black flex items-center justify-center min-h-[260px] max-h-[60vh] overflow-hidden relative">
        <video id="camVideo" autoplay playsinline muted class="w-full h-full object-contain"></video>
        <div class="pointer-events-none absolute inset-4 border-2 border-dashed border-amber-300/70 rounded-2xl"></div>
      </div>
      <div class="p-4 bg-slate-50 flex items-center justify-center gap-3">
        <button id="shutterBtn" type="button"
          class="bg-amber-400 hover:bg-amber-500 text-slate-900 font-extrabold px-7 py-3 rounded-full shadow transition active:scale-95">
          ⚪ 찰칵! 촬영하기
        </button>
        <button id="cancelCamBtn" type="button"
          class="bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold px-5 py-3 rounded-full transition">
          닫기
        </button>
      </div>
    </div>
  </div>

  <!-- 토스트 알림 (alert 대신 사용) -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden max-w-md w-[90%]">
    <div id="toastInner" class="bg-slate-800 text-white text-sm font-bold px-4 py-3 rounded-2xl shadow-lg text-center"></div>
  </div>

  <script>
    // =========================================================================
    // 공통 유틸 (토스트 알림)
    // =========================================================================
    const toast = document.getElementById('toast');
    const toastInner = document.getElementById('toastInner');
    let toastTimer = null;

    function showToast(msg, type = 'info') {
      toastInner.textContent = msg;
      toastInner.className = 'text-white text-sm font-bold px-4 py-3 rounded-2xl shadow-lg text-center ' +
        (type === 'error' ? 'bg-rose-600' : type === 'success' ? 'bg-emerald-600' : 'bg-slate-800');
      toast.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.add('hidden'), 3200);
    }

    // =========================================================================
    // 전역 상태
    // =========================================================================
    let currentText = '';
    let targetText = '';
    let speechRate = 0.85;
    let speakDelayTimer = null;

    // Tesseract 동적 로딩 상태 (초기 로딩 차단 Zero!)
    let tesseractScriptPromise = null;
    let tesseractWorker = null;
    let ocrTimerInterval = null;

    // 이미지 크롭 상태
    let loadedImg = null;
    let cropRect = null;
    let isDragging = false;
    let dragStart = { x: 0, y: 0 };

    // 카메라 & 녹음 상태
    let camStream = null;
    let mediaRecorder = null;
    let audioChunks = [];
    let recordedUrl = null;
    let recInterval = null;
    let recSeconds = 0;

    // DOM 참조
    const cameraInput = document.getElementById('cameraInput');
    const galleryInput = document.getElementById('galleryInput');
    const liveCamBtn = document.getElementById('liveCamBtn');
    const camFallbackBox = document.getElementById('camFallbackBox');
    const liveCamModal = document.getElementById('liveCamModal');
    const camVideo = document.getElementById('camVideo');
    const closeCamModalBtn = document.getElementById('closeCamModalBtn');
    const cancelCamBtn = document.getElementById('cancelCamBtn');
    const shutterBtn = document.getElementById('shutterBtn');

    const sampleBtn = document.getElementById('sampleBtn');
    const cropSection = document.getElementById('cropSection');
    const cropCanvas = document.getElementById('cropCanvas');
    const cropCtx = cropCanvas.getContext('2d');
    const clearImgBtn = document.getElementById('clearImgBtn');
    const ocrCropBtn = document.getElementById('ocrCropBtn');
    const ocrFullBtn = document.getElementById('ocrFullBtn');
    const ocrProgressBox = document.getElementById('ocrProgressBox');
    const ocrStatusText = document.getElementById('ocrStatusText');
    const ocrTimerText = document.getElementById('ocrTimerText');
    const ocrBar = document.getElementById('ocrBar');

    const toggleEditBtn = document.getElementById('toggleEditBtn');
    const editBox = document.getElementById('editBox');
    const rawTextarea = document.getElementById('rawTextarea');
    const applyTextBtn = document.getElementById('applyTextBtn');
    const readAllBtn = document.getElementById('readAllBtn');
    const stopSpeakBtn = document.getElementById('stopSpeakBtn');
    const wordChips = document.getElementById('wordChips');
    const wordCount = document.getElementById('wordCount');
    const rateButtons = document.querySelectorAll('.rate-btn');
    const voiceInfoLabel = document.getElementById('voiceInfoLabel');

    const targetLabel = document.getElementById('targetLabel');
    const replayNativeBtn = document.getElementById('replayNativeBtn');
    const recordStartBtn = document.getElementById('recordStartBtn');
    const recordStopBtn = document.getElementById('recordStopBtn');
    const recTimer = document.getElementById('recTimer');
    const playbackBox = document.getElementById('playbackBox');
    const audioPlayer = document.getElementById('audioPlayer');
    const playMineBtn = document.getElementById('playMineBtn');
    const compareNativeBtn = document.getElementById('compareNativeBtn');
    const downloadRecBtn = document.getElementById('downloadRecBtn');
    const clearRecBtn = document.getElementById('clearRecBtn');

    // =========================================================================
    // 1. Tesseract.js 동적 지연 로딩 (사용자가 인식을 누를 때만 1회 로드)
    // =========================================================================
    function loadTesseractScript() {
      if (window.Tesseract) return Promise.resolve();
      if (tesseractScriptPromise) return tesseractScriptPromise;

      tesseractScriptPromise = new Promise((resolve, reject) => {
        const script = document.createElement('script');
        script.src = 'https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js';
        script.async = true;
        script.onload = () => resolve();
        script.onerror = () => {
          tesseractScriptPromise = null;
          reject(new Error('Tesseract.js 스크립트를 불러오지 못했습니다.'));
        };
        document.body.appendChild(script);
      });
      return tesseractScriptPromise;
    }

    async function ensureWorker() {
      if (tesseractWorker) return tesseractWorker;
      ocrStatusText.textContent = '글자 인식 엔진 다운로드 중 (최초 1회)...';
      await loadTesseractScript();

      tesseractWorker = await window.Tesseract.createWorker('eng', 1, {
        langPath: 'https://tessdata.projectnaptha.com/4.0.0_fast',
        logger: (m) => {
          if (m.status === 'recognizing text' && typeof m.progress === 'number') {
            const pct = Math.min(99, Math.max(5, Math.round(m.progress * 100)));
            ocrBar.style.width = pct + '%';
            ocrStatusText.textContent = `글자 인식 중... (${pct}%)`;
          }
        }
      });
      await tesseractWorker.setParameters({
        tessedit_pageseg_mode: '6',
        preserve_interword_spaces: '1'
      });
      return tesseractWorker;
    }

    // =========================================================================
    // 2. 이미지 불러오기, Canvas 드래그 크롭, 그레이스케일 + 900px 전처리
    // =========================================================================
    function showImageInCropper(dataUrl) {
      const img = new Image();
      img.onload = () => {
        loadedImg = img;
        cropRect = null;
        camFallbackBox.classList.add('hidden');
        cropSection.classList.remove('hidden');
        renderCropCanvas();
        showToast('글자 부분만 네모 드래그한 뒤 [이 영역만 빠르게 인식]을 눌러보세요!');
      };
      img.src = dataUrl;
    }

    function renderCropCanvas() {
      if (!loadedImg) return;
      const maxDisplayW = 900;
      let cw = loadedImg.width;
      let ch = loadedImg.height;
      if (cw > maxDisplayW) {
        ch = Math.round((ch * maxDisplayW) / cw);
        cw = maxDisplayW;
      }
      cropCanvas.width = cw;
      cropCanvas.height = ch;

      cropCtx.drawImage(loadedImg, 0, 0, cw, ch);

      if (cropRect && cropRect.w > 8 && cropRect.h > 8) {
        cropCtx.fillStyle = 'rgba(15, 23, 42, 0.45)';
        cropCtx.fillRect(0, 0, cw, ch);

        cropCtx.save();
        cropCtx.beginPath();
        cropCtx.rect(cropRect.x, cropRect.y, cropRect.w, cropRect.h);
        cropCtx.clip();
        cropCtx.drawImage(loadedImg, 0, 0, cw, ch);
        cropCtx.restore();

        cropCtx.strokeStyle = '#38bdf8';
        cropCtx.lineWidth = 3;
        cropCtx.strokeRect(cropRect.x, cropRect.y, cropRect.w, cropRect.h);
      }
    }

    function getPointerPos(e) {
      const rect = cropCanvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return {
        x: Math.max(0, Math.min(cropCanvas.width, (clientX - rect.left) * (cropCanvas.width / rect.width))),
        y: Math.max(0, Math.min(cropCanvas.height, (clientY - rect.top) * (cropCanvas.height / rect.height)))
      };
    }

    function startDrag(e) {
      if (!loadedImg) return;
      e.preventDefault();
      isDragging = true;
      dragStart = getPointerPos(e);
      cropRect = { x: dragStart.x, y: dragStart.y, w: 0, h: 0 };
    }
    function moveDrag(e) {
      if (!isDragging) return;
      e.preventDefault();
      const pos = getPointerPos(e);
      cropRect = {
        x: Math.min(dragStart.x, pos.x),
        y: Math.min(dragStart.y, pos.y),
        w: Math.abs(pos.x - dragStart.x),
        h: Math.abs(pos.y - dragStart.y)
      };
      renderCropCanvas();
    }
    function endDrag() { isDragging = false; }

    cropCanvas.addEventListener('mousedown', startDrag);
    cropCanvas.addEventListener('mousemove', moveDrag);
    window.addEventListener('mouseup', endDrag);
    cropCanvas.addEventListener('touchstart', startDrag, { passive: false });
    cropCanvas.addEventListener('touchmove', moveDrag, { passive: false });
    window.addEventListener('touchend', endDrag);

    function preprocessToGrayscale(sourceCanvas, maxDim = 900) {
      let w = sourceCanvas.width;
      let h = sourceCanvas.height;
      const scale = Math.min(1, maxDim / Math.max(w, h));
      w = Math.max(1, Math.round(w * scale));
      h = Math.max(1, Math.round(h * scale));

      const out = document.createElement('canvas');
      out.width = w;
      out.height = h;
      const ctx = out.getContext('2d');
      ctx.drawImage(sourceCanvas, 0, 0, w, h);

      try {
        const imgData = ctx.getImageData(0, 0, w, h);
        const d = imgData.data;
        for (let i = 0; i < d.length; i += 4) {
          const gray = 0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2];
          const contrast = Math.max(0, Math.min(255, (gray - 128) * 1.35 + 128));
          d[i] = d[i + 1] = d[i + 2] = contrast;
        }
        ctx.putImageData(imgData, 0, 0);
      } catch (err) {
        console.warn('전처리 건너뜀:', err);
      }

      return new Promise((resolve) => {
        out.toBlob((blob) => resolve(blob || out.toDataURL('image/jpeg', 0.85)), 'image/jpeg', 0.85);
      });
    }

    async function runOCR(useCrop) {
      if (!loadedImg) return;

      const temp = document.createElement('canvas');
      if (useCrop && cropRect && cropRect.w > 10 && cropRect.h > 10) {
        const sx = cropRect.x * (loadedImg.width / cropCanvas.width);
        const sy = cropRect.y * (loadedImg.height / cropCanvas.height);
        const sw = cropRect.w * (loadedImg.width / cropCanvas.width);
        const sh = cropRect.h * (loadedImg.height / cropCanvas.height);
        temp.width = Math.max(1, Math.round(sw));
        temp.height = Math.max(1, Math.round(sh));
        temp.getContext('2d').drawImage(loadedImg, sx, sy, sw, sh, 0, 0, temp.width, temp.height);
      } else {
        temp.width = loadedImg.width;
        temp.height = loadedImg.height;
        temp.getContext('2d').drawImage(loadedImg, 0, 0);
      }

      ocrProgressBox.classList.remove('hidden');
      ocrBar.style.width = '8%';
      ocrStatusText.textContent = '이미지 준비 중...';
      const startTime = performance.now();
      ocrTimerText.textContent = '0.0초';

      clearInterval(ocrTimerInterval);
      ocrTimerInterval = setInterval(() => {
        ocrTimerText.textContent = ((performance.now() - startTime) / 1000).toFixed(1) + '초';
      }, 100);

      try {
        const processed = await preprocessToGrayscale(temp, 900);
        const worker = await ensureWorker();
        const { data } = await worker.recognize(processed);

        clearInterval(ocrTimerInterval);
        const elapsed = ((performance.now() - startTime) / 1000).toFixed(1);
        ocrBar.style.width = '100%';
        ocrStatusText.textContent = `인식 완료! (${elapsed}초)`;

        const cleaned = (data.text || '')
          .replace(/[^\x20-\x7E\n]/g, ' ')
          .replace(/\s+/g, ' ')
          .trim();

        if (!cleaned) {
          showToast('영어 글자를 찾지 못했어요. 글자만 크게 잘라 다시 시도해 주세요.', 'error');
          editBox.classList.remove('hidden');
        } else {
          applyEnglishText(cleaned);
          showToast(`${elapsed}초 만에 인식 완료! 단어를 눌러 들어보세요.`, 'success');
        }
      } catch (err) {
        clearInterval(ocrTimerInterval);
        console.error(err);
        ocrStatusText.textContent = '인식 실패';
        showToast('인터넷 연결을 확인하거나 [샘플 문장 불러오기] / [글자 직접 고치기]를 이용해 주세요.', 'error');
      }
    }

    ocrCropBtn.addEventListener('click', () => runOCR(true));
    ocrFullBtn.addEventListener('click', () => runOCR(false));

    function handleFileInput(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => showImageInCropper(ev.target.result);
      reader.readAsDataURL(file);
      e.target.value = '';
    }
    cameraInput.addEventListener('change', handleFileInput);
    galleryInput.addEventListener('change', handleFileInput);

    clearImgBtn.addEventListener('click', () => {
      loadedImg = null;
      cropRect = null;
      cropCtx.clearRect(0, 0, cropCanvas.width, cropCanvas.height);
      cropSection.classList.add('hidden');
      ocrProgressBox.classList.add('hidden');
      clearInterval(ocrTimerInterval);
    });

    // 실시간 카메라 모달 (getUserMedia fallback 포함)
    function closeLiveCamera() {
      if (camStream) {
        camStream.getTracks().forEach((t) => t.stop());
        camStream = null;
      }
      camVideo.srcObject = null;
      liveCamModal.classList.add('hidden');
    }

    liveCamBtn.addEventListener('click', async () => {
      camFallbackBox.classList.add('hidden');
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        camFallbackBox.classList.remove('hidden');
        return;
      }
      try {
        camStream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: 'environment' } },
          audio: false
        });
        camVideo.srcObject = camStream;
        liveCamModal.classList.remove('hidden');
      } catch (err) {
        console.warn('카메라 오류:', err);
        camFallbackBox.classList.remove('hidden');
      }
    });

    closeCamModalBtn.addEventListener('click', closeLiveCamera);
    cancelCamBtn.addEventListener('click', closeLiveCamera);

    shutterBtn.addEventListener('click', () => {
      if (!camVideo.videoWidth) return;
      const snap = document.createElement('canvas');
      snap.width = camVideo.videoWidth;
      snap.height = camVideo.videoHeight;
      snap.getContext('2d').drawImage(camVideo, 0, 0);
      const dataUrl = snap.toDataURL('image/jpeg', 0.9);
      closeLiveCamera();
      showImageInCropper(dataUrl);
    });

    // =========================================================================
    // 3. 텍스트 적용 & Web Speech API (0.7x / 0.85x / 1.0x, 80ms delay)
    // =========================================================================
    function applyEnglishText(text) {
      currentText = text.trim();
      targetText = currentText;
      rawTextarea.value = currentText;
      targetLabel.textContent = currentText || '아직 선택된 문장이 없어요';

      const words = currentText.split(/\s+/).filter(Boolean);
      wordCount.textContent = `${words.length}개`;
      wordChips.innerHTML = '';

      if (words.length === 0) {
        wordChips.innerHTML = `<p class="text-sm text-slate-400 w-full text-center py-5">인식된 단어가 없어요.</p>`;
        return;
      }

      words.forEach((word) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'word-chip font-en text-base sm:text-lg font-bold bg-white hover:bg-sky-50 text-slate-800 border-2 border-slate-200 px-3.5 py-2 rounded-2xl shadow-sm';
        btn.textContent = word;
        btn.addEventListener('click', () => {
          document.querySelectorAll('.word-chip.active').forEach((el) => el.classList.remove('active'));
          btn.classList.add('active');
          const cleanWord = word.replace(/^[^a-zA-Z0-9]+|[^a-zA-Z0-9']+$/g, '') || word;
          targetText = cleanWord;
          targetLabel.textContent = cleanWord;
          speak(cleanWord);
        });
        wordChips.appendChild(btn);
      });
    }

    function pickBestEnglishVoice() {
      if (!('speechSynthesis' in window)) return null;
      const voices = window.speechSynthesis.getVoices() || [];
      const enVoices = voices.filter((v) => v.lang && v.lang.toLowerCase().startsWith('en'));
      if (enVoices.length === 0) return null;

      enVoices.sort((a, b) => {
        const score = (v) => {
          const n = (v.name || '').toLowerCase();
          const l = (v.lang || '').toLowerCase();
          let s = 0;
          if (l === 'en-us') s += 10;
          if (l === 'en-gb') s += 8;
          if (n.includes('google us english') || n.includes('natural') || n.includes('samantha')) s += 12;
          return s;
        };
        return score(b) - score(a);
      });
      return enVoices[0];
    }

    function updateVoiceLabel() {
      const v = pickBestEnglishVoice();
      voiceInfoLabel.textContent = v ? `음성: ${v.name}` : '영어 음성 자동 선택';
    }

    if ('speechSynthesis' in window) {
      window.speechSynthesis.onvoiceschanged = updateVoiceLabel;
      updateVoiceLabel();
    }

    function speak(text) {
      if (!('speechSynthesis' in window)) {
        showToast('이 브라우저는 음성 듣기를 지원하지 않아요. Chrome/Safari에서 열어주세요.', 'error');
        return;
      }
      if (!text || !text.trim()) {
        showToast('먼저 사진을 찍거나 [샘플 문장 불러오기]를 눌러주세요.', 'error');
        return;
      }

      try {
        window.speechSynthesis.cancel();
        clearTimeout(speakDelayTimer);
        speakDelayTimer = setTimeout(() => {
          const utter = new SpeechSynthesisUtterance(text.trim());
          const voice = pickBestEnglishVoice();
          utter.lang = voice?.lang || 'en-US';
          if (voice) utter.voice = voice;
          utter.rate = speechRate;
          utter.pitch = 1.0;
          utter.onerror = (e) => {
            if (e.error !== 'interrupted' && e.error !== 'canceled') {
              showToast('음성 재생이 차단되었어요. 브라우저에서 직접 열어주세요.', 'error');
            }
          };
          window.speechSynthesis.speak(utter);
        }, 80);
      } catch (err) {
        console.error(err);
        showToast('음성 재생 중 오류가 발생했어요.', 'error');
      }
    }

    rateButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        speechRate = parseFloat(btn.dataset.rate);
        rateButtons.forEach((b) => {
          b.className = 'rate-btn text-xs sm:text-sm font-bold px-3 py-2 rounded-xl border bg-white text-slate-700 border-slate-300';
        });
        btn.className = 'rate-btn text-xs sm:text-sm font-bold px-3 py-2 rounded-xl border bg-indigo-500 text-white border-indigo-600 shadow-sm';
      });
    });

    sampleBtn.addEventListener('click', () => {
      const sample = 'Hello! I love reading English books every day. The happy dog ran to the sunny park.';
      applyEnglishText(sample);
      showToast('샘플 문장을 불러왔어요! 단어나 [전체 문장 듣기]를 눌러보세요.', 'success');
    });

    toggleEditBtn.addEventListener('click', () => editBox.classList.toggle('hidden'));
    applyTextBtn.addEventListener('click', () => {
      const val = rawTextarea.value.trim();
      if (!val) return showToast('영어 문장을 입력해 주세요.', 'error');
      applyEnglishText(val);
      editBox.classList.add('hidden');
      showToast('단어에 적용했어요!', 'success');
    });

    readAllBtn.addEventListener('click', () => {
      document.querySelectorAll('.word-chip.active').forEach((el) => el.classList.remove('active'));
      targetText = currentText;
      targetLabel.textContent = currentText || '아직 선택된 문장이 없어요';
      speak(currentText);
    });

    stopSpeakBtn.addEventListener('click', () => {
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      document.querySelectorAll('.word-chip.active').forEach((el) => el.classList.remove('active'));
    });

    replayNativeBtn.addEventListener('click', () => speak(targetText || currentText));

    // =========================================================================
    // 4. MediaRecorder API (Android webm / iPad mp4 자동 감지 + 저장 지원)
    // =========================================================================
    function formatSec(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function detectMimeType() {
      if (typeof MediaRecorder === 'undefined' || !MediaRecorder.isTypeSupported) return '';
      const types = ['audio/webm;codecs=opus', 'audio/webm', 'audio/mp4'];
      for (const t of types) {
        if (MediaRecorder.isTypeSupported(t)) return t;
      }
      return '';
    }

    recordStartBtn.addEventListener('click', async () => {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        showToast('마이크가 차단되어 있어요. HTML 파일을 다운로드해 브라우저에서 직접 열어주세요.', 'error');
        return;
      }
      try {
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        audioChunks = [];
        const mime = detectMimeType();
        mediaRecorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);

        mediaRecorder.ondataavailable = (e) => {
          if (e.data && e.data.size > 0) audioChunks.push(e.data);
        };
        mediaRecorder.onstop = () => {
          const finalType = mediaRecorder.mimeType || mime || 'audio/webm';
          const ext = finalType.includes('mp4') ? 'mp4' : 'webm';
          const blob = new Blob(audioChunks, { type: finalType });
          if (recordedUrl) URL.revokeObjectURL(recordedUrl);
          recordedUrl = URL.createObjectURL(blob);
          audioPlayer.src = recordedUrl;
          downloadRecBtn.href = recordedUrl;
          downloadRecBtn.download = `my-voice.${ext}`;
          playbackBox.classList.remove('hidden');
          stream.getTracks().forEach((t) => t.stop());
          showToast('녹음 완료! 내 목소리와 원어민 소리를 비교해 보세요.', 'success');
        };

        mediaRecorder.start();
        recordStartBtn.classList.add('hidden');
        recordStopBtn.classList.remove('hidden');
        recSeconds = 0;
        recTimer.textContent = '00:00';
        recInterval = setInterval(() => {
          recSeconds++;
          recTimer.textContent = formatSec(recSeconds);
        }, 1000);
      } catch (err) {
        console.warn('녹음 오류:', err);
        showToast('마이크 권한을 허용하거나 HTML 파일을 브라우저에서 직접 열어주세요.', 'error');
      }
    });

    recordStopBtn.addEventListener('click', () => {
      if (mediaRecorder && mediaRecorder.state === 'recording') {
        mediaRecorder.stop();
      }
      clearInterval(recInterval);
      recordStopBtn.classList.add('hidden');
      recordStartBtn.classList.remove('hidden');
    });

    playMineBtn.addEventListener('click', () => {
      if (!recordedUrl) return;
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      audioPlayer.currentTime = 0;
      audioPlayer.play();
    });

    compareNativeBtn.addEventListener('click', () => {
      audioPlayer.pause();
      speak(targetText || currentText);
    });

    clearRecBtn.addEventListener('click', () => {
      audioPlayer.pause();
      if (recordedUrl) {
        URL.revokeObjectURL(recordedUrl);
        recordedUrl = null;
      }
      audioPlayer.src = '';
      downloadRecBtn.href = '#';
      playbackBox.classList.add('hidden');
    });
  </script>
</body>
</html>
