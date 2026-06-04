# ChemMix — Android App Qo'llanmasi

## Fayl tarkibi
```
index.html    ← Asosiy ilova
manifest.json ← PWA sozlamalari
sw.js         ← Offline rejim (Service Worker)
icons/        ← App ikonkalari
```

---

## 1-BOSQICH: Telefonga PWA sifatida o'rnatish

### GitHub Pages orqali (BEPUL, 5 daqiqa)

1. **github.com** ga kiring (ro'yxatdan o'ting)
2. **New repository** → nom bering (masalan: `chemmix`)
3. Barcha fayllarni yuklang:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` papkasini (ikkala PNG bilan)
4. **Settings → Pages → Branch: main → Save**
5. Link olinadi: `https://sizning-ismingiz.github.io/chemmix`

### Telefoningizdan kirish va o'rnatish:
1. Chrome'da linkni oching
2. Menyuni bosing (⋮)
3. **"Add to Home Screen"** / **"Ilovani o'rnatish"**
4. Tayyor! App kabi ishlaydi, offline ham!

---

## 2-BOSQICH: Play Store APK (Bubblewrap)

GitHub Pages tayyor bo'lgandan keyin APK qilish uchun:

### Bubblewrap (Google'ning rasmiy vositasi):

```bash
# Node.js o'rnating (nodejs.org)
npm install -g @bubblewrap/cli

# Loyiha yarating
bubblewrap init --manifest https://sizning-ismingiz.github.io/chemmix/manifest.json

# APK build qiling
bubblewrap build
```

Natijada `app-release-signed.apk` fayl hosil bo'ladi.

### APK'ni telefoningizga o'rnatish:
1. APK faylni telefoningizga ko'chiring
2. Settings → Security → Unknown Sources → ON
3. APK faylni oching → O'rnatish

### Play Store ga yuklash:
1. Google Play Console'da developer hisob oching ($25)
2. Yangi ilova → APK yuklang
3. Ko'rib chiqiladi (1-3 kun) → Nashr!

---

## Offline qo'llab-quvvatlash

Service Worker avtomatik keshda saqlaydi:
- Barcha hisob-kitoblar offline ishlaydi
- Internet uzilsa sariq banner paydo bo'ladi
- Qayta ulanganda avtomatik yangilanadi

---

## Maslahat

- **Netlify.com** ham bepul hosting (drag & drop)
- **PWABuilder.com** — Bubblewrapsiz APK yasash (oson)
- PWABuilder.com ga manifest URL'ni kiring → APK yuklab oling
