# Q-Bridge public project website

Static public-facing website and interactive illustrative energy scheduling demo based on frozen baseline QB-PROT-001 v1.0.

## Files
- `index.html` — responsive website and embedded browser-based calculator.
- `docs/Q-Bridge_Frozen_Prototype_Document_v1.0.docx` — original frozen Word document.

## Run locally
Open `index.html` in a modern browser. No build step or external JavaScript dependency is required.

## Publish with GitHub Pages
1. Create a public GitHub repository (for example, `q-bridge`).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. After deployment, GitHub displays the public Pages URL in Settings → Pages.

## Important demo disclosure
The embedded calculator uses synthetic values and a simplified heuristic. It does not run OR-Tools, Pyomo, Qiskit, QAOA or quantum hardware jobs. The quantum path is labelled as planned/not connected. No measured savings, completed benchmark validation or quantum advantage is claimed.

This public website presents the frozen baseline; it does not amend it.
