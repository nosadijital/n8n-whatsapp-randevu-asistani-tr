# n8n WhatsApp AI Randevu Asistanı (Türkçe Başlangıç Şablonu)

Meta **WhatsApp Cloud API**, **n8n** ve **OpenAI** kullanarak gelen hasta/müşteri mesajlarını 7/24 karşılayan, randevu niyetini ayrıştıran ve otomatik yanıt dönen temel başlangıç iş akışı (`workflow.json`).

[Nosa Dijital](https://nosadijital.com/) tarafından klinik, otel, oto servis ve B2B hizmet işletmeleri için açık kaynak başlangıç mimarisi olarak paylaşılmıştır.

---

## Akış Mimarisi

```text
WhatsApp Cloud API (Webhook)
  → Mesaj & Gönderen Ayrıştırma (Code Node)
  → Türkçe AI Randevu Promptu (HTTP / OpenAI Chat Completions)
  → WhatsApp Cloud API Otomatik Yanıt (HTTP Request)
```

## Kurulum Adımları

1. Self-hosted veya cloud **n8n** panelinizde **Workflows → Import from File** menüsünden `workflow.json` dosyasını içe aktarın.
2. **Webhook** düğümünün Production URL'sini Meta Developer Console → WhatsApp → Configuration alanına tanımlayın.
3. `OpenAI Yanıt Üret` ve `WhatsApp Yanıt Gönder` düğümlerindeki `YOUR_OPENAI_API_KEY`, `YOUR_WHATSAPP_PHONE_NUMBER_ID` ve `YOUR_META_ACCESS_TOKEN` değişkenlerini kendi n8n Credentials bilgilerinizle değiştirin.
4. İş akışını **Active** konumuna getirin.

---

## Kurumsal & KVKK Uyumlu Self-Hosted Kurulum

Takvim/CRM entegrasyonu, çok dilli sağlık turizmi akışları, otomatik no-show hatırlatma ve kendi sunucunuzda çalışan KVKK uyumlu mimariler için:

* [Self-Hosted n8n Kurumsal İş Akışı Otomasyonu Kurulumu](https://nosadijital.com/ai-otomasyon/n8n-kurumsal-is-akisi-otomasyon-kurulumu/)
* [Diş Kliniği WhatsApp AI Randevu Botu](https://nosadijital.com/ai-otomasyon/dis-klinigi-whatsapp-yapay-zeka-botu/)
* [Otel & Turizm WhatsApp Rezervasyon Botu](https://nosadijital.com/ai-otomasyon/otel-turizm-whatsapp-rezervasyon-botu/)
* [Lojistik Firmaları İçin AI Navlun & Teklif Otomasyonu](https://nosadijital.com/ai-otomasyon/lojistik-teklif-otomasyonu/)

**Lisans:** MIT — [Nosa Dijital](https://nosadijital.com/)
