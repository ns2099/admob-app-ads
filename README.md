# Ultimate Player Match – AdMob app-ads.txt

Bu repo sadece AdMob **app-ads.txt** doğrulaması (iOS & Android) için kullanılır.

## Kurulum (tek seferlik)

1. **GitHub’da yeni repo oluştur**
   - https://github.com/new
   - Repository name: `admob-app-ads` (veya `ultimate-player-match-dev` vb.)
   - Public, **README ekleme** (boş repo)
   - Create repository

2. **Bu klasörü yeni repo ile eşleştir ve push et**
   - Terminalde bu klasörde (`admob-app-ads`) çalıştır:

   ```bash
   cd admob-app-ads
   git init
   git add .
   git commit -m "Add app-ads.txt for AdMob verification"
   git branch -M main
   git remote add origin https://github.com/ns2099/ADMOB-REPO-ADINI-YAZ.git
   git push -u origin main
   ```
   - `ADMOB-REPO-ADINI-YAZ` yerine oluşturduğun repo adını yaz (örn. `admob-app-ads`).

3. **GitHub Pages’i aç**
   - Repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, Folder: **/ (root)** → **Save**

4. **Geliştirici web sitesi URL’i**
   - Örnek: `https://ns2099.github.io/admob-app-ads`
   - Bu URL’i **Google Play Console** → Ultimate Player Match (Android) → Mağaza listesi → **Geliştirici web sitesi** alanına yaz.
   - **AdMob** → Uygulama → app-ads.txt → **Verify / Crawl** tıkla.

## Dosyalar

- `app-ads.txt` – IAB Tech Lab formatında AdMob satırı
- `index.html` – Geliştirici sayfası
- `.nojekyll` – GitHub Pages’in dosyaları doğru sunması için
