# 3D Sürüş Testi

Tarayıcı tabanlı Three.js sürüş prototipi. Kurulum gerekmez.

## Çalıştırma

[Oyunu aç](https://threed-game-test.onrender.com)

## Kontroller

- **W / ↑:** Gaz
- **S / ↓:** Fren / geri
- **A / ←, D / →:** Direksiyon
- **Space:** El freni
- **R:** Aracı sıfırla

## Teknik yapı

- Three.js 0.160.0, ES modules ve GLTFLoader.
- Rapier 3D 0.17.3 ile dinamik araç gövdesi, dört raycast süspansiyon noktası ve lastik kuvvetleri.
- Statik yol ve bariyer çarpışmaları.
- Tek sayfalı statik dağıtım; derleme adımı veya bilgisayara kurulum gerektirmez.

## Araç modeli

Oyunda ayrı gövde, kokpit, cam, mekanik ve tekerlek parçaları ile animasyon klipleri içeren **Spectral GT RS** GLB modeli kullanılır. Model CC0 1.0 kamu malı lisansıyla yayımlanmıştır; oyun tarafından sabitlenmiş GitHub commit adresinden yüklenir.

- Model kaynağı: https://github.com/JaronKBragg7337/spectral-gt-rs
- Lisans: CC0 1.0 Universal
- Model: https://raw.githubusercontent.com/JaronKBragg7337/spectral-gt-rs/34499c501908818a2b08e589a7aecf963343cee7/spectral_gt_rs_game_ready.glb

Model yüklenemezse prosedürel yedek araç gösterilir.

## Çevre ve görsel kalite

- Atmosferik gökyüzü kubbesi, ufuk sisi, güneş ışığı ve gölge haritası.
- Düz yol koridoru çevresinde yükseltili arazi ve renk katmanlı dağ siluetleri.
- Karışık orman, kayalar, çalılar, bulutlar ve yol işaretleri.
- Ağaç, bulut, kaya, çalı ve reflektör kümelerinde InstancedMesh kullanımıyla çizim çağrıları azaltılır.
- Asfalt ve arazi için prosedürel yüzey dokuları.

## Ücretsiz çevre modelleri

Kulübe, ahır ve taş köprü GLB dosyaları Kayque Rotondo'nun Nature & Countryside paketinden yüklenir.

- Kaynak: https://github.com/kayquer/nature-countryside-low-poly-3d-models
- Lisans: CC0 1.0
- Format: GLB / glTF 2.0

## Sınırlar ve test notu

Bu sürüm premium görsel iyileştirme aşamasıdır; fotogerçekçi AAA/Unity kalitesi iddiası taşımaz. Dağ, bitki örtüsü ve yüzeylerin önemli bölümü prosedürel Three.js geometrisi/dokularıdır. Araç fiziği korunmuştur. Kod sözdizimi ve Render dağıtım durumu kontrol edilir; gerçek tarayıcı/FPS testi ayrıca yapılmalıdır.
