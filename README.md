# p5thzn4tk8-ui.github.io
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <title>Gruppenkasse</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #f2f2f7;
            color: #1c1c1e;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: none;
        }
        /* Verstecke Scrollbars für ein natives iOS App-Gefühl */
        ::-webkit-scrollbar {
            display: none;
        }
        .ios-card {
            background-color: #ffffff;
            border-radius: 16px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.03);
        }
        .ios-btn-primary {
            background-color: #007aff;
            color: #ffffff;
            border-radius: 14px;
            transition: transform 0.1s ease, background-color 0.15s ease;
        }
        .ios-btn-primary:active {
            transform: scale(0.97);
            background-color: #0062cc;
        }
        .ios-btn-success {
            background-color: #34c759;
            color: #ffffff;
            border-radius: 14px;
            transition: transform 0.1s ease, background-color 0.15s ease;
        }
        .ios-btn-success:active {
            transform: scale(0.97);
            background-color: #28a745;
        }
        .ios-input {
            background-color: #f2f2f7;
            border-radius: 12px;
            border: 1.5px solid transparent;
            transition: border-color 0.2s ease, background-color 0.2s ease;
        }
        .ios-input:focus {
            outline: none;
            background-color: #ffffff;
            border-color: #007aff;
        }
        .safe-pt {
            padding-top: calc(12px + var(--safe-top));
        }
        .safe-pb {
            padding-bottom: calc(12px + var(--safe-bottom));
        }
        .main-pb {
            padding-bottom: calc(95px + var(--safe-bottom));
        }
        /* Bottom Sheet Animation */
        .sheet-backdrop {
            transition: opacity 0.25s ease;
        }
        .sheet-content {
            transition: transform 0.3s cubic-bezier(0.32, 0.72, 0, 1);
            padding-bottom: calc(20px + var(--safe-bottom));
        }
    </style>
