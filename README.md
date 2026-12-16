# sma-scan

Halaman scanner QR live untuk Aplikasi Staf Sewa Motor Aja! Bandung.

Kamera live diblokir di dalam iframe Google Apps Script, jadi scanner ini di-hosting terpisah (GitHub Pages).
Tombol **Scan QR Motor** di aplikasi membuka halaman ini dengan `?back=<URL aplikasi>`; begitu QR terbaca,
halaman kembali ke aplikasi dengan `?unit=ID`. Hanya URL `https://script.google.com/macros/s/.../exec` yang diterima
sebagai tujuan kembali. Tidak ada data atau kunci rahasia di repo ini.
