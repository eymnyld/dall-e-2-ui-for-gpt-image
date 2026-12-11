# DALL-E 2 Nostalgia

DALL·E 2 Labs arayüzünün yerel çalışan, resmî olmayan bir nostalji uyarlaması. Dört görselli üretim, geçmiş/galeri, varyasyonlar ve outpaint ile maskeli nesne silme araçlarını; kurulu Codex CLI'ın yerel ImageGen özelliği üzerinden sunar.

**Bu proje OpenAI ile bağlantılı veya OpenAI tarafından desteklenen bir proje değildir; DALL·E 2 hizmeti de değildir.** Eski Labs iş akışını hatırlamak için hazırlanmıştır. Görsel üretim isteklerini, oturum açmış hesabınızın erişebildiği ImageGen özelliğiyle Codex CLI işler.

[English README](README.md) · [Mimari](docs/ARCHITECTURE.md) · [Gizlilik](docs/PRIVACY.md) · [Güvenlik](SECURITY.md) · [MIT Lisansı](LICENSE)

## Özellikler

- Örnek görselleri kendi içinde barındıran, tek HTML dosyalı ve duyarlı arayüz.
- Dört bağımsız kare görsel üretimi, varyasyonlar ve son üretim geçmişi.
- Outpaint için taşınabilir 1024 × 1024 üretim karesi.
- Fırça maskesiyle nesne silme, isteğe bağlı açıklama, fırça boyutu, Undo/Redo düğmeleri ve klavye kısayolları.
- PNG dışa aktarma ve isteğe bağlı DALL·E 2 Nostalgia filigranı.
- Arayüzü sunan ve Codex CLI'ı çalıştıran küçük bir Python köprüsü. Yalnızca `127.0.0.1` adresini dinler.

## Gereksinimler

- macOS veya Linux. Windows uyumlu bir Python, `uv` ve Codex CLI kurulumu ile çalışabilir; ancak şu an belgelenmiş bir Windows kurulumu yoktur.
- Backend'i ve betik içinde listelenen görsel işleme bağımlılıklarını çalıştırmak için [`uv`](https://docs.astral.sh/uv/).
- `PATH` içinde `codex` komutu olarak erişilebilen [Codex CLI](https://developers.openai.com/codex/cli/).
- ChatGPT ile Codex oturumu ve yerel ImageGen aracına erişim. Başlatmadan önce `codex login` komutunu çalıştırıp `codex login status` ile doğrulayın.

Uygulama için ayrıca API anahtarı gerekmez. Codex kimlik bilgilerini, API anahtarlarını veya özel üretim görsellerini depoya eklemeyin.

## Yerelde çalıştırma

Depoyu klonladıktan sonra:

```sh
uv run --script nostalgia_backend.py --port 8150
```

<http://127.0.0.1:8150/> adresini açın. Sunucuyu `Ctrl+C` ile durdurun.

Başka port veya görsel klasörü seçmek için:

```sh
uv run --script nostalgia_backend.py --port 8160 --data-dir "$PWD/.nostalgia-data"
```

Backend yalnızca yerel döngü adresini dinler. Tek kişinin kendi tarayıcısında kullanması içindir; internete açık bir web sunucusu değildir. `dall-e-2-nostalgia.html` dosyası doğrudan açılırsa statik arayüz görünür, ancak üretim ve düzenleme için backend gerekir.

## Editörü kullanma

1. Bir görsel üretin veya cihazınızdan görsel yükleyin.
2. **Eraser** aracını seçip silmek istediğiniz nesneyi boyayın. İsterseniz bölgenin neyle doldurulacağını yazın. **Undo**, **Redo**, `⌘/Ctrl+Z`, `⌘/Ctrl+Shift+Z` veya fırça boyutu ayarını kullanabilirsiniz. Sonucu üretmek için **Erase selected area** seçeneğine basın.
3. Outpaint için **Generation frame** aracını seçin, kareyi görselin kenarından dışarı taşıyın, isterseniz eklenecekleri yazın ve **Outpaint** seçeneğine basın.
4. Sonucu PNG olarak indirin. Nostalgia filigranını Settings bölümünden kapatabilirsiniz. **Download original**, içe aktarılan veya üretilen kaynak dosyayı olduğu gibi indirir.

Üretim zaman alabilir ve Codex CLI'ın ImageGen erişimini gerektirir. Outpaint ve silme işlemleri kaynak görseli ve görsel kılavuz/maskeyi ImageGen'e gönderir. Ayrıntılar: [Gizlilik](docs/PRIVACY.md).

## Depo yapısı

```text
.
├── dall-e-2-nostalgia.html
├── nostalgia_backend.py
├── docs/
│   ├── ARCHITECTURE.md
│   └── PRIVACY.md
├── README.md
├── README.tr.md
├── LICENSE
├── SECURITY.md
└── .gitignore
```

Çalışma sırasında oluşan görseller varsayılan olarak `.nostalgia-data/` altında saklanır ve Git dışında tutulur. Galeri ve geçmiş tercihleri tarayıcının yerel depolamasında tutulur.

## Lisans ve atıf

Projenin özgün kodu ve dokümantasyonu [MIT Lisansı](LICENSE) ile lisanslanmıştır. Bu lisans, telif ve lisans bildirimlerinin korunması koşuluyla yeniden kullanım ve değişiklik yapmaya izin verir. Projeye eklenmiş olabilecek üçüncü taraf logo, marka veya diğer materyallerin haklarını kapsamaz. DALL·E ve OpenAI adları ve markaları ilgili sahiplerine aittir; lisans dosyasındaki kapsam notuna bakın.
