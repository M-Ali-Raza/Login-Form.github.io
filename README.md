# Sign-in and Sign-up Form

One centered card that switches between **Sign in** and **Create account**, with inline validation and a loading state. A rebuild of an early practice project that used a checkbox hack and five separate forms.

**Live demo:** https://m-ali-raza.github.io/Login-Form.github.io/

<!-- TODO: add a screenshot, e.g. docs/screenshot.png -->

## Features

- One real `<form>` with a real submit button
- Accessible tabs (`role="tablist"`) with arrow-key support
- Sign-up mode adds first and last name; those fields are disabled, and therefore not validated, in sign-in mode
- Inline error messages with `aria-invalid` and `aria-describedby`; focus moves to the first invalid field and errors clear as you type
- Password rules: minimum 8 characters, with a show/hide toggle
- Correct `autocomplete` values (`current-password`, `new-password`, `given-name`, ...) so password managers work
- Frosted card with `backdrop-filter`, visible focus styles and `prefers-reduced-motion` support
- Responsive: stacks into one column on phones

## Tech

HTML5, CSS3, vanilla JavaScript. No dependencies.

## Run it

```bash
git clone https://github.com/M-Ali-Raza/Login-Form.github.io
cd sign-in-form
npx serve .     # or just open index.html
```

## Connecting a backend

The submit currently simulates a request with a short delay. Replace the `setTimeout` block in `index.html` with a call to your API:

```js
const res = await fetch('/api/auth/' + mode, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(Object.fromEntries(new FormData(form)))
});
```

Never trust browser validation alone: validate again on the server.

## Project structure

```
index.html     markup and form logic (tabs, validation, password toggle)
css/style.css  styles and animation
```

## What I learned

- Why a checkbox "button" is the wrong tool: it cannot submit, has no label and breaks in some browsers
- Using native validation state plus ARIA to build forms that work for keyboard and screen reader users
- Disabling inputs that are not visible so they do not block submission

## License

MIT (see `LICENSE`).
