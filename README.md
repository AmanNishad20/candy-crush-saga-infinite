# Candy Crush Saga — Web Edition

A lightweight, single-file **Candy Crush Saga**–inspired match-3 puzzle game built with pure **HTML5**, **CSS3**, and **Vanilla JavaScript** (`index.html`). No build tools, external dependencies, or backend required—just open and play.

---

## Features

- **Classic Match-3 Gameplay**: Swap adjacent candies to form horizontal or vertical matches of three or more.
- **Cascading Combos**: Matched candies clear automatically, allowing new candies to fall into place and trigger chain reactions.
- **Score & Move Tracking**: Real-time score counter and move/level progression.
- **Responsive Design**: Clean, colorful interface that adapts smoothly to desktop and mobile viewports.
- **Zero Dependencies**: Self-contained in a single `index.html` file for instant deployment or offline play.

---

## Getting Started

### Prerequisites

Any modern web browser (Chrome, Edge, Firefox, Safari).

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Open `index.html`:**
   - Double-click `index.html` in your file explorer, **or**
   - Serve it locally with a quick HTTP server:
     ```bash
     # Python 3
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000` in your browser.

---

## How to Play

1. Click or tap a candy to select it.
2. Click or tap an adjacent candy (up, down, left, or right) to swap positions.
3. Match **3 or more** identical candies in a row or column to clear them and earn points.
4. Chain multiple matches together for bonus combo points!

---

## Project Structure

```text
.
├── index.html   # Complete game markup, styles, and logic
└── README.md    # Project documentation
```

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m "Add amazing feature"`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

---

## License

This project is open source and available under the [MIT License](LICENSE).
