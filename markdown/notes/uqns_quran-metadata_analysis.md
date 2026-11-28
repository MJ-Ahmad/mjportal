# UQNS Quran Text Dataset Analysis

Generated: 2026-11-29 05:18:19.921625

## Source Directory

`/root/source/repo/uqns/data/quran-metadata`

## Directory Tree

```text
quran-text
├── quran-data.js
└── quran-data.xml
```

## Dataset Summary

- Total Files: 2
- Total Directories: 0

---

# 1. quran-data.js

## Metadata

- File Name: `quran-data.js`
- Relative Path: `quran-data.js`
- File Type: `Unknown`
- Size: `0.02 MB`
- Line Count: `1628`
- Encoding: `UTF-8 (assumed)`
- SHA256: `9ae5911865d46c3690fa7f3da00a4929066389d58c362618df3576694fc63333`

## Sample Structure

```text
/*
```

## First 150 Lines

```
/*
 * Quran Metadata (ver 1.0)
 * Copyright (C) 2017-2026 MJ Ahmad Quran Navigator project
 * License: Creative Commons Attribution 3.0
 *
 * Data structure:
 *   Sura        : [start, ayas, order, rukus, name, tname, ename, type]
 *   Juz         : [sura, aya]  -- start of each Juz (1-30) + sentinel
 *   HizbQaurter : [sura, aya]  -- start of each quarter-Hizb (1-240) + sentinel
 *   Manzil      : [sura, aya]  -- start of each Manzil (1-7)
 *   Ruku        : [sura, aya]  -- start of each Ruku
 *   Page        : [sura, aya]  -- start of each Madani Mushaf page (1-604) + sentinel
 *   Sajda       : [sura, aya, type]  -- verses of prostration ('obligatory' | 'recommended')
 */

var QuranData = {};

//------------------ Sura Data ---------------------
QuranData.Sura = [
	// [start, ayas, order, rukus, name, tname, ename, type]
	[],
	[0, 7, 5, 1, 'الفاتحة', "Al-Faatiha", 'The Opening', 'Meccan'],
	[7, 286, 87, 40, 'البقرة', "Al-Baqara", 'The Cow', 'Medinan'],
	[293, 200, 89, 20, 'آل عمران', "Aal-i-Imraan", 'The Family of Imraan', 'Medinan'],
	[493, 176, 92, 24, 'النساء', "An-Nisaa", 'The Women', 'Medinan'],
	[669, 120, 112, 16, 'المائدة', "Al-Maaida", 'The Table', 'Medinan'],
	[789, 165, 55, 20, 'الأنعام', "Al-An'aam", 'The Cattle', 'Meccan'],
	[954, 206, 39, 24, 'الأعراف', "Al-A'raaf", 'The Heights', 'Meccan'],
	[1160, 75, 88, 10, 'الأنفال', "Al-Anfaal", 'The Spoils of War', 'Medinan'],
	[1235, 129, 113, 16, 'التوبة', "At-Tawba", 'The Repentance', 'Medinan'],
	[1364, 109, 51, 11, 'يونس', "Yunus", 'Jonas', 'Meccan'],
	[1473, 123, 52, 10, 'هود', "Hud", 'Hud', 'Meccan'],
	[1596, 111, 53, 12, 'يوسف', "Yusuf", 'Joseph', 'Meccan'],
	[1707, 43, 96, 6, 'الرعد', "Ar-Ra'd", 'The Thunder', 'Medinan'],
	[1750, 52, 72, 7, 'ابراهيم', "Ibrahim", 'Abraham', 'Meccan'],
	[1802, 99, 54, 6, 'الحجر', "Al-Hijr", 'The Rock', 'Meccan'],
	[1901, 128, 70, 16, 'النحل', "An-Nahl", 'The Bee', 'Meccan'],
	[2029, 111, 50, 12, 'الإسراء', "Al-Israa", 'The Night Journey', 'Meccan'],
	[2140, 110, 69, 12, 'الكهف', "Al-Kahf", 'The Cave', 'Meccan'],
	[2250, 98, 44, 6, 'مريم', "Maryam", 'Mary', 'Meccan'],
	[2348, 135, 45, 8, 'طه', "Taa-Haa", 'Taa-Haa', 'Meccan'],
	[2483, 112, 73, 7, 'الأنبياء', "Al-Anbiyaa", 'The Prophets', 'Meccan'],
	[2595, 78, 103, 10, 'الحج', "Al-Hajj", 'The Pilgrimage', 'Medinan'],
	[2673, 118, 74, 6, 'المؤمنون', "Al-Muminoon", 'The Believers', 'Meccan'],
	[2791, 64, 102, 9, 'النور', "An-Noor", 'The Light', 'Medinan'],
	[2855, 77, 42, 6, 'الفرقان', "Al-Furqaan", 'The Criterion', 'Meccan'],
	[2932, 227, 47, 11, 'الشعراء', "Ash-Shu'araa", 'The Poets', 'Meccan'],
	[3159, 93, 48, 7, 'النمل', "An-Naml", 'The Ant', 'Meccan'],
	[3252, 88, 49, 8, 'القصص', "Al-Qasas", 'The Stories', 'Meccan'],
	[3340, 69, 85, 7, 'العنكبوت', "Al-Ankaboot", 'The Spider', 'Meccan'],
	[3409, 60, 84, 6, 'الروم', "Ar-Room", 'The Romans', 'Meccan'],
	[3469, 34, 57, 3, 'لقمان', "Luqman", 'Luqman', 'Meccan'],
	[3503, 30, 75, 3, 'السجدة', "As-Sajda", 'The Prostration', 'Meccan'],
	[3533, 73, 90, 9, 'الأحزاب', "Al-Ahzaab", 'The Clans', 'Medinan'],
	[3606, 54, 58, 6, 'سبإ', "Saba", 'Sheba', 'Meccan'],
	[3660, 45, 43, 5, 'فاطر', "Faatir", 'The Originator', 'Meccan'],
	[3705, 83, 41, 5, 'يس', "Yaseen", 'Yaseen', 'Meccan'],
	[3788, 182, 56, 5, 'الصافات', "As-Saaffaat", 'Those drawn up in Ranks', 'Meccan'],
	[3970, 88, 38, 5, 'ص', "Saad", 'The letter Saad', 'Meccan'],
	[4058, 75, 59, 8, 'الزمر', "Az-Zumar", 'The Groups', 'Meccan'],
	[4133, 85, 60, 9, 'غافر', "Al-Ghaafir", 'The Forgiver', 'Meccan'],
	[4218, 54, 61, 6, 'فصلت', "Fussilat", 'Explained in detail', 'Meccan'],
	[4272, 53, 62, 5, 'الشورى', "Ash-Shura", 'Consultation', 'Meccan'],
	[4325, 89, 63, 7, 'الزخرف', "Az-Zukhruf", 'Ornaments of gold', 'Meccan'],
	[4414, 59, 64, 3, 'الدخان', "Ad-Dukhaan", 'The Smoke', 'Meccan'],
	[4473, 37, 65, 4, 'الجاثية', "Al-Jaathiya", 'Crouching', 'Meccan'],
	[4510, 35, 66, 4, 'الأحقاف', "Al-Ahqaf", 'The Dunes', 'Meccan'],
	[4545, 38, 95, 4, 'محمد', "Muhammad", 'Muhammad', 'Medinan'],
	[4583, 29, 111, 4, 'الفتح', "Al-Fath", 'The Victory', 'Medinan'],
	[4612, 18, 106, 2, 'الحجرات', "Al-Hujuraat", 'The Inner Apartments', 'Medinan'],
	[4630, 45, 34, 3, 'ق', "Qaaf", 'The letter Qaaf', 'Meccan'],
	[4675, 60, 67, 3, 'الذاريات', "Adh-Dhaariyat", 'The Winnowing Winds', 'Meccan'],
	[4735, 49, 76, 2, 'الطور', "At-Tur", 'The Mount', 'Meccan'],
	[4784, 62, 23, 3, 'النجم', "An-Najm", 'The Star', 'Meccan'],
	[4846, 55, 37, 3, 'القمر', "Al-Qamar", 'The Moon', 'Meccan'],
	[4901, 78, 97, 3, 'الرحمن', "Ar-Rahmaan", 'The Beneficent', 'Medinan'],
	[4979, 96, 46, 3, 'الواقعة', "Al-Waaqia", 'The Inevitable', 'Meccan'],
	[5075, 29, 94, 4, 'الحديد', "Al-Hadid", 'The Iron', 'Medinan'],
	[5104, 22, 105, 3, 'المجادلة', "Al-Mujaadila", 'The Pleading Woman', 'Medinan'],
	[5126, 24, 101, 3, 'الحشر', "Al-Hashr", 'The Exile', 'Medinan'],
	[5150, 13, 91, 2, 'الممتحنة', "Al-Mumtahana", 'She that is to be examined', 'Medinan'],
	[5163, 14, 109, 2, 'الصف', "As-Saff", 'The Ranks', 'Medinan'],
	[5177, 11, 110, 2, 'الجمعة', "Al-Jumu'a", 'Friday', 'Medinan'],
	[5188, 11, 104, 2, 'المنافقون', "Al-Munaafiqoon", 'The Hypocrites', 'Medinan'],
	[5199, 18, 108, 2, 'التغابن', "At-Taghaabun", 'Mutual Disillusion', 'Medinan'],
	[5217, 12, 99, 2, 'الطلاق', "At-Talaaq", 'Divorce', 'Medinan'],
	[5229, 12, 107, 2, 'التحريم', "At-Tahrim", 'The Prohibition', 'Medinan'],
	[5241, 30, 77, 2, 'الملك', "Al-Mulk", 'The Sovereignty', 'Meccan'],
	[5271, 52, 2, 2, 'القلم', "Al-Qalam", 'The Pen', 'Meccan'],
	[5323, 52, 78, 2, 'الحاقة', "Al-Haaqqa", 'The Reality', 'Meccan'],
	[5375, 44, 79, 2, 'المعارج', "Al-Ma'aarij", 'The Ascending Stairways', 'Meccan'],
	[5419, 28, 71, 2, 'نوح', "Nooh", 'Noah', 'Meccan'],
	[5447, 28, 40, 2, 'الجن', "Al-Jinn", 'The Jinn', 'Meccan'],
	[5475, 20, 3, 2, 'المزمل', "Al-Muzzammil", 'The Enshrouded One', 'Meccan'],
	[5495, 56, 4, 2, 'المدثر', "Al-Muddaththir", 'The Cloaked One', 'Meccan'],
	[5551, 40, 31, 2, 'القيامة', "Al-Qiyaama", 'The Resurrection', 'Meccan'],
	[5591, 31, 98, 2, 'الانسان', "Al-Insaan", 'Man', 'Medinan'],
	[5622, 50, 33, 2, 'المرسلات', "Al-Mursalaat", 'The Emissaries', 'Meccan'],
	[5672, 40, 80, 2, 'النبإ', "An-Naba", 'The Announcement', 'Meccan'],
	[5712, 46, 81, 2, 'النازعات', "An-Naazi'aat", 'Those who drag forth', 'Meccan'],
	[5758, 42, 24, 1, 'عبس', "Abasa", 'He frowned', 'Meccan'],
	[5800, 29, 7, 1, 'التكوير', "At-Takwir", 'The Overthrowing', 'Meccan'],
	[5829, 19, 82, 1, 'الإنفطار', "Al-Infitaar", 'The Cleaving', 'Meccan'],
	[5848, 36, 86, 1, 'المطففين', "Al-Mutaffifin", 'Defrauding', 'Meccan'],
	[5884, 25, 83, 1, 'الإنشقاق', "Al-Inshiqaaq", 'The Splitting Open', 'Meccan'],
	[5909, 22, 27, 1, 'البروج', "Al-Burooj", 'The Constellations', 'Meccan'],
	[5931, 17, 36, 1, 'الطارق', "At-Taariq", 'The Morning Star', 'Meccan'],
	[5948, 19, 8, 1, 'الأعلى', "Al-A'laa", 'The Most High', 'Meccan'],
	[5967, 26, 68, 1, 'الغاشية', "Al-Ghaashiya", 'The Overwhelming', 'Meccan'],
	[5993, 30, 10, 1, 'الفجر', "Al-Fajr", 'The Dawn', 'Meccan'],
	[6023, 20, 35, 1, 'البلد', "Al-Balad", 'The City', 'Meccan'],
	[6043, 15, 26, 1, 'الشمس', "Ash-Shams", 'The Sun', 'Meccan'],
	[6058, 21, 9, 1, 'الليل', "Al-Lail", 'The Night', 'Meccan'],
	[6079, 11, 11, 1, 'الضحى', "Ad-Dhuhaa", 'The Morning Hours', 'Meccan'],
	[6090, 8, 12, 1, 'الشرح', "Ash-Sharh", 'The Consolation', 'Meccan'],
	[6098, 8, 28, 1, 'التين', "At-Tin", 'The Fig', 'Meccan'],
	[6106, 19, 1, 1, 'العلق', "Al-Alaq", 'The Clot', 'Meccan'],
	[6125, 5, 25, 1, 'القدر', "Al-Qadr", 'The Power, Fate', 'Meccan'],
	[6130, 8, 100, 1, 'البينة', "Al-Bayyina", 'The Evidence', 'Medinan'],
	[6138, 8, 93, 1, 'الزلزلة', "Az-Zalzala", 'The Earthquake', 'Medinan'],
	[6146, 11, 14, 1, 'العاديات', "Al-Aadiyaat", 'The Chargers', 'Meccan'],
	[6157, 11, 30, 1, 'القارعة', "Al-Qaari'a", 'The Calamity', 'Meccan'],
	[6168, 8, 16, 1, 'التكاثر', "At-Takaathur", 'Competition', 'Meccan'],
	[6176, 3, 13, 1, 'العصر', "Al-Asr", 'The Declining Day, Epoch', 'Meccan'],
	[6179, 9, 32, 1, 'الهمزة', "Al-Humaza", 'The Traducer', 'Meccan'],
	[6188, 5, 19, 1, 'الفيل', "Al-Fil", 'The Elephant', 'Meccan'],
	[6193, 4, 29, 1, 'قريش', "Quraish", 'Quraysh', 'Meccan'],
	[6197, 7, 17, 1, 'الماعون', "Al-Maa'un", 'Almsgiving', 'Meccan'],
	[6204, 3, 15, 1, 'الكوثر', "Al-Kawthar", 'Abundance', 'Meccan'],
	[6207, 6, 18, 1, 'الكافرون', "Al-Kaafiroon", 'The Disbelievers', 'Meccan'],
	[6213, 3, 114, 1, 'النصر', "An-Nasr", 'Divine Support', 'Medinan'],
	[6216, 5, 6, 1, 'المسد', "Al-Masad", 'The Palm Fibre', 'Meccan'],
	[6221, 4, 22, 1, 'الإخلاص', "Al-Ikhlaas", 'Sincerity', 'Meccan'],
	[6225, 5, 20, 1, 'الفلق', "Al-Falaq", 'The Dawn', 'Meccan'],
	[6230, 6, 21, 1, 'الناس', "An-Naas", 'Mankind', 'Meccan'],
	[6236, 1]
];

//------------------ Juz Data ---------------------
QuranData.Juz = [
	// [sura, aya]
	[],
	[1, 1],
	[2, 142],
	[2, 253],
	[3, 93],
	[4, 24],
	[4, 148],
	[5, 82],
	[6, 111],
```

