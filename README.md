# Corevia Stock Tracker

**A desktop app that tells you when your size is back in stock.** Supports Zara, Bershka, Pull&Bear and Stradivarius product links.

- Watch several products at once and pick the sizes you want
- Runs in the system tray, with a notification and an optional sound
- Check every 30, 45, 60 or 120 seconds
- Save your list and load it later

Built by [Berke Durmuş](https://github.com/Berkedrms) · Python, PySide6. The setup guide below is in Turkish.

---

**Kısa:** Masaüstü stok takibi uygulaması (Zara, Bershka, Pull&Bear, Stradivarius). Kullanıcıların kendi bilgisayarında çalıştırabilecekleri şekilde paketlenmiştir. Tray, çoklu ürün, beden filtresi, sesli alarm, kaydet/yükle özellikleri var.

## Uyarı - Yasal

Bu araç **kişisel kullanım** için hazırlanmıştır. Markaların kullanım koşullarını ihlal eden toplu paylaşım / merkezi servis / ticari kullanım yasal risk taşır. Rehberlik bölümünde önerilen sorumlulukları uygula. (Detay: README altında "Legal" kısmı.)

## Gereksinimler

- Python 3.10+ (tercih: 3.11)
- Windows / macOS / Linux
- İnternet bağlantısı (ürün API'larına erişim için)

## Kurulum (geliştirici / kullanıcı)

1. Repo klonla / zip aç:

   ```bash
   git clone https://github.com/Berkedrms/corevia-stock-tracker.git
   cd corevia-stock-tracker
   ```

2. Virtualenv oluştur (önerilen):

   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/mac
   venv\Scripts\activate      # Windows
   ```

3. Gereksinimleri yükle:

   ```bash
   pip install -r requirements.txt
   ```

4. Uygulamayı çalıştır:

   **Windows - PowerShell:**
   ```powershell
   cd corevia-stock-tracker
   .\venv\Scripts\Activate.ps1
   python stock_tracker.py
   ```
   
   **Windows - CMD:**
   ```cmd
   cd corevia-stock-tracker
   venv\Scripts\activate.bat
   python stock_tracker.py
   ```

## Kullanım

1. URL alanına Zara / Bershka / Pull&Bear / Stradivarius ürün linki yapıştır.
2. "Listeye Ekle" -> etiket ver, beden seç (opsiyonel).
3. Uygulama arka planda tray'de çalışır. Stok gelince bildirim ve (opsiyonel) sesli alarm verir.
4. Kaydet ile products.json dosyasına kaydedip daha sonra Yükle ile tekrar içe aktarabilirsin.

Released under the [MIT License](LICENSE).
