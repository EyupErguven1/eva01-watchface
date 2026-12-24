# EVA-01 / NERV Cockpit Watch Face (Wear OS)

![EVA-01 Watch Face Preview](pictures/preview.png)

**Evangelion Unit-01** ve **NERV** kokpit arayüzünden esinlenilerek **Watch Face Studio (WFS)** ile tasarlanmış, **Samsung Galaxy Watch6 Classic** ve diğer **Wear OS** saatlerle uyumlu özel saat kadranı.

> **Not:** Bu proje hayran yapımıdır (*fan-made / non-commercial*). Neon Genesis Evangelion, NERV ve karakter görsellerinin tüm hakları ilgili sahiplerine aittir.

---

## ✨ Özellikler

- **Tipografi & Düzen:** Orijinal tarza yakın **Matisse** fontu, büyük `HH:MM` ana saat, sağ alt köşede turuncu (`#FF6600`) saniye (`SS`) göstergesi ve her saniye yanıp sönen `:` ayırıcısı.
- **Dinamik A.T. Field Efekti:** Saatin üzerindeki neon yeşil çizgi ve `活動限界` etiketi, sinüs dalgalı opaklık (`50 + sin([SEC_MSEC] * 3.14) * 40`) ile 2 saniyede bir yumuşakça nefes alır.
- **Akıllı Bildirim Rozeti:** Okunmamış bildirim olduğunda (`[UNREAD_NOTIF] > 0`) bildirim noktası ve sayacı otomatik olarak belirir, bildirim yokken gizlenir.
- **Always-On Display (AOD):** AMOLED ekranlar ve pil ömrü için sadeleştirilmiş, düşük OPR değerine sahip uyku modu.
- **Dokunmatik Kısayollar:**
  - **Shinji:** Müzik
  - **EVA-01:** Ayarlar
  - **Pil Kutusu:** Batarya durumu
  - **Adım Sayar:** Samsung Health

---

## 🛠️ Kurulum

1. Bu repodaki **`.wfs`** dosyasını indirin.
2. Bilgisayarınızda **Watch Face Studio (WFS)** uygulamasını açın.
3. **Open Project** diyerek indirdiğiniz `.wfs` dosyasını seçin.
4. Saatinizde **Geliştirici Seçenekleri > Kablosuz Hata Ayıklama** modunu açın.
5. WFS'de sağ üstteki **`Run on Device`** butonuna basıp kadranı saatinize gönderin.

---

## 📁 Dosya Yapısı

- `eva.wfs` – Watch Face Studio kaynak proje dosyası
- `preview.png` – Kadran önizleme görseli

---

## 🤝 Katkı & Lisans

Kişisel kullanım, düzenleme ve geliştirme için özgürce fork'layabilirsiniz.
