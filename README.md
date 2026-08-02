# T20LEAUGE
# 🏏 Real-Time T20 Cricket Scoring System & Web Portal

A lightweight, responsive web platform designed for managing and displaying real-time T20 cricket league matches, teams, and live score updates.

Built using native Web Technologies (HTML5, CSS3, JavaScript), the application features a two-way sync mechanism leveraging `localStorage`—allowing scores entered in an admin control panel to update live on the viewer dashboard without requiring page reloads or backend server setups.

---

## ✨ Features

* **🔴 Dynamic Live Scoreboard:** Auto-refreshes every second using client-side storage (`localStorage`) to display active runs, wickets, and legal over tracking.
* **⚡ Admin Scoring Panel:** An intuitive interface for match scorers to log runs, extras (wides/no-balls), and wickets per ball.
* **📱 Responsive Dashboard:** Modern dark-themed viewer panel listing participating teams, upcoming fixtures, and current points table standings.
* **📦 Zero Dependencies:** Operates completely on vanilla CSS and JS—no build tools, NPM packages, or external frameworks required.

---

## 🛠️ Tech Stack

* **HTML5:** Semantic markup structure for accessibility and clarity.
* **CSS3:** Custom styles utilizing CSS Grid, Flexbox, CSS Variables, and responsive UI layouts (Dark Theme Dashboard & Light Theme Admin Panel).
* **JavaScript (ES6):** State tracking, custom math for over calculations (converting legal balls to `Overs.Balls`), DOM manipulation, and `localStorage` API events.

---

## 📂 Project Architecture
## 🚀 Getting Started

1. **Clone or Download** the repository to your local computer.
2. Open **`scoring.html`** in a Web Browser (e.g., Chrome, Edge, Firefox).
3. Open **`index.html`** in a separate browser window or tab.
4. Position both windows side-by-side:
   * Enter ball details (Runs, Extras, Wickets) in **`scoring.html`** and click **Add Ball**.
   * Watch the score automatically update in real-time inside **`index.html`**!

---

## ⚙️ Logic Breakdown

### Legal Overs Calculation
The application counts valid deliveries and computes cricket overs using integer division and modulo math:
$$\text{Overs} = \lfloor \text{Balls} / 6 \rfloor + (\text{Balls} \bmod 6)$$

### Cross-Tab Synchronization
* `scoring.html` computes current match stats and updates local browser storage:
  * `score` (total runs + extras)
  * `wickets`
  * `balls`
* `index.html` runs a 1-second interval loop (`setInterval`) querying `localStorage` keys to render real-time UI changes asynchronously.
