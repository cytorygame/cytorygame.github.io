# Cytory (Android Play Store App)

An AI-powered Cyberpunk campaign manager for Android/iOS/Web. Uses a FastAPI backend + React Native frontend + OpenAI/Anthropic LLMs to run fully adaptive, narrative-driven adventures.

**Status**: ✅ Version 1.26 (Code 26) Full Production Release | Android 15 (16 KB Page Size) Compliant ✅ | Google Play Games on PC Compatible ✅ | Validated Backend ✅ | Full Frontend ✅ | RAG Active ✅

---

## 🏗 Architecture: Local-First & Stateless Compute

This project follows a **Local-First** philosophy to ensure data ownership, offline capability, and low latency.

### 1. Data Ownership (Memory)
- **Source of Truth**: All character templates and campaign sessions are stored locally on the device (`expo-file-system`).
- **Cloud Sync**: Cross-device synchronization is handled via the user's personal **Google Drive** (App Data Folder, 5 slots).
- **Railway Role**: The Railway backend acts as a stateless "Neural Engine." It does not persist player characters permanently.

### 2. Neural Engine (Compute)
- **FastAPI Backend**: Acts as the "Brain." It receives the current game state, processes AI response/mechanics, and returns the updated state.
- **Statelessness**: Every API call (except Auth/Pulses) includes the full `state` object. If the backend restarts, no data is lost because the phone holds the master copy.

### 3. Neural Pulses & Local Rewards (The Bank)
- **Stateful Source**: The Railway database is the **Source of Truth** for **Neural Pulses** (currency) and **Authentication**.
- **Daily / Weekly Free Charges**: Free daily rerolls and free weekly revives are stored locally in `AsyncStorage` (`rewards.ts`), prioritized automatically before pulse deductions, and firewalled from the AI LLM stream.

---

## 🚀 Quick Start

### 1. Backend (FastAPI)
For environment variables and detailed setup, see [backend/README.md](./backend/README.md).
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 2. Frontend (React Native)
For build instructions and emulator setup, see [frontend/README.md](./frontend/README.md).
```bash
cd frontend
npm install
npx expo run:android
```

### 3. Contributor & AI Development Guidelines
Before making changes, see [AGENTS.md](./AGENTS.md) for architecture invariants, commenting standards, testing commands, and the website/README sync checklist.

---

## 🎮 Core Features

### 🛡️ Safety & Moderation
- **Content Warning**: Mature content advisory and AI unpredictability warning upon entry.
- **Language Filter**: Vulgar language filter for monitoring and blocking (Backend-enforced).
- **Copyright Guard**: System-level protocols to prevent the use of proprietary names (e.g., Arasaka), replaced with imaginary equivalents (SENTIN-EX).

### 📈 Gameplay & Engagement
- **5-Tier Item Rarity System**: Visual gear classification across 5 distinct tiers (⚪ Basic, 🔵 Rare, 🟣 Exceptional, 🟡 Legendary, 🔴 Mythic) with custom badge styling in Fleshsmith Store & Inventory.
- **Quick Sell / Gear Recycling**: 1-tap item recycling in Neural Inventory recovering 10% credit value (5 CR minimum) to monetize scavenged loot.
- **Real 3D Unit Quaternion D20 Die**: Pure React Native 3D Icosahedron D20 renderer (`D20Die.tsx`) with 60 FPS Quaternion Slerp rotation engine, 3D directional face lighting/shading, exact target face landing, and clean multi-face perspective font rendering.
- **Contact & Feedback Uplink**: In-app `CONTACT_US` popup allowing runners to transmit Suggestions, Feedback, Bug Reports, and Inquiries directly to command database logs.
- **Daily / Weekly / Monthly Rewards**: Daily free tactical rerolls, weekly free nano-revives, and 20 monthly free pulses.
- **Automated Tactical Combat**: D20 dice checks, initiative tracking, damage resolution, and tactical HUD.
- **Google Docs Story Archive**: Export full campaign narration, choices, and combat logs directly into an editable Google Doc on Google Drive.

### 🎨 Website & Marketing Engine
- **Unified Cyberpunk Aesthetic**: Consistent dark-mode neon styling across Home, Player Handbook, and Privacy Policy.
- **Direct Play Store Integration**: High-converting "Get It On Google Play" buttons linked directly to Play Store listing.
- **SEO & Social Previews**: Open Graph, Twitter Cards, and Google Search Schema.org JSON-LD structured data for rich search engine snippets.
- **Quick Jump TOC**: Interactive Table of Contents in Player Handbook for instant section navigation.

---

## 🐞 Recent Fixes & Updates (Version 1.26)

- [x] **Version Code 26 Release**: Consolidated all post-v1.25 features and fixes into `v1.26` (Code `26`) across `build.gradle`, `app.json`, `package.json`, and `baseClient.ts`, with AGP 16 KB page-size alignment and D20 face alignment.
- [x] **Flexible Hybrid 75-Pulse Narrative Arc (`phase_manager.py`)**:
  * Soft turn windows (`3–5 / 8–15 / 15–35 / ~15 / 3–5`) with event-driven early phase acceleration (`advance_phase`), combat boundary protection (active battles never cut off mid-fight), guaranteed Phase 4 Boss retries, and a full 5-turn Phase 5 Conclusion & Exfiltration wrap-up on Boss resolution.
  * Server-side combat firewall hard-blocks combat initialization during pure story phases (Phases 1, 2, and 5).
  * Single-source-of-truth `phase_info` payload powers the frontend phase/turn header with automatic legacy save migration.
