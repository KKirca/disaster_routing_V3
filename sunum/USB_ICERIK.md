# oralcanusb — Afet Rotalama tez/sunum yedeği

Tarih: 2026-11-28 · Son V3 commit: `a516d29` · v4: GitHub `Meyusun/disaster-routing`, dal `v4`, dal ucu `1c5f01c`
Drive: https://drive.google.com/drive/folders/1kzqO6zggxWJhwCmWpctz0xrcbG3FkA8c
Bütünlük kontrolü: USB kökünde `sha256sum -c SHA256SUMS.txt`

## Klasörler

| Klasör | İçerik | Ne işe yarar |
|---|---|---|
| `1_sunum/` | `Afet_Rotalama_Sunumu.pdf`, `Afet Rotalama Sunumu.pptx`, `konusma_notlari.md`, `CANLI_AKIS.md`, `b1.sh b2.sh b3a.sh b3b.sh b3c.sh b4.sh b5.sh`, `yedek/` (10 hazır görsel + `01_emsr_AOI17_duyarlilik.csv`) | Sunumun kendisi, konuşma notları, canlı gösterim betikleri. Canlı çalıştırma başarısız olursa `yedek/` içindeki görseller gösterilir |
| `2_tez/` | `tez_metni.md`, `tez_sekilleri.zip`, `TEZ_NOTLARI.md` | Tez metni, şekiller ve tez notları |
| `3_modeller/` | `post_best.pth` (3 kanal, yalnızca afet sonrası görüntü), `best_model.pth` (6 kanal, önce+sonra) | Eğitilmiş modeller. V3'te `checkpoints/` altında durur |
| `4_goruntuler/` | `maxar_*.tif` (4 asıl görüntü), `norm_*.tif` (11 ve 28 Şubat'ın normalize kopyaları) | Maxar uydu görüntüleri. V3'te `inputs/` altında durur. `inputs/` içindeki .png/.jpg önizlemeler USB'ye konmadı |
| `5_kod_V3/` | `~/disaster_routing_V3`'ün kopyası, `.git` geçmişi dahil. `checkpoints/` ve `inputs/` hariç | Sunumda çalışan kod (V3) |
| `6_kod_V4/` | `v4.bundle` (`git bundle --all`: main, v4, faz3-siamese dalları; HEAD = v4 = `1c5f01c`), `emsr648/` (EMSR648 AOI04, AOI16, AOI17 vektörleri; `train_images_labels_targets.tar.tar` hariç) | Yeni (v4) repo ve onun EMSR verisi |
| `7_yedek/` | `sunum_yedek.tar.gz` | Eski sunum yedeği. İçinde: `checkpoints/` (2 .pth), 4 adet `inputs/maxar_*.tif`, `sunum/canli/` (5 png), `sunum/yedek/` (11 dosya), `sunum/CANLI_AKIS.md` |
| `8_osm_cache/` | `~/disaster_routing_V3/cache` (4 adet OSM .json) | OSM yol ağı önbelleği. İnternet ya da Overpass yoksa rotalama bunu kullanır |

### Maxar görüntüleri ve hangi gösterimde kullanıldıkları
| Dosya | Tarih | Kullanıldığı yer |
|---|---|---|
| `maxar_2022-07-26_10300100D797E100.tif` | 26 Temmuz 2022 (deprem öncesi) | b4 (enkazsız kontrol), b5 (6 kanalda "önce" görüntüsü) |
| `maxar_2023-02-07_1040010082698700.tif` | 7 Şubat 2023 | b3c (İslahiye) |
| `maxar_2023-02-11_10300100E19A4400.tif` | 11 Şubat 2023 | b3a, b5 ("sonra" görüntüsü) |
| `maxar_2023-02-28_10300100E3154100.tif` | 28 Şubat 2023 | b3b |

## Canlı gösterim betikleri (`1_sunum/b*.sh`; beklenen sonuçlar `CANLI_AKIS.md` dosyasından)
Her betik `cd ~/disaster_routing_V3` ile başlar ve her komutu `LC_ALL=C` ile çalıştırır. Önce `conda activate disaster` yapılmalı.

- **b1.sh**: `test_routing.py`, `test_damage.py`, `test_delay.py`, `test_clearing.py`. Beklenen: T1, T2, T3, T4, T5, T8a, T8b, T9 "GECTI".
- **b2.sh**: `PYTHONPATH=. python demo_emsr.py AOI17`, ardından `outputs/emsr_AOI17_R25.png` açılır. Beklenen: R=10/25/40 tablosu, hasarsız 4270 m, R=25 için 4522 m. Yedek görsel: `01_emsr_AOI17_R25.png`.
- **b3a.sh**: `run_pipeline.py`, 11 Şubat görüntüsü, 3 kanal. Çıktı `sunum/canli/3k_0211.png`. Beklenen: 69 tespit (11 güçlü, 58 zayıf), açık rota yok, 1 segment (95 m).
- **b3b.sh**: aynı, 28 Şubat görüntüsü. Çıktı `3k_0228.png`. Beklenen: 181 tespit (102 güçlü, 79 zayıf), 9 segment (910 m).
- **b3c.sh**: 7 Şubat İslahiye görüntüsü, farklı A/B noktaları. Çıktı `3k_islahiye.png`. Beklenen: 311 tespit (159 güçlü, 152 zayıf), 6 segment (543 m).
- **b4.sh**: 2022 enkazsız görüntü, aynı model ve parametreler. Çıktı `3k_2022_kontrol.png`. Beklenen: enkaz yokken bile çok sayıda tespit (~84).
- **b5.sh**: 6 kanal, `--pre` 2022 ve `--image` 11 Şubat. Çıktı `6k_0211.png`. Beklenen: 5 tespit (hepsi zayıf), rota 1369.0 m (+42.5 m). Yedek görseller: `06_6kanal_0211.png`, `09_olasilik_haritasi.png`.

## Beklenen test sonuçları
- **V3**: b1'deki 4 test dosyası → T1, T2, T3, T4, T5, T8a, T8b, T9 "GECTI" (kaynak: `CANLI_AKIS.md`). Repoda `test_georef.py` ve `test_infer.py` de var. Bu ikisinin beklenen çıktısı **doğrulanmadı**.
- **v4**: `LC_ALL=C python -m pytest -q tests` → `13 passed, 1 skipped`. Atlanan test T6; sebebi v4'te checkpoints olmaması (kaynak: V3 `DURUM.md`).
- **v4**: `python -m scripts.run_emsr AOI17 --veri data/emsr648` → hasarsız 4270 m, R=25 için 4522 m (kaynak: v4 `DURUM.md`). Overpass bazen `502` veriyor; o durumda tekrar denenmeli.

## USB'den çalıştırma
```bash
# V3 (sunum kodu): laptopa kopyala (exFAT izinleri tutmaz), modelleri ve görüntüleri geri koy
cp -r /media/kuzey/oralcanusb/5_kod_V3 ~/disaster_routing_V3
mkdir -p ~/disaster_routing_V3/checkpoints ~/disaster_routing_V3/inputs
cp /media/kuzey/oralcanusb/3_modeller/*.pth   ~/disaster_routing_V3/checkpoints/
cp /media/kuzey/oralcanusb/4_goruntuler/*.tif ~/disaster_routing_V3/inputs/
cd ~/disaster_routing_V3 && conda activate disaster
LC_ALL=C python test_routing.py      # her komutta LC_ALL=C

# v4: bundle'dan klonla, veriyi koy
git clone -b v4 /media/kuzey/oralcanusb/6_kod_V4/v4.bundle ~/disaster-routing
cp -r /media/kuzey/oralcanusb/6_kod_V4/emsr648 ~/disaster-routing/data/
```
b*.sh betikleri `~/disaster_routing_V3` yolunu sabit kullanır. Bu yüzden kod o yola konmalı. Doğrudan USB üzerinden çalıştırma denenmedi (**doğrulanmadı**). `cache/` zaten `5_kod_V3/cache` içinde var; `8_osm_cache/` onun ayrı bir kopyası.
