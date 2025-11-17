# Web Al-Quran Digital (Penerapan API di JavaScript)

Proyek ini merupakan aplikasi Web Al-Qur'an Digital yang dibangun menggunakan **HTML, CSS, dan JavaScript**, serta memanfaatkan **API Al-Qur'an** untuk menampilkan daftar surah, detail surah, audio, dan ayat-ayatnya secara dinamis.

---

## 🚀 Fitur Utama

- Menampilkan **daftar surat** dari API
- Halaman **detail surat** lengkap dengan ayat dan audio
- **Audio per ayat**
- Pencarian dan navigasi cepat antarsurat
- Pengelolaan data API menggunakan **async/await**
- Dynamic rendering DOM

---

## 🏗️ Struktur Aplikasi

Aplikasi terdiri dari dua halaman utama:

1. **index.html**

   - Menampilkan seluruh daftar surat Al-Qur'an
   - Masing-masing surat dapat diklik untuk masuk ke halaman detail

2. **detail.html**
   - Menampilkan ayat-ayat dari surat yang dipilih
   - Menyediakan audio tilawah per ayat

---

## 🔧 Teknologi yang Digunakan

- **HTML5** (struktur halaman)
- **CSS3** (styling dasar)
- **JavaScript murni (Vanilla JS)**
- **Fetch API** untuk mengambil data Al-Qur'an
- **API Al-Qur'an**: `https://api.quran.sutanlab.id` (atau versi mirror terbaru)

---

## 📁 Struktur Folder

```
📦 Al-Quran Digital
├── index.html
├── detail.html
├── main.js       # untuk index.html
├── detail.js     # untuk detail surat
```

---

## 📜 Contoh Kode Penting

### Mengambil daftar surah

```javascript
const response = await fetch("https://api.quran.sutanlab.id/surah");
const data = await response.json();
```

### Mengambil detail surah

```javascript
const response = await fetch(
  `https://api.quran.sutanlab.id/surah/${nomorSurat}`
);
const data = await response.json();
```

### Render ayat ke DOM

```javascript
container.innerHTML += `
  <div class="ayat">
    <p>${ayat.text.arab}</p>
    <audio controls src="${ayat.audio.primary}"></audio>
  </div>
`;
```

---

## 🧪 API Utama yang Digunakan

- **Daftar Surah**: `GET /surah`
- **Detail Surah**: `GET /surah/{nomor}`
- **Audio Ayat**: melalui objek `audio.primary` pada setiap ayat

---
