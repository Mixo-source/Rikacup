[rikacupindex.html](https://github.com/user-attachments/files/36291311/rikacupindex.html)
<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Torneo Rika Cup - Brackets y Resultados</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Rajdhani', 'sans-serif'],
          },
          colors: {
            bgBase: '#0b0e14',
            bgCard: '#131823',
            bgSlot: '#1a202e',
            bgSlotHover: '#222a3c',
            accent: '#ff6b00',
            accentHover: '#ff8124',
            borderDark: '#232b3d'
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #0b0e14;
      color: #f3f4f6;
      font-family: 'Inter', sans-serif;
    }

    .font-esports {
      font-family: 'Rajdhani', sans-serif;
    }

    .bracket-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .bracket-scroll::-webkit-scrollbar-track {
      background: #0b0e14;
    }
    .bracket-scroll::-webkit-scrollbar-thumb {
      background: #232b3d;
      border-radius: 9999px;
    }
    .bracket-scroll::-webkit-scrollbar-thumb:hover {
      background: #ff6b00;
    }

    @keyframes pulseDot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(0.85); }
    }
    .live-dot {
      animation: pulseDot 1.6s infinite ease-in-out;
    }

    /* Conectores visuales de llave */
    .connector-right {
      position: relative;
    }
    .connector-right::after {
      content: '';
      position: absolute;
      right: -24px;
      top: 50%;
      width: 24px;
      height: 2px;
      background-color: #2f394f;
      transition: background-color 0.25s ease;
    }
    .connector-right.active-line::after {
      background-color: #ff6b00;
    }

    .bracket-pair-line {
      position: relative;
    }
    .bracket-pair-line::before {
      content: '';
      position: absolute;
      right: -24px;
      top: 25%;
      bottom: 25%;
      width: 2px;
      background-color: #2f394f;
      transition: background-color 0.25s ease;
    }
    .bracket-pair-line::after {
      content: '';
      position: absolute;
      right: -48px;
      top: 50%;
      width: 24px;
      height: 2px;
      background-color: #2f394f;
      transition: background-color 0.25s ease;
    }
    .bracket-pair-line.has-winner::before,
    .bracket-pair-line.has-winner::after {
      background-color: #ff6b00;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-accent selection:text-white">

  <!-- Contenedor de notificaciones Toast -->
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Encabezado Principal -->
  <header class="bg-[#0e121a] border-b border-borderDark sticky top-0 z-30 shadow-2xl">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        
        <!-- Logo y Títulos -->
        <div class="flex items-center gap-4">
          <div class="w-14 h-14 rounded-full bg-gradient-to-br from-accent to-amber-500 p-0.5 shadow-lg shadow-accent/25 shrink-0">
            <div class="w-full h-full rounded-full bg-[#0b0e14] flex items-center justify-center overflow-hidden">
              <svg viewBox="0 0 64 64" class="w-11 h-11">
                <defs>
                  <radialGradient id="rikaGlow" cx="50%" cy="50%" r="50%">
                    <stop offset="0%" stop-color="#ff6b00" stop-opacity="0.45"/>
                    <stop offset="100%" stop-color="#0b0e14" stop-opacity="0"/>
                  </radialGradient>
                </defs>
                <circle cx="32" cy="32" r="30" fill="url(#rikaGlow)" stroke="#ff6b00" stroke-width="2"/>
                <path d="M35 12L21 34h11l-3 18 14-22H32l3-18z" fill="#facc15" stroke="#ff6b00" stroke-width="1.5" stroke-linejoin="round"/>
              </svg>
            </div>
          </div>
          <div>
            <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-accent">
              <span>🏆 Bracket Oficial</span>
              <span>•</span>
              <span>Left 4 Dead 2</span>
            </div>
            <h1 class="font-esports text-3xl sm:text-4xl font-bold tracking-wide text-white leading-none mt-0.5">
              TORNEO RIKA CUP
            </h1>
            <div class="mt-1.5 flex flex-wrap items-center gap-2">
              <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-red-500/15 border border-red-500/40 text-[11px] font-bold text-red-400">
                <span class="w-2 h-2 rounded-full bg-red-500 live-dot"></span>
                <span>EN DIRECTO</span>
              </span>
              <span class="text-xs font-semibold text-gray-400 tracking-wide">PLAYOFFS - WINNER & LOSER BRACKET (BO2 / BO3)</span>
            </div>
          </div>
        </div>

        <!-- Controles Admin Derecha -->
        <div class="flex flex-wrap items-center gap-2 self-start md:self-center">
          <!-- Badge Admin Activo -->
          <div id="adminActiveBadge" class="hidden items-center gap-1.5 px-3 py-2 rounded-lg bg-emerald-500/15 border border-emerald-500/40 text-xs font-bold text-emerald-300">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>Admin Activo</span>
          </div>

          <!-- Botón Modo Admin (visible cuando está bloqueado) -->
          <button id="openAdminLoginBtn" onclick="openAdminPasswordModal()" class="px-4 py-2.5 rounded-lg text-xs sm:text-sm font-bold flex items-center gap-2 transition-all border border-borderDark bg-bgCard hover:bg-bgSlot text-gray-200 cursor-pointer shadow-sm">
            <span>🔒</span>
            <span>Modo Admin</span>
          </button>

          <!-- Botones visibles solo cuando Admin está activo -->
          <button id="exportHtmlBtn" onclick="exportUpdatedHTML()" class="hidden px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-accent/20 hover:bg-accent/30 border border-accent/50 text-orange-200 transition-all cursor-pointer" title="Descargar index.html actualizado con los resultados">
            ⬇ Exportar HTML con Resultados
          </button>

          <button id="resetBtn" onclick="openResetModal()" class="hidden px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-red-950/50 hover:bg-red-900/60 border border-red-800/60 text-red-300 transition-all cursor-pointer">
            ↺ Reiniciar Torneo
          </button>

          <button id="logoutAdminBtn" onclick="logoutAdmin()" class="hidden px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-bgSlot hover:bg-bgSlotHover border border-borderDark text-gray-300 transition-all cursor-pointer">
            Cerrar Sesión
          </button>
        </div>
      </div>

      <!-- Pestañas de Navegación -->
      <nav class="mt-5 flex overflow-x-auto gap-1 sm:gap-2 border-b border-borderDark -mb-4 pb-0">
        <button onclick="switchTab('winner')" id="tab-winner" class="tab-btn px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-accent text-white whitespace-nowrap transition-colors cursor-pointer">
          Winner Bracket
        </button>
        <button onclick="switchTab('loser')" id="tab-loser" class="tab-btn px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-transparent text-gray-400 hover:text-gray-200 whitespace-nowrap transition-colors cursor-pointer">
          Loser Bracket
        </button>
        <button onclick="switchTab('grandfinal')" id="tab-grandfinal" class="tab-btn px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-transparent text-gray-400 hover:text-gray-200 whitespace-nowrap transition-colors cursor-pointer">
          Gran Final
        </button>
        <button onclick="switchTab('groups')" id="tab-groups" class="tab-btn px-4 py-3 text-xs sm:text-sm font-bold border-b-2 border-transparent text-gray-400 hover:text-gray-200 whitespace-nowrap transition-colors cursor-pointer">
          Fase de Grupos (A-H)
        </button>
      </nav>
    </div>
  </header>

  <!-- Banner de instrucciones cuando Admin está desbloqueado -->
  <div id="adminBanner" class="hidden bg-accent/15 border-b border-accent/40 text-orange-200 text-xs sm:text-sm py-2.5 px-4">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="font-bold text-accent">⚡ EDICIÓN HABILITADA:</span>
        <span>Haz clic sobre cualquier duelo para registrar marcadores y avanzar automáticamente al ganador.</span>
      </div>
      <span class="text-xs text-orange-300/80">Recuerda usar "Exportar HTML con Resultados" para publicar en tu web</span>
    </div>
  </div>

  <!-- Contenido Principal -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- PESTAÑA 1: WINNER BRACKET -->
    <section id="view-winner" class="space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-bgCard border border-borderDark rounded-xl p-4">
        <div>
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-accent"></span>
            WINNER BRACKET — LLAVE SUPERIOR
          </h2>
          <p class="text-xs sm:text-sm text-gray-400 mt-0.5">
            Quarterfinals en formato <strong class="text-gray-200">BO2 (Best of Two)</strong> • Semifinals y WB Finals en formato <strong class="text-accent">BO3 (Best of Three)</strong>.
          </p>
        </div>
        <div class="flex items-center gap-2 text-xs text-gray-300 bg-bgBase px-3 py-2 rounded-lg border border-borderDark font-semibold">
          <span>8 Clasificados en 1.º puesto</span>
        </div>
      </div>

      <div class="bg-bgCard border border-borderDark rounded-xl p-4 sm:p-6 overflow-x-auto bracket-scroll shadow-xl">
        <div id="winnerBracketContainer" class="min-w-[880px]"></div>
      </div>
    </section>

    <!-- PESTAÑA 2: LOSER BRACKET -->
    <section id="view-loser" class="hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-bgCard border border-borderDark rounded-xl p-4">
        <div>
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
            LOSER BRACKET — LLAVE INFERIOR
          </h2>
          <p class="text-xs sm:text-sm text-gray-400 mt-0.5">
            Round 1 en formato <strong class="text-gray-200">BO2 (Best of Two)</strong> • LB Semifinals y LB Finals en formato <strong class="text-accent">BO3 (Best of Three)</strong>.
          </p>
        </div>
        <div class="flex items-center gap-2 text-xs text-gray-300 bg-bgBase px-3 py-2 rounded-lg border border-borderDark font-semibold">
          <span>8 Clasificados en 2.º puesto</span>
        </div>
      </div>

      <div class="bg-bgCard border border-borderDark rounded-xl p-4 sm:p-6 overflow-x-auto bracket-scroll shadow-xl">
        <div id="loserBracketContainer" class="min-w-[880px]"></div>
      </div>
    </section>

    <!-- PESTAÑA 3: GRAN FINAL -->
    <section id="view-grandfinal" class="hidden space-y-6">
      <div class="bg-bgCard border border-borderDark rounded-xl p-5 sm:p-8 text-center shadow-xl">
        <span class="inline-block px-3 py-1 rounded-full bg-accent/15 border border-accent/40 text-accent text-xs font-bold uppercase tracking-wider mb-2">
          Duelo Definitivo por el Título
        </span>
        <h2 class="font-esports text-3xl sm:text-4xl font-bold text-white tracking-wide">
          GRAN FINAL — TORNEO RIKA CUP
        </h2>
        <p class="text-xs sm:text-sm text-gray-400 mt-1 max-w-xl mx-auto">
          El campeón del <strong class="text-white">Winner Bracket</strong> se enfrenta al campeón del <strong class="text-white">Loser Bracket</strong>.
        </p>

        <!-- Selector BO3 / BO5 visible solo para Admin -->
        <div id="gfFormatAdminControl" class="hidden mt-4 inline-flex items-center gap-2 bg-bgBase border border-borderDark px-3.5 py-2 rounded-xl">
          <span class="text-xs font-bold text-gray-400">Formato Gran Final:</span>
          <button type="button" onclick="setGrandFinalFormat('BO3')" id="btnGfBo3" class="px-3 py-1 rounded-md text-xs font-extrabold bg-accent text-white cursor-pointer transition-colors">BO3</button>
          <button type="button" onclick="setGrandFinalFormat('BO5')" id="btnGfBo5" class="px-3 py-1 rounded-md text-xs font-extrabold bg-bgSlot text-gray-300 hover:text-white cursor-pointer transition-colors">BO5</button>
        </div>

        <div id="grandFinalContainer" class="mt-6 max-w-2xl mx-auto"></div>
      </div>
    </section>

    <!-- PESTAÑA 4: FASE DE GRUPOS -->
    <section id="view-groups" class="hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-bgCard border border-borderDark rounded-xl p-4">
        <div>
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white">
            FASE DE GRUPOS (A – H) — RESULTADOS FINALES
          </h2>
          <p class="text-xs sm:text-sm text-gray-400 mt-0.5">
            Resumen oficial de clasificación tras las fechas de grupos y desempates.
          </p>
        </div>
        <div class="flex flex-wrap gap-2 text-xs">
          <span class="px-2.5 py-1 rounded-md bg-accent/20 text-orange-300 border border-accent/40 font-semibold">1.º Winner Bracket</span>
          <span class="px-2.5 py-1 rounded-md bg-amber-500/15 text-amber-300 border border-amber-500/30 font-semibold">2.º Loser Bracket</span>
          <span class="px-2.5 py-1 rounded-md bg-gray-800/80 text-gray-400 border border-gray-700 font-semibold">Eliminados</span>
        </div>
      </div>

      <div id="groupsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

  </main>

  <!-- Pie de Página -->
  <footer class="border-t border-borderDark bg-[#0e121a] py-4 px-4 text-center text-xs text-gray-500">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
      <span>ⓘ El bracket oficial se actualiza conforme avanza la competición.</span>
      <span class="text-gray-400 font-semibold">TORNEO RIKA CUP • PLAYOFFS BO2 / BO3</span>
    </div>
  </footer>

  <!-- MODAL CONTRASEÑA MODO ADMIN -->
  <div id="adminPasswordModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-bgCard border border-borderDark rounded-2xl max-w-sm w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between border-b border-borderDark pb-3">
        <div class="flex items-center gap-2">
          <span class="text-accent text-lg">🔐</span>
          <h3 class="font-esports text-xl font-bold text-white">Acceso Modo Admin</h3>
        </div>
        <button type="button" onclick="closeAdminPasswordModal()" class="w-8 h-8 rounded-lg bg-bgSlot hover:bg-bgSlotHover text-gray-400 hover:text-white flex items-center justify-center cursor-pointer">✕</button>
      </div>

      <form onsubmit="submitAdminPassword(event)" class="mt-4 space-y-4">
        <div>
          <label for="adminPasswordInput" class="block text-xs font-semibold text-gray-400 mb-1.5">
            Ingresa la contraseña de administrador:
          </label>
          <div class="relative">
            <input id="adminPasswordInput" type="password" autocomplete="off" placeholder="Contraseña..." class="w-full bg-bgBase border border-borderDark rounded-xl px-3.5 py-2.5 pr-11 text-sm font-bold text-white focus:outline-none focus:border-accent" />
            <button type="button" onclick="togglePasswordVisibility()" id="togglePassEyeBtn" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-xs font-semibold text-gray-400 hover:text-white px-1.5 py-1 rounded cursor-pointer" title="Mostrar/Ocultar contraseña">
              👁️
            </button>
          </div>
          <p id="adminPasswordError" class="hidden mt-2 text-xs font-bold text-red-400 bg-red-950/50 border border-red-800/60 rounded-lg px-3 py-2">
            ❌ Contraseña incorrecta. Acceso denegado.
          </p>
        </div>

        <div class="flex items-center justify-end gap-2.5 pt-1">
          <button type="button" onclick="closeAdminPasswordModal()" class="px-4 py-2 rounded-lg text-sm font-semibold bg-bgSlot hover:bg-bgSlotHover text-gray-300 cursor-pointer">
            Cancelar
          </button>
          <button type="submit" class="px-5 py-2 rounded-lg text-sm font-bold bg-accent hover:bg-accentHover text-white shadow-lg shadow-accent/25 cursor-pointer">
            Desbloquear
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL EDITOR DE MARCADORES -->
  <div id="scoreModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-bgCard border border-borderDark rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between border-b border-borderDark pb-3">
        <div>
          <span id="modalMatchFormat" class="text-xs font-bold text-accent uppercase tracking-wider">BO2</span>
          <h3 id="modalMatchTitle" class="font-esports text-xl font-bold text-white">Editar Resultado</h3>
        </div>
        <button type="button" onclick="closeScoreModal()" class="w-8 h-8 rounded-lg bg-bgSlot hover:bg-bgSlotHover text-gray-400 hover:text-white flex items-center justify-center cursor-pointer">✕</button>
      </div>

      <div class="mt-5 space-y-4">
        <!-- Equipo 1 -->
        <div class="flex items-center justify-between bg-bgBase p-3 rounded-xl border border-borderDark">
          <div class="flex items-center gap-2.5 min-w-0">
            <span id="modalSeed1" class="px-2 py-0.5 rounded bg-bgSlot text-xs font-bold text-gray-400">1</span>
            <span id="modalTeam1" class="font-bold text-white truncate">EQUIPO 1</span>
          </div>
          <input id="modalScore1" type="number" min="0" max="5" value="0" class="w-16 text-center font-black text-lg bg-bgSlot border border-borderDark rounded-lg py-1.5 text-white focus:outline-none focus:border-accent" />
        </div>

        <!-- Equipo 2 -->
        <div class="flex items-center justify-between bg-bgBase p-3 rounded-xl border border-borderDark">
          <div class="flex items-center gap-2.5 min-w-0">
            <span id="modalSeed2" class="px-2 py-0.5 rounded bg-bgSlot text-xs font-bold text-gray-400">2</span>
            <span id="modalTeam2" class="font-bold text-white truncate">EQUIPO 2</span>
          </div>
          <input id="modalScore2" type="number" min="0" max="5" value="0" class="w-16 text-center font-black text-lg bg-bgSlot border border-borderDark rounded-lg py-1.5 text-white focus:outline-none focus:border-accent" />
        </div>

        <!-- Selector desempate BO2 / avance manual -->
        <div class="bg-bgBase p-3 rounded-xl border border-borderDark">
          <label for="modalWinnerSelect" class="block text-xs font-semibold text-gray-400 mb-2">
            Ganador que avanza (si empatan 1-1 en BO2, elige desempate por puntos):
          </label>
          <select id="modalWinnerSelect" class="w-full bg-bgSlot border border-borderDark rounded-lg px-3 py-2 text-sm font-semibold text-white focus:outline-none focus:border-accent">
            <option value="auto">Automático (por mayor marcador)</option>
            <option value="1">Avanza Equipo 1</option>
            <option value="2">Avanza Equipo 2</option>
            <option value="none">Sin definir aún</option>
          </select>
        </div>
      </div>

      <div class="mt-6 flex items-center justify-end gap-2.5">
        <button type="button" onclick="closeScoreModal()" class="px-4 py-2 rounded-lg text-sm font-semibold bg-bgSlot hover:bg-bgSlotHover text-gray-300 cursor-pointer">
          Cancelar
        </button>
        <button type="button" onclick="saveMatchScore()" class="px-5 py-2 rounded-lg text-sm font-bold bg-accent hover:bg-accentHover text-white shadow-lg shadow-accent/25 cursor-pointer">
          Guardar y Avanzar
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL DE CONFIRMACIÓN DE REINICIO -->
  <div id="resetModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-bgCard border border-borderDark rounded-2xl max-w-sm w-full p-6 shadow-2xl">
      <h3 class="font-esports text-xl font-bold text-white">¿Reiniciar todos los marcadores?</h3>
      <p class="text-xs sm:text-sm text-gray-400 mt-2">
        Se borrarán los puntajes ingresados en Winner Bracket, Loser Bracket y Gran Final, volviendo a los cruces iniciales.
      </p>
      <div class="mt-5 flex justify-end gap-2.5">
        <button type="button" onclick="closeResetModal()" class="px-4 py-2 rounded-lg text-sm font-semibold bg-bgSlot hover:bg-bgSlotHover text-gray-300 cursor-pointer">
          Cancelar
        </button>
        <button type="button" onclick="confirmResetTournament()" class="px-4 py-2 rounded-lg text-sm font-bold bg-red-600 hover:bg-red-500 text-white cursor-pointer">
          Sí, reiniciar
        </button>
      </div>
    </div>
  </div>

  <!-- Datos Embebidos para Exportación Limpia -->
  <script id="embeddedTournamentState" type="application/json">null</script>

  <!-- Lógica Principal de la Aplicación -->
  <script>
    const ADMIN_PASSWORD_CODE = 'SUZUNE3510';
    const STORAGE_KEY = 'rikacup_playoffs_state_v2';

    let isAdmin = false;
    let activeEditMatchId = null;

    // Datos oficiales de la Fase de Grupos (A-H)
    const GROUPS_DATA = [
      {
        group: 'GRUPO A',
        first: 'TARGARYEN',
        second: 'NIGHTMARE',
        eliminated: ['RANGERS', 'MUZHAM'],
        note: 'Nightmare > Muzham (Ronda 3)'
      },
      {
        group: 'GRUPO B',
        first: 'KATARTICO',
        second: 'UNREAL',
        eliminated: ['300JR', 'FANG'],
        note: 'Katartico > Unreal (Duelo invictos)'
      },
      {
        group: 'GRUPO C',
        first: 'AKATSUKI',
        second: 'VILAND',
        eliminated: ['BETTER LUCK NEXT TIME', 'DARK MATTER'],
        note: 'Viland > DMT (Ronda 3)'
      },
      {
        group: 'GRUPO D',
        first: 'HEROIC',
        second: 'BREAKCORE',
        eliminated: ['SELYNZ', 'HABLALO CLARO'],
        note: 'Breakcore > Hablalo Claro (Ronda 3)'
      },
      {
        group: 'GRUPO E',
        first: 'UMM',
        second: 'THE DONUTS',
        eliminated: ['KOWITAS', 'LOST IN THE CLOUD'],
        note: 'UMM > The Donuts (Duelo invictos)'
      },
      {
        group: 'GRUPO F',
        first: 'KING OF THE ZONE',
        second: 'HAPPY DAYZ',
        eliminated: ['SADBOYZ NG', 'ALLIANCE'],
        note: 'Happy Dayz > Alliance (Ronda 3)'
      },
      {
        group: 'GRUPO G',
        first: 'ETHEREAL',
        second: 'SIGMA MALES',
        eliminated: ['CAUCETTE', 'U. SIDERAL CARRIÓN'],
        note: 'Sigma Males > U. Sideral Carrión'
      },
      {
        group: 'GRUPO H',
        first: 'GOZUS CORP',
        second: 'ESTOY COMO EL AJI',
        eliminated: ['DL', 'ABBYS'],
        note: 'Gozus Corp > Estoy como el ají'
      }
    ];

    // Estado inicial de Playoffs
    function getDefaultState() {
      return {
        gfFormat: 'BO3',
        matches: {
          // Winner Bracket - Quarterfinals (BO2)
          wb_qf1: {
            id: 'wb_qf1',
            label: 'WB 1 • Quarterfinal',
            format: 'BO2',
            seed1: 'A1',
            team1: 'TARGARYEN',
            score1: 0,
            seed2: 'E1',
            team2: 'UMM',
            score2: 0,
            winner: null,
            nextMatch: 'wb_sf1',
            nextSlot: 1
          },
          wb_qf2: {
            id: 'wb_qf2',
            label: 'WB 2 • Quarterfinal',
            format: 'BO2',
            seed1: 'B1',
            team1: 'KATARTICO',
            score1: 0,
            seed2: 'F1',
            team2: 'KING OF THE ZONE',
            score2: 0,
            winner: null,
            nextMatch: 'wb_sf1',
            nextSlot: 2
          },
          wb_qf3: {
            id: 'wb_qf3',
            label: 'WB 3 • Quarterfinal',
            format: 'BO2',
            seed1: 'C1',
            team1: 'AKATSUKI',
            score1: 0,
            seed2: 'G1',
            team2: 'ETHEREAL',
            score2: 0,
            winner: null,
            nextMatch: 'wb_sf2',
            nextSlot: 1
          },
          wb_qf4: {
            id: 'wb_qf4',
            label: 'WB 4 • Quarterfinal',
            format: 'BO2',
            seed1: 'D1',
            team1: 'HEROIC',
            score1: 0,
            seed2: 'H1',
            team2: 'GOZUS CORP',
            score2: 0,
            winner: null,
            nextMatch: 'wb_sf2',
            nextSlot: 2
          },

          // Winner Bracket - Semifinals (BO3)
          wb_sf1: {
            id: 'wb_sf1',
            label: 'WB Semifinal 1',
            format: 'BO3',
            seed1: 'WB1',
            team1: 'Por definir',
            score1: 0,
            seed2: 'WB2',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'wb_final',
            nextSlot: 1
          },
          wb_sf2: {
            id: 'wb_sf2',
            label: 'WB Semifinal 2',
            format: 'BO3',
            seed1: 'WB3',
            team1: 'Por definir',
            score1: 0,
            seed2: 'WB4',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'wb_final',
            nextSlot: 2
          },

          // Winner Bracket - Final (BO3)
          wb_final: {
            id: 'wb_final',
            label: 'WB Finals',
            format: 'BO3',
            seed1: 'SF1',
            team1: 'Por definir',
            score1: 0,
            seed2: 'SF2',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'grand_final',
            nextSlot: 1
          },

          // Loser Bracket - Round 1 (BO2)
          lb_r1: {
            id: 'lb_r1',
            label: 'LB 1 • Round 1',
            format: 'BO2',
            seed1: 'A2',
            team1: 'NIGHTMARE',
            score1: 0,
            seed2: 'E2',
            team2: 'THE DONUTS',
            score2: 0,
            winner: null,
            nextMatch: 'lb_sf1',
            nextSlot: 1
          },
          lb_r2: {
            id: 'lb_r2',
            label: 'LB 2 • Round 1',
            format: 'BO2',
            seed1: 'B2',
            team1: 'UNREAL',
            score1: 0,
            seed2: 'F2',
            team2: 'HAPPY DAYZ',
            score2: 0,
            winner: null,
            nextMatch: 'lb_sf1',
            nextSlot: 2
          },
          lb_r3: {
            id: 'lb_r3',
            label: 'LB 3 • Round 1',
            format: 'BO2',
            seed1: 'C2',
            team1: 'VILAND',
            score1: 0,
            seed2: 'G2',
            team2: 'SIGMA MALES',
            score2: 0,
            winner: null,
            nextMatch: 'lb_sf2',
            nextSlot: 1
          },
          lb_r4: {
            id: 'lb_r4',
            label: 'LB 4 • Round 1',
            format: 'BO2',
            seed1: 'D2',
            team1: 'BREAKCORE',
            score1: 0,
            seed2: 'H2',
            team2: 'ESTOY COMO EL AJI',
            score2: 0,
            winner: null,
            nextMatch: 'lb_sf2',
            nextSlot: 2
          },

          // Loser Bracket - Semifinals (BO3)
          lb_sf1: {
            id: 'lb_sf1',
            label: 'LB Semifinal 1',
            format: 'BO3',
            seed1: 'LB1',
            team1: 'Por definir',
            score1: 0,
            seed2: 'LB2',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'lb_final',
            nextSlot: 1
          },
          lb_sf2: {
            id: 'lb_sf2',
            label: 'LB Semifinal 2',
            format: 'BO3',
            seed1: 'LB3',
            team1: 'Por definir',
            score1: 0,
            seed2: 'LB4',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'lb_final',
            nextSlot: 2
          },

          // Loser Bracket - Final (BO3)
          lb_final: {
            id: 'lb_final',
            label: 'LB Finals',
            format: 'BO3',
            seed1: 'SF1',
            team1: 'Por definir',
            score1: 0,
            seed2: 'SF2',
            team2: 'Por definir',
            score2: 0,
            winner: null,
            nextMatch: 'grand_final',
            nextSlot: 2
          },

          // Gran Final
          grand_final: {
            id: 'grand_final',
            label: 'GRAN FINAL',
            format: 'BO3',
            seed1: 'WB',
            team1: 'Campeón Winner Bracket',
            score1: 0,
            seed2: 'LB',
            team2: 'Campeón Loser Bracket',
            score2: 0,
            winner: null,
            nextMatch: null,
            nextSlot: null
          }
        }
      };
    }

    // Cargar estado desde HTML embebido o localStorage
    function loadTournamentState() {
      try {
        const embeddedEl = document.getElementById('embeddedTournamentState');
        if (embeddedEl && embeddedEl.textContent.trim() !== 'null' && embeddedEl.textContent.trim() !== '') {
          const parsedEmbedded = JSON.parse(embeddedEl.textContent);
          if (parsedEmbedded && parsedEmbedded.matches) {
            return parsedEmbedded;
          }
        }
      } catch (e) {
        console.warn('No se pudo leer el estado embebido:', e);
      }

      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsedSaved = JSON.parse(saved);
          if (parsedSaved && parsedSaved.matches) {
            return parsedSaved;
          }
        }
      } catch (e) {
        console.warn('No se pudo leer localStorage:', e);
      }

      return getDefaultState();
    }

    let tournamentState = loadTournamentState();

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(tournamentState));
      } catch (e) {
        console.warn('No se pudo guardar en localStorage:', e);
      }
    }

    // Toast notification helper
    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const colors = type === 'error'
        ? 'bg-red-950/95 border-red-500/60 text-red-200'
        : type === 'success'
        ? 'bg-emerald-950/95 border-emerald-500/60 text-emerald-200'
        : 'bg-[#1a202e]/95 border-accent/60 text-orange-100';

      toast.className = `pointer-events-auto px-4 py-3 rounded-xl border shadow-2xl text-xs sm:text-sm font-semibold backdrop-blur-md transition-all duration-300 ${colors}`;
      toast.textContent = message;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(8px)';
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    // Cambio de pestañas
    function switchTab(tabName) {
      const views = ['winner', 'loser', 'grandfinal', 'groups'];
      views.forEach((v) => {
        const viewEl = document.getElementById(`view-${v}`);
        const tabEl = document.getElementById(`tab-${v}`);
        if (v === tabName) {
          viewEl.classList.remove('hidden');
          tabEl.classList.add('border-accent', 'text-white');
          tabEl.classList.remove('border-transparent', 'text-gray-400');
        } else {
          viewEl.classList.add('hidden');
          tabEl.classList.remove('border-accent', 'text-white');
          tabEl.classList.add('border-transparent', 'text-gray-400');
        }
      });
    }

    // Autenticación Modo Admin
    function openAdminPasswordModal() {
      const modal = document.getElementById('adminPasswordModal');
      const input = document.getElementById('adminPasswordInput');
      const err = document.getElementById('adminPasswordError');
      input.value = '';
      input.type = 'password';
      document.getElementById('togglePassEyeBtn').textContent = '👁️';
      err.classList.add('hidden');
      modal.classList.remove('hidden');
      setTimeout(() => input.focus(), 50);
    }

    function closeAdminPasswordModal() {
      document.getElementById('adminPasswordModal').classList.add('hidden');
    }

    function togglePasswordVisibility() {
      const input = document.getElementById('adminPasswordInput');
      const btn = document.getElementById('togglePassEyeBtn');
      if (input.type === 'password') {
        input.type = 'text';
        btn.textContent = '🙈';
      } else {
        input.type = 'password';
        btn.textContent = '👁️';
      }
    }

    function submitAdminPassword(event) {
      event.preventDefault();
      const input = document.getElementById('adminPasswordInput');
      const err = document.getElementById('adminPasswordError');

      if (input.value.trim() === ADMIN_PASSWORD_CODE) {
        isAdmin = true;
        closeAdminPasswordModal();
        updateAdminUI();
        renderAll();
        showToast('🔓 Modo Admin desbloqueado correctamente.', 'success');
      } else {
        err.classList.remove('hidden');
        input.focus();
        input.select();
      }
    }

    function logoutAdmin() {
      isAdmin = false;
      closeScoreModal();
      updateAdminUI();
      renderAll();
      showToast('🔒 Sesión de Admin cerrada.');
    }

    function updateAdminUI() {
      const openBtn = document.getElementById('openAdminLoginBtn');
      const activeBadge = document.getElementById('adminActiveBadge');
      const exportBtn = document.getElementById('exportHtmlBtn');
      const resetBtn = document.getElementById('resetBtn');
      const logoutBtn = document.getElementById('logoutAdminBtn');
      const banner = document.getElementById('adminBanner');
      const gfControl = document.getElementById('gfFormatAdminControl');

      if (isAdmin) {
        openBtn.classList.add('hidden');
        activeBadge.classList.remove('hidden');
        activeBadge.classList.add('inline-flex');
        exportBtn.classList.remove('hidden');
        resetBtn.classList.remove('hidden');
        logoutBtn.classList.remove('hidden');
        banner.classList.remove('hidden');
        gfControl.classList.remove('hidden');
        gfControl.classList.add('inline-flex');
      } else {
        openBtn.classList.remove('hidden');
        activeBadge.classList.add('hidden');
        activeBadge.classList.remove('inline-flex');
        exportBtn.classList.add('hidden');
        resetBtn.classList.add('hidden');
        logoutBtn.classList.add('hidden');
        banner.classList.add('hidden');
        gfControl.classList.add('hidden');
        gfControl.classList.remove('inline-flex');
      }
    }

    // Exportar HTML actualizado con estado embebido de forma segura
    function exportUpdatedHTML() {
      if (!isAdmin) return;

      // Clonamos el documento actual para dejarlo en modo espectador limpio
      const docClone = document.documentElement.cloneNode(true);

      // Restablecer estado visual de modales y controles admin en el clon
      const idsToHide = [
        'adminBanner',
        'exportHtmlBtn',
        'resetBtn',
        'logoutAdminBtn',
        'adminPasswordModal',
        'scoreModal',
        'resetModal'
      ];
      idsToHide.forEach((id) => {
        const el = docClone.querySelector(`#${id}`);
        if (el) el.classList.add('hidden');
      });

      const badgeClone = docClone.querySelector('#adminActiveBadge');
      if (badgeClone) {
        badgeClone.classList.add('hidden');
        badgeClone.classList.remove('inline-flex');
      }

      const gfCtrlClone = docClone.querySelector('#gfFormatAdminControl');
      if (gfCtrlClone) {
        gfCtrlClone.classList.add('hidden');
        gfCtrlClone.classList.remove('inline-flex');
      }

      const loginBtnClone = docClone.querySelector('#openAdminLoginBtn');
      if (loginBtnClone) {
        loginBtnClone.classList.remove('hidden');
      }

      // Inyectar JSON seguro dentro de #embeddedTournamentState escapando '</'
      const embeddedScriptClone = docClone.querySelector('#embeddedTournamentState');
      if (embeddedScriptClone) {
        const safeJson = JSON.stringify(tournamentState).replace(/<\//g, '<\\/');
        embeddedScriptClone.textContent = safeJson;
      }

      const finalHtml = '<!DOCTYPE html>\n' + docClone.outerHTML;
      const blob = new Blob([finalHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);

      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      showToast('⬇ Archivo index.html descargado con todos los resultados.', 'success');
    }

    // Reiniciar torneo
    function openResetModal() {
      if (!isAdmin) return;
      document.getElementById('resetModal').classList.remove('hidden');
    }

    function closeResetModal() {
      document.getElementById('resetModal').classList.add('hidden');
    }

    function confirmResetTournament() {
      tournamentState = getDefaultState();
      const embeddedEl = document.getElementById('embeddedTournamentState');
      if (embeddedEl) embeddedEl.textContent = 'null';
      saveState();
      closeResetModal();
      renderAll();
      showToast('↺ Torneo reiniciado a los cruces iniciales.');
    }

    // Formato Gran Final (BO3 / BO5)
    function setGrandFinalFormat(fmt) {
      if (!isAdmin) return;
      tournamentState.gfFormat = fmt;
      tournamentState.matches.grand_final.format = fmt;
      saveState();
      renderGrandFinal();
      showToast(`Formato de Gran Final cambiado a ${fmt}.`);
    }

    // Limpiar en cascada si cambia un ganador previo
    function clearDownstream(matchId) {
      const m = tournamentState.matches[matchId];
      if (!m || !m.nextMatch) return;

      const nextM = tournamentState.matches[m.nextMatch];
      if (!nextM) return;

      const defaultNext = getDefaultState().matches[m.nextMatch];
      if (m.nextSlot === 1) {
        nextM.team1 = defaultNext.team1;
        nextM.seed1 = defaultNext.seed1;
      } else {
        nextM.team2 = defaultNext.team2;
        nextM.seed2 = defaultNext.seed2;
      }
      nextM.score1 = 0;
      nextM.score2 = 0;
      nextM.winner = null;

      clearDownstream(m.nextMatch);
    }

    // Avanzar ganador a la siguiente ronda
    function propagateWinner(matchId) {
      const m = tournamentState.matches[matchId];
      if (!m || !m.nextMatch) return;

      const nextM = tournamentState.matches[m.nextMatch];
      if (!nextM) return;

      const defaultNext = getDefaultState().matches[m.nextMatch];

      if (m.winner === 1) {
        if (m.nextSlot === 1) {
          nextM.team1 = m.team1;
          nextM.seed1 = m.seed1;
        } else {
          nextM.team2 = m.team1;
          nextM.seed2 = m.seed1;
        }
      } else if (m.winner === 2) {
        if (m.nextSlot === 1) {
          nextM.team1 = m.team2;
          nextM.seed1 = m.seed2;
        } else {
          nextM.team2 = m.team2;
          nextM.seed2 = m.seed2;
        }
      } else {
        if (m.nextSlot === 1) {
          nextM.team1 = defaultNext.team1;
          nextM.seed1 = defaultNext.seed1;
        } else {
          nextM.team2 = defaultNext.team2;
          nextM.seed2 = defaultNext.seed2;
        }
      }
    }

    // Modal de edición de marcador
    function openScoreModal(matchId) {
      if (!isAdmin) return;
      const m = tournamentState.matches[matchId];
      if (!m) return;

      activeEditMatchId = matchId;
      document.getElementById('modalMatchFormat').textContent = `${m.label} • ${m.format}`;
      document.getElementById('modalMatchTitle').textContent = `${m.team1} vs ${m.team2}`;
      document.getElementById('modalSeed1').textContent = m.seed1;
      document.getElementById('modalTeam1').textContent = m.team1;
      document.getElementById('modalScore1').value = m.score1;

      document.getElementById('modalSeed2').textContent = m.seed2;
      document.getElementById('modalTeam2').textContent = m.team2;
      document.getElementById('modalScore2').value = m.score2;

      const selectEl = document.getElementById('modalWinnerSelect');
      selectEl.options[1].text = `Avanza ${m.team1}`;
      selectEl.options[2].text = `Avanza ${m.team2}`;

      if (m.winner === 1 && m.score1 === m.score2) {
        selectEl.value = '1';
      } else if (m.winner === 2 && m.score1 === m.score2) {
        selectEl.value = '2';
      } else {
        selectEl.value = 'auto';
      }

      document.getElementById('scoreModal').classList.remove('hidden');
    }

    function closeScoreModal() {
      document.getElementById('scoreModal').classList.add('hidden');
      activeEditMatchId = null;
    }

    function saveMatchScore() {
      if (!isAdmin || !activeEditMatchId) return;
      const m = tournamentState.matches[activeEditMatchId];
      if (!m) return;

      const s1 = Math.max(0, parseInt(document.getElementById('modalScore1').value, 10) || 0);
      const s2 = Math.max(0, parseInt(document.getElementById('modalScore2').value, 10) || 0);
      const mode = document.getElementById('modalWinnerSelect').value;

      const previousWinner = m.winner;
      let newWinner = null;

      if (mode === '1') {
        newWinner = 1;
      } else if (mode === '2') {
        newWinner = 2;
      } else if (mode === 'none') {
        newWinner = null;
      } else {
        if (s1 > s2) newWinner = 1;
        else if (s2 > s1) newWinner = 2;
        else newWinner = null;
      }

      m.score1 = s1;
      m.score2 = s2;
      m.winner = newWinner;

      if (previousWinner !== newWinner) {
        clearDownstream(m.id);
      }
      propagateWinner(m.id);

      saveState();
      closeScoreModal();
      renderAll();
      showToast(`✔ Marcador actualizado: ${m.team1} ${s1} - ${s2} ${m.team2}`, 'success');
    }

    // Construcción visual de una tarjeta de duelo
    function createMatchCardHTML(matchId, extraClasses = '') {
      const m = tournamentState.matches[matchId];
      const w1 = m.winner === 1;
      const w2 = m.winner === 2;
      const clickableClass = isAdmin
        ? 'cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40'
        : 'cursor-default';

      const clickAttr = isAdmin ? `onclick="openScoreModal('${m.id}')"` : '';

      const isPlaceholder1 = m.team1 === 'Por definir' || m.team1.startsWith('Campeón');
      const isPlaceholder2 = m.team2 === 'Por definir' || m.team2.startsWith('Campeón');

      return `
        <div ${clickAttr} class="bg-bgSlot border ${m.winner ? 'border-accent/50' : 'border-borderDark'} rounded-xl overflow-hidden transition-all select-none ${clickableClass} ${extraClasses}">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">${m.label}</span>
            <span class="${m.format === 'BO3' || m.format === 'BO5' ? 'text-accent' : 'text-gray-400'}">${m.format}</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ${w1 ? 'bg-accent/15' : ''}">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold ${w1 ? 'text-accent' : 'text-gray-400'} shrink-0">${m.seed1}</span>
              <span class="text-xs sm:text-sm font-bold truncate ${w1 ? 'text-white' : isPlaceholder1 ? 'text-gray-500 italic' : 'text-gray-200'}">${m.team1}</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 ${w1 ? 'bg-accent text-white' : 'bg-[#0e121a] text-gray-400'}">
              ${m.score1}
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ${w2 ? 'bg-accent/15' : ''}">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold ${w2 ? 'text-accent' : 'text-gray-400'} shrink-0">${m.seed2}</span>
              <span class="text-xs sm:text-sm font-bold truncate ${w2 ? 'text-white' : isPlaceholder2 ? 'text-gray-500 italic' : 'text-gray-200'}">${m.team2}</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 ${w2 ? 'bg-accent text-white' : 'bg-[#0e121a] text-gray-400'}">
              ${m.score2}
            </span>
          </div>
        </div>
      `;
    }

    // Renderizar árbol de 3 rondas (Quarterfinals/R1 -> Semifinals -> Finals)
    function renderBracketTree(containerId, round1Ids, sfIds, finalId, headers) {
      const container = document.getElementById(containerId);
      const topPairHasWinner = Boolean(tournamentState.matches[round1Ids[0]].winner || tournamentState.matches[round1Ids[1]].winner);
      const bottomPairHasWinner = Boolean(tournamentState.matches[round1Ids[2]].winner || tournamentState.matches[round1Ids[3]].winner);
      const sfPairHasWinner = Boolean(tournamentState.matches[sfIds[0]].winner || tournamentState.matches[sfIds[1]].winner);

      container.innerHTML = `
        <div class="grid grid-cols-3 gap-12">
          <!-- Columna 1: Ronda 1 / Cuartos -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-gray-300">${headers[0]}</span>
            </div>

            <div class="flex-1 flex flex-col justify-between gap-8">
              <!-- Par Superior -->
              <div class="space-y-4 bracket-pair-line ${topPairHasWinner ? 'has-winner' : ''}">
                ${createMatchCardHTML(round1Ids[0], `connector-right ${tournamentState.matches[round1Ids[0]].winner ? 'active-line' : ''}`)}
                ${createMatchCardHTML(round1Ids[1], `connector-right ${tournamentState.matches[round1Ids[1]].winner ? 'active-line' : ''}`)}
              </div>

              <!-- Par Inferior -->
              <div class="space-y-4 bracket-pair-line ${bottomPairHasWinner ? 'has-winner' : ''}">
                ${createMatchCardHTML(round1Ids[2], `connector-right ${tournamentState.matches[round1Ids[2]].winner ? 'active-line' : ''}`)}
                ${createMatchCardHTML(round1Ids[3], `connector-right ${tournamentState.matches[round1Ids[3]].winner ? 'active-line' : ''}`)}
              </div>
            </div>
          </div>

          <!-- Columna 2: Semifinales -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">${headers[1]}</span>
            </div>

            <div class="flex-1 flex flex-col justify-around py-8 bracket-pair-line ${sfPairHasWinner ? 'has-winner' : ''}">
              ${createMatchCardHTML(sfIds[0], `connector-right ${tournamentState.matches[sfIds[0]].winner ? 'active-line' : ''}`)}
              ${createMatchCardHTML(sfIds[1], `connector-right ${tournamentState.matches[sfIds[1]].winner ? 'active-line' : ''}`)}
            </div>
          </div>

          <!-- Columna 3: Final de Llave -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">${headers[2]}</span>
            </div>

            <div class="flex-1 flex flex-col justify-center">
              ${createMatchCardHTML(finalId)}
            </div>
          </div>
        </div>
      `;
    }

    function renderWinnerBracket() {
      renderBracketTree(
        'winnerBracketContainer',
        ['wb_qf1', 'wb_qf2', 'wb_qf3', 'wb_qf4'],
        ['wb_sf1', 'wb_sf2'],
        'wb_final',
        ['QUARTERFINALS (BO2)', 'SEMIFINALS (BO3)', 'WB FINALS (BO3)']
      );
    }

    function renderLoserBracket() {
      renderBracketTree(
        'loserBracketContainer',
        ['lb_r1', 'lb_r2', 'lb_r3', 'lb_r4'],
        ['lb_sf1', 'lb_sf2'],
        'lb_final',
        ['ROUND 1 (BO2)', 'LB SEMIFINALS (BO3)', 'LB FINALS (BO3)']
      );
    }

    function renderGrandFinal() {
      const gf = tournamentState.matches.grand_final;
      gf.format = tournamentState.gfFormat;

      // Actualizar botones de formato admin
      const btnBo3 = document.getElementById('btnGfBo3');
      const btnBo5 = document.getElementById('btnGfBo5');
      if (btnBo3 && btnBo5) {
        if (tournamentState.gfFormat === 'BO3') {
          btnBo3.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-accent text-white cursor-pointer transition-colors';
          btnBo5.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-bgSlot text-gray-300 hover:text-white cursor-pointer transition-colors';
        } else {
          btnBo5.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-accent text-white cursor-pointer transition-colors';
          btnBo3.className = 'px-3 py-1 rounded-md text-xs font-extrabold bg-bgSlot text-gray-300 hover:text-white cursor-pointer transition-colors';
        }
      }

      let championBanner = '';
      if (gf.winner === 1 || gf.winner === 2) {
        const championName = gf.winner === 1 ? gf.team1 : gf.team2;
        championBanner = `
          <div class="mt-6 p-5 rounded-2xl bg-gradient-to-r from-accent/20 via-amber-500/20 to-accent/20 border border-accent shadow-xl">
            <div class="text-xs font-bold uppercase tracking-widest text-accent">👑 CAMPEÓN OFICIAL TORNEO RIKA CUP 👑</div>
            <div class="font-esports text-3xl sm:text-4xl font-bold text-white mt-1 tracking-wide">${championName}</div>
          </div>
        `;
      }

      const container = document.getElementById('grandFinalContainer');
      container.innerHTML = `
        <div class="text-left">
          ${createMatchCardHTML('grand_final', 'shadow-2xl')}
        </div>
        ${championBanner}
      `;
    }

    function renderGroups() {
      const grid = document.getElementById('groupsGrid');
      grid.innerHTML = GROUPS_DATA.map((g) => `
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">${g.group}</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">${g.first}</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">${g.second}</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                ${g.eliminated.map((team) => `
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">${team}</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            ${g.note}
          </div>
        </div>
      `).join('');
    }

    function renderAll() {
      renderWinnerBracket();
      renderLoserBracket();
      renderGrandFinal();
      renderGroups();
    }

    // Inicialización al cargar la página
    window.addEventListener('DOMContentLoaded', () => {
      updateAdminUI();
      renderAll();
    });
  </script>
</body>
</html>
