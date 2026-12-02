Bir şirketin veritabanı sızdırıldı ve yöneticinin parola özeti ele geçirildi. Şirket parolaları **MD5** ile, hiçbir ek önlem almadan saklıyormuş.

Kasa programını çalıştır. Program sana yöneticinin parolasının MD5 özetini gösterecek ve parolayı soracak:

```
/challenge/kasa
```

Bu kez programın kendisine deneme yapamazsın, çünkü yanlış parola girince kasa kapanıyor. Önce özeti kendin kırman gerekiyor: sözlükteki her kelimenin MD5 özetini hesapla, kasanın gösterdiğiyle karşılaştır. Eşleşen kelime parolandır.

**İpucu:** Aşağıdaki döngüde `BURAYA_OZET` yazan yere kasanın gösterdiği özeti yapıştır:

```
while read p; do
  h=$(echo -n "$p" | md5sum | cut -d' ' -f1)
  if [ "$h" = "BURAYA_OZET" ]; then echo "Parola bulundu: $p"; fi
done < /challenge/sozluk.txt
```

**Düşün:** Saldırgan bu işi bir kez yapıp sonucu bir tabloya kaydetse, aynı parolayı kullanan herkesin özetini anında tanıyabilir mi? Bir sonraki görev bu soruyla ilgili.
