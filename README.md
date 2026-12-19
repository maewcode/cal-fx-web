# cal-fx.com

Static GitHub Pages website for **cal-fx** — scientific & natural-display calculator for secondary school classrooms.

## Pages
- `/` — Landing page & classroom model overview (`index.html`)
- `/classroom/` — Live WebRTC classroom teacher dashboard (`classroom/index.html`, append `?demo=1` for demo data)
- `/join/?room=4B-928` — QR code & web-to-app deep-link redirect (`calfx://join?room=...`)
- `/support/` — Classroom support & privacy policy (`support/index.html`)
- `/classroom.html` — Legacy redirect to `/classroom/` (preserves query strings)

## 1. Push to a Public GitHub Repository

Create a new **public** GitHub repository (for example, `cal-fx-web`), then run from inside this `Web/` folder:

```bash
cd "Web"
git remote add origin https://github.com/<your-username>/cal-fx-web.git
git push -u origin main
```

## 2. Enable GitHub Pages

1. Open your repository on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Under **Custom domain**, enter **`cal-fx.com`** and click **Save** (GitHub Pages reads the included `CNAME` file).
5. Once DNS verifies, enable **Enforce HTTPS**.

## 3. Configure DNS Records for `cal-fx.com`

At your domain registrar (DNS management), add:

### Apex domain (`@` / `cal-fx.com`) — `A` records
| Type | Name | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

### Apex domain (`@` / `cal-fx.com`) — `AAAA` records (IPv6, optional)
| Type | Name | Value |
|------|------|-------|
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

### `www` subdomain — `CNAME` record
| Type | Name | Value |
|------|------|-------|
| CNAME | `www` | `<your-username>.github.io` |

Remove any conflicting default parking `A`, `AAAA`, or `CNAME` records on `@` and `www`. DNS propagation usually takes 5–30 minutes (up to 24 hours).

## Local Preview

```bash
python3 -m http.server 8766 --directory .
```

Then open:
- http://127.0.0.1:8766/
- http://127.0.0.1:8766/classroom/?demo=1
- http://127.0.0.1:8766/join/?room=4B-928
- http://127.0.0.1:8766/support/