</head>
<body class="flex justify-center min-h-screen">

    <!-- App Container (iPhone-optimiert, max 480px auf Desktop) -->
    <div id="app" class="w-full max-w-[480px] bg-[#f2f2f7] min-h-screen flex flex-col relative shadow-2xl">

        <!-- Sticky Top Header: Live Kassenbestand -->
        <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-gray-200/80 safe-pt px-4 pb-3">
            <div class="flex items-center justify-between">
                <div>
                    <div class="flex items-center gap-1.5">
                        <span class="text-xs font-semibold uppercase tracking-wider text-gray-500">Kassenbestand</span>
                        <span id="round-badge" class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-blue-100 text-blue-700">Runde #1 · 20,00 €</span>
                    </div>
                    <div id="balance-display" class="text-3xl font-extrabold tracking-tight text-gray-900 mt-0.5">0,00 €</div>
                </div>
                <button onclick="openBaseModal()" class="flex flex-col items-end justify-center min-h-[44px] px-3 py-1.5 rounded-xl bg-gray-100 active:bg-gray-200 transition">
                    <span class="text-[11px] font-medium text-gray-500">Startbetrag <i class="fa-solid fa-pen text-[9px] ml-0.5"></i></span>
                    <span id="base-amount-display" class="text-sm font-bold text-gray-800">0,00 €</span>
                </button>
            </div>
            <!-- Einnahmen & Ausgaben Kurzübersicht -->
            <div class="flex items-center gap-4 mt-2 pt-2 border-t border-gray-100 text-xs font-medium">
                <span class="text-emerald-600 flex items-center gap-1">
                    <i class="fa-solid fa-arrow-trend-up"></i> Einnahmen: <strong id="total-in-display">0,00 €</strong>
                </span>
                <span class="text-rose-600 flex items-center gap-1">
                    <i class="fa-solid fa-arrow-trend-down"></i> Ausgaben: <strong id="total-out-display">0,00 €</strong>
                </span>
            </div>
        </header>

        <!-- Hauptbereich (Tabs) -->
        <main class="flex-1 px-4 pt-4 main-pb space-y-4">

            <!-- TAB 1: GRUPPE & BESTELLUNG -->
            <section id="tab-group" class="space-y-4">

                <!-- Aktuelle Bestellliste (Aggregiert) -->
                <div class="ios-card p-4 border border-blue-100/80 bg-gradient-to-br from-white to-blue-50/40">
                    <div class="flex items-center justify-between mb-2.5">
                        <div class="flex items-center gap-2">
                            <div class="w-8 h-8 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center">
                                <i class="fa-solid fa-mug-hot text-sm"></i>
                            </div>
                            <div>
                                <h2 class="text-base font-bold text-gray-900 leading-tight">Aktuelle Bestellung</h2>
                                <p id="order-subtitle" class="text-xs text-gray-500">Noch keine Getränke gewählt</p>
                            </div>
                        </div>
                        <button onclick="resetAllDrinks()" id="btn-reset-drinks" class="hidden text-xs font-semibold text-gray-500 hover:text-gray-800 bg-gray-100 active:bg-gray-200 px-3 py-2 rounded-xl min-h-[36px]">
                            <i class="fa-solid fa-rotate-left mr-1"></i>Leeren
                        </button>
                    </div>

                    <!-- Aggregierte Getränke-Pills -->
                    <div id="aggregated-orders" class="flex flex-wrap gap-2 my-3">
                        <span class="text-sm text-gray-400 italic">Wähle unten bei den Personen ein Getränk aus...</span>
                    </div>

                    <!-- Primäre Aktionen: Bestellung bezahlen & Pfand zurückbuchen -->
                    <div class="grid grid-cols-1 gap-2">
                        <button onclick="openCheckoutModal()" class="w-full ios-btn-primary min-h-[48px] font-semibold text-[15px] flex items-center justify-center gap-2 shadow-sm">
                            <i class="fa-solid fa-receipt"></i>
                            <span>Runde bezahlen / Ausgabe buchen</span>
                        </button>
                        <button onclick="openDepositModal()" class="w-full ios-btn-success min-h-[46px] font-semibold text-[14px] flex items-center justify-center gap-2 shadow-sm">
                            <i class="fa-solid fa-mug-saucer"></i>
                            <span>Pfand zurückbuchen</span>
                        </button>
                    </div>
                </div>

                <!-- Teilnehmer hinzufügen (Daumenfreundlich) -->
                <div class="ios-card p-3">
                    <form onsubmit="handleAddParticipant(event)" class="flex gap-2">
                        <input type="text" id="new-person-name" placeholder="Name hinzufügen (z. B. Lisa)..." autocomplete="off"
                            class="ios-input flex-1 px-3.5 min-h-[46px] text-[16px] text-gray-900 placeholder-gray-400">
                        <button type="submit" class="ios-btn-primary px-4 min-h-[46px] font-semibold text-sm flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-plus text-base"></i>
                        </button>
                    </form>
                </div>

                <!-- Teilnehmerliste Header -->
                <div class="flex items-center justify-between px-1">
                    <h3 class="text-xs font-bold uppercase tracking-wider text-gray-500">
                        Teilnehmer (<span id="participant-count">0</span>)
                    </h3>
                    <span id="paid-count-label" class="text-xs font-semibold text-emerald-600">0 / 0 bezahlt</span>
                </div>

                <!-- Teilnehmer Karten -->
                <div id="participants-list" class="space-y-2.5">
                    <!-- Dynamisch gerendert -->
                </div>

            </section>

            <!-- TAB 2: KASSE & RUNDEN -->
            <section id="tab-cash" class="hidden space-y-4">

                <!-- Aktive Einzahlungsrunde -->
                <div class="ios-card p-4 space-y-4">
                    <div class="flex items-start justify-between">
                        <div>
                            <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Aktive Einzahlung</span>
                            <h2 id="cash-round-title" class="text-xl font-extrabold text-gray-900 mt-0.5">Einzahlungsrunde #1</h2>
                            <p class="text-xs text-gray-500 mt-0.5">Jeder gesetzte Haken zählt diesen Betrag zur Kasse.</p>
                        </div>
                        <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-coins text-lg"></i>
                        </div>
                    </div>

                    <!-- Betrag pro Person in aktueller Runde anpassen -->
                    <div class="bg-gray-50 p-3 rounded-xl flex items-center justify-between">
                        <div>
                            <div class="text-xs font-medium text-gray-500">Beitrag pro Person (Runde #<span id="cash-round-num">1</span>)</div>
                            <div id="current-round-fee-display" class="text-lg font-bold text-gray-900">20,00 €</div>
                        </div>
                        <button onclick="openEditCurrentFeeModal()" class="min-h-[44px] px-3.5 bg-white border border-gray-200 rounded-xl text-sm font-semibold text-gray-700 active:bg-gray-100">
                            Betrag ändern
                        </button>
                    </div>

                    <!-- Neue Einzahlungsrunde starten -->
                    <button onclick="openNewRoundModal()" class="w-full ios-btn-success min-h-[50px] font-bold text-[15px] flex items-center justify-center gap-2 shadow-sm">
                        <i class="fa-solid fa-rotate"></i>
                        <span>Neue Einzahlungsrunde starten</span>
                    </button>
                    <p class="text-[11px] text-gray-400 text-center leading-snug">
                        Setzt alle „Eingezahlt“-Häkchen für die neue Runde zurück, behält aber das bisherige Geld sicher in der Kasse.
                    </p>
                </div>

                <!-- Kassen-Aufschlüsselung -->
                <div class="ios-card p-4 space-y-3">
                    <h3 class="text-sm font-bold text-gray-900">Kassen-Übersicht</h3>
                    <div class="space-y-2 text-sm">
                        <div class="flex justify-between py-1.5 border-b border-gray-100">
                            <span class="text-gray-600">Startbetrag / Grundkasse</span>
                            <span id="breakdown-base" class="font-semibold text-gray-900">0,00 €</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-gray-100">
                            <span class="text-gray-600">Abgeschlossene Einzahlungsrunden</span>
                            <span id="breakdown-past-rounds" class="font-semibold text-emerald-600">+ 0,00 €</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-gray-100">
                            <span class="text-gray-600">Aktuelle Runde (<span id="breakdown-active-count">0</span> Pers.)</span>
                            <span id="breakdown-active-round" class="font-semibold text-emerald-600">+ 0,00 €</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-gray-100">
                            <span class="text-gray-600">Pfandrückgaben</span>
                            <span id="breakdown-deposits" class="font-semibold text-emerald-600">+ 0,00 €</span>
                        </div>
                        <div class="flex justify-between py-1.5 border-b border-gray-100">
                            <span class="text-gray-600">Ausgaben / Bestellungen</span>
                            <span id="breakdown-expenses" class="font-semibold text-rose-600">- 0,00 €</span>
                        </div>
                        <div class="flex justify-between pt-2 text-base font-extrabold">
                            <span class="text-gray-900">Aktueller Bestand</span>
                            <span id="breakdown-total" class="text-gray-900">0,00 €</span>
                        </div>
                    </div>
                </div>

                <!-- Schnelle freie Ausgabe, Pfand & Reset -->
                <div class="ios-card p-4 space-y-3">
                    <h3 class="text-sm font-bold text-gray-900">Weitere Optionen</h3>
                    <button onclick="openDepositModal()" class="w-full min-h-[46px] bg-emerald-50 active:bg-emerald-100 text-emerald-700 font-semibold text-sm rounded-xl flex items-center justify-center gap-2">
                        <i class="fa-solid fa-mug-saucer text-emerald-600"></i>
                        <span>Pfand zurückbuchen</span>
                    </button>
                    <button onclick="openCheckoutModal(true)" class="w-full min-h-[46px] bg-gray-100 active:bg-gray-200 text-gray-800 font-semibold text-sm rounded-xl flex items-center justify-center gap-2">
                        <i class="fa-solid fa-minus-circle text-rose-500"></i>
                        <span>Sonstige Ausgabe erfassen</span>
                    </button>
                    <button onclick="openResetAllModal()" class="w-full min-h-[46px] bg-rose-50 active:bg-rose-100 text-rose-600 font-semibold text-sm rounded-xl flex items-center justify-center gap-2">
                        <i class="fa-solid fa-trash-can"></i>
                        <span>Neuen Abend starten (Kasse leeren)</span>
                    </button>
                </div>

                <!-- Abende speichern & laden (Archiv / Snapshots) -->
                <div class="ios-card p-4 space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <h3 class="text-sm font-bold text-gray-900">Abende / Speicher</h3>
                            <p class="text-[11px] text-gray-500">Speichert den kompletten Stand lokal auf dem iPhone.</p>
                        </div>
                        <div class="w-9 h-9 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-bookmark text-sm"></i>
                        </div>
                    </div>

                    <button onclick="openSaveEveningModal()" class="w-full ios-btn-primary min-h-[46px] font-semibold text-sm flex items-center justify-center gap-2 shadow-xs">
                        <i class="fa-solid fa-floppy-disk"></i>
                        <span>Aktuellen Abend speichern</span>
                    </button>

                    <div id="saved-evenings-list" class="space-y-2 pt-1">
                        <!-- Dynamisch gerendert -->
                    </div>
                </div>

            </section>

            <!-- TAB 3: KASSENBUCH / VERLAUF -->
            <section id="tab-history" class="hidden space-y-3">
                <div class="flex items-center justify-between px-1">
                    <h2 class="text-xs font-bold uppercase tracking-wider text-gray-500">Kassenbuch & Buchungen</h2>
                    <span id="history-count" class="text-xs text-gray-400">0 Einträge</span>
                </div>

                <!-- Schnellzugriff Pfandrückgabe im Kassenbuch-Tab -->
                <button onclick="openDepositModal()" class="w-full ios-btn-success min-h-[46px] font-semibold text-sm flex items-center justify-center gap-2 shadow-xs">
                    <i class="fa-solid fa-mug-saucer"></i>
                    <span>Pfand zurückbuchen</span>
                </button>

                <div id="history-list" class="space-y-2.5">
                    <!-- Dynamisch gerendert -->
                </div>
            </section>

        </main>

        <!-- Fixierte iOS Bottom Navigation (3 Tabs für perfekte Einhandbedienung) -->
        <nav class="fixed bottom-0 w-full max-w-[480px] z-30 bg-white/95 backdrop-blur-md border-t border-gray-200/90 safe-pb px-2 pt-1.5">
            <div class="grid grid-cols-3 gap-1">
                <button onclick="switchTab('group')" id="nav-group" class="flex flex-col items-center justify-center min-h-[50px] rounded-xl text-blue-600 transition">
                    <i class="fa-solid fa-users text-lg mb-0.5"></i>
                    <span class="text-[11px] font-semibold">Gruppe & Order</span>
                </button>
                <button onclick="switchTab('cash')" id="nav-cash" class="flex flex-col items-center justify-center min-h-[50px] rounded-xl text-gray-400 hover:text-gray-600 transition">
                    <i class="fa-solid fa-wallet text-lg mb-0.5"></i>
                    <span class="text-[11px] font-semibold">Kasse & Runden</span>
                </button>
                <button onclick="switchTab('history')" id="nav-history" class="flex flex-col items-center justify-center min-h-[50px] rounded-xl text-gray-400 hover:text-gray-600 transition">
                    <i class="fa-solid fa-clock-rotate-left text-lg mb-0.5"></i>
                    <span class="text-[11px] font-semibold">Verlauf</span>
                </button>
            </div>
        </nav>

        <!-- Toast Benachrichtigung -->
        <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 bg-gray-900/90 text-white text-sm font-medium px-4 py-2.5 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-200 flex items-center gap-2 whitespace-nowrap">
            <i id="toast-icon" class="fa-solid fa-check-circle text-emerald-400"></i>
            <span id="toast-msg">Gespeichert</span>
        </div>

        <!-- MODALS / BOTTOM SHEETS -->
        <div id="modal-overlay" onclick="closeAllModals()" class="fixed inset-0 z-40 bg-black/40 backdrop-blur-[2px] hidden opacity-0 sheet-backdrop"></div>

        <!-- Modal 1: Ausgabe / Bestellung buchen -->
        <div id="modal-checkout" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 id="checkout-modal-title" class="text-lg font-extrabold text-gray-900 mb-1">Bestellung bezahlen</h3>
            <p id="checkout-summary-text" class="text-xs text-gray-500 mb-4">Betrag wird direkt vom Kassenbestand abgezogen.</p>

            <form onsubmit="submitCheckout(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Bezahlter Gesamtbetrag (€)</label>
                    <input type="text" inputmode="decimal" id="checkout-amount" placeholder="0,00" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-gray-900">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Notiz / Stand (Optional)</label>
                    <input type="text" id="checkout-note" placeholder="z. B. Runde 1 – Glühweinstand"
                        class="ios-input w-full px-4 min-h-[46px] text-[16px] text-gray-900">
                </div>
                <label id="checkout-clear-drinks-wrapper" class="flex items-center gap-3 p-3 bg-gray-50 rounded-xl cursor-pointer min-h-[48px]">
                    <input type="checkbox" id="checkout-clear-drinks" class="w-5 h-5 rounded accent-blue-600">
                    <span class="text-sm font-medium text-gray-700">Getränkeauswahl danach für nächste Runde leeren</span>
                </label>
                <div class="grid grid-cols-2 gap-2.5 pt-2">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-primary font-bold">Betrag abziehen</button>
                </div>
            </form>
        </div>

        <!-- Modal 2: Neue Einzahlungsrunde starten -->
        <div id="modal-new-round" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 class="text-lg font-extrabold text-gray-900 mb-1">Neue Einzahlungsrunde</h3>
            <p class="text-xs text-gray-500 mb-4">Alle Häkchen werden für die neue Runde zurückgesetzt. Bisherige Einnahmen bleiben in der Kasse gespeichert.</p>

            <form onsubmit="submitNewRound(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Neuer Betrag pro Person (€)</label>
                    <input type="text" inputmode="decimal" id="new-round-fee" value="20,00" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-gray-900">
                </div>
                <!-- Schnellwahl-Buttons -->
                <div class="grid grid-cols-4 gap-2">
                    <button type="button" onclick="setQuickFee('new-round-fee', '5,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">5 €</button>
                    <button type="button" onclick="setQuickFee('new-round-fee', '10,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">10 €</button>
                    <button type="button" onclick="setQuickFee('new-round-fee', '20,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">20 €</button>
                    <button type="button" onclick="setQuickFee('new-round-fee', '50,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">50 €</button>
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-2">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-success font-bold">Runde starten</button>
                </div>
            </form>
        </div>

        <!-- Modal 3: Aktuellen Rundenbeitrag ändern -->
        <div id="modal-edit-fee" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 class="text-lg font-extrabold text-gray-900 mb-1">Beitrag anpassen</h3>
            <p class="text-xs text-gray-500 mb-4">Ändert den Betrag pro Person für die aktuell laufende Einzahlungsrunde.</p>

            <form onsubmit="submitEditCurrentFee(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Betrag pro Person (€)</label>
                    <input type="text" inputmode="decimal" id="edit-current-fee-input" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-gray-900">
                </div>
                <div class="grid grid-cols-4 gap-2">
                    <button type="button" onclick="setQuickFee('edit-current-fee-input', '5,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">5 €</button>
                    <button type="button" onclick="setQuickFee('edit-current-fee-input', '10,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">10 €</button>
                    <button type="button" onclick="setQuickFee('edit-current-fee-input', '20,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">20 €</button>
                    <button type="button" onclick="setQuickFee('edit-current-fee-input', '50,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">50 €</button>
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-2">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-primary font-bold">Speichern</button>
                </div>
            </form>
        </div>

        <!-- Modal 4: Startbetrag / Grundbetrag festlegen -->
        <div id="modal-base" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 class="text-lg font-extrabold text-gray-900 mb-1">Startbetrag / Grundkasse</h3>
            <p class="text-xs text-gray-500 mb-4">Falls bereits Geld vorab in der Kasse ist (z. B. Restgeld vom letzten Mal).</p>

            <form onsubmit="submitBaseAmount(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Grundbetrag (€)</label>
                    <input type="text" inputmode="decimal" id="base-amount-input" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-gray-900">
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-2">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-primary font-bold">Speichern</button>
                </div>
            </form>
        </div>

        <!-- Modal 5: Eigenes Getränk für Person eingeben -->
        <div id="modal-custom-drink" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 class="text-lg font-extrabold text-gray-900 mb-1">Getränk wählen</h3>
            <p id="custom-drink-person-label" class="text-xs text-gray-500 mb-3">Für Teilnehmer</p>

            <!-- Schnelle Getränkewahl Buttons -->
            <div id="quick-drinks-grid" class="grid grid-cols-2 gap-2 mb-4 max-h-[240px] overflow-y-auto">
                <!-- Dynamisch gefüllt -->
            </div>

            <form onsubmit="submitCustomDrink(event)" class="space-y-3 border-t border-gray-100 pt-3">
                <label class="block text-xs font-bold uppercase text-gray-500">Oder eigenes Getränk eintippen</label>
                <div class="flex gap-2">
                    <input type="text" id="custom-drink-input" placeholder="z. B. Eierpunsch, Apfelwein..."
                        class="ios-input flex-1 px-3.5 min-h-[46px] text-[16px] text-gray-900">
                    <button type="submit" class="ios-btn-primary px-4 min-h-[46px] font-bold text-sm">OK</button>
                </div>
            </form>
        </div>

        <!-- Modal 6: Bestätigung (Löschen / Reset) -->
        <div id="modal-confirm" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 id="confirm-title" class="text-lg font-extrabold text-gray-900 mb-1">Wirklich fortfahren?</h3>
            <p id="confirm-text" class="text-sm text-gray-600 mb-5">Diese Aktion kann nicht rückgängig gemacht werden.</p>
            <div class="grid grid-cols-2 gap-2.5">
                <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                <button type="button" id="confirm-action-btn" class="min-h-[48px] rounded-xl bg-rose-600 active:bg-rose-700 text-white font-bold">Löschen</button>
            </div>
        </div>

        <!-- Modal 7: Pfandrückgabe buchen -->
        <div id="modal-deposit" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <div class="flex items-center gap-2.5 mb-1">
                <div class="w-8 h-8 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-mug-saucer text-sm"></i>
                </div>
                <h3 class="text-lg font-extrabold text-gray-900">Pfand zurückbuchen</h3>
            </div>
            <p class="text-xs text-gray-500 mb-4">Der Pfandbetrag wird direkt wieder dem Kassenbestand gutgeschrieben.</p>

            <form onsubmit="submitDepositReturn(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Erhaltener Pfandbetrag (€)</label>
                    <input type="text" inputmode="decimal" id="deposit-amount" placeholder="0,00" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-emerald-700">
                </div>

                <!-- Schnellwahl typische Pfandbeträge -->
                <div>
                    <span class="block text-[11px] font-semibold text-gray-400 mb-1.5">Schnellwahl Betrag</span>
                    <div class="grid grid-cols-5 gap-1.5">
                        <button type="button" onclick="setQuickDeposit('3,00', '')" class="min-h-[42px] bg-emerald-50 active:bg-emerald-100 text-emerald-800 border border-emerald-200/70 rounded-xl text-xs font-bold">+3 €</button>
                        <button type="button" onclick="setQuickDeposit('5,00', '')" class="min-h-[42px] bg-emerald-50 active:bg-emerald-100 text-emerald-800 border border-emerald-200/70 rounded-xl text-xs font-bold">+5 €</button>
                        <button type="button" onclick="setQuickDeposit('10,00', '')" class="min-h-[42px] bg-emerald-50 active:bg-emerald-100 text-emerald-800 border border-emerald-200/70 rounded-xl text-xs font-bold">+10 €</button>
                        <button type="button" onclick="setQuickDeposit('15,00', '')" class="min-h-[42px] bg-emerald-50 active:bg-emerald-100 text-emerald-800 border border-emerald-200/70 rounded-xl text-xs font-bold">+15 €</button>
                        <button type="button" onclick="setQuickDeposit('20,00', '')" class="min-h-[42px] bg-emerald-50 active:bg-emerald-100 text-emerald-800 border border-emerald-200/70 rounded-xl text-xs font-bold">+20 €</button>
                    </div>
                </div>

                <!-- Tassen-Rechner (z.B. 3 € oder 5 € Pfand pro Tasse) -->
                <div class="bg-gray-50 p-3 rounded-xl space-y-2">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-gray-600">Tassen-Rechner</span>
                        <div class="flex items-center gap-1 bg-white p-0.5 rounded-lg border border-gray-200">
                            <button type="button" id="cup-rate-3" onclick="setCupRate(3)" class="px-2.5 py-1 rounded-md text-xs font-bold bg-emerald-600 text-white transition">3 € / Tasse</button>
                            <button type="button" id="cup-rate-5" onclick="setCupRate(5)" class="px-2.5 py-1 rounded-md text-xs font-bold text-gray-600 transition">5 € / Tasse</button>
                        </div>
                    </div>
                    <div class="grid grid-cols-6 gap-1.5">
                        <button type="button" onclick="applyCupCount(1)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">1×</button>
                        <button type="button" onclick="applyCupCount(2)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">2×</button>
                        <button type="button" onclick="applyCupCount(3)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">3×</button>
                        <button type="button" onclick="applyCupCount(4)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">4×</button>
                        <button type="button" onclick="applyCupCount(5)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">5×</button>
                        <button type="button" onclick="applyCupCount(6)" class="min-h-[38px] bg-white border border-gray-200 active:bg-gray-100 rounded-lg text-xs font-bold text-gray-800">6×</button>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Notiz (Optional)</label>
                    <input type="text" id="deposit-note" placeholder="z. B. Pfand Runde 1"
                        class="ios-input w-full px-4 min-h-[46px] text-[16px] text-gray-900">
                </div>

                <div class="grid grid-cols-2 gap-2.5 pt-2">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-success font-bold">Pfand gutschreiben</button>
                </div>
            </form>
        </div>

        <!-- Modal 8: Individueller Einzahlungsbetrag pro Person -->
        <div id="modal-custom-fee" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 id="custom-fee-title" class="text-lg font-extrabold text-gray-900 mb-1">Individueller Betrag</h3>
            <p id="custom-fee-subtitle" class="text-xs text-gray-500 mb-4">Abweichender Einzahlungsbetrag für diese Person.</p>

            <form onsubmit="submitCustomFee(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Betrag für diese Person (€)</label>
                    <input type="text" inputmode="decimal" id="custom-fee-input" placeholder="0,00" required
                        class="ios-input w-full px-4 min-h-[52px] text-2xl font-extrabold text-gray-900">
                </div>
                <div class="grid grid-cols-4 gap-2">
                    <button type="button" onclick="setQuickFee('custom-fee-input', '5,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">5 €</button>
                    <button type="button" onclick="setQuickFee('custom-fee-input', '10,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">10 €</button>
                    <button type="button" onclick="setQuickFee('custom-fee-input', '15,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">15 €</button>
                    <button type="button" onclick="setQuickFee('custom-fee-input', '30,00')" class="min-h-[40px] bg-gray-100 active:bg-gray-200 rounded-xl text-sm font-bold text-gray-700">30 €</button>
                </div>
                <button type="button" onclick="resetPersonFeeToDefault()" class="w-full min-h-[42px] bg-amber-50 active:bg-amber-100 text-amber-800 border border-amber-200/80 rounded-xl text-xs font-bold">
                    <i class="fa-solid fa-rotate-left mr-1"></i>Auf Standard zurücksetzen (<span id="custom-fee-default-label">20,00 €</span>)
                </button>
                <div class="grid grid-cols-2 gap-2.5 pt-1">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-primary font-bold">Speichern</button>
                </div>
            </form>
        </div>

        <!-- Modal 9: Aktuellen Abend speichern -->
        <div id="modal-save-evening" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[480px] z-50 bg-white rounded-t-3xl p-5 shadow-2xl hidden translate-y-full sheet-content">
            <div class="w-10 h-1.5 bg-gray-300 rounded-full mx-auto mb-4"></div>
            <h3 class="text-lg font-extrabold text-gray-900 mb-1">Abend speichern</h3>
            <p class="text-xs text-gray-500 mb-4">Speichert Teilnehmer, Getränke, Startbetrag, Runden und alle Buchungen als Snapshot.</p>

            <form onsubmit="submitSaveEvening(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-gray-500 mb-1.5">Name / Datum</label>
                    <input type="text" id="save-evening-name" placeholder="z. B. Weihnachtsmarkt 17.12." required
                        class="ios-input w-full px-4 min-h-[48px] text-[16px] font-semibold text-gray-900">
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-1">
                    <button type="button" onclick="closeAllModals()" class="min-h-[48px] rounded-xl bg-gray-100 font-semibold text-gray-700">Abbrechen</button>
                    <button type="submit" class="min-h-[48px] ios-btn-primary font-bold">Speichern</button>
                </div>
            </form>
        </div>

    </div>

    <script>
        // Exakte Getränkeliste mit Wunsch-Emojis
        const DEFAULT_DRINKS = [
            { name: 'Kein Getränk', icon: '⏸️' },
            { name: 'Bier', icon: '🍺' },
            { name: 'Radler', icon: '🍺🍋' },
            { name: 'Rotwein', icon: '🍷' },
            { name: 'Weißwein', icon: '🥂' },
            { name: 'Cola', icon: '🥤' },
            { name: 'Fanta', icon: '🍊' },
            { name: 'Sprite', icon: '🍋' },
            { name: 'Glühwein Rot', icon: '❤️☕' },
            { name: 'Glühwein Weiß', icon: '🤍☕' },
            { name: 'Glühwein Rot mit Schuss', icon: '❤️☕💥' },
            { name: 'Glühwein Weiß mit Schuss', icon: '🤍☕💥' },
            { name: 'Kinderpunsch', icon: '🍎' },
            { name: 'Kinderpunsch mit Schuss', icon: '🍎💥' },
            { name: 'Kakao', icon: '☕' },
            { name: 'Kakao mit Schuss', icon: '☕💥' }
        ];

        const STORAGE_KEY = 'gruppenkasse_state_v1';
        const ARCHIVE_KEY = 'gruppenkasse_archive_v1';

        // Initialer App-Status
        let state = {
            baseAmount: 0,
            currentRound: 1,
            currentRoundFee: 20,
            pastRoundsTotal: 0, // Summe aller abgeschlossenen Einzahlungsrunden
            customDrinkOptions: [],
            participants: [
                { id: 'p1', name: 'Franz', paid: true, customFee: null, drink: 'Glühwein Rot' },
                { id: 'p2', name: 'Peter', paid: true, customFee: null, drink: 'Fanta' },
                { id: 'p3', name: 'Elisa', paid: false, customFee: null, drink: 'Fanta' }
            ],
            history: [
                {
                    id: 'h1',
                    type: 'info',
                    title: 'Gruppenkasse gestartet',
                    amount: 0,
                    time: getCurrentTime()
                }
            ]
        };

        // Hilfsfunktionen (fehlten zuvor und verursachten den ReferenceError)
        function formatEuro(value) {
            const num = Number(value) || 0;
            return num.toLocaleString('de-DE', { style: 'currency', currency: 'EUR' });
        }

        function parseEuroInput(str) {
            if (!str) return NaN;
            const cleaned = String(str).replace(/\s/g, '').replace('€', '').replace(',', '.');
            return parseFloat(cleaned);
        }

        function getCurrentTime() {
            const now = new Date();
            return now.toLocaleTimeString('de-DE', { hour: '2-digit', minute: '2-digit' }) + ' Uhr';
        }

        function escapeHtml(text) {
            if (text === null || text === undefined) return '';
            return String(text)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        let savedEvenings = [];
        let activeDrinkPersonId = null;
        let activeFeePersonId = null;
        let pendingConfirmCallback = null;
        let selectedCupRate = 3;

        // Beim Laden: State und Archiv aus localStorage holen
        function init() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    state = { ...state, ...parsed };
                }
                const archive = localStorage.getItem(ARCHIVE_KEY);
                if (archive) {
                    savedEvenings = JSON.parse(archive) || [];
                }
            } catch (e) {
                console.error('Fehler beim Laden aus localStorage:', e);
            }
            renderAll();
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                console.error('Fehler beim Speichern:', e);
            }
        }

        function saveArchive() {
            try {
                localStorage.setItem(ARCHIVE_KEY, JSON.stringify(savedEvenings));
            } catch (e) {
                console.error('Fehler beim Speichern des Archivs:', e);
            }
        }

        // Effektiver Einzahlungsbetrag einer Person (individuell oder Standard)
        function getEffectiveFee(person) {
            return (person && person.customFee !== null && person.customFee !== undefined && !isNaN(person.customFee))
                ? Number(person.customFee)
                : Number(state.currentRoundFee);
        }

        function hasCustomFee(person) {
            return person && person.customFee !== null && person.customFee !== undefined && !isNaN(person.customFee);
        }

        // Berechnungen
        function calculateTotals() {
            const paidParticipants = state.participants.filter(p => p.paid);
            const paidCount = paidParticipants.length;
            const activeRoundIncome = paidParticipants.reduce((sum, p) => sum + getEffectiveFee(p), 0);
            const totalDeposits = state.history
                .filter(item => item.type === 'deposit_return')
                .reduce((sum, item) => sum + item.amount, 0);
            const totalIncome = state.baseAmount + state.pastRoundsTotal + activeRoundIncome + totalDeposits;
            const totalExpenses = state.history
                .filter(item => item.type === 'expense')
                .reduce((sum, item) => sum + item.amount, 0);
            const balance = totalIncome - totalExpenses;

            return {
                paidCount,
                activeRoundIncome,
                totalDeposits,
                totalIncome,
                totalExpenses,
                balance
            };
        }

        // Haupt-Render-Funktion
        function renderAll() {
            const totals = calculateTotals();

            // 1. Header & Kassenbestand
            const balanceEl = document.getElementById('balance-display');
            balanceEl.textContent = formatEuro(totals.balance);
            balanceEl.className = `text-3xl font-extrabold tracking-tight mt-0.5 ${totals.balance < 0 ? 'text-rose-600' : 'text-gray-900'}`;

            document.getElementById('round-badge').textContent = `Runde #${state.currentRound} · ${formatEuro(state.currentRoundFee)}`;
            document.getElementById('base-amount-display').textContent = formatEuro(state.baseAmount);
            document.getElementById('total-in-display').textContent = formatEuro(totals.totalIncome);
            document.getElementById('total-out-display').textContent = formatEuro(totals.totalExpenses);

            // 2. Aggregierte Bestellliste
            renderAggregatedOrders();

            // 3. Teilnehmerliste (zweizeiliges Layout)
            renderParticipants(totals.paidCount);

            // 4. Tab 2: Kasse & Runden + Archiv
            document.getElementById('cash-round-title').textContent = `Einzahlungsrunde #${state.currentRound}`;
            document.getElementById('cash-round-num').textContent = state.currentRound;
            document.getElementById('current-round-fee-display').textContent = formatEuro(state.currentRoundFee);

            document.getElementById('breakdown-base').textContent = formatEuro(state.baseAmount);
            document.getElementById('breakdown-past-rounds').textContent = '+ ' + formatEuro(state.pastRoundsTotal);
            document.getElementById('breakdown-active-count').textContent = totals.paidCount;
            document.getElementById('breakdown-active-round').textContent = '+ ' + formatEuro(totals.activeRoundIncome);
            document.getElementById('breakdown-deposits').textContent = '+ ' + formatEuro(totals.totalDeposits);
            document.getElementById('breakdown-expenses').textContent = '- ' + formatEuro(totals.totalExpenses);
            document.getElementById('breakdown-total').textContent = formatEuro(totals.balance);

            renderSavedEvenings();

            // 5. Tab 3: Verlauf
            renderHistory();
        }

        function renderAggregatedOrders() {
            const counts = {};
            let totalDrinks = 0;

            state.participants.forEach(p => {
                if (p.drink && p.drink !== 'Kein Getränk') {
                    counts[p.drink] = (counts[p.drink] || 0) + 1;
                    totalDrinks++;
                }
            });

            const container = document.getElementById('aggregated-orders');
            const subtitle = document.getElementById('order-subtitle');
            const resetBtn = document.getElementById('btn-reset-drinks');

            if (totalDrinks === 0) {
                subtitle.textContent = 'Aktuell keine Getränke ausgewählt';
                resetBtn.classList.add('hidden');
                container.innerHTML = `<span class="text-sm text-gray-400">Tippe unten bei den Personen auf das Getränk, um die Bestellung zusammenzustellen.</span>`;
                return;
            }

            subtitle.textContent = `${totalDrinks} ${totalDrinks === 1 ? 'Getränk' : 'Getränke'} insgesamt`;
            resetBtn.classList.remove('hidden');

            // Sortieren nach Häufigkeit absteigend
            const sorted = Object.entries(counts).sort((a, b) => b[1] - a[1]);

            container.innerHTML = sorted.map(([drink, count]) => {
                const iconObj = DEFAULT_DRINKS.find(d => d.name === drink);
                const icon = iconObj ? iconObj.icon : '🍹';
                return `
                    <div class="flex items-center gap-2 bg-white border border-blue-200/80 shadow-xs px-3.5 py-2 rounded-xl">
                        <span class="text-base font-extrabold text-blue-600">${count}×</span>
                        <span class="text-sm font-bold text-gray-900">${icon} ${escapeHtml(drink)}</span>
                    </div>
                `;
            }).join('');
        }

        function renderParticipants(paidCount) {
            const listEl = document.getElementById('participants-list');
            document.getElementById('participant-count').textContent = state.participants.length;
            document.getElementById('paid-count-label').textContent = `${paidCount} / ${state.participants.length} bezahlt`;

            if (state.participants.length === 0) {
                listEl.innerHTML = `
                    <div class="ios-card p-8 text-center text-gray-400">
                        <i class="fa-solid fa-user-plus text-2xl mb-2 text-gray-300"></i>
                        <p class="text-sm font-medium">Noch keine Teilnehmer eingetragen.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = state.participants.map(p => {
                const isPause = !p.drink || p.drink === 'Kein Getränk';
                const iconObj = DEFAULT_DRINKS.find(d => d.name === p.drink);
                const drinkIcon = iconObj ? iconObj.icon : '🍹';
                const effectiveFee = getEffectiveFee(p);
                const isCustom = hasCustomFee(p);

                return `
                    <div class="ios-card p-3 space-y-2.5 transition">
                        <!-- Obere Zeile: Checkbox + vollständiger Name + individueller Betrag + Löschen -->
                        <div class="flex items-center justify-between gap-2">
                            <button onclick="togglePaid('${p.id}')" class="flex items-center gap-3 flex-1 min-w-0 min-h-[44px] text-left">
                                <div class="w-8 h-8 rounded-xl flex items-center justify-center shrink-0 transition-colors ${p.paid ? 'bg-emerald-500 text-white shadow-xs' : 'bg-gray-100 text-transparent border-2 border-gray-300'}">
                                    <i class="fa-solid fa-check text-sm"></i>
                                </div>
                                <div class="min-w-0 flex-1">
                                    <div class="text-[16px] font-bold text-gray-900 leading-snug break-words">${escapeHtml(p.name)}</div>
                                    <div class="flex items-center gap-1.5 flex-wrap mt-0.5">
                                        <span class="text-xs font-semibold ${p.paid ? 'text-emerald-600' : 'text-gray-400'}">
                                            ${p.paid ? 'Eingezahlt' : 'Noch offen'}
                                        </span>
                                        ${isCustom ? `<span class="text-[10px] font-bold px-1.5 py-0.5 rounded-md bg-amber-100 text-amber-800">Sonderbetrag</span>` : ''}
                                    </div>
                                </div>
                            </button>

                            <div class="flex items-center gap-1 shrink-0">
                                <button onclick="openCustomFeeModal('${p.id}')" class="min-h-[38px] px-2.5 rounded-xl text-xs font-bold flex items-center gap-1 transition ${isCustom ? 'bg-amber-50 text-amber-800 border border-amber-200/80 active:bg-amber-100' : 'bg-gray-100 text-gray-700 active:bg-gray-200'}">
                                    <span>${formatEuro(effectiveFee)}</span>
                                    <i class="fa-solid fa-pen text-[9px] opacity-60"></i>
                                </button>
                                <button onclick="confirmRemoveParticipant('${p.id}')" aria-label="Entfernen" class="w-9 h-9 rounded-xl text-gray-300 hover:text-rose-500 active:bg-rose-50 active:text-rose-600 flex items-center justify-center shrink-0 transition">
                                    <i class="fa-solid fa-xmark text-base"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Untere Zeile: Getränkeauswahl über die volle Breite -->
                        <button onclick="openDrinkSelector('${p.id}')" class="w-full min-h-[44px] px-3.5 py-2 rounded-xl text-sm font-bold flex items-center justify-between gap-2 transition ${isPause ? 'bg-gray-100 text-gray-500 active:bg-gray-200' : 'bg-blue-50 text-blue-800 border border-blue-200/80 active:bg-blue-100'}">
                            <span class="flex items-center gap-2 min-w-0 text-left">
                                <span class="text-base shrink-0">${isPause ? '⏸️' : drinkIcon}</span>
                                <span class="truncate">${escapeHtml(isPause ? 'Getränk wählen...' : p.drink)}</span>
                            </span>
                            <i class="fa-solid fa-chevron-down text-xs opacity-60 shrink-0"></i>
                        </button>
                    </div>
                `;
            }).join('');
        }

        function renderSavedEvenings() {
            const listEl = document.getElementById('saved-evenings-list');
            if (!listEl) return;

            if (savedEvenings.length === 0) {
                listEl.innerHTML = `<div class="text-xs text-gray-400 text-center py-2">Noch keine gespeicherten Abende vorhanden.</div>`;
                return;
            }

            listEl.innerHTML = savedEvenings.map(ev => `
                <div class="bg-gray-50 border border-gray-200/70 rounded-xl p-3 flex items-center justify-between gap-2">
                    <div class="min-w-0 flex-1">
                        <div class="text-sm font-bold text-gray-900 truncate">${escapeHtml(ev.name)}</div>
                        <div class="text-[11px] text-gray-500 mt-0.5">
                            ${ev.participantCount} Pers. · Bestand: <strong class="text-gray-800">${formatEuro(ev.balance)}</strong>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button onclick="confirmLoadEvening('${ev.id}')" class="min-h-[36px] px-3 rounded-lg bg-blue-600 active:bg-blue-700 text-white text-xs font-bold">
                            Laden
                        </button>
                        <button onclick="confirmDeleteEvening('${ev.id}')" aria-label="Abend löschen" class="w-9 h-9 rounded-lg bg-white border border-gray-200 text-gray-400 active:bg-rose-50 active:text-rose-600 flex items-center justify-center">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function renderHistory() {
            const listEl = document.getElementById('history-list');
            document.getElementById('history-count').textContent = `${state.history.length} Einträge`;

            if (state.history.length === 0) {
                listEl.innerHTML = `<div class="ios-card p-6 text-center text-sm text-gray-400">Keine Buchungen vorhanden.</div>`;
                return;
            }

            // Neueste Einträge zuerst anzeigen
            const reversed = [...state.history].reverse();

            listEl.innerHTML = reversed.map(item => {
                let iconHtml = '';
                let amountHtml = '';
                let badgeHtml = '';
                let deleteBtn = '';

                if (item.type === 'expense') {
                    iconHtml = `<div class="w-9 h-9 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center shrink-0"><i class="fa-solid fa-receipt text-sm"></i></div>`;
                    amountHtml = `<span class="text-sm font-extrabold text-rose-600">- ${formatEuro(item.amount)}</span>`;
                    deleteBtn = `
                        <button onclick="confirmDeleteHistoryItem('${item.id}')" aria-label="Buchung löschen" class="ml-2 w-9 h-9 rounded-lg text-gray-400 active:bg-rose-50 active:text-rose-600 flex items-center justify-center">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    `;
                } else if (item.type === 'deposit_return') {
                    iconHtml = `<div class="w-9 h-9 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0"><i class="fa-solid fa-mug-saucer text-sm"></i></div>`;
                    badgeHtml = `<span class="inline-flex items-center px-1.5 py-0.5 rounded-md text-[10px] font-bold bg-emerald-100 text-emerald-700 mr-1.5">Pfand</span>`;
                    amountHtml = `<span class="text-sm font-extrabold text-emerald-600">+ ${formatEuro(item.amount)}</span>`;
                    deleteBtn = `
                        <button onclick="confirmDeleteHistoryItem('${item.id}')" aria-label="Buchung löschen" class="ml-2 w-9 h-9 rounded-lg text-gray-400 active:bg-rose-50 active:text-rose-600 flex items-center justify-center">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    `;
                } else if (item.type === 'round_closed') {
                    iconHtml = `<div class="w-9 h-9 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0"><i class="fa-solid fa-piggy-bank text-sm"></i></div>`;
                    amountHtml = `<span class="text-sm font-extrabold text-emerald-600">+ ${formatEuro(item.amount)}</span>`;
                    deleteBtn = `
                        <button onclick="confirmDeleteHistoryItem('${item.id}')" aria-label="Buchung löschen" class="ml-2 w-9 h-9 rounded-lg text-gray-400 active:bg-rose-50 active:text-rose-600 flex items-center justify-center">
                            <i class="fa-solid fa-trash-can text-xs"></i>
                        </button>
                    `;
                } else {
                    iconHtml = `<div class="w-9 h-9 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center shrink-0"><i class="fa-solid fa-circle-info text-sm"></i></div>`;
                    amountHtml = item.amount > 0 ? `<span class="text-sm font-bold text-gray-700">${formatEuro(item.amount)}</span>` : '';
                }

                return `
                    <div class="ios-card p-3.5 flex items-center justify-between gap-3">
                        <div class="flex items-center gap-3 min-w-0">
                            ${iconHtml}
                            <div class="min-w-0">
                                <div class="text-sm font-bold text-gray-900 truncate flex items-center">${badgeHtml}<span class="truncate">${escapeHtml(item.title)}</span></div>
                                <div class="text-xs text-gray-400">${escapeHtml(item.time)}</div>
                            </div>
                        </div>
                        <div class="flex items-center shrink-0">
                            ${amountHtml}
                            ${deleteBtn}
                        </div>
                    </div>
                `;
            }).join('');
        }

        // INTERAKTIONEN: Teilnehmer & Getränke
        function handleAddParticipant(e) {
            e.preventDefault();
            const input = document.getElementById('new-person-name');
            const name = input.value.trim();
            if (!name) return;

            state.participants.push({
                id: 'p_' + Date.now(),
                name: name,
                paid: false,
                customFee: null,
                drink: 'Kein Getränk'
            });

            input.value = '';
            saveState();
            renderAll();
            showToast(`${name} hinzugefügt`);
        }

        function togglePaid(id) {
            const person = state.participants.find(p => p.id === id);
            if (!person) return;
            person.paid = !person.paid;
            saveState();
            renderAll();
        }

        function openCustomFeeModal(personId) {
            activeFeePersonId = personId;
            const person = state.participants.find(p => p.id === personId);
            if (!person) return;

            const currentVal = getEffectiveFee(person);
            document.getElementById('custom-fee-title').textContent = `Betrag für ${person.name}`;
            document.getElementById('custom-fee-subtitle').textContent = `Standard-Rundenbetrag: ${formatEuro(state.currentRoundFee)}`;
            document.getElementById('custom-fee-default-label').textContent = formatEuro(state.currentRoundFee);
            document.getElementById('custom-fee-input').value = currentVal.toFixed(2).replace('.', ',');

            openSheet('modal-custom-fee');
            setTimeout(() => document.getElementById('custom-fee-input').focus(), 300);
        }

        function submitCustomFee(e) {
            e.preventDefault();
            if (!activeFeePersonId) return;
            const person = state.participants.find(p => p.id === activeFeePersonId);
            if (!person) return;

            const val = parseEuroInput(document.getElementById('custom-fee-input').value);
            if (isNaN(val) || val < 0) {
                showToast('Bitte gültigen Betrag eingeben', true);
                return;
            }

            if (Math.abs(val - state.currentRoundFee) < 0.001) {
                person.customFee = null;
            } else {
                person.customFee = val;
            }

            saveState();
            renderAll();
            closeAllModals();
            showToast(`Betrag für ${person.name} gespeichert`);
        }

        function resetPersonFeeToDefault() {
            if (!activeFeePersonId) return;
            const person = state.participants.find(p => p.id === activeFeePersonId);
            if (!person) return;

            person.customFee = null;
            saveState();
            renderAll();
            closeAllModals();
            showToast(`Auf Standard (${formatEuro(state.currentRoundFee)}) zurückgesetzt`);
        }

        function confirmRemoveParticipant(id) {
            const person = state.participants.find(p => p.id === id);
            if (!person) return;
            const effectiveFee = getEffectiveFee(person);

            openConfirmModal(
                `${person.name} entfernen?`,
                person.paid
                    ? `Achtung: ${person.name} hat in dieser Runde bereits ${formatEuro(effectiveFee)} eingezahlt. Beim Entfernen wird dieser Beitrag wieder abgezogen.`
                    : `Möchtest du ${person.name} wirklich aus der Liste löschen?`,
                () => {
                    state.participants = state.participants.filter(p => p.id !== id);
                    saveState();
                    renderAll();
                    showToast(`${person.name} entfernt`);
                }
            );
        }

        function resetAllDrinks() {
            state.participants.forEach(p => p.drink = 'Kein Getränk');
            saveState();
            renderAll();
            showToast('Getränkeliste geleert');
        }

        // Getränke-Auswahl Modal
        function openDrinkSelector(personId) {
            activeDrinkPersonId = personId;
            const person = state.participants.find(p => p.id === personId);
            if (!person) return;

            document.getElementById('custom-drink-person-label').textContent = `Getränk für ${person.name} wählen`;
            document.getElementById('custom-drink-input').value = '';

            // Alle verfügbaren Getränke kombinieren
            const allDrinks = [...DEFAULT_DRINKS];
            state.customDrinkOptions.forEach(customName => {
                if (!allDrinks.some(d => d.name.toLowerCase() === customName.toLowerCase())) {
                    allDrinks.push({ name: customName, icon: '🍹' });
                }
            });

            const grid = document.getElementById('quick-drinks-grid');
            grid.innerHTML = allDrinks.map(d => {
                const isSelected = person.drink === d.name;
                return `
                    <button type="button" onclick="selectDrinkForPerson('${escapeHtml(d.name).replace(/'/g, "\\'")}')"
                        class="min-h-[46px] px-3 py-2 rounded-xl text-left text-sm font-semibold flex items-center gap-2 transition ${isSelected ? 'bg-blue-600 text-white shadow-xs' : 'bg-gray-100 text-gray-800 active:bg-gray-200'}">
                        <span>${d.icon}</span>
                        <span class="truncate">${escapeHtml(d.name)}</span>
                    </button>
                `;
            }).join('');

            openSheet('modal-custom-drink');
        }

        function selectDrinkForPerson(drinkName) {
            if (!activeDrinkPersonId) return;
            const person = state.participants.find(p => p.id === activeDrinkPersonId);
            if (person) {
                person.drink = drinkName;
                saveState();
                renderAll();
            }
            closeAllModals();
        }

        function submitCustomDrink(e) {
            e.preventDefault();
            const val = document.getElementById('custom-drink-input').value.trim();
            if (!val) return;

            if (!state.customDrinkOptions.includes(val)) {
                state.customDrinkOptions.push(val);
            }
            selectDrinkForPerson(val);
        }

        // INTERAKTIONEN: Kasse, Runden & Ausgaben
        function openBaseModal() {
            const input = document.getElementById('base-amount-input');
            input.value = state.baseAmount.toFixed(2).replace('.', ',');
            openSheet('modal-base');
            setTimeout(() => input.focus(), 300);
        }

        function submitBaseAmount(e) {
            e.preventDefault();
            const val = parseEuroInput(document.getElementById('base-amount-input').value);
            if (isNaN(val) || val < 0) {
                showToast('Bitte gültigen Betrag eingeben', true);
                return;
            }
            state.baseAmount = val;
            saveState();
            renderAll();
            closeAllModals();
            showToast(`Startbetrag auf ${formatEuro(val)} gesetzt`);
        }

        function openEditCurrentFeeModal() {
            const input = document.getElementById('edit-current-fee-input');
            input.value = state.currentRoundFee.toFixed(2).replace('.', ',');
            openSheet('modal-edit-fee');
            setTimeout(() => input.focus(), 300);
        }

        function submitEditCurrentFee(e) {
            e.preventDefault();
            const val = parseEuroInput(document.getElementById('edit-current-fee-input').value);
            if (isNaN(val) || val <= 0) {
                showToast('Bitte gültigen Betrag eingeben', true);
                return;
            }
            state.currentRoundFee = val;
            saveState();
            renderAll();
            closeAllModals();
            showToast(`Rundenbetrag auf ${formatEuro(val)} geändert`);
        }

        function openResetAllModal() {
            openConfirmModal(
                'Neuen Abend starten?',
                'Aktuelle Teilnehmer, Buchungen und der Kassenbestand werden geleert. Dein Archiv (gespeicherte Abende) bleibt erhalten.',
                () => {
                    state = {
                        baseAmount: 0,
                        currentRound: 1,
                        currentRoundFee: 20,
                        pastRoundsTotal: 0,
                        customDrinkOptions: [],
                        participants: [],
                        history: [
                            {
                                id: 'h_' + Date.now(),
                                type: 'info',
                                title: 'Neuer Abend gestartet',
                                amount: 0,
                                time: getCurrentTime()
                            }
                        ]
                    };
                    saveState();
                    renderAll();
                    switchTab('group');
                    showToast('Kasse geleert – bereit für den Abend!');
                }
            );
        }

        function openCheckoutModal(isGenericExpense = false) {
            const amountInput = document.getElementById('checkout-amount');
            const noteInput = document.getElementById('checkout-note');
            const clearWrapper = document.getElementById('checkout-clear-drinks-wrapper');

            amountInput.value = '';

            if (isGenericExpense) {
                document.getElementById('checkout-modal-title').textContent = 'Ausgabe erfassen';
                document.getElementById('checkout-summary-text').textContent = 'Betrag wird direkt vom Kassenbestand abgezogen.';
                noteInput.value = '';
                clearWrapper.classList.add('hidden');
            } else {
                document.getElementById('checkout-modal-title').textContent = 'Bestellung bezahlen';
                // Aktuelle Getränke als Standardnotiz vorschlagen
                const counts = {};
                state.participants.forEach(p => {
                    if (p.drink && p.drink !== 'Kein Getränk') {
                        counts[p.drink] = (counts[p.drink] || 0) + 1;
                    }
                });
                const summaryParts = Object.entries(counts).map(([d, c]) => `${c}x ${d}`);
                const summaryStr = summaryParts.length > 0 ? summaryParts.join(', ') : 'Getränkerunde';

                document.getElementById('checkout-summary-text').textContent = summaryParts.length > 0
                    ? `Bestellung: ${summaryStr}`
                    : 'Gib den bezahlten Gesamtbetrag ein.';
                noteInput.value = summaryStr;
                clearWrapper.classList.remove('hidden');
                document.getElementById('checkout-clear-drinks').checked = false;
            }

            openSheet('modal-checkout');
            setTimeout(() => amountInput.focus(), 300);
        }

        function submitCheckout(e) {
            e.preventDefault();
            const amount = parseEuroInput(document.getElementById('checkout-amount').value);
            if (isNaN(amount) || amount <= 0) {
                showToast('Bitte gültigen Betrag eingeben', true);
                return;
            }

            const note = document.getElementById('checkout-note').value.trim() || 'Ausgabe / Runde bezahlt';
            const clearDrinks = document.getElementById('checkout-clear-drinks').checked;

            state.history.push({
                id: 'exp_' + Date.now(),
                type: 'expense',
                title: note,
                amount: amount,
                time: getCurrentTime()
            });

            if (clearDrinks) {
                state.participants.forEach(p => p.drink = 'Kein Getränk');
            }

            saveState();
            renderAll();
            closeAllModals();
            showToast(`${formatEuro(amount)} abgezogen`);
        }

        // INTERAKTIONEN: Pfandrückgabe
        function openDepositModal() {
            const amountInput = document.getElementById('deposit-amount');
            const noteInput = document.getElementById('deposit-note');
            amountInput.value = '';
            noteInput.value = '';
            openSheet('modal-deposit');
            setTimeout(() => amountInput.focus(), 300);
        }

        function setQuickDeposit(amountStr, noteStr) {
            document.getElementById('deposit-amount').value = amountStr;
            if (noteStr) {
                document.getElementById('deposit-note').value = noteStr;
            }
        }

        function setCupRate(rate) {
            selectedCupRate = rate;
            const btn3 = document.getElementById('cup-rate-3');
            const btn5 = document.getElementById('cup-rate-5');
            if (rate === 3) {
                btn3.className = 'px-2.5 py-1 rounded-md text-xs font-bold bg-emerald-600 text-white transition';
                btn5.className = 'px-2.5 py-1 rounded-md text-xs font-bold text-gray-600 transition';
            } else {
                btn5.className = 'px-2.5 py-1 rounded-md text-xs font-bold bg-emerald-600 text-white transition';
                btn3.className = 'px-2.5 py-1 rounded-md text-xs font-bold text-gray-600 transition';
            }
        }

        function applyCupCount(count) {
            const total = count * selectedCupRate;
            document.getElementById('deposit-amount').value = total.toFixed(2).replace('.', ',');
            document.getElementById('deposit-note').value = `${count}× Tassenpfand (${selectedCupRate} €)`;
        }

        function submitDepositReturn(e) {
            e.preventDefault();
            const amount = parseEuroInput(document.getElementById('deposit-amount').value);
            if (isNaN(amount) || amount <= 0) {
                showToast('Bitte gültigen Pfandbetrag eingeben', true);
                return;
            }

            const note = document.getElementById('deposit-note').value.trim() || 'Pfandrückgabe';

            state.history.push({
                id: 'dep_' + Date.now(),
                type: 'deposit_return',
                title: note,
                amount: amount,
                time: getCurrentTime()
            });

            saveState();
            renderAll();
            closeAllModals();
            showToast(`+ ${formatEuro(amount)} Pfand gutgeschrieben`);
        }

        function confirmDeleteHistoryItem(id) {
            const item = state.history.find(h => h.id === id);
            if (!item) return;

            let title = 'Buchung löschen?';
            let text = `Soll „${item.title}“ über ${formatEuro(item.amount)} wirklich gelöscht werden?`;

            if (item.type === 'expense') {
                title = 'Ausgabe löschen?';
                text = `Soll die Ausgabe „${item.title}“ über ${formatEuro(item.amount)} gelöscht und dem Kassenbestand wieder gutgeschrieben werden?`;
            } else if (item.type === 'deposit_return') {
                title = 'Pfandrückgabe löschen?';
                text = `Soll die Pfandrückgabe „${item.title}“ über ${formatEuro(item.amount)} gelöscht und wieder vom Kassenbestand abgezogen werden?`;
            } else if (item.type === 'round_closed') {
                title = 'Einzahlungsrunde löschen?';
                text = `Soll die abgeschlossene Einzahlung „${item.title}“ über ${formatEuro(item.amount)} gelöscht und vom Kassenbestand abgezogen werden?`;
            }

            openConfirmModal(title, text, () => {
                if (item.type === 'round_closed') {
                    state.pastRoundsTotal = Math.max(0, state.pastRoundsTotal - item.amount);
                }
                state.history = state.history.filter(h => h.id !== id);
                saveState();
                renderAll();
                showToast('Buchung gelöscht');
            });
        }

        function openNewRoundModal() {
            document.getElementById('new-round-fee').value = state.currentRoundFee.toFixed(2).replace('.', ',');
            openSheet('modal-new-round');
        }

        function setQuickFee(inputId, val) {
            document.getElementById(inputId).value = val;
        }

        function submitNewRound(e) {
            e.preventDefault();
            const newFee = parseEuroInput(document.getElementById('new-round-fee').value);
            if (isNaN(newFee) || newFee <= 0) {
                showToast('Bitte gültigen Betrag eingeben', true);
                return;
            }

            // Einnahmen der bisherigen Runde sichern (inkl. individueller Sonderbeträge)
            const paidParticipants = state.participants.filter(p => p.paid);
            const paidCount = paidParticipants.length;
            const roundSum = paidParticipants.reduce((sum, p) => sum + getEffectiveFee(p), 0);

            if (roundSum > 0) {
                state.pastRoundsTotal += roundSum;
                state.history.push({
                    id: 'rnd_' + Date.now(),
                    type: 'round_closed',
                    title: `Einzahlung #${state.currentRound} (${paidCount} Pers.)`,
                    amount: roundSum,
                    time: getCurrentTime()
                });
            }

            // Neue Runde starten & Häkchen sowie Sonderbeträge zurücksetzen
            state.currentRound += 1;
            state.currentRoundFee = newFee;
            state.participants.forEach(p => {
                p.paid = false;
                p.customFee = null;
            });

            saveState();
            renderAll();
            closeAllModals();
            showToast(`Einzahlungsrunde #${state.currentRound} gestartet`);
        }

        // INTERAKTIONEN: Abende speichern & laden
        function openSaveEveningModal() {
            const now = new Date();
            const dateStr = now.toLocaleDateString('de-DE', { day: '2-digit', month: '2-digit' });
            document.getElementById('save-evening-name').value = `Weihnachtsmarkt ${dateStr}.`;
            openSheet('modal-save-evening');
            setTimeout(() => document.getElementById('save-evening-name').focus(), 300);
        }

        function submitSaveEvening(e) {
            e.preventDefault();
            const name = document.getElementById('save-evening-name').value.trim();
            if (!name) return;

            const totals = calculateTotals();
            const snapshot = {
                id: 'ev_' + Date.now(),
                name: name,
                savedAt: new Date().toISOString(),
                participantCount: state.participants.length,
                balance: totals.balance,
                data: JSON.parse(JSON.stringify(state))
            };

            savedEvenings.unshift(snapshot);
            saveArchive();
            renderSavedEvenings();
            closeAllModals();
            showToast(`„${name}“ gespeichert`);
        }

        function confirmLoadEvening(id) {
            const ev = savedEvenings.find(item => item.id === id);
            if (!ev) return;

            openConfirmModal(
                `„${ev.name}“ laden?`,
                'Der aktuelle Kassenstand wird durch diesen gespeicherten Abend ersetzt.',
                () => {
                    state = JSON.parse(JSON.stringify(ev.data));
                    saveState();
                    renderAll();
                    switchTab('group');
                    showToast(`„${ev.name}“ geladen`);
                }
            );
        }

        function confirmDeleteEvening(id) {
            const ev = savedEvenings.find(item => item.id === id);
            if (!ev) return;

            openConfirmModal(
                `„${ev.name}“ löschen?`,
                'Dieser gespeicherte Abend wird dauerhaft aus dem Archiv entfernt.',
                () => {
                    savedEvenings = savedEvenings.filter(item => item.id !== id);
                    saveArchive();
                    renderSavedEvenings();
                    showToast('Gespeicherter Abend gelöscht');
                }
            );
        }

        // NAVIGATION & MODALS
        function switchTab(tabName) {
            ['group', 'cash', 'history'].forEach(t => {
                const section = document.getElementById(`tab-${t}`);
                const navBtn = document.getElementById(`nav-${t}`);
                if (t === tabName) {
                    section.classList.remove('hidden');
                    navBtn.classList.remove('text-gray-400');
                    navBtn.classList.add('text-blue-600');
                } else {
                    section.classList.add('hidden');
                    navBtn.classList.add('text-gray-400');
                    navBtn.classList.remove('text-blue-600');
                }
            });
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function openSheet(modalId) {
            const overlay = document.getElementById('modal-overlay');
            const modal = document.getElementById(modalId);

            overlay.classList.remove('hidden');
            modal.classList.remove('hidden');

            requestAnimationFrame(() => {
                overlay.classList.remove('opacity-0');
                modal.classList.remove('translate-y-full');
            });
        }

        function openConfirmModal(title, text, callback) {
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-text').textContent = text;
            pendingConfirmCallback = callback;

            const btn = document.getElementById('confirm-action-btn');
            btn.onclick = () => {
                closeAllModals();
                if (pendingConfirmCallback) pendingConfirmCallback();
            };

            openSheet('modal-confirm');
        }

        function closeAllModals() {
            const overlay = document.getElementById('modal-overlay');
            const modals = document.querySelectorAll('.sheet-content');

            overlay.classList.add('opacity-0');
            modals.forEach(m => m.classList.add('translate-y-full'));

            setTimeout(() => {
                overlay.classList.add('hidden');
                modals.forEach(m => m.classList.add('hidden'));
            }, 250);
        }

        let toastTimeout;
        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            const icon = document.getElementById('toast-icon');
            document.getElementById('toast-msg').textContent = msg;

            icon.className = isError
                ? 'fa-solid fa-circle-exclamation text-rose-400'
                : 'fa-solid fa-check-circle text-emerald-400';

            toast.classList.remove('opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2200);
        }

        // App starten
        window.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
