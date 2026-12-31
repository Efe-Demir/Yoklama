# Yoklama Defteri

Tek dosyalık (`index.html`) devamsızlık takip uygulaması. GitHub Pages'te yayında: https://efe-demir.github.io/Yoklama/
iPhone'da ana ekrana ekli olarak kullanılıyor. `main`'e push etmek canlıya almak demektir.

## Kurallar

- **Veri kaybı olmasın.** Kayıtlar telefonda localStorage'da: `yoklama_v1` (dönemler, dersler ve kayıtlar) ve `yoklama_cloud` (repo + token). Bu anahtarları ve veri yapısını bozma. Yapı değişecekse eski veriyi otomatik dönüştür.
- **Yedek mantığını bozma.** Yedekler private `Efe-Demir/yoklama-data` reposuna gider: `data.json` ve `yedek/YYYY-MM-DD.json`. O repoya elle dokunma, uygulama kendisi yazar.
- **Bu repo public.** Token veya kişisel kayıt commit etme.
- Tek dosya kalsın. Framework veya build adımı ekleme.
- Arayüz Türkçe ve mobil öncelikli. Açık ve koyu tema çalışmaya devam etsin.
- **Kodu basit tut.** İşi gören en kısa ve okunur çözümü yaz, hazır tarayıcı fonksiyonu varsa onu kullan. Basit iş için fazladan katman veya yüz satırlık kod ekleme.
- **Güvenlik açığı bırakma.** Kullanıcıdan veya yedekten gelen metni ekrana `esc()` ile bas. Yeni ayar alanını `okData()` kontrolüne ekle. Token ekrana, yedeğe veya konsola yazılmaz.
- Onay almadan istenenin dışında bir şey değiştirme.
- Her push'ta `index.html` içindeki `VERSION` sayısını ve tarihini artır. Ayarlar sayfasının altında görünür, telefona güncelleme geldi mi oradan anlaşılır.
- Push etmeden önce:
  1. Sayfayı tarayıcıda aç, konsol hatası olmadığını ve eski kayıtların doğru yüklendiğini kontrol et.
  2. Şunları da dene: eski biçim kayıt, boş uygulama, bozuk ve zararlı yedek dosyası, geçersiz girişler, sayfayı yenileme, telefon genişliği, iki tema.
  3. **Her yeni özellikte yan etki testi yap.** Sadece yeni özelliği değil, dokunduğu her yeri de dene: bütün ekranlar ve paneller, iki tema, 320 px genişlik, yenileme, geri alma, yedek alıp yükleme, dolu hafıza, eski kayıt. Sonra eski testlerin hepsini baştan çalıştır.
  4. Ne değiştiğini söyle ve onay al.

## Veri yapısı

`yoklama_v1`:

```
{
  history:  { "<ders id>": { course, weeks: { "<hafta no>": saat }, attendedBase, limit } },
  entries:  { "YYYY-MM-DD": { date, week, savedAt, items: { "<ders id>": { sched, attended, status, off } } } },
  settings: { id, name, start, weeks, track, holidays: [{ start, end, name, from }], courses: [ { id, name, slots: [{ day, start, h, lab }], mode, pct, pctWeeks, limit, off, deleted, old }  ] },
  terms:    [ { history, entries, settings } ]
}
```

