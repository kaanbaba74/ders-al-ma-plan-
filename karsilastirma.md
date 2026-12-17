# Çıktı Karşılaştırmaları ve Doğruluk Kontrolü

Bu dosyada üç karşılaştırma yapılacaktır:

1. İlk prompt ile iyileştirilmiş promptun çıktıları.
2. Aynı iyileştirilmiş promptun Gemini ve ChatGPT çıktıları.
3. Üretilen planın süre ve uygulanabilirlik açısından doğrulanması.

> **Önemli:** Gemini'nin gerçek yanıtları bu rapor dosyasında tam olarak bulunmadığı için Gemini'ye ait ayrıntılı sonuçlar uydurulmamıştır. Aşağıdaki Gemini alanları, gerçek deneme yanıtı ve ekran görüntüsü eklendikten sonra tamamlanmalıdır.

## 1. İlk Prompt ve İyileştirilmiş Prompt Karşılaştırması

**Örnek konu:** Haftalık genel çalışma planı (Prompt 1).

| Kriter | İlk prompt | İyileştirilmiş prompt |
|---|---|---|
| Verilen bilgi | Sadece haftalık plan isteniyor. | Dersler, müsait saatler, zorlanılan dersler ve mola düzeni belirtiliyor. |
| Kişiselleştirme | Öğrencinin koşulları bilinmiyor. | Belirtilen ders ve zamanlara göre plan isteniyor. |
| Çıktı biçimi | Belirsiz. | Saatli tablo isteniyor. |
| Kontrol edilebilirlik | Süre ve mola hesabı açık değil. | Net çalışma ve mola sürelerinin hesaplanması isteniyor. |

**İlk promptun gerçek çıktısı:**
- Kullanılan araç:
- Deneme tarihi:
- Çıktıdan kısa alıntı veya özet:
- Gözlenen eksik:

**İyileştirilmiş promptun gerçek çıktısı:**
- Kullanılan araç:
- Deneme tarihi:
- Çıktıdan kısa alıntı veya özet:
- Önceki çıktıya göre gelişme:

Bu alanlar denemeler yapıldıktan sonra doldurulmalıdır.

## 2. Gemini ve ChatGPT Karşılaştırması

**Karşılaştırılacak prompt:** Prompt 1'in iyileştirilmiş hâli.

Her iki araca da aynı metin, aynı bilgilerle gönderilmelidir. Araçların yanıtları alınmadan sonuç karşılaştırması yazılmamalıdır.

| Karşılaştırma kriteri | Gemini | ChatGPT |
|---|---|---|
| Planın gün ve saatlere dağılımı | Gerçek çıktı incelenerek doldurulacak. | Gerçek çıktı incelenerek doldurulacak. |
| 50 dakika çalışma / 10 dakika mola kuralı | Gerçek çıktı incelenerek doldurulacak. | Gerçek çıktı incelenerek doldurulacak. |
| Haftalık net çalışma süresi | Hesaplanıp yazılacak. | Hesaplanıp yazılacak. |
| Zor derslere öncelik verilmesi | Gerçek çıktı incelenerek doldurulacak. | Gerçek çıktı incelenerek doldurulacak. |
| Açıklık ve uygulanabilirlik | Gerçek çıktı incelenerek doldurulacak. | Gerçek çıktı incelenerek doldurulacak. |

**Karşılaştırma sonucu:** İki gerçek yanıt incelendikten sonra hangi aracın hangi ölçütte daha başarılı olduğu örneklerle açıklanacaktır. Bir aracın her durumda daha iyi olduğu varsayılmayacaktır.

## 3. Doğruluk Kontrolü

İlk taslaktaki zaman aralıkları üzerinden yapılan hesap:

### Hafta içi

- 18.00–21.30 = 210 dakika toplam süre.
- 3 çalışma bloğu × 50 dakika = 150 dakika net çalışma.
- 2 mola × 10 dakika = 20 dakika mola.
- Kalan süre = 40 dakika.

Bu 40 dakika plan içinde açıklanmalıdır. Nihai örnek planda 30 dakika hafif tekrar ve gün sonu değerlendirmesi, 10 dakika ise geçiş/esneklik süresi olarak ayrılmıştır.

### Hafta sonu

- 4 saat = 240 dakika toplam süre.
- 4 çalışma bloğu × 50 dakika = 200 dakika net çalışma.
- 3 mola × 10 dakika = 30 dakika mola.
- Kalan süre = 10 dakika.
