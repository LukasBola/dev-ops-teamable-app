---
name: next-task-status
description: "teamable — status at end of 2026-12-28 session: #26 and #32 closed, 0 open Dependabot alerts; next = #85, then #41 (Etap 5 Task 1)"
metadata:
  node_type: memory
  type: project
  modified: 2026-12-28T22:07:57.885Z
  originSessionId: 8d4fd0ea-e9c8-4b9e-a105-f8d42a5d1f5a
---

Stan na 2026-12-28 (koniec sesji): #26 (ruleset, Actions tylko z listy i po SHA) oraz #32 (alerty Dependabota) zamknięte. PR-y #80, #82, #83, #84 zmergowane, CI na main zielone (ed1cbb0), 0 otwartych alertów.

Kolejność, którą poleciłem (użytkownik jeszcze nie wybrał):
1. **#85**: vitest w produkcyjnym obrazie backendu. Próba: `--omit=dev --omit=optional` → 120 zamiast 190 paczek, 38 zamiast 97 MB. Niesprawdzone, czy aplikacja, migracje i CLI działają bez paczek opcjonalnych.
2. **#41**: Etap 5 Task 1, SEED_ON_START ([[etap5-cd-status]]).

Odłożone:
- **#81** (jeden przebieg CI na PR): użytkownik świadomie odłożył 2026-12-28.
- **vitest 5**: PR-y #68, #69, #72 osobno są czerwone, bo vitest i coverage-v8 muszą mieć tę samą wersję; zrobić jednym PR-em. #78 (minor-patch) też czerwony, przyczyny po 2026-12-28 nie sprawdzano.
- **#31** (sprzątanie gałęzi): lokalnie i na GitHubie zostały zmergowane gałęzie, w tym ci/repo-protection, chore/dependabot-alerts, fix/mongodb-alert, fix/vitest-minimatch-alerts.

Decyzje użytkownika z 2026-12-28: przegląd alertów we wtorki; security updates włączone, ale PR-y czytane przed merge'em, bo omijają 7 dni karencji. Alerty 45, 51, 53 odrzucone (tolerable risk) do czasu, aż @vue/test-utils lub js-beautify podbije zależności.

Notatki z .claude/memory wypchnięte na gałęzi chore/memory-2026-12-28 (PR do main). Repo jest publiczne, więc bez prywatnych danych w notatkach.

**Why:** użytkownik zakończył sesję i chce wrócić dokładnie tutaj.
**How to apply:** na starcie zaktualizuj main, sprawdź otwarte alerty i PR-y Dependabota, potem zapytaj: #85 czy #41. Sposób pracy: [[explain-simply-bluf]].
