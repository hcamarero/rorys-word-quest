# Rory's Word Quest: Game Spec

This file is the source of truth for how the game works. Any change to the game follows these rules, and any change to the rules is made here first.

Status: rules marked **(built)** are in the game today. Rules marked **(planned)** are agreed but not built yet.

## Rule zero: never lose Rory's progress

This rule comes before every other rule in this file.

- No update may risk Rory's saved progress. Any change that touches how progress is saved or read must be raised with Hector **before** it is built.
- The save key (`roryWordQuest_v2`) and the game's address (`hcamarero.github.io/rorys-word-quest`) never change: the save belongs to them.
- Every change to the saved data includes a migration that keeps everything already earned, and is tested on a copy of a real save before release.
- Planned protections: safe loading (an unreadable save is set aside, never overwritten), automatic rolling backups on the device, a Back up / Restore option in Grown-ups, asking the browser to keep the save, and an automatic backup before any reset button.

## Purpose

A short daily reading game for an 8-year-old learning his Fundations word lists. Five minutes a day. Reading always earns progress, mistakes are never punished, and nothing he earns is ever taken away.

## Words and dots

Every word has a level from 1 to 5, shown as dots.

- **Going up:** a correct answer on the first try raises a word 1 dot, at most once per day per word. **(built)**
- **Practice rounds:** Tap It Out never changes dots. **(built)**
- **Missed below 4 dots:** a wrong first try sends the word to 1 dot. **(built)**
- **Missed at 4 or 5 dots:** the word drops to 3 dots, so it is one good day from mastered again. **(planned; today it drops to 1)**
- **Mastered** means 4 or more dots.
- **Dots carry over.** A word's dots are never reset by a new list or chapter. If the same word appears on two lists, it is one word with one set of dots. **(planned; today a new list resets dots)**
- Dots always show where Rory really stands, for him and for the parents.

## Creatures (cards)

- Each word has a creature card. Its name is the exact word, lowercase, with a short sentence that uses the word. **(built)**
- A creature unlocks the first time its word reaches 4 dots, in any chapter, at any time, including during review. **(built for current words; planned for older words)**
- **A creature, once unlocked, stays unlocked forever,** even if the word later drops below 4 dots. Cards are never lost. **(built)**
- The collection has one page per chapter, for example "Rescue Luke set: 18 / 22". Uncaught creatures show as silhouettes and can still be caught. **(planned; today only current words and past mastered ones show)**

## Chapters

- Each Fundations word list is its own chapter, with its own map, bosses, story and art. **(built for Chapter 1)**
- **Every chapter stays playable forever.** A switcher on the map moves between chapters. **(planned)**
- A chapter is built and ready before its word list is loaded. Until then it shows as a grayed-out mystery ("Chapter 2: ???"). If a new list arrives before its chapter is built, the parents wait and the chapter is built first. **(planned)**
- Loading a new list in Grown-ups opens the next chapter with those words. **(planned)**

## Quests

- A quest is 10 rounds. Each round is one mini-game, chosen by the word's dots. **(built)**

| Dots | Mini-games |
| --- | --- |
| 1 | Listen and Pick, Tap It Out |
| 2 | Tap It Out, Word Builder, Listen and Pick |
| 3 | Flash and Find, Word Builder, Sentence Rescue |
| 4 to 5 | Flash and Find, Sentence Rescue, Word Builder |

- Words with fewer dots come up more often. A word appears at most twice per quest and never twice in a row. **(built)**
- **Review mix (planned):** each quest mixes in words from earlier chapters.
  - If 5 or more older words are below 4 dots: 3 review rounds.
  - If 1 to 4 older words are below 4 dots: 2 review rounds.
  - If all older words are mastered: 1 review round, picked from mastered older words.
  - Older words below 4 dots go first, lowest dots and longest unseen first.
- The rest of the quest is the current chapter's words.
- Word power (the map meter) and boss unlocks count only the current chapter's words.

## Bosses

- One boss guards each stop on a chapter's map. The last stop's boss is the chapter finale. **(built)**
- A boss unlocks when, since the last boss win, Rory has finished at least 1 quest **and** either reached that boss's word power goal or finished 4 quests. **(built)**
- At most one new boss win per day. **(built)**
- Rory cannot lose a boss battle. Every word read is a hit: 2 damage on the first try, 1 after a retry. **(built)**
- First win: +25 coins and a chapter token (a Golden Key piece in Chapter 1). Finale: +60 coins. **(built)**
- **Rematches (planned):** any boss already beaten, from any chapter, can be replayed anytime by tapping its stop on the map. A rematch uses that chapter's words, those below 4 dots first, and pays a smaller reward (10 coins). Words read in a rematch earn dots like any quest. **(today only the Chapter 1 finale can be rematched)**
- Boss battles in the current chapter also mix in older words below 4 dots, about 2 to 3 per battle. **(planned)**

## Chapter 1: Rescue Luke (built)

The Shadow Gremlin has locked Luke in his castle. Each boss beaten gives a Golden Key piece. Luke is freed only when the sixth boss falls.

| Stop | Boss | Word power goal | Hits to win |
| --- | --- | --- | --- |
| Whisper Woods | Bramble Beast | 15% | 6 |
| Sunny Shore | Fog Goblin | 30% | 7 |
| Rocky Peaks | Grumble Troll | 45% | 8 |
| Frost Valley | Ice Imp | 55% | 9 |
| Castle Gate | Mud Monster | 65% | 10 |
| Throne Room | Shadow Gremlin (finale) | 75% | 12 |

Words: city, every, family, pony, cozy, duty, active, smaller, taller, handy, longest, softest, night, carry, something, safely, bravely, remote, shyness, windy, lobby, chilly.

## Chapter 2 (planned)

Theme idea: Rory's word power has grown so strong that he is invited to a magic school. Bosses, map stops, story and art to be designed. Shown as a mystery until the next word list is loaded.

## Rewards

- Coins: 2 for a first-try answer, 1 after a retry, 1 for Tap It Out. **(built)**
- Treasure chest after every quest: about 2 in 3 give 5 to 15 coins, about 1 in 4 give a sticker, about 1 in 20 give a golden treasure (golden sticker + 20 coins). **(built)**
- Campfire grows by one for each separate day played. **(built)**
- Ideas not yet agreed: card packs, Rory's Workshop, outfits, pets, Pokémon-style names and types.

## Saved progress

- Progress is saved in each device's browser, separately per device. **(built)**
- **Nothing Rory has earned is ever lost by an update:** coins, cards, stickers, key pieces and days played carry over. Every change to the saved data includes a migration for existing saves. **(built)**

## Art

- Images live in `assets/`. The game loads `NAME.webp`, then `NAME.png`, then shows an emoji placeholder.
- Names are lowercase and exact. See `assets/README.md`.
- Art has no words in it. The game draws all text, so spelling is always correct.

## Checks before every release

1. The game loads with no errors, starting fresh and from an existing save.
2. An existing save keeps its coins, cards, stickers, key pieces and dots.
3. A full quest completes, and the chest opens.
4. Each boss state works: locked (with the right message), ready, won, next boss waits until tomorrow, finale, rematch.
5. No unlocked card is ever shown as locked.
6. Screens fit on a laptop (1024 wide), a tablet (820 wide) and a phone (390 wide).
7. After publishing, GitHub Pages reports a successful deployment.
