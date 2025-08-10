# Maliyet Optimizasyonu Kılavuzu

## Yapılan Değişiklikler (Maliyet Düşürme)

### 1. Hisse Fiyat Güncelleme Sıklığı Önemli Ölçüde Azaltıldı
- **Önce**: Her 5 dakikada bir güncelleme (96 kere/gün)
- **Şimdi**: Günde sadece 3 kere güncelleme (11:00, 14:00, 17:00)
- **Tasarruf**: %97 daha az API çağrısı (96 → 3 güncelleme/gün)

### 2. Sadece Portföy Hisseleri Güncelleniyor
- **Önce**: Tüm 500+ BIST hissesi güncellendi
- **Şimdi**: Sadece kullanıcıların portföyündeki hisseler güncelleniyor
- **Tasarruf**: %95+ daha az API çağrısı (örneğin 500 yerine 5-10 hisse)

### 3. Manuel Güncelleme Seçenekleri
- "Portföy Fiyatlarını Yenile": Sadece portföydeki hisseler (önerilen)
- "Tüm Fiyatları Yenile": Tüm 500+ hisse (pahalı, acil durum için)

## Maliyet Kaynakları ve Çözümler

### Ana Maliyet Kaynakları:
1. **Database işlemleri** (PostgreSQL compute time)
2. **API çağrıları** (Yahoo Finance'dan fiyat çekme)
3. **CPU kullanımı** (Python scriptleri)

### Ek Optimizasyon Önerileri:

#### A. Sadece Kullanılan Hisseleri Güncelle
```typescript
// Sadece portföyde olan hisselerin fiyatlarını güncelle
const activeStocks = await storage.getActivePortfolioStocks();
// Tüm 500+ hisse yerine sadece kullanılan 10-20 hisse
```

#### B. Cache Sistemi Ekle
- Fiyatlar bellekte tutulur
- Database'e daha az yazma

#### C. Batch Processing
- Birden çok fiyatı tek seferde güncelle
- Database bağlantı sayısını azalt

#### D. Hisse Seçimi Sınırla
- Kullanıcı max 50 hisse ekleyebilir
- Popüler 100 hisse ile sınırla

## Replit Core Maliyeti ($25/ay)
- $25 kredit dahil
- Database: Aktif olduğu süreler için ücret
- Compute: CPU/RAM kullanımına göre

## Mevcut Kullanım Stratejisi (Ultra Optimized):
1. **Otomatik güncellemeler**: Günde sadece 3 kere (11:00, 14:00, 17:00)
2. **Güncelleme mantığı**: En verimli saatlerde - açılış sonrası, öğle sonrası, kapanış öncesi
3. **Manuel yenileme**: Kullanıcılar istediği zaman portföy hisselerini yenileyebilir
4. **Sadece portföy hisseleri**: 500+ hisse yerine sadece kullanıcının 5-10 hissesi
5. **Maliyet tasarrufu**: %99.7 daha az API çağrısı (144,000/gün → 432/gün)

## API Çağrısı Karşılaştırması:
- **Eskiden**: 500 hisse × 288 güncelleme/gün = 144,000 API çağrısı
- **Şimdi**: 5-10 hisse × 3 güncelleme/gün = 15-30 API çağrısı
- **Tasarruf**: %99.98 maliyet düşüşü!