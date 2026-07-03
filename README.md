# TeknoPusula – Modern Teknoloji Platformu

🚀 Profesyonel seviyede, tam kapsamlı teknoloji haber ve bilgi platformu.

## 🎯 Proje Özellikleri

### Teknolojiler
- **Backend**: Python (FastAPI), PostgreSQL, Redis
- **Frontend**: React + Next.js, TypeScript, Tailwind CSS
- **DevOps**: Docker, Docker Compose
- **Güvenlik**: JWT, XSS/CSRF Koruması, Rate Limiting

### İçerik Kategorileri
- 📰 Teknoloji Haberleri
- 🤖 Yapay Zeka
- 🔐 Siber Güvenlik
- 💻 Yazılım Geliştirme
- 📱 Mobil Teknoloji
- 🎮 Oyun ve Grafik
- 🚀 Uzay ve Bilim
- ⭐ İncelemeler ve Trend

### Tasarım Özellikleri
- Modern Glassmorphism efektleri
- Yumuşak animasyonlar ve geçişler
- Koyu ve açık tema desteği
- Mobil-first responsive tasarım
- Türkçe ve İngilizce desteği
- WCAG erişilebilirlik standartları

### Kullanıcı Özellikleri
- 📝 Haber okuma ve yorum yapma
- ❤️ Favorilere ekleme
- 📚 Okuma listesi
- 🔔 Bildirim sistemi
- 🧑 Profil ve rozet sistemi
- 📧 Bülten aboneliği
- 🔍 Gelişmiş arama sistemi

### Admin Özellikleri
- 📋 Haberler: Oluştur, Düzenle, Sil
- 👥 Kullanıcı yönetimi
- 📊 İstatistikler ve analizler
- 💬 Yorum moderasyonu
- ⚙️ Site ayarları
- 📢 Reklam yönetimi

## 📁 Proje Yapısı

```
teknopusula/
├── backend/                 # Python FastAPI sunucusu
│   ├── app/
│   │   ├── api/            # API rotaları
│   │   ├── core/           # Ayarlar ve konfigürasyon
│   │   ├── db/             # Veritabanı modelleri
│   │   ├── schemas/        # Pydantic şemaları
│   │   ├── services/       # İşletme mantığı
│   │   └── utils/          # Yardımcı fonksiyonlar
│   ├── tests/              # Test dosyaları
│   ├── requirements.txt    # Bağımlılıklar
│   ├── .env.example        # Ortam değişkenleri şablonu
│   └── main.py             # Uygulama giriş noktası
│
├── frontend/                # React + Next.js uygulaması
│   ├── app/
│   │   ├── components/     # Reusable bileşenler
│   │   ├── pages/          # Sayfa bileşenleri
│   │   ├── layout/         # Layout bileşenleri
│   │   ├── hooks/          # Custom React hooks
│   │   ├── utils/          # Yardımcı fonksiyonlar
│   │   ├── services/       # API çağrıları
│   │   ├── context/        # Context API
│   │   ├── styles/         # Global stiller
│   │   └── assets/         # Görsel ve kaynaklar
│   ├── public/             # Statik dosyalar
│   ├── next.config.js      # Next.js konfigürasyonu
│   ├── tailwind.config.js  # Tailwind CSS ayarları
│   ├── package.json        # Node bağımlılıkları
│   └── .env.local          # Ortam değişkenleri
│
├── docker-compose.yml      # Docker Compose ayarları
├── docker-compose.prod.yml # Prodüksiyon ayarları
├── .gitignore              # Git ignore dosyası
└── docs/                   # Dokumentasyon
    ├── API.md              # API dokumentasyonu
    ├── SETUP.md            # Kurulum kılavuzu
    └── ARCHITECTURE.md     # Mimari dokumentasyon
```

## 🚀 Hızlı Başlangıç

### Ön Koşullar
- Docker ve Docker Compose
- Node.js 18+ (lokal geliştirme için)
- Python 3.11+ (lokal geliştirme için)

### Kurulum

```bash
# Depoyu klonla
git clone https://github.com/ole640/teknopusula.git
cd teknopusula

# Docker ile başlat
docker-compose up -d

# Veritabanını hazırla
docker-compose exec backend python -m alembic upgrade head
```

### Erişim
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Dokumentasyonu: http://localhost:8000/docs
- Admin Paneli: http://localhost:3000/admin

## 📚 Dokumentasyon

- [Kurulum Kılavuzu](./docs/SETUP.md)
- [API Dokumentasyonu](./docs/API.md)
- [Mimari Dokumentasyon](./docs/ARCHITECTURE.md)
- [Katkı Rehberi](./CONTRIBUTING.md)

## 🔐 Güvenlik

- JWT token tabanlı kimlik doğrulama
- XSS ve CSRF koruması
- SQL Injection önlemleri
- Rate limiting
- HTTPS desteği (prodüksiyon)
- Verilerin şifrelenmesi

## 📊 Performans

- SEO uyumlu Next.js yapısı
- Lazy loading görsel optimizasyonu
- Redis caching
- CDN uyumlu API yapısı
- Lighthouse puanı hedefi: 90+

## 📄 Lisans

MIT License - Detaylar için [LICENSE](./LICENSE) dosyasına bakın.

## 👨‍💼 İletişim

- GitHub: [@ole640](https://github.com/ole640)
- Email: northpronorth@hotmail.com

---

**TeknoPusula** - Modern Teknoloji Platformu 🚀
