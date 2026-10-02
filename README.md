# Hello :dizzy:

I am an MSc student in Artificial Intelligence, a BSc Engineer in Applied Computer Science, and a professional D365 F&O Developer.

I'm working with enterprise architecture (X++ extensions and SQL for Dynamics 365), and in my free time, I do practical coding projects and data-driven research 😸.

---

## 👤 Personal Projects

### [✒️ ogonki 🇵🇱](https://github.com/kjanus03/ogonki)
A Python package, published on PyPI, that restores Polish diacritics in text typed without them (`zolw zjadl salate` → `żółw zjadł sałatę`). Built end to end: data, training, evaluation, packaging and CI/CD.
* Character-level CNN trained in PyTorch on Polish web text (FineWeb-2), with labels generated automatically by stripping diacritics.
* 98.46% word accuracy on held-out text vs. 96.80% for a dictionary baseline, i.e. about half the errors.
* Tiny 0.8 MB model that runs offline with NumPy only (~125k characters/s on a laptop CPU). Install with `pip install ogonki`.
* GitHub Actions builds and tests every push, and publishes releases to PyPI via trusted publishing.

### [🕸️ OLX Scraper 📄](https://github.com/kjanus03/olx-scrapper)
A self-initiated Python (PyQt5) desktop app for scraping OLX based on user queries.
* Define and manage custom search queries; async scraping via aiohttp.
* Sortable table view with export to CSV/Excel/JSON/XML and history logs.
* Configurable settings (page limits, GUI size) and Dark Mode toggle.

---

## 👥 Group Projects

### [🌍 PlanetThere 📆](https://github.com/Bouchene-Mehdi/PlanetThere)
A dynamic web platform. Developed for Web Development module at ISEP Paris. Made for event creators and attendees. MVC architecture built with native HTML, CSS, JavaScript, PHP, and MySQL. Features:
* Advanced event search, registration & reviews.
* Creator dashboard for event CRUD & templates for event scheduling.
* Admin tools for user/event moderation & FAQ management.

### [🐵 Concrete Jumple 🎮](https://github.com/kjanus03/concrete-jumple)
A 2D speed-running platformer in Java (JavaFX + FXGL). Developed for Software Engineering module at ISEP Paris. It features procedurally generated levels, chasing enemies, buffs, and a leaderboard.
  * Enemies chase & stun the player; three buffs (speed, jump, invincibility).
  * MongoDB leaderboard for storing the best times.
  * Adjustable volume and resolution.
  * All sprites and music are custom made!

---

## 🛠️ Skills & Technologies

* **Enterprise & Backend:** D365 F&O, X++, Java (Spring Boot), PHP, C++
* **Data Science & ML:** Python, PyTorch, scikit-learn, pandas, NumPy, OpenCV, matplotlib
* **Web & Frontend:** JavaScript, TypeScript, React, Vite, HTML/CSS, Flask
* **Desktop & Game Dev:** PyQt5, JavaFX, FXGL, pygame
* **Databases:** SQL, PostgreSQL, MySQL, MongoDB
* **Tools & Practices:** Git, Docker, Maven, PyTest, JUnit, XAMPP, UML, Figma, DVC, aiohttp
