LifeEngine currently support these kinds of evaluations:

* `${TYPE::KEY}` get the string value of `KEY` with type `TYPE`, currently only `context` type supported.
  * `${context::KEY}`, object for key in context
  * `${scene::current}`, identifier of current scene
* `@{KEY}` queries current `LEI18n` for localized string of `KEY`