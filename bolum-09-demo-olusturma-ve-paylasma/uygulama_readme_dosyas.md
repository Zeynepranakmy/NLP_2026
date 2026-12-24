# Gradio'ya Giriş — 9. Bölüm: Demo Oluşturma ve Paylaşma

Bu uygulama, **SCÜ Şarkışla UBYO Bilişim Sistemleri ve Teknolojileri Bölümü** Doğal Dil İşleme (NLP) dersi kapsamında hazırlanmıştır. Hugging Face LLM Course (9. Bölüm) temel alınarak geliştirilen tüm Gradio arayüz ve entegrasyon uygulamalarını içerir.

## Proje İçeriği

* `main.ipynb`: Gradio ve Hugging Face Transformers kullanılarak geliştirilen tüm uygulamaların bulunduğu Jupyter Notebook dosyası.

### Notebook İçerisindeki Konular ve Uygulamalar

#### 1. İlk Demo Sürümünüzü Oluşturma
* **Temel Gradio Arayüzü:** `gr.Interface` kullanılarak basit bir "Merhaba" selamlama arayüzünün oluşturulması (`launch()`).
* **1.3. Textbox Bileşeninin Özelleştirilmesi:** `gr.Textbox` bileşeninin `label`, `placeholder` ve `lines` parametreleriyle özelleştirilmesi.
* **GPT-2 Modelinin Gradio Arayüzüne Entegre Edilmesi:** `gpt2` ve `ytu-ce-cosmos/turkish-gpt2` modelleriyle metin üretim fonksiyonu (`predict`) oluşturularak `gr.Interface` üzerinden etkileşimli olarak çalıştırılması.

#### 2. Arayüz Sınıfını Anlama
* **2.1. Interface Sınıfının Temel Parametreleri:** `fn`, `inputs` ve `outputs` parametrelerinin kullanımı.
* **2.2. Sesli Basit Bir Örnek:** `gr.Audio` bileşeniyle mikrofondan alınan sesin `np.flipud` kullanılarak tersine çevrilmesi.
* **2.3. Birden Fazla Giriş ve Çıkışı İşleme:** `gr.Dropdown` (nota), `gr.Slider` (oktav) ve `gr.Number` (süre) bileşenlerinden alınan girdilerle sinüs dalgası tabanlı ses sentezi.
* **2.4. Konuşma Tanıma Uygulaması (Whisper & FFmpeg):** `imageio_ffmpeg` ile FFmpeg yapılandırması yapılarak `openai/whisper-tiny` modeli üzerinden Türkçe konuşmanın metne dönüştürülmesi (`transcribe_audio`).

#### 3. Demoları Başkalarıyla Paylaşma
* **Gradio Arayüzünün Özelleştirilmesi (Rick and Morty Sohbet Botu):** `ericzhou/DialoGPT-Medium-Rick_v2` modeli kullanılarak `title`, `description`, `article` ve `examples` parametreleriyle özelleştirilmiş sohbet arayüzü.
* **Geçici Bağlantıyla Paylaşma:** `demo.launch(share=True)` parametresiyle uygulamanın herkese açık geçici bağlantı üzerinden paylaşılması.

#### 4. Gradio ile Çizim Tanıma Uygulaması (Sketch Recognition)
* **Sınıf İsimlerinin ve Modelin Yüklenmesi:** `pytorch_model.bin` dosyasının otomatik indirilmesi ve 100 sınıflı Türkçe `class_names.txt` dosyasının oluşturulması.
* **CNN Modeli ve Ağırlıkların Yüklenmesi:** PyTorch `nn.Sequential` ile Evrişimsel Sinir Ağı (CNN) mimarisinin kurulması ve eğitilmiş ağırlıkların (`load_state_dict`) yüklenmesi.
* **Canlı Çizim Tahmini:** `gr.Sketchpad` ve `gr.Label(num_top_classes=5)` bileşenleriyle `live=True` modunda anlık nesne sınıflandırma.

