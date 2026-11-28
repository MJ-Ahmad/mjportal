# UQNS Quran Text Dataset Analysis

Generated: 2026-11-29 04:33:28.104795

## Source Directory

`/root/source/repo/uqns/data/quran-text`

## Directory Tree

```text
quran-text
├── SQL-MySql-dump-file
│   ├── quran-simple-clean.sql
│   ├── quran-simple-minimal.sql
│   ├── quran-simple-plain.sql
│   ├── quran-simple.sql
│   ├── quran-uthmani-minimal.sql
│   └── quran-uthmani.sql
├── text-file
│   ├── quran-simple-clean.txt
│   ├── quran-simple-minimal.txt
│   ├── quran-simple-plain.txt
│   ├── quran-simple.txt
│   ├── quran-uthmani-minimal.txt
│   └── quran-uthmani.txt
├── text-file-with-aya-numbers
│   ├── quran-simple-clean.txt
│   ├── quran-simple-minimal.txt
│   ├── quran-simple-plain.txt
│   ├── quran-simple.txt
│   ├── quran-uthmani-minimal.txt
│   └── quran-uthmani.txt
└── XML-file
    ├── quran-simple-clean.xml
    ├── quran-simple-minimal.xml
    ├── quran-simple-plain.xml
    ├── quran-simple.xml
    ├── quran-uthmani-minimal.xml
    └── quran-uthmani.xml
```

## Dataset Summary

- Total Files: 24
- Total Directories: 4

---

# 1. SQL-MySql-dump-file/quran-simple-clean.sql

## Metadata

- File Name: `quran-simple-clean.sql`
- Relative Path: `SQL-MySql-dump-file/quran-simple-clean.sql`
- File Type: `SQL Dump`
- Size: `0.84 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `36a47703efc55f45e1e93ac0dc03512217d1bfc674a09f5f618539bf28f718a3`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Simple Clean, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بسم الله الرحمن الرحيم إذا جاء نصر الله والفتح'),
(6215, 110, 2, 'ورأيت الناس يدخلون في دين الله أفواجا'),
(6216, 110, 3, 'فسبح بحمد ربك واستغفره ۚ إنه كان توابا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بسم الله الرحمن الرحيم تبت يدا أبي لهب وتب'),
(6218, 111, 2, 'ما أغنى عنه ماله وما كسب'),
(6219, 111, 3, 'سيصلى نارا ذات لهب'),
(6220, 111, 4, 'وامرأته حمالة الحطب'),
(6221, 111, 5, 'في جيدها حبل من مسد');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بسم الله الرحمن الرحيم قل هو الله أحد'),
(6223, 112, 2, 'الله الصمد'),
(6224, 112, 3, 'لم يلد ولم يولد'),
(6225, 112, 4, 'ولم يكن له كفوا أحد');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بسم الله الرحمن الرحيم قل أعوذ برب الفلق'),
(6227, 113, 2, 'من شر ما خلق'),
(6228, 113, 3, 'ومن شر غاسق إذا وقب'),
(6229, 113, 4, 'ومن شر النفاثات في العقد'),
(6230, 113, 5, 'ومن شر حاسد إذا حسد');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بسم الله الرحمن الرحيم قل أعوذ برب الناس'),
(6232, 114, 2, 'ملك الناس'),
(6233, 114, 3, 'إله الناس'),
(6234, 114, 4, 'من شر الوسواس الخناس'),
(6235, 114, 5, 'الذي يوسوس في صدور الناس'),
(6236, 114, 6, 'من الجنة والناس');
```

---

# 2. SQL-MySql-dump-file/quran-simple-minimal.sql

## Metadata

- File Name: `quran-simple-minimal.sql`
- Relative Path: `SQL-MySql-dump-file/quran-simple-minimal.sql`
- File Type: `SQL Dump`
- Size: `1.21 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `e926e2d4be55122b3fb061a4a0d43aaf0e2bdf77bf203a2716e0479c50a3685a`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ إِذا جاءَ نَصرُ اللَّهِ وَالفَتحُ'),
(6215, 110, 2, 'وَرَأَيتَ النّاسَ يَدخُلونَ في دينِ اللَّهِ أَفواجًا'),
(6216, 110, 3, 'فَسَبِّح بِحَمدِ رَبِّكَ وَاستَغفِرهُ ۚ إِنَّهُ كانَ تَوّابًا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ تَبَّت يَدا أَبي لَهَبٍ وَتَبَّ'),
(6218, 111, 2, 'ما أَغنىٰ عَنهُ مالُهُ وَما كَسَبَ'),
(6219, 111, 3, 'سَيَصلىٰ نارًا ذاتَ لَهَبٍ'),
(6220, 111, 4, 'وَامرَأَتُهُ حَمّالَةَ الحَطَبِ'),
(6221, 111, 5, 'في جيدِها حَبلٌ مِن مَسَدٍ');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل هُوَ اللَّهُ أَحَدٌ'),
(6223, 112, 2, 'اللَّهُ الصَّمَدُ'),
(6224, 112, 3, 'لَم يَلِد وَلَم يولَد'),
(6225, 112, 4, 'وَلَم يَكُن لَهُ كُفُوًا أَحَدٌ');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ الفَلَقِ'),
(6227, 113, 2, 'مِن شَرِّ ما خَلَقَ'),
(6228, 113, 3, 'وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ'),
(6229, 113, 4, 'وَمِن شَرِّ النَّفّاثاتِ فِي العُقَدِ'),
(6230, 113, 5, 'وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ'),
(6232, 114, 2, 'مَلِكِ النّاسِ'),
(6233, 114, 3, 'إِلـٰهِ النّاسِ'),
(6234, 114, 4, 'مِن شَرِّ الوَسواسِ الخَنّاسِ'),
(6235, 114, 5, 'الَّذي يُوَسوِسُ في صُدورِ النّاسِ'),
(6236, 114, 6, 'مِنَ الجِنَّةِ وَالنّاسِ');
```

---

# 3. SQL-MySql-dump-file/quran-simple-plain.sql

## Metadata

- File Name: `quran-simple-plain.sql`
- Relative Path: `SQL-MySql-dump-file/quran-simple-plain.sql`
- File Type: `SQL Dump`
- Size: `1.38 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `5617a8983715692ed865380bce776613b56c2d0d040dbfe00a2bc25652a8c243`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Plain, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ إِذَا جَاءَ نَصْرُ اللَّهِ وَالْفَتْحُ'),
(6215, 110, 2, 'وَرَأَيْتَ النَّاسَ يَدْخُلُونَ فِي دِينِ اللَّهِ أَفْوَاجًا'),
(6216, 110, 3, 'فَسَبِّحْ بِحَمْدِ رَبِّكَ وَاسْتَغْفِرْهُ ۚ إِنَّهُ كَانَ تَوَّابًا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ تَبَّتْ يَدَا أَبِي لَهَبٍ وَتَبَّ'),
(6218, 111, 2, 'مَا أَغْنَىٰ عَنْهُ مَالُهُ وَمَا كَسَبَ'),
(6219, 111, 3, 'سَيَصْلَىٰ نَارًا ذَاتَ لَهَبٍ'),
(6220, 111, 4, 'وَامْرَأَتُهُ حَمَّالَةَ الْحَطَبِ'),
(6221, 111, 5, 'فِي جِيدِهَا حَبْلٌ مِنْ مَسَدٍ');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ هُوَ اللَّهُ أَحَدٌ'),
(6223, 112, 2, 'اللَّهُ الصَّمَدُ'),
(6224, 112, 3, 'لَمْ يَلِدْ وَلَمْ يُولَدْ'),
(6225, 112, 4, 'وَلَمْ يَكُنْ لَهُ كُفُوًا أَحَدٌ');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ الْفَلَقِ'),
(6227, 113, 2, 'مِنْ شَرِّ مَا خَلَقَ'),
(6228, 113, 3, 'وَمِنْ شَرِّ غَاسِقٍ إِذَا وَقَبَ'),
(6229, 113, 4, 'وَمِنْ شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ'),
(6230, 113, 5, 'وَمِنْ شَرِّ حَاسِدٍ إِذَا حَسَدَ');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ'),
(6232, 114, 2, 'مَلِكِ النَّاسِ'),
(6233, 114, 3, 'إِلَـٰهِ النَّاسِ'),
(6234, 114, 4, 'مِنْ شَرِّ الْوَسْوَاسِ الْخَنَّاسِ'),
(6235, 114, 5, 'الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ'),
(6236, 114, 6, 'مِنَ الْجِنَّةِ وَالنَّاسِ');
```

---

# 4. SQL-MySql-dump-file/quran-simple.sql

## Metadata

- File Name: `quran-simple.sql`
- Relative Path: `SQL-MySql-dump-file/quran-simple.sql`
- File Type: `SQL Dump`
- Size: `1.38 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `c064883d48a635505e496ceb074be48bd50f7973123038f2c68120694aa5b7dd`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ إِذَا جَاءَ نَصْرُ اللَّهِ وَالْفَتْحُ'),
(6215, 110, 2, 'وَرَأَيْتَ النَّاسَ يَدْخُلُونَ فِي دِينِ اللَّهِ أَفْوَاجًا'),
(6216, 110, 3, 'فَسَبِّحْ بِحَمْدِ رَبِّكَ وَاسْتَغْفِرْهُ ۚ إِنَّهُ كَانَ تَوَّابًا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ تَبَّتْ يَدَا أَبِي لَهَبٍ وَتَبَّ'),
(6218, 111, 2, 'مَا أَغْنَىٰ عَنْهُ مَالُهُ وَمَا كَسَبَ'),
(6219, 111, 3, 'سَيَصْلَىٰ نَارًا ذَاتَ لَهَبٍ'),
(6220, 111, 4, 'وَامْرَأَتُهُ حَمَّالَةَ الْحَطَبِ'),
(6221, 111, 5, 'فِي جِيدِهَا حَبْلٌ مِّن مَّسَدٍ');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ هُوَ اللَّهُ أَحَدٌ'),
(6223, 112, 2, 'اللَّهُ الصَّمَدُ'),
(6224, 112, 3, 'لَمْ يَلِدْ وَلَمْ يُولَدْ'),
(6225, 112, 4, 'وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ الْفَلَقِ'),
(6227, 113, 2, 'مِن شَرِّ مَا خَلَقَ'),
(6228, 113, 3, 'وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ'),
(6229, 113, 4, 'وَمِن شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ'),
(6230, 113, 5, 'وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ'),
(6232, 114, 2, 'مَلِكِ النَّاسِ'),
(6233, 114, 3, 'إِلَـٰهِ النَّاسِ'),
(6234, 114, 4, 'مِن شَرِّ الْوَسْوَاسِ الْخَنَّاسِ'),
(6235, 114, 5, 'الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ'),
(6236, 114, 6, 'مِنَ الْجِنَّةِ وَالنَّاسِ');
```

---

# 5. SQL-MySql-dump-file/quran-uthmani-minimal.sql

## Metadata

- File Name: `quran-uthmani-minimal.sql`
- Relative Path: `SQL-MySql-dump-file/quran-uthmani-minimal.sql`
- File Type: `SQL Dump`
- Size: `1.23 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `5a123f4f1bd0f77c20ff3aaf73ef259e6a2dce732052d121fc9c51390d44f322`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ إِذا جاءَ نَصرُ اللَّهِ وَالفَتحُ'),
(6215, 110, 2, 'وَرَأَيتَ النّاسَ يَدخُلونَ فى دينِ اللَّهِ أَفواجًا'),
(6216, 110, 3, 'فَسَبِّح بِحَمدِ رَبِّكَ وَاستَغفِرهُ ۚ إِنَّهُ كانَ تَوّابًا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ تَبَّت يَدا أَبى لَهَبٍ وَتَبَّ'),
(6218, 111, 2, 'ما أَغنىٰ عَنهُ مالُهُ وَما كَسَبَ'),
(6219, 111, 3, 'سَيَصلىٰ نارًا ذاتَ لَهَبٍ'),
(6220, 111, 4, 'وَامرَأَتُهُ حَمّالَةَ الحَطَبِ'),
(6221, 111, 5, 'فى جيدِها حَبلٌ مِن مَسَدٍ');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل هُوَ اللَّهُ أَحَدٌ'),
(6223, 112, 2, 'اللَّهُ الصَّمَدُ'),
(6224, 112, 3, 'لَم يَلِد وَلَم يولَد'),
(6225, 112, 4, 'وَلَم يَكُن لَهُ كُفُوًا أَحَدٌ');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ الفَلَقِ'),
(6227, 113, 2, 'مِن شَرِّ ما خَلَقَ'),
(6228, 113, 3, 'وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ'),
(6229, 113, 4, 'وَمِن شَرِّ النَّفّـٰثـٰتِ فِى العُقَدِ'),
(6230, 113, 5, 'وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ'),
(6232, 114, 2, 'مَلِكِ النّاسِ'),
(6233, 114, 3, 'إِلـٰهِ النّاسِ'),
(6234, 114, 4, 'مِن شَرِّ الوَسواسِ الخَنّاسِ'),
(6235, 114, 5, 'الَّذى يُوَسوِسُ فى صُدورِ النّاسِ'),
(6236, 114, 6, 'مِنَ الجِنَّةِ وَالنّاسِ');
```

---

# 6. SQL-MySql-dump-file/quran-uthmani.sql

## Metadata

- File Name: `quran-uthmani.sql`
- Relative Path: `SQL-MySql-dump-file/quran-uthmani.sql`
- File Type: `SQL Dump`
- Size: `1.43 MB`
- Line Count: `6642`
- Encoding: `UTF-8 (assumed)`
- SHA256: `c5c760c66c5c5ca6d25a0566394d7f28449fe5cf86b24a5feabd549ad94937ec`

## Sample Structure

```text
-- phpMyAdmin SQL Dump
```

## First 40 Lines

```
-- phpMyAdmin SQL Dump
-- version 2.11.4
-- http://www.phpmyadmin.net


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani, Version 1.1)
#  Copyright (C) 2017-2026 MJ Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================


--
-- Database: `quran`
--

CREATE DATABASE IF NOT EXISTS `quran` CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `quran`;


-- --------------------------------------------------------

--
-- Table structure for table `quran_text`
--

DROP TABLE IF EXISTS `quran_text`;
CREATE TABLE `quran_text` (
  `index` int(4) NOT NULL auto_increment,
  `sura` int(3) NOT NULL default '0',
  `aya` int(3) NOT NULL default '0',
  `text` text NOT NULL,
  PRIMARY KEY  (`index`)
) ENGINE=MyISAM DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;


--
```

## Last 40 Lines

```
-- Sura 110 (النصر)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6214, 110, 1, 'بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ إِذَا جَآءَ نَصْرُ ٱللَّهِ وَٱلْفَتْحُ'),
(6215, 110, 2, 'وَرَأَيْتَ ٱلنَّاسَ يَدْخُلُونَ فِى دِينِ ٱللَّهِ أَفْوَاجًۭا'),
(6216, 110, 3, 'فَسَبِّحْ بِحَمْدِ رَبِّكَ وَٱسْتَغْفِرْهُ ۚ إِنَّهُۥ كَانَ تَوَّابًۢا');

-- Sura 111 (المسد)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6217, 111, 1, 'بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ تَبَّتْ يَدَآ أَبِى لَهَبٍۢ وَتَبَّ'),
(6218, 111, 2, 'مَآ أَغْنَىٰ عَنْهُ مَالُهُۥ وَمَا كَسَبَ'),
(6219, 111, 3, 'سَيَصْلَىٰ نَارًۭا ذَاتَ لَهَبٍۢ'),
(6220, 111, 4, 'وَٱمْرَأَتُهُۥ حَمَّالَةَ ٱلْحَطَبِ'),
(6221, 111, 5, 'فِى جِيدِهَا حَبْلٌۭ مِّن مَّسَدٍۭ');

-- Sura 112 (الإخلاص)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6222, 112, 1, 'بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ قُلْ هُوَ ٱللَّهُ أَحَدٌ'),
(6223, 112, 2, 'ٱللَّهُ ٱلصَّمَدُ'),
(6224, 112, 3, 'لَمْ يَلِدْ وَلَمْ يُولَدْ'),
(6225, 112, 4, 'وَلَمْ يَكُن لَّهُۥ كُفُوًا أَحَدٌۢ');

-- Sura 113 (الفلق)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6226, 113, 1, 'بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ ٱلْفَلَقِ'),
(6227, 113, 2, 'مِن شَرِّ مَا خَلَقَ'),
(6228, 113, 3, 'وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ'),
(6229, 113, 4, 'وَمِن شَرِّ ٱلنَّفَّـٰثَـٰتِ فِى ٱلْعُقَدِ'),
(6230, 113, 5, 'وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ');

-- Sura 114 (الناس)
INSERT INTO `quran_text` (`index`, `sura`, `aya`, `text`) VALUES
(6231, 114, 1, 'بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ'),
(6232, 114, 2, 'مَلِكِ ٱلنَّاسِ'),
(6233, 114, 3, 'إِلَـٰهِ ٱلنَّاسِ'),
(6234, 114, 4, 'مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ'),
(6235, 114, 5, 'ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ'),
(6236, 114, 6, 'مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ');
```

---

# 7. XML-file/quran-simple-clean.xml

## Metadata

- File Name: `quran-simple-clean.xml`
- Relative Path: `XML-file/quran-simple-clean.xml`
- File Type: `XML`
- Size: `0.90 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `12cb2ea376b4cf164d47d171099a98fb09abd5a56ab53b292519342283b59684`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ-Ahmad Quran Text (Simple Clean, Version 1.1)
#  Copyright (C) 2017-2026 MJ-Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ-Ahmad Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بسم الله الرحمن الرحيم" />
		<aya index="2" text="الحمد لله رب العالمين" />
		<aya index="3" text="الرحمن الرحيم" />
		<aya index="4" text="مالك يوم الدين" />
		<aya index="5" text="إياك نعبد وإياك نستعين" />
		<aya index="6" text="اهدنا الصراط المستقيم" />
		<aya index="7" text="صراط الذين أنعمت عليهم غير المغضوب عليهم ولا الضالين" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الم" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="ذلك الكتاب لا ريب ۛ فيه ۛ هدى للمتقين" />
		<aya index="3" text="الذين يؤمنون بالغيب ويقيمون الصلاة ومما رزقناهم ينفقون" />
		<aya index="4" text="والذين يؤمنون بما أنزل إليك وما أنزل من قبلك وبالآخرة هم يوقنون" />
		<aya index="5" text="أولئك على هدى من ربهم ۖ وأولئك هم المفلحون" />
		<aya index="6" text="إن الذين كفروا سواء عليهم أأنذرتهم أم لم تنذرهم لا يؤمنون" />
		<aya index="7" text="ختم الله على قلوبهم وعلى سمعهم ۖ وعلى أبصارهم غشاوة ۖ ولهم عذاب عظيم" />
		<aya index="8" text="ومن الناس من يقول آمنا بالله وباليوم الآخر وما هم بمؤمنين" />
		<aya index="9" text="يخادعون الله والذين آمنوا وما يخدعون إلا أنفسهم وما يشعرون" />
		<aya index="10" text="في قلوبهم مرض فزادهم الله مرضا ۖ ولهم عذاب أليم بما كانوا يكذبون" />
		<aya index="11" text="وإذا قيل لهم لا تفسدوا في الأرض قالوا إنما نحن مصلحون" />
		<aya index="12" text="ألا إنهم هم المفسدون ولكن لا يشعرون" />
		<aya index="13" text="وإذا قيل لهم آمنوا كما آمن الناس قالوا أنؤمن كما آمن السفهاء ۗ ألا إنهم هم السفهاء ولكن لا يعلمون" />
		<aya index="14" text="وإذا لقوا الذين آمنوا قالوا آمنا وإذا خلوا إلى شياطينهم قالوا إنا معكم إنما نحن مستهزئون" />
		<aya index="15" text="الله يستهزئ بهم ويمدهم في طغيانهم يعمهون" />
		<aya index="16" text="أولئك الذين اشتروا الضلالة بالهدى فما ربحت تجارتهم وما كانوا مهتدين" />
```

## Last 40 Lines

```
<aya index="2" text="لا أعبد ما تعبدون" />
		<aya index="3" text="ولا أنتم عابدون ما أعبد" />
		<aya index="4" text="ولا أنا عابد ما عبدتم" />
		<aya index="5" text="ولا أنتم عابدون ما أعبد" />
		<aya index="6" text="لكم دينكم ولي دين" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إذا جاء نصر الله والفتح" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="ورأيت الناس يدخلون في دين الله أفواجا" />
		<aya index="3" text="فسبح بحمد ربك واستغفره ۚ إنه كان توابا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تبت يدا أبي لهب وتب" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="ما أغنى عنه ماله وما كسب" />
		<aya index="3" text="سيصلى نارا ذات لهب" />
		<aya index="4" text="وامرأته حمالة الحطب" />
		<aya index="5" text="في جيدها حبل من مسد" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قل هو الله أحد" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="الله الصمد" />
		<aya index="3" text="لم يلد ولم يولد" />
		<aya index="4" text="ولم يكن له كفوا أحد" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قل أعوذ برب الفلق" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="من شر ما خلق" />
		<aya index="3" text="ومن شر غاسق إذا وقب" />
		<aya index="4" text="ومن شر النفاثات في العقد" />
		<aya index="5" text="ومن شر حاسد إذا حسد" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قل أعوذ برب الناس" bismillah="بسم الله الرحمن الرحيم" />
		<aya index="2" text="ملك الناس" />
		<aya index="3" text="إله الناس" />
		<aya index="4" text="من شر الوسواس الخناس" />
		<aya index="5" text="الذي يوسوس في صدور الناس" />
		<aya index="6" text="من الجنة والناس" />
	</sura>
</quran>
```

---

# 8. XML-file/quran-simple-minimal.xml

## Metadata

- File Name: `quran-simple-minimal.xml`
- Relative Path: `XML-file/quran-simple-minimal.xml`
- File Type: `XML`
- Size: `1.27 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `754f9de1e0574a0dc0c55c9c198af8bbbe16366eb737a0d7c4c06f2d70943e57`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Quran Text (Simple Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ-Ahmad Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ-Ahmad Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="الحَمدُ لِلَّهِ رَبِّ العالَمينَ" />
		<aya index="3" text="الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="4" text="مالِكِ يَومِ الدّينِ" />
		<aya index="5" text="إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ" />
		<aya index="6" text="اهدِنَا الصِّراطَ المُستَقيمَ" />
		<aya index="7" text="صِراطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الم" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="ذٰلِكَ الكِتابُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ" />
		<aya index="3" text="الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلاةَ وَمِمّا رَزَقناهُم يُنفِقونَ" />
		<aya index="4" text="وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالآخِرَةِ هُم يوقِنونَ" />
		<aya index="5" text="أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ" />
		<aya index="6" text="إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم أَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ" />
		<aya index="7" text="خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصارِهِم غِشاوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ" />
		<aya index="8" text="وَمِنَ النّاسِ مَن يَقولُ آمَنّا بِاللَّهِ وَبِاليَومِ الآخِرِ وَما هُم بِمُؤمِنينَ" />
		<aya index="9" text="يُخادِعونَ اللَّهَ وَالَّذينَ آمَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ" />
		<aya index="10" text="في قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ" />
		<aya index="11" text="وَإِذا قيلَ لَهُم لا تُفسِدوا فِي الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ" />
		<aya index="12" text="أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ" />
		<aya index="13" text="وَإِذا قيلَ لَهُم آمِنوا كَما ��مَنَ النّاسُ قالوا أَنُؤمِنُ كَما آمَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ" />
		<aya index="14" text="وَإِذا لَقُوا الَّذينَ آمَنوا قالوا آمَنّا وَإِذا خَلَوا إِلىٰ شَياطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِئونَ" />
		<aya index="15" text="اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم في طُغيانِهِم يَعمَهونَ" />
		<aya index="16" text="أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلالَةَ بِالهُدىٰ فَما رَبِحَت تِجارَتُهُم وَما كانوا مُهتَدينَ" />
```

## Last 40 Lines

```
<aya index="2" text="لا أَعبُدُ ما تَعبُدونَ" />
		<aya index="3" text="وَلا أَنتُم عابِدونَ ما أَعبُدُ" />
		<aya index="4" text="وَلا أَنا عابِدٌ ما عَبَدتُم" />
		<aya index="5" text="وَلا أَنتُم عابِدونَ ما أَعبُدُ" />
		<aya index="6" text="لَكُم دينُكُم وَلِيَ دينِ" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إِذا جاءَ نَصرُ اللَّهِ وَالفَتحُ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="وَرَأَيتَ النّاسَ يَدخُلونَ في دينِ اللَّهِ أَفواجًا" />
		<aya index="3" text="فَسَبِّح بِحَمدِ رَبِّكَ وَاستَغفِرهُ ۚ إِنَّهُ كانَ تَوّابًا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تَبَّت يَدا أَبي لَهَبٍ وَتَبَّ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="ما أَغنىٰ عَنهُ مالُهُ وَما كَسَبَ" />
		<aya index="3" text="سَيَصلىٰ نارًا ذاتَ لَهَبٍ" />
		<aya index="4" text="وَامرَأَتُهُ حَمّالَةَ الحَطَبِ" />
		<aya index="5" text="في جيدِها حَبلٌ مِن مَسَدٍ" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قُل هُوَ اللَّهُ أَحَدٌ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="اللَّهُ الصَّمَدُ" />
		<aya index="3" text="لَم يَلِد وَلَم يولَد" />
		<aya index="4" text="وَلَم يَكُن لَهُ كُفُوًا أَحَدٌ" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قُل أَعوذُ بِرَبِّ الفَلَقِ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="مِن شَرِّ ما خَلَقَ" />
		<aya index="3" text="وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ" />
		<aya index="4" text="وَمِن شَرِّ النَّفّاثاتِ فِي العُقَدِ" />
		<aya index="5" text="وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قُل أَعوذُ بِرَبِّ النّاسِ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="مَلِكِ النّاسِ" />
		<aya index="3" text="إِلـٰهِ النّاسِ" />
		<aya index="4" text="مِن شَرِّ الوَسواسِ الخَنّاسِ" />
		<aya index="5" text="الَّذي يُوَسوِسُ في صُدورِ النّاسِ" />
		<aya index="6" text="مِنَ الجِنَّةِ وَالنّاسِ" />
	</sura>
</quran>
```

