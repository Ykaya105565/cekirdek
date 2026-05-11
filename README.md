# Çekirdek

Bilim tabanlı alışkanlık takibi. Tek HTML dosyası — build yok, npm yok.

## GitHub Pages'e Yükleme (5 dakika)

### 1. Yeni repo oluştur

[github.com/new](https://github.com/new) → ad: `cekirdek` → **Public** seç → **Create repository**

### 2. Dosyaları yükle

Repo sayfasında **"uploading an existing file"** linkine tıkla. Şu 4 dosyayı sürükle bırak:

- `index.html`
- `manifest.json`
- `sw.js`
- `icon.svg`

**Commit changes** bas.

### 3. Pages'i aç

**Settings** sekmesi → sol menüden **Pages** → **Source** altında **Deploy from a branch** seç → **Branch**: `main`, klasör: `/ (root)` → **Save**

1-2 dakika bekle. URL şu olacak:

```
https://KULLANICI_ADIN.github.io/cekirdek/
```

### 4. Telefonda kur

Telefonda **Chrome** ile o URL'i aç → sağ üst (⋮) → **"Ana ekrana ekle"** veya **"Uygulamayı yükle"**.

iPhone'da Safari'de paylaş ikonu → **"Ana Ekrana Ekle"**.

Artık ana ekrandaki ikondan tam ekran uygulama gibi açılır, internet olmasa bile çalışır (service worker önbelleğe aldı).

## Güncelleme

`index.html` dosyasını GitHub'da düzenle (kalem ikonuyla) → commit. 1-2 dakikada canlıya geçer. Telefondaki uygulama bir sonraki açılışta yeni sürümü çeker.

## Veri taşıma

Veri her cihazda ayrı saklanır (tarayıcı localStorage). Cihazlar arası geçiş için:

- Ayarlar → **JSON olarak dışa aktar**
- Diğer cihazda → Ayarlar → **JSON'dan içe aktar**

## AI Koç

Ayarlar → **AI Koç** bölümüne [console.anthropic.com](https://console.anthropic.com/settings/keys)'tan aldığın API anahtarını yapıştır → Kaydet. Sağ üstteki ✨ butonu ile Claude'a danış.

API anahtarı sadece senin tarayıcında saklanır.