## Last 100 Lines

```
[53, 45],
	[54, 7],
	[54, 28],
	[54, 50],
	[55, 17],
	[55, 41],
	[55, 68],
	[56, 17],
	[56, 51],
	[56, 77],
	[57, 4],
	[57, 12],
	[57, 19],
	[57, 25],
	[58, 1],
	[58, 7],
	[58, 12],
	[58, 22],
	[59, 4],
	[59, 10],
	[59, 17],
	[60, 1],
	[60, 6],
	[60, 12],
	[61, 6],
	[62, 1],
	[62, 9],
	[63, 5],
	[64, 1],
	[64, 10],
	[65, 1],
	[65, 6],
	[66, 1],
	[66, 8],
	[67, 1],
	[67, 13],
	[67, 27],
	[68, 16],
	[68, 43],
	[69, 9],
	[69, 35],
	[70, 11],
	[70, 40],
	[71, 11],
	[72, 1],
	[72, 14],
	[73, 1],
	[73, 20],
	[74, 18],
	[74, 48],
	[75, 20],
	[76, 6],
	[76, 26],
	[77, 20],
	[78, 1],
	[78, 31],
	[79, 16],
	[80, 1],
	[81, 1],
	[82, 1],
	[83, 7],
	[83, 35],
	[85, 1],
	[86, 1],
	[87, 16],
	[89, 1],
	[89, 24],
	[91, 1],
	[92, 15],
	[95, 1],
	[97, 1],
	[98, 8],
	[100, 10],
	[103, 1],
	[106, 1],
	[109, 1],
	[112, 1],
	[115, 1]
];

//------------------ Sajda Data ---------------------
QuranData.Sajda = [
	// [sura, aya, type]
	[],
	[7, 206, 'recommended'],
	[13, 15, 'recommended'],
	[16, 50, 'recommended'],
	[17, 109, 'recommended'],
	[19, 58, 'recommended'],
	[22, 18, 'recommended'],
	[22, 77, 'recommended'],
	[25, 60, 'recommended'],
	[27, 26, 'recommended'],
	[32, 15, 'obligatory'],
	[38, 24, 'recommended'],
	[41, 38, 'obligatory'],
	[53, 62, 'obligatory'],
	[84, 21, 'recommended'],
	[96, 19, 'obligatory']
];
```

