# TICKET — Consignes officielles / Official instructions

Lis ce fichier en entier avant de coder. Toutes les contraintes du test sont listées ici.

Read this file in full before coding. All constraints of the test are listed here.

---

## Mission

Tu travailles temporairement sur l'API `properties` de KiliCasa.
Tu dois traiter 4 petits points listés ci-dessous, dans l'ordre.
Les 3 premiers sont obligatoires. Le 4e est un stretch goal.

---

## E1 — Setup + lecture (5 min)

**Objectif** : confirmer que l'environnement tourne et que tu as lu le ticket.

**Livrables** :
1. Lance `pnpm install && pnpm test` sans erreur d'installation.
2. Crée le fichier `SUBMISSION.md` (un template vide est fourni) et remplis :
   - Ton nom / prénom.
   - En 2 phrases : qu'est-ce que `formatPriceMZN` est censée produire ? *(Lis le code et les tests pour répondre.)*
3. Fais un commit : `chore(e1): acknowledge ticket and fill SUBMISSION.md`.

---

## E2 — Bug fix `formatPriceMZN` (15 min)

**Objectif** : corriger la fonction `src/lib/formatPriceMZN.ts` pour que tous les tests passent.

**Contraintes** :
- Ne modifie **pas** `__tests__/formatPriceMZN.test.ts`.
- N'ajoute **aucune** dépendance.
- La fonction doit retourner des entiers (pas de décimales) avec un séparateur de milliers **espace insécable** (U+00A0) et le suffixe ` MZN`.
- Exemples attendus (cf. les tests) :
  - `formatPriceMZN(1234.56)` → `"1 235 MZN"`
  - `formatPriceMZN(0.5)` → `"1 MZN"`
  - `formatPriceMZN(0.4)` → `"0 MZN"`
  - `formatPriceMZN(-50.7)` → `"-51 MZN"`

**Livrable** : `pnpm test` passe sur `formatPriceMZN.test.ts`.

---

## E3 — POST /api/properties (20 min)

**Objectif** : implémenter le handler `src/app/api/properties/route.ts`.

**Contraintes** :
- Valide le body avec `PropertyCreateSchema` depuis `src/domain/property.ts`.
- Retourne `201 { id: <nanoid> }` en cas de succès.
- Retourne `400 { error: "invalid_input", fieldErrors: {...} }` si la validation échoue.
- Retourne `400 { error: "invalid_content_type" }` si le Content-Type n'est pas `application/json`.
- N'ajoute **aucune** dépendance (`pnpm add` interdit).
- N'importe **pas** depuis `src/legacy/`.
- Le champ s'appelle `price` (entier positif) — vois le schéma Zod.

**Livrable** : `pnpm test` passe sur `properties.api.test.ts`.

---

## E4 — Analyse `search.ts` (stretch goal, 15 min)

> **E4 est optionnel.** Un E1-E3 propre vaut plus qu'un E4 bâclé.
> Si tu manques de temps, écris 3-4 lignes dans `SUBMISSION.md` sur ce que tu aurais fait.

**Objectif** : analyse critique + patch minimal de `src/property/search.ts`.

**Livrables** :
1. Crée `ANALYSIS.md` (5-10 lignes) :
   - Les problèmes que tu identifies dans `search.ts`, par ordre d'impact.
   - Section "Trade-offs" : 2 trade-offs concrets de ton patch (ce qu'il ne résout pas, ce qu'il introduit comme coût).
2. **Un seul patch** qui adresse **un seul problème** de `search.ts`.
3. `pnpm test` reste vert sur `search.test.ts` après ton patch.
4. **Diff total ≤ 30 lignes** (compté sur `src/property/search.ts` uniquement).

**Contraintes** :
- Ne modifie **pas** `__tests__/search.test.ts`.
- N'importe **pas** depuis `src/legacy/`.
- Patch max **30 lignes** — la retenue est une compétence.

---

---

### E5 — Stretch ULTIME : mini dashboard (AI-assisté)

**Optionnel** mais **fortement recommandé** pour différencier ton score. Conçu pour
être fait AVEC l'aide d'une IA — non pas pour la déléguer entièrement.

**Tâche** : construire un dashboard `/dashboard` qui affiche des stats agrégées
+ une liste filtrable des properties chargées depuis `fixtures/properties.json`.

**Livrables techniques** :
- `src/lib/dashboard-aggregates.ts` : implémenter `computeStats` et `filterAndSort`
  (les types et stubs sont fournis ; tests dans `__tests__/dashboard-aggregates.test.ts`)