---

# 9. XML-file/quran-simple-plain.xml

## Metadata

- File Name: `quran-simple-plain.xml`
- Relative Path: `XML-file/quran-simple-plain.xml`
- File Type: `XML`
- Size: `1.44 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `15ba92a4035cde07a903b96f99479961009879040fd39f8bd1927452689a9fd1`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Simple Plain, Version 1.1)
#  Copyright (C) 2017-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ" />
		<aya index="3" text="الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="4" text="مَالِكِ يَوْمِ الدِّينِ" />
		<aya index="5" text="إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ" />
		<aya index="6" text="اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ" />
		<aya index="7" text="صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الم" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِلْمُتَّقِينَ" />
		<aya index="3" text="الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنْفِقُونَ" />
		<aya index="4" text="وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنْزِلَ إِلَيْكَ وَمَا أُنْزِلَ مِنْ قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ" />
		<aya index="5" text="أُولَـٰئِكَ عَلَىٰ هُدًى مِنْ رَبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ" />
		<aya index="6" text="إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنْذَرْتَهُمْ أَمْ لَمْ تُنْذِرْهُمْ لَا يُؤْمِنُونَ" />
		<aya index="7" text="خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ" />
		<aya index="8" text="وَمِنَ النَّاسِ مَنْ يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُمْ بِمُؤْمِنِينَ" />
		<aya index="9" text="يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنْفُسَهُمْ وَمَا يَشْعُرُونَ" />
		<aya index="10" text="فِي قُلُوبِهِمْ مَرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ" />
		<aya index="11" text="وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّمَا نَحْنُ مُصْلِحُونَ" />
		<aya index="12" text="أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِنْ لَا يَشْعُرُونَ" />
		<aya index="13" text="وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِنْ لَا يَعْلَمُونَ" />
		<aya index="14" text="وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ" />
		<aya index="15" text="اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ" />
		<aya index="16" text="أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَتْ تِجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ" />
```

## Last 40 Lines

```
<aya index="2" text="لَا أَعْبُدُ مَا تَعْبُدُونَ" />
		<aya index="3" text="وَلَا أَنْتُمْ عَابِدُونَ مَا أَعْبُدُ" />
		<aya index="4" text="وَلَا أَنَا عَابِدٌ مَا عَبَدْتُمْ" />
		<aya index="5" text="وَلَا أَنْتُمْ عَابِدُونَ مَا أَعْبُدُ" />
		<aya index="6" text="لَكُمْ دِينُكُمْ وَلِيَ دِينِ" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إِذَا جَاءَ نَصْرُ اللَّهِ وَالْفَتْحُ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="وَرَأَيْتَ النَّاسَ يَدْخُلُونَ فِي دِينِ اللَّهِ أَفْوَاجًا" />
		<aya index="3" text="فَسَبِّحْ بِحَمْدِ رَبِّكَ وَاسْتَغْفِرْهُ ۚ إِنَّهُ كَانَ تَوَّابًا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تَبَّتْ يَدَا أَبِي لَهَبٍ وَتَبَّ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مَا أَغْنَىٰ عَنْهُ مَالُهُ وَمَا كَسَبَ" />
		<aya index="3" text="سَيَصْلَىٰ نَارًا ذَاتَ لَهَبٍ" />
		<aya index="4" text="وَامْرَأَتُهُ حَمَّالَةَ الْحَطَبِ" />
		<aya index="5" text="فِي جِيدِهَا حَبْلٌ مِنْ مَسَدٍ" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قُلْ هُوَ اللَّهُ أَحَدٌ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="اللَّهُ الصَّمَدُ" />
		<aya index="3" text="لَمْ يَلِدْ وَلَمْ يُولَدْ" />
		<aya index="4" text="وَلَمْ يَكُنْ لَهُ كُفُوًا أَحَدٌ" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ الْفَلَقِ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مِنْ شَرِّ مَا خَلَقَ" />
		<aya index="3" text="وَمِنْ شَرِّ غَاسِقٍ إِذَا وَقَبَ" />
		<aya index="4" text="وَمِنْ شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ" />
		<aya index="5" text="وَمِنْ شَرِّ حَاسِدٍ إِذَا حَسَدَ" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ النَّاسِ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مَلِكِ النَّاسِ" />
		<aya index="3" text="إِلَـٰهِ النَّاسِ" />
		<aya index="4" text="مِنْ شَرِّ الْوَسْوَاسِ الْخَنَّاسِ" />
		<aya index="5" text="الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ" />
		<aya index="6" text="مِنَ الْجِنَّةِ وَالنَّاسِ" />
	</sura>
</quran>
```

---

# 10. XML-file/quran-simple.xml

## Metadata

- File Name: `quran-simple.xml`
- Relative Path: `XML-file/quran-simple.xml`
- File Type: `XML`
- Size: `1.43 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `792a6156f755424c3b13c27ca44ac3e333b737c39a0f11345cd6b91d673f8d97`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Simple, Version 1.1)
#  Copyright (C) 2017-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ" />
		<aya index="3" text="الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="4" text="مَالِكِ يَوْمِ الدِّينِ" />
		<aya index="5" text="إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ" />
		<aya index="6" text="اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ" />
		<aya index="7" text="صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الم" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ" />
		<aya index="3" text="الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنفِقُونَ" />
		<aya index="4" text="وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنزِلَ إِلَيْكَ وَمَا أُنزِلَ مِن قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ" />
		<aya index="5" text="أُولَـٰئِكَ عَلَىٰ هُدًى مِّن رَّبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ" />
		<aya index="6" text="إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ" />
		<aya index="7" text="خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ" />
		<aya index="8" text="وَمِنَ النَّاسِ مَن يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُم بِمُؤْمِنِينَ" />
		<aya index="9" text="يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنفُسَهُمْ وَمَا يَشْعُرُونَ" />
		<aya index="10" text="فِي قُلُوبِهِم مَّرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ" />
		<aya index="11" text="وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّ��َا نَحْنُ مُصْلِحُونَ" />
		<aya index="12" text="أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ" />
		<aya index="13" text="وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِن لَّا يَعْلَمُونَ" />
		<aya index="14" text="وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ" />
		<aya index="15" text="اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ" />
		<aya index="16" text="أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَت تِّجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ" />
```

## Last 40 Lines

```
<aya index="2" text="لَا أَعْبُدُ مَا تَعْبُدُونَ" />
		<aya index="3" text="وَلَا أَنتُمْ عَابِدُونَ مَا أَعْبُدُ" />
		<aya index="4" text="وَلَا أَنَا عَابِدٌ مَّا عَبَدتُّمْ" />
		<aya index="5" text="وَلَا أَنتُمْ عَابِدُونَ مَا أَعْبُدُ" />
		<aya index="6" text="لَكُمْ دِينُكُمْ وَلِيَ دِينِ" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إِذَا جَاءَ نَصْرُ اللَّهِ وَالْفَتْحُ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="وَرَأَيْتَ النَّاسَ يَدْخُلُونَ فِي دِينِ اللَّهِ أَفْوَاجًا" />
		<aya index="3" text="فَسَبِّحْ بِحَمْدِ رَبِّكَ وَاسْتَغْفِرْهُ ۚ إِنَّهُ كَانَ تَوَّابًا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تَبَّتْ يَدَا أَبِي لَهَبٍ وَتَبَّ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مَا أَغْنَىٰ عَنْهُ مَالُهُ وَمَا كَسَبَ" />
		<aya index="3" text="سَيَصْلَىٰ نَارًا ذَاتَ لَهَبٍ" />
		<aya index="4" text="وَامْرَأَتُهُ حَمَّالَةَ الْحَطَبِ" />
		<aya index="5" text="فِي جِيدِهَا حَبْلٌ مِّن مَّسَدٍ" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قُلْ هُوَ اللَّهُ أَحَدٌ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="اللَّهُ الصَّمَدُ" />
		<aya index="3" text="لَمْ يَلِدْ وَلَمْ يُولَدْ" />
		<aya index="4" text="وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ الْفَلَقِ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مِن شَرِّ مَا خَلَقَ" />
		<aya index="3" text="وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ" />
		<aya index="4" text="وَمِن شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ" />
		<aya index="5" text="وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ النَّاسِ" bismillah="بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ" />
		<aya index="2" text="مَلِكِ النَّاسِ" />
		<aya index="3" text="إِلَـٰهِ النَّاسِ" />
		<aya index="4" text="مِن شَرِّ الْوَسْوَاسِ الْخَنَّاسِ" />
		<aya index="5" text="الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ" />
		<aya index="6" text="مِنَ الْجِنَّةِ وَالنَّاسِ" />
	</sura>
</quran>
```

---

# 11. XML-file/quran-uthmani-minimal.xml

## Metadata

- File Name: `quran-uthmani-minimal.xml`
- Relative Path: `XML-file/quran-uthmani-minimal.xml`
- File Type: `XML`
- Size: `1.28 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `42a02ee55d0252386f6ef14eda753634a4f45bec1a59a5cd513230bb1d7b18c0`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Uthmani Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Ahmad Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Ahmad Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="الحَمدُ لِلَّهِ رَبِّ العـٰلَمينَ" />
		<aya index="3" text="الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="4" text="مـٰلِكِ يَومِ الدّينِ" />
		<aya index="5" text="إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ" />
		<aya index="6" text="اهدِنَا الصِّرٰطَ المُستَقيمَ" />
		<aya index="7" text="صِرٰطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الم" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="ذٰلِكَ الكِتـٰبُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ" />
		<aya index="3" text="الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلوٰةَ وَمِمّا رَزَقنـٰهُم يُنفِقونَ" />
		<aya index="4" text="وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالـٔاخِرَةِ هُم يوقِنونَ" />
		<aya index="5" text="أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ" />
		<aya index="6" text="إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم ءَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ" />
		<aya index="7" text="خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصـٰرِهِم غِشـٰوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ" />
		<aya index="8" text="وَمِنَ النّاسِ مَن يَقولُ ءامَنّا بِاللَّهِ وَبِاليَومِ الـٔاخِرِ وَما هُم بِمُؤمِنينَ" />
		<aya index="9" text="يُخـٰدِعونَ اللَّهَ وَالَّذينَ ءامَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ" />
		<aya index="10" text="فى قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ" />
		<aya index="11" text="وَإِذا قيلَ لَهُم لا تُفسِدوا فِى الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ" />
		<aya index="12" text="أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ" />
		<aya index="13" text="وَإِذا قيلَ لَهُم ءامِنوا كَما ءامَنَ النّاسُ ��الوا أَنُؤمِنُ كَما ءامَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ" />
		<aya index="14" text="وَإِذا لَقُوا الَّذينَ ءامَنوا قالوا ءامَنّا وَإِذا خَلَوا إِلىٰ شَيـٰطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِءونَ" />
		<aya index="15" text="اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم فى طُغيـٰنِهِم يَعمَهونَ" />
		<aya index="16" text="أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلـٰلَةَ بِالهُدىٰ فَما رَبِحَت تِجـٰرَتُهُم وَما كانوا مُهتَدينَ" />
```

## Last 40 Lines

```
<aya index="2" text="لا أَعبُدُ ما تَعبُدونَ" />
		<aya index="3" text="وَلا أَنتُم عـٰبِدونَ ما أَعبُدُ" />
		<aya index="4" text="وَلا أَنا۠ عابِدٌ ما عَبَدتُم" />
		<aya index="5" text="وَلا أَنتُم عـٰبِدونَ ما أَعبُدُ" />
		<aya index="6" text="لَكُم دينُكُم وَلِىَ دينِ" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إِذا جاءَ نَصرُ اللَّهِ وَالفَتحُ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="وَرَأَيتَ النّاسَ يَدخُلونَ فى دينِ اللَّهِ أَفواجًا" />
		<aya index="3" text="فَسَبِّح بِحَمدِ رَبِّكَ وَاستَغفِرهُ ۚ إِنَّهُ كانَ تَوّابًا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تَبَّت يَدا أَبى لَهَبٍ وَتَبَّ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="ما أَغنىٰ عَنهُ مالُهُ وَما كَسَبَ" />
		<aya index="3" text="سَيَصلىٰ نارًا ذاتَ لَهَبٍ" />
		<aya index="4" text="وَامرَأَتُهُ حَمّالَةَ الحَطَبِ" />
		<aya index="5" text="فى جيدِها حَبلٌ مِن مَسَدٍ" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قُل هُوَ اللَّهُ أَحَدٌ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="اللَّهُ الصَّمَدُ" />
		<aya index="3" text="لَم يَلِد وَلَم يولَد" />
		<aya index="4" text="وَلَم يَكُن لَهُ كُفُوًا أَحَدٌ" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قُل أَعوذُ بِرَبِّ الفَلَقِ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="مِن شَرِّ ما خَلَقَ" />
		<aya index="3" text="وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ" />
		<aya index="4" text="وَمِن شَرِّ النَّفّـٰثـٰتِ فِى العُقَدِ" />
		<aya index="5" text="وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قُل أَعوذُ بِرَبِّ النّاسِ" bismillah="بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ" />
		<aya index="2" text="مَلِكِ النّاسِ" />
		<aya index="3" text="إِلـٰهِ النّاسِ" />
		<aya index="4" text="مِن شَرِّ الوَسواسِ الخَنّاسِ" />
		<aya index="5" text="الَّذى يُوَسوِسُ فى صُدورِ النّاسِ" />
		<aya index="6" text="مِنَ الجِنَّةِ وَالنّاسِ" />
	</sura>
</quran>
```

---

# 12. XML-file/quran-uthmani.xml

## Metadata

- File Name: `quran-uthmani.xml`
- Relative Path: `XML-file/quran-uthmani.xml`
- File Type: `XML`
- Size: `1.48 MB`
- Line Count: `6499`
- Encoding: `UTF-8 (assumed)`
- SHA256: `e9184b5d220463752f07989133e7165809458bbd2b5e4c3bd4ec9fcb3bec7181`

## Sample Structure

```text
<?xml version="1.0" encoding="utf-8" ?>
```

## First 40 Lines

```
<?xml version="1.0" encoding="utf-8" ?>
<!--

# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Uthmani, Version 1.1)
#  Copyright (C) 2017-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Ahmad Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Ahmad Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
	
-->
<quran>
	<sura index="1" name="الفاتحة">
		<aya index="1" text="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="ٱلْحَمْدُ لِلَّهِ رَبِّ ٱلْعَـٰلَمِينَ" />
		<aya index="3" text="ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="4" text="مَـٰلِكِ يَوْمِ ٱلدِّينِ" />
		<aya index="5" text="إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ" />
		<aya index="6" text="ٱهْدِنَا ٱلصِّرَٰطَ ٱلْمُسْتَقِيمَ" />
		<aya index="7" text="صِرَٰطَ ٱلَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ ٱلْمَغْضُوبِ عَلَيْهِمْ وَلَا ٱلضَّآلِّينَ" />
	</sura>
	<sura index="2" name="البقرة">
		<aya index="1" text="الٓمٓ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="ذَٰلِكَ ٱلْكِتَـٰبُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًۭى لِّلْمُتَّقِينَ" />
		<aya index="3" text="ٱلَّذِينَ يُؤْمِنُونَ بِٱلْغَيْبِ وَيُقِيمُونَ ٱلصَّلَوٰةَ وَمِمَّا رَزَقْنَـٰهُمْ يُنفِقُونَ" />
		<aya index="4" text="وَٱلَّذِينَ يُؤْمِنُونَ بِمَآ أُنزِلَ إِلَيْكَ وَمَآ أُنزِلَ مِن قَبْلِكَ وَبِٱلْـَٔاخِرَةِ هُمْ يُوقِنُونَ" />
		<aya index="5" text="أُو۟لَـٰٓئِكَ عَلَىٰ هُدًۭى مِّن رَّبِّهِمْ ۖ وَأُو۟لَـٰٓئِكَ هُمُ ٱلْمُفْلِحُونَ" />
		<aya index="6" text="إِنَّ ٱلَّذِينَ كَفَرُوا۟ سَوَآءٌ عَلَيْهِمْ ءَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ" />
		<aya index="7" text="خَتَمَ ٱللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰٓ أَبْصَـٰرِهِمْ غِشَـٰوَةٌۭ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌۭ" />
		<aya index="8" text="وَمِنَ ٱلنَّاسِ مَن يَقُولُ ءَامَنَّا بِٱللَّهِ وَبِٱلْيَوْمِ ٱلْـَٔاخِرِ وَمَا هُم بِمُؤْمِنِينَ" />
		<aya index="9" text="يُخَـٰدِعُونَ ٱللَّهَ وَٱلَّذِينَ ءَامَنُوا۟ وَمَا يَخْدَعُونَ إِلَّآ أَنفُسَهُمْ وَمَا يَشْعُرُونَ" />
		<aya index="10" text="فِى قُلُوبِهِم مَّرَضٌۭ فَزَادَهُمُ ٱللَّهُ مَرَضًۭا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌۢ بِمَا كَانُوا۟ يَكْذِبُونَ" />
		<aya index="11" text="وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا۟ فِى ٱلْأَرْضِ قَالُوٓا۟ إِنَّمَا نَحْنُ مُصْلِحُونَ" />
		<aya index="12" text="أَلَآ إِنَّهُمْ هُمُ ٱلْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ" />
		<aya index="13" text="وَإِذَا قِيلَ لَهُمْ ءَامِنُوا۟ كَمَآ ءَامَنَ ٱلنَّاسُ قَالُوٓا۟ أَنُؤْمِنُ كَمَآ ءَامَنَ ٱلسُّفَهَآءُ ۗ أَلَآ إِنَّهُمْ هُمُ ٱلسُّفَهَآءُ وَلَـٰكِن لَّا يَعْلَمُونَ" />
		<aya index="14" text="وَإِذَا لَقُوا۟ ٱلَّذِينَ ءَامَنُوا۟ قَالُوٓا۟ ءَامَنَّا وَإِذَا خَلَوْا۟ إِلَىٰ شَيَـٰطِينِهِمْ قَالُوٓا۟ إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِءُونَ" />
		<aya index="15" text="ٱللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِى طُغْيَـٰنِهِمْ يَعْمَهُونَ" />
		<aya index="16" text="أُو۟لَـٰٓئِكَ ٱلَّذِينَ ٱشْتَرَوُا۟ ٱلضَّلَـٰلَةَ بِٱلْهُدَىٰ فَمَا رَبِحَت تِّجَـٰرَتُهُمْ وَمَا كَانُوا۟ مُهْتَدِينَ" />
```

## Last 40 Lines

```
<aya index="2" text="لَآ أَعْبُدُ مَا تَعْبُدُونَ" />
		<aya index="3" text="وَلَآ أَنتُمْ عَـٰبِدُونَ مَآ أَعْبُدُ" />
		<aya index="4" text="وَلَآ أَنَا۠ عَابِدٌۭ مَّا عَبَدتُّمْ" />
		<aya index="5" text="وَلَآ أَنتُمْ عَـٰبِدُونَ مَآ أَعْبُد��" />
		<aya index="6" text="لَكُمْ دِينُكُمْ وَلِىَ دِينِ" />
	</sura>
	<sura index="110" name="النصر">
		<aya index="1" text="إِذَا جَآءَ نَصْرُ ٱللَّهِ وَٱلْفَتْحُ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="وَرَأَيْتَ ٱلنَّاسَ يَدْخُلُونَ فِى دِينِ ٱللَّهِ أَفْوَاجًۭا" />
		<aya index="3" text="فَسَبِّحْ بِحَمْدِ رَبِّكَ وَٱسْتَغْفِرْهُ ۚ إِنَّهُۥ كَانَ تَوَّابًۢا" />
	</sura>
	<sura index="111" name="المسد">
		<aya index="1" text="تَبَّتْ يَدَآ أَبِى لَهَبٍۢ وَتَبَّ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="مَآ أَغْنَىٰ عَنْهُ مَالُهُۥ وَمَا كَسَبَ" />
		<aya index="3" text="سَيَصْلَىٰ نَارًۭا ذَاتَ لَهَبٍۢ" />
		<aya index="4" text="وَٱمْرَأَتُهُۥ حَمَّالَةَ ٱلْحَطَبِ" />
		<aya index="5" text="فِى جِيدِهَا حَبْلٌۭ مِّن مَّسَدٍۭ" />
	</sura>
	<sura index="112" name="الإخلاص">
		<aya index="1" text="قُلْ هُوَ ٱللَّهُ أَحَدٌ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="ٱللَّهُ ٱلصَّمَدُ" />
		<aya index="3" text="لَمْ يَلِدْ وَلَمْ يُولَدْ" />
		<aya index="4" text="وَلَمْ يَكُن لَّهُۥ كُفُوًا أَحَدٌۢ" />
	</sura>
	<sura index="113" name="الفلق">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ ٱلْفَلَقِ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="مِن شَرِّ مَا خَلَقَ" />
		<aya index="3" text="وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ" />
		<aya index="4" text="وَمِن شَرِّ ٱلنَّفَّـٰثَـٰتِ فِى ٱلْعُقَدِ" />
		<aya index="5" text="وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ" />
	</sura>
	<sura index="114" name="الناس">
		<aya index="1" text="قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ" bismillah="بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ" />
		<aya index="2" text="مَلِكِ ٱلنَّاسِ" />
		<aya index="3" text="إِلَـٰهِ ٱلنَّاسِ" />
		<aya index="4" text="مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ" />
		<aya index="5" text="ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ" />
		<aya index="6" text="مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ" />
	</sura>
</quran>
```

---

# 13. text-file/quran-simple-clean.txt

## Metadata

- File Name: `quran-simple-clean.txt`
- Relative Path: `text-file/quran-simple-clean.txt`
- File Type: `Plain Text`
- Size: `0.72 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `bdd1c6a335c060d6677e0e13a2701fe93d47b745aeed657b1fd8616196eb6b4f`

## Sample Structure

```text
بسم الله الرحمن الرحيم
```

## First 40 Lines

```
بسم الله الرحمن الرحيم
الحمد لله رب العالمين
الرحمن الرحيم
مالك يوم الدين
إياك نعبد وإياك نستعين
اهدنا الصراط المستقيم
صراط الذين أنعمت عليهم غير المغضوب عليهم ولا الضالين
بسم الله الرحمن الرحيم الم
ذلك الكتاب لا ريب ۛ فيه ۛ هدى للمتقين
الذين يؤمنون بالغيب ويقيمون الصلاة ومما رزقناهم ينفقون
والذين يؤمنون بما أنزل إليك وما أنزل من قبلك وبالآخرة هم يوقنون
أولئك على هدى من ربهم ۖ وأولئك هم المفلحون
إن الذين كفروا سواء عليهم أأنذرتهم أم لم تنذرهم لا يؤمنون
ختم الله على قلوبهم وعلى سمعهم ۖ وعلى أبصارهم غشاوة ۖ ولهم عذاب عظيم
ومن الناس من يقول آمنا بالله وباليوم الآخر وما هم بمؤمنين
يخادعون الله والذين آمنوا وما يخدعون إلا أنفسهم وما يشعرون
في قلوبهم مرض فزادهم الله مرضا ۖ ولهم عذاب أليم بما كانوا يكذبون
وإذا قيل لهم لا تفسدوا في الأرض قالوا إنما نحن مصلحون
ألا إنهم هم المفسدون ولكن لا يشعرون
وإذا قيل لهم آمنوا كما آمن الناس قالوا أنؤمن كما آمن السفهاء ۗ ألا إنهم هم السفهاء ولكن لا يعلمون
وإذا لقوا الذين آمنوا قالوا آمنا وإذا خلوا إلى شياطينهم قالوا إنا معكم إنما نحن مستهزئون
الله يستهزئ بهم ويمدهم في طغيانهم يعمهون
أولئك الذين اشتروا الضلالة بالهدى فما ربحت تجارتهم وما كانوا مهتدين
مثلهم كمثل الذي استوقد نارا فلما أضاءت ما حوله ذهب الله بنورهم وتركهم في ظلمات لا يبصرون
صم بكم عمي فهم لا يرجعون
أو كصيب من السماء فيه ظلمات ورعد وبرق يجعلون أصابعهم في آذانهم من الصواعق حذر الموت ۚ والله محيط بالكافرين
يكاد البرق يخطف أبصارهم ۖ كلما أضاء لهم مشوا فيه وإذا أظلم عليهم قاموا ۚ ولو شاء الله لذهب بسمعهم وأبصارهم ۚ إن الله على كل شيء قدير
يا أيها الناس اعبدوا ربكم الذي خلقكم والذين من قبلكم لعلكم تتقون
الذي جعل لكم الأرض فراشا والسماء بناء وأنزل من السماء ماء فأخرج به من الثمرات رزقا لكم ۖ فلا تجعلوا لله أندادا وأنتم تعلمون
وإن كنتم في ريب مما نزلنا على عبدنا فأتوا بسورة من مثله وادعوا شهداءكم من دون الله إن كنتم صادقين
فإن لم تفعلوا ولن تفعلوا فاتقوا النار التي وقودها الناس والحجارة ۖ أعدت للكافرين
وبشر الذين آمنوا وعملوا الصالحات أن لهم جنات تجري من تحتها الأنهار ۖ كلما رزقوا منها من ثمرة رزقا ۙ قالوا هذا الذي رزقنا من قبل ۖ وأتوا به متشابها ۖ ولهم فيها أزواج مطهرة ۖ وهم فيها خالدون
۞ إن الله لا يستحيي أن يضرب مثلا ما بعوضة فما فوقها ۚ فأما الذين آمنوا فيعلمون أنه الحق من ربهم ۖ وأما الذين كفروا فيقولون ماذا أراد الله بهذا مثلا ۘ يضل به كثيرا ويهدي به كثيرا ۚ وما يضل به إلا الفاسقين
الذين ينقضون عهد الله من بعد ميثاقه ويقطعون ما أمر الله به أن يوصل ويفسدون في الأرض ۚ أولئك هم الخاسرون
كيف تكفرون بالله وكنتم أمواتا فأحياكم ۖ ثم يميتكم ثم يحييكم ثم إليه ترجعون
هو الذي خلق لكم ما في الأرض جميعا ثم استوى إلى السماء فسواهن سبع سماوات ۚ وهو بكل شيء عليم
وإذ قال ربك للملائكة إني جاعل في الأرض خليفة ۖ قالوا أتجعل فيها من يفسد فيها ويسفك الدماء ونحن نسبح بحمدك ونقدس لك ۖ قال إني أعلم ما لا تعلمون
وعلم آدم الأسماء كلها ثم عرضهم على الملائكة فقال أنبئوني بأسماء هؤلاء إن كنتم صادقين
قالوا سبحانك لا علم لنا إلا ما علمتنا ۖ إنك أنت العليم الحكيم
قال يا آدم أنبئهم بأسمائهم ۖ فلما أنبأهم بأسمائهم قال ألم أقل لكم إني أعلم غيب السماوات والأرض وأعلم ما تبدون وما كنتم تكتمون
وإذ قلنا للملائكة اسجدوا لآدم فسجدوا إلا إبليس أبى واستكبر وكان من الكافرين
وقلنا يا آدم اسكن أنت وزوجك الجنة وكلا منها رغدا حيث شئتما ولا تقربا هذه الشجرة فتكونا من الظالمين
فأزلهما الشيطان عنها فأخرجهما مما كانا فيه ۖ وقلنا اهبطوا بعضكم لبعض عدو ۖ ولكم في الأرض مستقر ومتاع إلى حين
فتلقى آدم من ربه كلمات فتاب عليه ۚ إنه هو التواب الرحيم
قلنا اهبطوا منها جميعا ۖ فإما يأتينكم مني هدى فمن تبع هداي فلا خوف عليهم ولا هم يحزنون
والذين كفروا وكذبوا بآياتنا أولئك أصحاب النار ۖ هم فيها خالدون
يا بني إسرائيل اذكروا نعمتي التي أنعمت عليكم وأوفوا بعهدي أوف بعهدكم وإياي فارهبون
وآمنوا بما أنزلت مصدقا لما معكم ولا تكونوا أول كافر به ۖ ولا تشتروا بآياتي ثمنا قليلا وإياي فاتقون
ولا تلبسوا الحق بالباطل وتكتموا الحق وأنتم تعلمون
وأقيموا الصلاة وآتوا الزكاة واركعوا مع الراكعين
۞ أتأمرون الناس بالبر وتنسون أنفسكم وأنتم تتلون الكتاب ۚ أفلا تعقلون
واستعينوا بالصبر والصلاة ۚ وإنها لكبيرة إلا على الخاشعين
الذين يظنون أنهم ملاقو ربهم وأنهم إليه راجعون
يا بني إسرائيل اذكروا نعمتي التي أنعمت عليكم وأني فضلتكم على العالمين
واتقوا يوما لا تجزي نفس عن نفس شيئا ولا يقبل منها شفاعة ولا يؤخذ منها عدل ولا هم ينصرون
وإذ نجيناكم من آل فرعون يسومونكم سوء العذاب يذبحون أبناءكم ويستحيون نساءكم ۚ وفي ذلكم بلاء من ربكم عظيم
وإذ فرقنا بكم البحر فأنجيناكم وأغرقنا آل فرعون وأنتم تنظرون
وإذ واعدنا موسى أربعين ليلة ثم اتخذتم العجل من بعده وأنتم ظالمون
ثم عفونا عنكم من بعد ذلك لعلكم تشكرون
وإذ آتينا موسى الكتاب والفرقان لعلكم تهتدون
```

## Last 40 Lines

```
من شر ما خلق
ومن شر غاسق إذا وقب
ومن شر النفاثات في العقد
ومن شر حاسد إذا حسد
بسم الله الرحمن الرحيم قل أعوذ برب الناس
ملك الناس
إله الناس
من شر الوسواس الخناس
الذي يوسوس في صدور الناس
من الجنة والناس


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Simple Clean, Version 1.1)
#  Copyright (C) 2017-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https:/mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
```

---

# 14. text-file/quran-simple-minimal.txt

## Metadata

- File Name: `quran-simple-minimal.txt`
- Relative Path: `text-file/quran-simple-minimal.txt`
- File Type: `Plain Text`
- Size: `1.09 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `a33840ee4cf5775649a64750a7c94197b5609a37e16e0fe212098c237caee665`

