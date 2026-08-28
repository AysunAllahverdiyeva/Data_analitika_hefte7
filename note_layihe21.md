# Layihə 21 — Çoxillik Xoşbəxtlik İndeksinin Müqayisəsi və Sürücü Təhlili

# Metodologiya
- 5 illik (2015-2019) World Happiness Report faylları yükləndi; hər ilin fərqli sütun adları standart 11 sütuna (Country, Region, Happiness_Rank, Happiness_Score, GDP_per_Capita, Social_Support, Health_Life_Expectancy, Freedom, Trust_Corruption, Generosity, Dystopia_Residual) çevrildi
- İl sütunu əlavə edilib bütün illər pd.concat ilə tək DataFrame-də (782 sətir) birləşdirildi
- 2018-ci ildə BƏƏ üçün boş qalan Trust_Corruption dəyəri sütun ortalaması ilə dolduruldu
- Region sütunu yalnız 2015/2016-da mövcud olduğu üçün, 2019-cu il üçün Region 2016-cı ilin Ölkə→Region xəritəsi ilə təyin edildi
- Pearson korrelyasiyası, pivot cədvəl və kənar göstərici təhlili pandas/seaborn ilə aparıldı

# Əsas Tapıntılar
- 2015-2019 orta Xoşbəxtlik Balına görə ilk 10: Denmark (7.55), Norway, Finland, Switzerland, Iceland, Netherlands, Canada, Sweden, New Zealand, Australia
- Ən aşağı 10: Burundi (3.08) ən aşağıda, ardınca Central African Republic, Syria, South Sudan, Rwanda, Tanzania, Afghanistan, Togo, Yemen, Madagascar
- Xoşbəxtlik Balı ilə ən güclü korrelyasiya: GDP_per_Capita (r=0.79), Health_Life_Expectancy (r=0.74), Social_Support (r=0.65), Freedom (r=0.55), Trust_Corruption (r=0.40), Generosity (r=0.14, ən zəif)
- 141 ölkə bütün 5 ildə mövcuddur; 2015-2019 ən çox yüksələn — Benin (+1.54), Ivory Coast, Togo, Honduras, Burkina Faso; ən çox düşən — Venesuela (-2.10), Zambia, Zimbabwe, Haiti, Malawi
- Ən yaxşı 20 ölkə arasında region üzrə orta bal: Australia and New Zealand (7.30) ən yüksək, Middle East and Northern Africa (7.00) ən aşağı
- Yüksək Səxavət, aşağı Xoşbəxtlik Balı olan kənar göstəricilər: Myanmar, Haiti, Kenya, Bhutan, Syria və digərləri

# Milli Xoşbəxtliyin Qaynaqları Haqqında 4 Fikir
1. İqtisadi rifah (GDP per Capita) ən güclü sürükləyicidir (r=0.79), lakin tək amil deyil
2. Sağlamlıq (r=0.74) və Sosial Dəstək (r=0.65) demək olar ki, iqtisadiyyat qədər vacibdir
3. Səxavət demək olar ki, heç bir rol oynamır (r=0.14) — fərdi xeyriyyəçilik milli xoşbəxtliyi təmin etmir
4. Region təsiri güclüdür: Qərbi Avropa/Şimali Amerika/Avstraliya davamlı yuxarıda, Sub-Saharan Africa aşağıda, lakin Benin, Togo, Burkina Faso kimi Afrika ölkələrinin sürətli yüksəlişi bunun dəyişə biləcəyini göstərir
