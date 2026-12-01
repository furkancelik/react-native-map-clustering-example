# React Native Map Clustering Example

[English](README.md) · **Türkçe**

Harita işaretçilerini react-native-maps ve supercluster ile kümeleyen, 2017 Mart'ından bir iOS örneği.

> **Durum:** Arşivlendi. 2017 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

Birbirine yakın çok sayıda işaretçinin hepsini çizmek haritayı okunmaz hâle getirir. Bu örnek,
Isparta merkezi çevresindeki 72 sabit noktayı bir supercluster index'ine yüklüyor ve yalnız
index'in görünen alan için döndürdüğünü çiziyor: nokta grubu için üzerinde sayı yazan kırmızı bir
daire, tek nokta için normal bir iğne. Yakınlaştırdıkça kümeler bölünüyor ve sonunda tek tek
iğneler görünüyor.

## Ekran görüntüsü

![Yakınlaştırınca kırmızı küme daireleri daha küçük kümelere ve tek iğnelere bölünüyor](ss.gif)

iOS Simulator ekran kaydı (24 saniye, yaklaşık 35 MB; yüklenmesi biraz sürebilir).

## Nasıl çalışıyor
Kodun tamamı `app/index.js` içinde:

1. `convertPoints()` her noktayı GeoJSON benzeri bir nokta nesnesine çeviriyor (`coordinates: [long, lat]`).
2. `createCluster()` supercluster index'ini constructor'da bir kez kuruyor (`radius: 60`, `maxZoom: 16`, `nodeSize: 128`).
3. `getZoomLevel()` görünen bölgeden yakınlaştırma seviyesini hesaplıyor:
   `Math.round(Math.log(360 / longitudeDelta) / Math.LN2)`.
4. `createRegions()` o seviyede, görünen sınır kutusunun (`region ± delta / 2`) içindeki
   kümeleri index'ten istiyor.
5. `renderMarkers()` küme için kırmızı daireli ve `point_count` yazan bir `MapView.Marker`, tek
   nokta için başlığı olan (dokununca balonda görünen) düz bir `MapView.Marker` çiziyor.
6. `onRegionChange` yeni bölgeyi state'e yazıyor; böylece her kaydırma ya da yakınlaştırmada
   işaretçiler güncel kümelerle yeniden çiziliyor.

## Kullanılan teknolojiler
- React Native 0.42.3, React 15.4.2
- react-native-maps `^0.13.1` (iOS'ta Apple Maps)
- supercluster `^2.3.0`

## Yerelde çalıştırma
```bash
npm i
react-native link react-native-maps
react-native run-ios
```

`index.android.js` hâlâ React Native şablonu; örnek yalnız iOS'ta çalışır.

> 2017'de React Native 0.42 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## Kaynaklar
- [JavaScript ile istemci tarafında işaretçi kümeleme üzerine blog yazısı (Şubat 2017)](http://berkay.beyaz.us/2017/02/06/javascript-ile-client-side-marker-clustering/)

## İlgili projeler
- [TotoListApp](https://github.com/furkancelik/TotoListApp) — React Native 0.46 denemesi: MobX ile `ListView` ve `FlatList` karşılaştırması (2017)
- [react-native-email-tag-input](https://github.com/furkancelik/react-native-email-tag-input) — etiket görünümlü React Native e-posta girişi (2024)
- [live-vessel-tracker](https://github.com/furkancelik/live-vessel-tracker) — çok sonraki bir harita projesi: 3B küre üzerinde canlı gemi takibi (2026)
