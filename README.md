# Arcaea-Manual-APWorld

Arcaea is a free-to-play mobile rhythm game with dozens of (paid) song packs featuring a rich story spanning two Acts and multiple characters. I'm not great at writing descriptions, but if you're here, you probably know what Arcaea is!

This APWorld is my attempt at integrating this awesome game into AP in a way that feels fun. There is an existing implementation already, but its own creator doesn't recommend it, so ¯\\_ (ツ)_/¯

## Features and Gameplay Loop
Choose your goal between "Act 1", "Act 2", or "Arcaea"!

* Act 1: Complete enough packs to unlock Final Verdict, then unlock and clear Testify to finally reach Silent Answer and clear Callima Karma.
* Act 2: Complete enough packs to unlock Divine Oblivion, then unlock and clear DEINOS PHAINEIN to finally unlock and clear ⊥⊬ (Sacrosanct).
* Arcaea: Clear BOTH Callima Karma and ⊥⊬.

Receive packs, songs for said packs, and play enough* to unlock the boss song (typically just the hardest one in the pack). After enough packs are cleared in this way, the final pack of the act (Final Verdict and Divine Oblivion respectively) is unlocked. Songs must still be unlocked in those packs, and their final bosses (Testify and DEINOS PHAINEIN) unlock the respective epilogues. The final epilogue track of each act is its goal.
> Each Main Story song gives you a local MacGuffin to track pack progress. How many are required can be tweaked in your YAML settings.

Side story packs, if enabled (individually), function similarly. The pack is unlocked, songs are unlocked, and you clear them for checks. However, there are no boss songs, and no local MacGuffins to unlock them. Side packs are primarily for the sake of extra checks. The same goes for Bonus Songs - choose 30 songs not in any enabled pack. Free songs, World Mode unlocks, collab packs, etc. can all be Bonus Songs.

## Items You'll Receive
* Packs (e.g. "Pack Unlock - Eternal Core" or "Pack Unlock - Crimson Solace")
* Songs (e.g. "Song - Lumia" or "Bonus Song 04")
* Partners (e.g. "Partner - Tairitsu" or "Partner - Nonoka")
> Note: Partners with a Hard Gauge will unlock an additional location for each song!
* Fourth Difficulty Unlock (e.g. "Beyond Integration - Lament Rain", "Eternal Charts - Liminal Eclipse", or "Inscription - Cataclysm Cry")
* Your own MacGuffins, similar to Rhythm Doctor's manual (e.g. clearing each song in Vicious Labyrinth grants you a "Grievous Anomaly", and having enough will unlock Grievous Lady)
## Locations You'll Send
* Clearing Songs - this gives the MacGuffin in main story packs, as well as a regular location sent out to the multiworld.
* Clearing With Hard Gauge - requires a hard gauge partner, e.g. Grievous Lady Tairitsu or Fatalis Hikari
* Clearing BYD, ETR, or INS versions - requires the respective song's fourth difficulty unlock (ETR unlocks are pack-wide)
* Experiencing Unique Track Effects - e.g. "Aegleseeker - Find Deliverance", achieved by playing the song with Lagrange selected

### List of all unique track effects and their requirements:
* Axium Crisis - Experience Anomaly
  * Effect: Track glitches out and switches to Grievous Lady.
  * Requirement: Play Axium Crisis with Tairitsu, and have enough gauge by the halfway point.
* Ether Strike - Experience Anomaly
  * Effect: Track fades out and switches to Fracture Ray.
  * Requirement: Play Ether Strike with Hikari (Zero), have enough gauge by the halfway point, and maintain it until the end of the song.
* Tempestissimo - Experience Anomaly
  * Effect: Track upgrades to the next difficulty at the final drop.
  * Requirement: Play Tempestissimo with Hikari (Fracture), have enough gauge by the final drop, and survive the upgraded Tempest gauge until the end.
* Arghena - Experience Irruption
  * Effect: Enhanced effects and animated background.
  * Requirement: Play Arghena with Maya selected.
> ALTER EGO does also have an animated background when played with Saya selected, but it's not significant imo. Let me know if you disagree
* Lament Rain - Ascend
  * Effect: Unique red notes appear at the end of the song. Song outro is extended and proceeds to Designant.
  * Requirement: Play Lament Rain with Insight/Lacrymira selected and sealed, and hit enough red notes near the end.
* Designant. - Ascend Further
  * Effect: Unique red notes appear throughout the song. Track proceeds to Astral Quantization.
  * Requirement: Play Designant with Lacrymira (Nullified) selected and sealed, and hit enough red notes throughout the song.
  > Tip: You don't need to clear the song to experience the effect. If you need to, focus only on hitting the red notes!
* Undying Macula - Transpose Memory
  * Effect: Enhanced effects and animated background.
  * Requirement: Play Undying Macula with Maya selected and sealed.
* DEINOS PHAINEIN - Nullify
  * Effect: Enhanced effects and animated background.
  * Requirement: Play DEINOS PHAINEIN with Saya (Absolution) or Lacrymira (Nullified) selected and sealed.
  > If Lacrymira (Nullified) is the one selected, an additional story scene will play after clearing the track.
* Aegleseeker - Find Deliverance
  * Effect: Before the last drop, the screen goes dark and flashes the words "And in that light, I find deliverance."
  * Requirement: Play Aegleseeker with Lagrange selected.

## More Of My Yapping
You'll start with a random pack, song, and partner unlocked. The pack is always one in the main story, and the partner is always a main 'regular gauge' partner (like Tairitsu or Saya).

Partners associated with a particular side pack require that pack to be included. For example, without Sunset Radiance in the multiworld, you won't be receiving Kanae.

Some charts or difficulties with unique unlock methods in-game have been transposed to the APWorld!
* Grievous Lady can be unlocked with pack MacGuffins OR by experiencing the Axium Crisis anomaly with Tairitsu
* Fracture Ray can be unlocked with pack MacGuffins OR by experiencing the Ether Strike anomaly with Hikari (Zero)
* Tempestissimo BYD can be cleared with its respective difficulty unlock OR by experiencing the anomaly with Hikari (Fracture)
* Designant. can be unlocked with pack MacGuffins OR by 'ascending' from Lament Rain with a sealed Insight/Lacrymira.

## Known Issues
* Bonus Songs must be manually kept track of, at least until I figure out how to integrate their names into options.
  * I recommend keeping them in your in-game Favorites and sorting in an order that won't be changed, e.g. alphabetically.
  * Or to be safe you could keep your Bonus Songs list in a notepad document.
* I've not yet implemented a configurable number of packs to unlock Final Verdict / Divine Oblivion.
  * Because what if you (understandably) want to skip Eternal Core?
* I don't know whether starting with a pack in an excluded Act will mess anything up. I should test that more thoroughly.
* In general I should remove the included Acts options and consolidate that into whichever Act(s) your goal is.
* I haven't done extensive testing on the pacing.
