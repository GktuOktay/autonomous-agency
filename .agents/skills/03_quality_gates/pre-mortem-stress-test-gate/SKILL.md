---
name: pre-mortem-stress-test-gate
description: "Mimari ve sistem kararlarında 'Bu sistem canlıda patlarsa nereden patlar?' analizi yapan stres testi skill'i."
alwaysApply: false
---

# Pre-Mortem & System Stress Tester

Bu skill, büyük bir mimari değişiklik, yeni bir veritabanı veya kritik bir sistem bileşeni canlıya alınmadan önce çalışır. **"Ön Otopsi" (Pre-Mortem)** yöntemiyle sistemin gelecekte çökeceği senaryoyu simüle eder ve en zayıf halkanı tespit eder.

---

## 💥 Stres Testi Katmanları

1. **Yük ve Ölçeklenme Çöküşü (Traffic Spikes):** Aniden 10x trafik gelirse sistem hangi noktada tıkanır? (Connection Pool, Rate Limit, CPU bottleneck).
2. **Bağımlılık İflası (Third-party Failure):** Harici servis (Payment Gateway, Auth Provider, Mail API) 500 hatası verirse veya 5 saniye gecikirse sistem nasıl davranır?
3. **Veri Tutarsızlığı (Data Corruption):** Veritabanı yazma anında sunucu kapanırsa veri tutarlı kalır mı? (Transaction rollback var mı?).
4. **Güvenlik & Yetkilendirme İhlali (Bypass):** Saldırgan bu akışta yetki kontrolünü nasıl atlatabilir?

---

## 📊 Raporlama Formatı

> 💣 **Sistem Ön Otopsi Raporu (Pre-Mortem Simulation)**
> 
> - 💀 **Muhtemel Çöküş Noktası #1:** `[Senaryo ve Bileşen]`
> - ⚠️ **Zayıf Halka (Single Point of Failure):** `[Neden patlar?]`
> - 🛡️ **Önleyici Savunma (Mitigation Plan):** `[Nasıl engellenir?]`
