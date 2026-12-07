# Point-Yaxis
      <!-- RIGHT COLUMN: LIVE SORTED STANDINGS TABLE & EXPORT BAR (7 cols on lg) -->
      <section class="lg:col-span-7 bg-slate-900/90 border border-slate-800 rounded-2xl p-4 sm:p-5 shadow-xl space-y-4">
        <!-- Standings Header & Search -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-3 border-b border-slate-800">
          <div>
            <div class="flex items-center gap-2">
              <h2 id="display-tournament-name" class="esports-font text-2xl sm:text-3xl font-bold uppercase tracking-wide text-white">
                CHAMPIONSHIP SCRIMS
              </h2>
              <span id="team-count-badge" class="px-2.5 py-0.5 rounded-full bg-orange-500/15 border border-orange-500/35 text-xs font-mono font-bold text-orange-300">
                0 Teams
              </span>
            </div>
            <p id="display-tournament-subtitle" class="text-xs text-slate-400 mt-0.5">
              Match Day 1 • Official Points Standings
            </p>
          </div>

          <div class="relative w-full sm:w-52">
            <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
            <input
              id="search-team-input"
              type="text"
              oninput="renderStandingsTable()"
              placeholder="Filter team..."
              class="w-full bg-slate-950 border border-slate-700 rounded-xl pl-8 pr-3 py-1.5 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-orange-500"
            />
          </div>
        </div>

        <!-- Tie-Breaker & Scoring Summary Pill -->
        <div class="flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-400 bg-slate-950/70 border border-slate-800/80 rounded-xl px-3 py-2">
          <span>
            <i class="fa-solid fa-trophy text-amber-400 mr-1"></i>
            Sorted by: <strong class="text-slate-200">Total Points</strong> &rarr; <strong class="text-slate-200">Wins/Booyahs</strong> &rarr; <strong class="text-slate-200">Kills</strong>
          </span>
          <span id="active-rules-summary" class="font-mono text-amber-300/90">
            1 Kill = 1 PT
          </span>
        </div>

        <!-- Responsive Standings Table -->
        <div class="overflow-x-auto rounded-xl border border-slate-800 bg-slate-950/60">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-950 border-b border-slate-800 text-[11px] font-bold uppercase tracking-wider text-slate-400">
                <th class="py-3 px-3 text-center w-14">#</th>
                <th class="py-3 px-3">Team</th>
                <th class="py-3 px-2 text-center" title="Matches Played">M</th>
                <th class="py-3 px-2 text-center" title="Wins / Booyahs">W</th>
                <th class="py-3 px-2 text-center" title="Rank / Placement Points">Pos</th>
                <th class="py-3 px-2 text-center" title="Kills / Eliminations">Kills</th>
                <th class="py-3 px-3 text-right text-amber-400">Total</th>
                <th class="py-3 px-2 text-center w-20">Actions</th>
              </tr>
            </thead>
            <tbody id="standings-tbody" class="divide-y divide-slate-800/70 text-sm">
              <!-- Populated dynamically by JavaScript -->
            </tbody>
          </table>
        </div>

        <!-- Empty State -->
        <div id="empty-state" class="hidden py-10 text-center space-y-2">
          <div class="w-12 h-12 rounded-2xl bg-slate-800/80 text-slate-500 flex items-center justify-center mx-auto text-xl">
            <i class="fa-solid fa-table-list"></i>
          </div>
          <p class="text-sm font-semibold text-slate-300">No teams in the point table yet</p>
          <p class="text-xs text-slate-500 max-w-sm mx-auto">
            Use <strong class="text-cyan-400">AI OCR</strong>, <strong class="text-orange-400">Quick</strong>, <strong class="text-amber-400">CSV</strong>, or <strong class="text-purple-400">Sheet</strong> on the left—or tap <strong class="text-amber-300">Sample Data</strong> in the header to test immediately.
          </p>
        </div>

        <!-- Export & Share Actions Bar -->
        <div class="pt-2 flex flex-wrap items-center justify-between gap-2.5">
          <div class="flex flex-wrap items-center gap-2">
            <button
              type="button"
              onclick="exportPosterPng()"
              class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-orange-600 to-amber-500 hover:from-orange-500 hover:to-amber-400 text-white text-xs sm:text-sm font-bold shadow-md shadow-orange-600/20 flex items-center gap-1.5 transition"
            >
              <i class="fa-solid fa-image"></i>
              <span>Download PNG Poster</span>
            </button>
            <button
              type="button"
              onclick="copyStandingsText()"
              class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition"
            >
              <i class="fa-regular fa-copy"></i>
              <span>Copy Text</span>
            </button>
            <button
              type="button"
              onclick="exportStandingsCsv()"
              class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-emerald-300 text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition"
            >
              <i class="fa-solid fa-download"></i>
              <span>CSV</span>
            </button>
          </div>

          <button
            type="button"
            onclick="openApkModal()"
            class="px-3 py-2 rounded-xl bg-slate-950 hover:bg-slate-800 border border-cyan-500/40 text-cyan-300 text-xs font-semibold flex items-center gap-1.5 transition"
          >
            <i class="fa-brands fa-android"></i>
            <span>APK v1.0 Hub</span>
          </button>
        </div>
      </section>
    </div>
  </main>

  <!-- Edit Team Modal -->
  <div id="edit-team-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-md w-full p-5 shadow-2xl space-y-4">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <h3 class="esports-font text-xl font-bold uppercase tracking-wider text-white">
          Edit Team Totals
        </h3>
        <button onclick="closeEditModal()" class="text-slate-400 hover:text-white p-1 rounded-lg hover:bg-slate-800">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <form id="edit-team-form" onsubmit="saveEditedTeam(event)" class="space-y-3">
        <input type="hidden" id="edit-team-id" />
        <div>
          <label for="edit-team-name" class="block text-xs font-semibold text-slate-300 mb-1">Team Name</label>
          <input id="edit-team-name" type="text" required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-orange-500" />
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
          <div>
            <label for="edit-team-matches" class="block text-xs font-semibold text-slate-400 mb-1">Matches</label>
            <input id="edit-team-matches" type="number" min="0" required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-sm font-mono text-white" />
          </div>
          <div>
            <label for="edit-team-wins" class="block text-xs font-semibold text-slate-400 mb-1">Wins</label>
            <input id="edit-team-wins" type="number" min="0" required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-sm font-mono text-amber-300" />
          </div>
          <div>
            <label for="edit-team-pos-pts" class="block text-xs font-semibold text-slate-400 mb-1">Pos Pts</label>
            <input id="edit-team-pos-pts" type="number" min="0" required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-sm font-mono text-slate-200" />
          </div>
          <div>
            <label for="edit-team-kills" class="block text-xs font-semibold text-slate-400 mb-1">Kills</label>
            <input id="edit-team-kills" type="number" min="0" required class="w-full bg-slate-950 border border-slate-700 rounded-xl px-2.5 py-2 text-sm font-mono text-cyan-300" />
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeEditModal()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-slate-300">
            Cancel
          </button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-orange-600 hover:bg-orange-500 text-xs font-bold text-white">
            Save Changes
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Hidden Canvas for High-Res PNG Poster Export -->
  <canvas id="poster-canvas" class="hidden"></canvas>
  
