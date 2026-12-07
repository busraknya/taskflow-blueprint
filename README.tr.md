🇬🇧 [English](README.md) | 🇹🇷 Türkçe

# TaskFlow Blueprint

**TaskFlow, küçük ekipler için bir görev ve proje yönetimi uygulamasıdır.
Hangi görevlerin gecikebileceğini teslim tarihinden önce gösterir.**

<!-- Ekran görüntüleri: 1–2 görsel veya GIF'i media/ klasörüne ekleyip burada gösterin, örneğin:
<p align="center"><img src="media/board-light.png" width="700" alt="TaskFlow panosu"></p>
-->

Bu repo ürünün kendisi değil, bir **blueprint**'tir (yol haritası). TaskFlow'u
nasıl geliştirdiğimi gösterir: gereksinimler, mimari, kararlar, ML çalışması,
güvenlik tasarımı ve testler.

Ayrıntılı dokümanlar (`docs/` klasörü) İngilizcedir.

## Kod neden burada değil?

TaskFlow ticari bir üründür, bu yüzden kaynak kodu bu repoda yoktur. Kodu
mülakatta canlı olarak gösterebilirim.

## Ürün nedir?

| Bölüm | Ne yapar | Teknoloji |
|---|---|---|
| Web uygulaması | Pano, görevler, yorumlar, ekip ayarları | Next.js, TypeScript, Tailwind CSS |
| REST API | Tüm iş kuralları ve yetki kontrolleri | NestJS, Prisma, PostgreSQL, Redis, BullMQ |
| ML servisi | Her ekip için ayrı bir gecikme riski modeli eğitir, risk tahmin eder | Python, FastAPI, scikit-learn |
| Android uygulaması | Telefonda pano ve görevler, internetsiz çalışır | Kotlin, Jetpack Compose, Room, WorkManager |

Her şey ekibin kendi sunucusunda tek bir komutla başlar (`docker compose up`).

## Mimari

```mermaid
flowchart LR
    Web[Web uygulaması<br/>Next.js] --> API[REST API<br/>NestJS]
    Android[Android uygulaması<br/>Kotlin] --> API
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis<br/>iş kuyruğu)]
    Redis --> ML[ML servisi<br/>FastAPI]
```

Kimin ne yapabileceğine yalnızca backend karar verir. Görev kaydetmek ML
servisini asla beklemez. Ayrıntı: [mimari](docs/diagrams/architecture.md).

## AI ajanlarıyla nasıl çalışıyorum?

<!-- TASLAK: lütfen gözden geçirip kendi cümlelerinizle yazın. -->

AI kodlama ajanlarını (Claude Code) bir eşli programlama ortağı gibi
kullanıyorum. Her karardan ve ürüne giren her satırdan ben sorumluyum.

- **Önce gereksinim.** Bir ajan kodu değiştirmeden önce gereksinimi ve test
  fikrini yazarım.
- **Güvenme, kontrol et.** Ajanın özeti kanıt değildir. Bir değişikliği ancak
  kanıtla kabul ederim: geçen bir test ve yeşil bir CI çalışması.
- **Küçük işler.** Her dalda tek bir problem, böylece her değişiklik kolayca
  incelenir.
- **Açık atıf.** Ajanla yapılan commit'lerde `Co-Authored-By` satırı bulunur.
- **Ajana güncel doküman.** Resmî Prisma agent skill'lerini ekledim, böylece
  ajan güncel Prisma dokümantasyonunu izler.

## Koddan önce tasarım

Ürünü **12 iş akışı** olarak tanımladım. Bunlara bir rol ve yetki modeli, 20
kabul senaryosu ve gerçek kodu gereksinimlerle karşılaştıran bir fark analizi
eşlik ediyor.
→ [docs/requirements](docs/requirements/) · [önemli kararlar](docs/decisions.md)

## ML modeli ve kalite kapısı

- Hazır bir model yok. Her ekip kendi modelini kendi verisiyle eğitir.
- Risk seviyesi ancak model bir **kalite kapısını** geçerse gösterilir: basit
  baseline modelleri doğrulanmış bir farkla geçmeli ve kalibre olmalıdır.
- **9,202 gerçek, herkese açık Jira kaydıyla** test edildi. 5 projede model
  baseline'ları geçti (örneğin PR-AUC 0.88'e karşı 0.80), ama **bu kazanç
  istatistiksel olarak doğrulanmadı**. Bu yüzden kapı tüm modelleri reddetti.
  Bu, kapının çalıştığını kanıtlar. Gerçek bir şirket ekibinde doğruluğu
  kanıtlamaz.

→ [docs/ml](docs/ml/)

## Veri koruma

Kısa ömürlü token'lar ve anında çıkış, backend'de rol kontrolü, workspace
izolasyonu (yabancılar `404` alır), loglarda maskelenmiş e-posta ve token'lar,
ML özelliklerinde serbest metin veya kullanıcı kimliği yok.
→ [docs/security.md](docs/security.md)

## Performans

Yerel k6 yük testi: **20,000 görev, 50 eşzamanlı kullanıcı, p95 50 ms'nin
altında, 0 başarısız istek.** Tek bir dizüstü bilgisayarda ölçüldü; kapasite
garantisi değildir.
→ [docs/performance](docs/performance/k6-results.md)

## Test ve CI

Unit, API uçtan uca (gerçek PostgreSQL ve Redis ile), ML, Android ve yük
testleri. Her push'ta GitHub Actions hepsini çalıştırır. Buna lint, tip
kontrolü, bağımlılık taraması ve health check'lerle tam bir Docker başlatma da
dahildir.
→ [docs/testing.md](docs/testing.md)

## Bilinen sınırlar

- Ürünle birlikte model gelmez. Yeni bir ekip yeterli veri için haftalarca veya
  aylarca bekler. O zamana kadar erken uyarılar, CSV içe aktarma ve etiketli bir
  demo workspace yardımcı olur.
- Gerçek bir şirket ekibinde model doğruluğuna dair henüz kanıt yok.
- Kayıt sırasında e-posta adresleri doğrulanmıyor.
- Henüz tarayıcıda uçtan uca test yok, gerçek bir Android cihazda arayüz testi
  de yok.
- Gerçek e-posta gönderimi, gerçek bir alan adında HTTPS ve yedekten geri
  yükleme tatbikatı henüz canlı bir sunucuda test edilmedi.
- Yük testi tek bir dizüstü bilgisayarda yapıldı.
- Kubernetes değil Docker Compose: otomatik ölçeklenme yok.
- Redis çalışmıyorsa yeni girişler Redis geri gelene kadar bekler (`503`).

## Repo yapısı

```
README.md           İngilizce
README.tr.md        Türkçe
docs/
├── requirements/   12 iş akışı, roller, kabul senaryoları, fark analizi
├── diagrams/       Mimari ve davet akışı
├── ml/             Model kartı, kalite kapısı, Jira doğrulaması
├── performance/    k6 yük testi sonuçları
├── decisions.md    Bedelleriyle birlikte 10 önemli karar
├── security.md     Güvenlik ve veri koruma tasarımı
└── testing.md      Test stratejisi, CI adımları, sonuçlar
samples/            Seçilmiş kod örnekleri (ürünün çekirdeği değil)
media/              Ekran görüntüleri ve demo
```

## Lisans

Tüm hakları saklıdır. Ayrıntılar için [LICENSE](LICENSE).
