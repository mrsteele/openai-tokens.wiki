In an effort to leave room for improvements for additional services in this library, I have moved the location of where limits take place.

⛔️ DEPRECATED APPROACH:
```js
// limit to 1000 tokens
truncateWrapper({
  model: 'gpt-4',
  messages: [...],
}, 1000)
```

✅ GOING FORWARD:
```js
// limit to 1000 tokens
truncateWrapper({
  model: 'gpt-4',
  opts: {
    limit: 1000
  }
  messages: [...],
})
```