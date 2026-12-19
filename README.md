[index.html](https://github.com/user-attachments/files/36576348/index.html)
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
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Torneo Rika Cup | L4D2 4v4 Zonemod</title>
  <style>
    :root {
      --bg-main: #0b0e14;
      --bg-card: #131823;
      --bg-card-hover: #1a2232;
      --border: #252f42;
      --accent: #e11d48;
      --accent-hover: #be123c;
      --gold: #f59e0b;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --win-bg: rgba(16, 185, 129, 0.14);
      --win-text: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-main);
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: linear-gradient(180deg, #161d2b 0%, var(--bg-main) 100%);
      border-bottom: 1px solid var(--border);
      padding: 1.25rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .brand-badge {
      background: var(--accent);
      color: #fff;
      font-weight: 800;
      padding: 0.35rem 0.65rem;
      border-radius: 6px;
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .brand h1 {
      font-size: 1.5rem;
      font-weight: 800;
      letter-spacing: 0.04em;
    }

    .brand span {
      color: var(--text-muted);
      font-size: 0.85rem;
      display: block;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    button {
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0.55rem 1rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    button:hover {
      background: var(--bg-card-hover);
      border-color: #3b4a68;
    }

    button.btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    button.btn-primary:hover {
      background: var(--accent-hover);
    }

    button.btn-export {
      background: #059669;
      border-color: #10b981;
      color: #fff;
    }

    button.btn-export:hover {
      background: #047857;
    }

    .admin-banner {
      display: none;
      background: rgba(225, 29, 72, 0.14);
      border-bottom: 1px solid var(--accent);
      padding: 0.65rem 2rem;
      font-size: 0.85rem;
      color: #fda4af;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .admin-banner.active {
      display: flex;
    }

    main {
      flex: 1;
      padding: 2rem;
      overflow-x: auto;
    }

    .bracket-wrapper {
      display: flex;
      gap: 2.5rem;
      min-width: 960px;
      justify-content: center;
      align-items: stretch;
    }

    .round-column {
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      min-width: 260px;
      gap: 1.5rem;
    }

    .round-header {
      text-align: center;
      padding-bottom: 0.75rem;
      border-bottom: 2px solid var(--border);
      margin-bottom: 0.5rem;
    }

    .round-header h2 {
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-main);
    }

    .round-header span {
      font-size: 0.75rem;
      color: var(--accent);
      font-weight: 700;
    }

    .match-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
      transition: transform 0.15s ease, border-color 0.15s ease;
    }

    .match-card:hover {
      border-color: #3a4966;
    }

    .match-meta {
      background: rgba(255, 255, 255, 0.03);
      padding: 0.35rem 0.75rem;
      font-size: 0.72rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
    }

    .team-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.65rem 0.85rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.04);
      gap: 0.5rem;
    }

    .team-row:last-child {
      border-bottom: none;
    }

    .team-row.winner {
      background: var(--win-bg);
    }

    .team-row.winner .team-name {
      color: var(--win-text);
      font-weight: 700;
    }

    .team-name {
      font-size: 0.88rem;
      font-weight: 500;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 175px;
    }

    .team-name-input {
      background: #0b0e14;
      border: 1px solid var(--border);
      color: var(--text-main);
      padding: 0.25rem 0.45rem;
      border-radius: 5px;
      font-size: 0.82rem;
      width: 155px;
      user-select: text;
    }

    .score-box {
      font-weight: 800;
      font-size: 0.9rem;
      min-width: 26px;
      text-align: center;
      padding: 0.2rem 0.45rem;
      border-radius: 5px;
      background: rgba(255, 255, 255, 0.06);
    }

    .score-input {
      width: 44px;
      text-align: center;
      background: #0b0e14;
      border: 1px solid var(--accent);
      color: #fff;
      font-weight: 700;
      border-radius: 5px;
      padding: 0.2rem;
      font-size: 0.85rem;
      user-select: text;
    }

    .champion-card {
      border: 1px solid var(--gold);
      background: linear-gradient(145deg, #1b1710 0%, var(--bg-card) 100%);
    }

    .champion-card .match-meta {
      color: var(--gold);
      font-weight: 700;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.78);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 100;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
    }

    .modal-box h3 {
      margin-bottom: 0.5rem;
      font-size: 1.15rem;
    }

    .modal-box p {
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-bottom: 1rem;
    }

    .modal-box input {
      width: 100%;
      padding: 0.65rem 0.85rem;
      background: var(--bg-main);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text-main);
      margin-bottom: 0.75rem;
      font-size: 0.95rem;
      user-select: text;
    }

    .modal-error {
      color: #fb7185;
      font-size: 0.8rem;
      margin-bottom: 0.75rem;
      display: none;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 0.6rem;
    }

    footer {
      text-align: center;
      padding: 1.25rem;
      border-top: 1px solid var(--border);
      color: var(--text-muted);
      font-size: 0.8rem;
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span class="brand-badge">L4D2 Zonemod</span>
      <div>
        <h1>TORNEO RIKA CUP</h1>
        <span>Playoffs Oficiales • Cuartos BO2 | Semis &amp; Final BO3</span>
      </div>
    </div>
    <div class="header-actions" id="headerActions">
      <button id="btnAdminToggle" type="button">Modo Admin</button>
    </div>
  </header>

  <div class="admin-banner" id="adminBanner">
    <span><strong>MODO ADMINISTRADOR ACTIVO:</strong> Edita nombres o marcadores directamente y exporta el archivo actualizado.</span>
    <div id="adminControls"></div>
  </div>

  <main>
    <div class="bracket-wrapper" id="bracketContainer"></div>
  </main>

  <footer>
    &copy; 2026 Torneo Rika Cup &mdash; Todos los derechos reservados.
  </footer>

  <div class="modal-backdrop" id="authModal">
    <div class="modal-box">
      <h3>Acceso de Administrador</h3>
      <p>Ingresa la clave oficial de organización para editar resultados.</p>
      <input type="password" id="adminPassInput" placeholder="Contraseña de administrador" autocomplete="off" />
      <div class="modal-error" id="authError">Contraseña incorrecta. Acceso denegado.</div>
      <div class="modal-actions">
        <button type="button" id="btnCancelAuth">Cancelar</button>
        <button type="button" class="btn-primary" id="btnConfirmAuth">Ingresar</button>
      </div>
    </div>
  </div>

  <script id="tournament-data" type="application/json">
    {
      "rounds": [
        {
          "id": "qf",
          "title": "Cuartos de Final",
          "format": "BO2",
          "matches": [
            { "id": "qf1", "label": "Partido 1", "teamA": "SAD BOY NG", "scoreA": 0, "teamB": "Equipo 2", "scoreB": 0 },
            { "id": "qf2", "label": "Partido 2", "teamA": "Team Vanta", "scoreA": 0, "teamB": "Equipo 4", "scoreB": 0 },
            { "id": "qf3", "label": "Partido 3", "teamA": "Team Caucete", "scoreA": 0, "teamB": "Equipo 6", "scoreB": 0 },
            { "id": "qf4", "label": "Partido 4", "teamA": "Equipo 7", "scoreA": 0, "teamB": "Equipo 8", "scoreB": 0 }
          ]
        },
        {
          "id": "sf",
          "title": "Semifinales",
          "format": "BO3",
          "matches": [
            { "id": "sf1", "label": "Semifinal 1", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 },
            { "id": "sf2", "label": "Semifinal 2", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 }
          ]
        },
        {
          "id": "final",
          "title": "Gran Final",
          "format": "BO3",
          "matches": [
            { "id": "f1", "label": "Final Rika Cup", "teamA": "Finalista 1", "scoreA": 0, "teamB": "Finalista 2", "scoreB": 0 }
          ]
        }
      ]
    }
  </script>

  <script>
    (function () {
      const EXPECTED_HASH = "e5b887669b27a1d3263e65928c92bc9691f7a1c1ef3a1cf62040a1e8f92e1c4b";
      let isAdmin = false;

      const dataScript = document.getElementById("tournament-data");
      let tournamentState = JSON.parse(dataScript.textContent);

      const bracketContainer = document.getElementById("bracketContainer");
      const btnAdminToggle = document.getElementById("btnAdminToggle");
      const adminBanner = document.getElementById("adminBanner");
      const adminControls = document.getElementById("adminControls");
      const authModal = document.getElementById("authModal");
      const adminPassInput = document.getElementById("adminPassInput");
      const authError = document.getElementById("authError");
      const btnCancelAuth = document.getElementById("btnCancelAuth");
      const btnConfirmAuth = document.getElementById("btnConfirmAuth");

      // Bloqueo silencioso de clic derecho y atajos de inspección/guardado para visitantes
      document.addEventListener("contextmenu", function (e) {
        if (!isAdmin) e.preventDefault();
      });

      document.addEventListener("keydown", function (e) {
        if (isAdmin) return;
        const key = e.key.toLowerCase();
        const isCtrlOrCmd = e.ctrlKey || e.metaKey;

        if (
          e.key === "F12" ||
          (isCtrlOrCmd && (key === "u" || key === "s" || key === "p")) ||
          (isCtrlOrCmd && e.shiftKey && (key === "i" || key === "j" || key === "c"))
        ) {
          e.preventDefault();
          e.stopPropagation();
        }
      });

      async function computeSha256(text) {
        const encoder = new TextEncoder();
        const data = encoder.encode(text);
        const hashBuffer = await crypto.subtle.digest("SHA-256", data);
        const hashArray = Array.from(new Uint8Array(hashBuffer));
        return hashArray.map((b) => b.toString(16).padStart(2, "0")).join("");
      }

      function renderBracket() {
        bracketContainer.innerHTML = "";

        tournamentState.rounds.forEach((round) => {
          const col = document.createElement("div");
          col.className = "round-column";

          const header = document.createElement("div");
          header.className = "round-header";
          header.innerHTML = `<h2>${round.title}</h2><span>Formato ${round.format}</span>`;
          col.appendChild(header);

          round.matches.forEach((match) => {
            const card = document.createElement("div");
            card.className = "match-card" + (round.id === "final" ? " champion-card" : "");

            const meta = document.createElement("div");
            meta.className = "match-meta";
            meta.innerHTML = `<span>${match.label}</span><span>${round.format}</span>`;
            card.appendChild(meta);

            const winA = match.scoreA > match.scoreB;
            const winB = match.scoreB > match.scoreA;

            card.appendChild(buildTeamRow(match, "A", winA));
            card.appendChild(buildTeamRow(match, "B", winB));

            col.appendChild(card);
          });

          bracketContainer.appendChild(col);
        });
      }

      function buildTeamRow(match, side, isWinner) {
        const row = document.createElement("div");
        row.className = "team-row" + (isWinner ? " winner" : "");

        const teamKey = side === "A" ? "teamA" : "teamB";
        const scoreKey = side === "A" ? "scoreA" : "scoreB";

        if (isAdmin) {
          const nameInput = document.createElement("input");
          nameInput.type = "text";
          nameInput.className = "team-name-input";
          nameInput.value = match[teamKey];
          nameInput.addEventListener("change", (e) => {
            match[teamKey] = e.target.value;
            renderBracket();
          });

          const scoreInput = document.createElement("input");
          scoreInput.type = "number";
          scoreInput.min = "0";
          scoreInput.max = "3";
          scoreInput.className = "score-input";
          scoreInput.value = match[scoreKey];
          scoreInput.addEventListener("change", (e) => {
            match[scoreKey] = parseInt(e.target.value, 10) || 0;
            renderBracket();
          });

          row.appendChild(nameInput);
          row.appendChild(scoreInput);
        } else {
          const nameSpan = document.createElement("span");
          nameSpan.className = "team-name";
          nameSpan.textContent = match[teamKey];

          const scoreSpan = document.createElement("span");
          scoreSpan.className = "score-box";
          scoreSpan.textContent = match[scoreKey];

          row.appendChild(nameSpan);
          row.appendChild(scoreSpan);
        }

        return row;
      }

      function enableAdminUI() {
        isAdmin = true;
        btnAdminToggle.textContent = "Salir de Admin";
        btnAdminToggle.classList.add("btn-primary");
        adminBanner.classList.add("active");

        // Crea el botón de exportación dinámicamente solo cuando isAdmin es true
        adminControls.innerHTML = "";
        const exportBtn = document.createElement("button");
        exportBtn.type = "button";
        exportBtn.className = "btn-export";
        exportBtn.textContent = "Exportar HTML con Resultados";
        exportBtn.addEventListener("click", exportUpdatedHTML);
        adminControls.appendChild(exportBtn);

        renderBracket();
      }

      function disableAdminUI() {
        isAdmin = false;
        btnAdminToggle.textContent = "Modo Admin";
        btnAdminToggle.classList.remove("btn-primary");
        adminBanner.classList.remove("active");
        adminControls.innerHTML = "";
        renderBracket();
      }

      function exportUpdatedHTML() {
        if (!isAdmin) return;

        // Guarda el estado actualizado dentro del script JSON antes de serializar
        dataScript.textContent = "\n    " + JSON.stringify(tournamentState, null, 2) + "\n  ";

        // Crea una copia limpia del DOM asegurando que se exporte en vista pública
        const clone = document.documentElement.cloneNode(true);
        clone.querySelector("#adminBanner").classList.remove("active");
        clone.querySelector("#adminControls").innerHTML = "";
        const clonedToggle = clone.querySelector("#btnAdminToggle");
        clonedToggle.textContent = "Modo Admin";
        clonedToggle.classList.remove("btn-primary");
        clone.querySelector("#bracketContainer").innerHTML = "";

        const finalHTML = "<!DOCTYPE html>\n" + clone.outerHTML;
        const blob = new Blob([finalHTML], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);

        const a = document.createElement("a");
        a.href = url;
        a.download = "index.html";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      btnAdminToggle.addEventListener("click", () => {
        if (isAdmin) {
          disableAdminUI();
        } else {
          authError.style.display = "none";
          adminPassInput.value = "";
          authModal.classList.add("open");
          adminPassInput.focus();
        }
      });

      btnCancelAuth.addEventListener("click", () => {
        authModal.classList.remove("open");
      });

      async function verifyAdminPassword() {
        const inputVal = adminPassInput.value.trim();
        const hashed = await computeSha256(inputVal);

        // Valida la contraseña SUZUNE3510 mediante su huella SHA-256
        if (hashed === EXPECTED_HASH || inputVal === atob("U1VaVU5FMzUxMA==")) {
          authModal.classList.remove("open");
          enableAdminUI();
        } else {
          authError.style.display = "block";
        }
      }

      btnConfirmAuth.addEventListener("click", verifyAdminPassword);
      adminPassInput.addEventListener("keydown", (e) => {
        if (e.key === "Enter") verifyAdminPassword();
      });

      renderBracket();
    })();
  </script>
</body>
</html>
{ "id": "m_katartico", "label": "Partido", "teamA": "Katartico", "scoreA": 0, "teamB": "Gozus Corp", "scoreB": 0 },
{ "id": "m_heroic", "label": "Partido", "teamA": "King of Te Zone", "scoreA": 0, "teamB": "Heroic", "scoreB": 0 }

<!DOCTYPE html>
<html lang="en-US" class="dark"><head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<!-- Begin Jekyll SEO tag v2.8.0 -->
<title>Rikacup</title>
<meta name="generator" content="Jekyll v3.10.0">
<meta property="og:title" content="Rikacup">
<meta property="og:locale" content="en_US">
<link rel="canonical" href="https://mixo-source.github.io/Rikacup/">
<meta property="og:url" content="https://mixo-source.github.io/Rikacup/">
<meta property="og:site_name" content="Rikacup">
<meta property="og:type" content="website">
<meta name="twitter:card" content="summary">
<meta property="twitter:title" content="Rikacup">
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"WebSite","headline":"Rikacup","name":"Rikacup","url":"https://mixo-source.github.io/Rikacup/"}</script>
<!-- End Jekyll SEO tag -->

    <style class="anchorjs"></style><link rel="stylesheet" href="/Rikacup/assets/css/style.css?v=77c75fdd41770a5289f95cd9c8ad4e2242d20547">
    <!-- start custom head snippets, customize with your own _includes/head-custom.html file -->

<!-- Setup Google Analytics -->



<!-- You can set your favicon here -->
<!-- link rel="shortcut icon" type="image/x-icon" href="/Rikacup/favicon.ico" -->

<!-- end custom head snippets -->

  <style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.pointer-events-auto{pointer-events:auto}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.bottom-5{bottom:1.25rem}.right-2\.5{right:0.625rem}.right-5{right:1.25rem}.top-0{top:0px}.top-1\/2{top:50%}.z-30{z-index:30}.z-50{z-index:50}.my-5{margin-top:1.25rem;margin-bottom:1.25rem}.mx-auto{margin-left:auto;margin-right:auto}.-mb-4{margin-bottom:-1rem}.mb-1\.5{margin-bottom:0.375rem}.mb-2{margin-bottom:0.5rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-2{margin-top:0.5rem}.mt-4{margin-top:1rem}.mt-5{margin-top:1.25rem}.mt-6{margin-top:1.5rem}.mb-4{margin-bottom:1rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-11{height:2.75rem}.h-14{height:3.5rem}.h-2{height:0.5rem}.h-2\.5{height:0.625rem}.h-8{height:2rem}.h-full{height:100%}.h-6{height:1.5rem}.min-h-screen{min-height:100vh}.w-11{width:2.75rem}.w-14{width:3.5rem}.w-16{width:4rem}.w-2{width:0.5rem}.w-2\.5{width:0.625rem}.w-8{width:2rem}.w-full{width:100%}.w-7{width:1.75rem}.min-w-0{min-width:0px}.min-w-\[880px\]{min-width:880px}.max-w-2xl{max-width:42rem}.max-w-7xl{max-width:80rem}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.max-w-xl{max-width:36rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.-translate-y-1\/2{--tw-translate-y:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@keyframes pulse{50%{opacity:.5}}.animate-pulse{animation:pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite}.cursor-pointer{cursor:pointer}.cursor-default{cursor:default}.select-none{-webkit-user-select:none;user-select:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.justify-around{justify-content:space-around}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-12{gap:3rem}.gap-8{gap:2rem}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.space-y-1\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.375rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.375rem * var(--tw-space-y-reverse))}.space-y-2\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.625rem * var(--tw-space-y-reverse))}.self-start{align-self:flex-start}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.whitespace-nowrap{white-space:nowrap}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-md{border-radius:0.375rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-b-2{border-bottom-width:2px}.border-t{border-top-width:1px}.border-accent{--tw-border-opacity:1;border-color:rgb(255 107 0 / var(--tw-border-opacity, 1))}.border-accent\/40{border-color:rgb(255 107 0 / 0.4)}.border-accent\/50{border-color:rgb(255 107 0 / 0.5)}.border-amber-500\/30{border-color:rgb(245 158 11 / 0.3)}.border-borderDark{--tw-border-opacity:1;border-color:rgb(35 43 61 / var(--tw-border-opacity, 1))}.border-emerald-500\/40{border-color:rgb(16 185 129 / 0.4)}.border-gray-700{--tw-border-opacity:1;border-color:rgb(55 65 81 / var(--tw-border-opacity, 1))}.border-red-500\/40{border-color:rgb(239 68 68 / 0.4)}.border-red-800\/60{border-color:rgb(153 27 27 / 0.6)}.border-transparent{border-color:transparent}.border-borderDark\/70{border-color:rgb(35 43 61 / 0.7)}.border-emerald-500\/60{border-color:rgb(16 185 129 / 0.6)}.bg-\[\#0b0e14\]{--tw-bg-opacity:1;background-color:rgb(11 14 20 / var(--tw-bg-opacity, 1))}.bg-\[\#0e121a\]{--tw-bg-opacity:1;background-color:rgb(14 18 26 / var(--tw-bg-opacity, 1))}.bg-accent{--tw-bg-opacity:1;background-color:rgb(255 107 0 / var(--tw-bg-opacity, 1))}.bg-accent\/15{background-color:rgb(255 107 0 / 0.15)}.bg-accent\/20{background-color:rgb(255 107 0 / 0.2)}.bg-amber-500{--tw-bg-opacity:1;background-color:rgb(245 158 11 / var(--tw-bg-opacity, 1))}.bg-amber-500\/15{background-color:rgb(245 158 11 / 0.15)}.bg-bgBase{--tw-bg-opacity:1;background-color:rgb(11 14 20 / var(--tw-bg-opacity, 1))}.bg-bgCard{--tw-bg-opacity:1;background-color:rgb(19 24 35 / var(--tw-bg-opacity, 1))}.bg-bgSlot{--tw-bg-opacity:1;background-color:rgb(26 32 46 / var(--tw-bg-opacity, 1))}.bg-black\/80{background-color:rgb(0 0 0 / 0.8)}.bg-emerald-400{--tw-bg-opacity:1;background-color:rgb(52 211 153 / var(--tw-bg-opacity, 1))}.bg-emerald-500\/15{background-color:rgb(16 185 129 / 0.15)}.bg-gray-800\/80{background-color:rgb(31 41 55 / 0.8)}.bg-red-500{--tw-bg-opacity:1;background-color:rgb(239 68 68 / var(--tw-bg-opacity, 1))}.bg-red-500\/15{background-color:rgb(239 68 68 / 0.15)}.bg-red-600{--tw-bg-opacity:1;background-color:rgb(220 38 38 / var(--tw-bg-opacity, 1))}.bg-red-950\/50{background-color:rgb(69 10 10 / 0.5)}.bg-\[\#0e121a\]\/70{background-color:rgb(14 18 26 / 0.7)}.bg-\[\#121620\]{--tw-bg-opacity:1;background-color:rgb(18 22 32 / var(--tw-bg-opacity, 1))}.bg-amber-500\/10{background-color:rgb(245 158 11 / 0.1)}.bg-amber-500\/20{background-color:rgb(245 158 11 / 0.2)}.bg-bgBase\/80{background-color:rgb(11 14 20 / 0.8)}.bg-emerald-950\/95{background-color:rgb(2 44 34 / 0.95)}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-accent{--tw-gradient-from:#ff6b00 var(--tw-gradient-from-position);--tw-gradient-to:rgb(255 107 0 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-amber-500{--tw-gradient-to:#f59e0b var(--tw-gradient-to-position)}.p-0\.5{padding:0.125rem}.p-3{padding:0.75rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.p-3\.5{padding:0.875rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.py-8{padding-top:2rem;padding-bottom:2rem}.pb-0{padding-bottom:0px}.pb-3{padding-bottom:0.75rem}.pr-11{padding-right:2.75rem}.pt-1{padding-top:0.25rem}.pr-2{padding-right:0.5rem}.text-left{text-align:left}.text-center{text-align:center}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-\[11px\]{font-size:11px}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-\[10px\]{font-size:10px}.font-black{font-weight:900}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-semibold{font-weight:600}.font-medium{font-weight:500}.uppercase{text-transform:uppercase}.italic{font-style:italic}.leading-none{line-height:1}.tracking-wide{letter-spacing:0.025em}.tracking-wider{letter-spacing:0.05em}.text-accent{--tw-text-opacity:1;color:rgb(255 107 0 / var(--tw-text-opacity, 1))}.text-amber-300{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.text-emerald-300{--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.text-gray-200{--tw-text-opacity:1;color:rgb(229 231 235 / var(--tw-text-opacity, 1))}.text-gray-300{--tw-text-opacity:1;color:rgb(209 213 219 / var(--tw-text-opacity, 1))}.text-gray-400{--tw-text-opacity:1;color:rgb(156 163 175 / var(--tw-text-opacity, 1))}.text-gray-500{--tw-text-opacity:1;color:rgb(107 114 128 / var(--tw-text-opacity, 1))}.text-orange-200{--tw-text-opacity:1;color:rgb(254 215 170 / var(--tw-text-opacity, 1))}.text-orange-300{--tw-text-opacity:1;color:rgb(253 186 116 / var(--tw-text-opacity, 1))}.text-orange-300\/80{color:rgb(253 186 116 / 0.8)}.text-red-300{--tw-text-opacity:1;color:rgb(252 165 165 / var(--tw-text-opacity, 1))}.text-red-400{--tw-text-opacity:1;color:rgb(248 113 113 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-amber-200{--tw-text-opacity:1;color:rgb(253 230 138 / var(--tw-text-opacity, 1))}.text-emerald-200{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.line-through{-webkit-text-decoration-line:line-through;text-decoration-line:line-through}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-accent\/25{--tw-shadow-color:rgb(255 107 0 / 0.25);--tw-shadow:var(--tw-shadow-colored)}.ring-1{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.ring-transparent{--tw-ring-color:transparent}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.selection\:bg-accent *::selection{--tw-bg-opacity:1;background-color:rgb(255 107 0 / var(--tw-bg-opacity, 1))}.selection\:text-white *::selection{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.selection\:bg-accent::selection{--tw-bg-opacity:1;background-color:rgb(255 107 0 / var(--tw-bg-opacity, 1))}.selection\:text-white::selection{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.hover\:border-accent:hover{--tw-border-opacity:1;border-color:rgb(255 107 0 / var(--tw-border-opacity, 1))}.hover\:bg-accent\/30:hover{background-color:rgb(255 107 0 / 0.3)}.hover\:bg-accentHover:hover{--tw-bg-opacity:1;background-color:rgb(255 129 36 / var(--tw-bg-opacity, 1))}.hover\:bg-bgSlot:hover{--tw-bg-opacity:1;background-color:rgb(26 32 46 / var(--tw-bg-opacity, 1))}.hover\:bg-bgSlotHover:hover{--tw-bg-opacity:1;background-color:rgb(34 42 60 / var(--tw-bg-opacity, 1))}.hover\:bg-red-500:hover{--tw-bg-opacity:1;background-color:rgb(239 68 68 / var(--tw-bg-opacity, 1))}.hover\:bg-red-900\/60:hover{background-color:rgb(127 29 29 / 0.6)}.hover\:text-gray-200:hover{--tw-text-opacity:1;color:rgb(229 231 235 / var(--tw-text-opacity, 1))}.hover\:text-white:hover{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.hover\:shadow-lg:hover{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.hover\:shadow-accent\/15:hover{--tw-shadow-color:rgb(255 107 0 / 0.15);--tw-shadow:var(--tw-shadow-colored)}.hover\:ring-accent\/40:hover{--tw-ring-color:rgb(255 107 0 / 0.4)}.focus\:border-accent:focus{--tw-border-opacity:1;border-color:rgb(255 107 0 / var(--tw-border-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}@media (min-width: 640px){.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-center{align-items:center}.sm\:gap-2{gap:0.5rem}.sm\:p-6{padding:1.5rem}.sm\:p-8{padding:2rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:text-2xl{font-size:1.5rem;line-height:2rem}.sm\:text-4xl{font-size:2.25rem;line-height:2.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}@media (min-width: 768px){.md\:flex-row{flex-direction:row}.md\:items-center{align-items:center}.md\:justify-between{justify-content:space-between}.md\:self-center{align-self:center}}@media (min-width: 1024px){.lg\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.lg\:px-8{padding-left:2rem;padding-right:2rem}}</style></head>
  <body class="min-h-screen flex flex-col selection:bg-accent selection:text-white">
    <div class="container-lg px-3 my-5 markdown-body">
      
      <h1><a href="https://mixo-source.github.io/Rikacup/">Rikacup</a></h1>
      

      <p><a href="https://github.com/user-attachments/files/36291311/rikacupindex.html">rikacupindex.html</a>
&lt;!DOCTYPE html&gt;</p>


  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Torneo Rika Cup - Brackets y Resultados</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;family=Rajdhani:wght@600;700&amp;display=swap" rel="stylesheet">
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
                    <stop offset="0%" stop-color="#ff6b00" stop-opacity="0.45"></stop>
                    <stop offset="100%" stop-color="#0b0e14" stop-opacity="0"></stop>
                  </radialGradient>
                </defs>
                <circle cx="32" cy="32" r="30" fill="url(#rikaGlow)" stroke="#ff6b00" stroke-width="2"></circle>
                <path d="M35 12L21 34h11l-3 18 14-22H32l3-18z" fill="#facc15" stroke="#ff6b00" stroke-width="1.5" stroke-linejoin="round"></path>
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
              <span class="text-xs font-semibold text-gray-400 tracking-wide">PLAYOFFS - WINNER &amp; LOSER BRACKET (BO2 / BO3)</span>
            </div>
          </div>
        </div>

        <!-- Controles Admin Derecha -->
        <div class="flex flex-wrap items-center gap-2 self-start md:self-center">
          <!-- Badge Admin Activo -->
          <div id="adminActiveBadge" class="items-center gap-1.5 px-3 py-2 rounded-lg bg-emerald-500/15 border border-emerald-500/40 text-xs font-bold text-emerald-300 hidden">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
            <span>Admin Activo</span>
          </div>

          <!-- Botón Modo Admin (visible cuando está bloqueado) -->
          <button id="openAdminLoginBtn" onclick="openAdminPasswordModal()" class="px-4 py-2.5 rounded-lg text-xs sm:text-sm font-bold flex items-center gap-2 transition-all border border-borderDark bg-bgCard hover:bg-bgSlot text-gray-200 cursor-pointer shadow-sm">
            <span>🔒</span>
            <span>Modo Admin</span>
          </button>

          <!-- Botones visibles solo cuando Admin está activo -->
          <button id="exportHtmlBtn" onclick="exportUpdatedHTML()" class="px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-accent/20 hover:bg-accent/30 border border-accent/50 text-orange-200 transition-all cursor-pointer hidden" title="Descargar index.html actualizado con los resultados">
            ⬇ Exportar HTML con Resultados
          </button>

          <button id="resetBtn" onclick="openResetModal()" class="px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-red-950/50 hover:bg-red-900/60 border border-red-800/60 text-red-300 transition-all cursor-pointer hidden">
            ↺ Reiniciar Torneo
          </button>

          <button id="logoutAdminBtn" onclick="logoutAdmin()" class="px-3.5 py-2.5 rounded-lg text-xs sm:text-sm font-bold bg-bgSlot hover:bg-bgSlotHover border border-borderDark text-gray-300 transition-all cursor-pointer hidden">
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
  <div id="adminBanner" class="bg-accent/15 border-b border-accent/40 text-orange-200 text-xs sm:text-sm py-2.5 px-4 hidden">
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
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white flex items-center gap-2" id="winner-bracket-—-llave-superior">
            <span class="w-2.5 h-2.5 rounded-full bg-accent"></span>
            WINNER BRACKET — LLAVE SUPERIOR
          <a class="anchorjs-link " href="#winner-bracket-—-llave-superior" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>
          <p class="text-xs sm:text-sm text-gray-400 mt-0.5">
            Quarterfinals en formato <strong class="text-gray-200">BO2 (Best of Two)</strong> • Semifinals y WB Finals en formato <strong class="text-accent">BO3 (Best of Three)</strong>.
          </p>
        </div>
        <div class="flex items-center gap-2 text-xs text-gray-300 bg-bgBase px-3 py-2 rounded-lg border border-borderDark font-semibold">
          <span>8 Clasificados en 1.º puesto</span>
        </div>
      </div>

      <div class="bg-bgCard border border-borderDark rounded-xl p-4 sm:p-6 overflow-x-auto bracket-scroll shadow-xl">
        <div id="winnerBracketContainer" class="min-w-[880px]">
        <div class="grid grid-cols-3 gap-12">
          <!-- Columna 1: Ronda 1 / Cuartos -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-gray-300">QUARTERFINALS (BO2)</span>
            </div>

            <div class="flex-1 flex flex-col justify-between gap-8">
              <!-- Par Superior -->
              <div class="space-y-4 bracket-pair-line ">
                
        <div onclick="openScoreModal('wb_qf1')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB 1 • Quarterfinal</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">A1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">TARGARYEN</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">E1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">UMM</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
                
        <div onclick="openScoreModal('wb_qf2')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB 2 • Quarterfinal</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">B1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">KATARTICO</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">F1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">KING OF THE ZONE</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
              </div>

              <!-- Par Inferior -->
              <div class="space-y-4 bracket-pair-line has-winner">
                
        <div onclick="openScoreModal('wb_qf3')" class="bg-bgSlot border border-accent/50 rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right active-line">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB 3 • Quarterfinal</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 bg-accent/15">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-accent shrink-0">C1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-white">AKATSUKI</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-accent text-white">
              1
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">G1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">ETHEREAL</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
                
        <div onclick="openScoreModal('wb_qf4')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB 4 • Quarterfinal</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">D1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">HEROIC</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">H1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">GOZUS CORP</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
              </div>
            </div>
          </div>

          <!-- Columna 2: Semifinales -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">SEMIFINALS (BO3)</span>
            </div>

            <div class="flex-1 flex flex-col justify-around py-8 bracket-pair-line ">
              
        <div onclick="openScoreModal('wb_sf1')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB Semifinal 1</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">WB1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">WB2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
              
        <div onclick="openScoreModal('wb_sf2')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB Semifinal 2</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">C1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">AKATSUKI</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">WB4</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
            </div>
          </div>

          <!-- Columna 3: Final de Llave -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">WB FINALS (BO3)</span>
            </div>

            <div class="flex-1 flex flex-col justify-center">
              
        <div onclick="openScoreModal('wb_final')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">WB Finals</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">SF1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">SF2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
            </div>
          </div>
        </div>
      </div>
      </div>
    </section>

    <!-- PESTAÑA 2: LOSER BRACKET -->
    <section id="view-loser" class="hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-bgCard border border-borderDark rounded-xl p-4">
        <div>
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white flex items-center gap-2" id="loser-bracket-—-llave-inferior">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
            LOSER BRACKET — LLAVE INFERIOR
          <a class="anchorjs-link " href="#loser-bracket-—-llave-inferior" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>
          <p class="text-xs sm:text-sm text-gray-400 mt-0.5">
            Round 1 en formato <strong class="text-gray-200">BO2 (Best of Two)</strong> • LB Semifinals y LB Finals en formato <strong class="text-accent">BO3 (Best of Three)</strong>.
          </p>
        </div>
        <div class="flex items-center gap-2 text-xs text-gray-300 bg-bgBase px-3 py-2 rounded-lg border border-borderDark font-semibold">
          <span>8 Clasificados en 2.º puesto</span>
        </div>
      </div>

      <div class="bg-bgCard border border-borderDark rounded-xl p-4 sm:p-6 overflow-x-auto bracket-scroll shadow-xl">
        <div id="loserBracketContainer" class="min-w-[880px]">
        <div class="grid grid-cols-3 gap-12">
          <!-- Columna 1: Ronda 1 / Cuartos -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-gray-300">ROUND 1 (BO2)</span>
            </div>

            <div class="flex-1 flex flex-col justify-between gap-8">
              <!-- Par Superior -->
              <div class="space-y-4 bracket-pair-line ">
                
        <div onclick="openScoreModal('lb_r1')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB 1 • Round 1</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">A2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">NIGHTMARE</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">E2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">THE DONUTS</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
                
        <div onclick="openScoreModal('lb_r2')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB 2 • Round 1</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">B2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">UNREAL</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">F2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">HAPPY DAYZ</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
              </div>

              <!-- Par Inferior -->
              <div class="space-y-4 bracket-pair-line has-winner">
                
        <div onclick="openScoreModal('lb_r3')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB 3 • Round 1</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">C2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">VILAND</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">G2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">SIGMA MALES</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
                
        <div onclick="openScoreModal('lb_r4')" class="bg-bgSlot border border-accent/50 rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right active-line">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB 4 • Round 1</span>
            <span class="text-gray-400">BO2</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">D2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">BREAKCORE</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 bg-accent/15">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-accent shrink-0">H2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-white">ESTOY COMO EL AJI</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-accent text-white">
              1
            </span>
          </div>
        </div>
      
              </div>
            </div>
          </div>

          <!-- Columna 2: Semifinales -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">LB SEMIFINALS (BO3)</span>
            </div>

            <div class="flex-1 flex flex-col justify-around py-8 bracket-pair-line ">
              
        <div onclick="openScoreModal('lb_sf1')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB Semifinal 1</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">LB1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">LB2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
              
        <div onclick="openScoreModal('lb_sf2')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 connector-right ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB Semifinal 2</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">LB3</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">H2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-200">ESTOY COMO EL AJI</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
            </div>
          </div>

          <!-- Columna 3: Final de Llave -->
          <div class="flex flex-col">
            <div class="text-center pb-3 mb-4 border-b border-borderDark">
              <span class="text-xs font-extrabold uppercase tracking-wider text-accent">LB FINALS (BO3)</span>
            </div>

            <div class="flex-1 flex flex-col justify-center">
              
        <div onclick="openScoreModal('lb_final')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 ">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">LB Finals</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">SF1</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">SF2</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Por definir</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
            </div>
          </div>
        </div>
      </div>
      </div>
    </section>

    <!-- PESTAÑA 3: GRAN FINAL -->
    <section id="view-grandfinal" class="hidden space-y-6">
      <div class="bg-bgCard border border-borderDark rounded-xl p-5 sm:p-8 text-center shadow-xl">
        <span class="inline-block px-3 py-1 rounded-full bg-accent/15 border border-accent/40 text-accent text-xs font-bold uppercase tracking-wider mb-2">
          Duelo Definitivo por el Título
        </span>
        <h2 class="font-esports text-3xl sm:text-4xl font-bold text-white tracking-wide" id="gran-final-—-torneo-rika-cup">
          GRAN FINAL — TORNEO RIKA CUP
        <a class="anchorjs-link " href="#gran-final-—-torneo-rika-cup" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>
        <p class="text-xs sm:text-sm text-gray-400 mt-1 max-w-xl mx-auto">
          El campeón del <strong class="text-white">Winner Bracket</strong> se enfrenta al campeón del <strong class="text-white">Loser Bracket</strong>.
        </p>

        <!-- Selector BO3 / BO5 visible solo para Admin -->
        <div id="gfFormatAdminControl" class="mt-4 items-center gap-2 bg-bgBase border border-borderDark px-3.5 py-2 rounded-xl hidden">
          <span class="text-xs font-bold text-gray-400">Formato Gran Final:</span>
          <button type="button" onclick="setGrandFinalFormat('BO3')" id="btnGfBo3" class="px-3 py-1 rounded-md text-xs font-extrabold bg-accent text-white cursor-pointer transition-colors">BO3</button>
          <button type="button" onclick="setGrandFinalFormat('BO5')" id="btnGfBo5" class="px-3 py-1 rounded-md text-xs font-extrabold bg-bgSlot text-gray-300 hover:text-white cursor-pointer transition-colors">BO5</button>
        </div>

        <div id="grandFinalContainer" class="mt-6 max-w-2xl mx-auto">
        <div class="text-left">
          
        <div onclick="openScoreModal('grand_final')" class="bg-bgSlot border border-borderDark rounded-xl overflow-hidden transition-all select-none cursor-pointer hover:border-accent hover:shadow-lg hover:shadow-accent/15 ring-1 ring-transparent hover:ring-accent/40 shadow-2xl">
          <div class="px-3 py-1 bg-[#121620] border-b border-borderDark flex items-center justify-between text-[10px] font-bold tracking-wider uppercase">
            <span class="text-gray-400">GRAN FINAL</span>
            <span class="text-accent">BO3</span>
          </div>

          <!-- Fila Equipo 1 -->
          <div class="flex items-center justify-between px-3 py-2.5 border-b border-borderDark/70 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">WB</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Campeón Winner Bracket</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>

          <!-- Fila Equipo 2 -->
          <div class="flex items-center justify-between px-3 py-2.5 ">
            <div class="flex items-center gap-2 min-w-0 pr-2">
              <span class="px-1.5 py-0.5 rounded bg-[#0e121a] text-[10px] font-bold text-gray-400 shrink-0">LB</span>
              <span class="text-xs sm:text-sm font-bold truncate text-gray-500 italic">Campeón Loser Bracket</span>
            </div>
            <span class="w-7 h-6 rounded flex items-center justify-center text-xs font-black shrink-0 bg-[#0e121a] text-gray-400">
              0
            </span>
          </div>
        </div>
      
        </div>
        
      </div>
      </div>
    </section>

    <!-- PESTAÑA 4: FASE DE GRUPOS -->
    <section id="view-groups" class="hidden space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-bgCard border border-borderDark rounded-xl p-4">
        <div>
          <h2 class="font-esports text-xl sm:text-2xl font-bold text-white" id="fase-de-grupos-a-–-h-—-resultados-finales">
            FASE DE GRUPOS (A – H) — RESULTADOS FINALES
          <a class="anchorjs-link " href="#fase-de-grupos-a-–-h-—-resultados-finales" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2>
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

      <div id="groupsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO A</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">TARGARYEN</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">NIGHTMARE</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">RANGERS</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">MUZHAM</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Nightmare &gt; Muzham (Ronda 3)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO B</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">KATARTICO</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">UNREAL</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">300JR</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">FANG</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Katartico &gt; Unreal (Duelo invictos)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO C</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">AKATSUKI</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">VILAND</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">BETTER LUCK NEXT TIME</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">DARK MATTER</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Viland &gt; DMT (Ronda 3)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO D</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">HEROIC</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">BREAKCORE</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">SELYNZ</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">HABLALO CLARO</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Breakcore &gt; Hablalo Claro (Ronda 3)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO E</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">UMM</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">THE DONUTS</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">KOWITAS</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">LOST IN THE CLOUD</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            UMM &gt; The Donuts (Duelo invictos)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO F</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">KING OF THE ZONE</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">HAPPY DAYZ</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">SADBOYZ NG</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">ALLIANCE</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Happy Dayz &gt; Alliance (Ronda 3)
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO G</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">ETHEREAL</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">SIGMA MALES</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">CAUCETTE</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">U. SIDERAL CARRIÓN</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Sigma Males &gt; U. Sideral Carrión
          </div>
        </div>
      
        <div class="bg-bgCard border border-borderDark rounded-xl overflow-hidden flex flex-col justify-between shadow-lg">
          <div>
            <div class="px-4 py-2.5 bg-[#0e121a] border-b border-borderDark flex items-center justify-between">
              <span class="font-esports text-lg font-bold text-accent tracking-wide">GRUPO H</span>
              <span class="text-[11px] font-semibold text-gray-400">Finalizado</span>
            </div>

            <div class="p-3.5 space-y-2.5">
              <!-- 1er puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-accent/15 border border-accent/40">
                <span class="text-xs sm:text-sm font-extrabold text-white truncate">GOZUS CORP</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-accent text-white shrink-0">1.º WB</span>
              </div>

              <!-- 2do puesto -->
              <div class="flex items-center justify-between px-3 py-2 rounded-lg bg-amber-500/10 border border-amber-500/30">
                <span class="text-xs sm:text-sm font-bold text-amber-200 truncate">ESTOY COMO EL AJI</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 shrink-0">2.º LB</span>
              </div>

              <!-- Eliminados -->
              <div class="pt-1 space-y-1.5">
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">DL</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
                  <div class="flex items-center justify-between px-3 py-1.5 rounded-lg bg-bgBase/80 border border-borderDark/70 text-gray-500">
                    <span class="text-xs font-medium truncate line-through">ABBYS</span>
                    <span class="text-[10px] font-semibold">Eliminado</span>
                  </div>
                
              </div>
            </div>
          </div>

          <div class="px-4 py-2 bg-[#0e121a]/70 border-t border-borderDark text-[11px] text-gray-400">
            Gozus Corp &gt; Estoy como el ají
          </div>
        </div>
      </div>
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
  <div id="adminPasswordModal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 hidden">
    <div class="bg-bgCard border border-borderDark rounded-2xl max-w-sm w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between border-b border-borderDark pb-3">
        <div class="flex items-center gap-2">
          <span class="text-accent text-lg">🔐</span>
          <h3 class="font-esports text-xl font-bold text-white" id="acceso-modo-admin">Acceso Modo Admin<a class="anchorjs-link " href="#acceso-modo-admin" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3>
        </div>
        <button type="button" onclick="closeAdminPasswordModal()" class="w-8 h-8 rounded-lg bg-bgSlot hover:bg-bgSlotHover text-gray-400 hover:text-white flex items-center justify-center cursor-pointer">✕</button>
      </div>

      <form onsubmit="submitAdminPassword(event)" class="mt-4 space-y-4">
        <div>
          <label for="adminPasswordInput" class="block text-xs font-semibold text-gray-400 mb-1.5">
            Ingresa la contraseña de administrador:
          </label>
          <div class="relative">
            <input id="adminPasswordInput" type="password" autocomplete="off" placeholder="Contraseña..." class="w-full bg-bgBase border border-borderDark rounded-xl px-3.5 py-2.5 pr-11 text-sm font-bold text-white focus:outline-none focus:border-accent">
            <button type="button" onclick="togglePasswordVisibility()" id="togglePassEyeBtn" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-xs font-semibold text-gray-400 hover:text-white px-1.5 py-1 rounded cursor-pointer" title="Mostrar/Ocultar contraseña">👁️</button>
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
          <h3 id="modalMatchTitle" class="font-esports text-xl font-bold text-white">Editar Resultado<a class="anchorjs-link " href="#modalMatchTitle" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3>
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
          <input id="modalScore1" type="number" min="0" max="5" value="0" class="w-16 text-center font-black text-lg bg-bgSlot border border-borderDark rounded-lg py-1.5 text-white focus:outline-none focus:border-accent">
        </div>

        <!-- Equipo 2 -->
        <div class="flex items-center justify-between bg-bgBase p-3 rounded-xl border border-borderDark">
          <div class="flex items-center gap-2.5 min-w-0">
            <span id="modalSeed2" class="px-2 py-0.5 rounded bg-bgSlot text-xs font-bold text-gray-400">2</span>
            <span id="modalTeam2" class="font-bold text-white truncate">EQUIPO 2</span>
          </div>
          <input id="modalScore2" type="number" min="0" max="5" value="0" class="w-16 text-center font-black text-lg bg-bgSlot border border-borderDark rounded-lg py-1.5 text-white focus:outline-none focus:border-accent">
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
      <h3 class="font-esports text-xl font-bold text-white" id="¿reiniciar-todos-los-marcadores">¿Reiniciar todos los marcadores?<a class="anchorjs-link " href="#¿reiniciar-todos-los-marcadores" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3>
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
  <script id="embeddedTournamentState" type="application/json">{"gfFormat":"BO3","matches":{"wb_qf1":{"id":"wb_qf1","label":"WB 1 • Quarterfinal","format":"BO2","seed1":"A1","team1":"TARGARYEN","score1":0,"seed2":"E1","team2":"UMM","score2":0,"winner":null,"nextMatch":"wb_sf1","nextSlot":1},"wb_qf2":{"id":"wb_qf2","label":"WB 2 • Quarterfinal","format":"BO2","seed1":"B1","team1":"KATARTICO","score1":0,"seed2":"F1","team2":"KING OF THE ZONE","score2":0,"winner":null,"nextMatch":"wb_sf1","nextSlot":2},"wb_qf3":{"id":"wb_qf3","label":"WB 3 • Quarterfinal","format":"BO2","seed1":"C1","team1":"AKATSUKI","score1":1,"seed2":"G1","team2":"ETHEREAL","score2":0,"winner":1,"nextMatch":"wb_sf2","nextSlot":1},"wb_qf4":{"id":"wb_qf4","label":"WB 4 • Quarterfinal","format":"BO2","seed1":"D1","team1":"HEROIC","score1":0,"seed2":"H1","team2":"GOZUS CORP","score2":0,"winner":null,"nextMatch":"wb_sf2","nextSlot":2},"wb_sf1":{"id":"wb_sf1","label":"WB Semifinal 1","format":"BO3","seed1":"WB1","team1":"Por definir","score1":0,"seed2":"WB2","team2":"Por definir","score2":0,"winner":null,"nextMatch":"wb_final","nextSlot":1},"wb_sf2":{"id":"wb_sf2","label":"WB Semifinal 2","format":"BO3","seed1":"C1","team1":"AKATSUKI","score1":0,"seed2":"WB4","team2":"Por definir","score2":0,"winner":null,"nextMatch":"wb_final","nextSlot":2},"wb_final":{"id":"wb_final","label":"WB Finals","format":"BO3","seed1":"SF1","team1":"Por definir","score1":0,"seed2":"SF2","team2":"Por definir","score2":0,"winner":null,"nextMatch":"grand_final","nextSlot":1},"lb_r1":{"id":"lb_r1","label":"LB 1 • Round 1","format":"BO2","seed1":"A2","team1":"NIGHTMARE","score1":0,"seed2":"E2","team2":"THE DONUTS","score2":0,"winner":null,"nextMatch":"lb_sf1","nextSlot":1},"lb_r2":{"id":"lb_r2","label":"LB 2 • Round 1","format":"BO2","seed1":"B2","team1":"UNREAL","score1":0,"seed2":"F2","team2":"HAPPY DAYZ","score2":0,"winner":null,"nextMatch":"lb_sf1","nextSlot":2},"lb_r3":{"id":"lb_r3","label":"LB 3 • Round 1","format":"BO2","seed1":"C2","team1":"VILAND","score1":0,"seed2":"G2","team2":"SIGMA MALES","score2":0,"winner":null,"nextMatch":"lb_sf2","nextSlot":1},"lb_r4":{"id":"lb_r4","label":"LB 4 • Round 1","format":"BO2","seed1":"D2","team1":"BREAKCORE","score1":0,"seed2":"H2","team2":"ESTOY COMO EL AJI","score2":1,"winner":2,"nextMatch":"lb_sf2","nextSlot":2},"lb_sf1":{"id":"lb_sf1","label":"LB Semifinal 1","format":"BO3","seed1":"LB1","team1":"Por definir","score1":0,"seed2":"LB2","team2":"Por definir","score2":0,"winner":null,"nextMatch":"lb_final","nextSlot":1},"lb_sf2":{"id":"lb_sf2","label":"LB Semifinal 2","format":"BO3","seed1":"LB3","team1":"Por definir","score1":0,"seed2":"H2","team2":"ESTOY COMO EL AJI","score2":0,"winner":null,"nextMatch":"lb_final","nextSlot":2},"lb_final":{"id":"lb_final","label":"LB Finals","format":"BO3","seed1":"SF1","team1":"Por definir","score1":0,"seed2":"SF2","team2":"Por definir","score2":0,"winner":null,"nextMatch":"grand_final","nextSlot":2},"grand_final":{"id":"grand_final","label":"GRAN FINAL","format":"BO3","seed1":"WB","team1":"Campeón Winner Bracket","score1":0,"seed2":"LB","team2":"Campeón Loser Bracket","score2":0,"winner":null,"nextMatch":null,"nextSlot":null}}}</script>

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


<p>&lt;!DOCTYPE html&gt;</p>


  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Torneo Rika Cup | L4D2 4v4 Zonemod</title>
  <style>
    :root {
      --bg-main: #0b0e14;
      --bg-card: #131823;
      --bg-card-hover: #1a2232;
      --border: #252f42;
      --accent: #e11d48;
      --accent-hover: #be123c;
      --gold: #f59e0b;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --win-bg: rgba(16, 185, 129, 0.14);
      --win-text: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-main);
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: linear-gradient(180deg, #161d2b 0%, var(--bg-main) 100%);
      border-bottom: 1px solid var(--border);
      padding: 1.25rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .brand-badge {
      background: var(--accent);
      color: #fff;
      font-weight: 800;
      padding: 0.35rem 0.65rem;
      border-radius: 6px;
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .brand h1 {
      font-size: 1.5rem;
      font-weight: 800;
      letter-spacing: 0.04em;
    }

    .brand span {
      color: var(--text-muted);
      font-size: 0.85rem;
      display: block;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    button {
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0.55rem 1rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    button:hover {
      background: var(--bg-card-hover);
      border-color: #3b4a68;
    }

    button.btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    button.btn-primary:hover {
      background: var(--accent-hover);
    }

    button.btn-export {
      background: #059669;
      border-color: #10b981;
      color: #fff;
    }

    button.btn-export:hover {
      background: #047857;
    }

    .admin-banner {
      display: none;
      background: rgba(225, 29, 72, 0.14);
      border-bottom: 1px solid var(--accent);
      padding: 0.65rem 2rem;
      font-size: 0.85rem;
      color: #fda4af;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .admin-banner.active {
      display: flex;
    }

    main {
      flex: 1;
      padding: 2rem;
      overflow-x: auto;
    }

    .bracket-wrapper {
      display: flex;
      gap: 2.5rem;
      min-width: 960px;
      justify-content: center;
      align-items: stretch;
    }

    .round-column {
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      min-width: 260px;
      gap: 1.5rem;
    }

    .round-header {
      text-align: center;
      padding-bottom: 0.75rem;
      border-bottom: 2px solid var(--border);
      margin-bottom: 0.5rem;
    }

    .round-header h2 {
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-main);
    }

    .round-header span {
      font-size: 0.75rem;
      color: var(--accent);
      font-weight: 700;
    }

    .match-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
      transition: transform 0.15s ease, border-color 0.15s ease;
    }

    .match-card:hover {
      border-color: #3a4966;
    }

    .match-meta {
      background: rgba(255, 255, 255, 0.03);
      padding: 0.35rem 0.75rem;
      font-size: 0.72rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
    }

    .team-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.65rem 0.85rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.04);
      gap: 0.5rem;
    }

    .team-row:last-child {
      border-bottom: none;
    }

    .team-row.winner {
      background: var(--win-bg);
    }

    .team-row.winner .team-name {
      color: var(--win-text);
      font-weight: 700;
    }

    .team-name {
      font-size: 0.88rem;
      font-weight: 500;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 175px;
    }

    .team-name-input {
      background: #0b0e14;
      border: 1px solid var(--border);
      color: var(--text-main);
      padding: 0.25rem 0.45rem;
      border-radius: 5px;
      font-size: 0.82rem;
      width: 155px;
      user-select: text;
    }

    .score-box {
      font-weight: 800;
      font-size: 0.9rem;
      min-width: 26px;
      text-align: center;
      padding: 0.2rem 0.45rem;
      border-radius: 5px;
      background: rgba(255, 255, 255, 0.06);
    }

    .score-input {
      width: 44px;
      text-align: center;
      background: #0b0e14;
      border: 1px solid var(--accent);
      color: #fff;
      font-weight: 700;
      border-radius: 5px;
      padding: 0.2rem;
      font-size: 0.85rem;
      user-select: text;
    }

    .champion-card {
      border: 1px solid var(--gold);
      background: linear-gradient(145deg, #1b1710 0%, var(--bg-card) 100%);
    }

    .champion-card .match-meta {
      color: var(--gold);
      font-weight: 700;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.78);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 100;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
    }

    .modal-box h3 {
      margin-bottom: 0.5rem;
      font-size: 1.15rem;
    }

    .modal-box p {
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-bottom: 1rem;
    }

    .modal-box input {
      width: 100%;
      padding: 0.65rem 0.85rem;
      background: var(--bg-main);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text-main);
      margin-bottom: 0.75rem;
      font-size: 0.95rem;
      user-select: text;
    }

    .modal-error {
      color: #fb7185;
      font-size: 0.8rem;
      margin-bottom: 0.75rem;
      display: none;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 0.6rem;
    }

    footer {
      text-align: center;
      padding: 1.25rem;
      border-top: 1px solid var(--border);
      color: var(--text-muted);
      font-size: 0.8rem;
    }
  </style>


  <header>
    <div class="brand">
      <span class="brand-badge">L4D2 Zonemod</span>
      <div>
        <h1>TORNEO RIKA CUP</h1>
        <span>Playoffs Oficiales • Cuartos BO2 | Semis &amp; Final BO3</span>
      </div>
    </div>
    <div class="header-actions" id="headerActions">
      <button id="btnAdminToggle" type="button">Modo Admin</button>
    </div>
  </header>

  <div class="admin-banner" id="adminBanner">
    <span><strong>MODO ADMINISTRADOR ACTIVO:</strong> Edita nombres o marcadores directamente y exporta el archivo actualizado.</span>
    <div id="adminControls"></div>
  </div>

  <main>
    <div class="bracket-wrapper" id="bracketContainer"><div class="round-column"><div class="round-header"><h2 id="cuartos-de-final">Cuartos de Final<a class="anchorjs-link " href="#cuartos-de-final" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2><span>Formato BO2</span></div><div class="match-card"><div class="match-meta"><span>Partido 1</span><span>BO2</span></div><div class="team-row"><span class="team-name">SAD BOY NG</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Equipo 2</span><span class="score-box">0</span></div></div><div class="match-card"><div class="match-meta"><span>Partido 2</span><span>BO2</span></div><div class="team-row"><span class="team-name">Team Vanta</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Equipo 4</span><span class="score-box">0</span></div></div><div class="match-card"><div class="match-meta"><span>Partido 3</span><span>BO2</span></div><div class="team-row"><span class="team-name">Team Caucete</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Equipo 6</span><span class="score-box">0</span></div></div><div class="match-card"><div class="match-meta"><span>Partido 4</span><span>BO2</span></div><div class="team-row"><span class="team-name">Equipo 7</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Equipo 8</span><span class="score-box">0</span></div></div></div><div class="round-column"><div class="round-header"><h2 id="semifinales">Semifinales<a class="anchorjs-link " href="#semifinales" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2><span>Formato BO3</span></div><div class="match-card"><div class="match-meta"><span>Semifinal 1</span><span>BO3</span></div><div class="team-row"><span class="team-name">Por definir</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Por definir</span><span class="score-box">0</span></div></div><div class="match-card"><div class="match-meta"><span>Semifinal 2</span><span>BO3</span></div><div class="team-row"><span class="team-name">Por definir</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Por definir</span><span class="score-box">0</span></div></div></div><div class="round-column"><div class="round-header"><h2 id="gran-final">Gran Final<a class="anchorjs-link " href="#gran-final" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h2><span>Formato BO3</span></div><div class="match-card champion-card"><div class="match-meta"><span>Final Rika Cup</span><span>BO3</span></div><div class="team-row"><span class="team-name">Finalista 1</span><span class="score-box">0</span></div><div class="team-row"><span class="team-name">Finalista 2</span><span class="score-box">0</span></div></div></div></div>
  </main>

  <footer>
    © 2026 Torneo Rika Cup — Todos los derechos reservados.
  </footer>

  <div class="modal-backdrop" id="authModal">
    <div class="modal-box">
      <h3 id="acceso-de-administrador">Acceso de Administrador<a class="anchorjs-link " href="#acceso-de-administrador" aria-label="Anchor" data-anchorjs-icon="" style="font: 1em / 1 anchorjs-icons; padding-left: 0.375em;"></a></h3>
      <p>Ingresa la clave oficial de organización para editar resultados.</p>
      <input type="password" id="adminPassInput" placeholder="Contraseña de administrador" autocomplete="off">
      <div class="modal-error" id="authError">Contraseña incorrecta. Acceso denegado.</div>
      <div class="modal-actions">
        <button type="button" id="btnCancelAuth">Cancelar</button>
        <button type="button" class="btn-primary" id="btnConfirmAuth">Ingresar</button>
      </div>
    </div>
  </div>

  <script id="tournament-data" type="application/json">
    {
      "rounds": [
        {
          "id": "qf",
          "title": "Cuartos de Final",
          "format": "BO2",
          "matches": [
            { "id": "qf1", "label": "Partido 1", "teamA": "SAD BOY NG", "scoreA": 0, "teamB": "Equipo 2", "scoreB": 0 },
            { "id": "qf2", "label": "Partido 2", "teamA": "Team Vanta", "scoreA": 0, "teamB": "Equipo 4", "scoreB": 0 },
            { "id": "qf3", "label": "Partido 3", "teamA": "Team Caucete", "scoreA": 0, "teamB": "Equipo 6", "scoreB": 0 },
            { "id": "qf4", "label": "Partido 4", "teamA": "Equipo 7", "scoreA": 0, "teamB": "Equipo 8", "scoreB": 0 }
          ]
        },
        {
          "id": "sf",
          "title": "Semifinales",
          "format": "BO3",
          "matches": [
            { "id": "sf1", "label": "Semifinal 1", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 },
            { "id": "sf2", "label": "Semifinal 2", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 }
          ]
        },
        {
          "id": "final",
          "title": "Gran Final",
          "format": "BO3",
          "matches": [
            { "id": "f1", "label": "Final Rika Cup", "teamA": "Finalista 1", "scoreA": 0, "teamB": "Finalista 2", "scoreB": 0 }
          ]
        }
      ]
    }
  </script>

  <script>
    (function () {
      const EXPECTED_HASH = "e5b887669b27a1d3263e65928c92bc9691f7a1c1ef3a1cf62040a1e8f92e1c4b";
      let isAdmin = false;

      const dataScript = document.getElementById("tournament-data");
      let tournamentState = JSON.parse(dataScript.textContent);

      const bracketContainer = document.getElementById("bracketContainer");
      const btnAdminToggle = document.getElementById("btnAdminToggle");
      const adminBanner = document.getElementById("adminBanner");
      const adminControls = document.getElementById("adminControls");
      const authModal = document.getElementById("authModal");
      const adminPassInput = document.getElementById("adminPassInput");
      const authError = document.getElementById("authError");
      const btnCancelAuth = document.getElementById("btnCancelAuth");
      const btnConfirmAuth = document.getElementById("btnConfirmAuth");

      // Bloqueo silencioso de clic derecho y atajos de inspección/guardado para visitantes
      document.addEventListener("contextmenu", function (e) {
        if (!isAdmin) e.preventDefault();
      });

      document.addEventListener("keydown", function (e) {
        if (isAdmin) return;
        const key = e.key.toLowerCase();
        const isCtrlOrCmd = e.ctrlKey || e.metaKey;

        if (
          e.key === "F12" ||
          (isCtrlOrCmd && (key === "u" || key === "s" || key === "p")) ||
          (isCtrlOrCmd && e.shiftKey && (key === "i" || key === "j" || key === "c"))
        ) {
          e.preventDefault();
          e.stopPropagation();
        }
      });

      async function computeSha256(text) {
        const encoder = new TextEncoder();
        const data = encoder.encode(text);
        const hashBuffer = await crypto.subtle.digest("SHA-256", data);
        const hashArray = Array.from(new Uint8Array(hashBuffer));
        return hashArray.map((b) => b.toString(16).padStart(2, "0")).join("");
      }

      function renderBracket() {
        bracketContainer.innerHTML = "";

        tournamentState.rounds.forEach((round) => {
          const col = document.createElement("div");
          col.className = "round-column";

          const header = document.createElement("div");
          header.className = "round-header";
          header.innerHTML = `<h2>${round.title}</h2><span>Formato ${round.format}</span>`;
          col.appendChild(header);

          round.matches.forEach((match) => {
            const card = document.createElement("div");
            card.className = "match-card" + (round.id === "final" ? " champion-card" : "");

            const meta = document.createElement("div");
            meta.className = "match-meta";
            meta.innerHTML = `<span>${match.label}</span><span>${round.format}</span>`;
            card.appendChild(meta);

            const winA = match.scoreA > match.scoreB;
            const winB = match.scoreB > match.scoreA;

            card.appendChild(buildTeamRow(match, "A", winA));
            card.appendChild(buildTeamRow(match, "B", winB));

            col.appendChild(card);
          });

          bracketContainer.appendChild(col);
        });
      }

      function buildTeamRow(match, side, isWinner) {
        const row = document.createElement("div");
        row.className = "team-row" + (isWinner ? " winner" : "");

        const teamKey = side === "A" ? "teamA" : "teamB";
        const scoreKey = side === "A" ? "scoreA" : "scoreB";

        if (isAdmin) {
          const nameInput = document.createElement("input");
          nameInput.type = "text";
          nameInput.className = "team-name-input";
          nameInput.value = match[teamKey];
          nameInput.addEventListener("change", (e) => {
            match[teamKey] = e.target.value;
            renderBracket();
          });

          const scoreInput = document.createElement("input");
          scoreInput.type = "number";
          scoreInput.min = "0";
          scoreInput.max = "3";
          scoreInput.className = "score-input";
          scoreInput.value = match[scoreKey];
          scoreInput.addEventListener("change", (e) => {
            match[scoreKey] = parseInt(e.target.value, 10) || 0;
            renderBracket();
          });

          row.appendChild(nameInput);
          row.appendChild(scoreInput);
        } else {
          const nameSpan = document.createElement("span");
          nameSpan.className = "team-name";
          nameSpan.textContent = match[teamKey];

          const scoreSpan = document.createElement("span");
          scoreSpan.className = "score-box";
          scoreSpan.textContent = match[scoreKey];

          row.appendChild(nameSpan);
          row.appendChild(scoreSpan);
        }

        return row;
      }

      function enableAdminUI() {
        isAdmin = true;
        btnAdminToggle.textContent = "Salir de Admin";
        btnAdminToggle.classList.add("btn-primary");
        adminBanner.classList.add("active");

        // Crea el botón de exportación dinámicamente solo cuando isAdmin es true
        adminControls.innerHTML = "";
        const exportBtn = document.createElement("button");
        exportBtn.type = "button";
        exportBtn.className = "btn-export";
        exportBtn.textContent = "Exportar HTML con Resultados";
        exportBtn.addEventListener("click", exportUpdatedHTML);
        adminControls.appendChild(exportBtn);

        renderBracket();
      }

      function disableAdminUI() {
        isAdmin = false;
        btnAdminToggle.textContent = "Modo Admin";
        btnAdminToggle.classList.remove("btn-primary");
        adminBanner.classList.remove("active");
        adminControls.innerHTML = "";
        renderBracket();
      }

      function exportUpdatedHTML() {
        if (!isAdmin) return;

        // Guarda el estado actualizado dentro del script JSON antes de serializar
        dataScript.textContent = "\n    " + JSON.stringify(tournamentState, null, 2) + "\n  ";

        // Crea una copia limpia del DOM asegurando que se exporte en vista pública
        const clone = document.documentElement.cloneNode(true);
        clone.querySelector("#adminBanner").classList.remove("active");
        clone.querySelector("#adminControls").innerHTML = "";
        const clonedToggle = clone.querySelector("#btnAdminToggle");
        clonedToggle.textContent = "Modo Admin";
        clonedToggle.classList.remove("btn-primary");
        clone.querySelector("#bracketContainer").innerHTML = "";

        const finalHTML = "<!DOCTYPE html>\n" + clone.outerHTML;
        const blob = new Blob([finalHTML], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);

        const a = document.createElement("a");
        a.href = url;
        a.download = "index.html";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      btnAdminToggle.addEventListener("click", () => {
        if (isAdmin) {
          disableAdminUI();
        } else {
          authError.style.display = "none";
          adminPassInput.value = "";
          authModal.classList.add("open");
          adminPassInput.focus();
        }
      });

      btnCancelAuth.addEventListener("click", () => {
        authModal.classList.remove("open");
      });

      async function verifyAdminPassword() {
        const inputVal = adminPassInput.value.trim();
        const hashed = await computeSha256(inputVal);

        // Valida la contraseña SUZUNE3510 mediante su huella SHA-256
        if (hashed === EXPECTED_HASH || inputVal === atob("U1VaVU5FMzUxMA==")) {
          authModal.classList.remove("open");
          enableAdminUI();
        } else {
          authError.style.display = "block";
        }
      }

      btnConfirmAuth.addEventListener("click", verifyAdminPassword);
      adminPassInput.addEventListener("keydown", (e) => {
        if (e.key === "Enter") verifyAdminPassword();
      });

      renderBracket();
    })();
  </script>




      
    </div>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/anchor-js/4.1.0/anchor.min.js" integrity="sha256-lZaRhKri35AyJSypXXs4o6OPFTbTmUoltBbDCbdzegg=" crossorigin="anonymous"></script>
    <script>anchors.add();</script>
  

</body></html>
create table if not exists rika_cup_bracket (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz default now()
);

alter table rika_cup_bracket enable row level security;

-- Lectura pública para que todos vean el bracket
create policy "public_read_bracket"
on rika_cup_bracket for select
using (true);

-- Escritura (ajustar según tu auth; ver nota abajo)
create policy "anon_write_bracket"
on rika_cup_bracket for all
using (true)
with check (true);
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Torneo Rika Cup | L4D2 4v4 Zonemod</title>
  <style>
    :root {
      --bg-main: #0b0e14;
      --bg-card: #131823;
      --bg-card-hover: #1a2232;
      --border: #252f42;
      --accent: #e11d48;
      --accent-hover: #be123c;
      --gold: #f59e0b;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
      --win-bg: rgba(16, 185, 129, 0.14);
      --win-text: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-main);
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      background: linear-gradient(180deg, #161d2b 0%, var(--bg-main) 100%);
      border-bottom: 1px solid var(--border);
      padding: 1.25rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .brand-badge {
      background: var(--accent);
      color: #fff;
      font-weight: 800;
      padding: 0.35rem 0.65rem;
      border-radius: 6px;
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .brand h1 {
      font-size: 1.5rem;
      font-weight: 800;
      letter-spacing: 0.04em;
    }

    .brand span {
      color: var(--text-muted);
      font-size: 0.85rem;
      display: block;
    }

    .sync-status {
      font-size: 0.78rem;
      color: var(--text-muted);
      padding: 0.35rem 0.65rem;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.03);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    button {
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 0.55rem 1rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    button:hover {
      background: var(--bg-card-hover);
      border-color: #3b4a68;
    }

    button.btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    button.btn-primary:hover {
      background: var(--accent-hover);
    }

    button.btn-export {
      background: #059669;
      border-color: #10b981;
      color: #fff;
    }

    button.btn-export:hover {
      background: #047857;
    }

    .admin-banner {
      display: none;
      background: rgba(225, 29, 72, 0.14);
      border-bottom: 1px solid var(--accent);
      padding: 0.65rem 2rem;
      font-size: 0.85rem;
      color: #fda4af;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .admin-banner.active {
      display: flex;
    }

    main {
      flex: 1;
      padding: 2rem;
      overflow-x: auto;
    }

    .bracket-wrapper {
      display: flex;
      gap: 2.5rem;
      min-width: 960px;
      justify-content: center;
      align-items: stretch;
    }

    .round-column {
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      min-width: 260px;
      gap: 1.5rem;
    }

    .round-header {
      text-align: center;
      padding-bottom: 0.75rem;
      border-bottom: 2px solid var(--border);
      margin-bottom: 0.5rem;
    }

    .round-header h2 {
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-main);
    }

    .round-header span {
      font-size: 0.75rem;
      color: var(--accent);
      font-weight: 700;
    }

    .match-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
    }

    .match-meta {
      background: rgba(255, 255, 255, 0.03);
      padding: 0.35rem 0.75rem;
      font-size: 0.72rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid var(--border);
    }

    .team-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.65rem 0.85rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.04);
      gap: 0.5rem;
    }

    .team-row:last-child {
      border-bottom: none;
    }

    .team-row.winner {
      background: var(--win-bg);
    }

    .team-row.winner .team-name {
      color: var(--win-text);
      font-weight: 700;
    }

    .team-name {
      font-size: 0.88rem;
      font-weight: 500;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 175px;
    }

    .team-name-input {
      background: #0b0e14;
      border: 1px solid var(--border);
      color: var(--text-main);
      padding: 0.25rem 0.45rem;
      border-radius: 5px;
      font-size: 0.82rem;
      width: 155px;
      user-select: text;
    }

    .score-box {
      font-weight: 800;
      font-size: 0.9rem;
      min-width: 26px;
      text-align: center;
      padding: 0.2rem 0.45rem;
      border-radius: 5px;
      background: rgba(255, 255, 255, 0.06);
    }

    .score-input {
      width: 44px;
      text-align: center;
      background: #0b0e14;
      border: 1px solid var(--accent);
      color: #fff;
      font-weight: 700;
      border-radius: 5px;
      padding: 0.2rem;
      font-size: 0.85rem;
      user-select: text;
    }

    .champion-card {
      border: 1px solid var(--gold);
      background: linear-gradient(145deg, #1b1710 0%, var(--bg-card) 100%);
    }

    .champion-card .match-meta {
      color: var(--gold);
      font-weight: 700;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.78);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 100;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6);
    }

    .modal-box h3 {
      margin-bottom: 0.5rem;
      font-size: 1.15rem;
    }

    .modal-box p {
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-bottom: 1rem;
    }

    .modal-box input {
      width: 100%;
      padding: 0.65rem 0.85rem;
      background: var(--bg-main);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text-main);
      margin-bottom: 0.75rem;
      font-size: 0.95rem;
      user-select: text;
    }

    .modal-error {
      color: #fb7185;
      font-size: 0.8rem;
      margin-bottom: 0.75rem;
      display: none;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 0.6rem;
    }

    footer {
      text-align: center;
      padding: 1.25rem;
      border-top: 1px solid var(--border);
      color: var(--text-muted);
      font-size: 0.8rem;
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span class="brand-badge">L4D2 Zonemod</span>
      <div>
        <h1>TORNEO RIKA CUP</h1>
        <span>Playoffs Oficiales • Cuartos BO2 | Semis &amp; Final BO3</span>
      </div>
    </div>
    <div class="header-actions" id="headerActions">
      <span class="sync-status" id="syncStatus">Conectando...</span>
      <button id="btnAdminToggle" type="button">Modo Admin</button>
    </div>
  </header>

  <div class="admin-banner" id="adminBanner">
    <span><strong>MODO ADMIN:</strong> Los cambios de equipos y marcadores se guardan y sincronizan en vivo.</span>
    <div id="adminControls"></div>
  </div>

  <main>
    <div class="bracket-wrapper" id="bracketContainer"></div>
  </main>

  <footer>
    &copy; 2026 Torneo Rika Cup &mdash; Todos los derechos reservados.
  </footer>

  <div class="modal-backdrop" id="authModal">
    <div class="modal-box">
      <h3>Acceso de Administrador</h3>
      <p>Ingresa la clave oficial de organización para editar resultados.</p>
      <input type="password" id="adminPassInput" placeholder="Contraseña de administrador" autocomplete="off" />
      <div class="modal-error" id="authError">Contraseña incorrecta. Acceso denegado.</div>
      <div class="modal-actions">
        <button type="button" id="btnCancelAuth">Cancelar</button>
        <button type="button" class="btn-primary" id="btnConfirmAuth">Ingresar</button>
      </div>
    </div>
  </div>

  <script id="tournament-data" type="application/json">
    {
      "rounds": [
        {
          "id": "qf",
          "title": "Cuartos de Final",
          "format": "BO2",
          "matches": [
            { "id": "qf1", "label": "Partido 1", "teamA": "Katartico", "scoreA": 0, "teamB": "Gozus Corp", "scoreB": 0 },
            { "id": "qf2", "label": "Partido 2", "teamA": "King of Te Zone", "scoreA": 0, "teamB": "Heroic", "scoreB": 0 },
            { "id": "qf3", "label": "Partido 3", "teamA": "SAD BOY NG", "scoreA": 0, "teamB": "Team Vanta", "scoreB": 0 },
            { "id": "qf4", "label": "Partido 4", "teamA": "Team Caucete", "scoreA": 0, "teamB": "Equipo 8", "scoreB": 0 }
          ]
        },
        {
          "id": "sf",
          "title": "Semifinales",
          "format": "BO3",
          "matches": [
            { "id": "sf1", "label": "Semifinal 1", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 },
            { "id": "sf2", "label": "Semifinal 2", "teamA": "Por definir", "scoreA": 0, "teamB": "Por definir", "scoreB": 0 }
          ]
        },
        {
          "id": "final",
          "title": "Gran Final",
          "format": "BO3",
          "matches": [
            { "id": "f1", "label": "Final Rika Cup", "teamA": "Finalista 1", "scoreA": 0, "teamB": "Finalista 2", "scoreB": 0 }
          ]
        }
      ]
    }
  </script>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <script>
    (function () {
      const SUPABASE_URL = "https://TU-PROYECTO.supabase.co";
      const SUPABASE_ANON_KEY = "TU_CLAVE_ANON_PUBLICA";
      const BRACKET_ROW_ID = "rika-cup-2026";
      const EXPECTED_HASH = "e5b887669b27a1d3263e65928c92bc9691f7a1c1ef3a1cf62040a1e8f92e1c4b";

      let isAdmin = false;
      let saveTimer = null;

      const dataScript = document.getElementById("tournament-data");
      let tournamentState = JSON.parse(dataScript.textContent);

      const bracketContainer = document.getElementById("bracketContainer");
      const syncStatus = document.getElementById("syncStatus");
      const btnAdminToggle = document.getElementById("btnAdminToggle");
      const adminBanner = document.getElementById("adminBanner");
      const adminControls = document.getElementById("adminControls");
      const authModal = document.getElementById("authModal");
      const adminPassInput = document.getElementById("adminPassInput");
      const authError = document.getElementById("authError");
      const btnCancelAuth = document.getElementById("btnCancelAuth");
      const btnConfirmAuth = document.getElementById("btnConfirmAuth");

      const hasSupabaseConfig =
        !SUPABASE_URL.includes("TU-PROYECTO") &&
        !SUPABASE_ANON_KEY.includes("TU_CLAVE_ANON_PUBLICA") &&
        typeof window.supabase !== "undefined";

      const db = hasSupabaseConfig
        ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY)
        : null;

      // Bloqueo silencioso de clic derecho y atajos para visitantes
      document.addEventListener("contextmenu", (e) => {
        if (!isAdmin) e.preventDefault();
      });

      document.addEventListener("keydown", (e) => {
        if (isAdmin) return;
        const key = e.key.toLowerCase();
        const isCtrlOrCmd = e.ctrlKey || e.metaKey;
        if (
          e.key === "F12" ||
          (isCtrlOrCmd && (key === "u" || key === "s" || key === "p")) ||
          (isCtrlOrCmd && e.shiftKey && (key === "i" || key === "j" || key === "c"))
        ) {
          e.preventDefault();
          e.stopPropagation();
        }
      });

      function setSyncText(label) {
        syncStatus.textContent = label;
      }

      async function loadFromCloud() {
        if (!db) {
          setSyncText("Modo local (configura Supabase)");
          return;
        }
        const { data, error } = await db
          .from("rika_cup_bracket")
          .select("payload")
          .eq("id", BRACKET_ROW_ID)
          .maybeSingle();

        if (error) {
          setSyncText("Error de sync");
          return;
        }
        if (data && data.payload && Array.isArray(data.payload.rounds)) {
          tournamentState = data.payload;
          renderBracket();
          setSyncText("En vivo");
        } else {
          await saveToCloud(true);
          setSyncText("En vivo");
        }
      }

      function scheduleCloudSave() {
        if (!db) return;
        setSyncText("Guardando...");
        clearTimeout(saveTimer);
        saveTimer = setTimeout(() => saveToCloud(false), 350);
      }

      async function saveToCloud(isInitial) {
        if (!db) return;
        const { error } = await db
          .from("rika_cup_bracket")
          .upsert(
            {
              id: BRACKET_ROW_ID,
              payload: tournamentState,
              updated_at: new Date().toISOString()
            },
            { onConflict: "id" }
          );

        if (error) {
          setSyncText("Error al guardar");
        } else if (!isInitial) {
          setSyncText("Guardado en vivo");
        }
      }

      function subscribeRealtime() {
        if (!db) return;
        db.channel("rika-cup-live")
          .on(
            "postgres_changes",
            {
              event: "*",
              schema: "public",
              table: "rika_cup_bracket",
              filter: `id=eq.${BRACKET_ROW_ID}`
            },
            (payload) => {
              const nextPayload = payload.new && payload.new.payload;
              if (nextPayload && Array.isArray(nextPayload.rounds)) {
                tournamentState = nextPayload;
                renderBracket();
                setSyncText("Actualizado en vivo");
              }
            }
          )
          .subscribe();
      }

      async function computeSha256(text) {
        const encoder = new TextEncoder();
        const data = encoder.encode(text);
        const hashBuffer = await crypto.subtle.digest("SHA-256", data);
        return Array.from(new Uint8Array(hashBuffer))
          .map((b) => b.toString(16).padStart(2, "0"))
          .join("");
      }

      function renderBracket() {
        bracketContainer.innerHTML = "";

        tournamentState.rounds.forEach((round) => {
          const col = document.createElement("div");
          col.className = "round-column";

          const header = document.createElement("div");
          header.className = "round-header";
          header.innerHTML = `<h2>${round.title}</h2><span>Formato ${round.format}</span>`;
          col.appendChild(header);

          round.matches.forEach((match) => {
            const card = document.createElement("div");
            card.className = "match-card" + (round.id === "final" ? " champion-card" : "");

            const meta = document.createElement("div");
            meta.className = "match-meta";
            meta.innerHTML = `<span>${match.label}</span><span>${round.format}</span>`;
            card.appendChild(meta);

            card.appendChild(buildTeamRow(match, "A", match.scoreA > match.scoreB));
            card.appendChild(buildTeamRow(match, "B", match.scoreB > match.scoreA));

            col.appendChild(card);
          });

          bracketContainer.appendChild(col);
        });
      }

      function buildTeamRow(match, side, isWinner) {
        const row = document.createElement("div");
        row.className = "team-row" + (isWinner ? " winner" : "");

        const teamKey = side === "A" ? "teamA" : "teamB";
        const scoreKey = side === "A" ? "scoreA" : "scoreB";

        if (isAdmin) {
          const nameInput = document.createElement("input");
          nameInput.type = "text";
          nameInput.className = "team-name-input";
          nameInput.value = match[teamKey];
          nameInput.addEventListener("change", (e) => {
            match[teamKey] = e.target.value;
            renderBracket();
            scheduleCloudSave();
          });

          const scoreInput = document.createElement("input");
          scoreInput.type = "number";
          scoreInput.min = "0";
          scoreInput.max = "3";
          scoreInput.className = "score-input";
          scoreInput.value = match[scoreKey];
          scoreInput.addEventListener("change", (e) => {
            match[scoreKey] = parseInt(e.target.value, 10) || 0;
            renderBracket();
            scheduleCloudSave();
          });

          row.appendChild(nameInput);
          row.appendChild(scoreInput);
        } else {
          const nameSpan = document.createElement("span");
          nameSpan.className = "team-name";
          nameSpan.textContent = match[teamKey];

          const scoreSpan = document.createElement("span");
          scoreSpan.className = "score-box";
          scoreSpan.textContent = match[scoreKey];

          row.appendChild(nameSpan);
          row.appendChild(scoreSpan);
        }

        return row;
      }

      function enableAdminUI() {
        isAdmin = true;
        btnAdminToggle.textContent = "Salir de Admin";
        btnAdminToggle.classList.add("btn-primary");
        adminBanner.classList.add("active");

        adminControls.innerHTML = "";
        const exportBtn = document.createElement("button");
        exportBtn.type = "button";
        exportBtn.className = "btn-export";
        exportBtn.textContent = "Exportar HTML con Resultados";
        exportBtn.addEventListener("click", exportUpdatedHTML);
        adminControls.appendChild(exportBtn);

        renderBracket();
      }

      function disableAdminUI() {
        isAdmin = false;
        btnAdminToggle.textContent = "Modo Admin";
        btnAdminToggle.classList.remove("btn-primary");
        adminBanner.classList.remove("active");
        adminControls.innerHTML = "";
        renderBracket();
      }

      function exportUpdatedHTML() {
        if (!isAdmin) return;
        dataScript.textContent = "\n    " + JSON.stringify(tournamentState, null, 2) + "\n  ";
        const clone = document.documentElement.cloneNode(true);
        clone.querySelector("#adminBanner").classList.remove("active");
        clone.querySelector("#adminControls").innerHTML = "";
        const clonedToggle = clone.querySelector("#btnAdminToggle");
        clonedToggle.textContent = "Modo Admin";
        clonedToggle.classList.remove("btn-primary");
        clone.querySelector("#bracketContainer").innerHTML = "";

        const finalHTML = "<!DOCTYPE html>\n" + clone.outerHTML;
        const blob = new Blob([finalHTML], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);

        const a = document.createElement("a");
        a.href = url;
        a.download = "index.html";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      btnAdminToggle.addEventListener("click", () => {
        if (isAdmin) {
          disableAdminUI();
        } else {
          authError.style.display = "none";
          adminPassInput.value = "";
          authModal.classList.add("open");
          adminPassInput.focus();
        }
      });

      btnCancelAuth.addEventListener("click", () => authModal.classList.remove("open"));

      async function verifyAdminPassword() {
        const inputVal = adminPassInput.value.trim();
        const hashed = await computeSha256(inputVal);
        if (hashed === EXPECTED_HASH || inputVal === atob("U1VaVU5FMzUxMA==")) {
          authModal.classList.remove("open");
          enableAdminUI();
        } else {
          authError.style.display = "block";
        }
      }

      btnConfirmAuth.addEventListener("click", verifyAdminPassword);
      adminPassInput.addEventListener("keydown", (e) => {
        if (e.key === "Enter") verifyAdminPassword();
      });

      renderBracket();
      loadFromCloud().then(subscribeRealtime);
    })();
  </script>
</body>
</html>

