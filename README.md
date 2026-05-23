#  8086 Snake Game (Yılan Oyunu)

Bu proje, **Intel 8086 mikroişlemcisi** kullanılarak **Assembly dili** ile geliştirilmiş klasik bir **Snake Game (Yılan Oyunu)** uygulamasıdır. Sistem, **Proteus simülasyonu** üzerinde çalışmakta olup oyun çıktıları hem **8x8 LED Dot Matrix** hem de **LM016L 16x2 LCD ekran** üzerinden görüntülenmektedir.

Proje; mikroişlemci tabanlı sistemlerde **donanım–yazılım entegrasyonu**, **düşük seviyeli programlama**, **I/O kontrolü** ve **gerçek zamanlı görüntüleme tekniklerini** uygulamalı olarak göstermeyi amaçlamaktadır.

---

#  Projenin Amacı

Bu çalışmanın temel hedefleri şunlardır:

- Intel 8086 mikroişlemcisi ile etkileşimli bir oyun sistemi geliştirmek
- Yılan hareketlerini fiziksel yön butonları ile kontrol etmek
- Oyun skorunu gerçek zamanlı olarak LCD ekran üzerinde göstermek
- LED Dot Matrix kullanarak dinamik grafiksel görüntüleme yapmak
- 8255A PPI üzerinden çevre birimlerini kontrol etmek
- Mikroişlemci tabanlı sistem mimarisini uygulamalı olarak göstermek

---

#  Sistem Özeti

Oyun sistemi aşağıdaki temel bileşenlerden oluşmaktadır:

- Intel 8086 Mikroişlemci
- 8255A Programmable Peripheral Interface (PPI)
- 74LS373 Address Latch
- 8x8 LED Dot Matrix Display
- LM016L 16x2 LCD
- Yön Butonları (UP, DOWN, LEFT, RIGHT)

Sistem, **Memory-Mapped I/O** mimarisi kullanılarak tasarlanmıştır.

---

#  Sistem Görselleri

##  Oyun Çalışma Durumu

Aşağıdaki görüntülerde oyunun çalışma anı, skor güncellemesi ve oyun sonu durumu görülmektedir.

<img width="1115" height="431" alt="Ekran görüntüsü 2026-05-23 203750" src="https://github.com/user-attachments/assets/b6e06738-12c8-4f57-92c1-d4e9a4757206" />



---

##  Donanım Mimarisi

Aşağıdaki şema; 8086 mikroişlemci, 8255 PPI, LCD ekran, LED Dot Matrix ve kontrol butonlarının bağlantı yapısını göstermektedir.

<img width="1226" height="328" alt="Ekran görüntüsü 2026-05-23 203733" src="https://github.com/user-attachments/assets/d09508a3-36d3-48d8-9dd8-e152557179f1" />



---

#  Sistem Mimarisi

##  8255A Port Yapılandırması (Mode 0)

### Port A (PA0 – PA7)

- LCD veri hatları (D0–D7)
- LED Dot Matrix satır kontrolü

### Port B (PB0 – PB7)

- LED Dot Matrix sütun kontrolü

### Port C

| Pin | Görev |
|---|---|
| PC0 – PC3 | Yön butonları |
| PC4 | LCD RS |
| PC5 | LCD Enable |

8255A, **Mode 0 (Simple I/O)** modunda çalıştırılmıştır.

---

#  Oyun Mekaniği

##  Başlatma

- Oyun başlangıcında yılan uzunluğu `3` olarak ayarlanır
- LCD ekranda başlangıç skoru görüntülenir

---

##  Giriş Okuma (Polling)

- Yön butonları sürekli olarak taranır
- Kullanıcı girişine göre yılanın yönü güncellenir

---

##  Görüntüleme Sistemi

- LED Dot Matrix, **multiplexing** yöntemi ile sürülmektedir
- Yılan ve yem bilgileri gerçek zamanlı olarak güncellenmektedir
- LCD ekran skor bilgisini sürekli göstermektedir

---

##  Oyun Kuralları

- Yemler dinamik olarak oluşturulur
- Yılan yem yedikçe uzar
- Skor gerçek zamanlı olarak artırılır
- Kenar geçişleri (wall wrapping) desteklenmektedir
- Yılan kendi gövdesine çarptığında oyun sona erer

---

##  Game Over Durumu

Oyun sonlandığında:

- LCD ekranda **"GAME OVER"** mesajı gösterilir
- LED Dot Matrix yanıp sönerek görsel geri bildirim verir

---

#  Kullanılan Donanımlar

| Donanım | Açıklama |
|---|---|
| Intel 8086 | Ana işlemci |
| 8255A PPI | Çevre birimi kontrolü |
| 74LS373 | Adres latch |
| 8x8 LED Matrix | Grafiksel görüntüleme |
| LM016L LCD | Skor ve durum bilgisi |
| Push Buttons | Kullanıcı girişleri |

---

#  Kullanılan Yazılımlar

- **8086 Assembly Language**
- **EMU8086**
- **Proteus Design Suite**

---

# 📂 Proje Yapısı

```bash
├── src/
│   ├── ramversion22.bin
│   ├── snake_game.asm
│   └── VERSION4exe.exe
│
├── simulation/
│   └── New Project.pdsprj
│
├── docs/
│   └── Mikroişlemci Rapor 3.pdf
│
├── images/
│   ├── Bütünleşik Başlangıç ve Doğrulama Modeli.png
│   ├── RAM ve ROM Kullanılan Modüler Mimari.png
│   └── Simülasyon Ortamındaki Görselleri.png
│
└── README.md
```

---

#  Proje Versiyonları

##  Versiyon 1 — Temel Simülasyon

Bu versiyonda:

- Harici RAM/ROM kullanılmamıştır
- Sistem Proteus’un dahili belleği ile çalışmaktadır
- Amaç:
  - LCD kontrolü
  - LED Matrix sürme
  - Buton okuma
  - I/O doğrulama

Bu yapı daha çok eğitim ve temel donanım testi amacıyla hazırlanmıştır.

---

##  Versiyon 2 — Genişletilmiş Mimari

Bu versiyonda:

- Harici RAM & ROM kullanılmıştır
- Daha gerçekçi bir mikroişlemci sistemi oluşturulmuştur
- Tam adres çözümleme yapısı uygulanmıştır
- SBC (Single Board Computer) mimarisi hedeflenmiştir

---

#  Çalışma Prensibi

Sistem sürekli çalışan bir oyun döngüsü kullanmaktadır:

1. Kullanıcı girişlerini oku
2. Yılan yönünü güncelle
3. Çarpışma kontrolü yap
4. Yem durumunu kontrol et
5. LED Matrix görüntüsünü güncelle
6. LCD skor bilgisini güncelle
7. Oyun sonu durumunu kontrol et

---

#  Simülasyon Notları

- Proje tamamen eğitim ve akademik amaçlı geliştirilmiştir
- Proteus simülasyon dosyaları repo içerisinde bulunmaktadır
- Assembly kodları EMU8086 üzerinde test edilmiştir
- Sistem düşük seviyeli donanım kontrolü mantığıyla geliştirilmiştir

---

#  Geliştirici

Bu proje;

- 8086 Mikroişlemciler
- Assembly Programlama
- Donanım–Yazılım Entegrasyonu
- Mikroişlemci Sistem Tasarımı

konularını uygulamalı olarak göstermek amacıyla geliştirilmiştir.
