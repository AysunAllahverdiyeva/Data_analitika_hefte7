# Layihə 20 — Netflix Kontent Portfeli Təhlili və Strategiya Məlumatları

# Metodologiya
- netflix_titles.csv yükləndi (8807 başlıq, 12 sütun); director, cast, country sütunlarındakı boş dəyərlər "Naməlum" ilə dolduruldu
- date_added datetime-a çevrildi, year_added və month_added çıxarıldı (10 sətirdə tarix boş qaldı)
- İl × növ pivot cədvəli quruldu, faizə çevrilərək Film/TV Show strategiya dəyişikliyi göstərildi
- listed_in sütunu vergüllə partladılıb janr tezliyi hesablandı
- country sütunu təmizlənib (boş elementlər süzülüb) partladılaraq ölkə tezliyi hesablandı
- TV şoularının mövsüm sayı duration sütunundan çıxarıldı və qruplaşdırıldı
- Ölkə üzrə orta buraxılış-əlavə il aralığı hesablandı (minimum 5 başlıq şərti ilə)

# Əsas Tapıntılar
- Kataloq tərkibi: 6131 Movie (69.6%), 2676 TV Show (30.4%)
- Strategiya dəyişikliyi: 2015-dən əvvəl Filmlər 68-100% arası, 2021-də TV Show payı 33.7%-ə çatır
- Ən populyar janrlar: International Movies (2752), Dramas (2427), Comedies (1674)
- Ən çox məzmun töhfə verən ölkələr: United States (3690), India (1046), United Kingdom (806)
- TV şoularının 67.0%-i yalnız 1 mövsümdür — məhdud serial meyli güclüdür
- Ən çox istifadə olunan reytinq: TV-MA (3207 başlıq)
- Ən çox məzmun İyul ayında əlavə olunub (827 başlıq)
- Ən köhnə məzmun əlavə edən ölkələr: Hong Kong (orta 13.75 il gecikmə), Poland (10.88), Egypt (10.78); ən təzə: Iceland (0.55 il), Austria (1.0)
- Ən çox başlığa malik rejissorlar: Rajiv Chilaka (22 başlıq, 2 janr), Jan Suter (21 başlıq, 1 janr) — amma janr müxtəlifliyi Suhas Kadav və Marcus Raboy-da daha yüksəkdir (hər biri 3 janr)

# Netflix-in Məzmun Əldə Etmə Strategiyası üçün 5 Fikir
1. TV Show payının 2015-dən 2021-ə qədər 32%-dən 34%-ə doğru davamlı artması göstərir ki, strategiya tədricən seriala doğru sürüşür — bu tempi davam etdirmək üçün investisiya balansı TV Show-a doğru bir az da artırıla bilər.
2. Kataloqun 67%-i 1 mövsümlü TV Show-dur — bu, ya sınaq strategiyası (pilot mövsüm sonra ləğv), ya da çoxsaylı limited-series formatının seçilməsini göstərir; çoxmövsümlü uğurlu seriallara nisbətən investisiya strukturu nəzərdən keçirilə bilər.
3. Hindistan ikinci ən böyük töhfəçi ölkədir (1046 başlıq), amma TV Show payı çox aşağıdır (84 TV Show/962 Movie) — Hindistan bazarında yerli dilli TV Show istehsalına investisiya böyümə potensialı yarada bilər.
4. İyul ayı ən çox məzmun əlavəsi ayıdır — bu, yay tətili ilə üst-üstə düşən strateji buraxılış vaxtı ola bilər; digər aylarda (Fevral kimi ən aşağı, 563) daha çevik buraxılış planlaşdırılması nəzərdən keçirilə bilər.
5. Hong Kong və Poland kimi ölkələr orta hesabla 10+ il köhnə məzmun əlavə edir — bu bazarlarda təzə/orijinal məzmuna keçid, Iceland və Austria kimi (1 ildən az gecikmə) daha sürətli bazarlarla rəqabət qabiliyyətini artıra bilər.
