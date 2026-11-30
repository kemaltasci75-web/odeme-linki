# UEFS UNESCO Ödeme Sayfası — GitHub Pages Deploy Paketi

Bu klasör, `index.html` dosyasını GitHub Pages, Netlify, Vercel veya herhangi bir statik hosting'e yüklemek için hazırlanmıştır.

## Dosyalar

| Dosya | Açıklama |
|-------|----------|
| `index.html` | Tek dosyalık, çok dilli (TR/EN/UA) ödeme/bağış sayfası |
| `payment-details.json` | Tüm ödeme verilerinin tek kaynağı (API ve sayfa için) |
| `musteri-mesaji-ornekleri.md` | Müşteriye yollanacak e-posta/WhatsApp şablonları |

## GitHub Pages ile Yayınlama

1. Bu repo'yu GitHub'a push edin
2. Repository Settings → Pages
3. Source: `Deploy from a branch`
4. Branch: `main` / `root`
5. Save → 1-2 dakika içinde `https://<kullanici>.github.io/<repo>/` adresinde yayında

## Netlify / Vercel ile Yayınlama

- Netlify: "Add new site" → "Deploy manually" → `WEB/` klasörünü sürükle-bırak
- Vercel: `vercel deploy WEB/` veya GitHub repo bağlayarak auto-deploy

## Yerel Test

```bash
# Python ile basit sunucu
cd WEB
python -m http.server 8080
# http://localhost:8080/index.html
```

## Önemli Uyarı

**IBAN henüz doğrulanmamış** (`verified: false`). `payment-details.json` içindeki `verified` alanını `true` yapmadan ve IBAN'ı bankadan onaylatmadan ödeme linkini müşteriye **paylaşmayın**.

Mod-97 kontrol hanesi şu an **geçersiz** (kalan 58, olması gereken 1).

## Güncelleme Akışı

1. Bankadan doğru IBAN onayı al
2. `payment-details.json` içindeki `verified: true`, IBAN değerlerini güncelle
3. `index.html` içindeki `IBANS` objesini ve uyarı metinlerini güncelle
4. Commit & push → otomatik deploy