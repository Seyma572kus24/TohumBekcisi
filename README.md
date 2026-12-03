# Tohum Bekçisi

GameUp Türkiye (COP31) için Godot 4 ile yapılmış 3D macera oyunu: üç adanın tohum kristallerini bul,
Hayat Ağacı'na geri getir, adaları yeniden yeşert ve kendi bahçeni kur.

## Otomatik güncelleme
Oyun (`TohumBekcisi.exe`) her açılışta bu deponun `guncelleme/` klasörünü denetler:

- `guncelleme/surum.txt` → `<sürüm> <pck boyutu>`
- `guncelleme/oyun.pck` → oyunun tüm içeriği

Daha yeni bir sürüm varsa paketi indirir ve kendini yeni paketle yeniden başlatır. İnternet yoksa
birkaç saniye içinde mevcut sürümle açılır. Exe hiç değişmediği için Windows SmartScreen uyarısı da
yeniden çıkmaz.

## Lisanslar
Doğa modelleri: Quaternius "Stylized Nature MegaKit" (CC0 1.0).
