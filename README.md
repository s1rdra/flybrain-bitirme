# Sanal Meyve Sineği Beyni — Bitirme Projesi

> **English summary** — An interactive whole-brain simulation of the fruit fly (*Drosophila melanogaster*).
> It runs a spiking (LIF) model on the full FlyWire connectome (~127k active neurons), built on
> [qp-hiro/flybrain](https://github.com/qp-hiro/flybrain), a pure-NumPy port of the Shiu et al. 2024 (*Nature*) model.
> On top of it I built a browser GUI that draws ~106k neurons live as they fire, lets you stimulate senses
> (taste, smell, vision, temperature, sound), apply "drugs" (neurotransmitter sliders), silence cell types (lesions),
> and read out the fly's decision (feed, escape, walk, turn). The whole environment is Dockerized and runs
> with the same commands on macOS (Apple Silicon) and Windows.
>
> **Tech:** Python · NumPy · SciPy · pandas · JavaScript (Canvas) · Docker
>
> *(Turkish documentation below — graduation project.)*

Meyve sineğinin tam beyin haritası (FlyWire connectome, ~127 bin aktif nöron) üzerinde
spiking (LIF) simülasyonu. Kaynak proje: [qp-hiro/flybrain](https://github.com/qp-hiro/flybrain)
— Shiu ve ark. 2024 (Nature) modelinin saf NumPy hali (orijinalle r = 0.94 uyumlu).

Her şey Docker içinde çalışır; **Mac (M çip) ve Windows'ta aynı komutlar.**

## 1. Kurulum (bir kere)

1. **Docker Desktop** kur ve aç: https://www.docker.com/products/docker-desktop/
   - Windows: kurulumda **WSL 2** seçeneği işaretli olsun.
   - Ayarlar → Resources → Memory: en az **4 GB** ver (tam beyin simülasyonu RAM ister).
2. Bu klasörde terminal aç (Windows'ta PowerShell) ve imajı oluştur:

   ```
   docker compose build
   ```

   İlk seferde ~5–10 dk sürer; connectome verisi (~120 MB) imajın içine iner.

## 2. Kurulum testi

```
docker compose run --rm flybrain test
```

Beklenen çıktı: `MN9 rate: ~80 Hz` → sanal sinek şekeri tattı ve hortumunu uzatmaya karar verdi.

## 3. Arayüz

```
docker compose up
```

Terminalde "Arayüz hazır" yazınca tarayıcıdan aç: **http://localhost:8000** (durdurmak için `Ctrl+C`).

- **Sol panel:** duyular (tat, koku, görme, sıcaklık, ses...), "ilaçlar" (nörotransmitter kaydırıcıları + hazır ilaçlar), lezyon (hücre tipi susturma), süre
- **Orta:** 106 bin nöronluk beyin haritası; ateşleyen nöronlar canlı yanar. Sürükle = döndür, tekerlek = yakınlaştır
- **Sağ panel:** sineğin kararı (yeme, kaçış, yürüme, dönme), bölge aktivitesi, en aktif hücre tipleri, deney geçmişi
- Her deneyin özeti `results/arayuz/` klasörüne JSON olarak kaydedilir

Kaynak projenin eski (Japonca) sayfası için: `docker compose run --rm -p 8000:8000 flybrain eski`

## 4. Deney komutları

Her komut `docker compose run --rm flybrain ...` ile başlar. Çıktılar `results/` klasörüne düşer.

| Deney | Komut |
|---|---|
| Şeker → beslenme | `python sim.py --stim sugar --rate 100 --trials 3 --name seker` |
| Şeker + acı (karar) | `python sim.py --stim sugar --rate 100 --stim2 bitter --rate2 100 --trials 3 --name seker_aci` |
| Nöron susturma (lezyon) | `python sim.py --stim sugar --rate 100 --silence type:CB0248 --trials 3 --name lezyon` |
| Işık | `python sim.py --stim type:R1-6 --rate 30 --name isik` |
| Feromon (koku) | `python sim.py --stim type:ORN_DA1 --rate 50 --name feromon` |
| Kullanılabilir gruplar | `python groups.py --list class subclass` |
| Konteynerin içine gir | `bash` |

## Klasör yapısı

```
Dockerfile           ortam tanımı (kaynak proje sabit commit'e kilitli)
docker-compose.yml   port + klasör bağlantıları
docker/entrypoint.sh gui / test / serbest komut
requirements.txt     bizim ek Python paketlerimiz
app/                 bizim kodumuz (arayüz, deneyler) — konteynerde /opt/app
results/             simülasyon çıktıları (git'e girmez)
```

## Notlar

- Tam beyin gerçek zamanın ~1/20 hızında çalışır (1 sn simülasyon ≈ 20 sn). Canlı arayüz için
  kaynak projedeki ~4.000 nöronluk gerçek zamanlı alt devre kullanılabilir.
- Docker içinde GPU yok (Mac'te Metal konteynere geçmiyor); model CPU'da çalışacak şekilde yazılmış.
- Kaynaklar: [Shiu ve ark. 2024](https://www.nature.com/articles/s41586-024-07763-9) ·
  [FlyWire](https://flywire.ai/) · [philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model)
