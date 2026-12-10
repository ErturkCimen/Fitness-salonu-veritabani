# Fitness Center Management System – Database

A relational database for managing a fitness center, designed in MySQL. It covers members, memberships, payments, trainers, training programmes, physical measurements and check-in/check-out tracking.

> Table and column names are in Turkish (e.g. `uyeler` = members). A short glossary is included below.

## Highlights
- **15 relational tables** with primary/foreign keys
- **5 views**, **3 stored procedures**, **4 triggers**, **2 functions**
- **10 indexes** for faster queries on frequently searched columns
- Automatic BMI calculation, visit duration calculation and change logging

## Database Objects

| Type | Name | What it does |
|---|---|---|
| Trigger | `tr_olcum_bmi_hesapla` | Calculates BMI automatically when a new measurement is added |
| Trigger | `tr_giris_cikis_sure_hesapla` | Calculates the time a member spent in the gym on check-out |
| Trigger | `tr_uye_durum_log` | Logs a member's status changes (old and new value as JSON) |
| Trigger | `tr_antrenman_silindi_log` | Logs deleted training records |
| Procedure | `sp_yeni_uyelik_kaydi` | Registers a new membership |
| Procedure | `sp_uye_raporu` | Generates a report for a single member |
| Procedure | `sp_aylik_aktivite_raporu` | Generates a monthly activity report |
| View | `v_aktif_uyeler` | Active members |
| View | `v_bugun_aktif_girisler` | Today's check-ins with entry/exit times and duration |
| View | `v_son_olcumler` | Latest physical measurements per member |
| View | `v_aylik_gelir_ozet` | Monthly revenue summary |
| View | `v_antrenor_is_yuku` | Trainer workload |
| Function | `fn_bmi_kategori` | Returns the BMI category (e.g. normal, overweight) |
| Function | `fn_uyelik_durum_etiketi` | Returns how many days are left on a membership, or whether it has expired |

## Tables (Glossary)

| Table | Meaning |
|---|---|
| `uyeler` | Members |
| `uyelikler` | Memberships |
| `uyelik_paketleri` | Membership packages |
| `odeme_kayitlari` | Payment records |
| `antrenorler` | Trainers |
| `spor_dallari` | Sports / disciplines |
| `uye_spor_dallari` | Member–sport relations |
| `antrenman_programlari` | Training programmes |
| `egzersizler` | Exercises |
| `program_egzersiz_detaylari` | Exercises within each programme |
| `gunluk_antrenman_kayitlari` | Daily workout logs |
| `fiziksel_olcumler` | Physical measurements |
| `saglik_bilgileri` | Health information |
| `giris_cikis_kayitlari` | Check-in / check-out records |
| `degisiklik_loglari` | Change logs |

## Technology
- MySQL 8.0

## How to Run
Create the database and all objects by running the SQL file:

```bash
mysql -u root -p < "Fitness Salonu Proje.sql"
```

This creates the `fitness_salonu` database.
