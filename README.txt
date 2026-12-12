GILATAR GLOBAL 31.0 • BLUE HOLOGRAM

FILES
- app.py
- requirements.txt
- templates/index.html

DATA PRESERVATION
This upgrade retains the exact Local Storage keys from your supplied 30.0
index.html:
gilatar22_memories, gilatar22_library, gilatar22_chat,
gilatar22_display_name, gilatar23_learning_progress, gilatar24_tasks,
gilatar24_goals, gilatar24_habits, gilatar24_vault,
gilatar25_challenges, gilatar25_courses, gilatar25_reflections.

A new key is added only for 31.0 course lesson checkmarks:
gilatar31_lesson_progress.

Before replacing a live site, download a JSON backup from its Backup tab.
Browser Local Storage belongs to that browser/device and website origin; it
does not automatically sync across devices.

LOCAL RUN (Windows)
1. Keep index.html inside the templates folder.
2. Install: py -m pip install -r requirements.txt
3. Set GEMINI_API_KEY and optionally GEMINI_MODEL in your private .env file.
4. Run: py app.py
5. Open: http://127.0.0.1:5000

RENDER
Build command: pip install -r requirements.txt
Start command: gunicorn app:app --workers 1 --threads 2 --timeout 120
Set GEMINI_API_KEY and GEMINI_MODEL in Render Environment Variables.
Never upload .env or share API keys.

This package includes the supplied 31.0 backend. Test the deployment and
/api/health endpoint after publishing. Public deployment still needs monitoring
and security review; basic rate limits are not production-grade protection.
