# VoiceMemo to Text 

Aplikasi mobile pengubah rekaman suara menjadi teks berbasis **Apache Cordova** dan **Firebase**.

## Fitur

- 🎤 **Voice Recording** - Rekam suara dan konversi ke teks otomatis
- ⌨️ **Manual Input** - Ketik memo secara manual
- ☁️ **Cloud Storage** - Memo tersimpan di Firebase Firestore
- 🔐 **Authentication** - Login/Signup dengan Firebase Auth
- 📂 **Portfolio** - Kelola link sosial media dan upload sertifikat
- ✏️ **CRUD** - Tambah, edit, hapus memo, link, dan sertifikat

## Technologi

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Framework**: Apache Cordova
- **Backend**: Firebase (Auth, Firestore)
- **Database**: Firestore (NoSQL)
- **Storage**: Base64 encoding di Firestore (tanpa Firebase Storage)

## How to Run

### Development (Live Server)
1. Install [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) di VSCode
2. Buka `www/index.html`
3. Klik kanan → **Open with Live Server**

### Build APK Android
```bash
npm install -g cordova
cordova platform add android
cordova build android
