# Deep Link Redirect

Any URL on the site immediately attempts to open Mind via a custom URI scheme, preserving path and query string.

## How it works

An IIFE at the top of `<script>` in `index.html` fires before any other code:

```js
(function () {
  const scheme = location.hostname.startsWith('dev.') ? 'mind-dev' : 'mind';
  const target = scheme + ':/' + location.pathname + location.search;
  window.location.href = target;
})();
```

If OS handles the scheme (app installed) — app opens. If not — execution continues and landing page loads normally.

## URL scheme mapping

| Hostname pattern | URI scheme | Example |
|------------------|------------|---------|
| `dev.*` | `mind-dev://` | `dev.mind-awake.life/reset?token=abc` → `mind-dev://reset?token=abc` |
| anything else | `mind://` | `mind-awake.life/reset?token=abc` → `mind://reset?token=abc` |

## Fallback

No fallback UI, no `setTimeout` — landing page is fallback when app is not installed.

## Server requirement

Nginx must serve `index.html` for every path so deep links like `/reset?token=abc` reach redirect logic rather than returning 404.

