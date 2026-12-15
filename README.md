# Market Quest

A mobile-friendly web game for keiki (ages 6–10) and their ʻohana at Hawaiʻi farmers markets.
Players pick a friend (Frankie the Farmer, Riley the Rancher, River the Fisher or Hollis the Hunter),
complete four real-world challenges at the market, earn four badges, and pick a food from the market as their prize.

Team Hurricane Cats: Marielle Hampton, Kaelin Tancayo-Spielvogel, Jalen Choy. LTEC 643: EdTech in Informal Learning.

**Play it:** https://kae808.github.io/market-quest/

## The four challenges
1. **Local Lookout:** find at least 3 foods grown in Hawaiʻi at a produce stand.
2. **Talk to a Grower:** ask a farmer, rancher or fisher one question.
3. **Sense Explorer:** explore a food with local ingredients using your senses, and describe it in your own words.
4. **Would You Rather Eat…?:** ask someone at the market. Answer at least 1 of 4.

**Prize:** keiki choose one food from the market and ask their grown-up to buy it to taste.

## Languages
Players choose a language on the first screen, and can switch at any time from the menu in the top bar
(the game changes instantly and keeps their progress): **English, 日本語 (Japanese), 한국어 (Korean),
简体中文 (Mandarin, Simplified), 繁體中文 (Cantonese / Hong Kong, Traditional), Français, Español.**

Translations are written for kids and caregivers in each language, not word-for-word. Because vendors speak English,
the questions kids ask vendors stay in English on a "show or read this" card, with the meaning in the player's language.
All wording lives in `lang.js` so the team can review or adjust it.

## Files
| Path | What it is |
|---|---|
| `index.html` | The game: screens, styles and logic |
| `lang.js` | Every word the player sees, in all seven languages, plus food names |
| `photos.js` | List of the real food photos in `img/photo/` and their credits |
| `img/title.webp` | Title art from the presentation's first slide |
| `img/*-cheer.webp` | The four friends, from the title slide |
| `img/photo/*.webp` | Real photos (backgrounds removed) for all 21 foods: openly licensed ones from Wikimedia Commons and rawpixel (CC0), plus 9 supplied by the team. Credits are on the Grown-ups page. |

## Version history
- **V4.2:** the 9 removed foods are back with team-supplied photos (ʻulu, kalo, ʻuala, papaya, pineapple, starfruit, cucumber, green beans, lettuce). Foods with Hawaiian names show the Hawaiian name first (ʻUlu, Kalo, ʻUala, Maiʻa, Lilikoʻi), with the everyday name below in smaller, regular text.
- **V4:** choose a language on the first screen; seven languages with instant switching; vendor questions in English with translated meaning. Real photos for 12 foods.
- **V4.1:** the game uses only real photos: foods without a clear, free photo (and their drawings) were removed, and the Would You Rather Eat pairs now use photographed foods.
- **V3:** title-slide art and colors; story intro; caregiver "before you start" note; larger text; audio removed;
  more Local Lookout foods (ginger out); sweet potato naming; better kalo; 3 grower questions; clearer Sense Explorer steps;
  Would You Rather Eat (1 required); prize is now picking a food from the market.
- **V2:** food illustrations, aligned badges, voice settings.
- **V1:** first playable prototype.
