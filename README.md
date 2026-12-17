# Data Validation Project

## Layihə haqqında

Bu layihədə internship müraciət məlumatlarının keyfiyyətinin yoxlanılması həyata keçirilmişdir.

Məqsəd dataset-də mümkün məlumat problemlərini aşkar etmək, məlumat keyfiyyətini qiymətləndirmək və yoxlanılmış təmiz dataset yaratmaqdır.

---

## Dataset haqqında

Dataset aşağıdakı sütunlardan ibarətdir:

| Sütun | Təsvir |
|---|---|
| applications_id | Müraciət üçün unikal identifikator |
| created_at | Müraciətin yaradılma tarixi |
| status | Müraciətin statusu |
| score | Namizəd balı |

Dataset-də ümumilikdə 100 məlumat sətri mövcuddur.

---

## İstifadə olunan alətlər

- Python
- Pandas
- Jupyter Notebook
- Visual Studio

---

## Aparılan yoxlamalar

Dataset üzərində aşağıdakı keyfiyyət yoxlamaları həyata keçirilmişdir:

- Boş dəyərlərin (Missing values) yoxlanılması
- Təkrarlanan məlumatların (Duplicate records) yoxlanılması
- Məlumat tiplərinin (Data types) yoxlanılması
- Tarix formatının yoxlanılması
- Status dəyərlərinin düzgünlüyünün yoxlanılması
- Score dəyərlərinin 0-100 aralığında olub-olmamasının yoxlanılması

---

## Nəticə

Validation prosesindən sonra dataset-də heç bir kritik məlumat keyfiyyəti problemi aşkar edilməmişdir.

Təmizlənmiş dataset ayrıca `clean_applications.csv` faylı olaraq saxlanılmışdır.

Ətraflı yoxlama nəticələri `reports/summary.md` faylında təqdim edilmişdir.

---

## Layihə strukturu

```
task-5/
│
├── data/
│   ├── applications.csv
│   └── clean_applications.csv
│
├── reports/
│   └── summary.md
│
├── screenshots/
│   ├── df.isnull().sum()_result.png
│   ├── dtypes_result.png
│   ├── duplicate_variables_sum.png
│   ├── invalid_date_test_result.png
│   ├── score_validation_result.png
│   ├── status_validation_result.png
│   └── status+age_validation_result.png
│
├── validation.ipynb
│
├── Data_Dictionary.md
│
└── README.md
```