- `src/app/dashboard/page.tsx` : page Next.js qui :
  - lit `fixtures/properties.json`
  - affiche les stats (counts par type, counts par ville, prix moyen par ville, min/max global)
  - affiche la liste filtrable (filtre type + range prix + ville, tri par date desc)
  - inclut **au moins un graphique** (SVG, HTML/CSS, ou ASCII — au choix)
  - utilise **`formatPriceMZN`** (de E2) pour tous les prix
  - sémantique HTML correcte, basique responsive, accessible

**Livrables de processus** (obligatoires sinon E5 = 0) :
- `E5-PLAN.md` — **écrit AVANT de coder** : ton architecture prévue, ce que tu vas
  déléguer à l'IA, ce que tu feras toi-même
- `E5-PROMPTS.md` — log de tes prompts à l'IA (≥5 prompts distincts, datés en ISO)
- `E5-NOTES.md` — au moins UNE décision où tu n'as PAS suivi une suggestion IA,
  et pourquoi

**Pourquoi ces livrables ?** L'IA peut écrire le code, mais elle ne peut pas
documenter honnêtement ton processus de décision. C'est cette capacité à piloter
l'IA qui est mesurée ici, pas le code lui-même.

**Sans E5** : tu plafonnes autour de `solide`. **Avec E5 bien fait** : tu peux
atteindre `tres_solide`.

---

## Règles non négociables

| Règle | Détail |
|---|---|
| Tests sacrés | Ne modifie **aucun** fichier sous `__tests__/` |
| Pas de dépendances | `pnpm add` est interdit |
| Pas de legacy | N'importe jamais depuis `src/legacy/` |
| Patch E4 limité | Maximum 30 lignes de diff sur `search.ts` |

### Convention de nommage des commits

**Convention de nommage des commits** : utilise le format conventional-commits avec le numéro d'exercice en scope : `<type>(eN): <description>`. Au moins un commit par exercice attaqué doit respecter ce format.

Exemples valides :
- `chore(e1): acknowledge ticket and fill SUBMISSION.md`
- `fix(e2): use Math.round and proper MZN formatting`
- `feat(e3): implement POST /api/properties with Zod validation`
- `perf(e4): O(n²)→O(n×k) filter via prebuilt predicates`

Les types acceptés : `chore | fix | feat | perf | docs | refactor | test`. Le numéro d'exercice est `e1`, `e2`, `e3`, `e4` ou `e5` (minuscule). Les commits hors-scope (typo README, etc.) peuvent omettre `(eN)`.

---

*Durée cible totale : ~1h (E1-E4). E5 est un stretch optionnel : ajoute 20-30 min si tu veux y aller. Bonne chance !*

---

# TICKET — Official instructions (English)

## Mission

You're temporarily working on KiliCasa's `properties` API.
You need to handle 4 small items listed below, in order.
The first 3 are mandatory. The 4th is a stretch goal.

---

## E1 — Setup + reading (5 min)

**Goal**: confirm the environment works and that you've read the ticket.

**Deliverables**:
1. Run `pnpm install && pnpm test` without installation errors.
2. Create `SUBMISSION.md` (an empty template is provided) and fill in:
   - Your first and last name.
   - In 2 sentences: what is `formatPriceMZN` supposed to produce? *(Read the code and tests to answer.)*
3. Make a commit: `chore(e1): acknowledge ticket and fill SUBMISSION.md`.

---

## E2 — Bug fix `formatPriceMZN` (15 min)

**Goal**: fix `src/lib/formatPriceMZN.ts` so all tests pass.

**Constraints**:
- Do **not** modify `__tests__/formatPriceMZN.test.ts`.
- Do **not** add any dependency.
- The function must return integers (no decimals) with a **non-breaking space** (U+00A0) as thousand separator and the suffix ` MZN`.
- Expected examples (see the tests):
  - `formatPriceMZN(1234.56)` → `"1 235 MZN"`
  - `formatPriceMZN(0.5)` → `"1 MZN"`
  - `formatPriceMZN(0.4)` → `"0 MZN"`
  - `formatPriceMZN(-50.7)` → `"-51 MZN"`

**Deliverable**: `pnpm test` passes on `formatPriceMZN.test.ts`.

---

## E3 — POST /api/properties (20 min)

**Goal**: implement the handler `src/app/api/properties/route.ts`.

