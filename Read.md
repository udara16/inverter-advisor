# Hybrid Inverter Settings Advisor ⚡☀️

**AN-SCI-EVO 3.6KW / 4.2KW / 6.2KW Hybrid Solar Inverter** පරිශීලකයින් සඳහා නිල User Manual (v1.0) මත පදනම්ව නිර්මාණය කරන ලද අන්තර්ක්‍රියාකාරී වෙබ් යෙදුමකි (Interactive Web App).

ඔබේ පද්ධතියේ අවශ්‍යතා (ඉන්වර්ටර් මාදිලිය, බැටරි වර්ගය, ධාරිතාව සහ භාවිත කරන ආකාරය) ලබා දුන් විට, ඉන්වර්ටරයේ LCD තිරය මගින් සකස් කළ යුතු නිවැරදි Program අංක (`01`–`45`) ක්ෂණිකව ලබාගත හැක.

---

## ✨ ප්‍රධාන විශේෂාංග (Features)

- **සිංහල සහ ඉංග්‍රීසි භාෂා සහය (Bilingual):** තනි click එකකින් English සහ සිංහල අතර මාරු විය හැක.
- **අන්තර්ක්‍රියාකාරී Settings Advisor:**
  - ඉන්වර්ටර් මාදිලිය තෝරාගැනීම (`3.6KW` / `4.2KW` 24V සහ `6.2KW` 48V).
  - බැටරි වර්ගය (`AGM`, `FLD`, `USE`, `LIB`, `LIB-485`) සහ `LIB-485` සඳහා BMS ප්‍රොටෝකෝලය (`PYLON` / `PACE`) හා RJ45 Pinout උපදෙස්.
  - බැටරි ධාරිතාව (Ah) අනුව ආරක්ෂිත Max Charging Current ගණනය කිරීම.
  - Output Priority (`SBU`, `SOL`, `USB`, `MKS`), AC Input Range (`APL` / `UPS`), Charger Priority (`CSO`, `SNU`, `OSO`), Grid-Tie Feed-in (`37`/`38`), Dual Output (`41`/`42`/`45`) සහ Safety preferences.
- **Copy & Print / PDF:** නිර්දේශිත සැකසුම් වගුව එක් click එකකින් Copy කිරීමට හෝ PDF එකක් ලෙස Print/Save කිරීමට හැක.
- **Fault, Warning & BMS Code Lookup:** ඉන්වර්ටරයේ දෝෂ, අනතුරු ඇඟවීම් සහ ලිතියම් BMS කේත (`01`–`61`, `E9`, `bP`) පහසුවෙන් සොයාගැනීම.
- **Backup Time Calculator:** User Manual හි Appendix වගුව මත පදනම්ව ආසන්න බැකප් කාලය ගණනය කිරීම.

---

## 🚀 GitHub Pages මගින් Live කරන ආකාරය

1. මෙම repository එකේ `index.html` සහ `README.md` ගොනු ඇති බව තහවුරු කරගන්න.
2. Repository එකේ **Settings** → **Pages** වෙත යන්න.
3. **Build and deployment** → **Branch** යටතේ **`main`** සහ **`/ (root)`** තෝරා **Save** කරන්න.
4. විනාඩි 1–2 කින් ලැබෙන live link එක:
   ```text
   https://<your-username>.github.io/<repository-name>/
   ```

---

## 📁 ගොනු ව්‍යුහය (Project Structure)

```text
├── index.html   # සම්පූර්ණ වෙබ් යෙදුම (HTML, CSS/Tailwind, JavaScript)
└── README.md    # ව්‍යාපෘතිය පිළිබඳ විස්තරය
```

---

## ⚠️ වැදගත් සටහන (Disclaimer)

මෙම යෙදුම **AN-SCI-EVO 3.6KW / 4.2KW / 6.2KW Hybrid Inverter User Manual (Version 1.0)** මත පදනම්ව සකස් කර ඇත. බැටරි සම්බන්ධ කරන විට හෝ වෝල්ටීයතා සැකසුම් (`USE` / `FLD` / `LIB-485`) වෙනස් කරන විට, ඔබේ බැටරි නිෂ්පාදකයාගේ (Battery Manufacturer) නිල පිරිවිතරයන් ද සැලකිල්ලට ගන්න.
