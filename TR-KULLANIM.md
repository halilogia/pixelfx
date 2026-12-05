# pixelfx — kurulum ve oyun kullanımı (TR)

Patch'in MIT lisanslı piksel VFX kütüphanesi (244 efekt) + bizim yazdığımız efektler için ayrı repo.
Kod tabanlı: görüntü değil, her efekt bir JS dosyası; pikselleri iki buffer'a çiziyor
(`color` + additive `light`), palet ve seed dışarıdan veriliyor.

## Nerede ne var

```
GitHub/Public/pixelfx/            <- yalnızca upstream (fork'lanabilir, MIT)
  src/fx/<kategori>/<ad>.js       <- 244 upstream efekt
  src/core/                       <- painter, partikül, iskelet, act runtime
  sheets/                         <- 244 efekt: PNG sprite sheet + Aseprite JSON + index.json
  records/                        <- render çıktıları (contact sheet, gif, mp4)
  tools/                          <- render / check / sheets / new / act / serve

GitHub/Public/pixelfx-custom/     <- BİZİM efektler (upstream'e dokunmaz)
  src/fx/nature/thorn-snare.js    <- ilk efektimiz (aşağıda)
  sheets/                         <- yalnızca bizim efektlerin sheet'i
  demo/                           <- tarayıcıda oynatma + kare-kare kayıt
  tools/                          <- upstream araçlarının ince sarmalayıcıları
```

`sheets/` doğrudan oyuna gider: her efekt için `<kategori>/<ad>.png` (grid) ve `.json`
(frame rect, duration, pivot, fps, loop). `index.json` hepsinin özeti.
Boyut: 244 PNG ≈ 177 MB (hepsi 1x, kırpılmamış tuval).

Kurulum adımları (tek sefer):

```bash
cd GitHub/Public/pixelfx
npm install            # tek bağımlılık: esbuild (galeri/önizleme için)
node tools/sheets.mjs  # hepsini yeniden export et (~4 dk)
node tools/render.mjs fire/fireball --gif   # tek efekti görmek için
```

## Oyun motoruna alma

**Unity (2D):** `sheets/fire/fireball.png` + `.json` → projeye at. JSON Aseprite
formatında; `com.unity.2d.aseprite` ya da herhangi bir Aseprite importer frame'leri,
süreleri ve pivot'u okur. Importer yoksa: Texture Type = Sprite, Sprite Mode = Multiple,
Slice = Grid By Cell Size → `meta.pixelfx.frameSize`, pivot = `meta.pixelfx.pivot`
(normalize: `pivot / frameSize`). `loop: true` olanlar Loop, olmayanlar Once + son karede dur.

**Godot 4:** Aseprite importer eklentisi JSON'u doğrudan anlar → `SpriteFrames`.
Alternatif: `AnimatedSprite2D` + AtlasTexture, yine `frameSize` ve `pivot` JSON'dan.
`pivot` = ayakların bastığı nokta; karakterin origin'i ile aynı hizada tut.

**GameMaker / Defold / LÖVE:** aynı JSON; `frame.duration` ms cinsinden (30 fps = 33).

Light katmanı sprite sheet'e **gömülü** geliyor (additive glow renk buffer'ına eklenmiş).
Ayrı additive katman istiyorsan runtime'da kodu kullan (`npm i github:patch-gg/pixelfx`),
sprite sheet'te ikinci bir "glow" PNG üretilmiyor — bilinçli sınır.

**Act verisi:** karakter içeren efektlerde JSON'da `meta.pixelfx.act` yok; act zamanlaması
`node tools/act.mjs <id>` ile bake edilir (kendi karakterin varsa: `windup`, `hits[].freeze`
sürelerini okuyup kendi animasyonuna uygula).

## Bizim efekt: `nature/thorn-snare`

Dosya: `pixelfx-custom/src/fx/nature/thorn-snare.js` — 208×168, origin (104,132), 2.3 s, 30 fps, one-shot.
Akış: zemin şişer + yeşil dikiş çatlar → beyaz hero kare + bramble halkası patlar →
dikenli çalı kapanır (yaprak, dal, bone diken) → buruşur, yaprak döker → soğuk kara halka.
`check.mjs`: 0 hata, 0 uyarı. Palet değişince kod değişmeden "frost snare" oluyor
(komutlar `pixelfx-custom` içinden çalışır):

```bash
node tools/render.mjs nature/thorn-snare --opts '{"palette":["#0b1020","#141a38","#1f2a5e","#2c3f8f","#3f66c4","#5f97e8","#8fc6f8","#d6f0ff"],"glow":["#101f3a","#1b3f6b","#2f78b0","#5fc0e0","#bff0ff"]}' --gif
```

Yeni efekt yazma döngüsü (3 tur minimum), `pixelfx-custom` içinden:

```bash
node tools/new.mjs nature/my-spell      # upstream iskeleti, dosyayı src/fx/ altına taşı
node tools/render.mjs nature/my-spell --zoom 3 --max 8   # bak
node tools/check.mjs nature/my-spell     # taşma, dikiş, seed, süre, kare bütçesi
node tools/sheets.mjs nature              # oyuna hazır hale getir
```

Kurallar (upstream `docs/AUTHORING.md`): `Math.random()` yok (seed'li `Rng`), one-shot
`t = duration`'da boş, loop dikişsiz, `(0,0)` = ayak/çarpma noktası, 2 ms/kare bütçesi.

## Lisans (yayına çıkarken şart)

MIT — ticari dahil serbest. Dağıtıma `sheets/LICENSE.txt` + `sheets/NOTICE.txt` dosyalarını
ekle. `Patch Pixel` fontu ve site arayüzü (React Bits DomeGallery) MIT kapsamı dışında;
indirdiğin efektlerde yok, kullanma.

## pxl-pixel-art skill'i ile ilişkisi

`~/.claude/skills/pxl-pixel-art` (pxl) statik piksel sanatı üretir: karakter, item, tile, sheet.
pixelfx hareketli VFX üretir. İkisi rakip değil: karakter/propu pxl ile çiz, efektleri
pixelfx ile üret; paleti iki tarafta aynı rampa ile tutarsan stil oturur.
