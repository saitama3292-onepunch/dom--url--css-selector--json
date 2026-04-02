# DOM 註解器 (DOM Annotator)

A tool that takes a webpage URL + JSON annotations (CSS selector → note mappings), and generates a standalone JavaScript snippet that can be pasted into the browser console to display annotations next to the corresponding DOM elements.

## Features

- 🎯 **Visual Web UI** - Clean interface to input URL and annotation pairs
- 📝 **JSON Import/Export** - Import/export annotations as JSON
- 🔧 **JS Code Generator** - Generates a self-contained JS snippet ready to paste into browser console
- 👁️ **Live Preview** - Preview the annotated page in an iframe
- 🎨 **Customizable Styles** - Annotation badges with customizable colors
- 📋 **One-Click Copy** - Copy generated JS to clipboard instantly
- 🔄 **Multiple Selectors** - Support for multiple CSS selectors matching multiple elements
- 🛡️ **Production Ready** - Error handling, input validation, XSS prevention

## Quick Start

### Option 1: Open directly in browser

```bash
# Just open index.html in your browser
open index.html
```

### Option 2: Use a local server (recommended for iframe preview)

```bash
# Using Python
python3 -m http.server 8080

# Using Node.js
npx serve .

# Then open http://localhost:8080
```

## Usage

### Step 1: Define Annotations

Enter your annotations as JSON in the input area. The format is an array of objects with `selector` and `note` fields:

```json
[
  {
    "selector": "h1",
    "note": "This is the main heading"
  },
  {
    "selector": ".nav-item:first-child",
    "note": "First navigation item"
  },
  {
    "selector": "#submit-btn",
    "note": "⚠️ This button triggers form submission"
  },
  {
    "selector": "table > thead",
    "note": "Column headers - sortable"
  }
]
```

### Step 2: Generate JavaScript

Click **"Generate JS Snippet"** to produce the injectable JavaScript code.

### Step 3: Inject into Target Page

1. Open the target webpage in your browser
2. Open Developer Tools (F12)
3. Go to the Console tab
4. Paste the generated JavaScript code
5. Press Enter

The annotations will appear as colored badges next to each matched element.

### Step 4 (Optional): Preview

Enter a URL and click **"Preview in iframe"** to see annotations applied in a live preview (subject to CORS/X-Frame-Options restrictions).

## JSON Schema

```typescript
interface Annotation {
  selector: string;   // CSS selector to match elements
  note: string;       // Annotation text to display
  color?: string;     // Optional: badge background color (default: #ff6b6b)
  position?: string;  // Optional: 'top-right' | 'top-left' | 'bottom-right' | 'bottom-left' (default: 'top-right')
}
```

## Example Annotations

### For GitHub.com
```json
[
  { "selector": ".Header-link--logo", "note": "GitHub Logo" },
  { "selector": "input.header-search-input", "note": "Search bar" },
  { "selector": ".SignUpForm button[type=submit]", "note": "Sign up CTA" }
]
```

### For any documentation site
```json
[
  { "selector": "nav", "note": "Navigation sidebar" },
  { "selector": "main h1", "note": "Page title" },
  { "selector": "pre code", "note": "Code example blocks" },
  { "selector": "footer", "note": "Footer area" }
]
```

## Generated JS Features

The generated JavaScript snippet includes:

- **Self-contained** - No external dependencies
- **Unique IDs** - Won't conflict with existing page elements
- **Cleanup function** - Call `window.__removeAnnotations()` to remove all annotations
- **Scroll-safe** - Annotations stay positioned correctly during scroll
- **Responsive** - Works with responsive layouts
- **Non-intrusive** - Uses `pointer-events: none` to avoid blocking clicks
- **Z-index management** - Annotations appear above other content
- **Error reporting** - Console warnings for selectors that don't match any elements

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Project Structure

```
dom-annotator/
├── index.html          # Main application page
├── css/
│   └── style.css       # Application styles
├── js/
│   ├── app.js          # Main application logic
│   ├── generator.js    # JS snippet generator
│   └── preview.js      # Iframe preview handler
├── examples/
│   └── samples.json    # Example annotation sets
└── README.md           # This file
```

## License

MIT