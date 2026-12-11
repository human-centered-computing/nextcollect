[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect


## Amaç

NextCollect, yetkilendirilmiş veri kaynaklarından belirlenen zaman periyotlarında otomatik olarak veri alır ve toplanan gözlemleri kaynak bilgileriyle kaydeder. İnsan merkezli analiz ve raporlama için güvenilir tarihsel veri kümeleri oluşturmayı, tekrarlanan manuel veri toplama işini azaltmayı amaçlar.

**Yetkili veri kaynağı → zamanlanmış veri alımı → doğrulama ve normalizasyon → tekrarsız kayıt → çalışma kaydı ve izleme.**

## Önerilen kapsam

- Her kurum için veri kaynağı, bağlantı, toplama zamanlaması (periyot veya takvim), saat dilimi, izinli alanlar, kayıt hedefi, sorumlu kişi ve saklama politikası tanımlanır.
- Onaylı API, veri tabanı veya dosyalardan sürümlü ve en az yetkili bağlantılarla veri alınır; kaynak zaman damgası, toplama zamanı, kaynak kimliği, çalışma kimliği ve şema sürümü kaydedilir.
- Kayıtlar doğrulanır; yeniden denemelerde geçerli veri mükerrer yazılmaz; politikaya göre tarihsel anlık görüntüler veya artımlı kayıtlar saklanır. Kaçırılan periyotlar, hatalar ve yeniden deneme sonuçları kaydedilir; kontrollü geriye dönük toplama desteklenir.
- Çalışma durumu, son başarılı veri alımı ve veri güncelliği izlenir; süregelen hatalarda sorumlu operatör bilgilendirilir. Kimlik bilgileri koda, günlüklere veya veri dışa aktarımlarına yazılmaz.

## Modül sınırları

NextCollect zamanlanmış toplama görevleri, kontrol noktaları ve toplama geçmişinin sahibidir. NextIntegration yeniden kullanılabilir bağlantılardan; NextData yapılandırılmış veri yönetişimi ve şemalardan; NextStorage dosya/nesne depolamadan sorumludur. NextForm kullanıcıların form üzerinden veri girişini yönetir; periyodik kaynak sorgulaması yapmaz. Kuruma özgü ayarlar NextConfig'te; kişi ve servis yetkilendirmesi NextID/NextRole'de; izleme ve bağımsız denetim kanıtları NextLog/NextMonitor ve NextAudit'tedir.

## Kabul ölçütleri (önerilen)

Sentetik veya açıkça yetkilendirilmiş verilerle tanımlanan periyotta veri alımı, doğru zaman ve kaynak üstverileri, tekrarsız yeniden deneme, kaynak kesintisi sonrası toparlanma, hatalı kayıt doğrulaması/karantinaya alınması, kurum izolasyonu, yetkili erişim ve saklama politikasının uygulanması gösterilir. Manuel iş yükü ve veri güncelliği önceden tanımlanmış başlangıç ölçümleriyle karşılaştırılır; yazılımın geliştirilmesi tek başına doğrulanmış insan faydası kanıtı değildir.

- **Bağımsız ürün deposu:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.tr.md) · [Framework kataloğu](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.tr.md) · [NextRoadmap analizi](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**Durum:** Özel dokümantasyon ve planlama çalışma alanı. Depo açılması çalışan veri toplama servisi, zamanlayıcı, bağlı kaynak, periyodik görev, canlı veri toplama veya kurulum yetkisi vermez; bunların gerçekleştirildiği iddia edilmez.
