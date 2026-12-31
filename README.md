# FE OSINT 🔎

**Investigasi data publik dalam satu kotak pencarian.**
Ketik domain, IP, username, email, atau URL — FE OSINT mendeteksi jenis targetnya dan menjalankan alat yang tepat, langsung dari browser. Tanpa backend, tanpa API key, gratis.

🌐 **Live:** https://figuringexistence.github.io/osint/

## Fitur

- **Deteksi otomatis** — satu kotak pencarian ala *command line* untuk domain, IP (v4/v6), email, username, dan URL, plus tab manual per alat.
- **Domain / Footprinting** — RDAP/WHOIS (registrar, tanggal dibuat & kedaluwarsa, status, nameserver), DNS record lengkap (A, AAAA, MX, TXT, NS, CNAME, SOA) via Cloudflare DoH, subdomain dari sertifikat publik (crt.sh, cadangan CertSpotter), riwayat arsip Wayback Machine, keamanan email domain (SPF/DMARC/DKIM), serta tautan teknologi/stack (BuiltWith, Wappalyzer) dan riwayat publik (urlscan.io, SecurityHeaders, Mozilla Observatory).
- **IP** — negara, kota perkiraan, ISP, ASN, zona waktu, reverse DNS (PTR), dan tautan cek reputasi publik (AbuseIPDB, VirusTotal, Shodan).
- **Username (SOCMINT)** — tautan profil publik ke 24 platform (Instagram, TikTok, X, GitHub, Telegram, dan lain-lain) plus cek nyata via API publik GitHub.
- **Email** — validasi format, record MX, deteksi email sekali pakai, dan avatar Gravatar publik.
- **Telepon** — validasi format internasional/Indonesia, kode negara, perkiraan operator dari awalan nomor, tautan wa.me/Telegram. Tanpa klaim nama/lokasi pemilik.
- **Breach** — cek kata sandi bocor via Have I Been Pwned Pwned Passwords dengan k-anonymity (kata sandi tidak dikirim utuh), pengukur kekuatan kata sandi lokal, dan tautan cek email ke haveibeenpwned.com.
- **Google Dork Generator** — template siap klik untuk domain sendiri / target dalam scope izin.
- **URL checker** — bedah struktur URL, peringatan punycode/IP mentah/parameter sensitif, tautan VirusTotal, urlscan.io, dan Safe Browsing.
- **Foto / GEOINT** — baca metadata EXIF secara lokal di browser (gambar tidak diupload ke mana pun), koordinat GPS + tautan OpenStreetMap/Google Maps bila ada, peringatan privasi, dan reverse image search via URL gambar publik.
- **IoT Search Launcher** — buka pencarian publik Shodan, Censys, ZoomEye untuk aset milik sendiri/izin.
- **Lab Ethical Hacking** — kartu edukasi teknik serangan + cara bertahan + tautan lab legal (PortSwigger, OWASP, TryHackMe), utilitas lokal (encoder/decoder Base64-URL-Hex, JWT decoder, hash identifier + generator SHA-256, kalkulator subnet CIDR, kalkulator CVSS 3.1), dan checklist vulnerability assessment untuk situs sendiri.
- **Laporan & riwayat** — riwayat tersimpan di perangkat, salin per hasil, ekspor `.txt`/`.json`, cetak/PDF.
- **Tampilan** — gaya hacker film (multi-monitor, siluet hoodie, hujan kode yang bisa dimatikan), mode terang/gelap, responsif di semua ukuran layar.

## Penggunaan yang bertanggung jawab

FE OSINT hanya memakai **data publik**: RDAP, DNS, sertifikat publik, API publik, dan tautan profil terbuka. Gunakan untuk riset legal, audit aset sendiri, dan bug bounty **dalam scope izin** programnya. Jangan gunakan untuk mengganggu, menguntit, atau membuka data pribadi orang lain.

## Update otomatis

Proyek ini **diperbarui otomatis berkala oleh Muse**: memeriksa API/tautan yang rusak, menambah alat OSINT publik baru yang aman, dan memperbaiki bug. Setiap update menaikkan nomor versi (`version.json`), dicatat di [CHANGELOG.md](CHANGELOG.md), dan halaman yang sedang terbuka akan menampilkan pemberitahuan **"Update tersedia"** dengan tombol Muat Ulang. Versi saat ini: **v1.0.0** (31 Desember 2026).

## Teknologi

Satu file `index.html` mandiri (HTML/CSS/JavaScript murni) yang di-host di GitHub Pages. Sumber data publik: rdap.org, Cloudflare DNS-over-HTTPS, crt.sh, CertSpotter, ipwho.is, API publik GitHub, dan Gravatar.

## Pencipta

**Figuring Existence** — Instagram [@figuringexistence](https://www.instagram.com/figuringexistence) · [figuringexistence.github.io](https://figuringexistence.github.io/)
