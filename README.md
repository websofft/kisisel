# Kişisel Site — Fahrettin

Modern, sade ve hızlı kişisel web sitesi. Turuncu-siyah temalı, tek sayfalık, yalnızca HTML/CSS/JS ile yazılmıştır — herhangi bir build adımı gerektirmez.

## Yapı

- `index.html` — Site içeriği (Hero, Hakkımda, Yetenekler, Projeler, İletişim)
- `style.css` — Tema, düzen ve animasyonlar
- `script.js` — Mobil menü, scroll-reveal ve sayaç animasyonu

## Çalıştırma

Doğrudan tarayıcıda açabilirsiniz:

```bash
xdg-open index.html   # Linux
open index.html       # macOS
```

veya basit bir yerel sunucu ile:

```bash
python3 -m http.server 8000
# ardından http://localhost:8000 adresini ziyaret edin
```

## Özelleştirme

- Renkler: `style.css` dosyasındaki `:root` bloğundaki CSS değişkenleri
- İçerik: `index.html` içindeki metinler ve linkler
