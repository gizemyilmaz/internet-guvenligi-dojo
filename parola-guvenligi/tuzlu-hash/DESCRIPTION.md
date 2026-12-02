Önceki görevde düz MD5'in sorununu gördün: aynı parola her zaman aynı özeti üretir. Saldırganlar bu yüzden milyonlarca parolanın özetini önceden hesaplayıp **gökkuşağı tabloları** (rainbow tables) hazırlar. Sızan bir özeti bu tabloda aramak saniyeler sürer.

Buna karşı alınan önlem **tuz** (salt): her kullanıcı için rastgele bir metin üretilir, parolanın önüne eklenir ve özet ikisinin birleşiminden hesaplanır. Böylece aynı parolayı kullanan iki kişinin özetleri bile birbirinden farklı olur ve önceden hesaplanmış tablolar işe yaramaz hâle gelir.

Bu sistem tuzlu **SHA-256** kullanıyor. Kasa sana hem tuzu hem de özeti gösterecek:

```
/challenge/kasa
```

Özet şöyle hesaplanmış: `sha256(tuz + parola)`. Yani tuz parolanın hemen önüne, arada boşluk olmadan ekleniyor.

**İpucu:** Önceki görevdeki döngüyü iki yerden değiştirmen yeterli: `md5sum` yerine `sha256sum` kullan ve özetlenen metnin başına tuzu ekle.

**Düşün:** Parolayı yine bulabildin mi? Tuz neyi engelledi, neyi engelleyemedi? Zayıf bir parolayı hiçbir saklama yöntemi tam olarak kurtaramaz. Gerçek sistemler bu yüzden tuzun yanında bcrypt ya da Argon2 gibi bilerek **yavaş** çalışan özet fonksiyonları kullanır. Böylece her deneme saldırgana zaman kaybettirir.
