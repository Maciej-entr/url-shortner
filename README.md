# URL shortener

A web app that turns long links into short ones and counts how often each is opened.

- Paste a link on the home page and get a short one
- Opening the short link redirects to the original
- The home page lists all links with their click counts

## Run it

Needs Node.js, and MongoDB running on the same computer.

```
npm install
npm run devStart
```

Then open http://localhost:5000.

| File | Job |
| --- | --- |
| `server.js` | Pages, redirects and the click count |
| `models/shortUrl.js` | How a link is stored |
| `views/index.ejs` | The home page |

`node_modules/` is also stored in this repository.

**Built with:** Node.js, Express, MongoDB (Mongoose), EJS
