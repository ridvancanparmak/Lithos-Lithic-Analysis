# Lithos — Palaeolithic Lithic Analysis System

Research software for quantitative lithic analysis, data standardization and reproducible research in Palaeolithic archaeology.

**Version:** v1.0.2 · Pre-release · Windows 10/11 (64-bit)

[English](#research-background) | [Türkçe](#araştırma-temeli) | [Downloads / İndirmeler](#downloads--indirmeler)

## Research background

Lithos grew out of my master's research on the Middle Palaeolithic lithic assemblage of Gürbelen Tepe (Korkuteli, Antalya, Türkiye). The Microsoft Access database used in that study provided the initial structure for the software, its archaeological terminology and analytical procedures.

I started this project to make quantitative lithic analysis more systematic and to explore how data collected by different Palaeolithic research projects could become more comparable. The current version is a research prototype based on a specific dataset rather than a universal archaeological data model.

### Current capabilities

- Descriptive technological, typological and metrical analysis of compatible Access databases
- Hierarchical analysis of core and tool types and subtypes
- Frequency distributions, percentages, metrical statistics and charts
- Turkish and English interfaces, terminology and Word reports
- Creation of blank databases from the packaged Gürbelen-18 starter templates

### Research directions

My longer-term interests include:

- Standardizing lithic documentation and improving interoperability between research datasets in line with the [FAIR principles](https://doi.org/10.1038/sdata.2016.18) (Findable, Accessible, Interoperable and Reusable).
- Supporting open science through documented analytical methods, transparent workflows and reproducible comparisons of assemblages.
- Exploring machine learning for lithic classification and morphological comparison.
- Investigating similarities between surface assemblages and stratigraphically documented reference collections, while accounting for sampling bias, taphonomy and technological convergence.

These are proposed research directions, not implemented features of v1.0.2. The published version performs descriptive analysis; it does not contain a trained machine-learning model or an automated dating system. Similarity alone cannot establish the age of a surface assemblage.

## Application / Uygulama

![Lithos desktop application showing typological analysis and charts](docs/lithos_screenshot.jpg)

*Screenshot of the Windows application in Turkish. The research records shown are not included in this repository.*

## Araştırma temeli

Lithos, Korkuteli (Antalya) Gürbelen Tepe Orta Paleolitik Çağ yontmataş buluntuları üzerine yaptığım yüksek lisans araştırmasından ortaya çıktı. Araştırmada kullandığım Microsoft Access veritabanı, yazılımın veri yapısı, arkeolojik terminolojisi ve analiz yöntemleri için başlangıç noktası oldu.

Bu projeyi yontmataş analizlerini daha sistematik hale getirmek ve farklı Paleolitik Çağ araştırmalarında elde edilen verilerin nasıl karşılaştırılabilir hale getirilebileceğini araştırmak amacıyla başlattım. Mevcut sürüm belirli bir veri yapısına dayanan, geliştirme aşamasındaki bir araştırma prototipidir. Evrensel bir arkeolojik veri standardı olarak sunulmamaktadır.

### Mevcut işlevler

- Uyumlu Access veritabanlarında teknolojik, tipolojik ve ölçüsel analiz
- Çekirdek ve alet tipleri ile alt tiplerinin hiyerarşik analizi
- Frekans, yüzde, ölçüsel istatistikler ve grafikler
- Türkçe ve İngilizce arayüz, terminoloji ve Word raporları
- Paketle birlikte sunulan Gürbelen-18 başlangıç şablonlarından boş veritabanı oluşturma

### Gelecekteki araştırma hedefleri

- [FAIR ilkeleri](https://doi.org/10.1038/sdata.2016.18) (bulunabilirlik, erişilebilirlik, birlikte çalışabilirlik ve yeniden kullanılabilirlik) doğrultusunda yontmataş verilerinin belgelenmesinde standardizasyon ve farklı veri yapıları arasında uyumluluk.
- Açık bilim (Open Science) yaklaşımı doğrultusunda analiz yöntemlerinin belgelenmesi, şeffaf araştırma süreçleri ve buluntu topluluklarının tekrarlanabilir yöntemlerle karşılaştırılması.
- Yontmataş sınıflandırması ve biçimsel karşılaştırmalarda makine öğrenmesi yöntemlerinin araştırılması.
- Stratigrafik bağlamı bilinen referans koleksiyonları ile yüzey buluntu toplulukları arasındaki benzerliklerin örnekleme, tafonomi ve teknolojik yakınsama gibi etkenler dikkate alınarak incelenmesi.

Bunlar gelecekteki araştırma hedefleridir. Yayımlanan v1.0.2 sürümü tanımlayıcı istatistiksel analiz yapar; eğitilmiş bir makine öğrenmesi modeli veya otomatik tarihleme özelliği içermez. Benzerlik tek başına yüzey buluntularının tarihlendirilmesi için yeterli değildir.

## Downloads / İndirmeler

**v1.0.2 — Initial Windows Release (Pre-release)**

| Package / Paket | Download / İndir |
| --- | --- |
| Windows Setup (.exe) | [Download Setup](https://github.com/ridvancanparmak/Lithos-Lithic-Analysis/releases/download/v1.0.2/Lithos_v1.0.2_Setup.exe) |
| Windows Portable (.zip) | [Download Portable](https://github.com/ridvancanparmak/Lithos-Lithic-Analysis/releases/download/v1.0.2/Lithos_v1.0.2_Portable.zip) |

[Release notes and all downloads / Sürüm notları ve tüm indirmeler](https://github.com/ridvancanparmak/Lithos-Lithic-Analysis/releases/tag/v1.0.2)

Windows Setup: run the downloaded installer. For Portable, extract the entire ZIP and launch `Lithos_v1_0_2.exe` without moving it out of its folder. GitHub's automatically generated source ZIP is not the portable application. Compatible Access/ACE drivers may be required. The pre-release has not been independently verified on every Windows configuration.

Kurulum için indirilen EXE dosyasını çalıştırın. Portable sürüm için ZIP dosyasının tamamını çıkarıp `Lithos_v1_0_2.exe` dosyasını kendi klasöründen açın. GitHub'ın otomatik oluşturduğu kaynak kod ZIP'i Portable uygulama değildir. Uygun Access/ACE sürücüleri gerekebilir. Ön sürüm tüm Windows yapılandırmalarında bağımsız olarak doğrulanmamıştır.

## Database compatibility and research data / Veritabanı uyumluluğu ve araştırma verileri

The current application uses the Gürbelen-18 schema. If blank templates are included in the installed package, open **Database → + Create Database**, choose Turkish or English, and save a new `.accdb` file. Enter records in Microsoft Access, then open the file in Lithos for analysis. Arbitrary database schemas are not automatically mapped in this version.

Ön sürüm Gürbelen-18 şemasıyla uyumludur. Kurulum paketinde boş şablonlar varsa **Veritabanı → + Yeni Veritabanı** seçeneğinden Türkçe veya İngilizce şablonla yeni bir `.accdb` dosyası oluşturulabilir. Veriler Microsoft Access üzerinden girilir ve Lithos'ta analiz edilir. Farklı tablo ve sütun yapıları bu sürümde otomatik eşleştirilmez.

Original archaeological records, the original `GURBELEN-18.accdb`, derived research databases and private reports are not published here. Blank templates must contain no original records, identifying metadata, sensitive information or external data links. The blank database binaries are not included in the source repository.

Özgün araştırma verileri, orijinal `GURBELEN-18.accdb`, türetilmiş araştırma veritabanları ve özel raporlar bu depoda paylaşılmamaktadır. Boş şablonlar özgün kayıtlar, kişisel veya hassas bilgiler ve dış veri bağlantıları içermemelidir. Boş veritabanı dosyaları kaynak kod deposuna dahil değildir.

Future work will explore documented metadata, shared terminology and interoperable data exchange formats. Access to archaeological records remains subject to appropriate permissions and ethical restrictions; FAIR does not require unrestricted public access. The project is working toward these principles rather than claiming full FAIR compliance.

Gelecek çalışmalarda üst veri yapılarının belgelenmesi, ortak terminoloji ve farklı sistemler arasında veri aktarımına uygun formatlar üzerinde durulacaktır. Arkeolojik verilere erişim ilgili izinlere ve etik sınırlamalara tabidir; FAIR ilkeleri tüm verilerin koşulsuz olarak kamuya açılmasını gerektirmez. Projenin bu ilkelerle tam uyumlu olduğu henüz ileri sürülmemektedir.

## Technical notes / Teknik bilgiler

- Windows 10/11 (64-bit)
- Python 3.12–3.14 for source builds; Python 3.15 alone is not a supported build environment.
- Compatible Microsoft Access/ACE/DAO components (matching architecture)
- Inno Setup for the optional Windows installer

To build from source, use the Windows build scripts in the repository. Generating templates requires an authorized original database with the Gürbelen-18 schema and compatible Access/ACE/DAO components. Keep a secure backup of research data. Run `00_HEPSINI_HAZIRLA.bat` for the guided build, or `01_ACCESS_SABLONLARI_OLUSTUR.bat` and `02_PORTABLE_OLUSTUR.bat` separately. After verifying portable startup, use `03_KURULUM_OLUSTUR.bat` for the installer. Do not commit research databases, generated templates, private reports or build outputs. The source archive does not include prebuilt executables.

See [KULLANIM_TR_EN.md](KULLANIM_TR_EN.md) for further usage and build documentation.

### Repository structure

- `lithos/` — application, analysis, reporting and database access
- `assets/` — interface assets
- `veri_sozlugu/` — bilingual terminology mappings
- `tests/` — automated tests
- `Templates/` — blank template documentation
- `docs/` — documentation and screenshot
- `*.bat`, `installer.iss` — Windows build files

## Developer / Geliştirici

Rıdvan Can Parmak — archaeology, Palaeolithic research and lithic technology.

The archaeological research design and analytical requirements guide the project. AI-assisted coding tools have been used during software development. The software remains experimental and requires further testing and archaeological validation.

Proje arkeolojik araştırma tasarımı ve analiz gereksinimleri doğrultusunda geliştirilmektedir. Yazılım geliştirme sürecinde yapay zekâ destekli kodlama araçlarından yararlanılmıştır. Yazılım deneysel aşamadadır ve daha kapsamlı teknik ve arkeolojik doğrulama gerektirmektedir.

## License / Lisans

No open-source license has been selected yet. All rights are reserved, except as otherwise required by applicable law. Public access to the source does not itself grant permission to reuse, modify or redistribute it.

Henüz bir açık kaynak lisansı seçilmemiştir. Yürürlükteki mevzuatın gerektirdiği durumlar dışında tüm haklar saklıdır.
