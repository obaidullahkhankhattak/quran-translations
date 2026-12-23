# Quran translations for the Tafakkur app

Downloadable Quran translations (English and Urdu) for the **Tafakkur** app (@tatafakkaroon). The app ships without them and downloads one only when a reader picks it, so the app stays small.

- `tr/<id>.json` = `{ "id": "...", "s": [[verse, ...] x 114] }`. Hafs verse numbering: 114 surahs, 6236 verses. Every surah's verse count was checked against the Uthmani Arabic (Tanzil).
- `catalog.json` = size and a short sha256 per file.
- Built by `scripts/build_translations.mjs` in the app. The texts are never retyped or reworded. The only changes are formatting clean-ups: HTML tags, dictionary links, footnote markers, verse-number tails and extra spaces are removed.

## Sources and credits

The translations belong to their translators and publishers. They are given here with credit, unchanged.

| id | Translation | Source |
|---|---|---|
| en.khattab | The Clear Quran, Dr. Mustafa Khattab | fawazahmed0/quran-api |
| en.wahiduddin | Maulana Wahiduddin Khan | Tanzil (api.alquran.cloud) |
| en.daryabadi | Abdul Majid Daryabadi | Tanzil |
| en.hilali | Al-Hilali & Muhsin Khan | Tanzil |
| en.maududi | Abul Ala Maududi (tr. Zafar Ishaq Ansari) | Tanzil |
| en.taqiusmani | Mufti Muhammad Taqi Usmani | Quran.com API (84) |
| en.pickthall | Marmaduke Pickthall | Tanzil |
| en.rowwad | Rowwad Translation Center | QuranEnc.com (english_rwwad) |
| en.mubarakpuri | Safi-ur-Rahman al-Mubarakpuri | Tanzil |
| en.itani | Talal Itani | Tanzil |
| en.yusufali | Abdullah Yusuf Ali | Tanzil |
| ur.taqiusmani | Asan Tarjuma Quran, Mufti Muhammad Taqi Usmani | fawazahmed0/quran-api (99% word match with a second copy) |
| ur.israr | Bayan ul Quran, Dr. Israr Ahmad | Quran.com API (158) |
| ur.bhutvi | Hafiz Abdul Salam Bhutvi | muqeetiqbal2 dataset |
| ur.ahmedali | Maulana Ahmed Ali Lahori | Tanzil |
| ur.thanvi | Maulana Ashraf Ali Thanvi | muqeetiqbal2 dataset |
| ur.jalandhry | Fateh Muhammad Jalandhari | Tanzil |
| ur.qadri | Irfan ul Quran, Dr. Muhammad Tahir ul Qadri | Tanzil |
| ur.kanzuliman | Kanzul Iman, Imam Ahmed Raza Khan | Tanzil |
| ur.mahmoodulhassan | Shaykh ul Hind Mahmood ul Hassan | Quran.com API (151) (100% match with a second copy) |
| ur.junagarhi | Maulana Muhammad Junagarhi | Tanzil |
| ur.maududi | Tafhim ul Quran, Sayyid Abul Ala Maududi | Tanzil |
| ur.tafsirulquran | Tafsir ul Quran, Hafiz Abdul Salam bin Muhammad | muqeetiqbal2 dataset |
| ur.tibyan | Tibyan ul Quran, Allama Ghulam Rasool Saeedi | muqeetiqbal2 dataset |

Tanzil's terms ask for attribution and no changes to the text. If you are a translator or publisher and want a text removed or corrected, open an issue.
