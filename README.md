# Hamming Code Simulator

BLM230 Bilgisayar Mimarisi dersi için Python ve CustomTkinter ile geliştirilen Hamming kodu simülatörü.

## Özellikler

- 8, 16 ve 32 bit veri için Hamming kodu üretme.
- Veri ve parite bitlerini görselleştirme.
- Tek bitlik hata oluşturma, tespit etme ve düzeltme.

## Çalıştırma

Python 3 ve Tkinter gerekir. Mevcut Tcl/Tk yolları Windows için ayarlanmıştır.

```bash
pip install -r requirements.txt
python BLM230_Hamming_Test.py
```

## Kullanım

Bit uzunluğunu seçin, ikili veriyi girin ve kodu oluşturun. Ardından hata konumunu seçip **Hata Enjekte Et ve Düzelt** düğmesine basın.

Çoklu bit hataları için güvenilir tespit veya düzeltme sağlamaz.

