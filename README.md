# API Stress Test & Network Analysis Tool (Educational Purposes Only)

Bu proje, Python programlama dili ve `requests` modülü kullanılarak, popüler web servislerinin API uç noktalarını (endpoint) ve güvenlik doğrulama (OTP) mekanizmalarını teknik olarak analiz etmek amacıyla geliştirilmiştir.

## ⚠️ YASAL UYARI & SORUMLULUK REDDİ
**Bu yazılım tamamen EĞİTİM AMAÇLI bir çalışmadır.** 1. **Kötüye Kullanım Yasağı:** Bu aracın üçüncü şahıslara yönelik rahatsızlık verme, taciz veya sistemleri engelleme amacıyla kullanılması kesinlikle yasaktır ve etik dışıdır.
2. **Sorumluluk:** Bu yazılımın kullanımından doğabilecek tüm yasal, hukuki ve cezai sorumluluk doğrudan kullanıcıya aittir. Geliştirici, yazılımın yanlış kullanımından sorumlu tutulamaz.
3. **Amacı:** Bu proje, siber güvenlik araştırmacıları için "Rate Limiting" (Hız Sınırlama) ve "API Endpoint Security" konularını anlamak adına bir örnek teşkil eder.

---

## 🛠️ Teknik Özellikler ve Analiz Konuları
Bu çalışma sırasında aşağıdaki yazılım prensipleri uygulanmıştır:

* **API Entegrasyon Analizi:** Farklı kurumsal servislerin JSON ve form verisi tabanlı `POST` istek yapıları incelenmiştir.
* **Asenkron İşlem Yönetimi:** `ThreadPoolExecutor` kullanılarak Python'da I/O tabanlı görevlerin eşzamanlı (parallel) yürütülmesi simüle edilmiştir.
* **Hata Yakalama (Exception Handling):** Ağ bağlantı hataları ve geçersiz API yanıtlarının (`try-except`) dinamik olarak yönetilmesi sağlanmıştır.
* **Dinamik Nesne Denetimi:** `dir()` ve `getattr()` fonksiyonları ile sınıf içerisindeki metodların dinamik olarak listelenmesi ve çağrılması (Reflective Programming) uygulanmıştır.

## 🚀 Kurulum ve Çalıştırma

1.  **Depoyu Klonlayın:**
    ```bash
    git clone [https://github.com/kullaniciadin/proje-adin.git](https://github.com/kullaniciadin/proje-adin.git)
    cd proje-adin
    ```

2.  **Bağımlılıkları Yükleyin:**
    ```bash
    pip install -r requirements.txt
    # veya manuel olarak:
    pip install requests colorama
    ```

3.  **Çalıştırın:**
    ```bash
    python U.py
    ```

## 📋 Gereksinimler
- Python 3.8 veya üzeri
- `requests` (HTTP istekleri için)
- `colorama` (Terminal çıktı renklendirme için)

## ⚖️ Lisans
Bu proje **MIT Lisansı** ile lisanslanmıştır. Sadece eğitim ve araştırma projelerinde kaynak gösterilerek kullanılabilir.
