# klatrax17.github.io (Klatrax Lab ana sitesi)

Statik site, derleme yok. İçerik: `index.html`, `gizlilik.html`, `404.html`, `assets/`, `projeler.json`, `.nojekyll`.
Harici betik, font, çerez, analitik YOK (gizlilik politikası "veri toplamaz" diyor).

## İlk yayınlama (patron onayıyla; henüz YAPILMADI)
```
cd ciktilar/siteler/klatrax17.github.io
git init -b main
git add .
git commit -m "Ana site"
gh repo create Klatrax17/Klatrax17.github.io --public --source . --push
```
Sonra GitHub'da depo adı tam `Klatrax17.github.io` olmalı. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, klasör `/ (root)`. 1-2 dakika sonra `https://klatrax17.github.io/` açılır.

## Kurallar
1. Her proje KENDİ GitHub deposunda olur ve `https://klatrax17.github.io/<depo-adi>/` adresinde yayınlanır (depo → Settings → Pages → main + `/` veya `/docs`).
2. Bu ana depo projelerin dosyalarını İÇERMEZ. Sadece: `index.html`, `gizlilik.html`, `404.html`, `assets/`, `projeler.json`, `.nojekyll`, `BENIOKU.md`.
3. Depo adı `assets`, `gizlilik`, `projeler`, `404`, `index` olamaz (ana sitedeki yollarla çakışır).
4. Göreli yol uyarısı: proje sitelerinde `/` ile başlayan mutlak yollar (`/style.css`) ana siteye gider ve bozulur. `style.css`, `./app.js` gibi göreli yol kullan veya `<base href="/<depo-adi>/">`. Vite için `base: './'` (veya `'/<depo-adi>/'`).
5. Yeni proje yayınlandıysa `projeler.json`'a bir satır ekle, ana depoya commit/push et.

## projeler.json şeması
```json
[
  { "ad": "Proje görünen adı", "depo": "depo-adi", "aciklama": "Tek cümle (isteğe bağlı)" }
]
```
`depo` yalnızca harf, rakam, `.`, `_`, `-` içerebilir. Bağlantı `depo/` olarak çizilir.

## Notlar
- Kanal: https://www.youtube.com/@klatraxlab
- İletişim e-postası bilerek yazılmadı. Commit'ler GitHub noreply adresiyle yapılır (kişisel e-posta depoya girmez).

## Yerel önizleme
`python -m http.server 8765` (bu klasörde), `http://localhost:8765/`.
