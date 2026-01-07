# Navbar Toggle App

This is a small vanilla JavaScript project built to practice using `classList` and event listeners to control UI behavior.

The app toggles the visibility of a navigation menu when the user clicks a button (commonly used in mobile or responsive navigation bars).

### live demo 
[Open the navbar mini project](https://mirio1010.github.io/js-dom-navbar/)

---

## What This Project Does
- Toggles a navigation menu open and closed
- Adds and removes a CSS class dynamically
- Uses JavaScript to control UI state instead of inline styles

---

## How It Works

### DOM Selection
- Selects the toggle button (`.nav-toggle`)
- Selects the navigation links container (`.links`)

### Event Handling
- Listens for a click event on the toggle button
- Uses `classList.toggle()` to add or remove the `show-links` class

```js
links.classList.toggle('show-links');
