# Data Dictionary

## Dataset Sütunlarının Təsviri

Bu sənəd internship applications dataset-də istifadə olunan sütunların təsvirini və məlumat xüsusiyyətlərini göstərir.

| Sütun adı | Məlumat tipi | Təsvir | Qaydalar |
|---|---|---|---|
| applications_id | Integer | Müraciətin unikal identifikatoru | Boş olmamalıdır və hər bir dəyər unikal olmalıdır |
| created_at | Date | Müraciətin yaradılma tarixi | Düzgün tarix formatında olmalıdır |
| status | String | Müraciətin cari vəziyyəti | Yalnız Approved, Pending və Rejected dəyərlərini qəbul edir |
| score | Integer | Namizədin əldə etdiyi bal | 0-100 aralığında olmalıdır |

## Dataset məlumatları

- Ümumi sətir sayı: 100
- Ümumi sütun sayı: 4

## Status dəyərləri

| Status | İzah |
|---|---|
| Approved | Müraciət qəbul edilib |
| Pending | Müraciət baxılma mərhələsindədir |
| Rejected | Müraciət rədd edilib |
