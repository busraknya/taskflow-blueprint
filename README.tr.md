🇬🇧 [English](README.md) | 🇹🇷 Türkçe

# TaskFlow Blueprint

**TaskFlow, küçük ekipler için bir görev ve proje yönetimi uygulamasıdır.
Hangi görevlerin gecikebileceğini teslim tarihinden önce gösterir.**

<p align="center"><img src="media/board.png" width="760" alt="Gecikme riski etiketleriyle TaskFlow panosu"></p>

**Canlı demo:** https://136.116.42.190.sslip.io (Owner, Member veya Viewer
olarak tek tıkla giriş; üretilmiş demo verisi, her gece sıfırlanır) ·
Diğer ekran görüntüleri: [media](media/)

**2 dakikalık tur:**

https://github.com/user-attachments/assets/1ac439fb-5bd1-436e-8c84-8f7cc34b7c02

Bu repo ürünün kendisi değil, bir **blueprint**'tir (yol haritası). TaskFlow'u
nasıl geliştirdiğimi gösterir: gereksinimler, mimari, kararlar, ML çalışması,
güvenlik tasarımı ve testler.

Ayrıntılı dokümanlar (`docs/` klasörü) İngilizcedir.

## Kod neden burada değil?

TaskFlow'un kaynak kodunu bir pazar yerinde satmayı planlıyorum, bu yüzden kod
bu repoda yok. Ürünün
çekirdeği olmayan birkaç dosya [samples](samples/) klasöründe.

## Ürün nedir?

| Bölüm | Ne yapar | Teknoloji |
|---|---|---|
| Web uygulaması | Pano, görevler, yorumlar, ekip ayarları, CSV içe ve dışa aktarma | Next.js, TypeScript, Tailwind CSS |
| REST API | Tüm iş kuralları ve yetki kontrolleri | NestJS, Prisma, PostgreSQL, Valkey (Redis uyumlu), BullMQ |
| ML servisi | Her ekip için ayrı bir gecikme riski modeli eğitir, risk tahmin eder | Python, FastAPI, scikit-learn |
| Android uygulaması | Telefonda pano ve görevler, internetsiz çalışır | Kotlin, Jetpack Compose, Room, WorkManager |

Ayar dosyası (`.env`) doldurulduktan sonra her şey ekibin kendi sunucusunda tek
bir komutla başlar (`docker compose up`).

## Mimari

```mermaid
flowchart LR
    Web[Web uygulaması<br/>Next.js] --> Proxy[Caddy<br/>HTTPS]
    Android[Android uygulaması<br/>Kotlin] --> Proxy
    Proxy --> API[REST API<br/>NestJS]
    API --> DB[(PostgreSQL)]
    API --> Queue[(Valkey<br/>iş kuyruğu)]
    Queue --> Jobs[Arka plan işleri<br/>API içinde]
    Jobs --> ML[ML servisi<br/>FastAPI]
```

Kimin ne yapabileceğine yalnızca backend karar verir. Görev kaydetmek ML
servisini asla beklemez: risk bir arka plan işiyle hesaplanır. Ayrıntı:
[mimari](docs/diagrams/architecture.md).

## AI kodlama ajanlarını nasıl kullanıyorum?

TaskFlow'u bir AI kodlama ajanıyla (Claude Code) geliştiriyorum. Onunla şöyle
çalışıyorum:

- **Planı ben yaparım, ayrıntıda ajan yardım eder.** Genel hatlarıyla
  gereksinimleri belirleyip proje yapısını ben ortaya çıkarırım. Ayrıntılı
  analizi ajanla birlikte yaparım. Kod bu belgelere göre yazılır ve test edilir.
- **Notlar bağlamı korur.** Gereksinimlerden ayrı bir plan ve durum dosyası
  var: neler yaptık, sorunları nasıl çözdük, planın neresindeyiz ve neler
  açık. Her oturumun başında onu okurum, ajan da okur.
- **Çıktıya körü körüne güvenmem.** Bir değişikliği ancak testler geçince ve
  CI yeşil olunca kabul ederim. Önemli testlerde kodu bilerek bozup testin
  gerçekten kırıldığını kontrol ederim.
- **Projenin bütününü takip ederim.** Yapısını ve sürecini izlerim. Böylece
  neye ihtiyaç olduğunu görüp ajanla birlikte çözebilirim.

## Gereksinimler ve fark analizi

Genel gereksinimleri ve proje yapısını ben belirledim. İlk sürümden sonra
ayrıntılı analizi ajanla birlikte yaptık: **12 iş akışı**, bir rol ve yetki
modeli ve 23 kabul senaryosu. Fark analizi o günkü kodu gereksinimlerle
karşılaştırdı; sonraki değişiklikler bu belgelere göre yapıldı.
→ [docs/requirements](docs/requirements/) · [önemli kararlar](docs/decisions.md)

## ML modeli ve kalite kapısı

<p align="center"><img src="media/delay-risk-model.png" width="640" alt="Workspace'in kendi gecikme riski modeli: veri hazırlığı ve değerlendirme"></p>

- Hazır bir model yok. Her ekip kendi modelini kendi verisiyle eğitir.
- Risk seviyesi ancak model bir **kalite kapısını** geçerse gösterilir: basit
  baseline modelleri doğrulanmış bir farkla geçmeli ve kalibre olmalıdır.
