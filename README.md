# İnternet Güvenliği Laboratuvarı (pwn.college dojo)

Bu depo, pwn.college üzerinde çalışan özel bir derstir (dojo).

## Yapı

```
dojo.yml                      Dersin kimliği, adı ve modül sırası
DESCRIPTION.md                Dersin ana sayfasındaki tanıtım metni
<modül>/module.yml            Modülün adı ve görevlerin sırası
<modül>/DESCRIPTION.md        Modülün konu anlatımı
<modül>/<görev>/DESCRIPTION.md  Görevin yönergesi ve ipuçları
<modül>/<görev>/...           Öğrenci ortamında /challenge altına kopyalanan dosyalar
```

## Kurallar

- Flag her zaman `/flag` dosyasındadır ve yalnızca root okuyabilir.
- `/challenge` altındaki programlar root yetkisiyle çalışır. Python programlarının ilk satırı şu olmalı:
  `#!/usr/bin/exec-suid -- /usr/local/bin/python -I`
- Görev ve modül kimlikleri yalnızca küçük harf, rakam ve tire içerebilir (en fazla 32 karakter, Türkçe karakter yok).
- Öğrenciye özel değerler (parola, tuz vb.) flag'den türetilir:
  `random.Random(flag + ":gorev-adi")`. Böylece her öğrenci farklı bir değer görür,
  ama aynı öğrenci görevi yeniden başlattığında aynı değeri görür.
- Depoda gizli hiçbir şey yoktur. Öğrenci kaynak kodu okusa bile flag'e ulaşamaz.

## Yeni görev eklemek

1. Modül klasörünün altına görev klasörünü aç (örnek: `parola-guvenligi/yeni-gorev`).
2. İçine `DESCRIPTION.md` ve görev programını koy.
3. `module.yml` dosyasındaki `challenges` listesine görevi ekle.
4. Değişiklikleri GitHub'a yükle, sonra pwn.college'da dojo'nun yönetim sayfasından güncelle.
