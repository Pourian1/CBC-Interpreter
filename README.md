# مفسر CBC | هماتولوژی

ابزار وب آموزشی فارسی/RTL برای تفسیر شاخص‌های شمارش کامل سلول‌های خون (CBC)، محاسبه اندکس‌های کلیدی هماتولوژی، شناسایی پرچم‌های قرمز اورژانسی و ارائه تشخیص‌های افتراقی احتمالی و آزمایش‌های تکمیلی پیشنهادی.

## لینک اجرا (پس از فعال‌سازی GitHub Pages)
https://pourian1.github.io/CBC-Interpreter/

## قابلیت‌ها
- پروفایل‌های مرجع: بزرگسال مرد، بزرگسال زن و باردار
- ورودی کامل رده قرمز (`Hb`, `Hct`, `RBC`, `MCV`, `MCH`, `MCHC`, `RDW-CV`)، رده سفید (`WBC` و دیفرنشیال اختیاری)، پلاکت (`PLT`, `MPV`) و رتیکولوسیت (`Retic %`)
- پشتیبانی از ارقام فارسی/عربی و ویرگول کیبورد موبایل
- محاسبه خودکار:
  - `Mentzer Index` و `Green & King Index` (فقط در `MCV < 80`)
  - `ANC`, `ALC`, `AEC`, `AMC`, `ABC`, `NLR`
  - `Corrected Reticulocyte %` و `RPI` (بر پایه عامل بلوغ `Hct`)
- بررسی سازگاری داخلی (`Rule of Three`, `MCHC`, `MCV`, جمع درصد دیفرنشیال)
- هشدارهای قرمز اورژانسی (`Hb < 7.0`, `PLT < 20 / < 50`, `ANC < 500`, `WBC > 50 / < 1.5`, `Pancytopenia`, `MCHC > 36.5`, `PLT > 1000`)
- باکس جمع‌شونده «تشخیص‌های افتراقی احتمالی جهت بررسی بالینی» + آزمایش‌های تکمیلی هدفمند
- ۸ کیس تمرینی واقعی و راهنمای مرجع کامل

## تذکر مهم
این ابزار صرفاً آموزشی است و جایگزین قضاوت بالینی، معاینه بیمار یا بررسی لام خون محیطی (PBS) نیست.

---

# CBC | Hematology Interpreter

A standalone, zero-dependency, offline-capable Persian/RTL web tool for interpreting Complete Blood Count (CBC) indices, computing core hematologic metrics, flagging critical values, and outlining probable differential diagnoses and suggested follow-up tests.

## Live Demo (once GitHub Pages is enabled)
https://pourian1.github.io/CBC-Interpreter/

## Disclaimer
Educational use only. Not a diagnostic device and does not replace clinical judgment or peripheral blood smear (PBS) evaluation.

---
© 2026 Mohammad Lakpourian
