# Tələbə nəticələrinin təhlili — Qısa hesabat (Qrup 3)

**Universitet:** Qarabağ Universiteti · Biznes və İqtisadiyyat fakültəsi  
**Fənn:** Rəqəmsal Texnologiyalar və Proqramlaşdırma (Payız 2026)  
**Komanda:** Faxrəddin İsgəndərov, Sadiq Cəfərov, Gülay Verdiyeva, Kamal Məmmədli, Cəfər Rəhimov

---

## 1. Məqsəd və verilənlərin təmizlənməsi

Bu layihədə uydurma tələbə verilənlərindən ibarət `qrup3_telebeler.csv` cədvəli üzərində iki qrupun (**Qrup 101** və **Qrup 102**) nəticələrini müqayisə etdik və imtahan balının `quiz`, `davamiyyet` və `layihe` ballarından nə dərəcədə proqnozlaşdırıla bildiyini yoxladıq.

İlkin yoxlamada faylda **61 sətir və 6 sütun** var idi. Orijinal fayla toxunmadan surəti üzərində dörd düzəliş etdik:

- **Dublikat (61 → 60):** `Fidan` adlı tələbənin eyni qeydi iki dəfə yazıldığı üçün 1 təkrar sətir silindi.
- **Qrup yazılışı:** `qrup` sütunundakı 5 fərqli yazılış (`qrup 101`, `Qrup 102 `, `Qrup  101` və s.) standartlaşdırılaraq yalnız `Qrup 101` və `Qrup 102` saxlanıldı.
- **Boş hədəf balı (60 → 59):** `Kamran` adlı tələbənin imtahan balı boş (`NaN`) idi; imtahan hədəf sütun olduğu üçün onu 0 və ya orta balla doldurmadıq, sətri sildik.
- **Həddən kənar dəyərlər (59 → 57):** `Tural 2` (`quiz = -3`, hədd 0–20) və `Cavid` (`davamiyyet = 40`, hədd 0–10) sətirləri qeyri-real ölçmə olduğu üçün çıxarıldı.

Təmizlənmiş **57 tələbəlik** cədvəl ayrıca `qrup3_temiz.csv` faylına, xülasə cədvəlləri isə 3 vərəqli `qrup3_hesabat.xlsx` faylına yazıldı.

---

## 2. Əsas təhlil və qrafik nəticələri

| Göstərici | Qrup 101 | Qrup 102 | Ümumi (Cəmi) |
| :--- | :---: | :---: | :---: |
| Tələbə sayı (təmiz) | 30 | 27 | **57** |
| Orta yekun bal / Median | 66.60 / 68.0 | 64.70 / 65.0 | **65.70 / 66.0** |
| Maksimum yekun bal | 90 | 94 | **94** |
| Keçən / Kəsilən (≥ 50) | 25 / 5 (83.3%) | 21 / 6 (77.8%) | **46 / 11 (80.7%)** |

- **Hərf paylanması:** `B`, `D`, `E` və `F` qiymətlərinin hər birini **11 tələbə**, `C` qiymətini **10 tələbə**, ən yüksək `A` qiymətini isə cəmi **3 tələbə** alıb.
- **Qrupların fərqi:** `Qrup 101` orta balda 1.90 bal üstün və daha sabitdir, lakin `Qrup 102`-də balların yayılması daha genişdir və kursun ən yüksək iki nəticəsi — `Rəşad` (94 bal, A) və `Elçin 2` (92 bal, A) — bu qrupdadır.
- **Korrelyasiya (Seaborn qrafikləri):** İmtahan balı ilə ən güclü müsbət əlaqə `layihe` (**r = 0.74**) və `quiz` (**r = 0.74**) ballarındadır; `davamiyyet` ilə əlaqə bir qədər zəifdir (**r = 0.65**).

---

## 3. İmtahan balının proqnoz modeli

Verilənləri **75% öyrətmə** (42 tələbə) və **25% test** (15 tələbə) hissəsinə böldük (`random_state=42`) və xətti reqressiya modeli qurduq:

- **Modelin dəqiqliyi:** Test dəstində orta mütləq xəta **MAE = 4.59 bal** oldu. Yalnız orta balı (32.83) proqnoz verən baza modelin xətası isə **7.43 bal** idi — yəni modelimiz bazadan **2.84 bal (38%)** daha dəqiq işləyir.
- **İzah gücü:** **R² = 0.55** göstərir ki, imtahan balındakı fərqlərin 55%-i semestr içi ballarla izah olunur, qalan 45%-i isə cədvəldə olmayan amillərdən asılıdır.
- **Əmsallar:** Digər ballar sabit qaldıqda `+1 quiz` imtahan proqnozunu **+1.02 bal**, `+1 layihe` **+0.78 bal**, `+1 davamiyyet` isə **+0.41 bal** artırır (sərbəst hədd: **6.49**).

---

## 4. Məhdudiyyətlər, etika və AI qeydi

- **Davamiyyət səbəbdirmi?** 0.65 korrelyasiya davamiyyətin birbaşa balı artırdığını sübut etmir; çox güman ki, dərsə məsuliyyətlə yanaşan tələbələr həm müntəzəm iştirak edir, həm də imtahana yaxşı hazırlaşırlar.
- **Seçim ölçüsü:** 57 tələbə (testdə cəmi 15 nəfər) nəticələri bütün universitetə ümumiləşdirmək üçün kifayət deyil.
- **Sərhəd həssaslığı (±1 bal):** Keçid həddi 50-də **11 nəfər** kəsilir; hədd 49-a endirilsə **9 nəfər** (`Leyla 2` və `Aynur 2` keçər), 51-ə qaldırılsa **13 nəfər** (`Murad 2` və `Əfsanə 2` kəsilər) olar.

> **Etika qeydi:** Bu model yalnız tədris məlumatlarını təhlil etmək məqsədi daşıyır; onun əsasında tələbələr haqqında qiymət, kəsilmə və ya təqaüd qərarı vermək yolverilməzdir.

> **AI istifadəsi:** Kodun strukturlaşdırılması və mərhələlərin yoxlanılmasında AI köməkçisindən dəstək alınıb; bütün kodlar qrup üzvləri tərəfindən Google Colab-da sınaqdan keçirilib və rəqəmlər birbaşa koddan (`f-string`) götürülüb.

---

**Mənbələr:**  
1. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.), O'Reilly Media, Fəsil 5, 7, 9.  
2. Downey, A. B. (2024). *Think Python* (3rd ed.), O'Reilly Media, Fəsil 4–6.  
3. OpenStax (2024). *Introduction to Computer Science*, §1.3, §8.6, §14.3.
