# MAVİS sitesi

Dört sayfa, erişilebilir mobil menü ve ortak lacivert/deniz temasıyla hazırlanmış bağımlılıksız statik site.

## Vercel ile yayınlama

Proje Vercel için hazırlandı. Derleme veya paket kurulumu gerektirmeyen statik HTML/CSS/JavaScript sitesidir; kök klasördeki `vercel.json` Vercel'e dosyaları doğrudan sunmasını söyler.

1. Site dosyalarını bir GitHub deposunun köküne yükleyin. `.env` dosyaları veya gizli anahtarları depoya eklemeyin.
2. Vercel'de **New Project** seçip GitHub deposunu içe aktarın.
3. Ayarlar otomatik algılanmazsa Framework Preset'i **Other**, Build Command'i boş, Output Directory'yi `.` olarak seçin.
4. **Deploy**'a basın. Vercel size `vercel.app` adresini verir; bağlı Git deposuna sonraki gönderimler yeni dağıtım başlatır.
5. İsterseniz kendi alan adınızı Vercel proje ayarlarından bağlayabilirsiniz.

Vercel, düz HTML/CSS/JS projelerini derleme adımı olmadan yayınlayabilir; Git deposu bağlandığında yeni commit'ler dağıtım başlatır. [Vercel statik yayınlama](https://vercel.com/docs/builds) · [Git deposunu bağlama](https://vercel.com/docs/git)

## Supabase hakkında

Vercel bu sitenin web sayfalarını yayınlar. Supabase ise PostgreSQL veritabanı, kullanıcı girişi, dosya depolama ve API gibi arka uç hizmetleri sağlar. Şu an sitede üyelik formu, giriş veya veritabanına bağlı içerik olmadığı için Supabase bağlantısı eklenmedi; sırf barındırmak için Supabase projesi veya gizli anahtar gerekmiyor.

İleride üyelik/kayıt formu, yönetilebilir etkinlikler veya kullanıcı girişi eklenirse Supabase projesini o özellikle birlikte kurup gerekli anahtarları Vercel'in Environment Variables bölümünde tutmak gerekir. Gizli `service_role` anahtarını tarayıcı koduna koymayın. [Supabase'in veritabanı ve Auth hizmetleri](https://supabase.com/docs/guides/platform)

### Yayın öncesi son kontrol

- Mesudiye metnindeki şehit sayısı farkı (35 / 37) editoryal doğrulama notuyla görünür. Yayınlamadan önce tarih danışmanınızla netleştirmeniz önerilir.
- Kulübün iletişim veya kayıt bilgileri henüz eklenmemiştir; bu bilgiler paylaşılırsa siteye eklenebilir.
- Dış fotoğraflar ve yazı tipleri yüklenirken internet bağlantısı gerekir.

## Yerelde açma

`index.html` dosyasını tarayıcıda açabilir veya bu klasörde basit bir statik sunucu çalıştırabilirsiniz. Python kuruluysa:

```sh
python -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.

Kullanıcının gönderdiği MAVİS afişi ve kulüp logosu yerel dosyalardır. Diğer deniz, harita ve atölye görselleri Unsplash veya Wikimedia Commons üzerinden yüklenir; bunlar için internet bağlantısı gerekir.

## Görsel kaynakları

- [Mesudiye Zırhlısı'nın tarihî fotoğrafı — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ottoman_ironclad_Mesudiye2.jpg)
- [Mesudiye'nin batışını gösteren 1915 çizimi — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dardanelle_raid_sinking_the_Mesudiye.JPG)
- [Akdeniz'de seyreden TCG Gelibolu — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Turkish_frigate_TCG_Gelibolu_(F_493).jpg)
- [Deniz ve kara haritası — Unsplash](https://unsplash.com/photos/person-holding-blue-and-green-map-sV8XOpKQWNc)
- [Haritaya bakan grup — Unsplash](https://unsplash.com/photos/a-group-of-people-looking-at-a-map-FsBfA1Gwsgo)

Kulüp iletişim bilgisi veya sosyal hesap uydurulmamıştır. Mesudiye için gönderilen kaynak metinlerde 35 ve 37 şehit sayıları farklı geçtiğinden fark, editoryal doğrulama notuyla belirtilmiştir.
