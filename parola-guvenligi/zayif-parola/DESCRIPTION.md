`/challenge/giris` bir sunucunun yönetici giriş ekranını taklit ediyor. Yöneticinin parolası `/challenge/sozluk.txt` dosyasındaki kelimelerden biri.

Parolayı bul ve giriş yap. Parola her öğrenci için farklı seçiliyor, yani arkadaşının bulduğu parola senin ekranında işe yaramaz.

Elle tek tek deneyebilirsin ama 70'ten fazla kelime var. Bir saldırgan gibi düşün ve bu işi bir döngüye yaptır.

**İpucu:** Bir programa terminalden girdi vermenin bir yolu `echo`'dur:

```
echo "deneme" | /challenge/giris
```

Bunu sözlükteki her satır için tekrarlayan bir döngü kurabilirsin:

```
while read p; do echo "$p" | /challenge/giris; done < /challenge/sozluk.txt
```

Çıktı çok uzun gelirse sonuna `| grep pwn` ekleyerek yalnızca flag satırını görebilirsin.

**Düşün:** Gerçek bir sistem bu saldırıyı nasıl engellerdi? (Deneme sayısı sınırı, hesap kilitleme, iki adımlı doğrulama...)