- Üstteki `history`, `entries` ve `settings` **aktif döneme** aittir. Diğer dönemler `terms` içinde aynı yapıyla durur.
- `history.weeks`: haftalık tablodan elle girilen devamsızlık saatleri.
- `history.attendedBase` ve `history.limit`: **eski alanlar, hesapta kullanılmaz.** Silme. `limit` taşınırken ders ayarına kopyalanır.
- `items.status`: `on` (ders yapıldı) veya `off` (ders yok). `items.off`: `drop`, `present` veya `absent`. Yoksa `drop` sayılır.
- `settings.start`: 1. haftanın pazartesisi. `settings.track`: günlük takibin başladığı gün. Ekranda sorulmaz, başlangıç tarihi değişince onunla aynı olur (2026 Güz hariç, orada takip dönem ortasında başladı).
- `courses.id` hiç değişmez, kayıtlar buna bağlıdır. Ad değişince sadece `name` değişir.
- `slots.lab`: `true` ise o saat lab'dır, yoksa derstir. Lab kayıtları `entries.items` içinde `"<ders id>~lab"` anahtarıyla durur.
- `courses.deleted`: silinen ders. Kayıtları durur, geri alınabilir.
- `courses.old`: `[{ until, slots }]`, `until` gününden önce geçerli olan eski program. Program dönem ortasında değişmediyse yoktur.
- `courses.mode`: `pct` (yüzde) veya `hours` (elle saat). `courses.off`: "Ders yok" için hazır gelen şık.

Diğer anahtarlar: `yoklama_cloud`, `yoklama_gcal` (Google Takvim linki `url`, son gönderilen liste `sent`, zamanı `last`), `yoklama_calmode` (takvim görünümü), `yoklama_tema` (`light` / `dark`; "Otomatik" seçiliyse yoktur, telefonun ayarı geçerlidir), `yoklama_v1_eski` (yeni yapıya geçmeden önceki kaydın kopyası), `yoklama_v1_bozuk` (okunamayan kaydın kopyası).

`yoklama_cloud` alanları: `repo`, `token`, `last` (son tam yedek), `lastDay`, `prunedDay`, `dirty` (yedeklenmemiş değişiklik var), `trying` ve `wrote` (bu cihazın yazmayı denediği ve yazdığı `savedAt`).

### Bulut yedeği kuralları

- Aynı anda tek yedek çalışır, sırada bekleyen varsa bitince yeniden alınır. Yarım kalan yedek uygulama açılınca veya öne gelince tamamlanır.
- Buluttaki `savedAt` bu cihazın bildiğinden yeniyse üzerine yazılmaz. Uyarı çıkar, kullanıcı ya geri yükler ya da "Bu cihazdakini buluta yaz"a basar.
- Yedek sürerken ayar değişmiş olabilir, bu yüzden `patchCloud()` sadece kendi alanlarını yazar.

### Google Takvim

- Tek yönlüdür: uygulama → kullanıcının kendi Apps Script'i → kullanıcının var olan "Lesson" takvimi. Kullanıcı bu takvime kendi çalışma saatlerini de yazar, onlara dokunulmaz. Dersler "MECE 303 Ders" gibi adlandırılır. Script'in metni koddaki `GCODE`'dur, kullanıcı onu kendi Google hesabına bir kere yapıştırır.
- `calList()` bütün dönemlerin derslerini verir, geçmiş dahil. Bunun için dönemleri sırayla aktif yapıp eski haline döndürür. Tatil, "Ders yok" ve hiç girilmeyen ders listede olmaz, bu yüzden Google'dan da silinir. Liste değişmediyse gönderilmez.
- Script sadece açıklaması "Yoklama Defteri" olan etkinliklere dokunur.
- Link şifre gibidir: yedeğe, konsola ve repoya yazılmaz. `GCODE` değişirse kullanıcının Google'da yeni sürüm dağıtması gerekir, mecbur kalmadıkça değiştirme.

### Eski kayıtlar

`settings` içermeyen kayıt veya yedek eski biçimdir. `applyData()` onu koddaki `LEGACY` programıyla 2026 Güz dönemine çevirir ve diğer dönemlere dokunmaz. Bu yüzden `LEGACY` silinmemeli.

Kaydetme, bulut yedeği ve dosya yedeği `snapshot()` kullanır; yükleme ve geri yükleme `applyData()` kullanır. Yeni alan eklenirse bu ikisi güncellenir. Tamamen boş uygulama buluta yazmaz, yoksa dolu yedeğin üstüne boş kayıt yazılırdı.

## Ayarlar