- [x] **Player-Facing Combat & Authoritative Dead-Enemy Lock**:
  * Mechanics-first combat resolution executes before GM narration, injecting authoritative combat telemetry (`COMBAT_STATUS`, `ENEMIES_KILLED_THIS_TURN`, `LIVING_ENEMIES`) and locking `world_changes` against LLM HP/spawn overrides on combat turns.
  * Single player-facing D20 roll per pulse: `10–20` = player strikes (`max(2, round(2 × SquadHP / 15))`, `1.5×` on Nat 20) with `0` enemy retaliation; `1–9` = living enemy counterattacks (`0` player damage dealt). Eliminated enemies (`0 HP`, `☠️DEAD`) stay permanently dead and can never counterattack or resurrect.
  * Boss HP scales as `max(18, round(1.2 × SquadSize × AvgHP))` to pace Climax Boss fights to ~15 pulses across any squad size/HP.
- [x] **Neural Reroll Cost Optimization (5 Pulses)**: Reduced paid neural reroll cost from 10 Pulses down to 5 Pulses, aligning 1-to-1 with revive and stabilization economy.
- [x] **0ms Instant Healing & Immediate Terminal Chat Logging**: Tapping **`HEAL [5HP]`** updates HP, pulse balance, and terminal history log instantly in 0ms without modal popup interruptions.
- [x] **Per-Phase Relative Turn Telemetry Header**: Replaced rigid global numbers with clean per-phase relative turn counters (`PHASE X: NAME // TURN Y`).
- [x] **Side-by-Side Roll & Abort Dice Modal**: Clean horizontal layout for pre-roll state: `[ ABORT ]` (left) | `[ ROLL ]` (right).
- [x] **Tactical Escape & Disengagement Branching**:
  * Escaping Phase 3 Minions/Ambushes (Roll >= 10): Disengages mini-combat without rewards, continuing story forward in Phase 3 scouting (`🏃 TACTICAL_EVASION`).
  * Escaping Phase 4 Climax Boss (Roll >= 10): Aborts contract without payouts under fire, transitioning directly to Phase 5 Conclusion & Exfiltration (`🏃 CLIMAX_ABORTED`).
- [x] **Incapacitated Operative Input Lock**:
  * Action input bar and quick actions lock (`OPERATIVE_OFFLINE [REVIVE REQUIRED]`) when viewing a downed character (`0 HP`), preventing accidental actions while unconscious.
- [x] **3D D20 Die Size Expansion**: Expanded 3D obsidian D20 die size ($160\text{px}$) with fixed sharp face numbers in `DiceRollModal`.
- [x] **1 Pulse = 1 Round Combat Counter**: Round number increments on every pulse in combat (`R1`, `R2`, ..., `R15`).
- [x] **Shared 50-Slot Squad Cargo & 11 Equipped Slots per Operative**:
  * All acquired loot goes into `session.inventory` (shared 50-slot cargo pool).
  * Each operative maintains 11 individual loadout slots (1 Weapon, 1 Armor, 1 Vehicle, 4 Cyberware, 4 Belt Items).
- [x] **Dynamic 1-Step Revive & Heal Experience**:
  * Downed units (`0 HP`) remain visible with red `⚠️DOWN` card and `0/35 HP`.
  * Header button dynamically displays **`REVIVE [50%] [10P]`** (or `REVIVE [50%] [FREE]`) when viewing a downed unit, and **`HEAL [5HP] [1P]`** when viewing a damaged unit.
  * Single clean confirmation popup (`NEURAL_RECONSTRUCTION` / `NEURAL_STABILIZATION`) without duplicate alerts.
- [x] **Downed-State Health Lock**:
  * Stripped legacy migration code that was fake-repairing `0 HP` characters to `max_hp`.
  * Downed units permanently remain at `0 HP` across app reopens, menu toggles, and tab switches until explicitly revived.
- [x] **Predictable Tactical Card Layout**:
  * Enemies/Bosses listed first at the beginning (far left), followed by Player Operatives in their original squad creation order.
- [x] **Theme-Adaptive Terminal Log Styling**:
  * GM Narration: Pink (`t.secondary`).
  * Enemy Roll Checks: Amber/Gold (`[ENEMY_ROLL]`).
  * Revival/Stabilization: Emerald Green (`FIELD_STABILIZATION:`).
  * Combat Victory: Gold Victory Banner (`🏆 COMBAT_VICTORY:`).
- [x] **Auto-Detect Local Dev Server**:
  * Pings `/api/v1/system/health` on startup in `__DEV__` mode, seamlessly switching between local dev server (`http://localhost:8000`) and Railway production (`https://cytory-game-production.up.railway.app`).

---

## 🔮 Future Roadmap

- [ ] **Daily Operations [OPS]**: Faction standing contracts, daily login streaks, and high-value bounty targets in the Sprawl.
- [ ] **Custom Dice Skins Shop**: Unlockable/buyable D20 cosmetics (`cyber`, `gold`, `obsidian`) in the Fleshsmith Marketplace.
- [ ] **Expanded Squad Tactics**: Multi-unit combat encounters, squad combo attacks, and vehicle-based road warfare.