## Sample Structure

```text
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
```

## First 40 Lines

```
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
الحَمدُ لِلَّهِ رَبِّ العالَمينَ
الرَّحمـٰنِ الرَّحيمِ
مالِكِ يَومِ الدّينِ
إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ
اهدِنَا الصِّراطَ المُستَقيمَ
صِراطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ الم
ذٰلِكَ الكِتابُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ
الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلاةَ وَمِمّا رَزَقناهُم يُنفِقونَ
وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالآخِرَةِ هُم يوقِنونَ
أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ
إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم أَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ
خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصارِهِم غِشاوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ
وَمِنَ النّاسِ مَن يَقولُ آمَنّا بِاللَّهِ وَبِاليَومِ الآخِرِ وَما هُم بِمُؤمِنينَ
يُخادِعونَ اللَّهَ وَالَّذينَ آمَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ
في قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ
وَإِذا قيلَ لَهُم لا تُفسِدوا فِي الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ
أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ
وَإِذا قيلَ لَهُم آمِنوا كَما آمَنَ النّاسُ قالوا أَنُؤمِنُ كَما آمَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ
وَإِذا لَقُوا الَّذينَ آمَنوا قالوا آمَنّا وَإِذا خَلَوا إِلىٰ شَياطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِئونَ
اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم في طُغيانِهِم يَعمَهونَ
أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلالَةَ بِالهُدىٰ فَما رَبِحَت تِجارَتُهُم وَما كانوا مُهتَدينَ
مَثَلُهُم كَمَثَلِ الَّذِي استَوقَدَ نارًا فَلَمّا أَضاءَت ما حَولَهُ ذَهَبَ اللَّهُ بِنورِهِم وَتَرَكَهُم في ظُلُماتٍ لا يُبصِرونَ
صُمٌّ بُكمٌ عُميٌ فَهُم لا يَرجِعونَ
أَو كَصَيِّبٍ مِنَ السَّماءِ فيهِ ظُلُماتٌ وَرَعدٌ وَبَرقٌ يَجعَلونَ أَصابِعَهُم في آذانِهِم مِنَ الصَّواعِقِ حَذَرَ المَوتِ ۚ وَاللَّهُ مُحيطٌ بِالكافِرينَ
يَكادُ البَرقُ يَخطَفُ أَبصارَهُم ۖ كُلَّما أَضاءَ لَهُم مَشَوا فيهِ وَإِذا أَظلَمَ عَلَيهِم قاموا ۚ وَلَو شاءَ اللَّهُ لَذَهَبَ بِسَمعِهِم وَأَبصارِهِم ۚ إِنَّ اللَّهَ عَلىٰ كُلِّ شَيءٍ قَديرٌ
يا أَيُّهَا النّاسُ اعبُدوا رَبَّكُمُ الَّذي خَلَقَكُم وَالَّذينَ مِن قَبلِكُم لَعَلَّكُم تَتَّقونَ
الَّذي جَعَلَ لَكُمُ الأَرضَ فِراشًا وَالسَّماءَ بِناءً وَأَنزَلَ مِنَ السَّماءِ ماءً فَأَخرَجَ بِهِ مِنَ الثَّمَراتِ رِزقًا لَكُم ۖ فَلا تَجعَلوا لِلَّهِ أَندادًا وَأَنتُم تَعلَمونَ
وَإِن كُنتُم في رَيبٍ مِمّا نَزَّلنا عَلىٰ عَبدِنا فَأتوا بِسورَةٍ مِن مِثلِهِ وَادعوا شُهَداءَكُم مِن دونِ اللَّهِ إِن كُنتُم صادِقينَ
فَإِن لَم تَفعَلوا وَلَن تَفعَلوا فَاتَّقُوا النّارَ الَّتي وَقودُهَا النّاسُ وَالحِجارَةُ ۖ أُعِدَّت لِلكافِرينَ
وَبَشِّرِ الَّذينَ آمَنوا وَعَمِلُوا الصّالِحاتِ أَنَّ لَهُم جَنّاتٍ تَجري مِن تَحتِهَا الأَنهارُ ۖ كُلَّما رُزِقوا مِنها مِن ثَمَرَةٍ رِزقًا ۙ قالوا هـٰذَا الَّذي رُزِقنا مِن قَبلُ ۖ وَأُتوا بِهِ مُتَشابِهًا ۖ وَلَهُم فيها أَزواجٌ مُطَهَّرَةٌ ۖ وَهُم فيها خالِدونَ
۞ إِنَّ اللَّهَ لا يَستَحيي أَن يَضرِبَ مَثَلًا ما بَعوضَةً فَما فَوقَها ۚ فَأَمَّا الَّذينَ آمَنوا فَيَعلَمونَ أَنَّهُ الحَقُّ مِن رَبِّهِم ۖ وَأَمَّا الَّذينَ كَفَروا فَيَقولونَ ماذا أَرادَ اللَّهُ بِهـٰذا مَثَلًا ۘ يُضِلُّ بِهِ كَثيرًا وَيَهدي بِهِ كَثيرًا ۚ وَما يُضِلُّ بِهِ إِلَّا الفاسِقينَ
الَّذينَ يَنقُضونَ عَهدَ اللَّهِ مِن بَعدِ ميثاقِهِ وَيَقطَعونَ ما أَمَرَ اللَّهُ بِهِ أَن يوصَلَ وَيُفسِدونَ فِي الأَرضِ ۚ أُولـٰئِكَ هُمُ الخاسِرونَ
كَيفَ تَكفُرونَ بِاللَّهِ وَكُنتُم أَمواتًا فَأَحياكُم ۖ ثُمَّ يُميتُكُم ثُمَّ يُحييكُم ثُمَّ إِلَيهِ تُرجَعونَ
هُوَ الَّذي خَلَقَ لَكُم ما فِي الأَرضِ جَميعًا ثُمَّ استَوىٰ إِلَى السَّماءِ فَسَوّاهُنَّ سَبعَ سَماواتٍ ۚ وَهُوَ بِكُلِّ شَيءٍ عَليمٌ
وَإِذ قالَ رَبُّكَ لِلمَلائِكَةِ إِنّي جاعِلٌ فِي الأَرضِ خَليفَةً ۖ قالوا أَتَجعَلُ فيها مَن يُفسِدُ فيها وَيَسفِكُ الدِّماءَ وَنَحنُ نُسَبِّحُ بِحَمدِكَ وَنُقَدِّسُ لَكَ ۖ قالَ إِنّي أَعلَمُ ما لا تَعلَمونَ
وَعَلَّمَ آدَمَ الأَسماءَ كُلَّها ثُمَّ عَرَضَهُم عَلَى المَلائِكَةِ فَقالَ أَنبِئوني بِأَسماءِ هـٰؤُلاءِ إِن كُنتُم صادِقينَ
قالوا سُبحانَكَ لا عِلمَ لَنا إِلّا ما عَلَّمتَنا ۖ إِنَّكَ أَنتَ العَليمُ الحَكيمُ
قالَ يا آدَمُ أَنبِئهُم بِأَسمائِهِم ۖ فَلَمّا أَنبَأَهُم بِأَسمائِهِم قالَ أَلَم أَقُل لَكُم إِنّي أَعلَمُ غَيبَ السَّماواتِ وَالأَرضِ وَأَعلَمُ ما تُبدونَ وَما كُنتُم تَكتُمونَ
وَإِذ قُلنا لِلمَلائِكَةِ اسجُدوا لِآدَمَ فَسَجَدوا إِلّا إِبليسَ أَبىٰ وَاستَكبَرَ وَكانَ مِنَ الكافِرينَ
وَقُلنا يا آدَمُ اسكُن أَنتَ وَزَوجُكَ الجَنَّةَ وَكُلا مِنها رَغَدًا حَيثُ شِئتُما وَلا تَقرَبا هـٰذِهِ الشَّجَرَةَ فَتَكونا مِنَ الظّالِمينَ
فَأَزَلَّهُمَا الشَّيطانُ عَنها فَأَخرَجَهُما مِمّا كانا فيهِ ۖ وَقُلنَا اهبِطوا بَعضُكُم لِبَعضٍ عَدُوٌّ ۖ وَلَكُم فِي الأَرضِ مُستَقَرٌّ وَمَتاعٌ إِلىٰ حينٍ
فَتَلَقّىٰ آدَمُ مِن رَبِّهِ كَلِماتٍ فَتابَ عَلَيهِ ۚ إِنَّهُ هُوَ التَّوّابُ الرَّحيمُ
قُلنَا اهبِطوا مِنها جَميعًا ۖ فَإِمّا يَأتِيَنَّكُم مِنّي هُدًى فَمَن تَبِعَ هُدايَ فَلا خَوفٌ عَلَيهِم وَلا هُم يَحزَنونَ
وَالَّذينَ كَفَروا وَكَذَّبوا بِآياتِنا أُولـٰئِكَ أَصحابُ النّارِ ۖ هُم فيها خالِدونَ
يا بَني إِسرائيلَ اذكُروا نِعمَتِيَ الَّتي أَنعَمتُ عَلَيكُم وَأَوفوا بِعَهدي أوفِ بِعَهدِكُم وَإِيّايَ فَارهَبونِ
وَآمِنوا بِما أَنزَلتُ مُصَدِّقًا لِما مَعَكُم وَلا تَكونوا أَوَّلَ كافِرٍ بِهِ ۖ وَلا تَشتَروا بِآياتي ثَمَنًا قَليلًا وَإِيّايَ فَاتَّقونِ
وَلا تَلبِسُوا الحَقَّ بِالباطِلِ وَتَكتُمُوا الحَقَّ وَأَنتُم تَعلَمونَ
وَأَقيمُوا الصَّلاةَ وَآتُوا الزَّكاةَ وَاركَعوا مَعَ الرّاكِعينَ
۞ أَتَأمُرونَ النّاسَ بِالبِرِّ وَتَنسَونَ أَنفُسَكُم وَأَنتُم تَتلونَ الكِتابَ ۚ أَفَلا تَعقِلونَ
وَاستَعينوا بِالصَّبرِ وَالصَّلاةِ ۚ وَإِنَّها لَكَبيرَةٌ إِلّا عَلَى الخاشِعينَ
الَّذينَ يَظُنّونَ أَنَّهُم مُلاقو رَبِّهِم وَأَنَّهُم إِلَيهِ راجِعونَ
يا بَني إِسرائيلَ اذكُروا نِعمَتِيَ الَّتي أَنعَمتُ عَلَيكُم وَأَنّي فَضَّلتُكُم عَلَى العالَمينَ
وَاتَّقوا يَومًا لا تَجزي نَفسٌ عَن نَفسٍ شَيئًا وَلا يُقبَلُ مِنها شَفاعَةٌ وَلا يُؤخَذُ مِنها عَدلٌ وَلا هُم يُنصَرونَ
وَإِذ نَجَّيناكُم مِن آلِ فِرعَونَ يَسومونَكُم سوءَ العَذابِ يُذَبِّحونَ أَبناءَكُم وَيَستَحيونَ نِساءَكُم ۚ وَفي ذٰلِكُم بَلاءٌ مِن رَبِّكُم عَظيمٌ
وَإِذ فَرَقنا بِكُمُ البَحرَ فَأَنجَيناكُم وَأَغرَقنا آلَ فِرعَونَ وَأَنتُم تَنظُرونَ
وَإِذ واعَدنا موسىٰ أَربَعينَ لَيلَةً ثُمَّ اتَّخَذتُمُ العِجلَ مِن بَعدِهِ وَأَنتُم ظالِمونَ
ثُمَّ عَفَونا عَنكُم مِن بَعدِ ذٰلِكَ لَعَلَّكُم تَشكُرونَ
وَإِذ آتَينا موسَى الكِتابَ وَالفُرقانَ لَعَلَّكُم تَهتَدونَ
```

## Last 40 Lines

```
مِن شَرِّ ما خَلَقَ
وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ
وَمِن شَرِّ النَّفّاثاتِ فِي العُقَدِ
وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ
مَلِكِ النّاسِ
إِلـٰهِ النّاسِ
مِن شَرِّ الوَسواسِ الخَنّاسِ
الَّذي يُوَسوِسُ في صُدورِ النّاسِ
مِنَ الجِنَّةِ وَالنّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ Ahmad Quran Text (Simple Minimal, Version 1.1)
#  Copyright (C) 2027-2026 MJ Ahmad Quran Navigator Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ Ahmad Quran Navigator Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ Quran Navigator Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/mj/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/mj/qn/updates/
#
#====================================================================
```

---

# 15. text-file/quran-simple-plain.txt

## Metadata

- File Name: `quran-simple-plain.txt`
- Relative Path: `text-file/quran-simple-plain.txt`
- File Type: `Plain Text`
- Size: `1.26 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `98a66ae3ca9083a656d24751acfcd46caa0372568e1c2f0ab8be444d0f5c10cd`

## Sample Structure

```text
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
```

## First 40 Lines

```
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ
الرَّحْمَـٰنِ الرَّحِيمِ
مَالِكِ يَوْمِ الدِّينِ
إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ
صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ الم
ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِلْمُتَّقِينَ
الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنْفِقُونَ
وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنْزِلَ إِلَيْكَ وَمَا أُنْزِلَ مِنْ قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ
أُولَـٰئِكَ عَلَىٰ هُدًى مِنْ رَبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ
إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنْذَرْتَهُمْ أَمْ لَمْ تُنْذِرْهُمْ لَا يُؤْمِنُونَ
خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ
وَمِنَ النَّاسِ مَنْ يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُمْ بِمُؤْمِنِينَ
يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنْفُسَهُمْ وَمَا يَشْعُرُونَ
فِي قُلُوبِهِمْ مَرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ
وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّمَا نَحْنُ مُصْلِحُونَ
أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِنْ لَا يَشْعُرُونَ
وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِنْ لَا يَعْلَمُونَ
وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ
اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ
أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَتْ تِجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ
مَثَلُهُمْ كَمَثَلِ الَّذِي اسْتَوْقَدَ نَارًا فَلَمَّا أَضَاءَتْ مَا حَوْلَهُ ذَهَبَ اللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِي ظُلُمَاتٍ لَا يُبْصِرُونَ
صُمٌّ بُكْمٌ عُمْيٌ فَهُمْ لَا يَرْجِعُونَ
أَوْ كَصَيِّبٍ مِنَ السَّمَاءِ فِيهِ ظُلُمَاتٌ وَرَعْدٌ وَبَرْقٌ يَجْعَلُونَ أَصَابِعَهُمْ فِي آذَانِهِمْ مِنَ الصَّوَاعِقِ حَذَرَ الْمَوْتِ ۚ وَاللَّهُ مُحِيطٌ بِالْكَافِرِينَ
يَكَادُ الْبَرْقُ يَخْطَفُ أَبْصَارَهُمْ ۖ كُلَّمَا أَضَاءَ لَهُمْ مَشَوْا فِيهِ وَإِذَا أَظْلَمَ عَلَيْهِمْ قَامُوا ۚ وَلَوْ شَاءَ اللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَارِهِمْ ۚ إِنَّ اللَّهَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ
يَا أَيُّهَا النَّاسُ اعْبُدُوا رَبَّكُمُ الَّذِي خَلَقَكُمْ وَالَّذِينَ مِنْ قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
الَّذِي جَعَلَ لَكُمُ الْأَرْضَ فِرَاشًا وَالسَّمَاءَ بِنَاءً وَأَنْزَلَ مِنَ السَّمَاءِ مَاءً فَأَخْرَجَ بِهِ مِنَ الثَّمَرَاتِ رِزْقًا لَكُمْ ۖ فَلَا تَجْعَلُوا لِلَّهِ أَنْدَادًا وَأَنْتُمْ تَعْلَمُونَ
وَإِنْ كُنْتُمْ فِي رَيْبٍ مِمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا بِسُورَةٍ مِنْ مِثْلِهِ وَادْعُوا شُهَدَاءَكُمْ مِنْ دُونِ اللَّهِ إِنْ كُنْتُمْ صَادِقِينَ
فَإِنْ لَمْ تَفْعَلُوا وَلَنْ تَفْعَلُوا فَاتَّقُوا النَّارَ الَّتِي وَقُودُهَا النَّاسُ وَالْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَافِرِينَ
وَبَشِّرِ الَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ أَنَّ لَهُمْ جَنَّاتٍ تَجْرِي مِنْ تَحْتِهَا الْأَنْهَارُ ۖ كُلَّمَا رُزِقُوا مِنْهَا مِنْ ثَمَرَةٍ رِزْقًا ۙ قَالُوا هَـٰذَا الَّذِي رُزِقْنَا مِنْ قَبْلُ ۖ وَأُتُوا بِهِ مُتَشَابِهًا ۖ وَلَهُمْ فِيهَا أَزْوَاجٌ مُطَهَّرَةٌ ۖ وَهُمْ فِيهَا خَالِدُونَ
۞ إِنَّ اللَّهَ لَا يَسْتَحْيِي أَنْ يَضْرِبَ مَثَلًا مَا بَعُوضَةً فَمَا فَوْقَهَا ۚ فَأَمَّا الَّذِينَ آمَنُوا فَيَعْلَمُونَ أَنَّهُ الْحَقُّ مِنْ رَبِّهِمْ ۖ وَأَمَّا الَّذِينَ كَفَرُوا فَيَقُولُونَ مَاذَا أَرَادَ اللَّهُ بِهَـٰذَا مَثَلًا ۘ يُضِلُّ بِهِ كَثِيرًا وَيَهْدِي بِهِ كَثِيرًا ۚ وَمَا يُضِلُّ بِهِ إِلَّا الْفَاسِقِينَ
الَّذِينَ يَنْقُضُونَ عَهْدَ اللَّهِ مِنْ بَعْدِ مِيثَاقِهِ وَيَقْطَعُونَ مَا أَمَرَ اللَّهُ بِهِ أَنْ يُوصَلَ وَيُفْسِدُونَ فِي الْأَرْضِ ۚ أُولَـٰئِكَ هُمُ الْخَاسِرُونَ
كَيْفَ تَكْفُرُونَ بِاللَّهِ وَكُنْتُمْ أَمْوَاتًا فَأَحْيَاكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
هُوَ الَّذِي خَلَقَ لَكُمْ مَا فِي الْأَرْضِ جَمِيعًا ثُمَّ اسْتَوَىٰ إِلَى السَّمَاءِ فَسَوَّاهُنَّ سَبْعَ سَمَاوَاتٍ ۚ وَهُوَ بِكُلِّ شَيْءٍ عَلِيمٌ
وَإِذْ قَالَ رَبُّكَ لِلْمَلَائِكَةِ إِنِّي جَاعِلٌ فِي الْأَرْضِ خَلِيفَةً ۖ قَالُوا أَتَجْعَلُ فِيهَا مَنْ يُفْسِدُ فِيهَا وَيَسْفِكُ الدِّمَاءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّي أَعْلَمُ مَا لَا تَعْلَمُونَ
وَعَلَّمَ آدَمَ الْأَسْمَاءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى الْمَلَائِكَةِ فَقَالَ أَنْبِئُونِي بِأَسْمَاءِ هَـٰؤُلَاءِ إِنْ كُنْتُمْ صَادِقِينَ
قَالُوا سُبْحَانَكَ لَا عِلْمَ لَنَا إِلَّا مَا عَلَّمْتَنَا ۖ إِنَّكَ أَنْتَ الْعَلِيمُ الْحَكِيمُ
قَالَ يَا آدَمُ أَنْبِئْهُمْ بِأَسْمَائِهِمْ ۖ فَلَمَّا أَنْبَأَهُمْ بِأَسْمَائِهِمْ قَالَ أَلَمْ أَقُلْ لَكُمْ إِنِّي أَعْلَمُ غَيْبَ السَّمَاوَاتِ وَالْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنْتُمْ تَكْتُمُونَ
وَإِذْ قُلْنَا لِلْمَلَائِكَةِ اسْجُدُوا لِآدَمَ فَسَجَدُوا إِلَّا إِبْلِيسَ أَبَىٰ وَاسْتَكْبَرَ وَكَانَ مِنَ الْكَافِرِينَ
وَقُلْنَا يَا آدَمُ اسْكُنْ أَنْتَ وَزَوْجُكَ الْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ الشَّجَرَةَ فَتَكُونَا مِنَ الظَّالِمِينَ
فَأَزَلَّهُمَا الشَّيْطَانُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا اهْبِطُوا بَعْضُكُمْ لِبَعْضٍ عَدُوٌّ ۖ وَلَكُمْ فِي الْأَرْضِ مُسْتَقَرٌّ وَمَتَاعٌ إِلَىٰ حِينٍ
فَتَلَقَّىٰ آدَمُ مِنْ رَبِّهِ كَلِمَاتٍ فَتَابَ عَلَيْهِ ۚ إِنَّهُ هُوَ التَّوَّابُ الرَّحِيمُ
قُلْنَا اهْبِطُوا مِنْهَا جَمِيعًا ۖ فَإِمَّا يَأْتِيَنَّكُمْ مِنِّي هُدًى فَمَنْ تَبِعَ هُدَايَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
وَالَّذِينَ كَفَرُوا وَكَذَّبُوا بِآيَاتِنَا أُولَـٰئِكَ أَصْحَابُ النَّارِ ۖ هُمْ فِيهَا خَالِدُونَ
يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا بِعَهْدِي أُوفِ بِعَهْدِكُمْ وَإِيَّايَ فَارْهَبُونِ
وَآمِنُوا بِمَا أَنْزَلْتُ مُصَدِّقًا لِمَا مَعَكُمْ وَلَا تَكُونُوا أَوَّلَ كَافِرٍ بِهِ ۖ وَلَا تَشْتَرُوا بِآيَاتِي ثَمَنًا قَلِيلًا وَإِيَّايَ فَاتَّقُونِ
وَلَا تَلْبِسُوا الْحَقَّ بِالْبَاطِلِ وَتَكْتُمُوا الْحَقَّ وَأَنْتُمْ تَعْلَمُونَ
وَأَقِيمُوا الصَّلَاةَ وَآتُوا الزَّكَاةَ وَارْكَعُوا مَعَ الرَّاكِعِينَ
۞ أَتَأْمُرُونَ النَّاسَ بِالْبِرِّ وَتَنْسَوْنَ أَنْفُسَكُمْ وَأَنْتُمْ تَتْلُونَ الْكِتَابَ ۚ أَفَلَا تَعْقِلُونَ
وَاسْتَعِينُوا بِالصَّبْرِ وَالصَّلَاةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى الْخَاشِعِينَ
الَّذِينَ يَظُنُّونَ أَنَّهُمْ مُلَاقُو رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَاجِعُونَ
يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَنِّي فَضَّلْتُكُمْ عَلَى الْعَالَمِينَ
وَاتَّقُوا يَوْمًا لَا تَجْزِي نَفْسٌ عَنْ نَفْسٍ شَيْئًا وَلَا يُقْبَلُ مِنْهَا شَفَاعَةٌ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌ وَلَا هُمْ يُنْصَرُونَ
وَإِذْ نَجَّيْنَاكُمْ مِنْ آلِ فِرْعَوْنَ يَسُومُونَكُمْ سُوءَ الْعَذَابِ يُذَبِّحُونَ أَبْنَاءَكُمْ وَيَسْتَحْيُونَ نِسَاءَكُمْ ۚ وَفِي ذَٰلِكُمْ بَلَاءٌ مِنْ رَبِّكُمْ عَظِيمٌ
وَإِذْ فَرَقْنَا بِكُمُ الْبَحْرَ فَأَنْجَيْنَاكُمْ وَأَغْرَقْنَا آلَ فِرْعَوْنَ وَأَنْتُمْ تَنْظُرُونَ
وَإِذْ وَاعَدْنَا مُوسَىٰ أَرْبَعِينَ لَيْلَةً ثُمَّ اتَّخَذْتُمُ الْعِجْلَ مِنْ بَعْدِهِ وَأَنْتُمْ ظَالِمُونَ
ثُمَّ عَفَوْنَا عَنْكُمْ مِنْ بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
وَإِذْ آتَيْنَا مُوسَى الْكِتَابَ وَالْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
مِنْ شَرِّ مَا خَلَقَ
وَمِنْ شَرِّ غَاسِقٍ إِذَا وَقَبَ
وَمِنْ شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ
وَمِنْ شَرِّ حَاسِدٍ إِذَا حَسَدَ
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ
مَلِكِ النَّاسِ
إِلَـٰهِ النَّاسِ
مِنْ شَرِّ الْوَسْوَاسِ الْخَنَّاسِ
الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ
مِنَ الْجِنَّةِ وَالنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Plain, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 16. text-file/quran-simple.txt

