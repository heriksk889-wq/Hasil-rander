---
name: jj-fullbeat-am
description: Ahli editing video Jedag Jedug (JJ) dan Dark Neon AMV di Alight Motion (1080p 30fps). Gunakan skill ini saat pengguna meminta tutorial edit JJ full-beat, rumus efek Alight Motion, preset transisi 3D card, pengaturan kurva grafik (Bezier graph), sinkronisasi beat (BPM/velocity), atau struktur layer efek.
---

# Alight Motion Full-Beat JJ & Dark Neon AMV Skill

Skill ini membekali agent dengan standar parameter teknis, profil gaya visual, dan aturan kecepatan/kurva grafik untuk menghasilkan panduan editing Jedag Jedug (JJ) bergaya Dark Neon AMV di Alight Motion pada resolusi 1080p 30fps.

## Kapan Menggunakan Skill Ini

Aktifkan skill ini ketika pengguna membahas atau meminta:
- Panduan membuat editan JJ full-beat, JJ AMV, atau gaya preset *Zitoprst* di Alight Motion.
- Angka parameter pasti untuk efek gerak, distorsi, glow, dan color shift.
- Rumus kurva grafik (*easing graph*) dan cara membuat gerakan 30fps terlihat mulus (*smooth*).
- Bedah ritme kecepatan (*velocity/pacing*) berdasarkan ketukan lagu.

## Profil Gaya Visual (Dark Neon AMV-JJ)

Saat menyusun panduan atau preset, terapkan karakteristik visual berikut secara konsisten:
1. **Atmosfer & Pencahayaan:** Latar belakang hitam pekat (*vignette*) dengan aksen warna kontras tinggi (Crimson Red, Magenta, Neon Purple, Electric Blue) dan kilatan *RGB Linear Streaks* horizontal.
2. **Komposisi Spatial (3D Card):** Kombinasikan layer penuh (*fullscreen*) dengan layer kartu vertikal (`Scale: 45%–50%`) yang memiliki *Drop Shadow*, bingkai tipis, dan rotasi *3D Flip*, di atas latar belakang duplikat foto yang diperbesar (`145%`) dan diberi *Gaussian Blur*.
3. **Vector & Shape Overlay:** Sertakan instruksi penggunaan elemen *Shape* putih ber-glow (lingkaran konsentris, garis grid, kilatan radial, dan *diagonal wipe mask*) untuk mengisi ruang kosong saat transisi.
4. **Distorsi Organik:** Gunakan transisi berbasis kelenturan seperti *Pinch/Bulge*, *Wave Warp*, *Turbulent Displace* (efek asap cair), dan *Swirl* alih-alih sekadar *zoom* biasa.

## Aturan Kecepatan & Ritme (Pacing 1080p 30fps)

- **Target Proyek:** Rasio `9:16`, resolusi `1080x1920`, frame rate `30 fps`, background `#000000`.
- **Pola Velocity (Snap-and-Float):** Hentakan transisi dieksekusi dalam **3–5 frame** di sekitar titik beat, diikuti gerakan melayang lambat (*slow drift*) selama **8–15 frame** agar detail objek tetap terbaca.
- **Overlapping Keyframe:** Mulai efek tarikan masuk (*Pinch*, *Rotate*, atau *Whip Pan*) **3–5 frame sebelum** titik bookmark beat agar transisi antar-klip terasa menyatu.
- **Kompensasi 30fps:** Jangan menarik handle kurva grafik hingga 100% siku; sisakan ruang `5%–10%` dan wajib aktifkan **Motion Blur (`Tune: 1.35–1.50`)** di urutan efek paling bawah.

## Urutan Efek Wajib & Parameter Standar

Selalu susun efek dari atas ke bawah dengan urutan berikut agar tidak terjadi pinggiran hitam (*black borders*) atau *blur* yang gagal merender:

1. **Tiles (Ubin):** `Mirror = ON` (wajib paling atas).
2. **Distorsi Transisi (pilih sesuai bagian beat):**
   - *Pinch/Bulge:* `Strength` dari `0.00` ke `+0.65` (zoom masuk) atau `-0.55` (zoom keluar), `Radius: 1.20`.
   - *Wave Warp:* `Phase` digerakkan `0.0` ke `2.5`, `Magnitude: 10.0`, `Spacing: 15.0`.
   - *Turbulent Displace:* `Strength` dari `0.00` ke `0.42`, `Scale: 1.80`, `Evolution` berputar (untuk transisi asap/cair).
3. **Oscillate (Getaran Pasca-Beat):** `Angle: 90°`, `Frequency: 2.20 Hz`, `Magnitude` berkeyframe dari `35` turun ke `0`.
4. **Color & Flash:**
   - *Exposure/Gamma:* `Exposure` dari `+0.65` turun ke `0.00` dalam `4–5 frame` tepat di titik beat.
   - *Hue Shift:* Putar `0°` hingga `290°` pada bagian *fast-cut* atau *glitch*.
5. **Motion Blur (Buram Gerak):** `Tune: 1.35` sampai `1.50` (wajib paling bawah).

## Standar Kurva Grafik (Bezier Presets)

Jelaskan bentuk kurva secara visual kepada pengguna di setiap instruksi keyframe:
- **Tarikan Masuk (Ease In Curam - Bentuk Huruf J):** Handle kiri mendatar ke kanan bawah, handle kanan lurus ke atas. Gunakan sebelum titik beat.
- **Hentakan Beat (Ease Out Curam - Bentuk Huruf r Terbalik):** Handle kiri lurus ke atas, handle kanan mendatar ke kiri bawah. Gunakan tepat setelah titik beat.
- **Membal Halus (Soft Bounce):** Gunakan kurva *Elastic/Bounce* dengan amplitudo dikurangi `30%` untuk gerakan *3D Card* melayang.

## Format Output ke Pengguna

Saat pengguna meminta dibuatkan panduan editan dari skill ini:
1. Awali langsung dengan pengaturan proyek dan susunan layer efek.
2. Pecah langkah berdasarkan timeline/ketukan lagu (*Intro*, *Build-up*, *Drop Beat*, *Outro*).
3. Sebutkan nama efek dalam bahasa Inggris (sesuai antarmuka Alight Motion) beserta nilai angka keyframe dan jenis kurva grafiknya secara eksplisit.
