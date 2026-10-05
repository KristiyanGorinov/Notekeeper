# 📝 Notekeeper

**A notebook-style note-taking web app built with vanilla JavaScript.** Organize notes into notebooks, switch between light and dark themes, and use it comfortably on desktop or mobile.

![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![No frameworks](https://img.shields.io/badge/Frameworks-none-success?style=flat-square)

<!-- Add a screenshot or GIF to docs/ and uncomment:
<p align="center"><img src="docs/screenshot.png" width="80%" alt="Notekeeper screenshot" /></p>
-->

## Features

- 📓 **Notebooks:** create, rename and delete notebooks to keep notes organized
- ✏️ **Notes:** add a new note from anywhere with the floating "New note" button
- 🌗 **Light and dark themes:** dark by default, with a toggle that remembers your choice and respects your system preference on first load
- 📱 **Responsive layout:** collapsible sidebar menu for small screens
- 👋 **Greeting and date:** a header that shows a time-of-day greeting and today's date
- 💬 **Tooltips and modals:** small UI components for hints and note editing

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 with custom properties for theming |
| Logic | Vanilla JavaScript (ES modules), no frameworks or build step |
| Fonts and icons | Google Fonts (Kumbh Sans), Material Symbols Rounded |

## Getting started

The app uses JavaScript ES modules, so browsers won't load it by opening `index.html` straight from the file system. Serve the folder with any local web server:

```bash
git clone https://github.com/KristiyanGorinov/Notekeeper.git
cd Notekeeper/Notekeeper

# Option 1: Node
npx serve

# Option 2: Python
python -m http.server 8000
```

Then open the address it prints (for example http://localhost:3000 or http://localhost:8000).

With VS Code you can also right-click `index.html` and choose **Open with Live Server**.

## Project structure

```
Notekeeper/
└── Notekeeper/
    ├── index.html
    └── src/
        ├── css/
        │   └── style.css
        └── js/
            ├── app.js       # Main app logic
            └── theme.js     # Light/dark theme handling
```

## Credits

Notekeeper is based on the original **Notekeeper** project by **KrizCodes** (2023), which provided the design and structure. All credit for the original idea goes to the author.

<!-- Add a short "What I changed or added" list here, for example the features you built, the competition you entered it in and the result. Keep it to things you actually did. -->

## Author

**Kristiyan Gorinov** · [Portfolio](https://kgorinov.com) · [GitHub](https://github.com/KristiyanGorinov)
