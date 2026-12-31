# Türkiye Deniz Fenerleri — Veri envanteri

31 Aralık 2026 tarihinde yayında bulunan Türkiye Deniz Fenerleri sitesinin veri anlık görüntüsü. Toplam 622 kayıt: 594 güncel envanter kaydı ve 28 tarihî kayıt. Tarihî kayıtlar ile güncel envanter aynı fiziksel feneri temsil edebilir; bunlar birleştirilmemiştir.

## Dosyalar
- turkiye-deniz-fenerleri.csv: UTF-8 BOM, virgülle ayrılmış, 622 kayıt; Excel uyumlu. Liste, nesne ve boolean alanları JSON sözdizimiyle hücreye yazılır; null değerler boş hücredir.
- turkiye-deniz-fenerleri.json: aynı 622 kayıt, türleri ve iç içe veri alanları korunarak UTF-8.
- metadata.json: kaynak sürümü, kaynak dosyaların ve çıktının SHA-256 değerleri, sütun listesi.

## Kaynak ve sınırlar
- [Türkiye Deniz Fenerleri](https://www.turkiyedenizfenerleri.com/) · [kaynak açıklamaları](https://www.turkiyedenizfenerleri.com/kaynaklar/) · [KEGM seyir yardımcıları](https://www.kiyiemniyeti.gov.tr/seyir_yardimcilari). Sitenin veri derlemesi Eylül 2026 olarak belirtilmektedir.
- Güncel kayıtlarda KEGM temel kaynak; Navionics, Admiralty, SHOD, NGA ve diğer kaynaklar bazı kayıtları karşılaştırmak için kullanılmıştır. Yalnız yayımlanmış kayıtların veri alanları ayrıştırılmıştır; yayımlanmamış taramalar, harita geometrisi, fotoğraf, çizim ve uygulama kodu bu pakete dahil değildir.
- kayit_id: sitenin benzersiz g/t önekli anahtarı; kaynak_id tek başına iki kümede tekrarlanabilir. bakim_bolgesi idari il değildir. tarihi_il yalnız tarihî kayıtlarda mevcutsa verilmiştir.
- enlem/boylam: sitede gösterilen ondalık koordinatlar; kaynak_enlem/kaynak_boylam önceki kaynak değerini korur. Konum ve işletim durumu alanlarının boş olması ek teyit bulunduğu anlamına gelmez.
- isik_yuksekligi_m ve kaynak_isik_yuksekligi_metin sitedeki gösterim değeridir. gorus_mesafesi_deniz_mili ve renk_bazli_menzil_nm deniz mili, periyot_s saniye; kaynak karakteri ayrı korunur. isik_ritmi elemanları sitenin kaynak kodundaki [durum, süre, renk] dizisidir (s = ışık, k = karanlık). Temsilî/karşılaştırmalı/tahmini alanlar belgelenmiş ve varsa açıklama ve kaynak ile tutulmuştur.
- Bu bağımsız bilgi ve eğitim amaçlı envanter, resmi deniz haritası veya seyir güvenliği kaynağı değildir. Aktif seyir için resmî ve güncel yayınları kullanın.
- Üçüncü taraf kaynakların hakları ve kullanım koşulları saklıdır. Bu paket için henüz açık lisans belirlenmemiştir; kamuya açık görünürlük otomatik olarak yeniden kullanım lisansı vermez.
