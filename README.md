
# 🚀 mcp-101-tr | Model Context Protocol Türkçe Rehberi

Yapay zeka modellerini kapalı kutularından çıkarıp gerçek dünyayla konuşturan teknolojiye hoş geldiniz. 

**Model Context Protocol (MCP)**, Anthropic tarafından duyurulan ve LLM'lerin (Claude, GPT vb.) yerel dosyalara, veritabanlarına, dış API'lere ve yazılım araçlarına standart, güvenli bir şekilde bağlanmasını sağlayan açık kaynaklı bir protokoldür. 

Bu depo, MCP'nin temel mantığını kavramanız ve kendi sistemlerinizi yapay zeka ile entegre etmeniz için sıfırdan ileri seviyeye doğru tasarlanmış bir eğitim rehberidir.

---

## 🎯 Bu Repoda Neler Öğreneceksiniz?

Yapay zekanın sizin adınıza terminal komutları çalıştırması, veritabanınızı sorgulaması veya sensör verilerini okuması için gereken mimariyi adım adım inşa edeceğiz.

### 🗂️ Eğitim Müfredatı

*   **[01-temeller](./01-temeller):** MCP nedir? İstemci (Client) ve Sunucu (Server) mimarisi nasıl çalışır? stdio ve SSE protokollerinin farkları nelerdir?
*   **[02-ilk-sunucu](./02-ilk-sunucu):** Python ile "Hello World" seviyesinde ilk MCP sunucunuzu ayağa kaldırma ve test etme.
*   **[03-araclar-tools](./03-araclar-tools):** Yapay zekaya dış dünyadan veri çektirme (Örn: Hava durumu API'si entegrasyonu).
*   **[04-kaynaklar-resources](./04-kaynaklar-resources):** LLM'e yerel veritabanı (SQLite) veya doküman okutma.
*   **[05-gercek-dunya](./05-gercek-dunya):** İleri seviye kullanım senaryoları (Log analizi, otonom sistem entegrasyonları).

---

## ⚙️ Kurulum ve Ön Koşullar

Bu rehberdeki örnekler **Python** üzerinden ilerlemektedir. Repodaki kodları kendi ortamınızda çalıştırmak için:

1. Sisteminizde `Python 3.10+` yüklü olmalıdır.
2. Repoyu bilgisayarınıza klonlayın:
   ```bash
   git clone [https://github.com/KULLANICI_ADINIZ/mcp-101-tr.git](https://github.com/KULLANICI_ADINIZ/mcp-101-tr.git)
   cd mcp-101-tr

```

3. Gerekli bağımlılıkları yüklemek için her klasörün içindeki özel `README.md` talimatlarını takip edin.
4. MCP sunucularınızı test etmek için **Claude Desktop** veya **Cursor / Windsurf** gibi MCP destekli bir istemciye sahip olmanız önerilir.

---

## 🤝 Katkıda Bulunma

Bu repo, Türkçe açık kaynak ekosistemini büyütmek amacıyla oluşturulmuştur. Hata düzeltmeleri, yeni örnek projeler veya dokümantasyon iyileştirmeleri için **Pull Request (PR)** göndermekten çekinmeyin.

1. Repoyu Fork'layın
2. Kendi branch'inizi oluşturun (`git checkout -b feature/YeniÖzellik`)
3. Değişikliklerinizi commit'leyin (`git commit -m 'Yeni özellik eklendi'`)
4. Branch'inizi push'layın (`git push origin feature/YeniÖzellik`)
5. Pull Request açın

---

*Geleceği inşa edenlere...* 🛠️

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<a href="https://github.com/ARAT-DYNAMICS">
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING%20%26%20OPEN%20SOURCE-0B1F3A?style=for-the-badge" alt="Arat Dynamics" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-163A5F?style=for-the-badge" alt="Project focus: SİSTEM TASARIMI" />
<img src="https://img.shields.io/badge/OPEN%20SOURCE-ARAT%20DYNAMICS-8B6F47?style=for-the-badge" alt="Open source by Arat Dynamics" />

<br/><br/>

<sub><strong>BUILDING WHAT COMES NEXT</strong></sub><br/>
<sub>Designed &amp; engineered by</sub><br/>
<a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a>
&nbsp;&middot;&nbsp;
<strong>Bahattin Yunus ÇETİN</strong>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
