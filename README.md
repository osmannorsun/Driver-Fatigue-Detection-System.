Real-Time Driver Drowsiness Detection using YOLOv5

🚗 Sürücü Yorgunluk Tespit Sistemi

Bu proje, Python, YOLOv5, OpenCV ve Flask kullanılarak geliştirilmiş gerçek zamanlı bir sürücü yorgunluk tespit sistemidir.
Sistem, web kamerası üzerinden sürücüyü izleyerek derin öğrenme modeli ile göz durumunu analiz eder ve yorgunluk belirtilerini tespit eder.
Sürücünün gözleri belirli bir süre kapalı kaldığında sistem sesli uyarı vererek olası kazaların önlenmesine yardımcı olur.

🧠 Proje Genel Bakış

Sürücü yorgunluğu, trafik kazalarının önemli nedenlerinden biridir.
Bu proje, bilgisayarlı görü ve derin öğrenme tekniklerini kullanarak sürücü yorgunluğunu gerçek zamanlı olarak tespit etmeyi amaçlamaktadır.

Uygulama, web kamerasından gelen görüntüleri işler, eğitilmiş YOLOv5 nesne tespit modeli ile göz durumunu analiz eder ve gerektiğinde görsel ve sesli uyarılar oluşturur.

⚙️ Kullanılan Teknolojiler

Python

Flask

OpenCV

PyTorch

YOLOv5

NumPy

🚀 Temel Özellikler

✔ Gerçek zamanlı sürücü izleme
✔ YOLOv5 tabanlı göz durumu tespiti
✔ Otomatik yorgunluk algılama
✔ Gözler kapalı kaldığında sesli uyarı sistemi
✔ Flask ile geliştirilmiş web tabanlı canlı video arayüzü
✔ Tespit edilen yorgunluk durumları için uyarı sayacı

🖥️ Sistem Çalışma Mantığı

1️⃣ Web kamerası gerçek zamanlı görüntü alır
2️⃣ Her görüntü karesi YOLOv5 modeli ile analiz edilir
3️⃣ Model göz durumunu tespit eder (açık / kapalı)
4️⃣ Eğer gözler 3 saniyeden fazla kapalı kalırsa sistem:

Ekranda uyarı mesajı gösterir

Sesli uyarı (bip) verir

Uyarı sayacını artırır

📂 Proje Yapısı
project/
│
├── app.py
├── best.pt
├── templates/
│   └── index.html
├── dataset/
├── yolov5/
├── requirements.txt
└── README.md
▶️ Kurulum

Projeyi klonlayın:

git clone https://github.com/osmannorsun/Driver-Fatigue-Detection-System.git

Gerekli kütüphaneleri yükleyin:

pip install -r requirements.txt

Uygulamayı çalıştırın:

python app.py

Tarayıcıdan açın:

http://127.0.0.1:5000

📌 Olası Kullanım Alanları

Sürücü güvenlik sistemleri

Akıllı araç teknolojileri

Filo takip sistemleri

Ulaşım güvenliği araştırmaları


