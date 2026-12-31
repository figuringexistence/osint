# Changelog FE OSINT

Semua perubahan penting proyek ini dicatat di sini. Proyek diperbarui otomatis berkala oleh Muse: memeriksa API/tautan yang rusak, menambah alat OSINT publik baru yang aman, dan memperbaiki bug. Setiap update menaikkan nomor versi di `version.json` dan halaman akan menampilkan pemberitahuan "Update tersedia".

## v1.0.1 — 31 Desember 2026

- Tema visual baru: konsol desktop hacker berwarna biru dominan (navy + cyan terang, aksen hijau secukupnya), latar baris kode pemrograman yang terus bergulir seperti wallpaper loop (canvas orisinal, ringan, bisa dimatikan lewat tombol Efek, menghormati `prefers-reduced-motion`), scanline halus, panel konsol bertumpuk, teks monospace, glow biru. Adegan multi-monitor/hoodie tetap di hero.

## v1.0.0 — 31 Desember 2026

Rilis pertama, menggantikan halaman lama repo ini.

- Satu kotak pencarian otomatis (domain, IP, email, username, URL, telepon) + tab manual: Domain, IP, Username, Email, Telepon, Breach, Dork, URL, Foto, IoT, Lab, Riwayat.
- Domain/footprinting: RDAP (dengan cadangan Verisign untuk .com/.net), DNS via Cloudflare DoH, subdomain crt.sh + cadangan CertSpotter, arsip Wayback Machine, SPF/DMARC/DKIM, tautan BuiltWith/Wappalyzer/urlscan/VirusTotal/Google CT/SecurityHeaders/Mozilla Observatory.
- IP: info ipwho.is, reverse DNS PTR, tautan reputasi AbuseIPDB/VirusTotal/Shodan.
- SOCMINT: tautan profil publik 24 platform + cek nyata GitHub API; email (MX, disposable, Gravatar); telepon format saja + perkiraan operator awalan Indonesia.
- Breach: cek kata sandi bocor Have I Been Pwned Pwned Passwords dengan k-anonymity + pengukur kekuatan lokal.
- Google Dork Generator, URL checker, foto/EXIF lokal + GEOINT (OpenStreetMap/Google Maps) + reverse image search.
- IoT Search Launcher: Shodan, Censys, ZoomEye (aset sendiri/izin).
- Lab Ethical Hacking edukatif: kartu teknik + pertahanan + lab legal (PortSwigger, OWASP, TryHackMe), utilitas lokal (encoder/decoder, JWT decoder, hash identifier + SHA-256, subnet CIDR, CVSS 3.1), checklist vulnerability assessment situs sendiri.
- Riwayat lokal, ekspor laporan .txt/.json, cetak/PDF, mode terang/gelap, efek hujan kode yang bisa dimatikan, responsif semua ukuran layar.
- Sistem versi + pemeriksa update otomatis via `version.json`.