## Metadata

- File Name: `quran-simple.txt`
- Relative Path: `text-file/quran-simple.txt`
- File Type: `Plain Text`
- Size: `1.26 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `48c8fe775f954462ef81c18db66f1423e3eac7c5de0251f3de9da2e4672fd46e`

## Sample Structure

```text
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
```

## First 40 Lines

```
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ
الرَّحْمَـٰنِ الرَّحِيمِ
مَالِكِ يَوْمِ الدِّينِ
إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ
صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ الم
ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ
الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنفِقُونَ
وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنزِلَ إِلَيْكَ وَمَا أُنزِلَ مِن قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ
أُولَـٰئِكَ عَلَىٰ هُدًى مِّن رَّبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ
إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ
خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ
وَمِنَ النَّاسِ مَن يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُم بِمُؤْمِنِينَ
يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنفُسَهُمْ وَمَا يَشْعُرُونَ
فِي قُلُوبِهِم مَّرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ
وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّمَا نَحْنُ مُصْلِحُونَ
أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ
وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِن لَّا يَعْلَمُونَ
وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ
اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ
أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَت تِّجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ
مَثَلُهُمْ كَمَثَلِ الَّذِي اسْتَوْقَدَ نَارًا فَلَمَّا أَضَاءَتْ مَا حَوْلَهُ ذَهَبَ اللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِي ظُلُمَاتٍ لَّا يُبْصِرُونَ
صُمٌّ بُكْمٌ عُمْيٌ فَهُمْ لَا يَرْجِعُونَ
أَوْ كَصَيِّبٍ مِّنَ السَّمَاءِ فِيهِ ظُلُمَاتٌ وَرَعْدٌ وَبَرْقٌ يَجْعَلُونَ أَصَابِعَهُمْ فِي آذَانِهِم مِّنَ الصَّوَاعِقِ حَذَرَ الْمَوْتِ ۚ وَاللَّهُ مُحِيطٌ بِالْكَافِرِينَ
يَكَادُ الْبَرْقُ يَخْطَفُ أَبْصَارَهُمْ ۖ كُلَّمَا أَضَاءَ لَهُم مَّشَوْا فِيهِ وَإِذَا أَظْلَمَ عَلَيْهِمْ قَامُوا ۚ وَلَوْ شَاءَ اللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَارِهِمْ ۚ إِنَّ اللَّهَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ
يَا أَيُّهَا النَّاسُ اعْبُدُوا رَبَّكُمُ الَّذِي خَلَقَكُمْ وَالَّذِينَ مِن قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
الَّذِي جَعَلَ لَكُمُ الْأَرْضَ فِرَاشًا وَالسَّمَاءَ بِنَاءً وَأَنزَلَ مِنَ السَّمَاءِ مَاءً فَأَخْرَجَ بِهِ مِنَ الثَّمَرَاتِ رِزْقًا لَّكُمْ ۖ فَلَا تَجْعَلُوا لِلَّهِ أَندَادًا وَأَنتُمْ تَعْلَمُونَ
وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا بِسُورَةٍ مِّن مِّثْلِهِ وَادْعُوا شُهَدَاءَكُم مِّن دُونِ اللَّهِ إِن كُنتُمْ صَادِقِينَ
فَإِن لَّمْ تَفْعَلُوا وَلَن تَفْعَلُوا فَاتَّقُوا النَّارَ الَّتِي وَقُودُهَا النَّاسُ وَالْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَافِرِينَ
وَبَشِّرِ الَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ أَنَّ لَهُمْ جَنَّاتٍ تَجْرِي مِن تَحْتِهَا الْأَنْهَارُ ۖ كُلَّمَا رُزِقُوا مِنْهَا مِن ثَمَرَةٍ رِّزْقًا ۙ قَالُوا هَـٰذَا الَّذِي رُزِقْنَا مِن قَبْلُ ۖ وَأُتُوا بِهِ مُتَشَابِهًا ۖ وَلَهُمْ فِيهَا أَزْوَاجٌ مُّطَهَّرَةٌ ۖ وَهُمْ فِيهَا خَالِدُونَ
۞ إِنَّ اللَّهَ لَا يَسْتَحْيِي أَن يَضْرِبَ مَثَلًا مَّا بَعُوضَةً فَمَا فَوْقَهَا ۚ فَأَمَّا الَّذِينَ آمَنُوا فَيَعْلَمُونَ أَنَّهُ الْحَقُّ مِن رَّبِّهِمْ ۖ وَأَمَّا الَّذِينَ كَفَرُوا فَيَقُولُونَ مَاذَا أَرَادَ اللَّهُ بِهَـٰذَا مَثَلًا ۘ يُضِلُّ بِهِ كَثِيرًا وَيَهْدِي بِهِ كَثِيرًا ۚ وَمَا يُضِلُّ بِهِ إِلَّا الْفَاسِقِينَ
الَّذِينَ يَنقُضُونَ عَهْدَ اللَّهِ مِن بَعْدِ مِيثَاقِهِ وَيَقْطَعُونَ مَا أَمَرَ اللَّهُ بِهِ أَن يُوصَلَ وَيُفْسِدُونَ فِي الْأَرْضِ ۚ أُولَـٰئِكَ هُمُ الْخَاسِرُونَ
كَيْفَ تَكْفُرُونَ بِاللَّهِ وَكُنتُمْ أَمْوَاتًا فَأَحْيَاكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
هُوَ الَّذِي خَلَقَ لَكُم مَّا فِي الْأَرْضِ جَمِيعًا ثُمَّ اسْتَوَىٰ إِلَى السَّمَاءِ فَسَوَّاهُنَّ سَبْعَ سَمَاوَاتٍ ۚ وَهُوَ بِكُلِّ شَيْءٍ عَلِيمٌ
وَإِذْ قَالَ رَبُّكَ لِلْمَلَائِكَةِ إِنِّي جَاعِلٌ فِي الْأَرْضِ خَلِيفَةً ۖ قَالُوا أَتَجْعَلُ فِيهَا مَن يُفْسِدُ فِيهَا وَيَسْفِكُ الدِّمَاءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّي أَعْلَمُ مَا لَا تَعْلَمُونَ
وَعَلَّمَ آدَمَ الْأَسْمَاءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى الْمَلَائِكَةِ فَقَالَ أَنبِئُونِي بِأَسْمَاءِ هَـٰؤُلَاءِ إِن كُنتُمْ صَادِقِينَ
قَالُوا سُبْحَانَكَ لَا عِلْمَ لَنَا إِلَّا مَا عَلَّمْتَنَا ۖ إِنَّكَ أَنتَ الْعَلِيمُ الْحَكِيمُ
قَالَ يَا آدَمُ أَنبِئْهُم بِأَسْمَائِهِمْ ۖ فَلَمَّا أَنبَأَهُم بِأَسْمَائِهِمْ قَالَ أَلَمْ أَقُل لَّكُمْ إِنِّي أَعْلَمُ غَيْبَ السَّمَاوَاتِ وَالْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنتُمْ تَكْتُمُونَ
وَإِذْ قُلْنَا لِلْمَلَائِكَةِ اسْجُدُوا لِآدَمَ فَسَجَدُوا إِلَّا إِبْلِيسَ أَبَىٰ وَاسْتَكْبَرَ وَكَانَ مِنَ الْكَافِرِينَ
وَقُلْنَا يَا آدَمُ اسْكُنْ أَنتَ وَزَوْجُكَ الْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ الشَّجَرَةَ فَتَكُونَا مِنَ الظَّالِمِينَ
فَأَزَلَّهُمَا الشَّيْطَانُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا اهْبِطُوا بَعْضُكُمْ لِبَعْضٍ عَدُوٌّ ۖ وَلَكُمْ فِي الْأَرْضِ مُسْتَقَرٌّ وَمَتَاعٌ إِلَىٰ حِينٍ
فَتَلَقَّىٰ آدَمُ مِن رَّبِّهِ كَلِمَاتٍ فَتَابَ عَلَيْهِ ۚ إِنَّهُ هُوَ التَّوَّابُ الرَّحِيمُ
قُلْنَا اهْبِطُوا مِنْهَا جَمِيعًا ۖ فَإِمَّا يَأْتِيَنَّكُم مِّنِّي هُدًى فَمَن تَبِعَ هُدَايَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
وَالَّذِينَ كَفَرُوا وَكَذَّبُوا بِآيَاتِنَا أُولَـٰئِكَ أَصْحَابُ النَّارِ ۖ هُمْ فِيهَا خَالِدُونَ
يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا بِعَهْدِي أُوفِ بِعَهْدِكُمْ وَإِيَّايَ فَارْهَبُونِ
وَآمِنُوا بِمَا أَنزَلْتُ مُصَدِّقًا لِّمَا مَعَكُمْ وَلَا تَكُونُوا أَوَّلَ كَافِرٍ بِهِ ۖ وَلَا تَشْتَرُوا بِآيَاتِي ثَمَنًا قَلِيلًا وَإِيَّايَ فَاتَّقُونِ
وَلَا تَلْبِسُوا الْحَقَّ بِالْبَاطِلِ وَتَكْتُمُوا الْحَقَّ وَأَنتُمْ تَعْلَمُونَ
وَأَقِيمُوا الصَّلَاةَ وَآتُوا الزَّكَاةَ وَارْكَعُوا مَعَ الرَّاكِعِينَ
۞ أَتَأْمُرُونَ النَّاسَ بِالْبِرِّ وَتَنسَوْنَ أَنفُسَكُمْ وَأَنتُمْ تَتْلُونَ الْكِتَابَ ۚ أَفَلَا تَعْقِلُونَ
وَاسْتَعِينُوا بِالصَّبْرِ وَالصَّلَاةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى الْخَاشِعِينَ
الَّذِينَ يَظُنُّونَ أَنَّهُم مُّلَاقُو رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَاجِعُونَ
يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَنِّي فَضَّلْتُكُمْ عَلَى الْعَالَمِينَ
وَاتَّقُوا يَوْمًا لَّا تَجْزِي نَفْسٌ عَن نَّفْسٍ شَيْئًا وَلَا يُقْبَلُ مِنْهَا شَفَاعَةٌ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌ وَلَا هُمْ يُنصَرُونَ
وَإِذْ نَجَّيْنَاكُم مِّنْ آلِ فِرْعَوْنَ يَسُومُونَكُمْ سُوءَ الْعَذَابِ يُذَبِّحُونَ أَبْنَاءَكُمْ وَيَسْتَحْيُونَ نِسَاءَكُمْ ۚ وَفِي ذَٰلِكُم بَلَاءٌ مِّن رَّبِّكُمْ عَظِيمٌ
وَإِذْ فَرَقْنَا بِكُمُ الْبَحْرَ فَأَنجَيْنَاكُمْ وَأَغْرَقْنَا آلَ فِرْعَوْنَ وَأَنتُمْ تَنظُرُونَ
وَإِذْ وَاعَدْنَا مُوسَىٰ أَرْبَعِينَ لَيْلَةً ثُمَّ اتَّخَذْتُمُ الْعِجْلَ مِن بَعْدِهِ وَأَنتُمْ ظَالِمُونَ
ثُمَّ عَفَوْنَا عَنكُم مِّن بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
وَإِذْ آتَيْنَا مُوسَى الْكِتَابَ وَالْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
مِن شَرِّ مَا خَلَقَ
وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ
وَمِن شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ
وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ
بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ
مَلِكِ النَّاسِ
إِلَـٰهِ النَّاسِ
مِن شَرِّ الْوَسْوَاسِ الْخَنَّاسِ
الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ
مِنَ الْجِنَّةِ وَالنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 17. text-file/quran-uthmani-minimal.txt

## Metadata

- File Name: `quran-uthmani-minimal.txt`
- Relative Path: `text-file/quran-uthmani-minimal.txt`
- File Type: `Plain Text`
- Size: `1.11 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `19c7bc01be124ec7c815100bdf6d4c7fa4f909db528d828c3e47ef11abfa7d14`

## Sample Structure

```text
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
```

## First 40 Lines

```
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
الحَمدُ لِلَّهِ رَبِّ العـٰلَمينَ
الرَّحمـٰنِ الرَّحيمِ
مـٰلِكِ يَومِ الدّينِ
إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ
اهدِنَا الصِّرٰطَ المُستَقيمَ
صِرٰطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ الم
ذٰلِكَ الكِتـٰبُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ
الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلوٰةَ وَمِمّا رَزَقنـٰهُم يُنفِقونَ
وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالـٔاخِرَةِ هُم يوقِنونَ
أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ
إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم ءَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ
خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصـٰرِهِم غِشـٰوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ
وَمِنَ النّاسِ مَن يَقولُ ءامَنّا بِاللَّهِ وَبِاليَومِ الـٔاخِرِ وَما هُم بِمُؤمِنينَ
يُخـٰدِعونَ اللَّهَ وَالَّذينَ ءامَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ
فى قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ
وَإِذا قيلَ لَهُم لا تُفسِدوا فِى الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ
أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ
وَإِذا قيلَ لَهُم ءامِنوا كَما ءامَنَ النّاسُ قالوا أَنُؤمِنُ كَما ءامَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ
وَإِذا لَقُوا الَّذينَ ءامَنوا قالوا ءامَنّا وَإِذا خَلَوا إِلىٰ شَيـٰطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِءونَ
اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم فى طُغيـٰنِهِم يَعمَهونَ
أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلـٰلَةَ بِالهُدىٰ فَما رَبِحَت تِجـٰرَتُهُم وَما كانوا مُهتَدينَ
مَثَلُهُم كَمَثَلِ الَّذِى استَوقَدَ نارًا فَلَمّا أَضاءَت ما حَولَهُ ذَهَبَ اللَّهُ بِنورِهِم وَتَرَكَهُم فى ظُلُمـٰتٍ لا يُبصِرونَ
صُمٌّ بُكمٌ عُمىٌ فَهُم لا يَرجِعونَ
أَو كَصَيِّبٍ مِنَ السَّماءِ فيهِ ظُلُمـٰتٌ وَرَعدٌ وَبَرقٌ يَجعَلونَ أَصـٰبِعَهُم فى ءاذانِهِم مِنَ الصَّوٰعِقِ حَذَرَ المَوتِ ۚ وَاللَّهُ مُحيطٌ بِالكـٰفِرينَ
يَكادُ البَرقُ يَخطَفُ أَبصـٰرَهُم ۖ كُلَّما أَضاءَ لَهُم مَشَوا فيهِ وَإِذا أَظلَمَ عَلَيهِم قاموا ۚ وَلَو شاءَ اللَّهُ لَذَهَبَ بِسَمعِهِم وَأَبصـٰرِهِم ۚ إِنَّ اللَّهَ عَلىٰ كُلِّ شَىءٍ قَديرٌ
يـٰأَيُّهَا النّاسُ اعبُدوا رَبَّكُمُ الَّذى خَلَقَكُم وَالَّذينَ مِن قَبلِكُم لَعَلَّكُم تَتَّقونَ
الَّذى جَعَلَ لَكُمُ الأَرضَ فِرٰشًا وَالسَّماءَ بِناءً وَأَنزَلَ مِنَ السَّماءِ ماءً فَأَخرَجَ بِهِ مِنَ الثَّمَرٰتِ رِزقًا لَكُم ۖ فَلا تَجعَلوا لِلَّهِ أَندادًا وَأَنتُم تَعلَمونَ
وَإِن كُنتُم فى رَيبٍ مِمّا نَزَّلنا عَلىٰ عَبدِنا فَأتوا بِسورَةٍ مِن مِثلِهِ وَادعوا شُهَداءَكُم مِن دونِ اللَّهِ إِن كُنتُم صـٰدِقينَ
فَإِن لَم تَفعَلوا وَلَن تَفعَلوا فَاتَّقُوا النّارَ الَّتى وَقودُهَا النّاسُ وَالحِجارَةُ ۖ أُعِدَّت لِلكـٰفِرينَ
وَبَشِّرِ الَّذينَ ءامَنوا وَعَمِلُوا الصّـٰلِحـٰتِ أَنَّ لَهُم جَنّـٰتٍ تَجرى مِن تَحتِهَا الأَنهـٰرُ ۖ كُلَّما رُزِقوا مِنها مِن ثَمَرَةٍ رِزقًا ۙ قالوا هـٰذَا الَّذى رُزِقنا مِن قَبلُ ۖ وَأُتوا بِهِ مُتَشـٰبِهًا ۖ وَلَهُم فيها أَزوٰجٌ مُطَهَّرَةٌ ۖ وَهُم فيها خـٰلِدونَ
۞ إِنَّ اللَّهَ لا يَستَحيۦ أَن يَضرِبَ مَثَلًا ما بَعوضَةً فَما فَوقَها ۚ فَأَمَّا الَّذينَ ءامَنوا فَيَعلَمونَ أَنَّهُ الحَقُّ مِن رَبِّهِم ۖ وَأَمَّا الَّذينَ كَفَروا فَيَقولونَ ماذا أَرادَ اللَّهُ بِهـٰذا مَثَلًا ۘ يُضِلُّ بِهِ كَثيرًا وَيَهدى بِهِ كَثيرًا ۚ وَما يُضِلُّ بِهِ إِلَّا الفـٰسِقينَ
الَّذينَ يَنقُضونَ عَهدَ اللَّهِ مِن بَعدِ ميثـٰقِهِ وَيَقطَعونَ ما أَمَرَ اللَّهُ بِهِ أَن يوصَلَ وَيُفسِدونَ فِى الأَرضِ ۚ أُولـٰئِكَ هُمُ الخـٰسِرونَ
كَيفَ تَكفُرونَ بِاللَّهِ وَكُنتُم أَموٰتًا فَأَحيـٰكُم ۖ ثُمَّ يُميتُكُم ثُمَّ يُحييكُم ثُمَّ إِلَيهِ تُرجَعونَ
هُوَ الَّذى خَلَقَ لَكُم ما فِى الأَرضِ جَميعًا ثُمَّ استَوىٰ إِلَى السَّماءِ فَسَوّىٰهُنَّ سَبعَ سَمـٰوٰتٍ ۚ وَهُوَ بِكُلِّ شَىءٍ عَليمٌ
وَإِذ قالَ رَبُّكَ لِلمَلـٰئِكَةِ إِنّى جاعِلٌ فِى الأَرضِ خَليفَةً ۖ قالوا أَتَجعَلُ فيها مَن يُفسِدُ فيها وَيَسفِكُ الدِّماءَ وَنَحنُ نُسَبِّحُ بِحَمدِكَ وَنُقَدِّسُ لَكَ ۖ قالَ إِنّى أَعلَمُ ما لا تَعلَمونَ
وَعَلَّمَ ءادَمَ الأَسماءَ كُلَّها ثُمَّ عَرَضَهُم عَلَى المَلـٰئِكَةِ فَقالَ أَنبِـٔونى بِأَسماءِ هـٰؤُلاءِ إِن كُنتُم صـٰدِقينَ
قالوا سُبحـٰنَكَ لا عِلمَ لَنا إِلّا ما عَلَّمتَنا ۖ إِنَّكَ أَنتَ العَليمُ الحَكيمُ
قالَ يـٰـٔادَمُ أَنبِئهُم بِأَسمائِهِم ۖ فَلَمّا أَنبَأَهُم بِأَسمائِهِم قالَ أَلَم أَقُل لَكُم إِنّى أَعلَمُ غَيبَ السَّمـٰوٰتِ وَالأَرضِ وَأَعلَمُ ما تُبدونَ وَما كُنتُم تَكتُمونَ
وَإِذ قُلنا لِلمَلـٰئِكَةِ اسجُدوا لِـٔادَمَ فَسَجَدوا إِلّا إِبليسَ أَبىٰ وَاستَكبَرَ وَكانَ مِنَ الكـٰفِرينَ
وَقُلنا يـٰـٔادَمُ اسكُن أَنتَ وَزَوجُكَ الجَنَّةَ وَكُلا مِنها رَغَدًا حَيثُ شِئتُما وَلا تَقرَبا هـٰذِهِ الشَّجَرَةَ فَتَكونا مِنَ الظّـٰلِمينَ
فَأَزَلَّهُمَا الشَّيطـٰنُ عَنها فَأَخرَجَهُما مِمّا كانا فيهِ ۖ وَقُلنَا اهبِطوا بَعضُكُم لِبَعضٍ عَدُوٌّ ۖ وَلَكُم فِى الأَرضِ مُستَقَرٌّ وَمَتـٰعٌ إِلىٰ حينٍ
فَتَلَقّىٰ ءادَمُ مِن رَبِّهِ كَلِمـٰتٍ فَتابَ عَلَيهِ ۚ إِنَّهُ هُوَ التَّوّابُ الرَّحيمُ
قُلنَا اهبِطوا مِنها جَميعًا ۖ فَإِمّا يَأتِيَنَّكُم مِنّى هُدًى فَمَن تَبِعَ هُداىَ فَلا خَوفٌ عَلَيهِم وَلا هُم يَحزَنونَ
وَالَّذينَ كَفَروا وَكَذَّبوا بِـٔايـٰتِنا أُولـٰئِكَ أَصحـٰبُ النّارِ ۖ هُم فيها خـٰلِدونَ
يـٰبَنى إِسرٰءيلَ اذكُروا نِعمَتِىَ الَّتى أَنعَمتُ عَلَيكُم وَأَوفوا بِعَهدى أوفِ بِعَهدِكُم وَإِيّـٰىَ فَارهَبونِ
وَءامِنوا بِما أَنزَلتُ مُصَدِّقًا لِما مَعَكُم وَلا تَكونوا أَوَّلَ كافِرٍ بِهِ ۖ وَلا تَشتَروا بِـٔايـٰتى ثَمَنًا قَليلًا وَإِيّـٰىَ فَاتَّقونِ
وَلا تَلبِسُوا الحَقَّ بِالبـٰطِلِ وَتَكتُمُوا الحَقَّ وَأَنتُم تَعلَمونَ
وَأَقيمُوا الصَّلوٰةَ وَءاتُوا الزَّكوٰةَ وَاركَعوا مَعَ الرّٰكِعينَ
۞ أَتَأمُرونَ النّاسَ بِالبِرِّ وَتَنسَونَ أَنفُسَكُم وَأَنتُم تَتلونَ الكِتـٰبَ ۚ أَفَلا تَعقِلونَ
وَاستَعينوا بِالصَّبرِ وَالصَّلوٰةِ ۚ وَإِنَّها لَكَبيرَةٌ إِلّا عَلَى الخـٰشِعينَ
الَّذينَ يَظُنّونَ أَنَّهُم مُلـٰقوا رَبِّهِم وَأَنَّهُم إِلَيهِ رٰجِعونَ
يـٰبَنى إِسرٰءيلَ اذكُروا نِعمَتِىَ الَّتى أَنعَمتُ عَلَيكُم وَأَنّى فَضَّلتُكُم عَلَى العـٰلَمينَ
وَاتَّقوا يَومًا لا تَجزى نَفسٌ عَن نَفسٍ شَيـًٔا وَلا يُقبَلُ مِنها شَفـٰعَةٌ وَلا يُؤخَذُ مِنها عَدلٌ وَلا هُم يُنصَرونَ
وَإِذ نَجَّينـٰكُم مِن ءالِ فِرعَونَ يَسومونَكُم سوءَ العَذابِ يُذَبِّحونَ أَبناءَكُم وَيَستَحيونَ نِساءَكُم ۚ وَفى ذٰلِكُم بَلاءٌ مِن رَبِّكُم عَظيمٌ
وَإِذ فَرَقنا بِكُمُ البَحرَ فَأَنجَينـٰكُم وَأَغرَقنا ءالَ فِرعَونَ وَأَنتُم تَنظُرونَ
وَإِذ وٰعَدنا موسىٰ أَربَعينَ لَيلَةً ثُمَّ اتَّخَذتُمُ العِجلَ مِن بَعدِهِ وَأَنتُم ظـٰلِمونَ
ثُمَّ عَفَونا عَنكُم مِن بَعدِ ذٰلِكَ لَعَلَّكُم تَشكُرونَ
وَإِذ ءاتَينا موسَى الكِتـٰبَ وَالفُرقانَ لَعَلَّكُم تَهتَدونَ
```

## Last 40 Lines

```
مِن شَرِّ ما خَلَقَ
وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ
وَمِن شَرِّ النَّفّـٰثـٰتِ فِى العُقَدِ
وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ
بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ
مَلِكِ النّاسِ
إِلـٰهِ النّاسِ
مِن شَرِّ الوَسواسِ الخَنّاسِ
الَّذى يُوَسوِسُ فى صُدورِ النّاسِ
مِنَ الجِنَّةِ وَالنّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 18. text-file/quran-uthmani.txt

