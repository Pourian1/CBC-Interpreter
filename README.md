# مفسر CBC | هماتولوژی

ابزار وب آموزشی فارسی/RTL برای تفسیر شاخص‌های شمارش کامل سلول‌های خون (CBC)، محاسبه اندکس‌های کلیدی هماتولوژی، شناسایی پرچم‌های قرمز اورژانسی و ارائه تشخیص‌های افتراقی احتمالی و آزمایش‌های تکمیلی پیشنهادی.

## لینک اجرا (پس از فعال‌سازی GitHub Pages)
https://pourian1.github.io/CBC-Interpreter/

## قابلیت‌ها
- پروفایل‌های مرجع: بزرگسال مرد، بزرگسال زن و باردار با انتخاب سه‌ماهه (`T1`/`T2`/`T3`) و آستانهٔ اختصاصی Hb آنمی (`T1/T3 < 11.0`, `T2 < 10.5`)
- ورودی کامل رده قرمز (`Hb`, `Hct`, `RBC`, `MCV`, `MCH`, `MCHC`, `RDW-CV`)، رده سفید (`WBC`، دیفرنشیال اختیاری، `Bands %`، `IG %`)، پلاکت (`PLT`, `MPV`) و رتیکولوسیت (`Retic %`, `Ret-He`, `NRBC / 100 WBC`)
- چک‌باکس‌های اختیاری علائم مشکوک به لوکوستاز (افزایش فوریت مستقل از WBC)، شک به کلامپ پلاکتی/سودوترومبوسیتوپنی، و «نوتروفیل واردشده شامل باندها هم هست» (`neutIncludesBands`) برای جلوگیری از شمارش مضاعف Bands
- پشتیبانی از ارقام فارسی/عربی و ویرگول کیبورد موبایل
- محاسبه خودکار:
  - `Mentzer Index` و `Green & King Index` (فقط در `MCV < 80`؛ با هشدار عدم اعتماد در آنمی مختلط)
  - `ANC` (با احتساب اختیاری Bands؛ اگر Neut شامل باندها باشد، Bands دوباره افزوده نمی‌شود)، `ALC`, `AEC`, `AMC`, `ABC`, `NLR` (با Bands)
  - `Corrected Reticulocyte %`, `RPI` و `ARC` (`×10⁹/L` و `/µL`)
  - `WBC تصحیح‌شده برای NRBC`
- بررسی سازگاری داخلی (`Rule of Three`, `MCHC`, `MCV`, جمع درصد دیفرنشیال با Bands و بدون شمارش مضاعف IG، هشدارهای NRBC/IG/Ret-He/کلامپ پلاکتی)
- هشدارهای قرمز اورژانسی (`Hb < 7.0`, `PLT < 20 / < 50`, `ANC < 500`, `WBC 50–100` لوکوسیتوز شدید و `WBC > 100` هایپرلوکوسیتوز, `WBC < 1.5`, `Pancytopenia`, `MCHC > 36.5`, `PLT > 1000`)؛ تصمیم ترانسفیوژن پلاکت هرگز فقط بر اساس شمارش پلاکت نیست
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
