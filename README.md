# Solar Sanal Market: Tasarım

[solarsanalmarket.com](https://www.solarsanalmarket.com) sitesinin yeni tasarımından ekran görüntüleri, videolar ve animasyon geçişleri. Bu depoda kod yoktur; yalnızca görsel çalışma vardır.

## İçindekiler

- [Canlı site görünümü](#canlı-site-görünümü)
- [Animasyon geçişi](#animasyon-geçişi)
- [Animasyon sitede nerede?](#animasyon-sitede-nerede)
- [Videolar](#videolar)
- [Dosya listesi](#dosya-listesi)

## Canlı site görünümü

Yayındaki siteden alınmış ekran görüntüleri (14 Aralık 2026).

**Masaüstü (Chrome, 1440 piksel pencere)**

<p>
<img src="ekran-goruntuleri/canli-site/canli-masaustu-1-gunes.jpg" width="31%">
<img src="ekran-goruntuleri/canli-site/canli-masaustu-2-isin-ve-kutu.jpg" width="31%">
<img src="ekran-goruntuleri/canli-site/canli-masaustu-3-son.jpg" width="31%">
</p>

Güneş paneli kategori sayfası; sol altta bildirim kutusu:

<img src="ekran-goruntuleri/canli-site/canli-masaustu-kategori.jpg" width="70%">

**Tablet genişliği ve telefon**

<p>
<img src="ekran-goruntuleri/canli-site/canli-anasayfa-genis.jpg" width="38%">
<img src="ekran-goruntuleri/canli-site/canli-kategori-bildirimli.jpg" width="38%">
<img src="ekran-goruntuleri/canli-site/canli-anasayfa-telefon.jpg" width="20%">
</p>

## Animasyon geçişi

Sol alttaki "Size uygun güneş sistemini hesaplayın" bildirim kutusunun giriş sırası:

1. **Güneş:** Sayfa açıldıktan yaklaşık 5 saniye sonra ekranda önce tek başına bir güneş simgesi belirir.
2. **Işın dalgaları:** Güneşten ekranın etrafına sarı ışın dalgaları yayılır.
3. **Kutu:** Yayılma sürerken kutu yumuşakça belirir; güneş kutudaki simgenin yerine uçar ve oraya oturur.
4. **Devam:** Işın dalgaları arka planda yavaşça tekrar etmeye devam eder.

Kutu kapatılınca animasyon durur ve aynı oturumda tekrar gösterilmez.

**Canlı siteden kareler (masaüstü)**

![Canlı masaüstü geçişi](gifler/canli-masaustu-gecis.gif)

Kareler ekran görüntüsü hızında alındığı için bu GIF birkaç kareden oluşur. Akıcı hali aşağıdaki kayıtlardadır.

**Akıcı kayıt: masaüstü**

![Masaüstü animasyon](gifler/animasyon-masaustu.gif)

**Akıcı kayıt: telefon**

![Telefon animasyon](gifler/animasyon-telefon.gif)

Bu iki kayıt tasarımın önizleme sayfasından alınmıştır (sayfa metni gösterim amaçlıdır); sıra ve zamanlama canlıdakiyle aynıdır.

### Adım adım (masaüstü önizleme)

<p>
<img src="ekran-goruntuleri/animasyon-onizleme/masaustu-1-gunes.png" width="31%">
<img src="ekran-goruntuleri/animasyon-onizleme/masaustu-2-isin-dalgasi.png" width="31%">
<img src="ekran-goruntuleri/animasyon-onizleme/masaustu-3-son-hal.png" width="31%">
</p>

### Adım adım (telefon önizleme)

<p>
<img src="ekran-goruntuleri/animasyon-onizleme/telefon-1-gunes.png" width="24%">
<img src="ekran-goruntuleri/animasyon-onizleme/telefon-2-isin-dalgasi.png" width="24%">
<img src="ekran-goruntuleri/animasyon-onizleme/telefon-3-son-hal.png" width="24%">
</p>

## Animasyon sitede nerede?

| Nerede | Ayrıntı |
|---|---|
| Konum | Ekranın sol alt köşesi. Telefonda sol alttan 10 piksel yaslanır, sağda arama ve WhatsApp düğmelerine yer bırakır. |
| Sayfalar | Ana sayfada ve güneş paneli kategori sayfasında görüldü. Diğer sayfalarda denenmedi. |
| Zamanlama | Sayfa açıldıktan yaklaşık 5 saniye sonra başlar; giriş yaklaşık 3 saniye sürer. |
| Işın dalgası | Masaüstünde ekranın tamamına yayılır; telefonda daha hafiftir. |
| Güneşin yeri | Güneş önce kutunun bulunduğu yerde belirir, sonra kutudaki simgenin yerine oturur. Altında koyu bir zemin olduğu için sarı düğmelerin üzerinde de görünür. |

## Videolar

| Video | Dosya |
|---|---|
| Masaüstü animasyon (MP4) | [videolar/animasyon-masaustu.mp4](videolar/animasyon-masaustu.mp4) |
| Telefon animasyon (MP4) | [videolar/animasyon-telefon.mp4](videolar/animasyon-telefon.mp4) |

Dosyaya tıklayınca GitHub videoyu doğrudan oynatır.

## Dosya listesi

```
ekran-goruntuleri/
  canli-site/          Yayındaki siteden ekran görüntüleri
  animasyon-onizleme/  Animasyon adımları (masaüstü ve telefon)
gifler/                Animasyon GIF'leri
videolar/              Animasyon videoları (MP4)
```
