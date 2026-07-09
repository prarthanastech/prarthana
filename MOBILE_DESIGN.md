# Ishta — Mobile App Design System

Portable design spec for the **Ishta** mobile app ("Light Your Inner Path").
Carries over the website's **saffron · turmeric · sandalwood** palette and **Marcellus + Mukta**
fonts, with type sizes **reduced and tuned for mobile**. Framework-agnostic (React Native / Expo,
Flutter, or native) — see the setup requirements at the bottom.

> This is the mobile counterpart to `DESIGN.md` (the website spec). Same colors & fonts; smaller
> type scale, tighter line-height, slightly smaller radii.

---

## 1. Colors (exact hex — identical to web)

| Token | Hex | Use |
|-------|-----|-----|
| saffron (primary)    | `#E8620A` | buttons, links, active states, accents |
| saffronLight         | `#FF8A2B` | gradient highlight / pressed |
| saffronDeep          | `#C0390A` | gradient end |
| turmeric (secondary) | `#F2A900` | gradient start, numbers, highlights |
| turmericDeep         | `#D98E00` | icon accents |
| sandal               | `#E7D3AC` | borders, dividers |
| sandalSoft           | `#F3E6CC` | tinted section background |
| sandalDeep           | `#C9A96A` | border color |
| maroon               | `#7A1E12` | headings, deep contrast |
| ivory (background)   | `#FFF8EC` | app/screen background |
| cream                | `#FCEFD8` | cards / chips |
| ink (text)           | `#3A2410` | body text |
| muted                | `#8A6A47` | secondary / caption text |
| onPrimary            | `#FFFFFF` | text on saffron/gradient |

### Backgrounds
- App / screen background: **ivory `#FFF8EC`**
- Cards / surfaces: white `#FFFFFF` or cream `#FCEFD8`
- Tinted sections: sandalSoft `#F3E6CC`
- Hero / header / primary buttons: **warm gradient** →
  `135deg, #F2A900 0% → #E8620A 55% → #C0390A 100%`
  (top-left turmeric → saffron → deep saffron)

### Semantic theme object (paste-ready)
```
primary        = #E8620A
primaryDark    = #C0390A
secondary      = #F2A900
background     = #FFF8EC
surface        = #FFFFFF
surfaceMuted   = #F3E6CC
border         = #C9A96A   // use at ~30% opacity for subtle borders
textPrimary    = #3A2410
textSecondary  = #8A6A47
heading        = #7A1E12
onPrimary      = #FFFFFF
gradientWarm   = [#F2A900, #E8620A, #C0390A]  // 135deg
```

---

## 2. Typography (REDUCED for mobile)

- Headings / display: **Marcellus** (serif), color maroon `#7A1E12`
- Body / UI: **Mukta** (sans), weights 400 / 500 / 600
- Body line-height ≈ **1.5** on mobile (tighter than web's 1.7)

| Role | Size (sp/pt) | Font | Weight |
|------|------|------|--------|
| Display / screen title | 26 | Marcellus | 400 |
| H1 | 22 | Marcellus | 400 |
| H2 / section header | 19 | Marcellus | 400 |
| H3 / card title | 17 | Marcellus | 400 |
| Body | 15 | Mukta | 400 |
| Secondary / caption | 13 | Mukta | 400 |
| Eyebrow / label (UPPERCASE, letterSpacing ~2) | 11 | Mukta | 600 |
| Button label | 15 | Mukta | 600 |

---

## 3. Shape, spacing, elevation

- Corner radius: cards **14**, inputs / chips **10**, buttons **fully rounded pill (~999)**
- Card: white/cream surface, 1px border `#C9A96A` @ ~30% opacity, soft shadow
- Shadows are **maroon-tinted**, not gray: color `rgba(122,30,18,0.12)`, y-offset 6–10, blur ~20
- Spacing: base unit **8**; screen padding **16–20**; section gap **24**

---

## 4. Buttons

- **Primary:** warm gradient fill, white text, pill shape, weight 600; saffron glow shadow `rgba(232,98,10,0.35)`
- **Secondary / ghost (on gradient):** transparent, 1.5px white border, white text
- **Outline (on light bg):** transparent, maroon text, sandalDeep border

---

## 5. Motifs & icons

- Warm, devotional, modern. Motifs: lotus, diya (oil lamp), temple silhouette, ॐ (Om).
- Icons: saffron `#E8620A` on cream `#FCEFD8` rounded tiles (radius 14).

---

## 6. Tone
Warm, devotional, inclusive, modern. Tagline: **"Light Your Inner Path."**

---

## 7. Setup requirements (fonts & dependencies)

### React Native / Expo
```
npx expo install @expo-google-fonts/marcellus @expo-google-fonts/mukta expo-font
# gradients:
npx expo install expo-linear-gradient
```
```js
import { useFonts } from 'expo-font';
import { Marcellus_400Regular } from '@expo-google-fonts/marcellus';
import { Mukta_400Regular, Mukta_500Medium, Mukta_600SemiBold } from '@expo-google-fonts/mukta';
// LinearGradient colors={['#F2A900','#E8620A','#C0390A']} start={{x:0,y:0}} end={{x:1,y:1}}
```

### Flutter
```yaml
# pubspec.yaml
dependencies:
  google_fonts: ^6.0.0
```
```dart
// GoogleFonts.marcellus() for headings, GoogleFonts.mukta() for body
// gradient: LinearGradient(begin: Alignment.topLeft, end: Alignment.bottomRight,
//   colors: [Color(0xFFF2A900), Color(0xFFE8620A), Color(0xFFC0390A)])
```

### Bare / native
Bundle the Marcellus and Mukta `.ttf` files from Google Fonts
(https://fonts.google.com/specimen/Marcellus, https://fonts.google.com/specimen/Mukta).

---

## 8. How to use this file in the mobile project
1. Copy this file into the mobile-app repo (or paste its contents to Claude Code).
2. Tell Claude the framework (React Native / Expo, Flutter, native).
3. Ask it to generate a **theme/tokens file first** (colors + typography + spacing), then apply it to components.