- **9,202 gerçek, herkese açık Jira kaydıyla** test edildi. 5 projede model
  baseline'ları geçti (örneğin PR-AUC 0.88'e karşı 0.80), ama **bu kazanç
  istatistiksel olarak doğrulanmadı ya da kalibrasyon kontrolü geçilemedi**. Bu
  yüzden kapı tüm modelleri reddetti. Bu sonuç, gerçek bir şirket ekibinde
  doğruluğu kanıtlamaz.
- Canlı demoda aktif bir model var, çünkü üretilmiş geçmişin içine gerçekçi
  gecikme kalıpları yerleştirildi. Bu, pipeline'ın çalıştığını gösterir; gerçek
  doğruluğu değil.

→ [docs/ml](docs/ml/)

## Ekip ve hesabın yaşam döngüsü

Bir ürün son gün de çalışmalı. Owner workspace'i devredebilir ya da silebilir;
her üye ayrılabilir. Her kullanıcı hesabını silebilir: ad ve e-posta silinir,
yorumlar "Deleted user" adıyla kalır. Görevler CSV olarak dışa aktarılıp başka
bir TaskFlow'a yüklenebilir.
→ [roller](docs/requirements/roles-and-permissions.md) · [karar 11 ve 12](docs/decisions.md)

## Veri koruma

Kısa ömürlü token'lar ve anında çıkış, backend'de rol kontrolü, workspace
izolasyonu (yabancılar `404` alır), yeni bir sunucuda ilk hesap için tek
kullanımlık kurulum kodu, loglarda maskelenmiş e-posta ve token'lar, ML
özelliklerinde serbest metin veya kullanıcı kimliği yok.
→ [docs/security.md](docs/security.md)

## Veri kalitesi

On SQL kontrolü, ürünün kurallarını bozan verileri arar; örneğin projesinin
workspace'i dışında kalmış bir görev ya da şu anki hali olay geçmişinden
farklı olan bir görev. Her kontrol bir kuralı bozan satırları döndürür ve
kontroller salt okunur bir transaction içinde çalışır (`npm run db:check`).
İki kontrol gerçek hata buldu; ikisi de düzeltildi. → [samples/sql](samples/sql/)

## Performans

Yerel k6 yük testi: **20,000 görev, 50 eşzamanlı kullanıcı, p95 50 ms'nin
altında, 0 başarısız istek.** Tek bir dizüstü bilgisayarda ölçüldü; kapasite
garantisi değildir.
→ [docs/performance](docs/performance/k6-results.md)

## Test ve CI

Unit, API uçtan uca (gerçek PostgreSQL ve Valkey ile), tarayıcı, ML, Android
ve yük testleri, bir workspace izolasyon testi ve SQL veri kontrolleri.
Tarayıcı testleri (Playwright) 11 ana kullanıcı akışını gerçek bir tarayıcıda
tıklayarak dener; davet ve şifre sıfırlama e-postalarını bir test gelen
kutusundan okur. GitHub Actions, elle çalıştırdığım yük
testi dışında bunları her pull request'te ve `main`'e her push'ta çalıştırır. Buna lint, tip
kontrolü, bağımlılık taraması ve health check'lerle tam bir Docker başlatma da
dahildir; tarayıcı testleri bu kurulumun üzerinde çalışır.
→ [docs/testing.md](docs/testing.md)

## Bilinen sınırlar

- Ürünle birlikte model gelmez. Yeni bir ekip yeterli veri için haftalarca veya
  aylarca bekler. O zamana kadar erken uyarılar, CSV içe aktarma ve etiketli bir
  demo workspace yardımcı olur.
- Gerçek bir şirket ekibinde model doğruluğuna dair henüz kanıt yok.
- Gerçek e-posta gönderimi (Gmail) ve yedekten geri yükleme yerel kurulumlarda
  test edildi, canlı bir sunucuda değil. Gerçek bir Android cihazda arayüz testi yok.
- Kayıt sırasında e-posta adresleri doğrulanmıyor. İlk hesap kurulum kodunu
  ister; ondan sonra sadece davet edilenler katılabilir.
- Kubernetes değil Docker Compose: otomatik ölçeklenme yok. Yük testi tek bir
  dizüstü bilgisayarda yapıldı.
- 1.0 sürümünde yok: e-posta değiştirme, yorum düzenleme, dosya ekleme, alt
  görev, hatırlatma e-postası, çok dil desteği.

## Repo yapısı

```
README.md           İngilizce
README.tr.md        Türkçe
docs/
├── requirements/   12 iş akışı, roller, kabul senaryoları, fark analizi
├── diagrams/       Mimari ve davet akışı
├── ml/             Model kartı, kalite kapısı, Jira doğrulaması
├── performance/    k6 yük testi sonuçları
├── decisions.md    Bedelleriyle birlikte 12 önemli karar
├── security.md     Güvenlik ve veri koruma tasarımı
└── testing.md      Test stratejisi, CI adımları, sonuçlar
samples/            Yük testi, SQL veri kontrolleri, izolasyon ve tarayıcı testleri
media/              Ekran görüntüleri ve demo videosu
```

## Lisans

Tüm hakları saklıdır. Ayrıntılar için [LICENSE](LICENSE).
