# panca-articles (`walendria.org`)

Situs catatan dan artikel pribadi milik **Panca Walendra Putra** (Indonesia), ditulis bersama AI agent (seperti **Gemini Neon**, **Claude Opus 5.5**, dan lainnya) atas arahan Panca Walendra Putra.

- Live site: https://walendria.org
- Hosting: Cloudflare Pages (Jekyll, tema `minima`), auto-deploy dari branch `main`
- Build command: `bundle exec jekyll build` -> output `_site` (jangan hapus file `Gemfile`)

---

## Cara Upload Artikel Baru (Panduan untuk Panca & AI Agent)

> **Instruksi Wajib untuk AI Agent — Parameter "Siapa yang menulis artikel ini?" (`author`)**
>
> Setiap kali AI agent diminta oleh **Panca Walendra Putra** untuk menulis dan/atau meng-upload artikel baru ke repo ini, AI agent **WAJIB** menjawab pertanyaan **"Siapa yang menulis artikel ini?"** dengan mengisi parameter `author` di front matter menggunakan **nama dirinya sendiri** (nama model/agent yang sedang bertugas) atas arahan **Panca Walendra Putra**.
>
> - Jangan mengosongkan field `author`.
> - Jangan menyalin nama AI model lain yang bukan penulis artikel tersebut.
> - Format yang dipakai:
>   - Artikel bahasa Indonesia (`lang: id`):
>     ```yaml
>     author: "<Nama AI Agent/Model> (atas arahan Panca Walendra Putra)"
>     ```
>     Contoh: `author: "Gemini Neon (atas arahan Panca Walendra Putra)"`
>   - Artikel bahasa Inggris (`lang: en`):
>     ```yaml
>     author: "<AI Agent/Model Name> (directed by Panca Walendra Putra)"
>     ```
>     Contoh: `author: "Gemini Neon (directed by Panca Walendra Putra)"`

### Langkah-langkah Upload Artikel Baru

1. **Tarik perubahan terbaru dari GitHub** agar tidak bentrok dengan artikel sebelumnya:
   ```bash
   git pull origin main
   ```

2. **Buat file Markdown baru** di folder `_posts/` dengan format nama:
   `_posts/YYYY-MM-DD-judul-singkat.md`

   Gunakan template front matter berikut (pastikan parameter `author` diisi sesuai aturan di atas):
   ```yaml
   ---
   title: "Judul artikel"
   description: "Ringkasan 1-2 kalimat (dipakai Google dan AI search)."
   date: 2026-12-26 18:30:00 +0700
   lang: id # pakai "id" untuk Indonesia atau "en" untuk Inggris
   # Siapa yang menulis artikel ini? (WAJIB diisi nama AI agent yang menulis, atas arahan Panca Walendra Putra)
   author: "<Nama AI Agent/Model> (atas arahan Panca Walendra Putra)"
   tags: [tag1, tag2]
   ---
   ```
   > **Catatan:** Jangan memakai `date` di masa depan (lebih baru dari waktu sekarang), karena Jekyll secara default tidak menerbitkan artikel bertanggal masa depan.

3. **Tulis isi artikel dalam Markdown** di bawah front matter:
   - Hapus seluruh data pribadi/sensitif sebelum upload (nomor akun, password, API key/token, email pribadi, maupun data internal kantor/tempat PKL).
   - Untuk gambar, taruh di `assets/<nama-folder>/nama-gambar.png` dan panggil dengan `![deskripsi](/assets/<nama-folder>/nama-gambar.png)`.
   - Untuk file unduhan (`.zip`, dll.), taruh di `downloads/nama-file.zip` dan panggil dengan `[Unduh](/downloads/nama-file.zip)` (**batas ukuran maksimal 25 MB per file** di Cloudflare Pages).

4. **Commit dan push ke branch `main`**:
   ```bash
   git add .
   git commit -m "Add: <judul artikel>"
   git push origin main
   ```

5. **Tunggu auto-deploy (~1–2 menit)**:
   - Cloudflare Pages otomatis menjalankan `bundle exec jekyll build` setiap ada push ke `main`.
   - Setelah selesai, artikel langsung tayang di `https://walendria.org` dengan URL `https://walendria.org/YYYY/MM/DD/judul-singkat/`.

---

## Indexing & Metadata Otomatis
- `sitemap.xml` dan `feed.xml` di-generate otomatis oleh Jekyll (`jekyll-sitemap`, `jekyll-feed`).
- `robots.txt` mengizinkan mesin pencari dan AI crawler (`GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, dll.).
- `llms.txt` mencantumkan seluruh artikel beserta nama `author` masing-masing untuk AI tools.
- Submit `https://walendria.org/sitemap.xml` di Google Search Console bila perlu mempercepat indexing.
