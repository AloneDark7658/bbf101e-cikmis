# BBF101E Vize — Çıkmış Sorular (hafızadan)

Sınavdaki 55 soruyu hatırladığımız kadarıyla birlikte topluyoruz. Kimse sorunun kaçıncı olduğunu hatırlamıyor, o yüzden sorular **bölüme göre** toplanıyor. Herkes bildiği kısmı yazıyor, diğerleri eksiği tamamlıyor.

**📄 Güncel PDF:** https://github.com/AloneDark7658/bbf101e-cikmis/releases/download/son-surum/cikmis-sorular.pdf
(Her değişiklikten 1-2 dakika sonra kendiliğinden güncellenir.)

| Bölüm | Sınavda | Tür | Klasör |
|---|---|---|---|
| 1 | 1–40 | Çoktan seçmeli (A/B/C/D) | `sorular/bolum1/` (40 dosya) |
| 2 | 41–50 | Doğru / Yanlış | `sorular/bolum2/` (10 dosya) |
| 3 | 51–55 | Çoktan seçmeli (A/B/C/D) | `sorular/bolum3/` (5 dosya) |

> ⚠️ Dosya numarası (`bolum1/07.tex`) **sınavdaki soru numarası değil**, sadece boş bir yer. Sınavdaki numarayı biliyorsan dosyadaki `\sinavno{}` içine yaz.

---

## Bir soru hatırladım, ne yapayım?

1. **Önce PDF'e bak:** Soru zaten eklenmiş mi? Eklenmişse o dosyayı aç ve eksiğini tamamla (PDF'te her sorunun sağ üstünde dosya yolu yazıyor).
2. **Eklenmemişse:** O bölümün **ilk boş dosyasını** aç (PDF'in başındaki tabloda **gri kutular** boş dosyalar).

### Yol 1: LaTeX bilmiyorum / uğraşmak istemiyorum
**Issues → New issue → "Bir soru hatırlıyorum"** formunu doldur. Bölümü seç, hatırladığını yaz, biri dosyaya işler.

### Yol 2: Dosyayı doğrudan düzenle (tarayıcıdan, kurulum yok)
1. Dosyayı aç (ör. `sorular/bolum1/07.tex`).
2. Sağ üstteki **kalem (✏️) ikonuna** bas.
3. Sadece **süslü parantezlerin `{ }` içini** doldur.
4. **Commit changes…**'e bas, kısa bir açıklama yaz (ör. "bölüm 1: eğik düzlem sorusu"), onayla.
   - Repoda yetkin yoksa GitHub otomatik "fork + Pull Request" açar, o da olur. Biri onaylar.
5. Birkaç dakika sonra PDF güncellenir. Commit'in yanında **yeşil tik ✅** varsa sorun yok. **Kırmızı ❌** görürsen LaTeX bir yerde bozulmuştur (genelde kapanmamış bir `}` ya da kaçırılmamış `%`, `&`, `_`).

> Aynı dosyayı aynı anda iki kişi düzenlerse ikincisi hata alır. Sayfayı yenileyip tekrar dene ya da bir sonraki boş dosyayı al.

---

## Dosya nasıl doldurulur? (örnek)

```latex
% Sınavdaki numarasını biliyorsan yaz, bilmiyorsan boş bırak
\sinavno{}

% Durum: eksik / tamam
\durum{eksik}

\soru{
  A block of mass $m = 2\,\text{kg}$ slides down a frictionless incline of angle $30^\circ$.
  What is its acceleration?
}

\siklar
  {$4.9\ \text{m/s}^2$}   % A
  {$9.8\ \text{m/s}^2$}   % B
  {}                      % C  <- hatırlamıyorsan boş bırak
  {$2.45\ \text{m/s}^2$}  % D

\cevap{A}

\notlar{C şıkkını hatırlayan var mı? Açı 30 mu 45 mi emin değilim.}
```

Doğru/Yanlış sorularında (`bolum2/`) şık yok, sadece:

```latex
\cevap{Doğru}      % ya da Yanlış, ya da ?
```

### Durum ne demek?
| Durum | Anlamı | PDF'teki renk |
|---|---|---|
| (soru metni boş) | Dosya boş, yeni soru buraya yazılabilir | ⬜ gri |
| `eksik` | Bir kısmı var, tamamlanması lazım | 🟧 turuncu |
| `tamam` | Soru + şıklar + cevap hazır | 🟩 yeşil |

Boş dosyalar PDF'te görünmez, sadece tabloda gri kutu olarak durur.

### Emin değilsen
- Cevabı bilmiyorsan `\cevap{?}` bırak.
- Farklı hatırlayan varsa onu silme, `\notlar{...}` içine yaz: *"Bence B değil C, çünkü..."*
- Aynı sorunun iki ayrı dosyaya yazıldığını görürsen birini diğerine birleştir, fazlasının `\soru{...}` içini boşalt.

---

## Mini LaTeX kopya kağıdı

| İstediğin | Yaz |
|---|---|
| Formül | `$F = ma$` |
| Üs / indis | `$x^2$`, `$v_0$` |
| Kesir | `$\frac{a}{b}$` |
| Karekök | `$\sqrt{2gh}$` |
| Vektör | `$\vec{F}$` |
| Yunan harfleri | `$\alpha, \theta, \omega, \Delta$` |
| Derece | `$30^\circ$` |
| Birim | `$9.8\ \text{m/s}^2$` |
| Yüzde işareti | `\%` |
| `&`, `_`, `#` | `\&`, `\_`, `\#` |
| Yeni paragraf | boş bir satır bırak |

`%` ile başlayan satırlar yorumdur, PDF'te görünmez.

---

## Bilgisayarda derlemek istersen (isteğe bağlı)
Gerek yok, GitHub kendisi derliyor. Yine de TeX Live / MiKTeX kuruluysa:
```
latexmk -pdf cikmis-sorular.tex
```
