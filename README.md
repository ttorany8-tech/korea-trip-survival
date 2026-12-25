# Korea Trip & Food Survival

Free, no-sign-in Korea travel planner for visitors — built for **Sam's K-Kitchen** viewers.

**Live site:** https://ttorany8-tech.github.io/korea-trip-survival/

## What it does

- **Plan** — 3 / 5 / 7-day Seoul itineraries, switched by trip length and diet (All · No Pork · Vegetarian · Mild Spice), each day with a matching food pick and a tip.
- **Cards** — big Korean sentences to show restaurant staff and taxi drivers (19 cards + your own hotel/address card).
- **Food** — a menu decoder for 14 Korean dishes with spice / pork / broth tags, plus dining survival tips.
- **Prep** — a 14-item trip checklist (saved on the device), emergency numbers (112 · 119 · 1330) and links to Sam's K-Kitchen.

Everything runs in one static HTML file. Preferences (trip length, diet, checklist ticks, custom address) stay in your browser's `localStorage`; nothing is sent to a server. There are no external fonts, images or scripts, so the page also works offline once loaded.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML + CSS + JS, no build step) |
| `manifest.webmanifest` | PWA manifest for "Add to home screen" |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Updating the site

1. Edit `index.html` (and other files) in this repository — or from the local workspace copy at `deploy/korea-trip-survival/`.
2. Commit and push to `main`:

   ```bash
   git add -A
   git commit -m "Update content"
   git push
   ```

3. GitHub Pages rebuilds automatically in about a minute.

### Note on analytics

No analytics is installed yet. To turn on visitor stats, paste a GA4 (`G-...`) or Cloudflare Web Analytics snippet into the marked `Analytics placeholder` comment at the top of `index.html` (a placeholder ID is **not** included on purpose).

## Where the original lives

This site is a deployment copy of the Pickle mini-app **Korea Trip & Food Survival** (mini-app id `b3354a5a-c328-4a14-ae00-dd87f77e840e`):

- Workspace original: `mini-apps/korea-trip-survival/index.html` (inside the Pickle app)
- Deployment copy (this repo): `deploy/korea-trip-survival/index.html`

The web copy adds PWA/OG meta tags, a manifest, app icons, UTM parameters on the Gumroad and YouTube links, and an inline SVG icon sprite (the Pickle app supplies those icons itself, so a plain web host needs the sprite).

---

## 한국어 요약

외국인 방문객을 위한 **무료 한국여행·음식 생존 플래너** (Sam's K-Kitchen 시청자용)입니다.

- **라이브 주소:** https://ttorany8-tech.github.io/korea-trip-survival/
- 4개 탭: 일정(`Plan`) · 직원에게 보여 주는 큰 한국어 카드(`Cards`) · 음식 메뉴 안내(`Food`) · 여행 준비 체크리스트(`Prep`)
- 서버 없음 · 로그인 없음 · 외부 폰트/이미지/스크립트 요청 0건 → 비행기·지하철에서도 오프라인 작동
- 선택값(여행 일수·식성·체크리스트·호텔 주소)은 브라우저 `localStorage`에만 저장됩니다.
- **수정 방법:** 이 저장소의 `index.html`을 고치고 `main`에 커밋·푸시하면 1분 안에 자동 반영됩니다.
- **방문자 통계:** 아직 미설치. `index.html` 상단의 `Analytics placeholder` 주석 자리에 GA4(`G-...`) 또는 Cloudflare Web Analytics 코드를 넣으면 켜집니다(가짜 ID 없음).
- **원본:** Pickle 미니앱 `mini-apps/korea-trip-survival/index.html` (editing the mini-app itself stays separate from this repo).
