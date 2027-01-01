# Information
**Q: What is SupersStrings?**
> SupersStrings is my passion project for the PokeMMO community to achieve the goal of unlocking the full potential of what strings can offer.
> After strings were nerfed, a lot of people saw strings as useless or borderline do nothing.
> I'm here to give my take on strings to change that perspective that strings are more than just making text faster, and going above and beyond what they can offer.
> In SupersStrings, you can expect the normal faster text boxes but with QOL, additional information, and new guiding features.

**Q: Which version should I choose?**
> There are two versions of SupersStrings.
> The first version, SupersStoryStrings, has NPC dialogue text compressed into as few dialogue boxes as possible, increasing the speed of text in-game without a trade-off for readability.
> The second version, SupersSpeedStrings, has almost all NPC text removed for those that prefer the "old strings" feel of the blank textboxes.

> [!TIP]
> There is *virtually* no difference in the performance between the two versions of the strings, ultimately choose whichever suits your preferences.

---

## Fork Updates (`v1.4.0`)
Aligned improvements applied to both `SupersSpeedStrings` and `SupersStoryStrings` against a live English PokeMMO dump:
- **Strict XML 1.0 & Structural Cleanup**: Moved misplaced global IDs (`16780410` from Hoenn, `16777274` from Johto) to `sws_strings_en.xml`, removed all duplicates (including the `245471` Dowsing MCHN conflict), and stripped all no-op overrides identical to the vanilla dump.
- **2026 Lunar New Year Fixes**: Restored dynamic `{STRING_...}` tokens across all 20 Mysterious Ball entries and removed `&#x06D4;` Arabic full stops from Raid Tablet descriptions.
- **Zero-Width Bag & Cosmetics Sorting**: Replaced control characters and Yi syllables (`&#x0;`–`&#x20;`, `&#x0Axx;`, `&#xA000;`–`&#xA6FF;`) with fixed-width 10-bit `U+200B`/`U+200C` sorting prefixes (fixes missing-glyph X boxes on macOS while keeping exact sort order), and added zero-width slot + A–Z sorting for all 798 cosmetics (`20000–29999`).
- **Labels & Typos**: Refined 33 misleading `(ATK)` held-item tags, restored `{00}`/`{01}` on the PP restore prompt (`8600`), added secondary `Itemfinder` (`240761`), fixed Johto Safari typos (`Here's`, `Nuzleaf`, `Linoone`, `Farfetch'd`), and cleaned up stale `TODO` comments.
- **Johto & Unova Coverage**: Added safe Pokémon Center/PC/Mart/Strength skips in `SupersSpeedStrings` (Johto +29, Unova +9) plus Unova Day-Care, Move Deleter/Relearner, Gym Leaders, Elite 4/Champion, and mainline story NPCs (`{09}` skips in *Speed*, 1-box compacted text in *Story*).

## Fork Updates (`v1.4.1`)
- Removed the 1,298 extra Pokédex/Summary info overrides (`table_id="245"` Growth/Base EXP and `table_id="268"` Catch rate/gender/Weak/Resist) from `sws_en_Unova_0.xml` in both `SupersSpeedStrings` and `SupersStoryStrings` (now integrated into the base game). The 29 battle/EXP/move-learning entries remain intact.

## Fork Updates (`v1.4.2`)
- Removed the multi-line button-box overrides on global region names (`250000`–`250004`: Kanto, Hoenn, Unova, Sinnoh, Johto) in `sws_strings_en.xml` so the Pokédex regional dropdown menu renders cleanly in both `SupersSpeedStrings` and `SupersStoryStrings`.

## Fork Updates (`v1.4.4`)
- Verified all files against the Jan 1, 2027 client dump (`0` duplicates, `0` missing IDs, `0` no-ops, all `815` cosmetics unchanged).
- Added 16 missing 2024–2026 event items into the zero-width 10-bit bag sorting in both `SupersSpeedStrings` and `SupersStoryStrings` (re-indexing subsequent non-cosmetic ranks cleanly while preserving exact order):
  - **2025 Mysterious Balls:** `101826`, `101847`, `101848`, `101849`
  - **2024 Mysterious Premier Ball:** `101817`
  - **2025 Halloween Box / Goodie Bags:** `101831`, `101830`, `101829`
  - **2025 Xmas Box / Presents:** `101844`, `101842`, `101843`
  - **2026 Xmas Workshop items:** `101857`, `101859`, `101861`, `101863`, `101865`
- Restored `id="16780155"` (`"{00}'s summoned {02} used {03}!"`) in `sws_strings_en.xml` for both `SupersSpeedStrings` and `SupersStoryStrings` so summoned Raid actions are visible again, while keeping `table_id="8"` (`52`/`53`) as `{09}` for fast Gyms and Elite 4 reruns.
