# ZeroDazed Studio — Live Tebex Headless Storefront (Vercel)

Bu paket, **ZeroDazed Studio** Tebex mağazana (`nla7-ac7e94dc966285a6b04926c3b5fb1db9b8ec5dc0`) canlı bağlı, Vercel'de ücretsiz yayınlanmaya hazır özel mağaza arayüzüdür.

## 3 Adımda Ücretsiz Yayınla

1. **GitHub'a Yükle:**
   - [github.com](https://github.com) üzerinde `zerodazed-store` adında yeni bir repository oluştur.
   - Bu zip'in içindeki `index.html`, `README.md` ve `assets/` klasörünü repoya sürükleyip **Commit changes** yap.
2. **Vercel'de Yayınla:**
   - [vercel.com](https://vercel.com) adresine GitHub ile giriş yap.
   - **Add New Project** → `zerodazed-store` reposunu seç → ayar değiştirmeden **Deploy** butonuna bas.
   - 30 saniye içinde canlı adresin (`https://zerodazed-store.vercel.app`) açılır.
3. **İsteğe Bağlı Özel Domain:**
   - Vercel projesinde **Settings → Domains** kısmından `store.zerodazed.com` gibi kendi alan adını ekleyebilirsin.

## Canlı Özellikler
- Kategoriler, ürünler, kapak görselleri ve fiyatlar doğrudan Tebex Headless API'den canlı çekilir.
- **Login with FiveM** butonu resmi Tebex Cfx.re OAuth girişine yönlendirir ve sepeti doğrular.
- **Kupon (`NEWYEAR20`)** ve **Proceed to Tebex Checkout** doğrudan Tebex'in resmi ödeme sistemine gider; teslimat otomatik Cfx.re Portal'a düşer.
