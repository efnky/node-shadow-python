# node-shadow-python 🔴

A **Python/Flask** project with a **frontend `package.json` shadowing it at the
repo root**.

- Real runtime: `app.py` (Flask), deps in `requirements.txt`.
- Shadow: a root `package.json` (`name: frontend`) plus `index.html` for a tiny
  static frontend build.

## Expected on deploy
**Detection order sees `package.json` first → the repo is misdetected as a Node
app, even though the real project is Python. Verify the GAP.**

- A language/framework detector that checks for `package.json` before
  `requirements.txt` will short-circuit on the first match (`package.json`) and
  classify this as Node.
- The Python entry point (`app.py` / Flask) is never considered.
- Expected outcome of this fixture is a **misdetection** (Node instead of
  Python). This is the bug under test — do not "fix" it.

## Run (real runtime)
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python app.py
```
