# YFT Zimmet Defteri (Yeni Birlik - Boş Yedek)

Askeri birliklerde malzeme envanteri, zimmet ve arıza takibi.

Bu repo, orijinal **yft** sisteminin yeni birlik için hazırlanmış **boş yedek** kopyasıdır. 
Sistem tamamen aynıdır. Personel ve envanter verisi yoktur — sen sonradan eklersin.

## Nasıl kullanılır?

1. Bu repoyu clone et **veya** orijinal `yft` reposunu clone edip yeni bir Vercel projesi + yeni veritabanı (Neon/PGLite) ile deploy et.
2. İlk giriş yapan kişi **kol komutanı** olur ve birliği kurar.
3. Personelleri (sicil numarası = kullanıcı adı) sonradan ekle.

## Orijinal repo

https://github.com/demirogluali4017-design/yft

## Çalıştırma (yerel)

```bash
npm install
npm run dev
```

İlk giren kişi kol komutanı olarak birliği kurar. Personel kullanıcı adı sicil numarasıdır.

## Roller

- **Kol komutanı:** envanter, zimmet, personel, belge, yetki.
- **Yetkili:** komutanın verdiği tam veya sınırlı yetki.
- **Personel:** yalnız kendi zimmeti.
