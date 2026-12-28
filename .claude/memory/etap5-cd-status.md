---
name: etap5-cd-status
description: "Etap 5 (CD): spec, ADR-0012/0013 and plan are on main, no code yet; start with #41, Task 3 (#43) unblocked by #26"
metadata:
  node_type: memory
  type: project
  originSessionId: 8a4d32fc-8df5-4216-a8b6-e66a54af74d2
  modified: 2026-12-28T22:04:29.966Z
---

Etap 5 (CD) ma dokumenty na main (#40 zamknięte), kodu jeszcze nie ma. Decyzja o kluczu cosign zapadła: środowisko `signing` i osobny job `sign`. Kolejność i zależności zadań #41–#48 są w planie `docs/superpowers/plans/2026-06-17-etap5-wdrozenia.md`.

Do pamiętania przy wdrożeniu, bo wynikło po napisaniu planu:
- Od 2026-12-28 Actions przepuszczają tylko akcje GitHuba i trzy akcje docker/*, po pełnym SHA. `sigstore/cosign-installer` i `imjasonh/setup-crane` trzeba przed użyciem dopisać w Settings → Actions, inaczej workflow kończy się `startup_failure`.
- Ruleset na main (#26) jest, więc Task 3 (#43) nie jest już przez niego zablokowany. Ochrony tagów `v*`, której Task 3 też wymaga, jeszcze nie ma.
- Jeśli wcześniej wejdzie #81, wyzwalacz `push` musi zachować `tags: ['v*']`, bo od niego startują joby wydania.

Nierozstrzygnięte: sposób wykonania planu, natywnie (rekomendacja) czy subagenci.

**Why:** użytkownik chce wrócić do Etapu 5 bez ponownego ustalania stanu.
**How to apply:** zacznij od #41 na gałęzi `feat/etap5-seed-on-start`. Task 3 (ustawienia, sekrety) oraz merge i tagi wymagają zgody użytkownika. Zwykłe gałęzie ([[no-auto-worktrees]]). Bieżący stan: [[next-task-status]].
