## Unreleased

* Bumped the pinned `spiffing-dart` git revision to pick up its port of
  NATO STANAG 4774 improvements (new `CreationDateTime`/`ReviewDateTime`/
  `OriginatorID`/`PrivacyMark` fields on `Label`/`Clearance`, case-insensitive
  classification/category name lookups, and additional NATO XML
  parsing/writing support). Purely additive on the `spiffing` side, so no
  changes were needed in `flutter_spiffing`.
* Bumped the pinned `spiffing-dart` git revision to pick up its internal
  migration to the `xml` package's `namespaceUri` API (and the accompanying
  `xml`/`test`/`lints` dependency bumps). No public API changes, so no
  changes were needed on this side.
* The `spiffing` dependency is now a `git` dependency pointing at the
  [`spiffing-dart`](https://github.com/dwd/spiffing-dart) repository,
  instead of a filesystem `path` dependency on a sibling checkout.
* `TagSetPicker`/`TagCategoryPicker` now hide categories, tags, and whole
  tag sets that the current classification excludes outright (via the
  SPIF's `excludedClass` rule), instead of merely disabling their chips.
  A category that's only blocked by the label's *other* selected
  categories still shows up disabled, as before. This relies on the new
  `Category.excludesClassification` accessor added to `spiffing-dart`.

## 0.0.1

* Initial release: `LabelEditor` and its building-block widgets
  (`ClassificationSelector`, `TagSetPicker`/`TagCategoryPicker`/
  `CategoryChip`, `MarkingPreview`, `ClearanceIndicator`) for building a
  security-label editor/picker UI on top of the `spiffing` library.