## Metadata

- File Name: `quran-uthmani.txt`
- Relative Path: `text-file/quran-uthmani.txt`
- File Type: `Plain Text`
- Size: `1.31 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `f503e64e2057003e78d4ee0f28d52258b6c23ab0fe65089b34f48807474c2f5a`

## Sample Structure

```text
بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
```

## First 40 Lines

```
بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
ٱلْحَمْدُ لِلَّهِ رَبِّ ٱلْعَـٰلَمِينَ
ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
مَـٰلِكِ يَوْمِ ٱلدِّينِ
إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
ٱهْدِنَا ٱلصِّرَٰطَ ٱلْمُسْتَقِيمَ
صِرَٰطَ ٱلَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ ٱلْمَغْضُوبِ عَلَيْهِمْ وَلَا ٱلضَّآلِّينَ
بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ الٓمٓ
ذَٰلِكَ ٱلْكِتَـٰبُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًۭى لِّلْمُتَّقِينَ
ٱلَّذِينَ يُؤْمِنُونَ بِٱلْغَيْبِ وَيُقِيمُونَ ٱلصَّلَوٰةَ وَمِمَّا رَزَقْنَـٰهُمْ يُنفِقُونَ
وَٱلَّذِينَ يُؤْمِنُونَ بِمَآ أُنزِلَ إِلَيْكَ وَمَآ أُنزِلَ مِن قَبْلِكَ وَبِٱلْـَٔاخِرَةِ هُمْ يُوقِنُونَ
أُو۟لَـٰٓئِكَ عَلَىٰ هُدًۭى مِّن رَّبِّهِمْ ۖ وَأُو۟لَـٰٓئِكَ هُمُ ٱلْمُفْلِحُونَ
إِنَّ ٱلَّذِينَ كَفَرُوا۟ سَوَآءٌ عَلَيْهِمْ ءَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ
خَتَمَ ٱللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰٓ أَبْصَـٰرِهِمْ غِشَـٰوَةٌۭ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌۭ
وَمِنَ ٱلنَّاسِ مَن يَقُولُ ءَامَنَّا بِٱللَّهِ وَبِٱلْيَوْمِ ٱلْـَٔاخِرِ وَمَا هُم بِمُؤْمِنِينَ
يُخَـٰدِعُونَ ٱللَّهَ وَٱلَّذِينَ ءَامَنُوا۟ وَمَا يَخْدَعُونَ إِلَّآ أَنفُسَهُمْ وَمَا يَشْعُرُونَ
فِى قُلُوبِهِم مَّرَضٌۭ فَزَادَهُمُ ٱللَّهُ مَرَضًۭا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌۢ بِمَا كَانُوا۟ يَكْذِبُونَ
وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا۟ فِى ٱلْأَرْضِ قَالُوٓا۟ إِنَّمَا نَحْنُ مُصْلِحُونَ
أَلَآ إِنَّهُمْ هُمُ ٱلْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ
وَإِذَا قِيلَ لَهُمْ ءَامِنُوا۟ كَمَآ ءَامَنَ ٱلنَّاسُ قَالُوٓا۟ أَنُؤْمِنُ كَمَآ ءَامَنَ ٱلسُّفَهَآءُ ۗ أَلَآ إِنَّهُمْ هُمُ ٱلسُّفَهَآءُ وَلَـٰكِن لَّا يَعْلَمُونَ
وَإِذَا لَقُوا۟ ٱلَّذِينَ ءَامَنُوا۟ قَالُوٓا۟ ءَامَنَّا وَإِذَا خَلَوْا۟ إِلَىٰ شَيَـٰطِينِهِمْ قَالُوٓا۟ إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِءُونَ
ٱللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِى طُغْيَـٰنِهِمْ يَعْمَهُونَ
أُو۟لَـٰٓئِكَ ٱلَّذِينَ ٱشْتَرَوُا۟ ٱلضَّلَـٰلَةَ بِٱلْهُدَىٰ فَمَا رَبِحَت تِّجَـٰرَتُهُمْ وَمَا كَانُوا۟ مُهْتَدِينَ
مَثَلُهُمْ كَمَثَلِ ٱلَّذِى ٱسْتَوْقَدَ نَارًۭا فَلَمَّآ أَضَآءَتْ مَا حَوْلَهُۥ ذَهَبَ ٱللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِى ظُلُمَـٰتٍۢ لَّا يُبْصِرُونَ
صُمٌّۢ بُكْمٌ عُمْىٌۭ فَهُمْ لَا يَرْجِعُونَ
أَوْ كَصَيِّبٍۢ مِّنَ ٱلسَّمَآءِ فِيهِ ظُلُمَـٰتٌۭ وَرَعْدٌۭ وَبَرْقٌۭ يَجْعَلُونَ أَصَـٰبِعَهُمْ فِىٓ ءَاذَانِهِم مِّنَ ٱلصَّوَٰعِقِ حَذَرَ ٱلْمَوْتِ ۚ وَٱللَّهُ مُحِيطٌۢ بِٱلْكَـٰفِرِينَ
يَكَادُ ٱلْبَرْقُ يَخْطَفُ أَبْصَـٰرَهُمْ ۖ كُلَّمَآ أَضَآءَ لَهُم مَّشَوْا۟ فِيهِ وَإِذَآ أَظْلَمَ عَلَيْهِمْ قَامُوا۟ ۚ وَلَوْ شَآءَ ٱللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَـٰرِهِمْ ۚ إِنَّ ٱللَّهَ عَلَىٰ كُلِّ شَىْءٍۢ قَدِيرٌۭ
يَـٰٓأَيُّهَا ٱلنَّاسُ ٱعْبُدُوا۟ رَبَّكُمُ ٱلَّذِى خَلَقَكُمْ وَٱلَّذِينَ مِن قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
ٱلَّذِى جَعَلَ لَكُمُ ٱلْأَرْضَ فِرَٰشًۭا وَٱلسَّمَآءَ بِنَآءًۭ وَأَنزَلَ مِنَ ٱلسَّمَآءِ مَآءًۭ فَأَخْرَجَ بِهِۦ مِنَ ٱلثَّمَرَٰتِ رِزْقًۭا لَّكُمْ ۖ فَلَا تَجْعَلُوا۟ لِلَّهِ أَندَادًۭا وَأَنتُمْ تَعْلَمُونَ
وَإِن كُنتُمْ فِى رَيْبٍۢ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا۟ بِسُورَةٍۢ مِّن مِّثْلِهِۦ وَٱدْعُوا۟ شُهَدَآءَكُم مِّن دُونِ ٱللَّهِ إِن كُنتُمْ صَـٰدِقِينَ
فَإِن لَّمْ تَفْعَلُوا۟ وَلَن تَفْعَلُوا۟ فَٱتَّقُوا۟ ٱلنَّارَ ٱلَّتِى وَقُودُهَا ٱلنَّاسُ وَٱلْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَـٰفِرِينَ
وَبَشِّرِ ٱلَّذِينَ ءَامَنُوا۟ وَعَمِلُوا۟ ٱلصَّـٰلِحَـٰتِ أَنَّ لَهُمْ جَنَّـٰتٍۢ تَجْرِى مِن تَحْتِهَا ٱلْأَنْهَـٰرُ ۖ كُلَّمَا رُزِقُوا۟ مِنْهَا مِن ثَمَرَةٍۢ رِّزْقًۭا ۙ قَالُوا۟ هَـٰذَا ٱلَّذِى رُزِقْنَا مِن قَبْلُ ۖ وَأُتُوا۟ بِهِۦ مُتَشَـٰبِهًۭا ۖ وَلَهُمْ فِيهَآ أَزْوَٰجٌۭ مُّطَهَّرَةٌۭ ۖ وَهُمْ فِيهَا خَـٰلِدُونَ
۞ إِنَّ ٱللَّهَ لَا يَسْتَحْىِۦٓ أَن يَضْرِبَ مَثَلًۭا مَّا بَعُوضَةًۭ فَمَا فَوْقَهَا ۚ فَأَمَّا ٱلَّذِينَ ءَامَنُوا۟ فَيَعْلَمُونَ أَنَّهُ ٱلْحَقُّ مِن رَّبِّهِمْ ۖ وَأَمَّا ٱلَّذِينَ كَفَرُوا۟ فَيَقُولُونَ مَاذَآ أَرَادَ ٱللَّهُ بِهَـٰذَا مَثَلًۭا ۘ يُضِلُّ بِهِۦ كَثِيرًۭا وَيَهْدِى بِهِۦ كَثِيرًۭا ۚ وَمَا يُضِلُّ بِهِۦٓ إِلَّا ٱلْفَـٰسِقِينَ
ٱلَّذِينَ يَنقُضُونَ عَهْدَ ٱللَّهِ مِنۢ بَعْدِ مِيثَـٰقِهِۦ وَيَقْطَعُونَ مَآ أَمَرَ ٱللَّهُ بِهِۦٓ أَن يُوصَلَ وَيُفْسِدُونَ فِى ٱلْأَرْضِ ۚ أُو۟لَـٰٓئِكَ هُمُ ٱلْخَـٰسِرُونَ
كَيْفَ تَكْفُرُونَ بِٱللَّهِ وَكُنتُمْ أَمْوَٰتًۭا فَأَحْيَـٰكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
هُوَ ٱلَّذِى خَلَقَ لَكُم مَّا فِى ٱلْأَرْضِ جَمِيعًۭا ثُمَّ ٱسْتَوَىٰٓ إِلَى ٱلسَّمَآءِ فَسَوَّىٰهُنَّ سَبْعَ سَمَـٰوَٰتٍۢ ۚ وَهُوَ بِكُلِّ شَىْءٍ عَلِيمٌۭ
وَإِذْ قَالَ رَبُّكَ لِلْمَلَـٰٓئِكَةِ إِنِّى جَاعِلٌۭ فِى ٱلْأَرْضِ خَلِيفَةًۭ ۖ قَالُوٓا۟ أَتَجْعَلُ فِيهَا مَن يُفْسِدُ فِيهَا وَيَسْفِكُ ٱلدِّمَآءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّىٓ أَعْلَمُ مَا لَا تَعْلَمُونَ
وَعَلَّمَ ءَادَمَ ٱلْأَسْمَآءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى ٱلْمَلَـٰٓئِكَةِ فَقَالَ أَنۢبِـُٔونِى بِأَسْمَآءِ هَـٰٓؤُلَآءِ إِن كُنتُمْ صَـٰدِقِينَ
قَالُوا۟ سُبْحَـٰنَكَ لَا عِلْمَ لَنَآ إِلَّا مَا عَلَّمْتَنَآ ۖ إِنَّكَ أَنتَ ٱلْعَلِيمُ ٱلْحَكِيمُ
قَالَ يَـٰٓـَٔادَمُ أَنۢبِئْهُم بِأَسْمَآئِهِمْ ۖ فَلَمَّآ أَنۢبَأَهُم بِأَسْمَآئِهِمْ قَالَ أَلَمْ أَقُل لَّكُمْ إِنِّىٓ أَعْلَمُ غَيْبَ ٱلسَّمَـٰوَٰتِ وَٱلْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنتُمْ تَكْتُمُونَ
وَإِذْ قُلْنَا لِلْمَلَـٰٓئِكَةِ ٱسْجُدُوا۟ لِـَٔادَمَ فَسَجَدُوٓا۟ إِلَّآ إِبْلِيسَ أَبَىٰ وَٱسْتَكْبَرَ وَكَانَ مِنَ ٱلْكَـٰفِرِينَ
وَقُلْنَا يَـٰٓـَٔادَمُ ٱسْكُنْ أَنتَ وَزَوْجُكَ ٱلْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ ٱلشَّجَرَةَ فَتَكُونَا مِنَ ٱلظَّـٰلِمِينَ
فَأَزَلَّهُمَا ٱلشَّيْطَـٰنُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا ٱهْبِطُوا۟ بَعْضُكُمْ لِبَعْضٍ عَدُوٌّۭ ۖ وَلَكُمْ فِى ٱلْأَرْضِ مُسْتَقَرٌّۭ وَمَتَـٰعٌ إِلَىٰ حِينٍۢ
فَتَلَقَّىٰٓ ءَادَمُ مِن رَّبِّهِۦ كَلِمَـٰتٍۢ فَتَابَ عَلَيْهِ ۚ إِنَّهُۥ هُوَ ٱلتَّوَّابُ ٱلرَّحِيمُ
قُلْنَا ٱهْبِطُوا۟ مِنْهَا جَمِيعًۭا ۖ فَإِمَّا يَأْتِيَنَّكُم مِّنِّى هُدًۭى فَمَن تَبِعَ هُدَاىَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
وَٱلَّذِينَ كَفَرُوا۟ وَكَذَّبُوا۟ بِـَٔايَـٰتِنَآ أُو۟لَـٰٓئِكَ أَصْحَـٰبُ ٱلنَّارِ ۖ هُمْ فِيهَا خَـٰلِدُونَ
يَـٰبَنِىٓ إِسْرَٰٓءِيلَ ٱذْكُرُوا۟ نِعْمَتِىَ ٱلَّتِىٓ أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا۟ بِعَهْدِىٓ أُوفِ بِعَهْدِكُمْ وَإِيَّـٰىَ فَٱرْهَبُونِ
وَءَامِنُوا۟ بِمَآ أَنزَلْتُ مُصَدِّقًۭا لِّمَا مَعَكُمْ وَلَا تَكُونُوٓا۟ أَوَّلَ كَافِرٍۭ بِهِۦ ۖ وَلَا تَشْتَرُوا۟ بِـَٔايَـٰتِى ثَمَنًۭا قَلِيلًۭا وَإِيَّـٰىَ فَٱتَّقُونِ
وَلَا تَلْبِسُوا۟ ٱلْحَقَّ بِٱلْبَـٰطِلِ وَتَكْتُمُوا۟ ٱلْحَقَّ وَأَنتُمْ تَعْلَمُونَ
وَأَقِيمُوا۟ ٱلصَّلَوٰةَ وَءَاتُوا۟ ٱلزَّكَوٰةَ وَٱرْكَعُوا۟ مَعَ ٱلرَّٰكِعِينَ
۞ أَتَأْمُرُونَ ٱلنَّاسَ بِٱلْبِرِّ وَتَنسَوْنَ أَنفُسَكُمْ وَأَنتُمْ تَتْلُونَ ٱلْكِتَـٰبَ ۚ أَفَلَا تَعْقِلُونَ
وَٱسْتَعِينُوا۟ بِٱلصَّبْرِ وَٱلصَّلَوٰةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى ٱلْخَـٰشِعِينَ
ٱلَّذِينَ يَظُنُّونَ أَنَّهُم مُّلَـٰقُوا۟ رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَٰجِعُونَ
يَـٰبَنِىٓ إِسْرَٰٓءِيلَ ٱذْكُرُوا۟ نِعْمَتِىَ ٱلَّتِىٓ أَنْعَمْتُ عَلَيْكُمْ وَأَنِّى فَضَّلْتُكُمْ عَلَى ٱلْعَـٰلَمِينَ
وَٱتَّقُوا۟ يَوْمًۭا لَّا تَجْزِى نَفْسٌ عَن نَّفْسٍۢ شَيْـًۭٔا وَلَا يُقْبَلُ مِنْهَا شَفَـٰعَةٌۭ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌۭ وَلَا هُمْ يُنصَرُونَ
وَإِذْ نَجَّيْنَـٰكُم مِّنْ ءَالِ فِرْعَوْنَ يَسُومُونَكُمْ سُوٓءَ ٱلْعَذَابِ يُذَبِّحُونَ أَبْنَآءَكُمْ وَيَسْتَحْيُونَ نِسَآءَكُمْ ۚ وَفِى ذَٰلِكُم بَلَآءٌۭ مِّن رَّبِّكُمْ عَظِيمٌۭ
وَإِذْ فَرَقْنَا بِكُمُ ٱلْبَحْرَ فَأَنجَيْنَـٰكُمْ وَأَغْرَقْنَآ ءَالَ فِرْعَوْنَ وَأَنتُمْ تَنظُرُونَ
وَإِذْ وَٰعَدْنَا مُوسَىٰٓ أَرْبَعِينَ لَيْلَةًۭ ثُمَّ ٱتَّخَذْتُمُ ٱلْعِجْلَ مِنۢ بَعْدِهِۦ وَأَنتُمْ ظَـٰلِمُونَ
ثُمَّ عَفَوْنَا عَنكُم مِّنۢ بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
وَإِذْ ءَاتَيْنَا مُوسَى ٱلْكِتَـٰبَ وَٱلْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
مِن شَرِّ مَا خَلَقَ
وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ
وَمِن شَرِّ ٱلنَّفَّـٰثَـٰتِ فِى ٱلْعُقَدِ
وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ
بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ
مَلِكِ ٱلنَّاسِ
إِلَـٰهِ ٱلنَّاسِ
مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ
ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ
مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 19. text-file-with-aya-numbers/quran-simple-clean.txt

## Metadata

- File Name: `quran-simple-clean.txt`
- Relative Path: `text-file-with-aya-numbers/quran-simple-clean.txt`
- File Type: `Plain Text`
- Size: `0.76 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `21b1cf83320353ffe86625ff6b2b822b681487b3eba2f7220afe116b4e34b0c2`

## Sample Structure

```text
1|1|بسم الله الرحمن الرحيم
```

## First 40 Lines

```
1|1|بسم الله الرحمن الرحيم
1|2|الحمد لله رب العالمين
1|3|الرحمن الرحيم
1|4|مالك يوم الدين
1|5|إياك نعبد وإياك نستعين
1|6|اهدنا الصراط المستقيم
1|7|صراط الذين أنعمت عليهم غير المغضوب عليهم ولا الضالين
2|1|بسم الله الرحمن الرحيم الم
2|2|ذلك الكتاب لا ريب ۛ فيه ۛ هدى للمتقين
2|3|الذين يؤمنون بالغيب ويقيمون الصلاة ومما رزقناهم ينفقون
2|4|والذين يؤمنون بما أنزل إليك وما أنزل من قبلك وبالآخرة هم يوقنون
2|5|أولئك على هدى من ربهم ۖ وأولئك هم المفلحون
2|6|إن الذين كفروا سواء عليهم أأنذرتهم أم لم تنذرهم لا يؤمنون
2|7|ختم الله على قلوبهم وعلى سمعهم ۖ وعلى أبصارهم غشاوة ۖ ولهم عذاب عظيم
2|8|ومن الناس من يقول آمنا بالله وباليوم الآخر وما هم بمؤمنين
2|9|يخادعون الله والذين آمنوا وما يخدعون إلا أنفسهم وما يشعرون
2|10|في قلوبهم مرض فزادهم الله مرضا ۖ ولهم عذاب أليم بما كانوا يكذبون
2|11|وإذا قيل لهم لا تفسدوا في الأرض قالوا إنما نحن مصلحون
2|12|ألا إنهم هم المفسدون ولكن لا يشعرون
2|13|وإذا قيل لهم آمنوا كما آمن الناس قالوا أنؤمن كما آمن السفهاء ۗ ألا إنهم هم السفهاء ولكن لا يعلمون
2|14|وإذا لقوا الذين آمنوا قالوا آمنا وإذا خلوا إلى شياطينهم قالوا إنا معكم إنما نحن مستهزئون
2|15|الله يستهزئ بهم ويمدهم في طغيانهم يعمهون
2|16|أولئك الذين اشتروا الضلالة بالهدى فما ربحت تجارتهم وما كانوا مهتدين
2|17|مثلهم كمثل الذي استوقد نارا فلما أضاءت ما حوله ذهب الله بنورهم وتركهم في ظلمات لا يبصرون
2|18|صم بكم عمي فهم لا يرجعون
2|19|أو كصيب من السماء فيه ظلمات ورعد وبرق يجعلون أصابعهم في آذانهم من الصواعق حذر الموت ۚ والله محيط بالكافرين
2|20|يكاد البرق يخطف أبصارهم ۖ كلما أضاء لهم مشوا فيه وإذا أظلم عليهم قاموا ۚ ولو شاء الله لذهب بسمعهم وأبصارهم ۚ إن الله على كل شيء قدير
2|21|يا أيها الناس اعبدوا ربكم الذي خلقكم والذين من قبلكم لعلكم تتقون
2|22|الذي جعل لكم الأرض فراشا والسماء بناء وأنزل من السماء ماء فأخرج به من الثمرات رزقا لكم ۖ فلا تجعلوا لله أندادا وأنتم تعلمون
2|23|وإن كنتم في ريب مما نزلنا على عبدنا فأتوا بسورة من مثله وادعوا شهداءكم من دون الله إن كنتم صادقين
2|24|فإن لم تفعلوا ولن تفعلوا فاتقوا النار التي وقودها الناس والحجارة ۖ أعدت للكافرين
2|25|وبشر الذين آمنوا وعملوا الصالحات أن لهم جنات تجري من تحتها الأنهار ۖ كلما رزقوا منها من ثمرة رزقا ۙ قالوا هذا الذي رزقنا من قبل ۖ وأتوا به متشابها ۖ ولهم فيها أزواج مطهرة ۖ وهم فيها خالدون
2|26|۞ إن الله لا يستحيي أن يضرب مثلا ما بعوضة فما فوقها ۚ فأما الذين آمنوا فيعلمون أنه الحق من ربهم ۖ وأما الذين كفروا فيقولون ماذا أراد الله بهذا مثلا ۘ يضل به كثيرا ويهدي به كثيرا ۚ وما يضل به إلا الفاسقين
2|27|الذين ينقضون عهد الله من بعد ميثاقه ويقطعون ما أمر الله به أن يوصل ويفسدون في الأرض ۚ أولئك هم الخاسرون
2|28|كيف تكفرون بالله وكنتم أمواتا فأحياكم ۖ ثم يميتكم ثم يحييكم ثم إليه ترجعون
2|29|هو الذي خلق لكم ما في الأرض جميعا ثم استوى إلى السماء فسواهن سبع سماوات ۚ وهو بكل شيء عليم
2|30|وإذ قال ربك للملائكة إني جاعل في الأرض خليفة ۖ قالوا أتجعل فيها من يفسد فيها ويسفك الدماء ونحن نسبح بحمدك ونقدس لك ۖ قال إني أعلم ما لا تعلمون
2|31|وعلم آدم الأسماء كلها ثم عرضهم على الملائكة فقال أنبئوني بأسماء هؤلاء إن كنتم صادقين
2|32|قالوا سبحانك لا علم لنا إلا ما علمتنا ۖ إنك أنت العليم الحكيم
2|33|قال يا آدم أنبئهم بأسمائهم ۖ فلما أنبأهم بأسمائهم قال ألم أقل لكم إني أعلم غيب السماوات والأرض وأعلم ما تبدون وما كنتم تكتمون
2|34|وإذ قلنا للملائكة اسجدوا لآدم فسجدوا إلا إبليس أبى واستكبر وكان من الكافرين
2|35|وقلنا يا آدم اسكن أنت وزوجك الجنة وكلا منها رغدا حيث شئتما ولا تقربا هذه الشجرة فتكونا من الظالمين
2|36|فأزلهما الشيطان عنها فأخرجهما مما كانا فيه ۖ وقلنا اهبطوا بعضكم لبعض عدو ۖ ولكم في الأرض مستقر ومتاع إلى حين
2|37|فتلقى آدم من ربه كلمات فتاب عليه ۚ إنه هو التواب الرحيم
2|38|قلنا اهبطوا منها جميعا ۖ فإما يأتينكم مني هدى فمن تبع هداي فلا خوف عليهم ولا هم يحزنون
2|39|والذين كفروا وكذبوا بآياتنا أولئك أصحاب النار ۖ هم فيها خالدون
2|40|يا بني إسرائيل اذكروا نعمتي التي أنعمت عليكم وأوفوا بعهدي أوف بعهدكم وإياي فارهبون
2|41|وآمنوا بما أنزلت مصدقا لما معكم ولا تكونوا أول كافر به ۖ ولا تشتروا بآياتي ثمنا قليلا وإياي فاتقون
2|42|ولا تلبسوا الحق بالباطل وتكتموا الحق وأنتم تعلمون
2|43|وأقيموا الصلاة وآتوا الزكاة واركعوا مع الراكعين
2|44|۞ أتأمرون الناس بالبر وتنسون أنفسكم وأنتم تتلون الكتاب ۚ أفلا تعقلون
2|45|واستعينوا بالصبر والصلاة ۚ وإنها لكبيرة إلا على الخاشعين
2|46|الذين يظنون أنهم ملاقو ربهم وأنهم إليه راجعون
2|47|يا بني إسرائيل اذكروا نعمتي التي أنعمت عليكم وأني فضلتكم على العالمين
2|48|واتقوا يوما لا تجزي نفس عن نفس شيئا ولا يقبل منها شفاعة ولا يؤخذ منها عدل ولا هم ينصرون
2|49|وإذ نجيناكم من آل فرعون يسومونكم سوء العذاب يذبحون أبناءكم ويستحيون نساءكم ۚ وفي ذلكم بلاء من ربكم عظيم
2|50|وإذ فرقنا بكم البحر فأنجيناكم وأغرقنا آل فرعون وأنتم تنظرون
2|51|وإذ واعدنا موسى أربعين ليلة ثم اتخذتم العجل من بعده وأنتم ظالمون
2|52|ثم عفونا عنكم من بعد ذلك لعلكم تشكرون
2|53|وإذ آتينا موسى الكتاب والفرقان لعلكم تهتدون
```

## Last 40 Lines

```
113|2|من شر ما خلق
113|3|ومن شر غاسق إذا وقب
113|4|ومن شر النفاثات في العقد
113|5|ومن شر حاسد إذا حسد
114|1|بسم الله الرحمن الرحيم قل أعوذ برب الناس
114|2|ملك الناس
114|3|إله الناس
114|4|من شر الوسواس الخناس
114|5|الذي يوسوس في صدور الناس
114|6|من الجنة والناس


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Clean, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 20. text-file-with-aya-numbers/quran-simple-minimal.txt