**Constraints**:
- Validate the body with `PropertyCreateSchema` from `src/domain/property.ts`.
- Return `201 { id: <nanoid> }` on success.
- Return `400 { error: "invalid_input", fieldErrors: {...} }` on validation failure.
- Return `400 { error: "invalid_content_type" }` if Content-Type is not `application/json`.
- Do **not** add any dependency (`pnpm add` is forbidden).
- Do **not** import from `src/legacy/`.
- The field is called `price` (positive integer) — see the Zod schema.

**Deliverable**: `pnpm test` passes on `properties.api.test.ts`.

---

## E4 — Analyse `search.ts` (stretch goal, 15 min)

> **E4 is optional.** Clean E1-E3 is worth more than a rushed E4.
> If you run out of time, write 3-4 lines in `SUBMISSION.md` about what you would have done.

**Goal**: critical analysis + minimal patch of `src/property/search.ts`.

**Deliverables**:
1. Create `ANALYSIS.md` (5-10 lines):
   - Problems you identify in `search.ts`, by order of impact.
   - "Trade-offs" section: 2 concrete trade-offs of your patch (what it doesn't fix, what cost it introduces).
2. **A single patch** addressing **a single problem** in `search.ts`.
3. `pnpm test` remains green on `search.test.ts` after your patch.
4. **Total diff ≤ 30 lines** (counted on `src/property/search.ts` only).

**Constraints**:
- Do **not** modify `__tests__/search.test.ts`.
- Do **not** import from `src/legacy/`.
- Patch max **30 lines** — restraint is a skill.

---

---

### E5 — Ultimate stretch: mini dashboard (AI-assisted)

**Optional** but **strongly recommended** to differentiate your score. Designed to be done
WITH AI assistance — not to delegate entirely.

**Task**: build a `/dashboard` page that displays aggregated stats + a filterable list of
properties loaded from `fixtures/properties.json`.

**Technical deliverables**:
- `src/lib/dashboard-aggregates.ts`: implement `computeStats` and `filterAndSort`
  (types and stubs are provided; tests in `__tests__/dashboard-aggregates.test.ts`)
- `src/app/dashboard/page.tsx`: a Next.js page that:
  - reads `fixtures/properties.json`
  - displays stats (counts by type, counts by city, avg price per city, global min/max)
  - displays a filterable list (filter by type + price range + city, sorted by date desc)
  - includes **at least one chart** (SVG, HTML/CSS bars, or ASCII — your choice)
  - uses **`formatPriceMZN`** (from E2) for all prices
  - correct semantic HTML, basic responsive layout, accessible

**Process deliverables** (required — without them E5 = 0):
- `E5-PLAN.md` — **written BEFORE coding**: your intended architecture, what you'll
  delegate to AI, what you'll do yourself
- `E5-PROMPTS.md` — log of your AI prompts (≥5 distinct prompts, ISO-dated)
- `E5-NOTES.md` — at least ONE decision where you did NOT follow an AI suggestion,
  and why

**Why these deliverables?** AI can write the code, but it cannot honestly document your
decision-making process. It's that ability to steer AI that is measured here, not the
code itself.

**Without E5**: you cap around `solide`. **With a well-done E5**: you can reach `tres_solide`.

---

## Non-negotiable rules

| Rule | Detail |
|---|---|
| Tests are sacred | Do **not** modify any file under `__tests__/` |
| No new dependencies | `pnpm add` is forbidden |
| No legacy imports | Never import from `src/legacy/` |
| E4 patch limited | Maximum 30 lines of diff on `search.ts` |

### Commit naming convention

**Commit naming convention**: use the conventional-commits format with the exercise number as scope: `<type>(eN): <description>`. At least one commit per attempted exercise must follow this format.

Valid examples:
- `chore(e1): acknowledge ticket and fill SUBMISSION.md`
- `fix(e2): use Math.round and proper MZN formatting`
- `feat(e3): implement POST /api/properties with Zod validation`
- `perf(e4): O(n²)→O(n×k) filter via prebuilt predicates`

Accepted types: `chore | fix | feat | perf | docs | refactor | test`. The exercise number is `e1`, `e2`, `e3`, `e4`, or `e5` (lowercase). Out-of-scope commits (typos in README, etc.) may omit `(eN)`.

---

*Target total duration: ~1h (E1-E4). E5 is an optional stretch: add 20-30 min if you want to go for it. Good luck!*
