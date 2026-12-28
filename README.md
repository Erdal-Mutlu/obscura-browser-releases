# Obscura Browser

SwiftUI ve WebKit ile geliştirilen macOS tarayıcısı. Bir sekmeyi Codex ile paylaşabilir, kontrolü geri alabilir ve aynı sayfada çalışmaya devam edebilirsin. Paylaşım ilk kurulumda kapalıdır.

**[Son kararlı sürümü indir](https://github.com/Erdal-Mutlu/obscura-browser-releases/releases/latest)** · Apple Silicon · macOS 14 veya üzeri

## İlk kurulum

1. Sürümün **Assets** bölümünden `Obscura-Browser-macOS-arm64.zip` ile aynı adlı `.zip.sig` dosyasını indir. GitHub’ın oluşturduğu kaynak arşivleri yalnızca bu dağıtım deposunun belgelerini içerir.
2. ZIP’i açmadan önce aşağıdaki adımlarla imzayı doğrula. Mevcut kurulumun varsa tarayıcıdaki **Güncelle** düğmesini kullan.
3. ZIP’ten çıkan `Obscura Browser.app` dosyasını kendi kullanıcı klasöründeki `~/Applications/` dizinine taşı. Güncelleyici bu konumu kullanır.

Paketin Ed25519 imzası projeye aittir. Uygulama yerel macOS imzası taşır. Apple Developer ID imzası ve Apple noter onayı bulunmadığından macOS açılışı engelleyebilir. [Apple’ın uygulama güvenliği kılavuzu](https://support.apple.com/tr-tr/102445)

## İmzayı doğrulama

Güvendiğin bir kopyadaki [UpdateKey.pub](UpdateKey.pub) dosyasını indirdiğin ZIP ve imza ile aynı dizine yerleştir. Mevcut uygulamada anahtar `Contents/Resources/UpdateKey.pub` konumundadır. Terminal’de o dizinde çalıştır. Swift için Xcode Command Line Tools gerekir.

```sh
swift - <<'SWIFT'
import CryptoKit
import Foundation
func read(_ name: String) throws -> Data {
    try Data(contentsOf: URL(fileURLWithPath: name))
}
let name = "Obscura-Browser-macOS-arm64.zip"
let text = try String(contentsOfFile: "UpdateKey.pub", encoding: .utf8)
guard let bytes = Data(base64Encoded: text.trimmingCharacters(in: .whitespacesAndNewlines)),
      let key = try? Curve25519.Signing.PublicKey(rawRepresentation: bytes),
      try key.isValidSignature(read(name + ".sig"), for: read(name))
else { print("İmza doğrulanamadı. Kurulumu durdur."); exit(1) }
print("İmza doğrulandı.")
SWIFT
```

## Ayarlar ve gezinme

**… → Ayarlar** ile ayrı pencereyi açabilirsin. Favoriler, Geçmiş ve İndirilenler de bu pencerede açılır. **Geri** ve **İleri** ile önceki bölümlere ve klasörlere dönebilirsin. Bu pencere öndeyken **Kapat** veya **⌘W** onu kapatır. Tarayıcındaki açık sekme yerinde kalır.

Google Görseller’de önizleme algılandığında **Önizlemeyi kapat** düğmesi görünür. **Geri** ve **Esc** de arama sonuçlarına döner. Algılama Google’ın sayfa düzenine bağlıdır.

## Güncellemeler

Obscura 3.0, açılışta ve ardından yaklaşık saatte bir bu deponun son kararlı sürümünü sorgular. 2.3 ve 2.4 serilerinde aralık yaklaşık 15 dakikadır. GitHub hesabı gerekmez. Paket ve imza doğrulandıktan sonra normal pencerede adres çubuğunun sağında **Güncelle** görünür. Elle kontrol için **Obscura Browser → Güncellemeleri denetle** seçeneğini kullan.

Normal çıkışta otomatik kurulum varsayılan olarak açıktır. Uygulama menüsünden veya Ayarlar’dan kapatabilirsin. Bu seçim yeni sürüm denetimlerini etkilemez. 3.0.4’ten itibaren GitHub API kotası dolduğunda güncelleyici aynı deponun resmî sürüm bağlantısını kullanır. Paket ve imza kontrolleri değişmez.

### Güncellemelerde oturumu koruma

3.0.3’ten itibaren **Güncellemelerde oturumu koru** seçeneği, kayıtlı bir tercihin yoksa varsayılan olarak açıktır. Daha önce kapalı olarak kaydettiysen kapalı kalır. Uygulama menüsünden veya güncelleme onay penceresinden değiştirebilirsin.

**3.0.1 veya 3.0.2’den geçerken** oturumlarını korumak istiyorsan güncellemeden önce bu seçeneği işaretle. Kaydı kapanan sürüm oluşturur. 3.0.0 ve daha eski sürümler bu özelliği desteklemez.

Bu seçenek açıkken Obscura, doğrulanmış bir güncelleme kurulduğunda mevcut oturum çerezlerini bu Mac’in Anahtar Zinciri’nde şifreli saklar. Kayıt hedef sürümün ilk açılışında, 10 dakika içinde bir kez kullanılabilir. Güncelleme olmadan çıkarsan geçici çerezler sona erer. Gizli pencereler, silinmiş çerezler, `sessionStorage` ve form içerikleri taşınmaz. macOS tekrar izin isteyebilir. Siteler oturumu kendi kurallarına göre sonlandırabilir.

### Özel başlıklı siteler ve SSO

Kişisel profilde özel başlık kullanan her alan adının ayrı bir çerez deposu vardır. Sunucunun kalıcı çerezleri Anahtar Zinciri’nde saklanır. Başlık eklemek, değiştirmek veya silmek o sitenin çerezlerini temizler. **Site başlıkları** bölümünde bir kayıt seçerek yalnızca çerezleri de temizleyebilirsin.

Başlıklı site seni başka bir HTTPS giriş sayfasına yönlendirirse önce alan adını kontrol et. **Girişe devam et** ile açılan sekme Kişisel profildeki mevcut sağlayıcı oturumunu kullanabilir. Kaynak sitenin başlıkları ve çerezleri sağlayıcıya gönderilmez. Tek sağlayıcı ve özgün siteye GET ile dönüş desteklenir. POST ile dönen veya birden çok sağlayıcı kullanan girişler tamamlanamayabilir.