## Metadata

- File Name: `quran-simple-minimal.txt`
- Relative Path: `text-file-with-aya-numbers/quran-simple-minimal.txt`
- File Type: `Plain Text`
- Size: `1.13 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `e204f5a11280cc7816e2d1d3ddc024d57cab280508f8adc8d9a9a1a324a5e44d`

## Sample Structure

```text
1|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
```

## First 40 Lines

```
1|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
1|2|الحَمدُ لِلَّهِ رَبِّ العالَمينَ
1|3|الرَّحمـٰنِ الرَّحيمِ
1|4|مالِكِ يَومِ الدّينِ
1|5|إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ
1|6|اهدِنَا الصِّراطَ المُستَقيمَ
1|7|صِراطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ
2|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ الم
2|2|ذٰلِكَ الكِتابُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ
2|3|الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلاةَ وَمِمّا رَزَقناهُم يُنفِقونَ
2|4|وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالآخِرَةِ هُم يوقِنونَ
2|5|أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ
2|6|إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم أَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ
2|7|خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصارِهِم غِشاوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ
2|8|وَمِنَ النّاسِ مَن يَقولُ آمَنّا بِاللَّهِ وَبِاليَومِ الآخِرِ وَما هُم بِمُؤمِنينَ
2|9|يُخادِعونَ اللَّهَ وَالَّذينَ آمَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ
2|10|في قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ
2|11|وَإِذا قيلَ لَهُم لا تُفسِدوا فِي الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ
2|12|أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ
2|13|وَإِذا قيلَ لَهُم آمِنوا كَما آمَنَ النّاسُ قالوا أَنُؤمِنُ كَما آمَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ
2|14|وَإِذا لَقُوا الَّذينَ آمَنوا قالوا آمَنّا وَإِذا خَلَوا إِلىٰ شَياطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِئونَ
2|15|اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم في طُغيانِهِم يَعمَهونَ
2|16|أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلالَةَ بِالهُدىٰ فَما رَبِحَت تِجارَتُهُم وَما كانوا مُهتَدينَ
2|17|مَثَلُهُم كَمَثَلِ الَّذِي استَوقَدَ نارًا فَلَمّا أَضاءَت ما حَولَهُ ذَهَبَ اللَّهُ بِنورِهِم وَتَرَكَهُم في ظُلُماتٍ لا يُبصِرونَ
2|18|صُمٌّ بُكمٌ عُميٌ فَهُم لا يَرجِعونَ
2|19|أَو كَصَيِّبٍ مِنَ السَّماءِ فيهِ ظُلُماتٌ وَرَعدٌ وَبَرقٌ يَجعَلونَ أَصابِعَهُم في آذانِهِم مِنَ الصَّواعِقِ حَذَرَ المَوتِ ۚ وَاللَّهُ مُحيطٌ بِالكافِرينَ
2|20|يَكادُ البَرقُ يَخطَفُ أَبصارَهُم ۖ كُلَّما أَضاءَ لَهُم مَشَوا فيهِ وَإِذا أَظلَمَ عَلَيهِم قاموا ۚ وَلَو شاءَ اللَّهُ لَذَهَبَ بِسَمعِهِم وَأَبصارِهِم ۚ إِنَّ اللَّهَ عَلىٰ كُلِّ شَيءٍ قَديرٌ
2|21|يا أَيُّهَا النّاسُ اعبُدوا رَبَّكُمُ الَّذي خَلَقَكُم وَالَّذينَ مِن قَبلِكُم لَعَلَّكُم تَتَّقونَ
2|22|الَّذي جَعَلَ لَكُمُ الأَرضَ فِراشًا وَالسَّماءَ بِناءً وَأَنزَلَ مِنَ السَّماءِ ماءً فَأَخرَجَ بِهِ مِنَ الثَّمَراتِ رِزقًا لَكُم ۖ فَلا تَجعَلوا لِلَّهِ أَندادًا وَأَنتُم تَعلَمونَ
2|23|وَإِن كُنتُم في رَيبٍ مِمّا نَزَّلنا عَلىٰ عَبدِنا فَأتوا بِسورَةٍ مِن مِثلِهِ وَادعوا شُهَداءَكُم مِن دونِ اللَّهِ إِن كُنتُم صادِقينَ
2|24|فَإِن لَم تَفعَلوا وَلَن تَفعَلوا فَاتَّقُوا النّارَ الَّتي وَقودُهَا النّاسُ وَالحِجارَةُ ۖ أُعِدَّت لِلكافِرينَ
2|25|وَبَشِّرِ الَّذينَ آمَنوا وَعَمِلُوا الصّالِحاتِ أَنَّ لَهُم جَنّاتٍ تَجري مِن تَحتِهَا الأَنهارُ ۖ كُلَّما رُزِقوا مِنها مِن ثَمَرَةٍ رِزقًا ۙ قالوا هـٰذَا الَّذي رُزِقنا مِن قَبلُ ۖ وَأُتوا بِهِ مُتَشابِهًا ۖ وَلَهُم فيها أَزواجٌ مُطَهَّرَةٌ ۖ وَهُم فيها خالِدونَ
2|26|۞ إِنَّ اللَّهَ لا يَستَحيي أَن يَضرِبَ مَثَلًا ما بَعوضَةً فَما فَوقَها ۚ فَأَمَّا الَّذينَ آمَنوا فَيَعلَمونَ أَنَّهُ الحَقُّ مِن رَبِّهِم ۖ وَأَمَّا الَّذينَ كَفَروا فَيَقولونَ ماذا أَرادَ اللَّهُ بِهـٰذا مَثَلًا ۘ يُضِلُّ بِهِ كَثيرًا وَيَهدي بِهِ كَثيرًا ۚ وَما يُضِلُّ بِهِ إِلَّا الفاسِقينَ
2|27|الَّذينَ يَنقُضونَ عَهدَ اللَّهِ مِن بَعدِ ميثاقِهِ وَيَقطَعونَ ما أَمَرَ اللَّهُ بِهِ أَن يوصَلَ وَيُفسِدونَ فِي الأَرضِ ۚ أُولـٰئِكَ هُمُ الخاسِرونَ
2|28|كَيفَ تَكفُرونَ بِاللَّهِ وَكُنتُم أَمواتًا فَأَحياكُم ۖ ثُمَّ يُميتُكُم ثُمَّ يُحييكُم ثُمَّ إِلَيهِ تُرجَعونَ
2|29|هُوَ الَّذي خَلَقَ لَكُم ما فِي الأَرضِ جَميعًا ثُمَّ استَوىٰ إِلَى السَّماءِ فَسَوّاهُنَّ سَبعَ سَماواتٍ ۚ وَهُوَ بِكُلِّ شَيءٍ عَليمٌ
2|30|وَإِذ قالَ رَبُّكَ لِلمَلائِكَةِ إِنّي جاعِلٌ فِي الأَرضِ خَليفَةً ۖ قالوا أَتَجعَلُ فيها مَن يُفسِدُ فيها وَيَسفِكُ الدِّماءَ وَنَحنُ نُسَبِّحُ بِحَمدِكَ وَنُقَدِّسُ لَكَ ۖ قالَ إِنّي أَعلَمُ ما لا تَعلَمونَ
2|31|وَعَلَّمَ آدَمَ الأَسماءَ كُلَّها ثُمَّ عَرَضَهُم عَلَى المَلائِكَةِ فَقالَ أَنبِئوني بِأَسماءِ هـٰؤُلاءِ إِن كُنتُم صادِقينَ
2|32|قالوا سُبحانَكَ لا عِلمَ لَنا إِلّا ما عَلَّمتَنا ۖ إِنَّكَ أَنتَ العَليمُ الحَكيمُ
2|33|قالَ يا آدَمُ أَنبِئهُم بِأَسمائِهِم ۖ فَلَمّا أَنبَأَهُم بِأَسمائِهِم قالَ أَلَم أَقُل لَكُم إِنّي أَعلَمُ غَيبَ السَّماواتِ وَالأَرضِ وَأَعلَمُ ما تُبدونَ وَما كُنتُم تَكتُمونَ
2|34|وَإِذ قُلنا لِلمَلائِكَةِ اسجُدوا لِآدَمَ فَسَجَدوا إِلّا إِبليسَ أَبىٰ وَاستَكبَرَ وَكانَ مِنَ الكافِرينَ
2|35|وَقُلنا يا آدَمُ اسكُن أَنتَ وَزَوجُكَ الجَنَّةَ وَكُلا مِنها رَغَدًا حَيثُ شِئتُما وَلا تَقرَبا هـٰذِهِ الشَّجَرَةَ فَتَكونا مِنَ الظّالِمينَ
2|36|فَأَزَلَّهُمَا الشَّيطانُ عَنها فَأَخرَجَهُما مِمّا كانا فيهِ ۖ وَقُلنَا اهبِطوا بَعضُكُم لِبَعضٍ عَدُوٌّ ۖ وَلَكُم فِي الأَرضِ مُستَقَرٌّ وَمَتاعٌ إِلىٰ حينٍ
2|37|فَتَلَقّىٰ آدَمُ مِن رَبِّهِ كَلِماتٍ فَتابَ عَلَيهِ ۚ إِنَّهُ هُوَ التَّوّابُ الرَّحيمُ
2|38|قُلنَا اهبِطوا مِنها جَميعًا ۖ فَإِمّا يَأتِيَنَّكُم مِنّي هُدًى فَمَن تَبِعَ هُدايَ فَلا خَوفٌ عَلَيهِم وَلا هُم يَحزَنونَ
2|39|وَالَّذينَ كَفَروا وَكَذَّبوا بِآياتِنا أُولـٰئِكَ أَصحابُ النّارِ ۖ هُم فيها خالِدونَ
2|40|يا بَني إِسرائيلَ اذكُروا نِعمَتِيَ الَّتي أَنعَمتُ عَلَيكُم وَأَوفوا بِعَهدي أوفِ بِعَهدِكُم وَإِيّايَ فَارهَبونِ
2|41|وَآمِنوا بِما أَنزَلتُ مُصَدِّقًا لِما مَعَكُم وَلا تَكونوا أَوَّلَ كافِرٍ بِهِ ۖ وَلا تَشتَروا بِآياتي ثَمَنًا قَليلًا وَإِيّايَ فَاتَّقونِ
2|42|وَلا تَلبِسُوا الحَقَّ بِالباطِلِ وَتَكتُمُوا الحَقَّ وَأَنتُم تَعلَمونَ
2|43|وَأَقيمُوا الصَّلاةَ وَآتُوا الزَّكاةَ وَاركَعوا مَعَ الرّاكِعينَ
2|44|۞ أَتَأمُرونَ النّاسَ بِالبِرِّ وَتَنسَونَ أَنفُسَكُم وَأَنتُم تَتلونَ الكِتابَ ۚ أَفَلا تَعقِلونَ
2|45|وَاستَعينوا بِالصَّبرِ وَالصَّلاةِ ۚ وَإِنَّها لَكَبيرَةٌ إِلّا عَلَى الخاشِعينَ
2|46|الَّذينَ يَظُنّونَ أَنَّهُم مُلاقو رَبِّهِم وَأَنَّهُم إِلَيهِ راجِعونَ
2|47|يا بَني إِسرائيلَ اذكُروا نِعمَتِيَ الَّتي أَنعَمتُ عَلَيكُم وَأَنّي فَضَّلتُكُم عَلَى العالَمينَ
2|48|وَاتَّقوا يَومًا لا تَجزي نَفسٌ عَن نَفسٍ شَيئًا وَلا يُقبَلُ مِنها شَفاعَةٌ وَلا يُؤخَذُ مِنها عَدلٌ وَلا هُم يُنصَرونَ
2|49|وَإِذ نَجَّيناكُم مِن آلِ فِرعَونَ يَسومونَكُم سوءَ العَذابِ يُذَبِّحونَ أَبناءَكُم وَيَستَحيونَ نِساءَكُم ۚ وَفي ذٰلِكُم بَلاءٌ مِن رَبِّكُم عَظيمٌ
2|50|وَإِذ فَرَقنا بِكُمُ البَحرَ فَأَنجَيناكُم وَأَغرَقنا آلَ فِرعَونَ وَأَنتُم تَنظُرونَ
2|51|وَإِذ واعَدنا موسىٰ أَربَعينَ لَيلَةً ثُمَّ اتَّخَذتُمُ العِجلَ مِن بَعدِهِ وَأَنتُم ظالِمونَ
2|52|ثُمَّ عَفَونا عَنكُم مِن بَعدِ ذٰلِكَ لَعَلَّكُم تَشكُرونَ
2|53|وَإِذ آتَينا موسَى الكِتابَ وَالفُرقانَ لَعَلَّكُم تَهتَدونَ
```

## Last 40 Lines

```
113|2|مِن شَرِّ ما خَلَقَ
113|3|وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ
113|4|وَمِن شَرِّ النَّفّاثاتِ فِي العُقَدِ
113|5|وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ
114|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ
114|2|مَلِكِ النّاسِ
114|3|إِلـٰهِ النّاسِ
114|4|مِن شَرِّ الوَسواسِ الخَنّاسِ
114|5|الَّذي يُوَسوِسُ في صُدورِ النّاسِ
114|6|مِنَ الجِنَّةِ وَالنّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.gitgub.io/qn/updates/
#
#====================================================================
```

---

# 21. text-file-with-aya-numbers/quran-simple-plain.txt

## Metadata

- File Name: `quran-simple-plain.txt`
- Relative Path: `text-file-with-aya-numbers/quran-simple-plain.txt`
- File Type: `Plain Text`
- Size: `1.30 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `e4d0ef06a1540a5d799190e7e714838293619a142e4300e846dc70882a5254d4`

## Sample Structure

```text
1|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
```

## First 40 Lines

```
1|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
1|2|الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ
1|3|الرَّحْمَـٰنِ الرَّحِيمِ
1|4|مَالِكِ يَوْمِ الدِّينِ
1|5|إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
1|6|اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ
1|7|صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ
2|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ الم
2|2|ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِلْمُتَّقِينَ
2|3|الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنْفِقُونَ
2|4|وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنْزِلَ إِلَيْكَ وَمَا أُنْزِلَ مِنْ قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ
2|5|أُولَـٰئِكَ عَلَىٰ هُدًى مِنْ رَبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ
2|6|إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنْذَرْتَهُمْ أَمْ لَمْ تُنْذِرْهُمْ لَا يُؤْمِنُونَ
2|7|خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ
2|8|وَمِنَ النَّاسِ مَنْ يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُمْ بِمُؤْمِنِينَ
2|9|يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنْفُسَهُمْ وَمَا يَشْعُرُونَ
2|10|فِي قُلُوبِهِمْ مَرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ
2|11|وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّمَا نَحْنُ مُصْلِحُونَ
2|12|أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِنْ لَا يَشْعُرُونَ
2|13|وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِنْ لَا يَعْلَمُونَ
2|14|وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ
2|15|اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ
2|16|أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَتْ تِجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ
2|17|مَثَلُهُمْ كَمَثَلِ الَّذِي اسْتَوْقَدَ نَارًا فَلَمَّا أَضَاءَتْ مَا حَوْلَهُ ذَهَبَ اللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِي ظُلُمَاتٍ لَا يُبْصِرُونَ
2|18|صُمٌّ بُكْمٌ عُمْيٌ فَهُمْ لَا يَرْجِعُونَ
2|19|أَوْ كَصَيِّبٍ مِنَ السَّمَاءِ فِيهِ ظُلُمَاتٌ وَرَعْدٌ وَبَرْقٌ يَجْعَلُونَ أَصَابِعَهُمْ فِي آذَانِهِمْ مِنَ الصَّوَاعِقِ حَذَرَ الْمَوْتِ ۚ وَاللَّهُ مُحِيطٌ بِالْكَافِرِينَ
2|20|يَكَادُ الْبَرْقُ يَخْطَفُ أَبْصَارَهُمْ ۖ كُلَّمَا أَضَاءَ لَهُمْ مَشَوْا فِيهِ وَإِذَا أَظْلَمَ عَلَيْهِمْ قَامُوا ۚ وَلَوْ شَاءَ اللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَارِهِمْ ۚ إِنَّ اللَّهَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ
2|21|يَا أَيُّهَا النَّاسُ اعْبُدُوا رَبَّكُمُ الَّذِي خَلَقَكُمْ وَالَّذِينَ مِنْ قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
2|22|الَّذِي جَعَلَ لَكُمُ الْأَرْضَ فِرَاشًا وَالسَّمَاءَ بِنَاءً وَأَنْزَلَ مِنَ السَّمَاءِ مَاءً فَأَخْرَجَ بِهِ مِنَ الثَّمَرَاتِ رِزْقًا لَكُمْ ۖ فَلَا تَجْعَلُوا لِلَّهِ أَنْدَادًا وَأَنْتُمْ تَعْلَمُونَ
2|23|وَإِنْ كُنْتُمْ فِي رَيْبٍ مِمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا بِسُورَةٍ مِنْ مِثْلِهِ وَادْعُوا شُهَدَاءَكُمْ مِنْ دُونِ اللَّهِ إِنْ كُنْتُمْ صَادِقِينَ
2|24|فَإِنْ لَمْ تَفْعَلُوا وَلَنْ تَفْعَلُوا فَاتَّقُوا النَّارَ الَّتِي وَقُودُهَا النَّاسُ وَالْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَافِرِينَ
2|25|وَبَشِّرِ الَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ أَنَّ لَهُمْ جَنَّاتٍ تَجْرِي مِنْ تَحْتِهَا الْأَنْهَارُ ۖ كُلَّمَا رُزِقُوا مِنْهَا مِنْ ثَمَرَةٍ رِزْقًا ۙ قَالُوا هَـٰذَا الَّذِي رُزِقْنَا مِنْ قَبْلُ ۖ وَأُتُوا بِهِ مُتَشَابِهًا ۖ وَلَهُمْ فِيهَا أَزْوَاجٌ مُطَهَّرَةٌ ۖ وَهُمْ فِيهَا خَالِدُونَ
2|26|۞ إِنَّ اللَّهَ لَا يَسْتَحْيِي أَنْ يَضْرِبَ مَثَلًا مَا بَعُوضَةً فَمَا فَوْقَهَا ۚ فَأَمَّا الَّذِينَ آمَنُوا فَيَعْلَمُونَ أَنَّهُ الْحَقُّ مِنْ رَبِّهِمْ ۖ وَأَمَّا الَّذِينَ كَفَرُوا فَيَقُولُونَ مَاذَا أَرَادَ اللَّهُ بِهَـٰذَا مَثَلًا ۘ يُضِلُّ بِهِ كَثِيرًا وَيَهْدِي بِهِ كَثِيرًا ۚ وَمَا يُضِلُّ بِهِ إِلَّا الْفَاسِقِينَ
2|27|الَّذِينَ يَنْقُضُونَ عَهْدَ اللَّهِ مِنْ بَعْدِ مِيثَاقِهِ وَيَقْطَعُونَ مَا أَمَرَ اللَّهُ بِهِ أَنْ يُوصَلَ وَيُفْسِدُونَ فِي الْأَرْضِ ۚ أُولَـٰئِكَ هُمُ الْخَاسِرُونَ
2|28|كَيْفَ تَكْفُرُونَ بِاللَّهِ وَكُنْتُمْ أَمْوَاتًا فَأَحْيَاكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
2|29|هُوَ الَّذِي خَلَقَ لَكُمْ مَا فِي الْأَرْضِ جَمِيعًا ثُمَّ اسْتَوَىٰ إِلَى السَّمَاءِ فَسَوَّاهُنَّ سَبْعَ سَمَاوَاتٍ ۚ وَهُوَ بِكُلِّ شَيْءٍ عَلِيمٌ
2|30|وَإِذْ قَالَ رَبُّكَ لِلْمَلَائِكَةِ إِنِّي جَاعِلٌ فِي الْأَرْضِ خَلِيفَةً ۖ قَالُوا أَتَجْعَلُ فِيهَا مَنْ يُفْسِدُ فِيهَا وَيَسْفِكُ الدِّمَاءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّي أَعْلَمُ مَا لَا تَعْلَمُونَ
2|31|وَعَلَّمَ آدَمَ الْأَسْمَاءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى الْمَلَائِكَةِ فَقَالَ أَنْبِئُونِي بِأَسْمَاءِ هَـٰؤُلَاءِ إِنْ كُنْتُمْ صَادِقِينَ
2|32|قَالُوا سُبْحَانَكَ لَا عِلْمَ لَنَا إِلَّا مَا عَلَّمْتَنَا ۖ إِنَّكَ أَنْتَ الْعَلِيمُ الْحَكِيمُ
2|33|قَالَ يَا آدَمُ أَنْبِئْهُمْ بِأَسْمَائِهِمْ ۖ فَلَمَّا أَنْبَأَهُمْ بِأَسْمَائِهِمْ قَالَ أَلَمْ أَقُلْ لَكُمْ إِنِّي أَعْلَمُ غَيْبَ السَّمَاوَاتِ وَالْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنْتُمْ تَكْتُمُونَ
2|34|وَإِذْ قُلْنَا لِلْمَلَائِكَةِ اسْجُدُوا لِآدَمَ فَسَجَدُوا إِلَّا إِبْلِيسَ أَبَىٰ وَاسْتَكْبَرَ وَكَانَ مِنَ الْكَافِرِينَ
2|35|وَقُلْنَا يَا آدَمُ اسْكُنْ أَنْتَ وَزَوْجُكَ الْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ الشَّجَرَةَ فَتَكُونَا مِنَ الظَّالِمِينَ
2|36|فَأَزَلَّهُمَا الشَّيْطَانُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا اهْبِطُوا بَعْضُكُمْ لِبَعْضٍ عَدُوٌّ ۖ وَلَكُمْ فِي الْأَرْضِ مُسْتَقَرٌّ وَمَتَاعٌ إِلَىٰ حِينٍ
2|37|فَتَلَقَّىٰ آدَمُ مِنْ رَبِّهِ كَلِمَاتٍ فَتَابَ عَلَيْهِ ۚ إِنَّهُ هُوَ التَّوَّابُ الرَّحِيمُ
2|38|قُلْنَا اهْبِطُوا مِنْهَا جَمِيعًا ۖ فَإِمَّا يَأْتِيَنَّكُمْ مِنِّي هُدًى فَمَنْ تَبِعَ هُدَايَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
2|39|وَالَّذِينَ كَفَرُوا وَكَذَّبُوا بِآيَاتِنَا أُولَـٰئِكَ أَصْحَابُ النَّارِ ۖ هُمْ فِيهَا خَالِدُونَ
2|40|يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا بِعَهْدِي أُوفِ بِعَهْدِكُمْ وَإِيَّايَ فَارْهَبُونِ
2|41|وَآمِنُوا بِمَا أَنْزَلْتُ مُصَدِّقًا لِمَا مَعَكُمْ وَلَا تَكُونُوا أَوَّلَ كَافِرٍ بِهِ ۖ وَلَا تَشْتَرُوا بِآيَاتِي ثَمَنًا قَلِيلًا وَإِيَّايَ فَاتَّقُونِ
2|42|وَلَا تَلْبِسُوا الْحَقَّ بِالْبَاطِلِ وَتَكْتُمُوا الْحَقَّ وَأَنْتُمْ تَعْلَمُونَ
2|43|وَأَقِيمُوا الصَّلَاةَ وَآتُوا الزَّكَاةَ وَارْكَعُوا مَعَ الرَّاكِعِينَ
2|44|۞ أَتَأْمُرُونَ النَّاسَ بِالْبِرِّ وَتَنْسَوْنَ أَنْفُسَكُمْ وَأَنْتُمْ تَتْلُونَ الْكِتَابَ ۚ أَفَلَا تَعْقِلُونَ
2|45|وَاسْتَعِينُوا بِالصَّبْرِ وَالصَّلَاةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى الْخَاشِعِينَ
2|46|الَّذِينَ يَظُنُّونَ أَنَّهُمْ مُلَاقُو رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَاجِعُونَ
2|47|يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَنِّي فَضَّلْتُكُمْ عَلَى الْعَالَمِينَ
2|48|وَاتَّقُوا يَوْمًا لَا تَجْزِي نَفْسٌ عَنْ نَفْسٍ شَيْئًا وَلَا يُقْبَلُ مِنْهَا شَفَاعَةٌ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌ وَلَا هُمْ يُنْصَرُونَ
2|49|وَإِذْ نَجَّيْنَاكُمْ مِنْ آلِ فِرْعَوْنَ يَسُومُونَكُمْ سُوءَ الْعَذَابِ يُذَبِّحُونَ أَبْنَاءَكُمْ وَيَسْتَحْيُونَ نِسَاءَكُمْ ۚ وَفِي ذَٰلِكُمْ بَلَاءٌ مِنْ رَبِّكُمْ عَظِيمٌ
2|50|وَإِذْ فَرَقْنَا بِكُمُ الْبَحْرَ فَأَنْجَيْنَاكُمْ وَأَغْرَقْنَا آلَ فِرْعَوْنَ وَأَنْتُمْ تَنْظُرُونَ
2|51|وَإِذْ وَاعَدْنَا مُوسَىٰ أَرْبَعِينَ لَيْلَةً ثُمَّ اتَّخَذْتُمُ الْعِجْلَ مِنْ بَعْدِهِ وَأَنْتُمْ ظَالِمُونَ
2|52|ثُمَّ عَفَوْنَا عَنْكُمْ مِنْ بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
2|53|وَإِذْ آتَيْنَا مُوسَى الْكِتَابَ وَالْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
113|2|مِنْ شَرِّ مَا خَلَقَ
113|3|وَمِنْ شَرِّ غَاسِقٍ إِذَا وَقَبَ
113|4|وَمِنْ شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ
113|5|وَمِنْ شَرِّ حَاسِدٍ إِذَا حَسَدَ
114|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ
114|2|مَلِكِ النَّاسِ
114|3|إِلَـٰهِ النَّاسِ
114|4|مِنْ شَرِّ الْوَسْوَاسِ الْخَنَّاسِ
114|5|الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ
114|6|مِنَ الْجِنَّةِ وَالنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple Plain, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 22. text-file-with-aya-numbers/quran-simple.txt

## Metadata

- File Name: `quran-simple.txt`
- Relative Path: `text-file-with-aya-numbers/quran-simple.txt`
- File Type: `Plain Text`
- Size: `1.29 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `3b2a3825b8fabae82008b0a451c64787bfdf83a4e22a47dd61080074a02345c8`