`applySettings()` aktif dönemden `COURSES`, `TERM_START`, `TRACK_FROM` ve `WEEKS` değerlerini kurar. Bir günün programı `slotsOf(gün)` ve `schedOf(gün)` ile bulunur. Dersler ve dönemler uygulamadaki "Dersler" ve "Dönem" düğmelerinden düzenlenir, koda ders eklenmez.

Gün 05:00'te değişir: gece 05:00'ten önce uygulama hâlâ önceki günü "bugün" sayar (`logicalToday`). Uygulama açık kalırsa `wake()` gün değişince ekranı yeniler.

## Hesap nasıl yapılıyor

Hepsi `compute()` içinde, birimi saat.

### 1. Devamsızlık

```
devamsızlık = haftalık tablodaki sayılar + günlük kayıtlarda (ders saati − girilen saat)
```

Haftalık tabloda bir hücre değişince, o haftanın günlük kayıtlarından gelen kısım korunur ve sadece fark `history.weeks`'e yazılır.

Elle yazılan saat haftanın işaretlenmemiş derslerine ait sayılır. Gün sonradan işaretlenince `saveDay()` o kadarını `history.weeks`'ten düşer, aynı saat iki kez sayılmaz. Örnek: haftada 3 saatlik derse çeteleden 3 yazıldı, sonra o gün "girmedim" yapıldı: toplam 3 kalır, 6 olmaz. "Girdim" yapılırsa 0 olur.

### 2. Programdaki saat

İlk haftadan bugüne kadar ders programı gün gün toplanır. İlk hafta da dahildir.

- Dönemin son haftasından sonrası sayılmaz. Dönem dışında kalan kayıtlar da hesaba katılmaz, uygulama bunu üstte uyarı olarak gösterir.
- Bugün ve sonrası, ders ders bakılır: sadece kaydı girilmiş ders sayılır.
- Haftalık takvimde gün başlığı o günün bütün derslerini, ders kutusu sadece o dersi açar. Tek ders kaydedilince günün diğer dersleri işaretlenmemiş kalır, gün "İşaretlenmemiş günler"de durur.
- Geçmişte işaretlenmemiş günler sayılır, yani o derslere girilmiş kabul edilir.
- Tatil günlerinde program boş kabul edilir: saat sayılmaz, işaretleme istenmez. O güne kayıt girilmişse kayıt yine sayılır. Hak değişmez. `from` varsa yarım gündür: sadece o saatten sonra başlayan ders saatleri düşer.
- Program dönem ortasında değiştiyse her gün, o tarihte geçerli olan programa göre sayılır. "Tüm dönem" seçilirse geçmişteki işaretlenmemiş günler de yeni programa göre sayılır.
- Kaydı olan günde programdaki değil kayıttaki ders saati geçerlidir.

### 3. Girilen ders

```
girilen = programdaki saat − devamsızlık   (0'ın altına inmez)
```

Bugün ekranındaki kutuda "Girilen 42/56" gibi görünür. Sağdaki sayı (`all`) bütün dönemin ders saatidir, tatiller ve "Saatten düş" çıkarılır. Derse dokununca açılan panelde sağlama satırı vardır: girilen + kaçan + kalan = toplam. Bu satır ana ekrana konmaz.

Ayrı toplanmaz. Ayrı toplanırsa tablodan düzeltme yapıldığında aynı saat iki kez sayılır.

### 4. Hak ve kalan

Her ders için ayrı seçilir:

| Seçenek | Hesap | Örnek (haftada 4 saat) |
|---|---|---|
| Yüzdeyle hesapla | haftalık saat × hafta × yüzde, aşağı yuvarlanır | 4 × 12 × %30 = 14,4 → 14 saat |
| | | 4 × 14 × %30 = 16,8 → 16 saat |
| | | 4 × 12 × %60 = 28,8 → 28 saat |
| Saat gir | yazılan sayı | 21 saat |

Yüzde hesabı dersin en son programındaki haftalık saati kullanır. Haftalık saat dönem ortasında değişirse hak da yeni saate göre hesaplanır.

Yeni derste varsayılan %30 ve 12 haftadır. Buradaki hafta sayısı dönemin hafta sayısından bağımsızdır.

