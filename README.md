# ytm-sync

> **Not:** Bu proje büyük ölçüde **vibecode** ile, yani bir yapay zekâ asistanıyla (Claude) konuşarak yazıldı.
> Kod satır satır elle yazılmadı ve kapsamlı biçimde denetlenmedi. Kendi sorumluluğunuzda kullanın,
> kullanmadan önce kodu okuyun. Hata ve kusur beklenir.

YouTube (Music) çalma listelerini yerel bir klasörle (`~/Music/<liste adı>/`) eşitleyen tek dosyalık Python betiği.
Pip bağımlılığı yok. `yt-dlp` gerekir (ve ses dönüşümü için `ffmpeg`; bildirimler için isteğe bağlı `notify-send`).

    ytm-sync                 # ayarlardaki listeleri bir kez eşitle
    ytm-sync URL...          # yalnızca verilen listeleri eşitle
    ytm-sync --izle          # sürekli çalış, her `aralik` saniyede bir eşitle
    ytm-sync --kuru          # hiçbir şey indirme/silme, ne yapılacağını yaz
    ytm-sync --yeniden-dene  # indirilemeyenleri 24 saati beklemeden yeniden dene

## Nasıl çalışır
- Dosyalar `Sanatçı - Başlık [video-kimliği].opus` biçiminde adlandırılır. Listede olup klasörde olmayanlar
  indirilir, listeden çıkanlar **silinir**. Kimliği olmayan dosyalara dokunulmaz.
- Liste alınamazsa ya da boş gelirse hiçbir şey silinmez.
- Sıra, klasördeki `<liste adı>.m3u8` dosyasında tutulur. Liste yeniden adlandırılırsa klasör de adlandırılır.
- İndirilemeyen şarkılar (bölgesel kısıt, silinmiş video) 24 saatte bir yeniden denenir.

## Ayarlar
`~/.config/ytm-sync/ayarlar.toml` (yoksa örneği oluşturulur, her turda yeniden okunur):

    listeler = ["https://music.youtube.com/playlist?list=PL..."]
    klasor   = "~/Music"
    aralik   = 900          # --izle'de tur arası, saniye
    bicim    = "opus"       # opus, m4a, mp3, flac, best
    bildirim = true
    # Gizli listeler / beğenilenler için oturum gerekir:
    # tarayici = "firefox:/profil/yolu"      ya da
    # cerez_dosyasi = "~/.config/ytm-sync/cookies.txt"

## Uyarı
Yalnızca kendi listelerinizi ve indirme hakkınız olan içeriği eşitleyin. YouTube kullanım koşullarına
uymak sizin sorumluluğunuzdadır.
