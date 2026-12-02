# FortuneBound

**A marketplace-first mobile RPG where the gear you earn in combat becomes stock for a player-run economy.**

I’m **Ali Enver Yılmaz**. I built FortuneBound from the game design and React Native app through the Firebase backend, economy tooling, and iOS beta delivery.

[Product website](https://fortunebound.app/en/) · [iOS beta on TestFlight](https://testflight.apple.com/join/FwS9PNVU)

## What players do

Players time taps and directional swipes to fight enemies and clear bosses. Combat earns gold and chests. Players can equip, upgrade, salvage, or list the gear they find. The marketplace shows comparable prices to help sellers price their items, and completed equipment trades contribute to the weekly Merchants’ League.

<p>
  <img src="farm-combat.png" alt="Stage 47 boss combat with numbered tap and directional swipe cues" width="180">
  <img src="chest-reward.png" alt="Mythic Heart of the Storm revealed from a chest in English" width="180">
  <img src="marketplace.png" alt="Trade listings for Common, Uncommon, and Epic swords" width="180">
  <img src="ranked.png" alt="Merchants’ League ranks showing Baron, Master, and Diamond divisions" width="180">
</p>

## Engineering decisions

**Settle a sale once, even when two buyers race.** Listing a piece of equipment moves it into escrow. A single Firestore transaction checks that the listing and price are still valid, debits the buyer, credits the seller, and transfers the item. If two players buy the same listing, only one transaction can close it. Expired listings return escrowed items, and retried requests reuse their recorded outcome.

**Keep combat responsive through network interruptions.** The app gives immediate feedback for taps and swipes while the server validates progress and awards loot. An account-scoped journal persists pending combat reports across restarts. Versioned reports let the backend process pending progress from earlier app versions without awarding the same kill twice.

**Keep fast-changing state local to the screen that needs it.** Marketplace pages keep their order as live listings change, so a row stays where a player expects it while they compare prices. Combat updates are isolated from the rest of the app. In one regression test, 240 hit updates reached the combat screen while triggering zero inventory, loadout, or achievement renders.

## Scope and release

- **Mobile** · React Native CLI, TypeScript, and i18next. English and Turkish throughout the app.
- **Backend** · Firebase Authentication, Cloud Firestore, and Cloud Functions. The server owns gold, inventory, rewards, and market settlement.
- **Economy** · 400 base equipment items across 10 rarities, 5 families, and 8 slots. Seeded simulations and automated checks help catch balance regressions when catalog values change.
- **Verification** · The November 2026 iOS beta release was validated with 1,715 app tests, 293 Cloud Functions unit tests, and native iOS Simulator scenarios. I archived, signed, and distributed the build through TestFlight.

The application source is private. This repository is the public product and engineering case study.
