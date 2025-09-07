# Python - Mr. White ile Mentorluk Programı - Modül 5

Bu depo, Mr. White'ın mentorluğunda yürüttüğüm Python öğrenme yolculuğunun beşinci modülünü belgelemektedir. Bu modül, modern yazılım mimarisinin temel taşı olan **Nesne Yönelimli Programlama (Object-Oriented Programming - OOP)** konusuna odaklanmaktadır.

## Modül 5: Nesne Yönelimli Programlama (OOP)

Bu modülün amacı, veri ve o veriyi işleyen fonksiyonları bir araya getiren "nesneler" aracılığıyla programlarımızı modellemeyi öğrenmektir. Prosedürel programlamadan nesne yönelimli paradigmaya geçiş yaparak, daha organize, yeniden kullanılabilir, güvenli ve gerçek dünya problemlerini modellemede çok daha güçlü kodlar yazmayı hedefliyoruz.

### İşlenecek Ana Konular:

*   **OOP Temelleri:**
    *   `class` ve Nesne/Örnek (`object`/`instance`) kavramları.
    *   Yapıcı Metot (`__init__`) ile nesneleri başlatma.
    *   Nitelikler (`attributes`) ile nesnelerin durumunu (veri) saklama.
    *   Metotlar (`methods`) ile nesnelerin davranışlarını (fonksiyon) tanımlama.
    *   Sihirli Metotlar (`__str__` gibi) ile nesnelerin temel davranışlarını özelleştirme.

*   **OOP'nin Dört Temel Taşı:**
    *   **Kalıtım (Inheritance):** Kod mirası yoluyla DRY prensibini uygulama. (`super()`)
    *   **Kapsülleme (Encapsulation):** Veri gizleme ve koruma. (`_` ve `__` ön ekleri)
    *   **Çok Biçimlilik (Polymorphism):** Farklı nesnelerin aynı arayüze farklı yanıtlar vermesi.
    *   **Soyutlama (Abstraction):** Karmaşıklığı gizleyerek basit arayüzler oluşturma.

*   **İleri OOP Kavramları:**
    *   Sınıf Nitelikleri vs. Örnek Nitelikleri.
    *   `@staticmethod` ve `@classmethod` dekoratörleri.
    *   `@property` dekoratörü ile "getter" ve "setter"lar oluşturma.
    *   `@dataclass` ile daha az kodla sınıf yazma.

### Modül Projesi

Bu modülün sonunda, Modül 3'te geliştirdiğimiz **"Basit ATM Arayüzü"** projesini, OOP prensiplerini kullanarak baştan aşağı yeniden tasarlayacağız. `hesap` sözlüğü, kendi `bakiye`'si olan ve kendi `para_cek()` metoduna sahip bir `Hesap` nesnesine dönüşecek.

---

Bu depo, modül boyunca yapılan tüm alıştırmaları, kod denemelerini ve final projesini içerecektir.