## Sample Structure

```text
1|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
```

## First 40 Lines

```
1|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ
1|2|الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ
1|3|الرَّحْمَـٰنِ الرَّحِيمِ
1|4|مَالِكِ يَوْمِ الدِّينِ
1|5|إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
1|6|اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ
1|7|صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ
2|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ الم
2|2|ذَٰلِكَ الْكِتَابُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًى لِّلْمُتَّقِينَ
2|3|الَّذِينَ يُؤْمِنُونَ بِالْغَيْبِ وَيُقِيمُونَ الصَّلَاةَ وَمِمَّا رَزَقْنَاهُمْ يُنفِقُونَ
2|4|وَالَّذِينَ يُؤْمِنُونَ بِمَا أُنزِلَ إِلَيْكَ وَمَا أُنزِلَ مِن قَبْلِكَ وَبِالْآخِرَةِ هُمْ يُوقِنُونَ
2|5|أُولَـٰئِكَ عَلَىٰ هُدًى مِّن رَّبِّهِمْ ۖ وَأُولَـٰئِكَ هُمُ الْمُفْلِحُونَ
2|6|إِنَّ الَّذِينَ كَفَرُوا سَوَاءٌ عَلَيْهِمْ أَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ
2|7|خَتَمَ اللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰ أَبْصَارِهِمْ غِشَاوَةٌ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌ
2|8|وَمِنَ النَّاسِ مَن يَقُولُ آمَنَّا بِاللَّهِ وَبِالْيَوْمِ الْآخِرِ وَمَا هُم بِمُؤْمِنِينَ
2|9|يُخَادِعُونَ اللَّهَ وَالَّذِينَ آمَنُوا وَمَا يَخْدَعُونَ إِلَّا أَنفُسَهُمْ وَمَا يَشْعُرُونَ
2|10|فِي قُلُوبِهِم مَّرَضٌ فَزَادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌ بِمَا كَانُوا يَكْذِبُونَ
2|11|وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا فِي الْأَرْضِ قَالُوا إِنَّمَا نَحْنُ مُصْلِحُونَ
2|12|أَلَا إِنَّهُمْ هُمُ الْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ
2|13|وَإِذَا قِيلَ لَهُمْ آمِنُوا كَمَا آمَنَ النَّاسُ قَالُوا أَنُؤْمِنُ كَمَا آمَنَ السُّفَهَاءُ ۗ أَلَا إِنَّهُمْ هُمُ السُّفَهَاءُ وَلَـٰكِن لَّا يَعْلَمُونَ
2|14|وَإِذَا لَقُوا الَّذِينَ آمَنُوا قَالُوا آمَنَّا وَإِذَا خَلَوْا إِلَىٰ شَيَاطِينِهِمْ قَالُوا إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِئُونَ
2|15|اللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِي طُغْيَانِهِمْ يَعْمَهُونَ
2|16|أُولَـٰئِكَ الَّذِينَ اشْتَرَوُا الضَّلَالَةَ بِالْهُدَىٰ فَمَا رَبِحَت تِّجَارَتُهُمْ وَمَا كَانُوا مُهْتَدِينَ
2|17|مَثَلُهُمْ كَمَثَلِ الَّذِي اسْتَوْقَدَ نَارًا فَلَمَّا أَضَاءَتْ مَا حَوْلَهُ ذَهَبَ اللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِي ظُلُمَاتٍ لَّا يُبْصِرُونَ
2|18|صُمٌّ بُكْمٌ عُمْيٌ فَهُمْ لَا يَرْجِعُونَ
2|19|أَوْ كَصَيِّبٍ مِّنَ السَّمَاءِ فِيهِ ظُلُمَاتٌ وَرَعْدٌ وَبَرْقٌ يَجْعَلُونَ أَصَابِعَهُمْ فِي آذَانِهِم مِّنَ الصَّوَاعِقِ حَذَرَ الْمَوْتِ ۚ وَاللَّهُ مُحِيطٌ بِالْكَافِرِينَ
2|20|يَكَادُ الْبَرْقُ يَخْطَفُ أَبْصَارَهُمْ ۖ كُلَّمَا أَضَاءَ لَهُم مَّشَوْا فِيهِ وَإِذَا أَظْلَمَ عَلَيْهِمْ قَامُوا ۚ وَلَوْ شَاءَ اللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَارِهِمْ ۚ إِنَّ اللَّهَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ
2|21|يَا أَيُّهَا النَّاسُ اعْبُدُوا رَبَّكُمُ الَّذِي خَلَقَكُمْ وَالَّذِينَ مِن قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
2|22|الَّذِي جَعَلَ لَكُمُ الْأَرْضَ فِرَاشًا وَالسَّمَاءَ بِنَاءً وَأَنزَلَ مِنَ السَّمَاءِ مَاءً فَأَخْرَجَ بِهِ مِنَ الثَّمَرَاتِ رِزْقًا لَّكُمْ ۖ فَلَا تَجْعَلُوا لِلَّهِ أَندَادًا وَأَنتُمْ تَعْلَمُونَ
2|23|وَإِن كُنتُمْ فِي رَيْبٍ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا بِسُورَةٍ مِّن مِّثْلِهِ وَادْعُوا شُهَدَاءَكُم مِّن دُونِ اللَّهِ إِن كُنتُمْ صَادِقِينَ
2|24|فَإِن لَّمْ تَفْعَلُوا وَلَن تَفْعَلُوا فَاتَّقُوا النَّارَ الَّتِي وَقُودُهَا النَّاسُ وَالْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَافِرِينَ
2|25|وَبَشِّرِ الَّذِينَ آمَنُوا وَعَمِلُوا الصَّالِحَاتِ أَنَّ لَهُمْ جَنَّاتٍ تَجْرِي مِن تَحْتِهَا الْأَنْهَارُ ۖ كُلَّمَا رُزِقُوا مِنْهَا مِن ثَمَرَةٍ رِّزْقًا ۙ قَالُوا هَـٰذَا الَّذِي رُزِقْنَا مِن قَبْلُ ۖ وَأُتُوا بِهِ مُتَشَابِهًا ۖ وَلَهُمْ فِيهَا أَزْوَاجٌ مُّطَهَّرَةٌ ۖ وَهُمْ فِيهَا خَالِدُونَ
2|26|۞ إِنَّ اللَّهَ لَا يَسْتَحْيِي أَن يَضْرِبَ مَثَلًا مَّا بَعُوضَةً فَمَا فَوْقَهَا ۚ فَأَمَّا الَّذِينَ آمَنُوا فَيَعْلَمُونَ أَنَّهُ الْحَقُّ مِن رَّبِّهِمْ ۖ وَأَمَّا الَّذِينَ كَفَرُوا فَيَقُولُونَ مَاذَا أَرَادَ اللَّهُ بِهَـٰذَا مَثَلًا ۘ يُضِلُّ بِهِ كَثِيرًا وَيَهْدِي بِهِ كَثِيرًا ۚ وَمَا يُضِلُّ بِهِ إِلَّا الْفَاسِقِينَ
2|27|الَّذِينَ يَنقُضُونَ عَهْدَ اللَّهِ مِن بَعْدِ مِيثَاقِهِ وَيَقْطَعُونَ مَا أَمَرَ اللَّهُ بِهِ أَن يُوصَلَ وَيُفْسِدُونَ فِي الْأَرْضِ ۚ أُولَـٰئِكَ هُمُ الْخَاسِرُونَ
2|28|كَيْفَ تَكْفُرُونَ بِاللَّهِ وَكُنتُمْ أَمْوَاتًا فَأَحْيَاكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
2|29|هُوَ الَّذِي خَلَقَ لَكُم مَّا فِي الْأَرْضِ جَمِيعًا ثُمَّ اسْتَوَىٰ إِلَى السَّمَاءِ فَسَوَّاهُنَّ سَبْعَ سَمَاوَاتٍ ۚ وَهُوَ بِكُلِّ شَيْءٍ عَلِيمٌ
2|30|وَإِذْ قَالَ رَبُّكَ لِلْمَلَائِكَةِ إِنِّي جَاعِلٌ فِي الْأَرْضِ خَلِيفَةً ۖ قَالُوا أَتَجْعَلُ فِيهَا مَن يُفْسِدُ فِيهَا وَيَسْفِكُ الدِّمَاءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّي أَعْلَمُ مَا لَا تَعْلَمُونَ
2|31|وَعَلَّمَ آدَمَ الْأَسْمَاءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى الْمَلَائِكَةِ فَقَالَ أَنبِئُونِي بِأَسْمَاءِ هَـٰؤُلَاءِ إِن كُنتُمْ صَادِقِينَ
2|32|قَالُوا سُبْحَانَكَ لَا عِلْمَ لَنَا إِلَّا مَا عَلَّمْتَنَا ۖ إِنَّكَ أَنتَ الْعَلِيمُ الْحَكِيمُ
2|33|قَالَ يَا آدَمُ أَنبِئْهُم بِأَسْمَائِهِمْ ۖ فَلَمَّا أَنبَأَهُم بِأَسْمَائِهِمْ قَالَ أَلَمْ أَقُل لَّكُمْ إِنِّي أَعْلَمُ غَيْبَ السَّمَاوَاتِ وَالْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنتُمْ تَكْتُمُونَ
2|34|وَإِذْ قُلْنَا لِلْمَلَائِكَةِ اسْجُدُوا لِآدَمَ فَسَجَدُوا إِلَّا إِبْلِيسَ أَبَىٰ وَاسْتَكْبَرَ وَكَانَ مِنَ الْكَافِرِينَ
2|35|وَقُلْنَا يَا آدَمُ اسْكُنْ أَنتَ وَزَوْجُكَ الْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ الشَّجَرَةَ فَتَكُونَا مِنَ الظَّالِمِينَ
2|36|فَأَزَلَّهُمَا الشَّيْطَانُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا اهْبِطُوا بَعْضُكُمْ لِبَعْضٍ عَدُوٌّ ۖ وَلَكُمْ فِي الْأَرْضِ مُسْتَقَرٌّ وَمَتَاعٌ إِلَىٰ حِينٍ
2|37|فَتَلَقَّىٰ آدَمُ مِن رَّبِّهِ كَلِمَاتٍ فَتَابَ عَلَيْهِ ۚ إِنَّهُ هُوَ التَّوَّابُ الرَّحِيمُ
2|38|قُلْنَا اهْبِطُوا مِنْهَا جَمِيعًا ۖ فَإِمَّا يَأْتِيَنَّكُم مِّنِّي هُدًى فَمَن تَبِعَ هُدَايَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
2|39|وَالَّذِينَ كَفَرُوا وَكَذَّبُوا بِآيَاتِنَا أُولَـٰئِكَ أَصْحَابُ النَّارِ ۖ هُمْ فِيهَا خَالِدُونَ
2|40|يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا بِعَهْدِي أُوفِ بِعَهْدِكُمْ وَإِيَّايَ فَارْهَبُونِ
2|41|وَآمِنُوا بِمَا أَنزَلْتُ مُصَدِّقًا لِّمَا مَعَكُمْ وَلَا تَكُونُوا أَوَّلَ كَافِرٍ بِهِ ۖ وَلَا تَشْتَرُوا بِآيَاتِي ثَمَنًا قَلِيلًا وَإِيَّايَ فَاتَّقُونِ
2|42|وَلَا تَلْبِسُوا الْحَقَّ بِالْبَاطِلِ وَتَكْتُمُوا الْحَقَّ وَأَنتُمْ تَعْلَمُونَ
2|43|وَأَقِيمُوا الصَّلَاةَ وَآتُوا الزَّكَاةَ وَارْكَعُوا مَعَ الرَّاكِعِينَ
2|44|۞ أَتَأْمُرُونَ النَّاسَ بِالْبِرِّ وَتَنسَوْنَ أَنفُسَكُمْ وَأَنتُمْ تَتْلُونَ الْكِتَابَ ۚ أَفَلَا تَعْقِلُونَ
2|45|وَاسْتَعِينُوا بِالصَّبْرِ وَالصَّلَاةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى الْخَاشِعِينَ
2|46|الَّذِينَ يَظُنُّونَ أَنَّهُم مُّلَاقُو رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَاجِعُونَ
2|47|يَا بَنِي إِسْرَائِيلَ اذْكُرُوا نِعْمَتِيَ الَّتِي أَنْعَمْتُ عَلَيْكُمْ وَأَنِّي فَضَّلْتُكُمْ عَلَى الْعَالَمِينَ
2|48|وَاتَّقُوا يَوْمًا لَّا تَجْزِي نَفْسٌ عَن نَّفْسٍ شَيْئًا وَلَا يُقْبَلُ مِنْهَا شَفَاعَةٌ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌ وَلَا هُمْ يُنصَرُونَ
2|49|وَإِذْ نَجَّيْنَاكُم مِّنْ آلِ فِرْعَوْنَ يَسُومُونَكُمْ سُوءَ الْعَذَابِ يُذَبِّحُونَ أَبْنَاءَكُمْ وَيَسْتَحْيُونَ نِسَاءَكُمْ ۚ وَفِي ذَٰلِكُم بَلَاءٌ مِّن رَّبِّكُمْ عَظِيمٌ
2|50|وَإِذْ فَرَقْنَا بِكُمُ الْبَحْرَ فَأَنجَيْنَاكُمْ وَأَغْرَقْنَا آلَ فِرْعَوْنَ وَأَنتُمْ تَنظُرُونَ
2|51|وَإِذْ وَاعَدْنَا مُوسَىٰ أَرْبَعِينَ لَيْلَةً ثُمَّ اتَّخَذْتُمُ الْعِجْلَ مِن بَعْدِهِ وَأَنتُمْ ظَالِمُونَ
2|52|ثُمَّ عَفَوْنَا عَنكُم مِّن بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
2|53|وَإِذْ آتَيْنَا مُوسَى الْكِتَابَ وَالْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
113|2|مِن شَرِّ مَا خَلَقَ
113|3|وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ
113|4|وَمِن شَرِّ النَّفَّاثَاتِ فِي الْعُقَدِ
113|5|وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ
114|1|بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ النَّاسِ
114|2|مَلِكِ النَّاسِ
114|3|إِلَـٰهِ النَّاسِ
114|4|مِن شَرِّ الْوَسْوَاسِ الْخَنَّاسِ
114|5|الَّذِي يُوَسْوِسُ فِي صُدُورِ النَّاسِ
114|6|مِنَ الْجِنَّةِ وَالنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Simple, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 23. text-file-with-aya-numbers/quran-uthmani-minimal.txt

## Metadata

- File Name: `quran-uthmani-minimal.txt`
- Relative Path: `text-file-with-aya-numbers/quran-uthmani-minimal.txt`
- File Type: `Plain Text`
- Size: `1.14 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `539a6bd88f3ed4fe10ad1aa006c9242afc76ecf3879ad953e65f9c9a2b583634`

## Sample Structure

```text
1|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
```

## First 40 Lines

```
1|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ
1|2|الحَمدُ لِلَّهِ رَبِّ العـٰلَمينَ
1|3|الرَّحمـٰنِ الرَّحيمِ
1|4|مـٰلِكِ يَومِ الدّينِ
1|5|إِيّاكَ نَعبُدُ وَإِيّاكَ نَستَعينُ
1|6|اهدِنَا الصِّرٰطَ المُستَقيمَ
1|7|صِرٰطَ الَّذينَ أَنعَمتَ عَلَيهِم غَيرِ المَغضوبِ عَلَيهِم وَلَا الضّالّينَ
2|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ الم
2|2|ذٰلِكَ الكِتـٰبُ لا رَيبَ ۛ فيهِ ۛ هُدًى لِلمُتَّقينَ
2|3|الَّذينَ يُؤمِنونَ بِالغَيبِ وَيُقيمونَ الصَّلوٰةَ وَمِمّا رَزَقنـٰهُم يُنفِقونَ
2|4|وَالَّذينَ يُؤمِنونَ بِما أُنزِلَ إِلَيكَ وَما أُنزِلَ مِن قَبلِكَ وَبِالـٔاخِرَةِ هُم يوقِنونَ
2|5|أُولـٰئِكَ عَلىٰ هُدًى مِن رَبِّهِم ۖ وَأُولـٰئِكَ هُمُ المُفلِحونَ
2|6|إِنَّ الَّذينَ كَفَروا سَواءٌ عَلَيهِم ءَأَنذَرتَهُم أَم لَم تُنذِرهُم لا يُؤمِنونَ
2|7|خَتَمَ اللَّهُ عَلىٰ قُلوبِهِم وَعَلىٰ سَمعِهِم ۖ وَعَلىٰ أَبصـٰرِهِم غِشـٰوَةٌ ۖ وَلَهُم عَذابٌ عَظيمٌ
2|8|وَمِنَ النّاسِ مَن يَقولُ ءامَنّا بِاللَّهِ وَبِاليَومِ الـٔاخِرِ وَما هُم بِمُؤمِنينَ
2|9|يُخـٰدِعونَ اللَّهَ وَالَّذينَ ءامَنوا وَما يَخدَعونَ إِلّا أَنفُسَهُم وَما يَشعُرونَ
2|10|فى قُلوبِهِم مَرَضٌ فَزادَهُمُ اللَّهُ مَرَضًا ۖ وَلَهُم عَذابٌ أَليمٌ بِما كانوا يَكذِبونَ
2|11|وَإِذا قيلَ لَهُم لا تُفسِدوا فِى الأَرضِ قالوا إِنَّما نَحنُ مُصلِحونَ
2|12|أَلا إِنَّهُم هُمُ المُفسِدونَ وَلـٰكِن لا يَشعُرونَ
2|13|وَإِذا قيلَ لَهُم ءامِنوا كَما ءامَنَ النّاسُ قالوا أَنُؤمِنُ كَما ءامَنَ السُّفَهاءُ ۗ أَلا إِنَّهُم هُمُ السُّفَهاءُ وَلـٰكِن لا يَعلَمونَ
2|14|وَإِذا لَقُوا الَّذينَ ءامَنوا قالوا ءامَنّا وَإِذا خَلَوا إِلىٰ شَيـٰطينِهِم قالوا إِنّا مَعَكُم إِنَّما نَحنُ مُستَهزِءونَ
2|15|اللَّهُ يَستَهزِئُ بِهِم وَيَمُدُّهُم فى طُغيـٰنِهِم يَعمَهونَ
2|16|أُولـٰئِكَ الَّذينَ اشتَرَوُا الضَّلـٰلَةَ بِالهُدىٰ فَما رَبِحَت تِجـٰرَتُهُم وَما كانوا مُهتَدينَ
2|17|مَثَلُهُم كَمَثَلِ الَّذِى استَوقَدَ نارًا فَلَمّا أَضاءَت ما حَولَهُ ذَهَبَ اللَّهُ بِنورِهِم وَتَرَكَهُم فى ظُلُمـٰتٍ لا يُبصِرونَ
2|18|صُمٌّ بُكمٌ عُمىٌ فَهُم لا يَرجِعونَ
2|19|أَو كَصَيِّبٍ مِنَ السَّماءِ فيهِ ظُلُمـٰتٌ وَرَعدٌ وَبَرقٌ يَجعَلونَ أَصـٰبِعَهُم فى ءاذانِهِم مِنَ الصَّوٰعِقِ حَذَرَ المَوتِ ۚ وَاللَّهُ مُحيطٌ بِالكـٰفِرينَ
2|20|يَكادُ البَرقُ يَخطَفُ أَبصـٰرَهُم ۖ كُلَّما أَضاءَ لَهُم مَشَوا فيهِ وَإِذا أَظلَمَ عَلَيهِم قاموا ۚ وَلَو شاءَ اللَّهُ لَذَهَبَ بِسَمعِهِم وَأَبصـٰرِهِم ۚ إِنَّ اللَّهَ عَلىٰ كُلِّ شَىءٍ قَديرٌ
2|21|يـٰأَيُّهَا النّاسُ اعبُدوا رَبَّكُمُ الَّذى خَلَقَكُم وَالَّذينَ مِن قَبلِكُم لَعَلَّكُم تَتَّقونَ
2|22|الَّذى جَعَلَ لَكُمُ الأَرضَ فِرٰشًا وَالسَّماءَ بِناءً وَأَنزَلَ مِنَ السَّماءِ ماءً فَأَخرَجَ بِهِ مِنَ الثَّمَرٰتِ رِزقًا لَكُم ۖ فَلا تَجعَلوا لِلَّهِ أَندادًا وَأَنتُم تَعلَمونَ
2|23|وَإِن كُنتُم فى رَيبٍ مِمّا نَزَّلنا عَلىٰ عَبدِنا فَأتوا بِسورَةٍ مِن مِثلِهِ وَادعوا شُهَداءَكُم مِن دونِ اللَّهِ إِن كُنتُم صـٰدِقينَ
2|24|فَإِن لَم تَفعَلوا وَلَن تَفعَلوا فَاتَّقُوا النّارَ الَّتى وَقودُهَا النّاسُ وَالحِجارَةُ ۖ أُعِدَّت لِلكـٰفِرينَ
2|25|وَبَشِّرِ الَّذينَ ءامَنوا وَعَمِلُوا الصّـٰلِحـٰتِ أَنَّ لَهُم جَنّـٰتٍ تَجرى مِن تَحتِهَا الأَنهـٰرُ ۖ كُلَّما رُزِقوا مِنها مِن ثَمَرَةٍ رِزقًا ۙ قالوا هـٰذَا الَّذى رُزِقنا مِن قَبلُ ۖ وَأُتوا بِهِ مُتَشـٰبِهًا ۖ وَلَهُم فيها أَزوٰجٌ مُطَهَّرَةٌ ۖ وَهُم فيها خـٰلِدونَ
2|26|۞ إِنَّ اللَّهَ لا يَستَحيۦ أَن يَضرِبَ مَثَلًا ما بَعوضَةً فَما فَوقَها ۚ فَأَمَّا الَّذينَ ءامَنوا فَيَعلَمونَ أَنَّهُ الحَقُّ مِن رَبِّهِم ۖ وَأَمَّا الَّذينَ كَفَروا فَيَقولونَ ماذا أَرادَ اللَّهُ بِهـٰذا مَثَلًا ۘ يُضِلُّ بِهِ كَثيرًا وَيَهدى بِهِ كَثيرًا ۚ وَما يُضِلُّ بِهِ إِلَّا الفـٰسِقينَ
2|27|الَّذينَ يَنقُضونَ عَهدَ اللَّهِ مِن بَعدِ ميثـٰقِهِ وَيَقطَعونَ ما أَمَرَ اللَّهُ بِهِ أَن يوصَلَ وَيُفسِدونَ فِى الأَرضِ ۚ أُولـٰئِكَ هُمُ الخـٰسِرونَ
2|28|كَيفَ تَكفُرونَ بِاللَّهِ وَكُنتُم أَموٰتًا فَأَحيـٰكُم ۖ ثُمَّ يُميتُكُم ثُمَّ يُحييكُم ثُمَّ إِلَيهِ تُرجَعونَ
2|29|هُوَ الَّذى خَلَقَ لَكُم ما فِى الأَرضِ جَميعًا ثُمَّ استَوىٰ إِلَى السَّماءِ فَسَوّىٰهُنَّ سَبعَ سَمـٰوٰتٍ ۚ وَهُوَ بِكُلِّ شَىءٍ عَليمٌ
2|30|وَإِذ قالَ رَبُّكَ لِلمَلـٰئِكَةِ إِنّى جاعِلٌ فِى الأَرضِ خَليفَةً ۖ قالوا أَتَجعَلُ فيها مَن يُفسِدُ فيها وَيَسفِكُ الدِّماءَ وَنَحنُ نُسَبِّحُ بِحَمدِكَ وَنُقَدِّسُ لَكَ ۖ قالَ إِنّى أَعلَمُ ما لا تَعلَمونَ
2|31|وَعَلَّمَ ءادَمَ الأَسماءَ كُلَّها ثُمَّ عَرَضَهُم عَلَى المَلـٰئِكَةِ فَقالَ أَنبِـٔونى بِأَسماءِ هـٰؤُلاءِ إِن كُنتُم صـٰدِقينَ
2|32|قالوا سُبحـٰنَكَ لا عِلمَ لَنا إِلّا ما عَلَّمتَنا ۖ إِنَّكَ أَنتَ العَليمُ الحَكيمُ
2|33|قالَ يـٰـٔادَمُ أَنبِئهُم بِأَسمائِهِم ۖ فَلَمّا أَنبَأَهُم بِأَسمائِهِم قالَ أَلَم أَقُل لَكُم إِنّى أَعلَمُ غَيبَ السَّمـٰوٰتِ وَالأَرضِ وَأَعلَمُ ما تُبدونَ وَما كُنتُم تَكتُمونَ
2|34|وَإِذ قُلنا لِلمَلـٰئِكَةِ اسجُدوا لِـٔادَمَ فَسَجَدوا إِلّا إِبليسَ أَبىٰ وَاستَكبَرَ وَكانَ مِنَ الكـٰفِرينَ
2|35|وَقُلنا يـٰـٔادَمُ اسكُن أَنتَ وَزَوجُكَ الجَنَّةَ وَكُلا مِنها رَغَدًا حَيثُ شِئتُما وَلا تَقرَبا هـٰذِهِ الشَّجَرَةَ فَتَكونا مِنَ الظّـٰلِمينَ
2|36|فَأَزَلَّهُمَا الشَّيطـٰنُ عَنها فَأَخرَجَهُما مِمّا كانا فيهِ ۖ وَقُلنَا اهبِطوا بَعضُكُم لِبَعضٍ عَدُوٌّ ۖ وَلَكُم فِى الأَرضِ مُستَقَرٌّ وَمَتـٰعٌ إِلىٰ حينٍ
2|37|فَتَلَقّىٰ ءادَمُ مِن رَبِّهِ كَلِمـٰتٍ فَتابَ عَلَيهِ ۚ إِنَّهُ هُوَ التَّوّابُ الرَّحيمُ
2|38|قُلنَا اهبِطوا مِنها جَميعًا ۖ فَإِمّا يَأتِيَنَّكُم مِنّى هُدًى فَمَن تَبِعَ هُداىَ فَلا خَوفٌ عَلَيهِم وَلا هُم يَحزَنونَ
2|39|وَالَّذينَ كَفَروا وَكَذَّبوا بِـٔايـٰتِنا أُولـٰئِكَ أَصحـٰبُ النّارِ ۖ هُم فيها خـٰلِدونَ
2|40|يـٰبَنى إِسرٰءيلَ اذكُروا نِعمَتِىَ الَّتى أَنعَمتُ عَلَيكُم وَأَوفوا بِعَهدى أوفِ بِعَهدِكُم وَإِيّـٰىَ فَارهَبونِ
2|41|وَءامِنوا بِما أَنزَلتُ مُصَدِّقًا لِما مَعَكُم وَلا تَكونوا أَوَّلَ كافِرٍ بِهِ ۖ وَلا تَشتَروا بِـٔايـٰتى ثَمَنًا قَليلًا وَإِيّـٰىَ فَاتَّقونِ
2|42|وَلا تَلبِسُوا الحَقَّ بِالبـٰطِلِ وَتَكتُمُوا الحَقَّ وَأَنتُم تَعلَمونَ
2|43|وَأَقيمُوا الصَّلوٰةَ وَءاتُوا الزَّكوٰةَ وَاركَعوا مَعَ الرّٰكِعينَ
2|44|۞ أَتَأمُرونَ النّاسَ بِالبِرِّ وَتَنسَونَ أَنفُسَكُم وَأَنتُم تَتلونَ الكِتـٰبَ ۚ أَفَلا تَعقِلونَ
2|45|وَاستَعينوا بِالصَّبرِ وَالصَّلوٰةِ ۚ وَإِنَّها لَكَبيرَةٌ إِلّا عَلَى الخـٰشِعينَ
2|46|الَّذينَ يَظُنّونَ أَنَّهُم مُلـٰقوا رَبِّهِم وَأَنَّهُم إِلَيهِ رٰجِعونَ
2|47|يـٰبَنى إِسرٰءيلَ اذكُروا نِعمَتِىَ الَّتى أَنعَمتُ عَلَيكُم وَأَنّى فَضَّلتُكُم عَلَى العـٰلَمينَ
2|48|وَاتَّقوا يَومًا لا تَجزى نَفسٌ عَن نَفسٍ شَيـًٔا وَلا يُقبَلُ مِنها شَفـٰعَةٌ وَلا يُؤخَذُ مِنها عَدلٌ وَلا هُم يُنصَرونَ
2|49|وَإِذ نَجَّينـٰكُم مِن ءالِ فِرعَونَ يَسومونَكُم سوءَ العَذابِ يُذَبِّحونَ أَبناءَكُم وَيَستَحيونَ نِساءَكُم ۚ وَفى ذٰلِكُم بَلاءٌ مِن رَبِّكُم عَظيمٌ
2|50|وَإِذ فَرَقنا بِكُمُ البَحرَ فَأَنجَينـٰكُم وَأَغرَقنا ءالَ فِرعَونَ وَأَنتُم تَنظُرونَ
2|51|وَإِذ وٰعَدنا موسىٰ أَربَعينَ لَيلَةً ثُمَّ اتَّخَذتُمُ العِجلَ مِن بَعدِهِ وَأَنتُم ظـٰلِمونَ
2|52|ثُمَّ عَفَونا عَنكُم مِن بَعدِ ذٰلِكَ لَعَلَّكُم تَشكُرونَ
2|53|وَإِذ ءاتَينا موسَى الكِتـٰبَ وَالفُرقانَ لَعَلَّكُم تَهتَدونَ
```

