# Dinsispeng

## LVDT Half Bredge — sensor level air (half-bridge LVDT)

Model 3D interaktif, perhitungan, dan rig uji simulasi untuk sensor level air 0–10 cm. Pelampung membawa inti ferit di dalam dua koil 100 lilit (satu lapis kawat Cu 0,5 mm pada pipa Ø42 mm) yang membentuk half bridge. Rangkaiannya (Skema 2, sudah disolder): osilator Wien (TL072), detektor puncak presisi, penguat span/offset LM358, dan konverter V→I (LM358) yang menggerakkan meter PMMC 0–1 mA.

Halaman ini memuat:
- model 3D yang bisa dibongkar-pasang, dengan papan sinyal per blok IC;
- skema rangkaian dengan animasi arah arus dan mode cek tegangan/arus di kursor;
- video pengujian blok 1–4;
- animasi proses lilitan koil;
- tab Logika, Audit, dan Rig uji.

- Halaman (Bahasa Indonesia): https://tosybimaa.github.io/Dinsispeng/
- English version: https://tosybimaa.github.io/Dinsispeng/en.html

Halaman statis tunggal tanpa proses build (`index.html`, `en.html`). Video pengujian ada di folder `video/` (`BLOK1.mp4`–`BLOK4.mp4`) dan diputar tanpa suara di halaman. Pustaka dimuat dari CDN: three.js 0.160.0 (jsDelivr), KaTeX 0.16.9 (cdnjs), dan Google Fonts.
