# CPU Süreç Zamanlayıcı Simülasyonu

Algoritma ve Programlama dersi, Proje Ödevi 2.

Tek çekirdekli bir CPU'nun süreçleri nasıl sıraya koyduğunu C dilinde simüle eden bir programdır. Süreçler bir kez okunur ve aynı veriyle üç algoritma çalıştırılır:

- **FCFS** (ilk gelen ilk çalışır)
- **SJF** (en kısa iş önce, kesintisiz)
- **Round Robin** (zaman dilimli, kesintili)

Her algoritma için Gantt şeması, sonuç tablosu, ortalama bekleme ve dönüş süreleri ile bağlam değişimi sayısı yazdırılır. Sonda üç algoritmanın ortalama bekleme süreleri karşılaştırılır.

## Derleme ve çalıştırma

```
gcc -std=c99 -o zamanlayici cpu_zamanlayici.c
./zamanlayici
```

Windows'ta çalıştırmak için `zamanlayici.exe` yazın.

## Giriş biçimi

İlk satırda süreç sayısı ve Round Robin zaman dilimi, sonraki satırlarda her sürecin geliş zamanı ve CPU süresi verilir:

```
n zaman_dilimi
gelis_1 cpu_1
gelis_2 cpu_2
...
```

Kurallar: `1 <= n <= 20`, `zaman_dilimi >= 1`, `gelis >= 0`, `cpu >= 1`. Geçersiz girişte program hata mesajı yazıp kapanır.

Girişi bir dosyadan da verebilirsiniz:

```
./zamanlayici < girdi.txt
```

## Örnek

Girdi:

```
4 2
0 5
1 3
2 1
3 2
```

Çıktıdaki Gantt şemaları ve özet:

```
FCFS         [P1 0-5] [P2 5-8] [P3 8-9] [P4 9-11]
SJF          [P1 0-5] [P3 5-6] [P4 6-8] [P2 8-11]
Round Robin  [P1 0-2] [P2 2-4] [P3 4-5] [P4 5-7] [P1 7-9] [P2 9-10] [P1 10-11]
```

| Algoritma | Ort. bekleme | Ort. dönüş | Bağlam değişimi |
|---|---|---|---|
| FCFS | 4.00 | 6.75 | 3 |
| SJF | 3.25 | 6.00 | 3 |
| Round Robin | 4.00 | 6.75 | 6 |

Bu örnekte en düşük ortalama bekleme SJF'de çıkar. Program gerçek çıktıda her algoritma için süreç bazlı tabloyu da yazdırır.

## Kurallar

- **Terimler:** Dönüş süresi = Bitiş − Geliş. Bekleme süresi = Dönüş − CPU süresi.
- **Eşitlik:** FCFS'te geliş zamanı, sonra süreç numarası. SJF'de CPU süresi, geliş zamanı, süreç numarası. Karşılaştırmada eşitlik olursa FCFS, SJF, Round Robin sırasıyla ilk gelen seçilir.
- **Boşta:** Hiçbir süreç gelmemişse saat, bitmemiş süreçlerin en erken geliş zamanına ilerler ve Gantt'a `[BOS a-b]` bloğu eklenir.
- **Bağlam değişimi:** Gantt'taki bir süreç bloğu, kendinden önceki son süreç bloğundan farklı bir sürece aitse sayılır. İlk süreç ve boşta blokları sayılmaz.

## Program yapısı

| Fonksiyon | Görevi |
|---|---|
| `sistem_sifirla` | Her algoritmadan önce Gantt, sayaçlar, kalan ve bitiş sürelerini sıfırlar |
| `gantt_ekle` | Gantt'a blok ekler, bağlam değişimini sayar |
| `bosta_ilerle` | CPU boştaysa saati ilerletir, `[BOS]` bloğu ekler |
| `fcfs`, `sjf`, `round_robin` | Zamanlama algoritmaları |
| `sureleri_hesapla` | Dönüş ve bekleme sürelerini dizilere yazar |
| `ortalamalar` | Ortalama bekleme ve dönüş süresini pointer parametrelerle döndürür |
| `gantt_yazdir`, `tablo_yazdir`, `baslik_yazdir`, `rapor_yaz`, `karsilastir` | Çıktıları yazar |

## Ödev kısıtları

- Yalnızca `stdio.h` kullanılır.
- `struct`, `malloc` ve `free` kullanılmaz. Süreç bilgileri paralel dizilerde tutulur.
- Global değişkenler yalnızca Gantt ve sayaçlar içindir: `gId`, `gBas`, `gBit`, `gSay`, `baglam`, `sonSurec`.
- Her fonksiyonun üstünde yazan kişinin adı ve açıklaması bulunur.

## Hazırlayan

Mehmet Ali Parlak
