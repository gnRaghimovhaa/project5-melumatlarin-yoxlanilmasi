# Məlumatların Yoxlanılması Hesabatı (Data Validation Summary)

## Dataset haqqında

Bu layihədə internship müraciət məlumatlarının keyfiyyəti yoxlanılmışdır.  
Məqsəd məlumatlarda mümkün problemləri aşkar etmək və yoxlanılmış təmiz dataset yaratmaqdır.

Dataset sütunları:
- applications_id
- created_at
- status
- score

Ümumi sətir sayı: 100

---

## Yoxlanış nəticələri

| Yoxlama | Nəticə |
|---|---|
| Boş dəyərlərin (Missing values) yoxlanılması | Uğurla tamamlandı ✅ |
| Təkrarlanan məlumatların (Duplicate records) yoxlanılması | Uğurla tamamlandı ✅ |
| Məlumat tiplərinin (Data types) yoxlanılması | Uğurla tamamlandı ✅ |
| Tarix formatının yoxlanılması | Uğurla tamamlandı ✅ |
| Status dəyərlərinin yoxlanılması | Uğurla tamamlandı ✅ |
| Score aralığının yoxlanılması | Uğurla tamamlandı ✅ |

---

## Əvvəl / Sonra müqayisəsi (Before / After)

| Göstərici | Əvvəl | Sonra |
|---|---|---|
| Sətir sayı | 100 | 100 |
| Sütun sayı | 4 | 4 |
| Boş dəyərlər | 0 | 0 |
| Təkrarlanan qeydlər | 0 | 0 |

---


## Validation Qaydalarının Səbəbləri

| Problem | Tətbiq olunan qayda | Səbəb |
|---|---|---|
| Missing values | Boş məlumatlar tamamlanmalı və ya silinməlidir | Boş məlumatlar analiz nəticələrinin düzgünlüyünə təsir edə bilər |
| Duplicate records | Təkrarlanan qeydlər silinməlidir | Eyni məlumatların bir neçə dəfə hesablanmasının qarşısını almaq üçün |
| Səhv status dəyərləri | Status yalnız Approved, Pending və Rejected ola bilər | Status analizlərinin düzgün aparılması üçün |
| Səhv score dəyərləri | Score 0-100 aralığında olmalıdır | Bal məlumatlarının real və məntiqli olması üçün |
| Səhv tarix formatı | Tarix formatı düzgün saxlanılmalıdır | Tarix əsaslı analizlərin düzgün işləməsi üçün |



---

## Məlumat keyfiyyəti qaydaları

Aşağıdakı yoxlama qaydaları tətbiq edilmişdir:

- Boş dəyərlər aşkar edilərsə, məlumatlar tamamlanmalı və ya silinməlidir.
- Təkrarlanan qeydlər aşkar edilərsə, həmin qeydlər silinməlidir.
- Status sütunu yalnız aşağıdakı dəyərləri qəbul edir:
  - Approved
  - Pending
  - Rejected
- Score dəyəri 0-100 aralığında olmalıdır.
- Created_at sütununda tarix formatı düzgün olmalıdır.

---

## Nəticə

Yoxlanış prosesindən sonra dataset-də heç bir kritik məlumat keyfiyyəti problemi aşkar edilməmişdir.

Yoxlanılmış təmiz dataset `clean_applications.csv` faylı olaraq ayrıca saxlanılmışdır.S
