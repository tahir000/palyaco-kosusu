# Palyaço Koşusu

Chrome'un dinozor oyunundan esinlenen, tarayıcıda çalışan bir koşu oyunu. Zıplayan şey bir palyaço, engeller tweet kartları, her bölümün sonunda ise Türk internet kültürünün klasikleşmiş bir cümlesini sesli olarak söyleyen bir boss var.

**Oyna:** https://KULLANICI-ADIN.github.io/palyaco-kosusu/

## Nasıl oynanır

| Klavye | Dokunmatik |
| --- | --- |
| `Boşluk` / `↑` — zıpla (basılı tutarsan daha yükseğe) | Sağ yarıya dokun — zıpla |
| `↓` — eğil | Sol yarıyı basılı tut — eğil |
| `P` — duraklat, `R` — baştan başla | |

Yerdeki tweet kutularının üstünden zıpla, alçak kuşları atla, yüksek kuşların altından eğil. Bölüm çubuğu dolunca boss geliyor.

## Boss savaşı

Boss meme cümlesini seslendiriyor ve o cümlenin kelimelerini tek tek üstüne fırlatıyor. Kaçtığın her kelime toplanıp ekranın üstünde cümleyi kuruyor; cümle tamamlandığında boss susuyor ve bir sonraki bölüm açılıyor. Beş bölüm, beş meme.

## Teknik

Tek bir `index.html` dosyası. Bağımlılık, derleme adımı, paket yöneticisi yok — Canvas 2D ile çizim, Web Audio ile efektler, Web Speech API ile Türkçe seslendirme. Ekran genişliğine göre iki ayrı düzen kuruyor: masaüstünde geniş, mobilde daha dikey ve iri.

Seslendirme için tarayıcıda Türkçe bir konuşma sesi bulunması gerekiyor; yoksa varsayılan sesle okur. Ses, sağ alttaki düğmeden kapatılabilir.
