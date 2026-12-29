# persona-bot

Halaman untuk membuat persona bot WhatsApp dari post publik member di X, dibantu Grok.

**Buka di sini: https://relrvn.github.io/persona-bot-relrvn/**

Hasilnya satu file, `persona.md`, untuk dipakai di [bot-wa-ai](https://github.com/relrvn/bot-wa-ai-relrvn).

## Cara pakai

1. Isi username X member. Akunnya harus publik.
2. Salin prompt yang muncul, lalu kirim ke [Grok](https://grok.com).
3. Salin seluruh jawaban Grok, tempel di halaman tadi, lalu klik **Jadikan persona**.
4. Baca hasilnya dan hapus yang keliru, karena Grok bisa salah.
5. Klik **Unduh persona.md**, lalu ganti file `persona.md` di folder bot. Di Termux:

   ```sh
   cp "$(ls -t ~/storage/downloads/persona*.md | head -1)" ~/bot/persona.md
   ```

   Perintah ini mengambil unduhan yang paling baru, jadi tetap benar walaupun namanya `persona (1).md`.

## Baca dulu

- **Ini proyek penggemar**, tidak terkait dengan JKT48, X, atau Grok.
- **Hasilnya untuk bot, bukan untuk mengaku sebagai membernya.**
- **Pakai yang publik saja.** Jangan menambahkan private message berbayar atau urusan pribadi member.
- Semua diproses di browsermu. Halaman ini tidak mengirim atau menyimpan apa pun.

Semuanya ada di satu file, `index.html`, jadi bisa juga diunduh dan dibuka tanpa internet.

## Lisensi

[MIT](LICENSE). Terinspirasi dari [Tuiter Wrapped](https://tuiterwrapped.com/id/).
