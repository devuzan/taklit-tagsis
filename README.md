# Taklit Tağşiş — Tanıtım Sitesi

Statik, bağımlılıksız tek sayfalık tanıtım sitesi (`index.html` + `gizlilik.html` + `kullanim-kosullari.html`).

## GitHub Pages'te yayınlama
1. Bu `site/` klasörünü yeni bir GitHub reposunun köküne koyun (veya bu repoda GitHub Actions ile `site/` klasörünü Pages'e deploy edin).
2. Repo → Settings → Pages → Source: `main` branch (root) seçin.
3. Yayın adresi belli olunca şu dosyalardaki `devuzan.github.io/taklit-tagsis` placeholder'larını gerçek adresle değiştirin: `index.html` (canonical + og), `robots.txt`, `sitemap.xml`.

## İçerik notları
- SEO: title/description/keywords, Open Graph, Twitter Card, `MobileApplication` + `FAQPage` JSON-LD.
- Yapay zeka araçları için `llms.txt` mevcut.
- Ekran görüntüleri gerçek uygulamadan alınmıştır; açık/koyu moda göre otomatik değişir.
