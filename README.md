# Chinatown Lunar New Year 2027 landing page

Public page for the DC Chinatown Lunar New Year Coalition's 2027 events, served at https://lionspathdc.org/lny

- `lny/index.html` is the whole page; images are in `lny/assets/`.
- Image paths are absolute (`/lny/assets/...`), so the page must be served under `/lny/`.
- `_redirects` sends this site's root to `/lny/` (Netlify).

## Hosting
This repository is deployed as its own Netlify site. The main lionspathdc.org site shows it at `/lny` with a Netlify rewrite (status 200), so visitors stay on lionspathdc.org:

```
/lny    https://<this-site>.netlify.app/lny/          200!
/lny/*  https://<this-site>.netlify.app/lny/:splat    200!
```

Updates pushed to `main` publish automatically.