---

# 2. quran-data.xml

## Metadata

- File Name: `quran-data.xml`
- Relative Path: `quran-data.xml`
- File Type: `XML`
- Size: `0.08 MB`
- Line Count: `1583`
- Encoding: `UTF-8 (assumed)`
- SHA256: `ae0ce54c6c5383d341a196ac2a431449743e52f0ae21ede49b4729a4ce3666f7`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8"?>
```

## First 150 Lines

```
<?xml version="1.0" encoding="utf-8"?>
<quran type="metadata" version="1.0" copyright="(C) 2017-2026 MJ Ahmad Quran Navigator Project" license="cc-by">
  <suras alias="chapters">
    <sura index="1" ayas="7" start="0" name="الفاتحة" tname="Al-Faatiha" ename="The Opening" type="Meccan" order="5" rukus="1"/>
    <sura index="2" ayas="286" start="7" name="البقرة" tname="Al-Baqara" ename="The Cow" type="Medinan" order="87" rukus="40"/>
    <sura index="3" ayas="200" start="293" name="آل عمران" tname="Aal-i-Imraan" ename="The Family of Imraan" type="Medinan" order="89" rukus="20"/>
    <sura index="4" ayas="176" start="493" name="النساء" tname="An-Nisaa" ename="The Women" type="Medinan" order="92" rukus="24"/>
    <sura index="5" ayas="120" start="669" name="المائدة" tname="Al-Maaida" ename="The Table" type="Medinan" order="112" rukus="16"/>
    <sura index="6" ayas="165" start="789" name="الأنعام" tname="Al-An'aam" ename="The Cattle" type="Meccan" order="55" rukus="20"/>
    <sura index="7" ayas="206" start="954" name="الأعراف" tname="Al-A'raaf" ename="The Heights" type="Meccan" order="39" rukus="24"/>
    <sura index="8" ayas="75" start="1160" name="الأنفال" tname="Al-Anfaal" ename="The Spoils of War" type="Medinan" order="88" rukus="10"/>
    <sura index="9" ayas="129" start="1235" name="التوبة" tname="At-Tawba" ename="The Repentance" type="Medinan" order="113" rukus="16"/>
    <sura index="10" ayas="109" start="1364" name="يونس" tname="Yunus" ename="Jonas" type="Meccan" order="51" rukus="11"/>
    <sura index="11" ayas="123" start="1473" name="هود" tname="Hud" ename="Hud" type="Meccan" order="52" rukus="10"/>
    <sura index="12" ayas="111" start="1596" name="يوسف" tname="Yusuf" ename="Joseph" type="Meccan" order="53" rukus="12"/>
    <sura index="13" ayas="43" start="1707" name="الرعد" tname="Ar-Ra'd" ename="The Thunder" type="Medinan" order="96" rukus="6"/>
    <sura index="14" ayas="52" start="1750" name="ابراهيم" tname="Ibrahim" ename="Abraham" type="Meccan" order="72" rukus="7"/>
    <sura index="15" ayas="99" start="1802" name="الحجر" tname="Al-Hijr" ename="The Rock" type="Meccan" order="54" rukus="6"/>
    <sura index="16" ayas="128" start="1901" name="النحل" tname="An-Nahl" ename="The Bee" type="Meccan" order="70" rukus="16"/>
    <sura index="17" ayas="111" start="2029" name="الإسراء" tname="Al-Israa" ename="The Night Journey" type="Meccan" order="50" rukus="12"/>
    <sura index="18" ayas="110" start="2140" name="الكهف" tname="Al-Kahf" ename="The Cave" type="Meccan" order="69" rukus="12"/>
    <sura index="19" ayas="98" start="2250" name="مريم" tname="Maryam" ename="Mary" type="Meccan" order="44" rukus="6"/>
    <sura index="20" ayas="135" start="2348" name="طه" tname="Taa-Haa" ename="Taa-Haa" type="Meccan" order="45" rukus="8"/>
    <sura index="21" ayas="112" start="2483" name="الأنبياء" tname="Al-Anbiyaa" ename="The Prophets" type="Meccan" order="73" rukus="7"/>
    <sura index="22" ayas="78" start="2595" name="الحج" tname="Al-Hajj" ename="The Pilgrimage" type="Medinan" order="103" rukus="10"/>
    <sura index="23" ayas="118" start="2673" name="المؤمنون" tname="Al-Muminoon" ename="The Believers" type="Meccan" order="74" rukus="6"/>
    <sura index="24" ayas="64" start="2791" name="النور" tname="An-Noor" ename="The Light" type="Medinan" order="102" rukus="9"/>
    <sura index="25" ayas="77" start="2855" name="الفرقان" tname="Al-Furqaan" ename="The Criterion" type="Meccan" order="42" rukus="6"/>
    <sura index="26" ayas="227" start="2932" name="الشعراء" tname="Ash-Shu'araa" ename="The Poets" type="Meccan" order="47" rukus="11"/>
    <sura index="27" ayas="93" start="3159" name="النمل" tname="An-Naml" ename="The Ant" type="Meccan" order="48" rukus="7"/>
    <sura index="28" ayas="88" start="3252" name="القصص" tname="Al-Qasas" ename="The Stories" type="Meccan" order="49" rukus="8"/>
    <sura index="29" ayas="69" start="3340" name="العنكبوت" tname="Al-Ankaboot" ename="The Spider" type="Meccan" order="85" rukus="7"/>
    <sura index="30" ayas="60" start="3409" name="الروم" tname="Ar-Room" ename="The Romans" type="Meccan" order="84" rukus="6"/>
    <sura index="31" ayas="34" start="3469" name="لقمان" tname="Luqman" ename="Luqman" type="Meccan" order="57" rukus="3"/>
    <sura index="32" ayas="30" start="3503" name="السجدة" tname="As-Sajda" ename="The Prostration" type="Meccan" order="75" rukus="3"/>
    <sura index="33" ayas="73" start="3533" name="الأحزاب" tname="Al-Ahzaab" ename="The Clans" type="Medinan" order="90" rukus="9"/>
    <sura index="34" ayas="54" start="3606" name="سبإ" tname="Saba" ename="Sheba" type="Meccan" order="58" rukus="6"/>
    <sura index="35" ayas="45" start="3660" name="فاطر" tname="Faatir" ename="The Originator" type="Meccan" order="43" rukus="5"/>
    <sura index="36" ayas="83" start="3705" name="يس" tname="Yaseen" ename="Yaseen" type="Meccan" order="41" rukus="5"/>
    <sura index="37" ayas="182" start="3788" name="الصافات" tname="As-Saaffaat" ename="Those drawn up in Ranks" type="Meccan" order="56" rukus="5"/>
    <sura index="38" ayas="88" start="3970" name="ص" tname="Saad" ename="The letter Saad" type="Meccan" order="38" rukus="5"/>
    <sura index="39" ayas="75" start="4058" name="الزمر" tname="Az-Zumar" ename="The Groups" type="Meccan" order="59" rukus="8"/>
    <sura index="40" ayas="85" start="4133" name="غافر" tname="Al-Ghaafir" ename="The Forgiver" type="Meccan" order="60" rukus="9"/>
    <sura index="41" ayas="54" start="4218" name="فصلت" tname="Fussilat" ename="Explained in detail" type="Meccan" order="61" rukus="6"/>
    <sura index="42" ayas="53" start="4272" name="الشورى" tname="Ash-Shura" ename="Consultation" type="Meccan" order="62" rukus="5"/>
    <sura index="43" ayas="89" start="4325" name="الزخرف" tname="Az-Zukhruf" ename="Ornaments of gold" type="Meccan" order="63" rukus="7"/>
    <sura index="44" ayas="59" start="4414" name="الدخان" tname="Ad-Dukhaan" ename="The Smoke" type="Meccan" order="64" rukus="3"/>
    <sura index="45" ayas="37" start="4473" name="الجاثية" tname="Al-Jaathiya" ename="Crouching" type="Meccan" order="65" rukus="4"/>
    <sura index="46" ayas="35" start="4510" name="الأحقاف" tname="Al-Ahqaf" ename="The Dunes" type="Meccan" order="66" rukus="4"/>
    <sura index="47" ayas="38" start="4545" name="محمد" tname="Muhammad" ename="Muhammad" type="Medinan" order="95" rukus="4"/>
    <sura index="48" ayas="29" start="4583" name="الفتح" tname="Al-Fath" ename="The Victory" type="Medinan" order="111" rukus="4"/>
    <sura index="49" ayas="18" start="4612" name="الحجرات" tname="Al-Hujuraat" ename="The Inner Apartments" type="Medinan" order="106" rukus="2"/>
    <sura index="50" ayas="45" start="4630" name="ق" tname="Qaaf" ename="The letter Qaaf" type="Meccan" order="34" rukus="3"/>
    <sura index="51" ayas="60" start="4675" name="الذاريات" tname="Adh-Dhaariyat" ename="The Winnowing Winds" type="Meccan" order="67" rukus="3"/>
    <sura index="52" ayas="49" start="4735" name="الطور" tname="At-Tur" ename="The Mount" type="Meccan" order="76" rukus="2"/>
    <sura index="53" ayas="62" start="4784" name="النجم" tname="An-Najm" ename="The Star" type="Meccan" order="23" rukus="3"/>
    <sura index="54" ayas="55" start="4846" name="القمر" tname="Al-Qamar" ename="The Moon" type="Meccan" order="37" rukus="3"/>
    <sura index="55" ayas="78" start="4901" name="الرحمن" tname="Ar-Rahmaan" ename="The Beneficent" type="Medinan" order="97" rukus="3"/>
    <sura index="56" ayas="96" start="4979" name="الواقعة" tname="Al-Waaqia" ename="The Inevitable" type="Meccan" order="46" rukus="3"/>
    <sura index="57" ayas="29" start="5075" name="الحديد" tname="Al-Hadid" ename="The Iron" type="Medinan" order="94" rukus="4"/>
    <sura index="58" ayas="22" start="5104" name="المجادلة" tname="Al-Mujaadila" ename="The Pleading Woman" type="Medinan" order="105" rukus="3"/>
    <sura index="59" ayas="24" start="5126" name="الحشر" tname="Al-Hashr" ename="The Exile" type="Medinan" order="101" rukus="3"/>
    <sura index="60" ayas="13" start="5150" name="الممتحنة" tname="Al-Mumtahana" ename="She that is to be examined" type="Medinan" order="91" rukus="2"/>
    <sura index="61" ayas="14" start="5163" name="الصف" tname="As-Saff" ename="The Ranks" type="Medinan" order="109" rukus="2"/>
    <sura index="62" ayas="11" start="5177" name="الجمعة" tname="Al-Jumu'a" ename="Friday" type="Medinan" order="110" rukus="2"/>
    <sura index="63" ayas="11" start="5188" name="المنافقون" tname="Al-Munaafiqoon" ename="The Hypocrites" type="Medinan" order="104" rukus="2"/>
    <sura index="64" ayas="18" start="5199" name="التغابن" tname="At-Taghaabun" ename="Mutual Disillusion" type="Medinan" order="108" rukus="2"/>
    <sura index="65" ayas="12" start="5217" name="الطلاق" tname="At-Talaaq" ename="Divorce" type="Medinan" order="99" rukus="2"/>
    <sura index="66" ayas="12" start="5229" name="التحريم" tname="At-Tahrim" ename="The Prohibition" type="Medinan" order="107" rukus="2"/>
    <sura index="67" ayas="30" start="5241" name="الملك" tname="Al-Mulk" ename="The Sovereignty" type="Meccan" order="77" rukus="2"/>
    <sura index="68" ayas="52" start="5271" name="القلم" tname="Al-Qalam" ename="The Pen" type="Meccan" order="2" rukus="2"/>
    <sura index="69" ayas="52" start="5323" name="الحاقة" tname="Al-Haaqqa" ename="The Reality" type="Meccan" order="78" rukus="2"/>
    <sura index="70" ayas="44" start="5375" name="المعارج" tname="Al-Ma'aarij" ename="The Ascending Stairways" type="Meccan" order="79" rukus="2"/>
    <sura index="71" ayas="28" start="5419" name="نوح" tname="Nooh" ename="Noah" type="Meccan" order="71" rukus="2"/>
    <sura index="72" ayas="28" start="5447" name="الجن" tname="Al-Jinn" ename="The Jinn" type="Meccan" order="40" rukus="2"/>
    <sura index="73" ayas="20" start="5475" name="المزمل" tname="Al-Muzzammil" ename="The Enshrouded One" type="Meccan" order="3" rukus="2"/>
    <sura index="74" ayas="56" start="5495" name="المدثر" tname="Al-Muddaththir" ename="The Cloaked One" type="Meccan" order="4" rukus="2"/>
    <sura index="75" ayas="40" start="5551" name="القيامة" tname="Al-Qiyaama" ename="The Resurrection" type="Meccan" order="31" rukus="2"/>
    <sura index="76" ayas="31" start="5591" name="الانسان" tname="Al-Insaan" ename="Man" type="Medinan" order="98" rukus="2"/>
    <sura index="77" ayas="50" start="5622" name="المرسلات" tname="Al-Mursalaat" ename="The Emissaries" type="Meccan" order="33" rukus="2"/>
    <sura index="78" ayas="40" start="5672" name="النبإ" tname="An-Naba" ename="The Announcement" type="Meccan" order="80" rukus="2"/>
    <sura index="79" ayas="46" start="5712" name="النازعات" tname="An-Naazi'aat" ename="Those who drag forth" type="Meccan" order="81" rukus="2"/>
    <sura index="80" ayas="42" start="5758" name="عبس" tname="Abasa" ename="He frowned" type="Meccan" order="24" rukus="1"/>
    <sura index="81" ayas="29" start="5800" name="التكوير" tname="At-Takwir" ename="The Overthrowing" type="Meccan" order="7" rukus="1"/>
    <sura index="82" ayas="19" start="5829" name="الإنفطار" tname="Al-Infitaar" ename="The Cleaving" type="Meccan" order="82" rukus="1"/>
    <sura index="83" ayas="36" start="5848" name="المطففين" tname="Al-Mutaffifin" ename="Defrauding" type="Meccan" order="86" rukus="1"/>
    <sura index="84" ayas="25" start="5884" name="الإنشقاق" tname="Al-Inshiqaaq" ename="The Splitting Open" type="Meccan" order="83" rukus="1"/>
    <sura index="85" ayas="22" start="5909" name="البروج" tname="Al-Burooj" ename="The Constellations" type="Meccan" order="27" rukus="1"/>
    <sura index="86" ayas="17" start="5931" name="الطارق" tname="At-Taariq" ename="The Morning Star" type="Meccan" order="36" rukus="1"/>
    <sura index="87" ayas="19" start="5948" name="الأعلى" tname="Al-A'laa" ename="The Most High" type="Meccan" order="8" rukus="1"/>
    <sura index="88" ayas="26" start="5967" name="الغاشية" tname="Al-Ghaashiya" ename="The Overwhelming" type="Meccan" order="68" rukus="1"/>
    <sura index="89" ayas="30" start="5993" name="الفجر" tname="Al-Fajr" ename="The Dawn" type="Meccan" order="10" rukus="1"/>
    <sura index="90" ayas="20" start="6023" name="البلد" tname="Al-Balad" ename="The City" type="Meccan" order="35" rukus="1"/>
    <sura index="91" ayas="15" start="6043" name="الشمس" tname="Ash-Shams" ename="The Sun" type="Meccan" order="26" rukus="1"/>
    <sura index="92" ayas="21" start="6058" name="الليل" tname="Al-Lail" ename="The Night" type="Meccan" order="9" rukus="1"/>
    <sura index="93" ayas="11" start="6079" name="الضحى" tname="Ad-Dhuhaa" ename="The Morning Hours" type="Meccan" order="11" rukus="1"/>
    <sura index="94" ayas="8" start="6090" name="الشرح" tname="Ash-Sharh" ename="The Consolation" type="Meccan" order="12" rukus="1"/>
    <sura index="95" ayas="8" start="6098" name="التين" tname="At-Tin" ename="The Fig" type="Meccan" order="28" rukus="1"/>
    <sura index="96" ayas="19" start="6106" name="العلق" tname="Al-Alaq" ename="The Clot" type="Meccan" order="1" rukus="1"/>
    <sura index="97" ayas="5" start="6125" name="القدر" tname="Al-Qadr" ename="The Power, Fate" type="Meccan" order="25" rukus="1"/>
    <sura index="98" ayas="8" start="6130" name="البينة" tname="Al-Bayyina" ename="The Evidence" type="Medinan" order="100" rukus="1"/>
    <sura index="99" ayas="8" start="6138" name="الزلزلة" tname="Az-Zalzala" ename="The Earthquake" type="Medinan" order="93" rukus="1"/>
    <sura index="100" ayas="11" start="6146" name="العاديات" tname="Al-Aadiyaat" ename="The Chargers" type="Meccan" order="14" rukus="1"/>
    <sura index="101" ayas="11" start="6157" name="القارعة" tname="Al-Qaari'a" ename="The Calamity" type="Meccan" order="30" rukus="1"/>
    <sura index="102" ayas="8" start="6168" name="التكاثر" tname="At-Takaathur" ename="Competition" type="Meccan" order="16" rukus="1"/>
    <sura index="103" ayas="3" start="6176" name="العصر" tname="Al-Asr" ename="The Declining Day, Epoch" type="Meccan" order="13" rukus="1"/>
    <sura index="104" ayas="9" start="6179" name="الهمزة" tname="Al-Humaza" ename="The Traducer" type="Meccan" order="32" rukus="1"/>
    <sura index="105" ayas="5" start="6188" name="الفيل" tname="Al-Fil" ename="The Elephant" type="Meccan" order="19" rukus="1"/>
    <sura index="106" ayas="4" start="6193" name="قريش" tname="Quraish" ename="Quraysh" type="Meccan" order="29" rukus="1"/>
    <sura index="107" ayas="7" start="6197" name="الماعون" tname="Al-Maa'un" ename="Almsgiving" type="Meccan" order="17" rukus="1"/>
    <sura index="108" ayas="3" start="6204" name="الكوثر" tname="Al-Kawthar" ename="Abundance" type="Meccan" order="15" rukus="1"/>
    <sura index="109" ayas="6" start="6207" name="الكافرون" tname="Al-Kaafiroon" ename="The Disbelievers" type="Meccan" order="18" rukus="1"/>
    <sura index="110" ayas="3" start="6213" name="النصر" tname="An-Nasr" ename="Divine Support" type="Medinan" order="114" rukus="1"/>
    <sura index="111" ayas="5" start="6216" name="المسد" tname="Al-Masad" ename="The Palm Fibre" type="Meccan" order="6" rukus="1"/>
    <sura index="112" ayas="4" start="6221" name="الإخلاص" tname="Al-Ikhlaas" ename="Sincerity" type="Meccan" order="22" rukus="1"/>
    <sura index="113" ayas="5" start="6225" name="الفلق" tname="Al-Falaq" ename="The Dawn" type="Meccan" order="20" rukus="1"/>
    <sura index="114" ayas="6" start="6230" name="الناس" tname="An-Naas" ename="Mankind" type="Meccan" order="21" rukus="1"/>
  </suras>
  <juzs alias="parts">
    <juz index="1" sura="1" aya="1"/>
    <juz index="2" sura="2" aya="142"/>
    <juz index="3" sura="2" aya="253"/>
    <juz index="4" sura="3" aya="93"/>
    <juz index="5" sura="4" aya="24"/>
    <juz index="6" sura="4" aya="148"/>
    <juz index="7" sura="5" aya="82"/>
    <juz index="8" sura="6" aya="111"/>
    <juz index="9" sura="7" aya="88"/>
    <juz index="10" sura="8" aya="41"/>
    <juz index="11" sura="9" aya="93"/>
    <juz index="12" sura="11" aya="6"/>
    <juz index="13" sura="12" aya="53"/>
    <juz index="14" sura="15" aya="1"/>
    <juz index="15" sura="17" aya="1"/>
    <juz index="16" sura="18" aya="75"/>
    <juz index="17" sura="21" aya="1"/>
    <juz index="18" sura="23" aya="1"/>
    <juz index="19" sura="25" aya="21"/>
    <juz index="20" sura="27" aya="56"/>
    <juz index="21" sura="29" aya="46"/>
    <juz index="22" sura="33" aya="31"/>
    <juz index="23" sura="36" aya="28"/>
    <juz index="24" sura="39" aya="32"/>
    <juz index="25" sura="41" aya="47"/>
    <juz index="26" sura="46" aya="1"/>
    <juz index="27" sura="51" aya="31"/>
    <juz index="28" sura="58" aya="1"/>
    <juz index="29" sura="67" aya="1"/>
    <juz index="30" sura="78" aya="1"/>
  </juzs>
