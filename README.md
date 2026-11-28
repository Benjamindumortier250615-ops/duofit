<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>DuoFit — Suivi Nutrition & Objectifs en Duo</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
      overscroll-behavior-y: contain;
    }
    ::-webkit-scrollbar {
      width: 4px;
      height: 4px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    @keyframes pulse-soft {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.04); }
    }
    .animate-pulse-soft {
      animation: pulse-soft 2s infinite ease-in-out;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col selection:bg-emerald-200">

  <!-- Notification flottante -->
  <div id="toast" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-2xl shadow-xl text-sm font-medium transition-all duration-300 max-w-[92vw] bg-slate-900 text-white">
    <span id="toast-icon">✨</span>
    <span id="toast-msg">Message</span>
  </div>

  <!-- ÉCRAN DE CONNEXION AU SALON DUO -->
  <div id="login-screen" class="flex-1 flex flex-col justify-center items-center p-5 bg-gradient-to-br from-emerald-500 via-teal-600 to-cyan-700 text-white">
    <div class="w-full max-w-md bg-white/95 backdrop-blur-md text-slate-800 rounded-3xl shadow-2xl p-6 sm:p-8 space-y-6">
      <div class="text-center space-y-2">
        <div class="w-16 h-16 mx-auto rounded-2xl bg-gradient-to-tr from-emerald-500 to-teal-400 flex items-center justify-center shadow-lg text-white">
          <i data-lucide="heart-handshake" class="w-9 h-9"></i>
        </div>
        <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight text-slate-900">DuoFit</h1>
        <p class="text-sm text-slate-500">Suivez vos calories, votre hydratation et vos objectifs ensemble en temps réel.</p>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Code Salon partagé</label>
          <input id="room-code-input" type="text" placeholder="Ex: DUO2026" autocapitalize="characters"
            class="w-full px-4 py-3.5 rounded-2xl border-2 border-slate-200 focus:border-emerald-500 focus:outline-none text-center font-extrabold text-lg tracking-widest uppercase bg-slate-50" />
          <p class="text-[11px] text-slate-400 mt-1 text-center">Entrez exactement le même code sur les deux téléphones.</p>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Qui êtes-vous ?</label>
          <div class="grid grid-cols-2 gap-3">
            <button type="button" id="select-p1" onclick="selectRole('p1')"
              class="role-btn p-3.5 rounded-2xl border-2 border-emerald-500 bg-emerald-50 text-emerald-800 font-bold text-sm flex flex-col items-center gap-1 transition-all">
              <span class="text-xl">🧑</span>
              <span>Partenaire 1</span>
            </button>
            <button type="button" id="select-p2" onclick="selectRole('p2')"
              class="role-btn p-3.5 rounded-2xl border-2 border-slate-200 bg-white text-slate-600 font-bold text-sm flex flex-col items-center gap-1 transition-all">
              <span class="text-xl">👩</span>
              <span>Partenaire 2</span>
            </button>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Votre prénom</label>
          <input id="user-name-input" type="text" placeholder="Ex: Benjamin"
            class="w-full px-4 py-3 rounded-2xl border-2 border-slate-200 focus:border-emerald-500 focus:outline-none font-semibold text-base bg-slate-50" />
        </div>

        <button type="button" onclick="joinRoom()"
          class="w-full py-4 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-600 hover:to-teal-700 active:scale-[0.98] text-white font-bold text-base shadow-lg shadow-emerald-500/30 transition-all flex items-center justify-center gap-2">
          <span>Rejoindre notre espace</span>
          <i data-lucide="arrow-right" class="w-5 h-5"></i>
        </button>
      </div>
    </div>
  </div>

  <!-- APPLICATION PRINCIPALE -->
  <div id="app-screen" class="hidden flex-1 flex flex-col max-w-2xl w-full mx-auto pb-24">

    <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-slate-200/80 px-4 py-3">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-emerald-500 to-teal-500 flex items-center justify-center text-white font-extrabold shadow-sm">
            DF
          </div>
          <div>
            <div class="flex items-center gap-1.5">
              <span id="header-user-name" class="font-bold text-slate-900 text-sm sm:text-base">Moi</span>
              <span id="sync-dot" title="Statut de synchronisation" class="w-2.5 h-2.5 rounded-full bg-amber-400 inline-block"></span>
            </div>
            <p class="text-[11px] text-slate-400 font-medium">Salon : <span id="header-room-code" class="font-bold text-slate-600">---</span></p>
          </div>
        </div>

        <div class="flex items-center bg-slate-100 rounded-xl p-1">
          <button type="button" onclick="changeDate(-1)" class="p-1.5 rounded-lg hover:bg-white text-slate-600 transition" aria-label="Jour précédent">
            <i data-lucide="chevron-left" class="w-4 h-4"></i>
          </button>
          <span id="current-date-label" class="px-2 text-xs font-bold text-slate-700 min-w-[86px] text-center">Aujourd'hui</span>
          <button type="button" onclick="changeDate(1)" class="p-1.5 rounded-lg hover:bg-white text-slate-600 transition" aria-label="Jour suivant">
            <i data-lucide="chevron-right" class="w-4 h-4"></i>
          </button>
        </div>

        <button type="button" onclick="logoutRoom()" title="Changer de salon" class="p-2 rounded-xl text-slate-400 hover:text-rose-500 hover:bg-rose-50 transition">
          <i data-lucide="log-out" class="w-4 h-4"></i>
        </button>
      </div>
    </header>

    <!-- ONGLET 1 : JOURNAL & DUO -->
    <main id="tab-journal" class="p-4 space-y-5 flex-1">

      <section class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
        <!-- Carte MOI -->
        <div class="bg-white rounded-3xl p-4 shadow-sm border border-emerald-100 relative overflow-hidden">
          <div class="flex justify-between items-start mb-2">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-600 bg-emerald-50 px-2 py-0.5 rounded-full">Moi</span>
              <h2 id="my-card-name" class="font-extrabold text-lg text-slate-900 mt-1">Moi</h2>
            </div>
            <div class="text-right">
              <span id="my-cal-eaten" class="text-2xl font-extrabold text-slate-900">0</span>
              <span class="text-xs text-slate-400 font-medium block">/ <span id="my-cal-target">2000</span> kcal</span>
            </div>
          </div>

          <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden my-2.5">
            <div id="my-cal-bar" class="h-full bg-gradient-to-r from-emerald-500 to-teal-400 rounded-full transition-all duration-500" style="width: 0%"></div>
          </div>

          <div class="flex items-center justify-between text-xs text-slate-500 pt-1">
            <span>Restant : <strong id="my-cal-left" class="text-emerald-600">2000</strong> kcal</span>
            <div class="flex items-center gap-1.5 bg-sky-50 px-2.5 py-1 rounded-xl text-sky-700 font-bold">
              <i data-lucide="droplets" class="w-3.5 h-3.5 text-sky-500"></i>
              <span id="my-water-count">0</span>/8
              <button type="button" onclick="addWater(1)" class="ml-1 w-5 h-5 rounded-md bg-sky-500 text-white flex items-center justify-center text-xs hover:bg-sky-600 active:scale-90">+</button>
            </div>
          </div>
        </div>

        <!-- Carte PARTENAIRE -->
        <div class="bg-white rounded-3xl p-4 shadow-sm border border-indigo-100 relative overflow-hidden">
          <div class="flex justify-between items-start mb-2">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded-full">Partenaire</span>
              <h2 id="partner-card-name" class="font-extrabold text-lg text-slate-900 mt-1">En attente...</h2>
            </div>
            <div class="text-right">
              <span id="partner-cal-eaten" class="text-2xl font-extrabold text-slate-900">0</span>
              <span class="text-xs text-slate-400 font-medium block">/ <span id="partner-cal-target">2000</span> kcal</span>
            </div>
          </div>

          <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden my-2.5">
            <div id="partner-cal-bar" class="h-full bg-gradient-to-r from-indigo-500 to-purple-500 rounded-full transition-all duration-500" style="width: 0%"></div>
          </div>

          <div class="flex items-center justify-between text-xs text-slate-500 pt-1">
            <span class="flex items-center gap-1 text-sky-600 font-semibold">
              <i data-lucide="droplets" class="w-3.5 h-3.5"></i> <span id="partner-water-count">0</span>/8 verres
            </span>
            <button type="button" onclick="sendCheer()" class="px-2.5 py-1 rounded-xl bg-amber-100 hover:bg-amber-200 active:scale-95 text-amber-800 font-bold flex items-center gap-1 transition">
              <span>👏</span> Encourager
            </button>
          </div>
        </div>
      </section>

      <div id="cheer-banner" class="hidden bg-gradient-to-r from-amber-50 to-orange-50 border border-amber-200 rounded-2xl px-4 py-2.5 flex items-center justify-between text-xs text-amber-900">
        <div class="flex items-center gap-2">
          <span class="text-base animate-pulse-soft">🎉</span>
          <span id="cheer-text" class="font-semibold">Votre partenaire vous encourage !</span>
        </div>
        <span id="cheer-time" class="text-[10px] text-amber-600"></span>
      </div>

      <section class="bg-white rounded-3xl p-4 sm:p-5 shadow-sm border border-slate-200/80 space-y-3.5">
        <div class="flex items-center justify-between">
          <h3 class="font-bold text-slate-900 text-sm sm:text-base flex items-center gap-2">
            <i data-lucide="utensils" class="w-4 h-4 text-emerald-500"></i>
            Ajouter un repas ou aliment
          </h3>
          <select id="meal-category" class="text-xs font-bold bg-slate-100 text-slate-700 rounded-xl px-2.5 py-1.5 focus:outline-none">
            <option value="Petit-déjeuner">🌅 Petit-déj</option>
            <option value="Déjeuner" selected>☀️ Déjeuner</option>
            <option value="Dîner">🌙 Dîner</option>
            <option value="Collation">🍎 Collation</option>
          </select>
        </div>

        <div class="relative">
          <div class="relative flex items-center">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5"></i>
            <input id="food-search-input" type="text" autocomplete="off"
              placeholder="Rechercher un aliment (ex: Poulet, Riz, Banane...)"
              oninput="handleFoodSearch(this.value)"
              onfocus="handleFoodSearch(this.value)"
              class="w-full pl-10 pr-9 py-3 rounded-2xl border border-slate-200 focus:border-emerald-500 focus:outline-none text-sm font-medium bg-slate-50" />
            <button type="button" id="clear-search-btn" onclick="clearFoodSearch()" class="hidden absolute right-3 text-slate-400 hover:text-slate-600">
              <i data-lucide="x" class="w-4 h-4"></i>
            </button>
          </div>

          <div id="food-suggestions" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white rounded-2xl shadow-xl border border-slate-200 max-h-60 overflow-y-auto z-20 divide-y divide-slate-100">
          </div>
        </div>

        <div class="grid grid-cols-12 gap-2.5 items-center">
          <div class="col-span-5 relative">
            <input id="food-calories-input" type="number" inputmode="numeric" placeholder="Calories"
              oninput="updatePortionPreview()"
              class="w-full px-3.5 py-3 rounded-2xl border border-slate-200 focus:border-emerald-500 focus:outline-none text-sm font-bold bg-slate-50" />
            <span class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-semibold text-slate-400">kcal</span>
          </div>

          <div class="col-span-7 grid grid-cols-4 gap-1 bg-slate-100 p-1 rounded-2xl">
            <button type="button" onclick="setMultiplier(0.5)" class="mult-btn py-2 rounded-xl text-xs font-bold text-slate-600 transition" data-mult="0.5">x0.5</button>
            <button type="button" onclick="setMultiplier(1)" class="mult-btn py-2 rounded-xl text-xs font-bold bg-white text-emerald-700 shadow-sm transition" data-mult="1">x1</button>
            <button type="button" onclick="setMultiplier(1.5)" class="mult-btn py-2 rounded-xl text-xs font-bold text-slate-600 transition" data-mult="1.5">x1.5</button>
            <button type="button" onclick="setMultiplier(2)" class="mult-btn py-2 rounded-xl text-xs font-bold text-slate-600 transition" data-mult="2">x2</button>
          </div>
        </div>

        <button type="button" onclick="addFoodEntry()"
          class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-bold text-sm shadow-md shadow-emerald-600/20 transition flex items-center justify-center gap-2">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span>Ajouter au journal <span id="final-kcal-badge" class="hidden ml-1 bg-white/20 px-2 py-0.5 rounded-lg text-xs"></span></span>
        </button>
      </section>

      <section class="space-y-4">
        <div class="bg-white rounded-3xl p-4 shadow-sm border border-slate-200/80">
          <div class="flex items-center justify-between mb-3">
            <h4 class="font-bold text-slate-800 text-sm flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
              Mes repas du jour
            </h4>
            <span id="my-meals-count" class="text-xs font-semibold text-slate-400">0 aliment</span>
          </div>
          <div id="my-meals-list" class="space-y-2">
            <p class="text-xs text-slate-400 text-center py-4">Aucun repas enregistré pour cette date.</p>
          </div>
        </div>

        <div class="bg-white rounded-3xl p-4 shadow-sm border border-slate-200/80">
          <div class="flex items-center justify-between mb-3">
            <h4 class="font-bold text-slate-800 text-sm flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-indigo-500"></span>
              Repas de <span id="partner-list-title">mon partenaire</span>
            </h4>
            <span id="partner-meals-count" class="text-xs font-semibold text-slate-400">0 aliment</span>
          </div>
          <div id="partner-meals-list" class="space-y-2">
            <p class="text-xs text-slate-400 text-center py-4">En attente des repas de votre partenaire.</p>
          </div>
        </div>
      </section>
    </main>

    <!-- ONGLET 2 : OBJECTIFS & PROFIL -->
    <main id="tab-goals" class="hidden p-4 space-y-5 flex-1">
      <section class="bg-white rounded-3xl p-5 shadow-sm border border-slate-200/80 space-y-4">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
            <i data-lucide="target" class="w-5 h-5"></i>
          </div>
          <div>
            <h2 class="font-extrabold text-slate-900 text-base">Mes Objectifs & Calculateur</h2>
            <p class="text-xs text-slate-500">Ajustez votre profil pour calculer votre besoin quotidien.</p>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Sexe</label>
            <select id="goal-gender" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold">
              <option value="male">Homme</option>
              <option value="female">Femme</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Âge (ans)</label>
            <input id="goal-age" type="number" value="30" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Taille (cm)</label>
            <input id="goal-height" type="number" value="175" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Poids actuel (kg)</label>
            <input id="goal-weight" type="number" step="0.1" value="78" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Poids cible (kg)</label>
            <input id="goal-target-weight" type="number" step="0.1" value="72" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 mb-1">Activité</label>
            <select id="goal-activity" class="w-full px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-semibold">
              <option value="1.2">Sédentaire</option>
              <option value="1.375" selected>Léger (1-3x/sem)</option>
              <option value="1.55">Modéré (3-5x/sem)</option>
              <option value="1.725">Sportif (6-7x/sem)</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-500 mb-1">Objectif calorique quotidien (kcal)</label>
          <div class="flex gap-2">
            <input id="goal-daily-kcal" type="number" value="2000" class="flex-1 px-3.5 py-3 rounded-xl border-2 border-emerald-200 bg-emerald-50/50 text-base font-extrabold text-emerald-900" />
            <button type="button" onclick="autoCalculateKcal()" class="px-3.5 py-2 rounded-xl bg-slate-800 text-white text-xs font-bold hover:bg-slate-700 transition">
              Calculer (-400 kcal)
            </button>
          </div>
        </div>

        <button type="button" onclick="saveGoals()"
          class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-md transition">
          Enregistrer et synchroniser mes objectifs
        </button>
      </section>

      <section class="bg-white rounded-3xl p-5 shadow-sm border border-slate-200/80 space-y-3">
        <h3 class="font-bold text-slate-900 text-sm">Progression Poids du Duo</h3>
        <div class="grid grid-cols-2 gap-3 text-center">
          <div class="p-3.5 rounded-2xl bg-emerald-50 border border-emerald-100">
            <span class="text-xs font-bold text-emerald-700 block" id="summary-my-name">Moi</span>
            <span class="text-xl font-extrabold text-slate-900 mt-1 block"><span id="summary-my-weight">--</span> kg</span>
            <span class="text-[11px] text-slate-500">Cible : <span id="summary-my-target">--</span> kg</span>
          </div>
          <div class="p-3.5 rounded-2xl bg-indigo-50 border border-indigo-100">
            <span class="text-xs font-bold text-indigo-700 block" id="summary-partner-name">Partenaire</span>
            <span class="text-xl font-extrabold text-slate-900 mt-1 block"><span id="summary-partner-weight">--</span> kg</span>
            <span class="text-[11px] text-slate-500">Cible : <span id="summary-partner-target">--</span> kg</span>
          </div>
        </div>
      </section>
    </main>

    <nav class="fixed bottom-0 left-0 right-0 bg-white/95 backdrop-blur-md border-t border-slate-200 z-30">
      <div class="max-w-2xl mx-auto grid grid-cols-2 p-2 gap-2">
        <button type="button" id="nav-journal" onclick="switchTab('journal')"
          class="py-2.5 rounded-2xl bg-emerald-50 text-emerald-700 font-bold text-xs flex flex-col items-center gap-1 transition">
          <i data-lucide="calendar-days" class="w-5 h-5"></i>
          <span>Journal Duo</span>
        </button>
        <button type="button" id="nav-goals" onclick="switchTab('goals')"
          class="py-2.5 rounded-2xl text-slate-500 hover:bg-slate-50 font-bold text-xs flex flex-col items-center gap-1 transition">
          <i data-lucide="sliders-horizontal" class="w-5 h-5"></i>
          <span>Objectifs & Profil</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- Firebase Realtime Database SDK -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js";
    import { getDatabase, ref, set, onValue, off } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyDXz3oWm98DQs-OScVgnuKrFk8mIQC9f5k",
      authDomain: "duofit-ad505.firebaseapp.com",
      databaseURL: "https://duofit-ad505-default-rtdb.europe-west1.firebasedatabase.app",
      projectId: "duofit-ad505",
      storageBucket: "duofit-ad505.firebasestorage.app",
      messagingSenderId: "205007394338",
      appId: "1:205007394338:web:ad614cfa7f492039675c7b"
    };

    let app, rtdb;
    let activeRoomRef = null;
    let activeListener = null;

    try {
      app = initializeApp(firebaseConfig);
      rtdb = getDatabase(app);
    } catch (e) {
      console.warn("Erreur init Realtime Database :", e);
    }

    const BASE_FOODS = [
      { name: "Blanc de poulet grillé (150g)", kcal: 245, tag: "Protéines" },
      { name: "Steak haché 5% MG (125g)", kcal: 170, tag: "Protéines" },
      { name: "Pavé de saumon (150g)", kcal: 310, tag: "Poisson" },
      { name: "Œuf entier (1 unité)", kcal: 75, tag: "Protéines" },
      { name: "Omelette 3 œufs", kcal: 240, tag: "Protéines" },
      { name: "Thon au naturel (1 boîte 140g)", kcal: 155, tag: "Poisson" },
      { name: "Riz basmati cuit (150g)", kcal: 195, tag: "Féculent" },
      { name: "Pâtes cuites (150g)", kcal: 210, tag: "Féculent" },
      { name: "Pommes de terre vapeur (200g)", kcal: 160, tag: "Féculent" },
      { name: "Pain complet (2 tranches / 60g)", kcal: 150, tag: "Féculent" },
      { name: "Flocons d'avoine (50g)", kcal: 185, tag: "Petit-déj" },
      { name: "Banane moyenne (120g)", kcal: 105, tag: "Fruit" },
      { name: "Pomme moyenne (150g)", kcal: 80, tag: "Fruit" },
      { name: "Skyr nature (1 pot 150g)", kcal: 85, tag: "Laitage" },
      { name: "Fromage blanc 3% (150g)", kcal: 115, tag: "Laitage" },
      { name: "Avocat (1/2 fruit)", kcal: 120, tag: "Bon gras" },
      { name: "Amandes (1 poignée / 25g)", kcal: 150, tag: "Collation" },
      { name: "Beurre de cacahuète (1 c.à.s / 15g)", kcal: 95, tag: "Bon gras" },
      { name: "Huile d'olive (1 c.à.s / 10g)", kcal: 90, tag: "Cuisson" },
      { name: "Haricots verts / Brocolis (200g)", kcal: 65, tag: "Légumes" },
      { name: "Salade composée complète", kcal: 380, tag: "Repas" },
      { name: "Pizza Margherita (1/2 pizza)", kcal: 480, tag: "Plaisir" },
      { name: "Burger maison", kcal: 620, tag: "Plaisir" },
      { name: "Carrés de chocolat noir 70% (20g)", kcal: 115, tag: "Plaisir" },
      { name: "Café / Thé sans sucre", kcal: 2, tag: "Boisson" }
    ];

    const state = {
      roomCode: localStorage.getItem("duofit_room") || "",
      role: localStorage.getItem("duofit_role") || "p1",
      userName: localStorage.getItem("duofit_name") || "",
      selectedDate: getTodayStr(),
      multiplier: 1,
      roomData: {
        profiles: {
          p1: { name: "Partenaire 1", dailyKcal: 2000, weight: 78, targetWeight: 72, height: 175, age: 30, gender: "male", activity: 1.375 },
          p2: { name: "Partenaire 2", dailyKcal: 1800, weight: 65, targetWeight: 60, height: 165, age: 28, gender: "female", activity: 1.375 }
        },
        days: {},
        customFoods: {},
        lastCheer: null
      }
    };

    function getTodayStr() {
      return new Date().toISOString().split("T")[0];
    }

    function formatDateLabel(dateStr) {
      const today = getTodayStr();
      if (dateStr === today) return "Aujourd'hui";
      const yesterday = new Date(Date.now() - 86400000).toISOString().split("T")[0];
      if (dateStr === yesterday) return "Hier";
      const [y, m, d] = dateStr.split("-");
      return `${d}/${m}/${y}`;
    }

    window.showToast = function (msg, icon = "✨") {
      const toast = document.getElementById("toast");
      document.getElementById("toast-msg").textContent = msg;
      document.getElementById("toast-icon").textContent = icon;
      toast.classList.remove("hidden");
      toast.classList.add("flex");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add("hidden");
        toast.classList.remove("flex");
      }, 3000);
    };

    window.selectRole = function (role) {
      state.role = role;
      document.querySelectorAll(".role-btn").forEach(btn => {
        btn.classList.remove("border-emerald-500", "bg-emerald-50", "text-emerald-800");
        btn.classList.add("border-slate-200", "bg-white", "text-slate-600");
      });
      const activeBtn = document.getElementById(`select-${role}`);
      activeBtn.classList.remove("border-slate-200", "bg-white", "text-slate-600");
      activeBtn.classList.add("border-emerald-500", "bg-emerald-50", "text-emerald-800");
    };

    window.joinRoom = async function () {
      const codeInput = document.getElementById("room-code-input").value.trim().toUpperCase().replace(/[^A-Z0-9_-]/g, "");
      const nameInput = document.getElementById("user-name-input").value.trim();

      if (!codeInput) {
        showToast("Entrez un Code Salon (ex: DUO2026)", "⚠️");
        return;
      }
      if (!nameInput) {
        showToast("Entrez votre prénom", "⚠️");
        return;
      }

      state.roomCode = codeInput;
      state.userName = nameInput;

      localStorage.setItem("duofit_room", state.roomCode);
      localStorage.setItem("duofit_role", state.role);
      localStorage.setItem("duofit_name", state.userName);

      const cached = localStorage.getItem(`duofit_data_${state.roomCode}`);
      if (cached) {
        try {
          state.roomData = { ...state.roomData, ...JSON.parse(cached) };
        } catch (_) {}
      }

      if (!state.roomData.profiles) state.roomData.profiles = {};
      if (!state.roomData.profiles[state.role]) state.roomData.profiles[state.role] = { dailyKcal: 2000 };
      state.roomData.profiles[state.role].name = state.userName;

      document.getElementById("login-screen").classList.add("hidden");
      document.getElementById("app-screen").classList.remove("hidden");

      startSync();
      await persistRoomData();
      renderAll();
      showToast(`Connecté au salon ${state.roomCode} !`, "🤝");
    };

    window.logoutRoom = function () {
      if (activeRoomRef && activeListener) {
        off(activeRoomRef, "value", activeListener);
        activeRoomRef = null;
        activeListener = null;
      }
      localStorage.removeItem("duofit_room");
      document.getElementById("app-screen").classList.add("hidden");
      document.getElementById("login-screen").classList.remove("hidden");
    };

    function setSyncIndicator(online) {
      const dot = document.getElementById("sync-dot");
      if (online) {
        dot.classList.remove("bg-amber-400");
        dot.classList.add("bg-emerald-500");
        dot.title = "Synchronisé en direct sur le Cloud";
      } else {
        dot.classList.remove("bg-emerald-500");
        dot.classList.add("bg-amber-400");
        dot.title = "Sauvegarde locale active";
      }
    }

    function startSync() {
      if (!rtdb || !state.roomCode) {
        setSyncIndicator(false);
        return;
      }

      if (activeRoomRef && activeListener) {
        off(activeRoomRef, "value", activeListener);
      }

      activeRoomRef = ref(rtdb, `duofit_rooms/${state.roomCode}`);
      activeListener = onValue(activeRoomRef, (snapshot) => {
        setSyncIndicator(true);
        if (snapshot.exists()) {
          const remote = snapshot.val();
          const mergedProfiles = {
            ...state.roomData.profiles,
            ...(remote.profiles || {})
          };
          if (state.userName && mergedProfiles[state.role]) {
            mergedProfiles[state.role].name = state.userName;
          }

          state.roomData = {
            profiles: mergedProfiles,
            days: remote.days || {},
            customFoods: remote.customFoods || {},
            lastCheer: remote.lastCheer || null
          };
          localStorage.setItem(`duofit_data_${state.roomCode}`, JSON.stringify(state.roomData));
          renderAll();
        } else {
          persistRoomData();
        }
      }, (err) => {
        console.warn("Erreur écoute Realtime DB :", err.message);
        setSyncIndicator(false);
      });
    }

    async function persistRoomData() {
      if (!state.roomCode) return;
      localStorage.setItem(`duofit_data_${state.roomCode}`, JSON.stringify(state.roomData));

      if (rtdb) {
        try {
          const roomRef = ref(rtdb, `duofit_rooms/${state.roomCode}`);
          await set(roomRef, state.roomData);
          setSyncIndicator(true);
        } catch (err) {
          console.warn("Écriture Realtime DB impossible (local OK) :", err.message);
          setSyncIndicator(false);
        }
      }
    }

    function getDayData(dateStr) {
      if (!state.roomData.days) state.roomData.days = {};
      if (!state.roomData.days[dateStr]) {
        state.roomData.days[dateStr] = {
          p1: { meals: [], water: 0 },
          p2: { meals: [], water: 0 }
        };
      }
      if (!state.roomData.days[dateStr].p1) state.roomData.days[dateStr].p1 = { meals: [], water: 0 };
      if (!state.roomData.days[dateStr].p2) state.roomData.days[dateStr].p2 = { meals: [], water: 0 };
      if (!state.roomData.days[dateStr].p1.meals) state.roomData.days[dateStr].p1.meals = [];
      if (!state.roomData.days[dateStr].p2.meals) state.roomData.days[dateStr].p2.meals = [];
      return state.roomData.days[dateStr];
    }

    window.changeDate = function (delta) {
      const current = new Date(state.selectedDate + "T12:00:00");
      current.setDate(current.getDate() + delta);
      state.selectedDate = current.toISOString().split("T")[0];
      renderAll();
    };

    window.handleFoodSearch = function (query) {
      const box = document.getElementById("food-suggestions");
      const clearBtn = document.getElementById("clear-search-btn");
      const trimmed = query.trim().toLowerCase();

      if (trimmed.length > 0) {
        clearBtn.classList.remove("hidden");
      } else {
        clearBtn.classList.add("hidden");
      }

      const customList = Object.entries(state.roomData.customFoods || {}).map(([name, kcal]) => ({
        name,
        kcal: Number(kcal),
        tag: "Perso ⭐"
      }));

      const allFoods = [...customList, ...BASE_FOODS];
      const filtered = trimmed
        ? allFoods.filter(f => f.name.toLowerCase().includes(trimmed))
        : allFoods.slice(0, 8);

      if (filtered.length === 0) {
        box.classList.add("hidden");
        return;
      }

      box.innerHTML = filtered.slice(0, 12).map(item => `
        <button type="button" onclick="selectSuggestedFood('${item.name.replace(/'/g, "\\'")}', ${item.kcal})"
          class="w-full px-4 py-2.5 text-left hover:bg-emerald-50 flex items-center justify-between transition">
          <div>
            <span class="text-sm font-semibold text-slate-800 block">${item.name}</span>
            <span class="text-[10px] font-bold uppercase tracking-wider ${item.tag.includes('Perso') ? 'text-amber-600' : 'text-slate-400'}">${item.tag}</span>
          </div>
          <span class="text-xs font-extrabold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-lg">${item.kcal} kcal</span>
        </button>
      `).join("");
      box.classList.remove("hidden");
    };

    window.selectSuggestedFood = function (name, kcal) {
      document.getElementById("food-search-input").value = name;
      document.getElementById("food-calories-input").value = kcal;
      document.getElementById("food-suggestions").classList.add("hidden");
      updatePortionPreview();
    };

    window.clearFoodSearch = function () {
      document.getElementById("food-search-input").value = "";
      document.getElementById("food-calories-input").value = "";
      document.getElementById("food-suggestions").classList.add("hidden");
      document.getElementById("clear-search-btn").classList.add("hidden");
      updatePortionPreview();
    };

    document.addEventListener("click", (e) => {
      const box = document.getElementById("food-suggestions");
      const input = document.getElementById("food-search-input");
      if (box && !box.contains(e.target) && e.target !== input) {
        box.classList.add("hidden");
      }
    });

    window.setMultiplier = function (mult) {
      state.multiplier = mult;
      document.querySelectorAll(".mult-btn").forEach(btn => {
        if (Number(btn.dataset.mult) === mult) {
          btn.classList.add("bg-white", "text-emerald-700", "shadow-sm");
          btn.classList.remove("text-slate-600");
        } else {
          btn.classList.remove("bg-white", "text-emerald-700", "shadow-sm");
          btn.classList.add("text-slate-600");
        }
      });
      updatePortionPreview();
    };

    window.updatePortionPreview = function () {
      const baseKcal = Number(document.getElementById("food-calories-input").value) || 0;
      const badge = document.getElementById("final-kcal-badge");
      if (baseKcal > 0) {
        const total = Math.round(baseKcal * state.multiplier);
        badge.textContent = `${total} kcal`;
        badge.classList.remove("hidden");
      } else {
        badge.classList.add("hidden");
      }
    };

    window.addFoodEntry = async function () {
      const nameInput = document.getElementById("food-search-input");
      const calInput = document.getElementById("food-calories-input");
      const category = document.getElementById("meal-category").value;

      const foodName = nameInput.value.trim();
      const baseKcal = Number(calInput.value);

      if (!foodName) {
        showToast("Indiquez le nom du repas ou aliment", "⚠️");
        return;
      }
      if (!baseKcal || baseKcal <= 0) {
        showToast("Indiquez les calories (ex: 350)", "⚠️");
        return;
      }

      const finalKcal = Math.round(baseKcal * state.multiplier);
      const labelName = state.multiplier !== 1 ? `${foodName} (x${state.multiplier})` : foodName;

      const existsInBase = BASE_FOODS.some(f => f.name.toLowerCase() === foodName.toLowerCase());
      if (!existsInBase) {
        if (!state.roomData.customFoods) state.roomData.customFoods = {};
        const safeKey = foodName.replace(/[.#$/[\]]/g, "-");
        state.roomData.customFoods[safeKey] = Math.round(baseKcal);
      }

      const day = getDayData(state.selectedDate);
      const newMeal = {
        id: Date.now().toString(),
        name: labelName,
        kcal: finalKcal,
        category,
        time: new Date().toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" })
      };

      day[state.role].meals.unshift(newMeal);

      clearFoodSearch();
      setMultiplier(1);
      renderAll();
      await persistRoomData();
      showToast(`${labelName} ajouté (${finalKcal} kcal) !`, "✅");
    };

    window.deleteMeal = async function (mealId) {
      const day = getDayData(state.selectedDate);
      day[state.role].meals = day[state.role].meals.filter(m => m.id !== mealId);
      renderAll();
      await persistRoomData();
      showToast("Aliment supprimé", "🗑️");
    };

    window.addWater = async function (delta) {
      const day = getDayData(state.selectedDate);
      const current = day[state.role].water || 0;
      day[state.role].water = Math.max(0, Math.min(20, current + delta));
      renderAll();
      await persistRoomData();
      showToast(`Hydratation : ${day[state.role].water}/8 verres`, "💧");
    };

    window.sendCheer = async function () {
      const messages = [
        "Bravo, continue comme ça ! 💪",
        "On lâche rien aujourd'hui ! 🔥",
        "Super gestion de ta journée ! ⭐",
        "Tu gères, trop fier(e) de toi ! 🎉"
      ];
      const randomMsg = messages[Math.floor(Math.random() * messages.length)];
      state.roomData.lastCheer = {
        from: state.userName,
        text: randomMsg,
        time: new Date().toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" })
      };
      renderAll();
      await persistRoomData();
      showToast("Encouragement envoyé !", "👏");
    };

    window.switchTab = function (tab) {
      const journalTab = document.getElementById("tab-journal");
      const goalsTab = document.getElementById("tab-goals");
      const navJournal = document.getElementById("nav-journal");
      const navGoals = document.getElementById("nav-goals");

      if (tab === "journal") {
        journalTab.classList.remove("hidden");
        goalsTab.classList.add("hidden");
        navJournal.classList.add("bg-emerald-50", "text-emerald-700");
        navJournal.classList.remove("text-slate-500");
        navGoals.classList.remove("bg-emerald-50", "text-emerald-700");
        navGoals.classList.add("text-slate-500");
      } else {
        journalTab.classList.add("hidden");
        goalsTab.classList.remove("hidden");
        navGoals.classList.add("bg-emerald-50", "text-emerald-700");
        navGoals.classList.remove("text-slate-500");
        navJournal.classList.remove("bg-emerald-50", "text-emerald-700");
        navJournal.classList.add("text-slate-500");
        populateGoalsForm();
      }
    };

    window.autoCalculateKcal = function () {
      const gender = document.getElementById("goal-gender").value;
      const age = Number(document.getElementById("goal-age").value) || 30;
      const height = Number(document.getElementById("goal-height").value) || 170;
      const weight = Number(document.getElementById("goal-weight").value) || 70;
      const activity = Number(document.getElementById("goal-activity").value) || 1.375;

      let bmr = (10 * weight) + (6.25 * height) - (5 * age) + (gender === "male" ? 5 : -161);
      let tdee = Math.round(bmr * activity);
      let target = Math.max(1200, tdee - 400);

      document.getElementById("goal-daily-kcal").value = target;
      showToast(`Besoin estimé : ${tdee} kcal → Cible : ${target} kcal`, "🧮");
    };

    function populateGoalsForm() {
      const myProfile = state.roomData.profiles?.[state.role] || {};
      if (myProfile.gender) document.getElementById("goal-gender").value = myProfile.gender;
      if (myProfile.age) document.getElementById("goal-age").value = myProfile.age;
      if (myProfile.height) document.getElementById("goal-height").value = myProfile.height;
      if (myProfile.weight) document.getElementById("goal-weight").value = myProfile.weight;
      if (myProfile.targetWeight) document.getElementById("goal-target-weight").value = myProfile.targetWeight;
      if (myProfile.activity) document.getElementById("goal-activity").value = myProfile.activity;
      if (myProfile.dailyKcal) document.getElementById("goal-daily-kcal").value = myProfile.dailyKcal;
    }

    window.saveGoals = async function () {
      const profile = state.roomData.profiles[state.role] || {};
      profile.name = state.userName;
      profile.gender = document.getElementById("goal-gender").value;
      profile.age = Number(document.getElementById("goal-age").value) || 30;
      profile.height = Number(document.getElementById("goal-height").value) || 170;
      profile.weight = Number(document.getElementById("goal-weight").value) || 70;
      profile.targetWeight = Number(document.getElementById("goal-target-weight").value) || 65;
      profile.activity = Number(document.getElementById("goal-activity").value) || 1.375;
      profile.dailyKcal = Number(document.getElementById("goal-daily-kcal").value) || 2000;

      state.roomData.profiles[state.role] = profile;
      renderAll();
      await persistRoomData();
      showToast("Objectifs mis à jour et synchronisés !", "🎯");
    };

    function renderAll() {
      const myRole = state.role;
      const partnerRole = myRole === "p1" ? "p2" : "p1";

      const myProfile = state.roomData.profiles?.[myRole] || { name: state.userName, dailyKcal: 2000 };
      const partnerProfile = state.roomData.profiles?.[partnerRole] || { name: "Partenaire", dailyKcal: 2000 };

      const day = getDayData(state.selectedDate);
      const myDay = day[myRole] || { meals: [], water: 0 };
      const partnerDay = day[partnerRole] || { meals: [], water: 0 };

      document.getElementById("header-user-name").textContent = state.userName || myProfile.name;
      document.getElementById("header-room-code").textContent = state.roomCode;
      document.getElementById("current-date-label").textContent = formatDateLabel(state.selectedDate);

      const myTarget = myProfile.dailyKcal || 2000;
      const myEaten = (myDay.meals || []).reduce((sum, m) => sum + (Number(m.kcal) || 0), 0);
      const myPct = Math.min(100, Math.round((myEaten / myTarget) * 100));

      document.getElementById("my-card-name").textContent = state.userName || myProfile.name;
      document.getElementById("my-cal-eaten").textContent = myEaten;
      document.getElementById("my-cal-target").textContent = myTarget;
      document.getElementById("my-cal-left").textContent = Math.max(0, myTarget - myEaten);
      document.getElementById("my-cal-bar").style.width = `${myPct}%`;
      document.getElementById("my-water-count").textContent = myDay.water || 0;

      const partnerName = partnerProfile.name || "En attente...";
      const partnerTarget = partnerProfile.dailyKcal || 2000;
      const partnerEaten = (partnerDay.meals || []).reduce((sum, m) => sum + (Number(m.kcal) || 0), 0);
      const partnerPct = Math.min(100, Math.round((partnerEaten / partnerTarget) * 100));

      document.getElementById("partner-card-name").textContent = partnerName;
      document.getElementById("partner-cal-eaten").textContent = partnerEaten;
      document.getElementById("partner-cal-target").textContent = partnerTarget;
      document.getElementById("partner-cal-bar").style.width = `${partnerPct}%`;
      document.getElementById("partner-water-count").textContent = partnerDay.water || 0;

      const cheerBanner = document.getElementById("cheer-banner");
      if (state.roomData.lastCheer && state.roomData.lastCheer.text) {
        cheerBanner.classList.remove("hidden");
        document.getElementById("cheer-text").textContent = `${state.roomData.lastCheer.from} : "${state.roomData.lastCheer.text}"`;
        document.getElementById("cheer-time").textContent = state.roomData.lastCheer.time || "";
      } else {
        cheerBanner.classList.add("hidden");
      }

      document.getElementById("my-meals-count").textContent = `${myDay.meals.length} aliment${myDay.meals.length > 1 ? 's' : ''}`;
      const myListEl = document.getElementById("my-meals-list");
      if (myDay.meals.length === 0) {
        myListEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">Aucun repas enregistré pour cette date.</p>`;
      } else {
        myListEl.innerHTML = myDay.meals.map(m => `
          <div class="flex items-center justify-between p-3 rounded-2xl bg-slate-50 border border-slate-100">
            <div>
              <span class="text-sm font-bold text-slate-800 block">${m.name}</span>
              <span class="text-[11px] text-slate-400 font-medium">${m.category} • ${m.time || ""}</span>
            </div>
            <div class="flex items-center gap-2.5">
              <span class="text-xs font-extrabold text-emerald-700 bg-emerald-100/70 px-2.5 py-1 rounded-xl">${m.kcal} kcal</span>
              <button type="button" onclick="deleteMeal('${m.id}')" class="p-1.5 text-slate-400 hover:text-rose-500 transition" aria-label="Supprimer">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `).join("");
      }

      document.getElementById("partner-list-title").textContent = partnerName;
      document.getElementById("partner-meals-count").textContent = `${partnerDay.meals.length} aliment${partnerDay.meals.length > 1 ? 's' : ''}`;
      const partnerListEl = document.getElementById("partner-meals-list");
      if (partnerDay.meals.length === 0) {
        partnerListEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">Aucun repas enregistré par ${partnerName} pour cette date.</p>`;
      } else {
        partnerListEl.innerHTML = partnerDay.meals.map(m => `
          <div class="flex items-center justify-between p-3 rounded-2xl bg-indigo-50/40 border border-indigo-100/60">
            <div>
              <span class="text-sm font-bold text-slate-800 block">${m.name}</span>
              <span class="text-[11px] text-slate-400 font-medium">${m.category} • ${m.time || ""}</span>
            </div>
            <span class="text-xs font-extrabold text-indigo-700 bg-indigo-100/70 px-2.5 py-1 rounded-xl">${m.kcal} kcal</span>
          </div>
        `).join("");
      }

      document.getElementById("summary-my-name").textContent = state.userName || myProfile.name;
      document.getElementById("summary-my-weight").textContent = myProfile.weight || "--";
      document.getElementById("summary-my-target").textContent = myProfile.targetWeight || "--";

      document.getElementById("summary-partner-name").textContent = partnerName;
      document.getElementById("summary-partner-weight").textContent = partnerProfile.weight || "--";
      document.getElementById("summary-partner-target").textContent = partnerProfile.targetWeight || "--";

      if (window.lucide) {
        window.lucide.createIcons();
      }
    }

    window.addEventListener("DOMContentLoaded", () => {
      if (window.lucide) window.lucide.createIcons();

      if (state.roomCode && state.userName) {
        document.getElementById("room-code-input").value = state.roomCode;
        document.getElementById("user-name-input").value = state.userName;
        selectRole(state.role);

        const cached = localStorage.getItem(`duofit_data_${state.roomCode}`);
        if (cached) {
          try {
            state.roomData = { ...state.roomData, ...JSON.parse(cached) };
          } catch (_) {}
        }

        document.getElementById("login-screen").classList.add("hidden");
        document.getElementById("app-screen").classList.remove("hidden");
        startSync();
        renderAll();
      }
    });
  </script>
</body>
</html>
