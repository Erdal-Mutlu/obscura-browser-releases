# Obscura Browser dağıtımı

- Bu depoda belgeler ve doğrulama anahtarı bulunur. ZIP ve imza dosyalarını yalnızca GitHub Releases varlıkları olarak yükle. Özel anahtarları, yerel ayarları ve kullanıcı verilerini ekleme.
- Yayımdan önce ZIP imzasını güvenilen açık anahtarla doğrula. Yayımdan sonra paketi oturum açmadan indirip doğrulamayı tekrarla.

## Geliştirmeden önce uzak depoyla eşitleme

- Her geliştirmeden önce çalışma ağacını, dalı ve takip edilen uzak dalı kontrol et. İlgili uzak depodan güncel değişiklikleri `git fetch` ile al. Güvenliyse `git merge --ff-only @{upstream}` ile ilerle. Yeni dalı güncel hedef daldan başlat.
- Yerel çalışmayı ve commit’leri koru. Çakışma veya ayrışma varsa uygun olduğunda güncel uzak daldan ayrı bir çalışma ağacı aç. Kullanıcının değişikliklerini silme, kendiliğinden stash yapma ve geçmişi zorla değiştirme. Uzak depoya erişilemiyorsa bunu belirt.
