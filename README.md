# Task 4 - Mobile-Friendly Responsive Website

## Objective
Convert a desktop-style website into a mobile-friendly layout using CSS media queries.

## Technologies
- HTML5
- CSS3
- VS Code
- Google Chrome DevTools

## Project files
- `index.html` - Website structure and viewport meta tag.
- `style.css` - Website styling, flexible layouts, and responsive media queries.

## How to run
1. Extract the project ZIP.
2. Open the `task4_responsive_website` folder in VS Code.
3. Open `index.html` in a browser. You can also use the VS Code Live Server extension.
4. Resize the browser to check desktop and mobile layouts.

## Responsive features
- Viewport meta tag for mobile browser sizing.
- Flexible container widths.
- CSS Grid for the hero, features, and about sections.
- Flexbox for navigation and footer.
- Media query at `max-width: 768px` for tablet/mobile layout.
- Media query at `max-width: 480px` for small phones.
- Navigation wraps on smaller screens.
- Feature cards stack vertically on small phones.
- Font sizes and spacing adjust for narrow screens.
- No fixed-width page elements that cause horizontal overflow.

## Test with Chrome DevTools
1. Open the page in Google Chrome.
2. Press `F12` or right-click and select Inspect.
3. Click the Toggle Device Toolbar icon.
4. Test common sizes such as 375px, 390px, 768px, and desktop width.
5. Confirm that text, navigation, and cards fit without horizontal scrolling.

## Task outcome
Demonstrates media queries, responsive web design, viewport settings, flexible layouts, and responsive CSS units.
