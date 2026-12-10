---
name: liste
description: meshru verisinden liste ve sayım: katılım endeksi hisseleri, uygun hisseler, sektöre göre sayılar, BIST 30 içinde uygun olanlar, katılım fonları. "/meshru:liste katılım endeksi" ya da "kaç hisse uygun" sorularında kullan.
---

# Liste ve sayım

1. `query_data` kullan; tabloyu ve alanları bilmiyorsan önce yalnız `table` ile çağırıp alanları gör.
   - BIST hisseleri: `bist_stocks` (status, participation_index_member, bist_indices, sector).
   - ABD hisseleri: `us_stocks`. Fonlar: `funds` (participation, kind, tkbb_approved, status).
   - Endeks giriş-çıkışları: `index_changes`. Geçmiş tarihteki üyelik: `get_index_membership_as_of`.
2. Süzgeçleri tek sorguda ver (ör. katılım endeksi ve BIST 30 için `participation_index_only` ve `bist_indices contains XU030`); iki listeyi elle kesiştirme.
3. Toplamı aracın total alanından yaz; has_more varsa sonraki sayfayı çek. Gruplu sayılarda group_by sonucunu aynen ver.
4. Listeyi kod sırasıyla ve tamamıyla ver; birkaç tanıdık ismi seçip öne çıkarma (öneri gibi okunur).
5. Sonda: bilgi amaçlıdır; yatırım tavsiyesi ve fetva değildir.