```

## Last 100 Lines

```
<page index="524" sura="52" aya="15"/>
    <page index="525" sura="52" aya="32"/>
    <page index="526" sura="53" aya="1"/>
    <page index="527" sura="53" aya="27"/>
    <page index="528" sura="53" aya="45"/>
    <page index="529" sura="54" aya="7"/>
    <page index="530" sura="54" aya="28"/>
    <page index="531" sura="54" aya="50"/>
    <page index="532" sura="55" aya="17"/>
    <page index="533" sura="55" aya="41"/>
    <page index="534" sura="55" aya="68"/>
    <page index="535" sura="56" aya="17"/>
    <page index="536" sura="56" aya="51"/>
    <page index="537" sura="56" aya="77"/>
    <page index="538" sura="57" aya="4"/>
    <page index="539" sura="57" aya="12"/>
    <page index="540" sura="57" aya="19"/>
    <page index="541" sura="57" aya="25"/>
    <page index="542" sura="58" aya="1"/>
    <page index="543" sura="58" aya="7"/>
    <page index="544" sura="58" aya="12"/>
    <page index="545" sura="58" aya="22"/>
    <page index="546" sura="59" aya="4"/>
    <page index="547" sura="59" aya="10"/>
    <page index="548" sura="59" aya="17"/>
    <page index="549" sura="60" aya="1"/>
    <page index="550" sura="60" aya="6"/>
    <page index="551" sura="60" aya="12"/>
    <page index="552" sura="61" aya="6"/>
    <page index="553" sura="62" aya="1"/>
    <page index="554" sura="62" aya="9"/>
    <page index="555" sura="63" aya="5"/>
    <page index="556" sura="64" aya="1"/>
    <page index="557" sura="64" aya="10"/>
    <page index="558" sura="65" aya="1"/>
    <page index="559" sura="65" aya="6"/>
    <page index="560" sura="66" aya="1"/>
    <page index="561" sura="66" aya="8"/>
    <page index="562" sura="67" aya="1"/>
    <page index="563" sura="67" aya="13"/>
    <page index="564" sura="67" aya="27"/>
    <page index="565" sura="68" aya="16"/>
    <page index="566" sura="68" aya="43"/>
    <page index="567" sura="69" aya="9"/>
    <page index="568" sura="69" aya="35"/>
    <page index="569" sura="70" aya="11"/>
    <page index="570" sura="70" aya="40"/>
    <page index="571" sura="71" aya="11"/>
    <page index="572" sura="72" aya="1"/>
    <page index="573" sura="72" aya="14"/>
    <page index="574" sura="73" aya="1"/>
    <page index="575" sura="73" aya="20"/>
    <page index="576" sura="74" aya="18"/>
    <page index="577" sura="74" aya="48"/>
    <page index="578" sura="75" aya="20"/>
    <page index="579" sura="76" aya="6"/>
    <page index="580" sura="76" aya="26"/>
    <page index="581" sura="77" aya="20"/>
    <page index="582" sura="78" aya="1"/>
    <page index="583" sura="78" aya="31"/>
    <page index="584" sura="79" aya="16"/>
    <page index="585" sura="80" aya="1"/>
    <page index="586" sura="81" aya="1"/>
    <page index="587" sura="82" aya="1"/>
    <page index="588" sura="83" aya="7"/>
    <page index="589" sura="83" aya="35"/>
    <page index="590" sura="85" aya="1"/>
    <page index="591" sura="86" aya="1"/>
    <page index="592" sura="87" aya="16"/>
    <page index="593" sura="89" aya="1"/>
    <page index="594" sura="89" aya="24"/>
    <page index="595" sura="91" aya="1"/>
    <page index="596" sura="92" aya="15"/>
    <page index="597" sura="95" aya="1"/>
    <page index="598" sura="97" aya="1"/>
    <page index="599" sura="98" aya="8"/>
    <page index="600" sura="100" aya="10"/>
    <page index="601" sura="103" aya="1"/>
    <page index="602" sura="106" aya="1"/>
    <page index="603" sura="109" aya="1"/>
    <page index="604" sura="112" aya="1"/>
  </pages>
  <sajdas>
    <sajda index="1" sura="7" aya="206" type="recommended"/>
    <sajda index="2" sura="13" aya="15" type="recommended"/>
    <sajda index="3" sura="16" aya="50" type="recommended"/>
    <sajda index="4" sura="17" aya="109" type="recommended"/>
    <sajda index="5" sura="19" aya="58" type="recommended"/>
    <sajda index="6" sura="22" aya="18" type="recommended"/>
    <sajda index="7" sura="22" aya="77" type="recommended"/>
    <sajda index="8" sura="25" aya="60" type="recommended"/>
    <sajda index="9" sura="27" aya="26" type="recommended"/>
    <sajda index="10" sura="32" aya="15" type="obligatory"/>
    <sajda index="11" sura="38" aya="24" type="recommended"/>
    <sajda index="12" sura="41" aya="38" type="obligatory"/>
    <sajda index="13" sura="53" aya="62" type="obligatory"/>
    <sajda index="14" sura="84" aya="21" type="recommended"/>
    <sajda index="15" sura="96" aya="19" type="obligatory"/>
  </sajdas>
</quran>
```

---

# Final Statistics

- Total Files Analyzed: 2
- Total Dataset Size: 0.10 MB

## File Type Distribution

- Unknown: 1
- XML: 1

# Notes For Enhancement Request

- Dataset structure documented.
- File formats documented.
- Representative content samples included.
- Integrity hashes recorded.
- Ready for architecture review and enhancement planning.