#### 5. Hugging Face Hub ile Entegrasyonlar
* **Hugging Face Hub'dan Model Yükleme:** `distilbert/distilgpt2` modeliyle hafif metin üretim demosunun oluşturulması.
* **Hugging Face Spaces'ten Demo Yükleme:** `not-lain/background-removal` Space uygulamasının `gr.load(..., src="spaces")` ile doğrudan yüklenmesi (Gradio 6.0 uyumluluğu için `class_id` yaması ile).
* **Hugging Face Spaces Uygulamasını Özelleştirme:** `gradio_client.Client` kullanılarak arka plan kaldırma uygulamasının web kamerası (`sources=["webcam"]`) girişi ve özel başlıkla yeniden tasarlanması.

#### 6. Gelişmiş Interface Özellikleri
* **Verileri Kalıcı Hale Getirmek için State Kullanımı:** `gr.State` ve `gr.Chatbot` bileşenleriyle oturum boyunca sohbet geçmişinin korunması (Gradio 6.0 uyumluluğu için `type` parametresi yaması ile).
* **Yorumlamayı Kullanarak Tahminleri Anlama:** MobileNetV2 modeli ve ImageNet (1000 sınıf) etiketleri kullanılarak görsel sınıflandırma ve en yüksek olasılıklı 3 tahminin (`num_top_classes=3`) gösterilmesi.

#### 7. Gradio Blocks'a Giriş
* **Temel Blocks Kullanımı:** `input_text.change()` olayıyla girilen metnin anlık olarak ters çevrilmesi.
* **Demo Düzenini Özelleştirme:** `gr.Tabs`, `gr.TabItem` ve `gr.Row` bileşenleriyle sekmeli metin çevirme ve görsel yatay çevirme (`np.fliplr`) arayüzü.
* **Olayları ve Durumu Keşfetmek:** `gr.Button` tıklama olayıyla (`button.click`) DistilGPT2 üzerinden metin tamamlama.
* **Çok Adımlı Demolar Oluşturma:** `facebook/wav2vec2-base-960h` (ASR) çıktısının `distilbert-base-uncased-finetuned-sst-2-english` (Duygu Analizi) modeline aktarıldığı iki adımlı model zinciri.
* **Bileşen Özelliklerinin Güncellenmesi:** `gr.Radio` seçimine göre metin kutusunun satır sayısının (`lines`) ve görünürlüğünün (`visible`) dinamik olarak değiştirilmesi.

## Gereksinimler ve Kurulum

Python 3.12 ortamında aşağıdaki kütüphanelerin kurulması önerilir:

```bash
pip install gradio==6.17.3 transformers==4.57.6 huggingface_hub==0.36.2 torch tensorflow numpy pillow requests imageio-ffmpeg
```

## Çalıştırma

1. Terminali veya komut satırını bu klasörün bulunduğu dizinde açın.
2. Jupyter Notebook'u başlatın:
   ```bash
   jupyter notebook main.ipynb
   ```
3. Hücreleri yukarıdan aşağıya doğru **sırasıyla** çalıştırın.

## Notlar
* **Hücre Sıralaması:** Bazı örneklerde aynı değişken adları (`model`, `predict`) kullanıldığından hücrelerin sırasıyla çalıştırılması önerilir.
* **FFmpeg:** Whisper konuşma tanıma hücresi `imageio-ffmpeg` üzerinden FFmpeg yapılandırmasını otomatik olarak yapar.
* **Çizim Tanıma Dosyaları:** `pytorch_model.bin` ve `class_names.txt` dosyaları ilgili hücre çalıştırıldığında çalışma dizinine otomatik indirilir/oluşturulur.
* **İnternet Bağlantısı:** Modellerin ilk indirmesi ve Hugging Face Spaces API çağrıları için aktif internet bağlantısı gereklidir.