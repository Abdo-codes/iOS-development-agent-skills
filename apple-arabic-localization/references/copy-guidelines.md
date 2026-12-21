# Arabic And English Copy Guidelines

Use these rules when writing or reviewing app copy for Arabic and English in Apple apps.

## Product Copy

- English copy should sound like native English, not like a literal back-translation from Arabic
- Arabic copy should sound natural and product-ready, not machine-translated or overly formal unless the brand explicitly wants that tone
- Keep buttons, settings labels, and empty states short and scannable
- Keep terminology consistent across the app

## Common Quality Checks

- Avoid mixing Arabic strings with English abbreviations unless the product intentionally uses them
- Avoid transliterating technical words when there is a clearer product term in Arabic
- Keep the same action hierarchy across languages even if the wording changes
- If a phrase is awkward in one language, rewrite it instead of mirroring the source syntax

## Placeholders And Labels

- Placeholders should be helpful but short
- Labels should not repeat the same meaning as placeholder text unless that is the established pattern
- Empty states should explain what the user gets after taking the next step

## Dates, Numbers, Units

- Do not manually embed locale assumptions into copy when a formatter should provide the value
- Prefer localized composition:
  - localized number
  - localized unit
  - localized sentence shell

## Digits, Units And Names (learned on Sajdah)

- Show every number the app makes in the app locale: times, counts and percentages. `NumberFormatter` with `.percent` gives «٢٥٪» in Arabic. Show StoreKit prices exactly as StoreKit gives them.
- Put a no-break space (U+00A0) between a number and its unit («٢٤ ساعة»), so a line break cannot split them.
- Use one name for the paid tier everywhere («الاشتراك المميز»). Name features in full («أنماط شاشة الصلاة», not «أنماط الشاشة»).
- Keep the EN structure: "Athan at 3:20" → «الأذان عند ٣:٢٠», not a bare label and a number.
- Check number–noun agreement with real values (دقيقتان، ٩ دقائق، ١١ دقيقة، ١٧ ذِكرًا).
- Force headline breaks at a phrase boundary with `\n` per locale (tvOS 17 and earlier have no balanced wrap). Do not leave a preposition at the end of line 1 («استمع إلى الأذان / عند كل صلاة»).

## Islamic Content (adab)

- A recorded Athan is "played" («يُشغَّل»), not "raised" («يُرفع»). Only a muezzin raises the Athan.
- Check tashkeel on every Quran and hadith excerpt, and the translation source.
- Check the Hijri date against a reference for the test day. Decide when the Hijri day changes (midnight or Maghrib) and use one rule.

## App Store Copy

- Treat Arabic and English store copy as separate marketing surfaces
- Do not translate keywords mechanically
- Recheck screenshot captions and feature bullets for line length in Arabic
- Ensure store-facing tone matches the in-app tone
- Write the app name in Arabic script when users search for it (Sajdah: «سجدة: قرآن وأذان للتلفاز»). A Latin + Arabic name such as «Sajdah: قرآن وأذان TV» renders in a bad order in RTL
- Use one tanween form in all store text: «مجانًا», not «مجاناً»
- A recorded Athan is «تشغيل الأذان» / «يُشغَّل», not «الاستماع إلى الأذان» or «يُرفع»

## Red Flags

- Word-for-word translation that feels stiff
- English strings shown with Arabic-only formatting
- Arabic strings shown in an English visual hierarchy
- Different feature meanings between Arabic and English versions of the same screen
