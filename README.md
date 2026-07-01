# Neo-Todo

A **Neo-Brutalist** todo application built with vanilla JavaScript, zero dependencies, and a single HTML file. Designed for maximum simplicity and raw aesthetic impact.

## Features

- ✅ **Add todos** - Type and press Enter or click ADD
- ✅ **Toggle completion** - Click the checkbox to mark as done/undone
- ✅ **Delete todos** - Click the × button to remove
- ✅ **Inline editing** - Double-click text to edit, press Enter to save, Escape to cancel
- ✅ **Filter todos** - View ALL, ACTIVE, or COMPLETED items
- ✅ **Clear completed** - Remove all completed todos at once
- ✅ **Persistent storage** - Todos saved to localStorage, survive page reloads
- ✅ **Live counter** - Shows remaining active todo count
- ✅ **Empty state** - Displays "NOTHING TO DO." when list is empty

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Vanilla JavaScript (ES6+) |
| Rendering | Single HTML file with embedded CSS/JS |
| Storage | localStorage |
| Framework | None |

## Design Philosophy

**Neo-Brutalism** - Raw, unapologetic, intentionally rough:

- **Thick black borders** (3-4px) on all elements
- **Hard drop shadows** (no blur, offset 4-6px)
- **Monospace typography** throughout
- **High-contrast color palette** with warm off-white background
- **Chunky rectangular buttons** with press-down micro-interactions
- **No animations** - instant actions, brutalist doesn't coddle

### Color Palette

| Element | Color | Hex |
|---------|-------|-----|
| Background | Warm off-white | `#FFFBEB` |
| Primary (Add button) | Burnt orange | `#FF5722` |
| Accent (Completed) | Bright yellow | `#FFEB3B` |
| Text/Input | Near-black | `#1A1A1A` |
| Borders/Shadows | Pure black | `#000000` |
| Delete | Red | `#D32F2F` |

## Usage

### Quick Start

1. **Download** the `index.html` file
2. **Open** it in any modern browser (Chrome, Firefox, Safari, Edge)
3. **Start adding todos** - that's it!

### Or serve locally

```bash
# Clone or download the repository
cd neo-todo

# Open index.html in your browser
open index.html
# or
xdg-open index.html  # Linux
start index.html     # Windows
```

### Or use a local server

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve

# Then open http://localhost:8000
```

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Add new todo (when input has text) |
| `Enter` | Save edit (when editing) |
| `Escape` | Cancel edit |

## Constraints

- **Single file** - Everything in one HTML file (HTML + CSS + JS)
- **Zero dependencies** - No libraries, frameworks, or build tools
- **Offline-first** - Works without internet connection
- **Modern browsers only** - Requires ES6+ support and localStorage
- **Max 200 characters** per todo item
- **No empty todos** - Whitespace-only text is rejected
- **Single-line text** - Newlines are removed from todo text

## Data Storage

Todos are stored in `localStorage` under the key `neo-todos` as a JSON array:

```json
[
  {
    "id": "uuid-string",
    "text": "Buy milk",
    "completed": false,
    "created_at": 1700000000000
  }
]
```

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Any browser supporting:
  - ES6+ JavaScript
  - localStorage
  - `crypto.randomUUID()` (or polyfill for older browsers)

## Project Structure

```
Neo-Todo/
├── index.html        # Single file: HTML + CSS + JS
└── README.md         # This file
```

## API (Internal Functions)

All operations are local JavaScript functions with no network requests:

| Action | Function | Input | Output |
|--------|----------|-------|--------|
| Load todos | `loadTodos()` | - | `Todo[]` |
| Save todos | `saveTodos(todos)` | `Todo[]` | `void` |
| Add todo | `addTodo(text)` | `string` | `Todo \| null` |
| Toggle todo | `toggleTodo(id)` | `string` | `Todo \| null` |
| Delete todo | `deleteTodo(id)` | `string` | `void` |
| Edit todo | `editTodo(id, text)` | `string, string` | `Todo \| null` |
| Clear completed | `clearCompleted()` | - | `void` |
| Filter todos | `filterTodos(filter)` | `'all' \| 'active' \| 'completed'` | `Todo[]` |

## Development

To modify the app:

1. Open `index.html` in a text editor
2. Make changes to the embedded CSS or JavaScript
3. Save and refresh your browser

The app uses:
- Semantic HTML5 structure
- CSS custom properties (variables) for colors
- Event delegation pattern
- Pure DOM manipulation (no virtual DOM)

## Security

- **XSS prevention**: Uses `textContent` for rendering (never `innerHTML`)
- **Input sanitization**: Trims whitespace, removes newlines, escapes HTML
- **No external requests**: Fully client-side, no network calls

## License

MIT License - Feel free to use, modify, and distribute.

## Credits

Inspired by:
- Brutalist web design movement
- TodoMVC architecture patterns
- Minimalist productivity tools

---

**NEO-TODO** - Because sometimes you just need to get things done, brutally.
