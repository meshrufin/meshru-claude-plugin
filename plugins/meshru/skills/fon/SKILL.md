---
name: fon
description: Bir TEFAS fonunun ya da ABD İslami fonunun meshru'daki katılım durumu, TKBB onayı, portföyü ve geçmiş getirisi. "/meshru:fon KZL" ya da "X fonu katılım fonu mu" sorularında kullan.
---

# Fon inceleme

1. Fon kodu verilmediyse `search` (type: fund) ile kodu bul.
2. `get_fund` çağır.
3. Cevap:
   - **Katılım durumu:** participation_tr ve dayanağı (participation_basis); TKBB danışma kurulu onayı varsa kurul ve imzacılar.
   - **Durum:** fon kapalı, tasfiyede ya da fiyatı durmuşsa status_note ve tarihini mutlaka yaz.
   - **Portföy:** varlık dağılımı ve hisseler; hisselerin durumunun bugünkü meshru kararı olduğunu, rapor tarihini (report_date) belirt.
   - **Büyüklük ve geçmiş getiri:** tarihiyle; "geçmiş getiri geleceği göstermez" notuyla. Sıralama ya da öneri yapma.
4. Fonun KAP bildirimleri istenirse kap becerisine geç (fon koduyla search_kap_archive).
5. Sonda: bilgi amaçlıdır; yatırım tavsiyesi ve fetva değildir.
