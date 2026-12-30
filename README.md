# Ahilik Yolu – “Ahlakın Yolu”

Ahiliğin yedi ilkesini temsil eden yol kartlarıyla şehirler arasında ilerle, ticaret görevlerini tamamla ve topladığın rozetlerle kazancını artır. İGİAD’ın aile kutu oyununun bu Three.js demosu telefon ve masaüstü tarayıcılarında oynanır.

**[Demoyu oyna](https://ssilistre-dev.github.io/ahilik-yolu/)** · [Arkadaşlarla çevrimiçi oyna](https://ahilik.ssilistre.dev/) · [Tanıtım videosu](https://www.youtube.com/watch?v=VQYzfQjJEro)

## İlk oyununu başlat

1. İlk açılışta **Adın ne?** alanına bir oyuncu adı yaz, karakterini seç ve **Başla!** düğmesine dokun.
2. **Botlarla Oyna** seçeneğini aç. İki kişilik masada bir bota karşı oynayacaksın. **Kim başlasın?** bölümünde kendini seçip **Oyuna Başla** düğmesine dokun.
3. Tanıtım kartları açılırsa **İleri** ile son karta geç ve **Hadi oynayalım!** seçeneğine dokun. Sıran geldiğinde **Ahlak Kartı Aç** ile başla. Oyun bir kare kapatmanı isterse parlayan karelerden birini seç.

## Ankara’dan Kayseri’ye

![Kayseri’ye yapılacak 2 milyon liralık ticaretin görev kartı](assets/cards/ticaret-kayseri-2.jpg)

İlk görevin bu karttaki Kayseri ticaretiyse piyonun [tahtanın](assets/cards/board.jpg) karşı köşesindeki Ankara’da başlar. Elindeki altı yol kartı arasında [Merhametli](assets/cards/yol-merhametli.jpg) varsa ve Ankara’nın sağındaki Merhametli karesi açıksa kartı seçip o kareye dokunabilirsin.

- Elinde uygun bir kart varsa başka bir komşu kareye ilerleyebilirsin. Çapraz hareket de mümkün. Hareketini tamamladığında **Turu Bitir** düğmesine dokun.
- Hedef şehrin yanına geldiğinde **Şehre Gir** ile ticareti tamamlayabilirsin. Ardından yeni bir görev kartı alırsın.
- Oyun sonunda toplam ticaret gelirine rozet çarpanı uygulanır. Yalnızca bu 2M’lik ticareti tamamlayıp 5 rozet topladıysan kazancın **2M × 2 = 4M** olur.

Kartlar her oyunda yeniden dağıtılır. Takas, kapalı yollar, Ahi Evran ve Kargo kartları için menüdeki **Nasıl Oynanır?** bölümüne bak.

## Aynı masada veya uzaktan

**Aynı Telefonda** ile tek cihazı sırayla kullanabilir, **Botlarla Oyna** ile insanları ve botları aynı masaya ekleyebilirsin. Yerel oyun 2–6 oyuncuyu destekler. Profil ve ayarlar tarayıcıda saklanabilir. Yerel oyundan ana menüye çıkarsan o eldeki ilerleme kaybolur.

Davet kodu için [çevrimiçi sürümde](https://ahilik.ssilistre.dev/) **Arkadaşlarla Oyna → Oda Kur** yolunu izle. Diğer oyuncular **Koda Katıl** ekranında altı karakterli kodu girip **Hazırım** düğmesine basar. Masada en az iki oyuncu varsa diğer insan oyuncular hazır olunca kurucu **Başlat** düğmesini kullanabilir. Boş koltuklara bot eklenebilir.

GitHub Pages demosu yerel oyun içindir. Oda kurabilmek için oyunu sunan adreste HTTP ve WebSocket desteği gerekir.

## Kendi bilgisayarında çalıştır

İstemci derleme veya npm kurulumu gerektirmez. Proje kökünde bir statik sunucu açıp `http://localhost:8000` adresine git. İlk yüklemede [import map](index.html) üzerinden Three.js dosyaları jsDelivr’dan alınır.

```sh
python3 -m http.server 8000 --bind localhost
```

Oda sunucusunu da çalıştırmak için Docker Compose ile `make dev-online` kullan. Bu kez oyunu `http://localhost:8080` adresinde aç. Port doluysa `PORT=8090 make dev-online` ile `http://localhost:8090` adresini kullanabilirsin. [Sunucunun](server/package.json) `ws` bağımlılığı Docker imajında kurulur.

## Test ve geliştirme

Kural motoru, botlar, menü ve oda testlerini depo kökünden çalıştır. Node.js 22 ve 24’te dosyaları doğrudan seç.

```sh
node --test test/*.test.js
```

[Makefile](Makefile) test dizinini `node --test test/` ile açar. Bu komut için Node.js 26.15.1 kullanabilirsin. `make olc` sözdizimini ve testleri kontrol eder. `make qa` daha fazla oyun senaryosu dener. Sistemde `/bin/sh` kabuğu `pipefail` desteklemiyorsa `make SHELL=/bin/bash olc` ve `make SHELL=/bin/bash qa` kullan.

WebSocket sunucusunun ayrı testleri için Docker ile `make test-srv` çalıştır.

<details>
<summary>Kurallar, kaynak dosyaları ve önizlemeler</summary>

- [SPEC.md](SPEC.md) oyun kurallarını ve dijital uyarlama kararlarını, [mimari belgesi](docs/ARCHITECTURE.md) oda protokolünü ve ekran geçişlerini açıklar. [TASKS.md](TASKS.md) denetim notlarını içerir.
- [Tahta ve kartlar](src/data.js), [kural motoru](src/game.js) ve [bot kararları](src/bot.js) oyun mantığını oluşturur.
- [Ana modül](src/main.js) oturumu [Three.js sahnesine](src/scene.js) ve [arayüze](src/ui.js) bağlar. Görünüm [style.css](style.css) içindedir.
- Statik sunucuda [sahneyi](dev/scene.html), [arayüzü](dev/ui.html) ve [menü bileşenlerini](dev/menu-kit.html) ayrı açabilirsin.
- Yeni sürümde [sürüm numarasını](src/version.js), `index.html` içindeki `?v=` değerlerini ve [servis çalışanının](sw.js) `V` değerini birlikte güncelle. [Sürüm testi](test/version.test.js) tutarlılığı denetler.

</details>

## Künye ve kullanım koşulları

Dijital uyarlama, yazılım ve oyun deneyimi tasarımı [ssilistre.dev](https://ssilistre.dev) tarafından gerçekleştirildi. Oyun tasarımcısı **Ahmet Ercan**, yayıncı **İGİAD**.

Oyun tasarımı, kartlar ve tahta çizimleri İGİAD’a aittir. [Görseller ve ilke metinleri için verilen izin](assets/LICENSE-ART.md) bu ücretsiz, reklamsız ve ticari olmayan uyarlamayı kapsar. Üçüncü tarafların yeniden dağıtımı ve türev çalışmaları bu iznin dışındadır.

3B varlıklar için KayKit (Kay Lousberg), Kenney ve Quaternius’a, sesler için Kenney’ye teşekkürler. [Model](assets/LICENSES.md) ve [ses](assets/sfx/LICENSE.md) belgeleri kullanılan CC0 paketlerini listeler. Depo kökünde kaynak kodu için ayrı bir lisans dosyası bulunmuyor.
