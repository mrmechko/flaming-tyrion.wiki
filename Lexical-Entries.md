```scala
case class LexicalEntry(
  id : Symbol,
  words : List[Symbol],
  pref : Int,
  description : [Pos, Alist[Feat, Disj[Symbol]]]
)
```

