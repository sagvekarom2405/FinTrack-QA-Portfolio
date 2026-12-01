# FinTrack QA | Software Testing Portfolio
Independent QA companion for the supplied Flask/MySQL Personal Financial Tracker. Original app is not modified or redistributed.

## Evidence status
- 98 designed manual scenarios; all Not run.
- Two isolated source-check test methods executed (see evidence/source_checks.txt); password policy covers nine inputs. These are not Flask integration tests.
- Two source-review findings; runtime impact not verified.
- Browser, API, database, payment and performance execution pending. The build environment lacks Flask. FinBot in this snapshot uses application-side parsing and database queries; no external LLM execution is claimed.

## Windows execution
1. Extract this package separately from the original app. Open PowerShell in this folder.
2. `py -m venv .venv` then `.venv\Scripts\python.exe -m pip install -r requirements.txt`
3. `$env:FINTRACK_APP = 'C:\path\to\finanace_tracker-main'` (replace with actual path).
4. `.venv\Scripts\python.exe -m unittest discover -s automation -p test_source.py -v`
5. In the original app environment install its requirements and `flask-cors`; configure a disposable MySQL database, test-only credentials and migrations according to the original README. Start the app locally. Never use live payment keys or real customer data.
6. `.venv\Scripts\python.exe -m unittest discover -s automation -p test_browser.py -v`
7. Import the Postman collection into a fresh session with no cookies. Run against localhost. Run SQL in MySQL Workbench against the QA database only.
8. Execute manual cases using a verified free account, premium test account and admin test account. Record actual results and evidence. Use a future date for valid goals. For transaction validation start with type expense, category food, amount 100, date 2026-12-01, description QA; vary one field at a time. Reset fixtures between tests.
9. Run original `python -m pytest tests -v` from the application folder after installing requirements-dev.txt and flask-cors.

## Exit criteria
All critical authentication, authorization, financial calculation and sandbox payment cases pass; no unresolved high-severity defects; evidence reviewed. Until then report status as incomplete.

## Sharing
Publish this QA folder only after reviewing evidence for personal data. Never publish finance.env, database dumps, tokens, passwords or original virtual environments. Rotate any exposed credentials.
