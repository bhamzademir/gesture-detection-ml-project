# ML Project · E01–E02

Video işleme ve kare bazında etiketleme için `midterm_submission_sheet.ipynb` dosyasını kullanın.

- `hamza_data/` Hamza’nın kare verilerini ve ELAN dışa aktarımlarını içerir. Kaynak videolar `videos/` klasöründedir.
- `ahad_data/` Ahad’ın videolarını, ELAN dışa aktarımlarını ve MediaPipe ile çıkarılan kare verilerini içerir.
- `begum_data/` Begüm’ün videolarını, ELAN dışa aktarımlarını ve etiketli kare verilerini içerir.

## Notebook'u çalıştırma

Jupyter’i proje klasöründen başlatın. İlk içe aktarma hücresini, E01’deki fonksiyon tanımlarını ve ekip verilerini yükleyen hücreyi çalıştırın. Ardından E02 hücrelerini çalıştırın. Dersin örnek video hücreleri için `demo_data/` klasörü gerekir. E01, mevcut CSV’lerdeki kare zamanlarını kullanır ve etiketleri ELAN dosyalarından uygular.

ELAN dışa aktarımına jest aralıklarını ekleyin. Notebook, ders örneğindeki gibi başlangıç ve bitiş zamanlarını aralığa dahil eder ve diğer kareleri `idle` olarak etiketler.
