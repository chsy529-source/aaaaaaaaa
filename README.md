<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Winter Magic 🎄 - 트리에 마음을 걸어줘</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts & 한글 레트로 픽셀 폰트 (Galmuri11, Silkscreen, Gowun Dodum) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Gowun+Dodum&family=Jua&family=Press+Start+2P&family=Silkscreen:wght@400;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/galmuri@latest/dist/galmuri.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            pixel: ['"Galmuri11"', '"Silkscreen"', 'monospace'],
            pixelEn: ['"Press Start 2P"', '"Silkscreen"', 'monospace'],
            cute: ['"Jua"', 'sans-serif'],
            sans: ['"Gowun Dodum"', 'sans-serif'],
          },
          colors: {
            knit: {
              coral: '#DF5749',
              coralDark: '#C94436',
              coralLight: '#EA6B5E',
              cream: '#FAF3E3',
              creamDark: '#EADCC2',
              green: '#2E7D4F',
              greenDark: '#1F5B38',
              greenLight: '#419E67',
              yellow: '#F7DC6F',
              yellowDark: '#E6B83A',
              blue: '#81C7D4',
              pink: '#F2A6B8',
              brown: '#7A4A2E',
              ink: '#3A2318'
            }
          }
        }
      }
    }
  </script>

  <style>
    /* ============================================================================
       1. 코랄 레드 니트 / 크로스스티치(십자수 X자 짜임) 스웨터 텍스처 배경
       ============================================================================ */
    body {
      background-color: #DF5749;
      background-image:
        linear-gradient(45deg, rgba(168, 42, 30, 0.22) 25%, transparent 25%, transparent 75%, rgba(168, 42, 30, 0.22) 75%, rgba(168, 42, 30, 0.22)),
        linear-gradient(-45deg, rgba(255, 225, 210, 0.14) 25%, transparent 25%, transparent 75%, rgba(255, 225, 210, 0.14) 75%, rgba(255, 225, 210, 0.14)),
        radial-gradient(circle at 50% 42%, rgba(242, 114, 100, 0.45) 0%, rgba(196, 58, 44, 0.55) 100%);
      background-size: 8px 8px, 8px 8px, 100% 100%;
      color: #FAF3E3;
      overflow-x: hidden;
      user-select: none;
    }

    /* 픽셀 아트 선명도 유지 */
    .pixel-art {
      shape-rendering: crispEdges;
      image-rendering: pixelated;
    }

    /* 빈티지 스티치 테두리 카드 */
    .stitch-border {
      box-shadow:
        0 0 0 3px #FAF3E3,
        0 0 0 6px #1F5B38,
        0 12px 28px rgba(58, 35, 24, 0.35);
    }

    .stitch-border-red {
      box-shadow:
        0 0 0 3px #FAF3E3,
        0 0 0 6px #C94436,
        0 12px 28px rgba(58, 35, 24, 0.35);
    }

    /* 픽셀 버튼 입체감 */
    .pixel-btn {
      box-shadow: 0 4px 0 #3A2318;
      transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.15s ease;
    }
    .pixel-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 0 #3A2318;
      filter: brightness(1.04);
    }
    .pixel-btn:active {
      transform: translateY(2px);
      box-shadow: 0 2px 0 #3A2318;
    }

    /* ============================================================================
       2. 애니메이션 키프레임 (트윙클, 스윙, 팝인, 스파클, NEW 펄스)
       ============================================================================ */
    @keyframes pixelTwinkle {
      0%, 100% { opacity: 0.35; transform: scale(0.85); }
      50% { opacity: 1; transform: scale(1.15); }
    }
    .bg-sparkle {
      transform-box: fill-box;
      transform-origin: center;
      animation: pixelTwinkle 2.4s steps(2, end) infinite;
    }

    @keyframes starGlow {
      0%, 100% { transform: scale(1); filter: drop-shadow(0 0 6px rgba(247, 220, 111, 0.6)); }
      50% { transform: scale(1.08); filter: drop-shadow(0 0 14px rgba(250, 243, 227, 0.95)); }
    }
    .tree-star-pixel {
      transform-box: fill-box;
      transform-origin: center;
      animation: starGlow 2s steps(3, end) infinite;
    }

    @keyframes ornamentSwing {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(8deg); }
      75% { transform: rotate(-8deg); }
    }

    .ornament-node {
      transform-box: fill-box;
      transform-origin: 50% 0%;
      cursor: grab;
      transition: filter 0.2s ease;
    }
    .ornament-node:active {
      cursor: grabbing;
    }
    .ornament-node:hover {
      animation: ornamentSwing 0.9s steps(4, end) infinite;
      filter: drop-shadow(0 0 10px rgba(250, 243, 227, 0.98));
    }

    @keyframes popHang {
      0% { transform: scale(0) translateY(-20px); opacity: 0; }
      60% { transform: scale(1.25) translateY(3px); opacity: 1; }
      100% { transform: scale(1) translateY(0); opacity: 1; }
    }
    .ornament-pop {
      animation: popHang 0.6s steps(5, end) forwards;
    }

    @keyframes newGlow {
      0%, 100% { filter: drop-shadow(0 0 4px rgba(247, 220, 111, 0.85)); }
      50% { filter: drop-shadow(0 0 12px rgba(250, 243, 227, 1)); }
    }
    .ornament-new-highlight {
      animation: newGlow 1.6s steps(2, end) infinite;
    }

    /* 마우스 호버 시 트리 반응형 애니메이션 */
    .tree-tier {
      transform-box: fill-box;
      transform-origin: 50% 100%;
      transition: transform 0.25s steps(3, end);
    }
    .tree-hovered .tree-tier-top { transform: rotate(-1.4deg) scale(1.015); }
    .tree-hovered .tree-tier-mid { transform: rotate(1.4deg) scale(1.015); }
    .tree-hovered .tree-tier-bot { transform: rotate(-0.9deg) scale(1.01); }
    .tree-hovered .garland-light {
      animation: pixelTwinkle 0.65s steps(2, end) infinite !important;
      fill: #FAF3E3;
    }

    /* 마우스 커서를 따라 피어오르는 픽셀 십자(✦) 파티클 */
    @keyframes sparkleFloat {
      0% { transform: translate(-50%, -50%) scale(0.5); opacity: 1; }
      50% { transform: translate(-50%, -95%) scale(1.15); opacity: 0.95; }
      100% { transform: translate(-50%, -145%) scale(0.4); opacity: 0; }
    }
    .cursor-pixel-sparkle {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      animation: sparkleFloat 0.8s steps(5, end) forwards;
    }

    /* 모달 팝업 애니메이션 */
    @keyframes modalPop {
      from { opacity: 0; transform: scale(0.92) translateY(14px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }
    .modal-box {
      animation: modalPop 0.25s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* 편지지 십자수 노트 줄무늬 */
    .cross-stitch-paper {
      background-image:
        radial-gradient(#DF5749 1px, transparent 1px),
        linear-gradient(transparent 94%, rgba(223, 87, 73, 0.18) 95%);
      background-size: 16px 16px, 100% 2rem;
      line-height: 2rem;
    }

    /* 커스텀 스크롤바 */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: rgba(250, 243, 227, 0.4); }
    ::-webkit-scrollbar-thumb { background: #2E7D4F; border-radius: 3px; }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between relative selection:bg-knit-green selection:text-knit-cream">

  <!-- 픽셀 눈송이 배경 Canvas -->
  <canvas id="snowCanvas" class="fixed inset-0 w-full h-full pointer-events-none z-0"></canvas>

  <!-- ============================================================================
       상단 헤더: 레퍼런스 이미지의 로맨틱 픽셀 타이포그래피 & 상태 바
       ============================================================================ -->
  <header class="relative z-20 w-full max-w-4xl mx-auto px-4 pt-4 sm:pt-5 pb-1 flex flex-col items-center text-center">
    <!-- 상단 미니 유틸 바 (걸린 편지 수 / 전체 편지함 / 오르골 / 눈송이 / 샘플 토글) -->
    <div class="w-full flex flex-wrap items-center justify-between gap-2 mb-3">
      <div class="flex items-center gap-1.5">
        <button id="openListModalBtn" type="button"
          class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-knit-ink/40 hover:bg-knit-ink/60 border border-knit-cream/50 text-xs font-pixel transition active:scale-95">
          <span>🎄</span>
          <span id="letterCountBadge">걸린 편지 0개</span>
          <span class="text-knit-yellow underline ml-0.5">목록</span>
        </button>

        <button id="toggleSampleBtn" type="button" title="예시 오너먼트 채우기 또는 비우기"
          class="px-2.5 py-1 rounded-full bg-knit-cream/15 hover:bg-knit-cream/30 border border-knit-cream/35 font-pixel text-[11px] text-knit-cream transition active:scale-95">
          <span id="sampleBtnText">✨ 예시 채우기</span>
        </button>
      </div>

      <div class="flex items-center gap-1.5">
        <button id="bgmToggleBtn" type="button"
          class="px-3 py-1 rounded-full bg-knit-cream text-knit-ink border-2 border-knit-ink font-pixel text-xs hover:bg-knit-yellow transition active:scale-95 flex items-center gap-1 shadow-xs">
          <span id="bgmIcon">🔇</span>
          <span id="bgmText">오르골 ON</span>
        </button>
        <button id="snowToggleBtn" type="button"
          class="px-3 py-1 rounded-full bg-knit-cream text-knit-ink border-2 border-knit-ink font-pixel text-xs hover:bg-knit-blue hover:text-white transition active:scale-95 flex items-center gap-1 shadow-xs">
          <span>❄️</span>
          <span id="snowText">눈송이</span>
        </button>
      </div>
    </div>

    <!-- 레퍼런스 무드 로맨틱 픽셀 타이틀 (SVG 픽셀 스크립트 아트워크) -->
    <div class="w-full max-w-[460px] mx-auto mb-1">
      <svg viewBox="0 0 460 72" class="w-full h-auto pixel-art drop-shadow-[0_3px_0_rgba(145,35,24,0.65)]" aria-label="The Winter Magic">
        <g fill="#FAF3E3">
          <rect x="18" y="32" width="4" height="12"/><rect x="14" y="36" width="12" height="4"/>
          <rect x="438" y="32" width="4" height="12"/><rect x="434" y="36" width="12" height="4"/>
          <rect x="128" y="8" width="3" height="9"/><rect x="125" y="11" width="9" height="3"/>
          <rect x="330" y="10" width="3" height="9"/><rect x="327" y="13" width="9" height="3"/>
        </g>
        <text x="230" y="42" text-anchor="middle" fill="#FAF3E3" font-family="'Silkscreen', monospace" font-weight="700" font-size="31" letter-spacing="-1">
          The Winter Magic
        </text>
        <path d="M55 56 H195 M265 56 H405" stroke="#FAF3E3" stroke-width="2.5" stroke-dasharray="4 4" />
        <g transform="translate(221, 49)" fill="#F7DC6F">
          <rect x="2" y="0" width="4" height="2"/><rect x="10" y="0" width="4" height="2"/>
          <rect x="0" y="2" width="16" height="4"/>
          <rect x="2" y="6" width="12" height="3"/>
          <rect x="5" y="9" width="6" height="2"/>
          <rect x="7" y="11" width="2" height="2"/>
        </g>
      </svg>
    </div>

    <p class="font-pixel text-sm sm:text-base text-knit-cream tracking-wide drop-shadow-[0_2px_0_rgba(145,35,24,0.6)]">
      ✦ 트리에 따뜻한 마음을 걸어주세요 ✦
    </p>
  </header>

  <!-- ============================================================================
       메인 인터랙티브 영역: 픽셀 크리스마스 트리 + 사용자 오너먼트 + 점선 라벨
       ============================================================================ -->
  <main id="treeMainSection" class="relative z-10 flex-1 flex flex-col items-center justify-center px-2 sm:px-4 my-auto">
    
    <div id="treeInteractiveStage" class="relative w-full max-w-[560px] flex items-center justify-center py-1 group">
      
      <!-- 트리가 비어 있을 때만 나타나는 귀여운 첫 오너먼트 안내 카드 -->
      <div id="emptyTreePrompt" class="hidden absolute z-30 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[82%] max-w-[270px] rounded-2xl bg-knit-cream/95 text-knit-ink border-2 border-knit-ink shadow-[0_6px_0_#3A2318] p-4 text-center backdrop-blur-xs">
        <div class="text-2xl mb-1">🎄✨</div>
        <p class="font-pixel text-sm text-knit-ink leading-snug mb-1">
          아직 걸린 편지가 없어요!
        </p>
        <p class="font-sans text-xs text-knit-ink/80 mb-3">
          나만의 픽셀 오너먼트를 골라<br/>트리에 첫 번째 마음을 걸어보세요
        </p>
        <button id="emptyPromptWriteBtn" type="button"
          class="pixel-btn w-full py-2 px-3 rounded-xl bg-knit-coral hover:bg-knit-coralDark text-knit-cream border-2 border-knit-ink font-pixel text-xs">
          ✍️ 첫 오너먼트 걸기
        </button>
      </div>

      <!-- ==========================================================================
           정교한 픽셀 아트 SVG 크리스마스 트리 & 선물 상자 씬 (ViewBox 420 x 470)
           ========================================================================== -->
      <svg id="pixelTreeSvg" viewBox="0 0 420 470" class="w-full max-w-[400px] sm:max-w-[450px] h-auto pixel-art overflow-visible drop-shadow-[0_12px_18px_rgba(95,22,14,0.45)] touch-none">
        
        <!-- 1. 배경 곳곳의 크림색 픽셀 십자(✦) 반짝이들 -->
        <g id="bgPixelSparkles" fill="#FAF3E3">
          <g class="bg-sparkle" style="animation-delay: 0.1s" transform="translate(58, 52)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <g class="bg-sparkle" style="animation-delay: 0.8s" transform="translate(352, 64)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <g class="bg-sparkle" style="animation-delay: 1.4s" transform="translate(42, 210)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <g class="bg-sparkle" style="animation-delay: 0.5s" transform="translate(368, 225)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <g class="bg-sparkle" style="animation-delay: 1.9s" transform="translate(36, 365)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <g class="bg-sparkle" style="animation-delay: 1.1s" transform="translate(378, 355)">
            <rect x="4" y="0" width="2" height="10"/><rect x="0" y="4" width="10" height="2"/>
          </g>
          <rect x="115" y="40" width="3" height="3" class="bg-sparkle" style="animation-delay: 0.3s"/>
          <rect x="305" y="44" width="3" height="3" class="bg-sparkle" style="animation-delay: 1.2s"/>
          <rect x="85" y="135" width="3" height="3" class="bg-sparkle" style="animation-delay: 0.7s"/>
          <rect x="335" y="142" width="3" height="3" class="bg-sparkle" style="animation-delay: 1.6s"/>
          <rect x="65" y="295" width="3" height="3" class="bg-sparkle" style="animation-delay: 0.9s"/>
          <rect x="355" y="295" width="3" height="3" class="bg-sparkle" style="animation-delay: 0.4s"/>
        </g>

        <!-- 2. 나무 기둥 (갈색 픽셀) -->
        <g id="treeTrunk">
          <rect x="184" y="370" width="52" height="48" fill="#7A4A2E" />
          <rect x="190" y="370" width="10" height="48" fill="#8F593A" />
          <rect x="224" y="370" width="12" height="48" fill="#5E361F" />
        </g>

        <!-- 3. 픽셀 아트 크리스마스 트리 본체 -->
        <g class="tree-tier tree-tier-bot">
          <polygon points="
            210,210 175,210 175,222 145,222 145,234 120,234 120,246 142,246 142,254
            105,254 105,268 80,268 80,282 108,282 108,290 70,290 70,306 46,306
            46,322 76,322 76,330 42,330 42,348 24,348 24,366 396,366 396,348
            378,348 378,330 344,330 344,322 374,322 374,306 350,306 350,290 312,290
            312,282 340,282 340,268 315,268 315,254 278,254 278,246 300,246 300,234
            275,234 275,222 245,222 245,210
          " fill="#2E7D4F" />
          <rect x="52" y="356" width="316" height="10" fill="#1F5B38" />
          <rect x="78" y="314" width="264" height="8" fill="#1F5B38" />
          <rect x="108" y="274" width="204" height="8" fill="#1F5B38" />
        </g>

        <g class="tree-tier tree-tier-mid">
          <polygon points="
            210,126 184,126 184,138 160,138 160,150 138,150 138,162 158,162 158,170
            124,170 124,184 98,184 98,198 124,198 124,206 90,206 90,222 68,222
            68,238 352,238 352,222 330,222 330,206 296,206 296,198 322,198 322,184
            296,184 296,170 262,170 262,162 282,162 282,150 260,150 260,138 236,138 236,126
          " fill="#368F5B" />
          <rect x="86" y="230" width="248" height="8" fill="#23663F" />
          <rect x="122" y="190" width="176" height="8" fill="#23663F" />
        </g>

        <g class="tree-tier tree-tier-top">
          <polygon points="
            210,56 198,56 198,68 184,68 184,80 170,80 170,92 184,92 184,100
            158,100 158,114 140,114 140,128 162,128 162,136 130,136 130,152 290,152
            290,136 258,136 258,128 280,128 280,114 262,114 262,100 236,100 236,92
            250,92 250,80 236,80 236,68 222,68 222,56
          " fill="#419E67" />
          <rect x="148" y="144" width="124" height="8" fill="#287046" />
        </g>

        <!-- 4. 트리를 가로지르는 레몬 옐로우 픽셀 가랜드 -->
        <g id="pixelGarland">
          <g fill="#F7DC6F">
            <rect x="164" y="116" width="14" height="6" class="garland-light"/>
            <rect x="178" y="122" width="18" height="6"/>
            <rect x="196" y="126" width="28" height="6" class="garland-light"/>
            <rect x="224" y="122" width="18" height="6"/>
            <rect x="242" y="116" width="14" height="6" class="garland-light"/>
          </g>
          <g fill="#F7DC6F">
            <rect x="120" y="198" width="18" height="6" class="garland-light"/>
            <rect x="138" y="204" width="24" height="6"/>
            <rect x="162" y="210" width="32" height="6" class="garland-light"/>
            <rect x="194" y="214" width="32" height="6"/>
            <rect x="226" y="210" width="32" height="6" class="garland-light"/>
            <rect x="258" y="204" width="24" height="6"/>
            <rect x="282" y="198" width="18" height="6" class="garland-light"/>
          </g>
          <g fill="#F7DC6F">
            <rect x="78" y="294" width="22" height="7" class="garland-light"/>
            <rect x="100" y="301" width="28" height="7"/>
            <rect x="128" y="308" width="36" height="7" class="garland-light"/>
            <rect x="164" y="313" width="46" height="7"/>
            <rect x="210" y="313" width="46" height="7" class="garland-light"/>
            <rect x="256" y="308" width="36" height="7"/>
            <rect x="292" y="301" width="28" height="7" class="garland-light"/>
            <rect x="320" y="294" width="22" height="7"/>
          </g>
          <g fill="#FAF3E3">
            <rect x="208" y="88" width="5" height="5"/>
            <rect x="172" y="156" width="5" height="5"/>
            <rect x="246" y="160" width="5" height="5"/>
            <rect x="142" y="246" width="5" height="5"/>
            <rect x="276" y="248" width="5" height="5"/>
            <rect x="106" y="340" width="5" height="5"/>
            <rect x="312" y="340" width="5" height="5"/>
          </g>
        </g>

        <!-- 5. 트리 꼭대기 레몬 옐로우 픽셀 별 -->
        <g id="treeTopStar" class="tree-star-pixel cursor-pointer" transform="translate(210, 42)">
          <polygon points="
            0,-26 6,-26 6,-12 22,-12 22,-4 14,-4 14,4 18,4 18,16 10,16 10,10
            -10,10 -10,16 -18,16 -18,4 -14,4 -14,-4 -22,-4 -22,-12 -6,-12 -6,-26
          " fill="#F7DC6F" />
          <rect x="-2" y="-16" width="4" height="20" fill="#FAF3E3" />
          <rect x="-10" y="-8" width="20" height="4" fill="#FAF3E3" />
        </g>

        <!-- 6. 트리 하단 빈티지 픽셀 선물 상자들 -->
        <g id="pixelPresents">
          <!-- 왼쪽 1: 진한 초록 가로형 선물상자 + 노란 리본 -->
          <g transform="translate(52, 376)">
            <rect x="16" y="0" width="76" height="46" fill="#1F5B38" />
            <rect x="16" y="8" width="76" height="4" fill="#143D25" />
            <rect x="50" y="0" width="8" height="46" fill="#F7DC6F" />
            <rect x="16" y="20" width="76" height="6" fill="#F7DC6F" />
            <rect x="4" y="10" width="12" height="10" fill="none" stroke="#F7DC6F" stroke-width="4" />
            <rect x="4" y="26" width="12" height="10" fill="none" stroke="#F7DC6F" stroke-width="4" />
          </g>

          <!-- 왼쪽 2: 파스텔 핑크 선물상자 -->
          <g transform="translate(142, 372)">
            <rect x="0" y="10" width="56" height="40" fill="#F2A6B8" />
            <rect x="-4" y="6" width="64" height="8" fill="#F7B8C7" />
            <rect x="10" y="14" width="4" height="36" fill="#FAF3E3" />
            <rect x="26" y="14" width="4" height="36" fill="#FAF3E3" />
            <rect x="42" y="14" width="4" height="36" fill="#FAF3E3" />
            <rect x="14" y="0" width="10" height="6" fill="none" stroke="#DF5749" stroke-width="3" />
            <rect x="32" y="0" width="10" height="6" fill="none" stroke="#DF5749" stroke-width="3" />
          </g>

          <!-- 오른쪽 1: 베이비 블루 작은 선물상자 -->
          <g transform="translate(242, 392)">
            <rect x="0" y="6" width="46" height="24" fill="#81C7D4" />
            <rect x="-3" y="4" width="52" height="6" fill="#9BD7E2" />
            <rect x="20" y="4" width="6" height="26" fill="#FAF3E3" />
            <rect x="12" y="-2" width="8" height="6" fill="none" stroke="#FAF3E3" stroke-width="3" />
            <rect x="26" y="-2" width="8" height="6" fill="none" stroke="#FAF3E3" stroke-width="3" />
          </g>

          <!-- 오른쪽 2: 큰 노란 선물상자 + 위쪽 초록 리본 상자 -->
          <g transform="translate(292, 342)">
            <rect x="6" y="12" width="54" height="18" fill="#C94436" />
            <rect x="29" y="12" width="8" height="18" fill="#1F5B38" />
            <rect x="14" y="2" width="14" height="10" fill="none" stroke="#1F5B38" stroke-width="4" />
            <rect x="38" y="2" width="14" height="10" fill="none" stroke="#1F5B38" stroke-width="4" />
            <rect x="0" y="30" width="66" height="50" fill="#F7DC6F" />
            <rect x="29" y="30" width="8" height="50" fill="#2E7D4F" />
            <rect x="0" y="51" width="66" height="6" fill="#2E7D4F" />
          </g>
        </g>

        <!-- 7. 레퍼런스 스타일 곡선 점선 화살표 & 작성자 라벨 레이어 -->
        <g id="calloutLabelsLayer" class="pointer-events-none"></g>

        <!-- 8. 사용자가 걸어둔 픽셀 오너먼트들이 렌더링되는 동적 레이어 -->
        <g id="ornamentsLayer"></g>
      </svg>

      <!-- 오너먼트 호버 말풍선 툴팁 -->
      <div id="ornamentTooltip" class="pointer-events-none opacity-0 transition-opacity duration-150 absolute z-40 px-3 py-1.5 rounded-lg bg-knit-cream text-knit-ink border-2 border-knit-ink shadow-[0_4px_0_#3A2318] font-pixel text-xs whitespace-nowrap -translate-x-1/2 -translate-y-full">
        <span id="tooltipSender" class="text-knit-coralDark font-bold">산타</span>님의 편지 💌 (클릭해서 읽기 / 드래그로 이동)
      </div>
    </div>

    <!-- 트리에 오너먼트가 있을 때 안내 한줄 팁 -->
    <div id="treeActiveHint" class="hidden mb-2 px-3 py-1 rounded-full bg-knit-ink/30 border border-knit-cream/40 font-pixel text-[11px] text-knit-cream text-center">
      💡 오너먼트를 클릭하면 편지를 읽고, 드래그하면 원하는 가지로 옮길 수 있어요!
    </div>
  </main>

  <!-- ============================================================================
       하단 액션 컨트롤 바: 편지 걸기 / 내 트리 공유하기
       ============================================================================ -->
  <footer class="relative z-20 w-full max-w-lg mx-auto px-4 pb-5 pt-1 flex flex-col items-center gap-2.5">
    <div class="w-full grid grid-cols-2 gap-3">
      <!-- 핵심 기능 1: 메모(편지) 걸기 -->
      <button id="openWriteModalBtn" type="button"
        class="pixel-btn py-3 px-4 rounded-xl bg-knit-cream hover:bg-knit-yellow text-knit-ink border-2 border-knit-ink font-pixel text-sm sm:text-base flex items-center justify-center gap-1.5">
        <span class="text-lg">✍️</span>
        <span>편지 걸기</span>
      </button>

      <!-- 핵심 기능 3: 내 트리 공유하기 -->
      <button id="openShareModalBtn" type="button"
        class="pixel-btn py-3 px-4 rounded-xl bg-knit-green hover:bg-knit-greenLight text-knit-cream border-2 border-knit-ink font-pixel text-sm sm:text-base flex items-center justify-center gap-1.5">
        <span class="text-lg">🎁</span>
        <span>트리 공유하기</span>
      </button>
    </div>

    <p class="font-pixel text-[11px] text-knit-cream/85 tracking-wider">
      THE WINTER MAGIC · HANG YOUR PIXEL ORNAMENT
    </p>
  </footer>

  <!-- ============================================================================
       모달 1: 메모(편지) 걸기 (오너먼트 선택 + 미니 트리 위치 직접 고르기)
       ============================================================================ -->
  <div id="writeModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-knit-ink/75 backdrop-blur-xs overflow-y-auto">
    <div class="modal-box stitch-border relative w-full max-w-md rounded-2xl bg-knit-cream text-knit-ink p-4 sm:p-6 my-auto max-h-[92vh] overflow-y-auto">
      <button id="closeWriteModalBtn" type="button" aria-label="닫기"
        class="absolute top-3.5 right-3.5 w-8 h-8 rounded-lg bg-knit-creamDark hover:bg-knit-coral hover:text-white border-2 border-knit-ink font-pixel text-xs flex items-center justify-center transition">
        ✕
      </button>

      <div class="text-center mb-3.5">
        <span class="inline-block px-2.5 py-0.5 rounded bg-knit-green text-knit-cream font-pixel text-[11px] mb-1">
          HANG AN ORNAMENT
        </span>
        <h2 class="font-pixel text-xl text-knit-ink">트리에 마음 걸기 🎄</h2>
      </div>

      <form id="letterForm" class="space-y-3">
        <!-- 1. 픽셀 오너먼트 10종 선택 -->
        <div>
          <label class="block font-pixel text-xs text-knit-ink mb-1.5">1. 트리에 걸 픽셀 오너먼트 선택</label>
          <div id="ornamentPicker" class="grid grid-cols-5 gap-1.5"></div>
        </div>

        <!-- 2. 트리에서 걸 위치 고르기 (자동 추천 vs 미니 트리 직접 클릭) -->
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label class="font-pixel text-xs text-knit-ink">2. 트리의 어느 가지에 걸까요?</label>
            <div class="flex gap-1">
              <button type="button" id="placeAutoBtn"
                class="px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-knit-yellow text-knit-ink">
                자동 추천
              </button>
              <button type="button" id="placeManualBtn"
                class="px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-white text-knit-ink">
                직접 찍기 🎯
              </button>
            </div>
          </div>

          <!-- 직접 찍기 모드일 때 펼쳐지는 인터랙티브 미니 트리 프리뷰 -->
          <div id="miniTreePickerWrap" class="hidden rounded-xl bg-knit-coral p-2.5 border-2 border-knit-ink text-center">
            <p class="font-pixel text-[11px] text-knit-cream mb-1.5">
              👆 아래 트리를 터치/클릭해 오너먼트가 걸릴 자리를 찍어주세요!
            </p>
            <svg id="miniTreeSvg" viewBox="0 0 420 420" class="w-44 h-44 mx-auto pixel-art cursor-crosshair bg-knit-coralDark/40 rounded-lg border border-knit-cream/40">
              <!-- 미니 트리 실루엣 -->
              <rect x="186" y="355" width="48" height="40" fill="#7A4A2E"/>
              <polygon points="210,200 70,355 350,355" fill="#2E7D4F"/>
              <polygon points="210,120 95,240 325,240" fill="#368F5B"/>
              <polygon points="210,50 135,155 285,155" fill="#419E67"/>
              <polygon points="210,22 216,36 230,36 220,46 224,58 210,50 196,58 200,46 190,36 204,36" fill="#F7DC6F"/>
              <!-- 이미 걸린 다른 오너먼트 위치 표시(반투명) -->
              <g id="miniExistingDots" opacity="0.55"></g>
              <!-- 사용자가 선택한 위치에 미리 올라간 내 오너먼트 -->
              <g id="miniSelectedOrnament"></g>
            </svg>
          </div>
        </div>

        <!-- 3. 편지지 색상 테마 -->
        <div>
          <label class="block font-pixel text-xs text-knit-ink mb-1.5">3. 편지지 색상</label>
          <div id="paperColorPicker" class="grid grid-cols-4 gap-1.5"></div>
        </div>

        <!-- 4. 보내는 사람 닉네임 -->
        <div>
          <label for="senderInput" class="block font-pixel text-xs text-knit-ink mb-1">4. 보내는 사람</label>
          <input id="senderInput" type="text" maxlength="12" required placeholder="예: 루돌프, 산타요정"
            class="w-full px-3.5 py-2 rounded-xl bg-white border-2 border-knit-ink focus:border-knit-green focus:outline-none font-pixel text-sm transition" />
        </div>

        <!-- 5. 따뜻한 편지 내용 -->
        <div>
          <div class="flex justify-between items-center mb-1">
            <label for="messageInput" class="font-pixel text-xs text-knit-ink">5. 전하고 싶은 한마디</label>
            <span id="charCounter" class="font-pixel text-[11px] text-knit-ink/60">0 / 180자</span>
          </div>
          <textarea id="messageInput" rows="3" maxlength="180" required
            placeholder="올 한 해도 정말 고생 많았어! 포근한 스웨터처럼 따뜻한 크리스마스 보내길 바랄게 🧶✨"
            class="w-full px-3.5 py-2 rounded-xl bg-white border-2 border-knit-ink focus:border-knit-green focus:outline-none font-sans text-base leading-relaxed resize-none transition"></textarea>
        </div>

        <button type="submit"
          class="pixel-btn w-full py-3 rounded-xl bg-knit-coral hover:bg-knit-coralDark text-knit-cream border-2 border-knit-ink font-pixel text-base flex items-center justify-center gap-2">
          <span>✦ 트리에 오너먼트 달기 ✦</span>
        </button>
      </form>
    </div>
  </div>

  <!-- ============================================================================
       모달 2: 메모(편지) 보기 (편지 읽기 + 하트 누르기 + 삭제 + 이전/다음 편지)
       ============================================================================ -->
  <div id="readModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-knit-ink/75 backdrop-blur-xs">
    <div id="readCardContainer" class="modal-box stitch-border-red relative w-full max-w-md rounded-2xl bg-knit-cream text-knit-ink p-5 sm:p-6 transition-colors">
      <button id="closeReadModalBtn" type="button" aria-label="닫기"
        class="absolute top-3.5 right-3.5 w-8 h-8 rounded-lg bg-black/5 hover:bg-knit-coral hover:text-white border-2 border-knit-ink font-pixel text-xs flex items-center justify-center transition">
        ✕
      </button>

      <!-- 상단 오너먼트 픽셀 아트 아이콘 & 보낸 이 -->
      <div class="flex flex-col items-center text-center mb-3.5">
        <div id="readOrnamentPreview" class="w-16 h-16 rounded-2xl bg-white border-2 border-knit-ink shadow-[0_3px_0_#3A2318] flex items-center justify-center mb-2"></div>
        <span id="readDateText" class="font-pixel text-[11px] text-knit-ink/65">2026. 12. 25</span>
        <h3 class="font-pixel text-lg sm:text-xl text-knit-ink mt-0.5">
          From. <span id="readSenderText" class="text-knit-coralDark">산타요정</span>
        </h3>
      </div>

      <!-- 십자수 패턴 편지 본문 -->
      <div class="bg-white/90 rounded-xl p-4 border-2 border-knit-ink min-h-[140px] max-h-[210px] overflow-y-auto cross-stitch-paper">
        <p id="readMessageText" class="font-sans text-lg text-knit-ink whitespace-pre-wrap break-words"></p>
      </div>

      <!-- 하단 마음 전하기(하트) & 오너먼트 떼기(삭제) & 이전/다음 탐색 -->
      <div class="mt-4 flex items-center justify-between gap-2">
        <div class="flex items-center gap-1.5">
          <button id="likeLetterBtn" type="button"
            class="pixel-btn px-3 py-2 rounded-xl bg-white hover:bg-pink-50 border-2 border-knit-ink text-knit-ink font-pixel text-xs flex items-center gap-1">
            <span id="likeHeartIcon">🤍</span>
            <span>마음</span>
            <span id="likeCountText" class="px-1.5 rounded bg-knit-pink/40 text-knit-ink">0</span>
          </button>

          <button id="deleteLetterBtn" type="button" title="트리에 걸린 이 오너먼트 떼어내기"
            class="pixel-btn px-2.5 py-2 rounded-xl bg-white hover:bg-red-100 border-2 border-knit-ink text-knit-coralDark font-pixel text-xs">
            🗑️
          </button>
        </div>

        <div class="flex items-center gap-1.5">
          <button id="prevLetterBtn" type="button" title="이전 편지"
            class="pixel-btn w-9 h-9 rounded-xl bg-white hover:bg-knit-yellow border-2 border-knit-ink font-pixel text-xs flex items-center justify-center">
            ◀
          </button>
          <button id="nextLetterBtn" type="button" title="다음 편지"
            class="pixel-btn px-3 h-9 rounded-xl bg-knit-green hover:bg-knit-greenLight text-knit-cream border-2 border-knit-ink font-pixel text-xs flex items-center gap-1">
            <span>다음 편지</span>
            <span>▶</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ============================================================================
       모달 3: 트리 공유하기 (빈티지 포스터형 공유 카드 + 원클릭 복사)
       ============================================================================ -->
  <div id="shareModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-knit-ink/75 backdrop-blur-xs">
    <div class="modal-box stitch-border relative w-full max-w-md rounded-2xl bg-knit-cream text-knit-ink p-5 sm:p-6">
      <button id="closeShareModalBtn" type="button" aria-label="닫기"
        class="absolute top-3.5 right-3.5 w-8 h-8 rounded-lg bg-knit-creamDark hover:bg-knit-coral hover:text-white border-2 border-knit-ink font-pixel text-xs flex items-center justify-center transition">
        ✕
      </button>

      <div class="text-center mb-4">
        <span class="inline-block px-2.5 py-0.5 rounded bg-knit-coral text-knit-cream font-pixel text-[11px] mb-1">
          SHARE YOUR TREE
        </span>
        <h2 class="font-pixel text-xl text-knit-ink">내 트리 초대장 보내기 🎁</h2>
      </div>

      <div class="rounded-xl bg-knit-coral text-knit-cream p-4 text-center border-2 border-knit-ink shadow-[0_4px_0_#3A2318] mb-4 relative overflow-hidden"
           style="background-image: linear-gradient(45deg, rgba(168,42,30,0.2) 25%, transparent 25%, transparent 75%, rgba(168,42,30,0.2) 75%); background-size: 8px 8px;">
        <p class="font-pixelEn text-[11px] text-knit-yellow mb-1">✦ THE WINTER MAGIC ✦</p>
        <h3 class="font-pixel text-lg text-knit-cream mb-1">내 트리에 마음을 걸어줘!</h3>
        <p id="shareSummaryText" class="font-pixel text-xs text-knit-cream/95 mb-3">
          현재 0개의 픽셀 오너먼트 편지가 걸려있어요 💌
        </p>
        <div id="shareOrnamentPreview" class="flex justify-center items-center gap-2 py-2 px-3 rounded-lg bg-knit-ink/25 border border-knit-cream/40 min-h-[44px]"></div>
      </div>

      <div class="space-y-2.5">
        <div class="flex items-center gap-1.5 p-1.5 rounded-xl bg-white border-2 border-knit-ink">
          <input id="shareUrlInput" type="text" readonly
            class="w-full bg-transparent font-pixel text-xs text-knit-ink/80 px-2 focus:outline-none" />
          <button id="copyLinkBtn" type="button"
            class="shrink-0 px-3 py-1.5 rounded-lg bg-knit-green hover:bg-knit-greenLight text-knit-cream border border-knit-ink font-pixel text-xs transition active:scale-95">
            링크 복사
          </button>
        </div>

        <button id="copyInviteMsgBtn" type="button"
          class="pixel-btn w-full py-2.5 rounded-xl bg-knit-yellow hover:bg-knit-yellowDark text-knit-ink border-2 border-knit-ink font-pixel text-sm flex items-center justify-center gap-1.5">
          <span>💌 초대 문구 + 링크 함께 복사하기</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ============================================================================
       모달 4: 전체 편지함 목록 모달
       ============================================================================ -->
  <div id="listModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-knit-ink/75 backdrop-blur-xs">
    <div class="modal-box stitch-border relative w-full max-w-md rounded-2xl bg-knit-cream text-knit-ink p-5 sm:p-6">
      <button id="closeListModalBtn" type="button" aria-label="닫기"
        class="absolute top-3.5 right-3.5 w-8 h-8 rounded-lg bg-knit-creamDark hover:bg-knit-coral hover:text-white border-2 border-knit-ink font-pixel text-xs flex items-center justify-center transition">
        ✕
      </button>

      <div class="text-center mb-4">
        <span class="inline-block px-2.5 py-0.5 rounded bg-knit-green text-knit-cream font-pixel text-[11px] mb-1">
          ALL ORNAMENTS
        </span>
        <h2 class="font-pixel text-xl text-knit-ink">트리에 걸린 편지함 📬</h2>
      </div>

      <div id="letterListContainer" class="space-y-2 max-h-[300px] overflow-y-auto pr-1"></div>
    </div>
  </div>

  <!-- 토스트 알림 -->
  <div id="toastMessage" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[100] pointer-events-none opacity-0 transition-all duration-200 translate-y-2">
    <div class="px-4 py-2 rounded-xl bg-knit-cream text-knit-ink border-2 border-knit-ink shadow-[0_4px_0_#3A2318] font-pixel text-xs sm:text-sm flex items-center gap-2 whitespace-nowrap">
      <span id="toastText">알림</span>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. 레퍼런스 이미지 기반 10종 정교한 픽셀 아트 오너먼트 정의
     * ============================================================================
     */
    const STORAGE_KEY = 'winter_magic_user_tree_v2';

    const PIXEL_ORNAMENTS = [
      {
        id: 'gingerbread',
        name: '진저쿠키',
        svg: `
          <rect x="8" y="2" width="8" height="7" fill="#C97A42"/>
          <rect x="9" y="4" width="2" height="2" fill="#FAF3E3"/>
          <rect x="13" y="4" width="2" height="2" fill="#FAF3E3"/>
          <rect x="10" y="7" width="4" height="1" fill="#DF5749"/>
          <rect x="3" y="9" width="18" height="4" fill="#C97A42"/>
          <rect x="7" y="9" width="10" height="8" fill="#C97A42"/>
          <rect x="11" y="11" width="2" height="2" fill="#DF5749"/>
          <rect x="11" y="14" width="2" height="2" fill="#2E7D4F"/>
          <rect x="6" y="17" width="4" height="5" fill="#C97A42"/>
          <rect x="14" y="17" width="4" height="5" fill="#C97A42"/>
        `
      },
      {
        id: 'sock',
        name: '산타양말',
        svg: `
          <rect x="9" y="2" width="10" height="4" fill="#FAF3E3"/>
          <rect x="10" y="6" width="8" height="4" fill="#C94436"/>
          <rect x="11" y="7" width="2" height="2" fill="#FAF3E3"/>
          <rect x="15" y="7" width="2" height="2" fill="#FAF3E3"/>
          <rect x="10" y="10" width="8" height="5" fill="#C94436"/>
          <rect x="5" y="14" width="13" height="7" fill="#C94436"/>
          <rect x="5" y="15" width="3" height="5" fill="#FAF3E3"/>
        `
      },
      {
        id: 'wreath',
        name: '리스',
        svg: `
          <rect x="7" y="3" width="10" height="4" fill="#1F5B38"/>
          <rect x="4" y="6" width="16" height="12" fill="#1F5B38"/>
          <rect x="7" y="18" width="10" height="4" fill="#1F5B38"/>
          <rect x="8" y="8" width="8" height="8" fill="#2E7D4F"/>
          <rect x="10" y="10" width="4" height="4" fill="#DF5749"/>
          <rect x="9" y="4" width="2" height="2" fill="#DF5749"/>
          <rect x="13" y="4" width="2" height="2" fill="#F7DC6F"/>
          <rect x="6" y="11" width="2" height="2" fill="#F7DC6F"/>
          <rect x="16" y="11" width="2" height="2" fill="#DF5749"/>
          <rect x="11" y="18" width="2" height="2" fill="#DF5749"/>
        `
      },
      {
        id: 'candycane',
        name: '지팡이사탕',
        svg: `
          <rect x="8" y="3" width="8" height="3" fill="#FAF3E3"/>
          <rect x="10" y="3" width="3" height="3" fill="#DF5749"/>
          <rect x="6" y="6" width="4" height="4" fill="#DF5749"/>
          <rect x="14" y="6" width="4" height="15" fill="#FAF3E3"/>
          <rect x="14" y="8" width="4" height="3" fill="#DF5749"/>
          <rect x="14" y="14" width="4" height="3" fill="#DF5749"/>
          <rect x="14" y="19" width="4" height="2" fill="#DF5749"/>
        `
      },
      {
        id: 'house',
        name: '과자집',
        svg: `
          <polygon points="12,3 3,11 21,11" fill="#FAF3E3"/>
          <polygon points="12,6 6,11 18,11" fill="#C97A42"/>
          <rect x="10" y="8" width="4" height="3" fill="#DF5749"/>
          <rect x="6" y="11" width="12" height="10" fill="#D98A4E"/>
          <rect x="10" y="15" width="4" height="6" fill="#2E7D4F"/>
          <rect x="7" y="13" width="2" height="2" fill="#FAF3E3"/>
          <rect x="15" y="13" width="2" height="2" fill="#FAF3E3"/>
        `
      },
      {
        id: 'snowman',
        name: '눈사람',
        svg: `
          <rect x="7" y="4" width="10" height="2" fill="#DF5749"/>
          <rect x="6" y="6" width="2" height="4" fill="#DF5749"/>
          <rect x="16" y="6" width="2" height="4" fill="#DF5749"/>
          <rect x="8" y="5" width="8" height="7" fill="#FAF3E3"/>
          <rect x="9" y="7" width="2" height="2" fill="#3A2318"/>
          <rect x="13" y="7" width="2" height="2" fill="#3A2318"/>
          <rect x="11" y="9" width="3" height="2" fill="#E67E22"/>
          <rect x="6" y="12" width="12" height="9" fill="#FAF3E3"/>
          <rect x="11" y="14" width="2" height="2" fill="#3A2318"/>
          <rect x="11" y="17" width="2" height="2" fill="#3A2318"/>
        `
      },
      {
        id: 'star_orn',
        name: '노랑별',
        svg: `
          <polygon points="12,2 14,9 21,9 15,13 17,20 12,16 7,20 9,13 3,9 10,9" fill="#F7DC6F"/>
          <rect x="11" y="7" width="2" height="7" fill="#FAF3E3"/>
          <rect x="8" y="10" width="8" height="2" fill="#FAF3E3"/>
        `
      },
      {
        id: 'ribbon_pink',
        name: '핑크리본',
        svg: `
          <rect x="4" y="6" width="6" height="6" fill="#F2A6B8"/>
          <rect x="14" y="6" width="6" height="6" fill="#F2A6B8"/>
          <rect x="10" y="8" width="4" height="4" fill="#DF5749"/>
          <rect x="7" y="12" width="3" height="6" fill="#F2A6B8"/>
          <rect x="14" y="12" width="3" height="6" fill="#F2A6B8"/>
          <rect x="6" y="18" width="2" height="3" fill="#F2A6B8"/>
          <rect x="16" y="18" width="2" height="3" fill="#F2A6B8"/>
        `
      },
      {
        id: 'bauble_red',
        name: '빨간방울',
        svg: `
          <rect x="10" y="2" width="4" height="3" fill="#F7DC6F"/>
          <rect x="7" y="5" width="10" height="14" fill="#DF5749"/>
          <rect x="5" y="7" width="14" height="10" fill="#DF5749"/>
          <rect x="11" y="7" width="2" height="10" fill="#F7DC6F"/>
          <rect x="7" y="11" width="10" height="2" fill="#F7DC6F"/>
          <rect x="9" y="9" width="6" height="6" fill="#FAF3E3"/>
          <rect x="11" y="11" width="2" height="2" fill="#DF5749"/>
        `
      },
      {
        id: 'bauble_snow',
        name: '눈꽃구슬',
        svg: `
          <rect x="10" y="2" width="4" height="3" fill="#F7DC6F"/>
          <rect x="7" y="5" width="10" height="14" fill="#81C7D4"/>
          <rect x="5" y="7" width="14" height="10" fill="#81C7D4"/>
          <rect x="11" y="7" width="2" height="10" fill="#FAF3E3"/>
          <rect x="7" y="11" width="10" height="2" fill="#FAF3E3"/>
          <rect x="9" y="9" width="6" height="6" fill="#1F5B38"/>
          <rect x="11" y="11" width="2" height="2" fill="#F7DC6F"/>
        `
      }
    ];

    const PAPER_THEMES = [
      { id: 'cream', name: '크림니트', bg: '#FAF3E3' },
      { id: 'mint', name: '민트트리', bg: '#EDF7F1' },
      { id: 'pink', name: '딸기우유', bg: '#FDF2F5' },
      { id: 'yellow', name: '레몬버터', bg: '#FEF9E7' }
    ];

    // 트리 내 추천 슬롯 좌표 (SVG 420x470 기준)
    const TREE_SLOTS = [
      { x: 210, y: 112 },
      { x: 162, y: 156 }, { x: 256, y: 156 },
      { x: 210, y: 192 },
      { x: 136, y: 232 }, { x: 282, y: 228 },
      { x: 174, y: 268 }, { x: 242, y: 268 },
      { x: 108, y: 294 }, { x: 302, y: 294 },
      { x: 204, y: 322 },
      { x: 96, y: 344 },  { x: 152, y: 346 }, { x: 258, y: 344 }, { x: 320, y: 344 }
    ];

    // 예시 채우기 버튼 클릭 시에만 사용되는 샘플 편지
    const SAMPLE_LETTERS = [
      {
        id: 'sample-1',
        ornamentId: 'sock',
        paperId: 'cream',
        sender: '산타할아버지',
        message: '올 한 해도 정말 수고 많았구나! 빨간 산타 양말 속에 네가 바라는 행복을 가득 담아두었단다. 메리 크리스마스! 🧦🎄',
        date: '12. 24',
        x: 214,
        y: 104,
        likes: 7,
        liked: false
      },
      {
        id: 'sample-2',
        ornamentId: 'gingerbread',
        paperId: 'yellow',
        sender: '진저쿠키맨',
        message: '따뜻한 코랄빛 스웨터처럼 포근하고 달콤한 연말 보내길 바라! 감기 조심하고 늘 웃음 가득하자 🍪✨',
        date: '12. 25',
        x: 156,
        y: 156,
        likes: 5,
        liked: false
      },
      {
        id: 'sample-3',
        ornamentId: 'wreath',
        paperId: 'mint',
        sender: '겨울마법사',
        message: '반짝이는 크리스마스 리스처럼 내년에도 네 하루하루가 예쁘게 빛날 거야! 항상 응원해 🌿❤️',
        date: '12. 25',
        x: 212,
        y: 194,
        likes: 9,
        liked: false
      }
    ];

    let letters = [];
    let selectedOrnamentId = PIXEL_ORNAMENTS[0].id;
    let selectedPaperId = PAPER_THEMES[0].id;
    let placementMode = 'auto'; // 'auto' | 'manual'
    let manualCoords = { x: 210, y: 185 };
    let currentReadIndex = 0;
    let highlightedLetterId = null;

    function loadLetters() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed)) {
            letters = parsed;
            return;
          }
        }
      } catch (e) {
        console.warn('저장 데이터 로드 오류:', e);
      }
      // 기본값은 깨끗하게 비워진 트리 (사용자 오너먼트가 바로 돋보이도록)
      letters = [];
      saveLetters();
    }

    function saveLetters() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(letters));
      } catch (e) {
        console.warn('저장 오류:', e);
      }
    }

    /**
     * ============================================================================
     * 2. 트리에 사용자 픽셀 오너먼트 + 레퍼런스 점선 포인터 라벨 렌더링 & 드래그 이동
     * ============================================================================
     */
    const pixelTreeSvg = document.getElementById('pixelTreeSvg');
    const ornamentsLayer = document.getElementById('ornamentsLayer');
    const calloutLabelsLayer = document.getElementById('calloutLabelsLayer');
    const ornamentTooltip = document.getElementById('ornamentTooltip');
    const tooltipSender = document.getElementById('tooltipSender');
    const treeInteractiveStage = document.getElementById('treeInteractiveStage');
    const letterCountBadge = document.getElementById('letterCountBadge');
    const emptyTreePrompt = document.getElementById('emptyTreePrompt');
    const treeActiveHint = document.getElementById('treeActiveHint');
    const sampleBtnText = document.getElementById('sampleBtnText');

    function getDefaultSlotPosition(index) {
      if (index < TREE_SLOTS.length) {
        return { ...TREE_SLOTS[index] };
      }
      const base = TREE_SLOTS[index % TREE_SLOTS.length];
      const angle = (index * 137.5) * (Math.PI / 180);
      return {
        x: Math.round(Math.min(340, Math.max(80, base.x + Math.cos(angle) * 20))),
        y: Math.round(Math.min(350, Math.max(95, base.y + Math.sin(angle) * 16)))
      };
    }

    // 트리 영역 안쪽으로 좌표 보정
    function clampTreeCoords(x, y) {
      const clampedY = Math.max(76, Math.min(354, y));
      // y 깊이에 따라 트리의 좌우 폭이 넓어지는 비율 계산
      const progress = (clampedY - 60) / (360 - 60); // 0(꼭대기) ~ 1(밑단)
      const halfWidth = 22 + progress * 145;
      const clampedX = Math.max(210 - halfWidth, Math.min(210 + halfWidth, x));
      return { x: Math.round(clampedX), y: Math.round(clampedY) };
    }

    // SVG 화면 좌표를 viewBox(420x470) 좌표로 변환
    function clientToSvgCoords(svgEl, clientX, clientY) {
      const pt = svgEl.createSVGPoint();
      pt.x = clientX;
      pt.y = clientY;
      const ctm = svgEl.getScreenCTM();
      if (!ctm) return { x: 210, y: 185 };
      const transformed = pt.matrixTransform(ctm.inverse());
      return { x: transformed.x, y: transformed.y };
    }

    function renderTreeOrnaments(newlyAddedId = null) {
      ornamentsLayer.innerHTML = '';
      calloutLabelsLayer.innerHTML = '';
      letterCountBadge.textContent = `걸린 편지 ${letters.length}개`;
      sampleBtnText.textContent = letters.length === 0 ? '✨ 예시 채우기' : '🧹 트리 비우기';

      if (letters.length === 0) {
        emptyTreePrompt.classList.remove('hidden');
        treeActiveHint.classList.add('hidden');
        return;
      } else {
        emptyTreePrompt.classList.add('hidden');
        treeActiveHint.classList.remove('hidden');
      }

      letters.forEach((letter, idx) => {
        // 좌표가 없는 기존 항목은 슬롯 좌표 할당
        if (typeof letter.x !== 'number' || typeof letter.y !== 'number') {
          const fallback = getDefaultSlotPosition(idx);
          letter.x = fallback.x;
          letter.y = fallback.y;
        }

        const pos = { x: letter.x, y: letter.y };
        const ornament = PIXEL_ORNAMENTS.find(o => o.id === letter.ornamentId) || PIXEL_ORNAMENTS[0];
        const isHighlighted = letter.id === newlyAddedId || letter.id === highlightedLetterId;

        // 1) 레퍼런스 포스터 스타일 곡선 점선 화살표 & 작성자·날짜 라벨 (최신/강조 오너먼트 및 주요 오너먼트 표시)
        const isLeft = pos.x <= 210;
        const labelX = isLeft ? Math.max(12, pos.x - 105) : Math.min(408, pos.x + 105);
        const labelY = Math.max(75, Math.min(355, pos.y - 14));
        const ctrlX = isLeft ? (pos.x + labelX) / 2 - 12 : (pos.x + labelX) / 2 + 12;
        const ctrlY = labelY - 14;

        const calloutG = document.createElementNS('http://www.w3.org/2000/svg', 'g');
        calloutG.setAttribute('opacity', isHighlighted ? '1' : '0.82');

        const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        path.setAttribute('d', `M ${labelX} ${labelY + 4} Q ${ctrlX} ${ctrlY}, ${pos.x + (isLeft ? -14 : 14)} ${pos.y - 4}`);
        path.setAttribute('fill', 'none');
        path.setAttribute('stroke', isHighlighted ? '#F7DC6F' : '#FAF3E3');
        path.setAttribute('stroke-width', isHighlighted ? '2' : '1.4');
        path.setAttribute('stroke-dasharray', '3 3');

        const dateLabel = document.createElementNS('http://www.w3.org/2000/svg', 'text');
        dateLabel.setAttribute('x', labelX);
        dateLabel.setAttribute('y', labelY - 6);
        dateLabel.setAttribute('text-anchor', isLeft ? 'start' : 'end');
        dateLabel.setAttribute('fill', isHighlighted ? '#F7DC6F' : '#FAF3E3');
        dateLabel.setAttribute('font-family', "'Silkscreen', monospace");
        dateLabel.setAttribute('font-size', '10');
        dateLabel.textContent = isHighlighted ? `★ ${letter.date}` : letter.date;

        const nameLabel = document.createElementNS('http://www.w3.org/2000/svg', 'text');
        nameLabel.setAttribute('x', labelX);
        nameLabel.setAttribute('y', labelY + 15);
        nameLabel.setAttribute('text-anchor', isLeft ? 'start' : 'end');
        nameLabel.setAttribute('fill', '#FAF3E3');
        nameLabel.setAttribute('font-family', "'Galmuri11', sans-serif");
        nameLabel.setAttribute('font-size', '11');
        nameLabel.setAttribute('font-weight', 'bold');
        nameLabel.textContent = letter.sender;

        calloutG.appendChild(path);
        calloutG.appendChild(dateLabel);
        calloutG.appendChild(nameLabel);
        calloutLabelsLayer.appendChild(calloutG);

        // 2) 트리에 매달리는 픽셀 오너먼트 본체
        const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
        g.setAttribute('transform', `translate(${pos.x - 19}, ${pos.y - 19}) scale(1.58)`);
        g.classList.add('ornament-node');
        if (letter.id === newlyAddedId) {
          g.classList.add('ornament-pop');
        }
        if (isHighlighted) {
          g.classList.add('ornament-new-highlight');
        }

        // 매달리는 크림색 픽셀 고리
        const hook = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
        hook.setAttribute('x', '11');
        hook.setAttribute('y', '-3');
        hook.setAttribute('width', '2');
        hook.setAttribute('height', '4');
        hook.setAttribute('fill', '#FAF3E3');

        // 클릭/드래그 영역을 넉넉하게 확보하는 투명 히트박스
        const hitBox = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
        hitBox.setAttribute('x', '-2');
        hitBox.setAttribute('y', '-2');
        hitBox.setAttribute('width', '28');
        hitBox.setAttribute('height', '28');
        hitBox.setAttribute('fill', 'transparent');

        g.innerHTML = ornament.svg;
        g.prepend(hook);
        g.appendChild(hitBox);

        // 방금 걸린 오너먼트 위에 작은 픽셀 "NEW" 배지 표시
        if (isHighlighted) {
          const badgeG = document.createElementNS('http://www.w3.org/2000/svg', 'g');
          badgeG.setAttribute('transform', 'translate(2, -11)');
          badgeG.innerHTML = `
            <rect x="0" y="0" width="20" height="8" rx="1" fill="#F7DC6F" stroke="#3A2318" stroke-width="1"/>
            <text x="10" y="6" text-anchor="middle" fill="#3A2318" font-family="'Silkscreen', monospace" font-size="5.5" font-weight="bold">NEW</text>
          `;
          g.appendChild(badgeG);
        }

        // 호버 툴팁
        g.addEventListener('mouseenter', () => {
          tooltipSender.textContent = letter.sender;
          ornamentTooltip.classList.remove('opacity-0');
          ornamentTooltip.style.left = `${(letter.x / 420) * 100}%`;
          ornamentTooltip.style.top = `${((letter.y - 24) / 470) * 100}%`;
        });
        g.addEventListener('mouseleave', () => {
          ornamentTooltip.classList.add('opacity-0');
        });

        // 드래그 이동 및 클릭(편지 읽기) 통합 포인터 핸들러
        let isDragging = false;
        let hasMoved = false;
        let startPt = { x: 0, y: 0 };

        const onPointerDown = (e) => {
          e.stopPropagation();
          const clientX = e.touches ? e.touches[0].clientX : e.clientX;
          const clientY = e.touches ? e.touches[0].clientY : e.clientY;
          isDragging = true;
          hasMoved = false;
          startPt = { x: clientX, y: clientY };
          ornamentTooltip.classList.add('opacity-0');
        };

        const onPointerMove = (e) => {
          if (!isDragging) return;
          const clientX = e.touches ? e.touches[0].clientX : e.clientX;
          const clientY = e.touches ? e.touches[0].clientY : e.clientY;
          if (Math.hypot(clientX - startPt.x, clientY - startPt.y) > 5) {
            hasMoved = true;
          }
          if (hasMoved) {
            if (e.cancelable) e.preventDefault();
            const svgPos = clientToSvgCoords(pixelTreeSvg, clientX, clientY);
            const clamped = clampTreeCoords(svgPos.x, svgPos.y);
            letter.x = clamped.x;
            letter.y = clamped.y;
            g.setAttribute('transform', `translate(${clamped.x - 19}, ${clamped.y - 19}) scale(1.65)`);
          }
        };

        const onPointerUp = () => {
          if (!isDragging) return;
          isDragging = false;
          if (hasMoved) {
            saveLetters();
            renderTreeOrnaments();
            showToast('📌 오너먼트 위치를 예쁘게 옮겼어요!');
          } else {
            openReadModal(idx);
          }
        };

        g.addEventListener('mousedown', onPointerDown);
        g.addEventListener('touchstart', onPointerDown, { passive: true });
        window.addEventListener('mousemove', onPointerMove);
        window.addEventListener('touchmove', onPointerMove, { passive: false });
        window.addEventListener('mouseup', onPointerUp);
        window.addEventListener('touchend', onPointerUp);

        ornamentsLayer.appendChild(g);
      });
    }

    // 트리 위 마우스 움직임 반응 & 크림/노란 픽셀 십자(✦) 스파클 생성
    let lastSparkleAt = 0;
    function spawnPixelSparkle(clientX, clientY, force = false) {
      const now = Date.now();
      if (!force && now - lastSparkleAt < 55) return;
      lastSparkleAt = now;

      const el = document.createElement('div');
      el.className = 'cursor-pixel-sparkle';
      const isYellow = Math.random() > 0.45;
      const color = isYellow ? '#F7DC6F' : '#FAF3E3';
      el.innerHTML = `
        <svg width="15" height="15" viewBox="0 0 10 10" class="pixel-art">
          <rect x="4" y="0" width="2" height="10" fill="${color}"/>
          <rect x="0" y="4" width="10" height="2" fill="${color}"/>
        </svg>
      `;
      el.style.left = `${clientX}px`;
      el.style.top = `${clientY}px`;
      document.body.appendChild(el);

      setTimeout(() => el.remove(), 800);
    }

    // 방금 오너먼트가 달린 위치에 축하 스파클 폭죽 터뜨리기
    function celebrateOrnamentHang(svgX, svgY) {
      const rect = pixelTreeSvg.getBoundingClientRect();
      const screenX = rect.left + (svgX / 420) * rect.width;
      const screenY = rect.top + (svgY / 470) * rect.height;

      for (let i = 0; i < 12; i++) {
        setTimeout(() => {
          spawnPixelSparkle(
            screenX + (Math.random() * 84 - 42),
            screenY + (Math.random() * 84 - 42),
            true
          );
        }, i * 35);
      }
    }

    treeInteractiveStage.addEventListener('mouseenter', () => {
      treeInteractiveStage.classList.add('tree-hovered');
    });

    treeInteractiveStage.addEventListener('mouseleave', () => {
      treeInteractiveStage.classList.remove('tree-hovered');
      ornamentTooltip.classList.add('opacity-0');
    });

    treeInteractiveStage.addEventListener('mousemove', (e) => {
      spawnPixelSparkle(e.clientX, e.clientY);
    });

    treeInteractiveStage.addEventListener('touchmove', (e) => {
      if (e.touches && e.touches[0]) {
        treeInteractiveStage.classList.add('tree-hovered');
        spawnPixelSparkle(e.touches[0].clientX, e.touches[0].clientY);
      }
    }, { passive: true });

    treeInteractiveStage.addEventListener('touchend', () => {
      setTimeout(() => treeInteractiveStage.classList.remove('tree-hovered'), 350);
    });

    // 꼭대기 노란 픽셀 별 클릭 시 반짝이 폭죽 효과
    document.getElementById('treeTopStar').addEventListener('click', (e) => {
      e.stopPropagation();
      showToast('⭐ 반짝! 겨울 마법의 별이 소원을 들어줄 거예요!');
      for (let i = 0; i < 8; i++) {
        setTimeout(() => {
          spawnPixelSparkle(
            e.clientX + (Math.random() * 70 - 35),
            e.clientY + (Math.random() * 70 - 35),
            true
          );
        }, i * 45);
      }
    });

    // 예시 채우기 / 비우기 토글
    document.getElementById('toggleSampleBtn').addEventListener('click', () => {
      if (letters.length === 0) {
        letters = SAMPLE_LETTERS.map(item => ({ ...item }));
        highlightedLetterId = letters[0].id;
        saveLetters();
        renderTreeOrnaments(highlightedLetterId);
        showToast('✨ 예시 오너먼트 3개를 트리에 걸었어요!');
      } else {
        letters = [];
        highlightedLetterId = null;
        saveLetters();
        renderTreeOrnaments();
        showToast('🧹 트리를 깨끗하게 비웠어요! 나만의 오너먼트를 걸어보세요.');
      }
    });

    /**
     * ============================================================================
     * 3. 편지 작성하기 모달 & 미니 트리 위치 선택 로직
     * ============================================================================
     */
    const writeModal = document.getElementById('writeModal');
    const ornamentPicker = document.getElementById('ornamentPicker');
    const paperColorPicker = document.getElementById('paperColorPicker');
    const senderInput = document.getElementById('senderInput');
    const messageInput = document.getElementById('messageInput');
    const charCounter = document.getElementById('charCounter');
    const placeAutoBtn = document.getElementById('placeAutoBtn');
    const placeManualBtn = document.getElementById('placeManualBtn');
    const miniTreePickerWrap = document.getElementById('miniTreePickerWrap');
    const miniTreeSvg = document.getElementById('miniTreeSvg');
    const miniExistingDots = document.getElementById('miniExistingDots');
    const miniSelectedOrnament = document.getElementById('miniSelectedOrnament');

    function updateMiniTreePreview() {
      // 기존에 걸린 다른 오너먼트 위치 표시
      miniExistingDots.innerHTML = '';
      letters.forEach(l => {
        const dot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
        dot.setAttribute('cx', l.x);
        dot.setAttribute('cy', l.y);
        dot.setAttribute('r', '9');
        dot.setAttribute('fill', '#FAF3E3');
        miniExistingDots.appendChild(dot);
      });

      // 내가 고른 오너먼트 미리보기 위치 렌더링
      const chosen = PIXEL_ORNAMENTS.find(o => o.id === selectedOrnamentId) || PIXEL_ORNAMENTS[0];
      miniSelectedOrnament.innerHTML = `
        <g transform="translate(${manualCoords.x - 19}, ${manualCoords.y - 19}) scale(1.6)">
          <circle cx="12" cy="12" r="14" fill="rgba(247, 220, 111, 0.35)" stroke="#FAF3E3" stroke-width="1.5" stroke-dasharray="2 2"/>
          ${chosen.svg}
        </g>
      `;
    }

    function setPlacementMode(mode) {
      placementMode = mode;
      if (mode === 'auto') {
        placeAutoBtn.className = 'px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-knit-yellow text-knit-ink';
        placeManualBtn.className = 'px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-white text-knit-ink';
        miniTreePickerWrap.classList.add('hidden');
      } else {
        placeManualBtn.className = 'px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-knit-yellow text-knit-ink';
        placeAutoBtn.className = 'px-2 py-0.5 rounded border border-knit-ink font-pixel text-[11px] bg-white text-knit-ink';
        miniTreePickerWrap.classList.remove('hidden');
        manualCoords = getDefaultSlotPosition(letters.length);
        updateMiniTreePreview();
      }
    }

    placeAutoBtn.addEventListener('click', () => setPlacementMode('auto'));
    placeManualBtn.addEventListener('click', () => setPlacementMode('manual'));

    miniTreeSvg.addEventListener('click', (e) => {
      const svgPos = clientToSvgCoords(miniTreeSvg, e.clientX, e.clientY);
      manualCoords = clampTreeCoords(svgPos.x, svgPos.y);
      updateMiniTreePreview();
    });

    function renderFormSelectors() {
      ornamentPicker.innerHTML = '';
      PIXEL_ORNAMENTS.forEach(item => {
        const selected = item.id === selectedOrnamentId;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `p-1.5 rounded-xl border-2 flex flex-col items-center justify-center gap-0.5 transition ${
          selected
            ? 'border-knit-ink bg-knit-yellow/80 scale-105 shadow-[0_2px_0_#3A2318]'
            : 'border-knit-ink/25 bg-white hover:border-knit-green'
        }`;
        btn.innerHTML = `
          <svg viewBox="0 0 24 24" class="w-7 h-7 pixel-art">${item.svg}</svg>
          <span class="font-pixel text-[10px] text-knit-ink tracking-tighter">${item.name}</span>
        `;
        btn.addEventListener('click', () => {
          selectedOrnamentId = item.id;
          renderFormSelectors();
          if (placementMode === 'manual') updateMiniTreePreview();
        });
        ornamentPicker.appendChild(btn);
      });

      paperColorPicker.innerHTML = '';
      PAPER_THEMES.forEach(theme => {
        const selected = theme.id === selectedPaperId;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `py-1.5 px-1 rounded-lg border-2 font-pixel text-[11px] transition ${
          selected ? 'border-knit-ink shadow-[0_2px_0_#3A2318] scale-105' : 'border-knit-ink/30 opacity-75 hover:opacity-100'
        }`;
        btn.style.backgroundColor = theme.bg;
        btn.innerHTML = `${selected ? '✔ ' : ''}${theme.name}`;
        btn.addEventListener('click', () => {
          selectedPaperId = theme.id;
          renderFormSelectors();
        });
        paperColorPicker.appendChild(btn);
      });
    }

    function openWriteModal() {
      setPlacementMode('auto');
      renderFormSelectors();
      writeModal.classList.remove('hidden');
      writeModal.classList.add('flex');
      senderInput.focus();
    }

    document.getElementById('openWriteModalBtn').addEventListener('click', openWriteModal);
    document.getElementById('emptyPromptWriteBtn').addEventListener('click', openWriteModal);

    function closeWriteModal() {
      writeModal.classList.add('hidden');
      writeModal.classList.remove('flex');
    }

    document.getElementById('closeWriteModalBtn').addEventListener('click', closeWriteModal);
    writeModal.addEventListener('click', (e) => {
      if (e.target === writeModal) closeWriteModal();
    });

    messageInput.addEventListener('input', () => {
      charCounter.textContent = `${messageInput.value.length} / 180자`;
    });

    document.getElementById('letterForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const sender = senderInput.value.trim();
      const message = messageInput.value.trim();
      if (!sender || !message) {
        showToast('⚠️ 닉네임과 편지 내용을 모두 입력해주세요!');
        return;
      }

      const now = new Date();
      const dateStr = `${String(now.getMonth() + 1).padStart(2, '0')}. ${String(now.getDate()).padStart(2, '0')}`;
      const pos = placementMode === 'manual' ? manualCoords : getDefaultSlotPosition(letters.length);

      const newLetter = {
        id: 'letter-' + Date.now(),
        ornamentId: selectedOrnamentId,
        paperId: selectedPaperId,
        sender,
        message,
        date: dateStr,
        x: pos.x,
        y: pos.y,
        likes: 0,
        liked: false
      };

      letters.push(newLetter);
      highlightedLetterId = newLetter.id;
      saveLetters();
      renderTreeOrnaments(newLetter.id);

      senderInput.value = '';
      messageInput.value = '';
      charCounter.textContent = '0 / 180자';
      closeWriteModal();

      // 방금 건 오너먼트가 트리에 딱 걸리는 연출 & 스파클 폭죽
      document.getElementById('treeMainSection').scrollIntoView({ behavior: 'smooth', block: 'center' });
      setTimeout(() => celebrateOrnamentHang(newLetter.x, newLetter.y), 180);
      showToast(`🎄 ${sender}님의 오너먼트 편지가 트리에 딱 걸렸어요!`);
    });

    /**
     * ============================================================================
     * 4. 편지 읽기 모달 & 삭제 / 전체 편지함 모달 로직
     * ============================================================================
     */
    const readModal = document.getElementById('readModal');
    const readCardContainer = document.getElementById('readCardContainer');
    const readOrnamentPreview = document.getElementById('readOrnamentPreview');
    const readDateText = document.getElementById('readDateText');
    const readSenderText = document.getElementById('readSenderText');
    const readMessageText = document.getElementById('readMessageText');
    const likeHeartIcon = document.getElementById('likeHeartIcon');
    const likeCountText = document.getElementById('likeCountText');

    function openReadModal(index) {
      if (!letters.length) return;
      currentReadIndex = (index + letters.length) % letters.length;
      const letter = letters[currentReadIndex];

      const ornament = PIXEL_ORNAMENTS.find(o => o.id === letter.ornamentId) || PIXEL_ORNAMENTS[0];
      const paper = PAPER_THEMES.find(p => p.id === letter.paperId) || PAPER_THEMES[0];

      readCardContainer.style.backgroundColor = paper.bg;
      readOrnamentPreview.innerHTML = `<svg viewBox="0 0 24 24" class="w-11 h-11 pixel-art">${ornament.svg}</svg>`;
      readDateText.textContent = `${letter.date} · ${ornament.name}`;
      readSenderText.textContent = letter.sender;
      readMessageText.textContent = letter.message;

      likeHeartIcon.textContent = letter.liked ? '❤️' : '🤍';
      likeCountText.textContent = letter.likes || 0;

      readModal.classList.remove('hidden');
      readModal.classList.add('flex');
    }

    function closeReadModal() {
      readModal.classList.add('hidden');
      readModal.classList.remove('flex');
    }

    document.getElementById('closeReadModalBtn').addEventListener('click', closeReadModal);
    readModal.addEventListener('click', (e) => {
      if (e.target === readModal) closeReadModal();
    });

    document.getElementById('likeLetterBtn').addEventListener('click', () => {
      const letter = letters[currentReadIndex];
      if (!letter) return;
      letter.liked = !letter.liked;
      letter.likes = (letter.likes || 0) + (letter.liked ? 1 : -1);
      saveLetters();

      likeHeartIcon.textContent = letter.liked ? '❤️' : '🤍';
      likeCountText.textContent = letter.likes;
      if (letter.liked) showToast('💖 따뜻한 마음을 보냈어요!');
    });

    document.getElementById('deleteLetterBtn').addEventListener('click', () => {
      const removed = letters.splice(currentReadIndex, 1)[0];
      if (!removed) return;
      if (highlightedLetterId === removed.id) {
        highlightedLetterId = letters.length ? letters[letters.length - 1].id : null;
      }
      saveLetters();
      renderTreeOrnaments();
      closeReadModal();
      showToast(`🗑️ ${removed.sender}님의 오너먼트를 트리에서 떼어냈어요.`);
    });

    document.getElementById('prevLetterBtn').addEventListener('click', () => openReadModal(currentReadIndex - 1));
    document.getElementById('nextLetterBtn').addEventListener('click', () => openReadModal(currentReadIndex + 1));

    // 전체 편지함 목록 모달
    const listModal = document.getElementById('listModal');
    const letterListContainer = document.getElementById('letterListContainer');

    document.getElementById('openListModalBtn').addEventListener('click', () => {
      letterListContainer.innerHTML = '';
      if (letters.length === 0) {
        letterListContainer.innerHTML = `
          <div class="text-center py-8 font-pixel text-sm text-knit-ink/70">
            아직 트리에 걸린 편지가 없어요 🎄<br/>첫 번째 오너먼트를 걸어보세요!
          </div>
        `;
      } else {
        letters.forEach((l, idx) => {
          const orn = PIXEL_ORNAMENTS.find(o => o.id === l.ornamentId) || PIXEL_ORNAMENTS[0];
          const row = document.createElement('button');
          row.type = 'button';
          row.className = 'w-full p-2.5 rounded-xl bg-white hover:bg-knit-yellow/40 border-2 border-knit-ink flex items-center gap-3 text-left transition';
          row.innerHTML = `
            <div class="w-10 h-10 shrink-0 rounded-lg bg-knit-cream border border-knit-ink flex items-center justify-center">
              <svg viewBox="0 0 24 24" class="w-7 h-7 pixel-art">${orn.svg}</svg>
            </div>
            <div class="min-w-0 flex-1">
              <div class="flex items-center justify-between gap-2">
                <span class="font-pixel text-xs text-knit-coralDark font-bold truncate">From. ${l.sender}</span>
                <span class="font-pixel text-[10px] text-knit-ink/60 shrink-0">${l.date}</span>
              </div>
              <p class="font-sans text-sm text-knit-ink truncate mt-0.5">${l.message}</p>
            </div>
          `;
          row.addEventListener('click', () => {
            listModal.classList.add('hidden');
            listModal.classList.remove('flex');
            openReadModal(idx);
          });
          letterListContainer.appendChild(row);
        });
      }
      listModal.classList.remove('hidden');
      listModal.classList.add('flex');
    });

    document.getElementById('closeListModalBtn').addEventListener('click', () => {
      listModal.classList.add('hidden');
      listModal.classList.remove('flex');
    });
    listModal.addEventListener('click', (e) => {
      if (e.target === listModal) {
        listModal.classList.add('hidden');
        listModal.classList.remove('flex');
      }
    });

    /**
     * ============================================================================
     * 5. 트리 공유하기 모달 및 클립보드 복사 로직
     * ============================================================================
     */
    const shareModal = document.getElementById('shareModal');
    const shareSummaryText = document.getElementById('shareSummaryText');
    const shareOrnamentPreview = document.getElementById('shareOrnamentPreview');
    const shareUrlInput = document.getElementById('shareUrlInput');

    document.getElementById('openShareModalBtn').addEventListener('click', () => {
      shareSummaryText.textContent = letters.length > 0
        ? `현재 ${letters.length}개의 픽셀 오너먼트 편지가 걸려있어요 💌`
        : '아직 비어 있는 트리예요! 친구에게 첫 오너먼트를 부탁해보세요 🎄';

      if (letters.length === 0) {
        shareOrnamentPreview.innerHTML = `<span class="font-pixel text-xs text-knit-cream/85">🎄 첫 오너먼트를 기다리는 중...</span>`;
      } else {
        const recentItems = letters.slice(-6).map(l => {
          const found = PIXEL_ORNAMENTS.find(o => o.id === l.ornamentId) || PIXEL_ORNAMENTS[0];
          return `<svg viewBox="0 0 24 24" class="w-7 h-7 pixel-art">${found.svg}</svg>`;
        });
        shareOrnamentPreview.innerHTML = recentItems.join('');
      }
      shareUrlInput.value = window.location.href;

      shareModal.classList.remove('hidden');
      shareModal.classList.add('flex');
    });

    function closeShareModal() {
      shareModal.classList.add('hidden');
      shareModal.classList.remove('flex');
    }

    document.getElementById('closeShareModalBtn').addEventListener('click', closeShareModal);
    shareModal.addEventListener('click', (e) => {
      if (e.target === shareModal) closeShareModal();
    });

    function copyTextSafe(text, msg) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.left = '-9999px';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast(msg);
      } catch (err) {
        showToast('⚠️ 복사에 실패했어요. 주소를 직접 선택해 복사해주세요.');
      }
      document.body.removeChild(ta);
    }

    document.getElementById('copyLinkBtn').addEventListener('click', () => {
      copyTextSafe(shareUrlInput.value, '🔗 트리 링크가 복사되었어요!');
    });

    document.getElementById('copyInviteMsgBtn').addEventListener('click', () => {
      const msg = `🎄 The Winter Magic - 내 트리에 마음을 걸어줘! 🎄\n포근한 크리스마스 트리에 너만의 픽셀 오너먼트 편지를 걸어줄래? 💌✨\n👉 ${shareUrlInput.value}`;
      copyTextSafe(msg, '💌 초대 문구와 링크가 함께 복사되었어요!');
    });

    /**
     * ============================================================================
     * 6. 사각형 픽셀 눈송이 내림 Canvas 애니메이션
     * ============================================================================
     */
    const snowCanvas = document.getElementById('snowCanvas');
    const ctx = snowCanvas.getContext('2d');
    let flakes = [];
    let snowEnabled = true;

    function resizeSnow() {
      snowCanvas.width = window.innerWidth;
      snowCanvas.height = window.innerHeight;
    }

    function createFlakes() {
      flakes = [];
      if (!snowEnabled) return;
      for (let i = 0; i < 65; i++) {
        flakes.push({
          x: Math.random() * snowCanvas.width,
          y: Math.random() * snowCanvas.height,
          size: Math.random() > 0.5 ? 4 : 6,
          vy: Math.random() * 0.9 + 0.4,
          vx: Math.random() * 0.5 - 0.25,
          alpha: Math.random() * 0.55 + 0.35
        });
      }
    }

    function loopSnow() {
      ctx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
      if (snowEnabled) {
        flakes.forEach(f => {
          f.y += f.vy;
          f.x += f.vx + Math.sin(f.y * 0.015) * 0.25;
          if (f.y > snowCanvas.height) {
            f.y = -6;
            f.x = Math.random() * snowCanvas.width;
          }
          ctx.fillStyle = `rgba(250, 243, 227, ${f.alpha})`;
          ctx.fillRect(Math.round(f.x), Math.round(f.y), f.size, f.size);
        });
      }
      requestAnimationFrame(loopSnow);
    }

    document.getElementById('snowToggleBtn').addEventListener('click', () => {
      snowEnabled = !snowEnabled;
      document.getElementById('snowText').textContent = snowEnabled ? '눈송이 ON' : '눈송이 OFF';
      createFlakes();
      showToast(snowEnabled ? '❄️ 포근한 픽셀 눈이 내립니다!' : '❄️ 눈 내림을 잠시 멈췄어요.');
    });

    /**
     * ============================================================================
     * 7. Web Audio API 8비트 오르골 캐럴 (징글벨)
     * ============================================================================
     */
    let audioCtx = null;
    let isPlaying = false;
    let timerId = null;
    let stepIdx = 0;

    const MELODY = [
      { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
      { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
      { f: 329.63, d: 0.24 }, { f: 392.00, d: 0.24 }, { f: 261.63, d: 0.34 }, { f: 293.66, d: 0.14 }, { f: 329.63, d: 0.75 },
      { f: 349.23, d: 0.24 }, { f: 349.23, d: 0.24 }, { f: 349.23, d: 0.34 }, { f: 349.23, d: 0.14 },
      { f: 349.23, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 },
      { f: 329.63, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 293.66, d: 0.48 }, { f: 392.00, d: 0.48 }
    ];

    function playCarolStep() {
      if (!isPlaying) return;
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();

      const n = MELODY[stepIdx];
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = 'triangle';
      osc.frequency.setValueAtTime(n.f * 2, now);

      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(0.055, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + n.d * 1.25);

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(now);
      osc.stop(now + n.d * 1.3);

      stepIdx = (stepIdx + 1) % MELODY.length;
      timerId = setTimeout(playCarolStep, stepIdx === 0 ? 850 : n.d * 1000 + 55);
    }

    document.getElementById('bgmToggleBtn').addEventListener('click', () => {
      isPlaying = !isPlaying;
      document.getElementById('bgmIcon').textContent = isPlaying ? '🎵' : '🔇';
      document.getElementById('bgmText').textContent = isPlaying ? '오르골 OFF' : '오르골 ON';
      if (isPlaying) {
        stepIdx = 0;
        playCarolStep();
        showToast('🎶 레트로 오르골 캐럴이 울려 퍼집니다!');
      } else {
        clearTimeout(timerId);
        showToast('🔇 캐럴을 껐어요.');
      }
    });

    /**
     * ============================================================================
     * 8. 토스트 메시지 & 초기화
     * ============================================================================
     */
    let toastTimer = null;
    function showToast(text) {
      const box = document.getElementById('toastMessage');
      document.getElementById('toastText').textContent = text;
      box.classList.remove('opacity-0', 'translate-y-2');
      box.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('opacity-0', 'translate-y-2');
        box.classList.remove('opacity-100', 'translate-y-0');
      }, 2600);
    }

    window.addEventListener('resize', () => {
      resizeSnow();
      createFlakes();
    });

    window.onload = function () {
      resizeSnow();
      createFlakes();
      loopSnow();
      loadLetters();
      if (letters.length > 0) {
        highlightedLetterId = letters[letters.length - 1].id;
      }
      renderTreeOrnaments();
    };
  </script>
</body>
</html>
