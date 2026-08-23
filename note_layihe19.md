# Layihə 19 — Airbnb Qiymətləndirmələri və Qonşuluq üzrə Məşğulluq Analitikası

# Metodologiya
- listings.csv (3818 elan, 92 sütun) və calendar.csv (1,393,570 sətir) yükləndi
- Qiymət sütunları ($ işarəsi) hər ikisində float-a çevrildi
- calendar.csv-də boş qiymətlər (459,028 sətir) əvvəlcə elan üzrə median, sonra ümumi median ilə dolduruldu
- Hər elan üçün doluluq nisbəti hesablandı: bron olunmuş (available=False) günlərin faizi
- Doluluq nisbəti listings-ə birləşdirildi, qonşuluq üzrə orta qiymət/doluluq hesablandı
- Gəlir potensialı: doluluq nisbəti × median qiymət × 365 düsturu ilə hesablandı

# Əsas Tapıntılar
- Ən bahalı qonşuluq (orta qiymətə görə): Southeast Magnolia ($231.71), sonra Portage Bay, Westlake, West Queen Anne, Montlake
- Ən ucuz qonşuluq: Rainier Beach ($68.56), sonra Olympic Hills, South Delridge, Georgetown, North Delridge
- Otaq növünə görə median qiymət: Entire home/apt $126, Private room $69, Shared room $40
- Qiymət mövsümi dəyişir: Yanvarda $127-dən İyul-Avqustda $141-142-yə qalxır, Dekabrda yenidən $133-ə düşür
- Ani sifariş (instant_bookable) olan və olmayan elanlar arasında qiymət və doluluq demək olar eynidir (fərq 1%-dən az)
- Rəylərin sayı ilə doluluq nisbəti arasında praktik olaraq əlaqə yoxdur (r = -0.09)
- Gəlir potensialına görə ən yaxşı qonşuluq South Lake Union-dur (illik orta $28,159) — bu, ən yüksək orta qiymətli qonşuluqdan (Southeast Magnolia) fərqlidir, çünki gəlir həm qiymətdən, həm doluluqdan asılıdır

# Ev Sahibi/Əmlak İnvestoru üçün 5 Fikir
1. South Lake Union, North Beach/Blue Ridge və Montlake ən yüksək gəlir potensialına malikdir — investisiya üçün yalnız ən yüksək qiymətli qonşuluqlara (Southeast Magnolia kimi) deyil, doluluq nisbətinə də baxmaq lazımdır.
2. Yay ayları (İyun-Avqust) qiymətin ən yüksək olduğu dövrdür — yeni ev sahibləri bu dövrdə qiymətlərini artıra bilər, qış aylarında isə (Yanvar-Fevral) rəqabətli qiymətləndirmə düşünülməlidir.
3. Ani sifariş funksiyasının aktivləşdirilməsi doluluğa əhəmiyyətli təsir göstərmir bu datasetdə — bu funksiyaya çox resurs sərf etməyə dəyməz, digər amillərə (qiymət, yerləşmə) fokuslanmaq daha faydalıdır.
4. Rəylərin sayı ilə doluluq arasında əlaqə olmaması göstərir ki, köhnə/çox rəyli elanlar mütləq hazırda ən aktiv olanlar deyil — investorlar cari doluluq göstəricilərinə əsaslanmalıdır, tarixi rəy sayına deyil.
5. Entire home/apt kateqoriyası ən yüksək qiymətlidir (median $126), amma bu, avtomatik ən yüksək gəlir demək deyil — Private room seqmentində daha aşağı investisiya ilə rəqabətli gəlir əldə etmək mümkün ola bilər, xüsusilə yüksək doluluqlu qonşuluqlarda.