## Last 40 Lines

```
113|2|مِن شَرِّ ما خَلَقَ
113|3|وَمِن شَرِّ غاسِقٍ إِذا وَقَبَ
113|4|وَمِن شَرِّ النَّفّـٰثـٰتِ فِى العُقَدِ
113|5|وَمِن شَرِّ حاسِدٍ إِذا حَسَدَ
114|1|بِسمِ اللَّهِ الرَّحمـٰنِ الرَّحيمِ قُل أَعوذُ بِرَبِّ النّاسِ
114|2|مَلِكِ النّاسِ
114|3|إِلـٰهِ النّاسِ
114|4|مِن شَرِّ الوَسواسِ الخَنّاسِ
114|5|الَّذى يُوَسوِسُ فى صُدورِ النّاسِ
114|6|مِنَ الجِنَّةِ وَالنّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani Minimal, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# 24. text-file-with-aya-numbers/quran-uthmani.txt

## Metadata

- File Name: `quran-uthmani.txt`
- Relative Path: `text-file-with-aya-numbers/quran-uthmani.txt`
- File Type: `Plain Text`
- Size: `1.34 MB`
- Line Count: `6266`
- Encoding: `UTF-8 (assumed)`
- SHA256: `263c6d0fd01ba3b43791fbedf9febeff8f250b18d8b84d96a97d93c54a73d91f`

## Sample Structure

```text
1|1|بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
```

## First 40 Lines

```
1|1|بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
1|2|ٱلْحَمْدُ لِلَّهِ رَبِّ ٱلْعَـٰلَمِينَ
1|3|ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ
1|4|مَـٰلِكِ يَوْمِ ٱلدِّينِ
1|5|إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ
1|6|ٱهْدِنَا ٱلصِّرَٰطَ ٱلْمُسْتَقِيمَ
1|7|صِرَٰطَ ٱلَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ ٱلْمَغْضُوبِ عَلَيْهِمْ وَلَا ٱلضَّآلِّينَ
2|1|بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ الٓمٓ
2|2|ذَٰلِكَ ٱلْكِتَـٰبُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًۭى لِّلْمُتَّقِينَ
2|3|ٱلَّذِينَ يُؤْمِنُونَ بِٱلْغَيْبِ وَيُقِيمُونَ ٱلصَّلَوٰةَ وَمِمَّا رَزَقْنَـٰهُمْ يُنفِقُونَ
2|4|وَٱلَّذِينَ يُؤْمِنُونَ بِمَآ أُنزِلَ إِلَيْكَ وَمَآ أُنزِلَ مِن قَبْلِكَ وَبِٱلْـَٔاخِرَةِ هُمْ يُوقِنُونَ
2|5|أُو۟لَـٰٓئِكَ عَلَىٰ هُدًۭى مِّن رَّبِّهِمْ ۖ وَأُو۟لَـٰٓئِكَ هُمُ ٱلْمُفْلِحُونَ
2|6|إِنَّ ٱلَّذِينَ كَفَرُوا۟ سَوَآءٌ عَلَيْهِمْ ءَأَنذَرْتَهُمْ أَمْ لَمْ تُنذِرْهُمْ لَا يُؤْمِنُونَ
2|7|خَتَمَ ٱللَّهُ عَلَىٰ قُلُوبِهِمْ وَعَلَىٰ سَمْعِهِمْ ۖ وَعَلَىٰٓ أَبْصَـٰرِهِمْ غِشَـٰوَةٌۭ ۖ وَلَهُمْ عَذَابٌ عَظِيمٌۭ
2|8|وَمِنَ ٱلنَّاسِ مَن يَقُولُ ءَامَنَّا بِٱللَّهِ وَبِٱلْيَوْمِ ٱلْـَٔاخِرِ وَمَا هُم بِمُؤْمِنِينَ
2|9|يُخَـٰدِعُونَ ٱللَّهَ وَٱلَّذِينَ ءَامَنُوا۟ وَمَا يَخْدَعُونَ إِلَّآ أَنفُسَهُمْ وَمَا يَشْعُرُونَ
2|10|فِى قُلُوبِهِم مَّرَضٌۭ فَزَادَهُمُ ٱللَّهُ مَرَضًۭا ۖ وَلَهُمْ عَذَابٌ أَلِيمٌۢ بِمَا كَانُوا۟ يَكْذِبُونَ
2|11|وَإِذَا قِيلَ لَهُمْ لَا تُفْسِدُوا۟ فِى ٱلْأَرْضِ قَالُوٓا۟ إِنَّمَا نَحْنُ مُصْلِحُونَ
2|12|أَلَآ إِنَّهُمْ هُمُ ٱلْمُفْسِدُونَ وَلَـٰكِن لَّا يَشْعُرُونَ
2|13|وَإِذَا قِيلَ لَهُمْ ءَامِنُوا۟ كَمَآ ءَامَنَ ٱلنَّاسُ قَالُوٓا۟ أَنُؤْمِنُ كَمَآ ءَامَنَ ٱلسُّفَهَآءُ ۗ أَلَآ إِنَّهُمْ هُمُ ٱلسُّفَهَآءُ وَلَـٰكِن لَّا يَعْلَمُونَ
2|14|وَإِذَا لَقُوا۟ ٱلَّذِينَ ءَامَنُوا۟ قَالُوٓا۟ ءَامَنَّا وَإِذَا خَلَوْا۟ إِلَىٰ شَيَـٰطِينِهِمْ قَالُوٓا۟ إِنَّا مَعَكُمْ إِنَّمَا نَحْنُ مُسْتَهْزِءُونَ
2|15|ٱللَّهُ يَسْتَهْزِئُ بِهِمْ وَيَمُدُّهُمْ فِى طُغْيَـٰنِهِمْ يَعْمَهُونَ
2|16|أُو۟لَـٰٓئِكَ ٱلَّذِينَ ٱشْتَرَوُا۟ ٱلضَّلَـٰلَةَ بِٱلْهُدَىٰ فَمَا رَبِحَت تِّجَـٰرَتُهُمْ وَمَا كَانُوا۟ مُهْتَدِينَ
2|17|مَثَلُهُمْ كَمَثَلِ ٱلَّذِى ٱسْتَوْقَدَ نَارًۭا فَلَمَّآ أَضَآءَتْ مَا حَوْلَهُۥ ذَهَبَ ٱللَّهُ بِنُورِهِمْ وَتَرَكَهُمْ فِى ظُلُمَـٰتٍۢ لَّا يُبْصِرُونَ
2|18|صُمٌّۢ بُكْمٌ عُمْىٌۭ فَهُمْ لَا يَرْجِعُونَ
2|19|أَوْ كَصَيِّبٍۢ مِّنَ ٱلسَّمَآءِ فِيهِ ظُلُمَـٰتٌۭ وَرَعْدٌۭ وَبَرْقٌۭ يَجْعَلُونَ أَصَـٰبِعَهُمْ فِىٓ ءَاذَانِهِم مِّنَ ٱلصَّوَٰعِقِ حَذَرَ ٱلْمَوْتِ ۚ وَٱللَّهُ مُحِيطٌۢ بِٱلْكَـٰفِرِينَ
2|20|يَكَادُ ٱلْبَرْقُ يَخْطَفُ أَبْصَـٰرَهُمْ ۖ كُلَّمَآ أَضَآءَ لَهُم مَّشَوْا۟ فِيهِ وَإِذَآ أَظْلَمَ عَلَيْهِمْ قَامُوا۟ ۚ وَلَوْ شَآءَ ٱللَّهُ لَذَهَبَ بِسَمْعِهِمْ وَأَبْصَـٰرِهِمْ ۚ إِنَّ ٱللَّهَ عَلَىٰ كُلِّ شَىْءٍۢ قَدِيرٌۭ
2|21|يَـٰٓأَيُّهَا ٱلنَّاسُ ٱعْبُدُوا۟ رَبَّكُمُ ٱلَّذِى خَلَقَكُمْ وَٱلَّذِينَ مِن قَبْلِكُمْ لَعَلَّكُمْ تَتَّقُونَ
2|22|ٱلَّذِى جَعَلَ لَكُمُ ٱلْأَرْضَ فِرَٰشًۭا وَٱلسَّمَآءَ بِنَآءًۭ وَأَنزَلَ مِنَ ٱلسَّمَآءِ مَآءًۭ فَأَخْرَجَ بِهِۦ مِنَ ٱلثَّمَرَٰتِ رِزْقًۭا لَّكُمْ ۖ فَلَا تَجْعَلُوا۟ لِلَّهِ أَندَادًۭا وَأَنتُمْ تَعْلَمُونَ
2|23|وَإِن كُنتُمْ فِى رَيْبٍۢ مِّمَّا نَزَّلْنَا عَلَىٰ عَبْدِنَا فَأْتُوا۟ بِسُورَةٍۢ مِّن مِّثْلِهِۦ وَٱدْعُوا۟ شُهَدَآءَكُم مِّن دُونِ ٱللَّهِ إِن كُنتُمْ صَـٰدِقِينَ
2|24|فَإِن لَّمْ تَفْعَلُوا۟ وَلَن تَفْعَلُوا۟ فَٱتَّقُوا۟ ٱلنَّارَ ٱلَّتِى وَقُودُهَا ٱلنَّاسُ وَٱلْحِجَارَةُ ۖ أُعِدَّتْ لِلْكَـٰفِرِينَ
2|25|وَبَشِّرِ ٱلَّذِينَ ءَامَنُوا۟ وَعَمِلُوا۟ ٱلصَّـٰلِحَـٰتِ أَنَّ لَهُمْ جَنَّـٰتٍۢ تَجْرِى مِن تَحْتِهَا ٱلْأَنْهَـٰرُ ۖ كُلَّمَا رُزِقُوا۟ مِنْهَا مِن ثَمَرَةٍۢ رِّزْقًۭا ۙ قَالُوا۟ هَـٰذَا ٱلَّذِى رُزِقْنَا مِن قَبْلُ ۖ وَأُتُوا۟ بِهِۦ مُتَشَـٰبِهًۭا ۖ وَلَهُمْ فِيهَآ أَزْوَٰجٌۭ مُّطَهَّرَةٌۭ ۖ وَهُمْ فِيهَا خَـٰلِدُونَ
2|26|۞ إِنَّ ٱللَّهَ لَا يَسْتَحْىِۦٓ أَن يَضْرِبَ مَثَلًۭا مَّا بَعُوضَةًۭ فَمَا فَوْقَهَا ۚ فَأَمَّا ٱلَّذِينَ ءَامَنُوا۟ فَيَعْلَمُونَ أَنَّهُ ٱلْحَقُّ مِن رَّبِّهِمْ ۖ وَأَمَّا ٱلَّذِينَ كَفَرُوا۟ فَيَقُولُونَ مَاذَآ أَرَادَ ٱللَّهُ بِهَـٰذَا مَثَلًۭا ۘ يُضِلُّ بِهِۦ كَثِيرًۭا وَيَهْدِى بِهِۦ كَثِيرًۭا ۚ وَمَا يُضِلُّ بِهِۦٓ إِلَّا ٱلْفَـٰسِقِينَ
2|27|ٱلَّذِينَ يَنقُضُونَ عَهْدَ ٱللَّهِ مِنۢ بَعْدِ مِيثَـٰقِهِۦ وَيَقْطَعُونَ مَآ أَمَرَ ٱللَّهُ بِهِۦٓ أَن يُوصَلَ وَيُفْسِدُونَ فِى ٱلْأَرْضِ ۚ أُو۟لَـٰٓئِكَ هُمُ ٱلْخَـٰسِرُونَ
2|28|كَيْفَ تَكْفُرُونَ بِٱللَّهِ وَكُنتُمْ أَمْوَٰتًۭا فَأَحْيَـٰكُمْ ۖ ثُمَّ يُمِيتُكُمْ ثُمَّ يُحْيِيكُمْ ثُمَّ إِلَيْهِ تُرْجَعُونَ
2|29|هُوَ ٱلَّذِى خَلَقَ لَكُم مَّا فِى ٱلْأَرْضِ جَمِيعًۭا ثُمَّ ٱسْتَوَىٰٓ إِلَى ٱلسَّمَآءِ فَسَوَّىٰهُنَّ سَبْعَ سَمَـٰوَٰتٍۢ ۚ وَهُوَ بِكُلِّ شَىْءٍ عَلِيمٌۭ
2|30|وَإِذْ قَالَ رَبُّكَ لِلْمَلَـٰٓئِكَةِ إِنِّى جَاعِلٌۭ فِى ٱلْأَرْضِ خَلِيفَةًۭ ۖ قَالُوٓا۟ أَتَجْعَلُ فِيهَا مَن يُفْسِدُ فِيهَا وَيَسْفِكُ ٱلدِّمَآءَ وَنَحْنُ نُسَبِّحُ بِحَمْدِكَ وَنُقَدِّسُ لَكَ ۖ قَالَ إِنِّىٓ أَعْلَمُ مَا لَا تَعْلَمُونَ
2|31|وَعَلَّمَ ءَادَمَ ٱلْأَسْمَآءَ كُلَّهَا ثُمَّ عَرَضَهُمْ عَلَى ٱلْمَلَـٰٓئِكَةِ فَقَالَ أَنۢبِـُٔونِى بِأَسْمَآءِ هَـٰٓؤُلَآءِ إِن كُنتُمْ صَـٰدِقِينَ
2|32|قَالُوا۟ سُبْحَـٰنَكَ لَا عِلْمَ لَنَآ إِلَّا مَا عَلَّمْتَنَآ ۖ إِنَّكَ أَنتَ ٱلْعَلِيمُ ٱلْحَكِيمُ
2|33|قَالَ يَـٰٓـَٔادَمُ أَنۢبِئْهُم بِأَسْمَآئِهِمْ ۖ فَلَمَّآ أَنۢبَأَهُم بِأَسْمَآئِهِمْ قَالَ أَلَمْ أَقُل لَّكُمْ إِنِّىٓ أَعْلَمُ غَيْبَ ٱلسَّمَـٰوَٰتِ وَٱلْأَرْضِ وَأَعْلَمُ مَا تُبْدُونَ وَمَا كُنتُمْ تَكْتُمُونَ
2|34|وَإِذْ قُلْنَا لِلْمَلَـٰٓئِكَةِ ٱسْجُدُوا۟ لِـَٔادَمَ فَسَجَدُوٓا۟ إِلَّآ إِبْلِيسَ أَبَىٰ وَٱسْتَكْبَرَ وَكَانَ مِنَ ٱلْكَـٰفِرِينَ
2|35|وَقُلْنَا يَـٰٓـَٔادَمُ ٱسْكُنْ أَنتَ وَزَوْجُكَ ٱلْجَنَّةَ وَكُلَا مِنْهَا رَغَدًا حَيْثُ شِئْتُمَا وَلَا تَقْرَبَا هَـٰذِهِ ٱلشَّجَرَةَ فَتَكُونَا مِنَ ٱلظَّـٰلِمِينَ
2|36|فَأَزَلَّهُمَا ٱلشَّيْطَـٰنُ عَنْهَا فَأَخْرَجَهُمَا مِمَّا كَانَا فِيهِ ۖ وَقُلْنَا ٱهْبِطُوا۟ بَعْضُكُمْ لِبَعْضٍ عَدُوٌّۭ ۖ وَلَكُمْ فِى ٱلْأَرْضِ مُسْتَقَرٌّۭ وَمَتَـٰعٌ إِلَىٰ حِينٍۢ
2|37|فَتَلَقَّىٰٓ ءَادَمُ مِن رَّبِّهِۦ كَلِمَـٰتٍۢ فَتَابَ عَلَيْهِ ۚ إِنَّهُۥ هُوَ ٱلتَّوَّابُ ٱلرَّحِيمُ
2|38|قُلْنَا ٱهْبِطُوا۟ مِنْهَا جَمِيعًۭا ۖ فَإِمَّا يَأْتِيَنَّكُم مِّنِّى هُدًۭى فَمَن تَبِعَ هُدَاىَ فَلَا خَوْفٌ عَلَيْهِمْ وَلَا هُمْ يَحْزَنُونَ
2|39|وَٱلَّذِينَ كَفَرُوا۟ وَكَذَّبُوا۟ بِـَٔايَـٰتِنَآ أُو۟لَـٰٓئِكَ أَصْحَـٰبُ ٱلنَّارِ ۖ هُمْ فِيهَا خَـٰلِدُونَ
2|40|يَـٰبَنِىٓ إِسْرَٰٓءِيلَ ٱذْكُرُوا۟ نِعْمَتِىَ ٱلَّتِىٓ أَنْعَمْتُ عَلَيْكُمْ وَأَوْفُوا۟ بِعَهْدِىٓ أُوفِ بِعَهْدِكُمْ وَإِيَّـٰىَ فَٱرْهَبُونِ
2|41|وَءَامِنُوا۟ بِمَآ أَنزَلْتُ مُصَدِّقًۭا لِّمَا مَعَكُمْ وَلَا تَكُونُوٓا۟ أَوَّلَ كَافِرٍۭ بِهِۦ ۖ وَلَا تَشْتَرُوا۟ بِـَٔايَـٰتِى ثَمَنًۭا قَلِيلًۭا وَإِيَّـٰىَ فَٱتَّقُونِ
2|42|وَلَا تَلْبِسُوا۟ ٱلْحَقَّ بِٱلْبَـٰطِلِ وَتَكْتُمُوا۟ ٱلْحَقَّ وَأَنتُمْ تَعْلَمُونَ
2|43|وَأَقِيمُوا۟ ٱلصَّلَوٰةَ وَءَاتُوا۟ ٱلزَّكَوٰةَ وَٱرْكَعُوا۟ مَعَ ٱلرَّٰكِعِينَ
2|44|۞ أَتَأْمُرُونَ ٱلنَّاسَ بِٱلْبِرِّ وَتَنسَوْنَ أَنفُسَكُمْ وَأَنتُمْ تَتْلُونَ ٱلْكِتَـٰبَ ۚ أَفَلَا تَعْقِلُونَ
2|45|وَٱسْتَعِينُوا۟ بِٱلصَّبْرِ وَٱلصَّلَوٰةِ ۚ وَإِنَّهَا لَكَبِيرَةٌ إِلَّا عَلَى ٱلْخَـٰشِعِينَ
2|46|ٱلَّذِينَ يَظُنُّونَ أَنَّهُم مُّلَـٰقُوا۟ رَبِّهِمْ وَأَنَّهُمْ إِلَيْهِ رَٰجِعُونَ
2|47|يَـٰبَنِىٓ إِسْرَٰٓءِيلَ ٱذْكُرُوا۟ نِعْمَتِىَ ٱلَّتِىٓ أَنْعَمْتُ عَلَيْكُمْ وَأَنِّى فَضَّلْتُكُمْ عَلَى ٱلْعَـٰلَمِينَ
2|48|وَٱتَّقُوا۟ يَوْمًۭا لَّا تَجْزِى نَفْسٌ عَن نَّفْسٍۢ شَيْـًۭٔا وَلَا يُقْبَلُ مِنْهَا شَفَـٰعَةٌۭ وَلَا يُؤْخَذُ مِنْهَا عَدْلٌۭ وَلَا هُمْ يُنصَرُونَ
2|49|وَإِذْ نَجَّيْنَـٰكُم مِّنْ ءَالِ فِرْعَوْنَ يَسُومُونَكُمْ سُوٓءَ ٱلْعَذَابِ يُذَبِّحُونَ أَبْنَآءَكُمْ وَيَسْتَحْيُونَ نِسَآءَكُمْ ۚ وَفِى ذَٰلِكُم بَلَآءٌۭ مِّن رَّبِّكُمْ عَظِيمٌۭ
2|50|وَإِذْ فَرَقْنَا بِكُمُ ٱلْبَحْرَ فَأَنجَيْنَـٰكُمْ وَأَغْرَقْنَآ ءَالَ فِرْعَوْنَ وَأَنتُمْ تَنظُرُونَ
2|51|وَإِذْ وَٰعَدْنَا مُوسَىٰٓ أَرْبَعِينَ لَيْلَةًۭ ثُمَّ ٱتَّخَذْتُمُ ٱلْعِجْلَ مِنۢ بَعْدِهِۦ وَأَنتُمْ ظَـٰلِمُونَ
2|52|ثُمَّ عَفَوْنَا عَنكُم مِّنۢ بَعْدِ ذَٰلِكَ لَعَلَّكُمْ تَشْكُرُونَ
2|53|وَإِذْ ءَاتَيْنَا مُوسَى ٱلْكِتَـٰبَ وَٱلْفُرْقَانَ لَعَلَّكُمْ تَهْتَدُونَ
```

## Last 40 Lines

```
113|2|مِن شَرِّ مَا خَلَقَ
113|3|وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ
113|4|وَمِن شَرِّ ٱلنَّفَّـٰثَـٰتِ فِى ٱلْعُقَدِ
113|5|وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ
114|1|بِسْمِ ٱللَّهِ ٱلرَّحْمَـٰنِ ٱلرَّحِيمِ قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ
114|2|مَلِكِ ٱلنَّاسِ
114|3|إِلَـٰهِ ٱلنَّاسِ
114|4|مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ
114|5|ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ
114|6|مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ


# PLEASE DO NOT REMOVE OR CHANGE THIS COPYRIGHT BLOCK
#====================================================================
#
#  MJ QN Quran Text (Uthmani, Version 1.1)
#  Copyright (C) 2017-2026 MJ QN Project
#  License: Creative Commons Attribution 3.0
#
#  This copy of the Quran text is carefully produced, highly 
#  verified and continuously monitored by a group of specialists 
#  at MJ QN Project.
#
#  TERMS OF USE:
#
#  - Permission is granted to copy and distribute verbatim copies 
#    of this text, but CHANGING IT IS NOT ALLOWED.
#
#  - This Quran text can be used in any website or application, 
#    provided that its source (MJ QN Project) is clearly indicated, 
#    and a link is made to mj-ahmad.github.io/qn to enable users to keep
#    track of changes.
#
#  - This copyright notice shall be included in all verbatim copies 
#    of the text, and shall be reproduced appropriately in all files 
#    derived from or containing substantial portion of this text.
#
#  Please check updates at: https://mj-ahmad.github.io/qn/updates/
#
#====================================================================
```

---

# Final Statistics

- Total Files Analyzed: 24
- Total Dataset Size: 29.00 MB

## File Type Distribution

- Plain Text: 12
- SQL Dump: 6
- XML: 6

# Notes For Enhancement Request

- Dataset structure documented.
- File formats documented.
- Representative content samples included.
- Integrity hashes recorded.
- Ready for architecture review and enhancement planning.
