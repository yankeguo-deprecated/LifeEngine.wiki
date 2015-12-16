* `LEGame` call `LEItem`'s `willPresent:`
  * do i18n render and evaluator render
* pass LEItem to UI delegate's `game:presentItem:`
* UI delegate call `LEGame`'s `didPresentItem:`
* `LEGame` call `LEItem`'s `didPresent:`
* `LEItem` call `LEGame`'s `advanceTowardNextItem`