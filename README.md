# Hedef tabanlı robot süpürge ajanı

Robot en yakın kirli odayı genişlik öncelikli aramayla (BFS) bulur. Her hareketin maliyeti aynı olduğu için seçtiği odaya en kısa yoldan gider. Tüm odalar temizlendiğinde durur. Bu yöntem toplam temizlik rotasının en kısa olmasını garanti etmez.

## Çalıştırma

Python 3 ve Tkinter gerekir. Proje klasöründe aşağıdaki komutu çalıştırın. Windows’ta [BASLAT.bat](BASLAT.bat) dosyasını da açabilirsiniz.

```bash
python robot_supurge.py
```

İlk deneme için 12 oda ve 42 tohum değerini seçip **Yeni ortam** düğmesine basın. **Tek adım** ile kararları izleyebilir veya **Başlat** ile simülasyonu tamamlayabilirsiniz.

## Testler

```bash
python -m unittest -v test_robot.py
```

[Proje açıklaması](PROJE_ACIKLAMASI.md) · [Kullanım kılavuzu](ONCE_BENI_OKU.txt) · [Örnek kayıt](ornek_kayit.json) · [Sunum](Robot_Supurge_Sunum.pptx)
