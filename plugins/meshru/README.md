# meshru

meshru (https://meshru.com) ile Borsa İstanbul (BIST) ve ABD hisselerinin ve fonların katılım finansına (faizsiz, İslami finans) uygunluğunu Claude'dan sorgulayın.

## Gereksinim
meshru Ravi paketi gerektirir; https://meshru.com üzerinden üye olabilirsiniz.

## Ne yapar
- meshru MCP bağlantısını ekler (`https://meshru.com/mcp`). Claude bağlanırken meshru giriş sayfasını açar; bağlantı meshru hesabınızla (Ravi paketi) çalışır.
- `meshru-kurallar` becerisi: meshru verisiyle cevap verirken yatırım tavsiyesi vermeme, resmi tarama sonucunu kendi hesabıyla değiştirmeme ve kaynak gösterme kuralları.
- Komutlar:
  - `/meshru:uygunluk THYAO`: hissenin uygunluk sonucu, gerekçesi ve oranları.
  - `/meshru:fon KZL`: fonun katılım durumu, TKBB onayı, portföyü ve geçmiş getirisi.
  - `/meshru:liste katılım endeksi`: liste ve sayımlar (katılım endeksi, uygun hisseler, sektörler, fonlar).
  - `/meshru:kap ASELS temettü`: şirket ya da fon KAP bildirimleri.

## Kurulum
- Claude Code: `/plugin marketplace add meshrufin/meshru-claude-plugin`, sonra `/plugin install meshru@meshru`; bağlanmak için `/mcp` > meshru.
- claude.ai / Cowork: Customize > Plugins > Add > Upload plugin (bu klasörün zip'i). Claude dizininde yayınlandıktan sonra doğrudan dizinden kurulabilir.

## Gizlilik ve uyarı
Gizlilik politikası: https://meshru.com/gizlilik-politikasi. meshru verisi bilgi amaçlıdır; yatırım tavsiyesi ve fetva değildir.

## English
meshru plugin for Claude: Islamic finance (Shariah) compliance screening for BIST and US stocks and funds. Requires a meshru Ravi subscription; sign up at meshru.com. Not investment advice.
