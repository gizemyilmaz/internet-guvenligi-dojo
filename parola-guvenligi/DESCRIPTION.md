Parolalar hâlâ en yaygın kimlik doğrulama yöntemi ve saldırganların en sevdiği hedef. Bu modülde bir saldırganın gözünden üç soruya cevap arayacağız:

1. Zayıf bir parolayı tahmin etmek ne kadar kolay?
2. Sistemler parolaları nasıl saklar ve sızan bir veritabanındaki parolalar neden tehlikededir?
3. "Tuz" (salt) parolayı ne kadar korur, neyi koruyamaz?

### Sözlük saldırısı

Saldırganlar parolaları rastgele denemez. İnsanların en çok kullandığı parolalardan oluşan bir **sözlük** (wordlist) hazırlar ve bunları sırayla dener. Gerçek sızıntılardan derlenmiş sözlükler milyonlarca parola içerir. Bu modüldeki görevlerde Türkiye'de sık görülen parolalardan oluşan küçük bir sözlük kullanacağız: `/challenge/sozluk.txt`

### Parola özetleri (hash)

İyi tasarlanmış bir sistem parolanı olduğu gibi saklamaz, onun **özetini** (hash) saklar. Özet fonksiyonu tek yönlüdür: paroladan özeti hesaplamak kolaydır, özetten parolaya geri dönmek ise mümkün değildir. Ama saldırganın geri dönmesine gerek yoktur. Sözlükteki her kelimenin özetini hesaplayıp elindeki özetle karşılaştırması yeterlidir.

Terminalde bir metnin özetini şöyle hesaplayabilirsin:

```
echo -n "merhaba" | md5sum
echo -n "merhaba" | sha256sum
```

(`-n` önemli: o olmadan `echo` metnin sonuna bir satır sonu ekler ve özet tamamen değişir.)
