---
name: uygunluk
description: Bir BIST ya da ABD hissesinin meshru'ya göre katılım finansına (faizsiz, şeriata) uygunluğunu açıklar. "/meshru:uygunluk THYAO" ya da "X helal mi, katılıma uygun mu" sorularında kullan.
---

# Hisse uygunluğu

Kullanıcının belirttiği hisse için:

1. Kod verilmediyse ya da şirket adı yazıldıysa önce `search` ile doğru kodu bul (yalnız adı ya da kodu gönder). Birden çok eşleşme varsa kullanıcıya sor.
2. `get_stock_compliance` çağır. Satır satır rapor istenirse `detail: true` ver.
3. Cevabı şu sırayla yaz:
   - **Sonuç:** Uygun / Uygun değil / Arafta (status_tr) ve meshru_url.
   - **Gerekçe:** reasons ve ratio_notes; BIST'te katılım endeksi üyeliği, ABD'de esas faaliyet, oranlar ve Değer Analizi.
   - **Oranlar tablosu:** oran, değer, eşik (ratios). Dönemi (screening_period) ve ABD'de veri katmanını (data_layer) yaz.
   - Varsa hisseyi tutan katılım fonları (participation_funds_holding).
4. Oranları kendin yeniden hesaplama. Fiyat ve çarpan verme.
5. Sonda: bilgi amaçlıdır; yatırım tavsiyesi ve fetva değildir.

Kurallar için meshru-kurallar becerisine uy.
