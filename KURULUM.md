# Antrenman Programım — iPhone Kurulum ve Yedekleme Rehberi

Bu uygulama artık hem bilgisayarda hem iPhone'da **Ana Ekrana Ekle** özelliğiyle bir uygulama gibi çalışır. Aynı isimli hareketler (örneğin Çarşamba ve Pazar günlerindeki *Leg Extension*, veya Salı ve Cuma günlerindeki *Shoulder Press Machine*) tek bir kg değerini paylaşır; birini değiştirdiğinde diğeri de otomatik güncellenir.

---

## 1. GitHub Pages'e Ücretsiz Yükleme (Tek Seferlik)

iPhone'da Safari'nin ana ekrana tam ekran uygulama ekleyebilmesi için dosyaların `https://` adresinden açılması gerekir. GitHub Pages bunu tamamen ücretsiz sağlar:

1. [github.com](https://github.com) adresine gir ve ücretsiz hesap aç (veya giriş yap).
2. Sağ üstten **+** simgesine tıklayıp **New repository** seç.
3. **Repository name** kısmına `antrenman` yaz, **Public** seçili kalsın ve **Create repository** butonuna bas.
4. Açılan sayfada **"uploading an existing file"** bağlantısına tıkla.
5. `c:\Users\ÖZDEMİR\Desktop\spor` klasöründeki şu dosya ve klasörleri tarayıcıya sürükleyip bırak:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons` klasörü (klasörü doğrudan sürüklediğinde içindeki 3 ikon dosyası yolu korunarak yüklenir)
6. Alttaki **Commit changes** butonuna tıkla.
7. Depo sayfasında üst menüden **Settings** > sol menüden **Pages** bölümüne gir.
8. **Build and deployment > Source** kısmında **Deploy from a branch** seç, **Branch** olarak `main` ve `/ (root)` seçip **Save** butonuna bas.
9. 1–2 dakika bekledikten sonra sayfayı yenile; üstte sitenin adresi görünecektir:
   `https://KULLANICIADIN.github.io/antrenman/`

---

## 2. iPhone'da Ana Ekrana Ekleme

1. Yukarıdaki adresi (`https://KULLANICIADIN.github.io/antrenman/`) iPhone'da **Safari** ile aç.
2. Alt kısımdaki **Paylaş** simgesine (içinden yukarı ok çıkan kare) dokun.
3. Menüden **"Ana Ekrana Ekle"** seçeneğine dokun, ardından sağ üstten **Ekle**'ye bas.
4. Bundan sonra antrenman kayıtların için **her zaman ana ekrandaki bu uygulama simgesini** kullan.

---

## 3. Verilerin Güvenliği ve Yedekleme

- **Veriler nerede tutulur?** Kaldırdığın ağırlıklar GitHub'a gönderilmez; tamamen kendi telefonunun hafızasında (ana ekran uygulamasının kendi depolamasında) saklanır.
- **Çok Önemli:** iOS'ta normal Safari sekmesi ile Ana Ekrana Eklenen uygulamanın hafızası **birbirinden ayrıdır**. Bu yüzden verilerini kaybetmemek ve karışıklık yaşamamak için ağırlıklarını yalnızca ana ekrandaki uygulama simgesinden gir.
- **7 gün kuralı:** Normal Safari siteleri 7 gün açılmazsa verileri temizlenebilir; ancak **Ana Ekrana Eklenen** uygulamalar bu kuraldan muaftır.
- **Veriler hangi durumlarda silinebilir?**
  1. Ana ekrandan uygulama simgesini silersen,
  2. iPhone'da *Ayarlar > Safari > Geçmişi ve Web Sitesi Verilerini Temizle* yaparsan,
  3. Telefon değiştirir veya sıfırlarsan.
- **Kesin Çözüm (Yedekle / Geri Yükle):**
  - Düzenli olarak (örneğin haftada bir veya yeni rekor kırdığında) sağ üstteki **Yedekle** butonuna bas ve çıkan menüden **"Dosyalara Kaydet"** diyerek yedeği **iCloud Drive** içine kaydet.
  - Telefon değiştirirsen veya verin silinirse yeni açtığın uygulamada **Geri Yükle** butonuna basıp kaydettiğin `.json` dosyasını seçmen yeterlidir; tüm kiloların anında geri gelir.
  - İleride GitHub'daki `index.html` dosyasını güncellersen telefondaki mevcut kayıtların **silinmez**.

---

## 4. Ortak Ağırlık Özelliği

Programında birden fazla günde yer alan aynı isimli hareketler otomatik olarak birbirine bağlıdır (örneğin *Shoulder Press Machine*, *Lateral Raise*, *Smith Machine Low Incline Press*, *Chest Fly Machine*, *Triceps Pushdown*, *Overhead Rope Extension*, *Plate Loaded Wide Grip Row*, *Lat Pulldown*, *Cable Curl*, *Hammer Curl*, *Reverse Barbell Curl*, *Leg Extension*, *Seated Leg Curl*). Bir günde kg değerini değiştirdiğinde diğer gündeki aynı hareket de anında güncellenir.