```
kalan = hak − devamsızlık
```

Kutu rengi: kalan ≤ 2 ise kırmızı, kalan ≤ hakkın yarısı ise sarı, diğer durumda yeşil. Hak aşılırsa sayı eksi görünür.

Derse dokununca çıkan "N kez daha gelmeyebilirsin" yazısı: bugünden sonraki işaretlenmemiş ders günleri sırayla toplanır, kalan hakkı aşmadan kaç tanesi sığıyorsa o yazılır.

Takvimde gelecek derse dokunmak "gelmezsem ne olur" hesabıdır, kendisi hiçbir şey kaydetmez. Altında çıkan "Gelmeyeceğim" (0 saat girildi) ve "Ders iptal" ("Ders yok", ders ayarındaki şıkla) düğmeleri seçili dersleri kaydeder.

### 5. Lab

Lab zorunludur, devamsızlık hakkı yoktur. Dersten ayrı sayılır: dersin haftalık saatine, hakkına, devamsızlığına, çeteleye ve ana sayfadaki kutuya katılmaz. Sadece derse dokununca açılan panelde görünür. İşaretleme, takvim ve Google'da "MECE303 Lab" diye ayrı çıkar.

Bir saatin türü değişince `saveCourse()` o güne girilmiş kaydı yeni türüne taşır. Aynı gün hem ders hem lab varsa eski kayıt olduğu gibi kalır.

### 6. "Ders yok" şıkları

Dersten derse değiştiği için "Ders yok" seçilince üç şık çıkar. Hazır gelen şık ders ayarından belirlenir. Örnek: programda 52 saat, devamsızlık 26, girilen 26 iken işaretlenmemiş 3 saatlik bir gün "Ders yok" yapılıyor:

| Şık | Ne olur | Programdaki | Devamsızlık | Girilen |
|---|---|---|---|---|
| Saatten düş | Ders hiç olmamış sayılır | 49 | 26 | 23 |
| Geldi say | O saatlere girilmiş sayılır | 52 | 26 | 26 |
| Devamsızlık say | O saatler devamsızlığa yazılır | 52 | 29 | 23 |

Hiçbiri hakkı değiştirmez.

## Tasarım

Renkli kutular ve çetele. Alt sekmeler: Bugün, Takvim, Dönem, Ayarlar. Ekranlar sade kalsın, ayrıntı dokununca açılsın.

- Tasarım değişikliği önce görsel demo olarak gösterilir, onaydan sonra koda geçer.
- Çetelede kırmızı çizgi kaçırılan 1 saat, yeşil nokta eksiksiz girilen haftadır. 5 saatten fazlası sayı olarak yazılır. Tatile denk gelen ders kutusu taralıdır.
- Takvim parmakla kaydırılır. Bulut yedeği 3 gündür alınamadıysa Bugün ekranında uyarı çıkar.
- Renkler `:root` içindeki değişkenlerden gelir, açık ve koyu tema birlikte güncellenir. Yeşil = girdim veya rahat, sarı = kısmen veya dikkat, kırmızı = devamsızlık veya sınırda.
- Dokunulan alan en az 44 px olsun. Paneller `sheet()` ile açılır.
- Kaydeden her işlem `saved('…')` ile "Geri al" gösterir, hafıza doluysa "Kaydedilemedi" yazar. `saveLocal()` bir önceki hali tutar, `undo()` onu geri yükler.

## Kontrol örnekleri

`compute()` değişince şunları doğrula (MATH380, haftada 4 saat, "ders yok" kaydı olmadan):

| Durum | Beklenen girilen |
|---|---|
| 9 Aralık 2026, o günün kaydı girilmiş, devamsızlık 25 | 27 |
| Aynı durum, tablodan devamsızlık 1 artırılmış | 26 |
| 31 Aralık 2026, devamsızlık 25 (programdaki saat en fazla 14 × 4 = 56) | 31 |

Excel çıktısındaki "Girilen Saat" de `compute()` sonucunu kullanır.
