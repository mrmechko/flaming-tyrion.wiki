## Lexicon-And-Ontology

```scala
case class LexiconAndOntology(
  concepts : Map[Symbol, Concept],
  senses   : Map[List[Symbol], List[Sense]],
  morphs   : Map[Word, List[Morph]]
)
```


## Lexicon Entry

```scala
case class LexicalEntry(
  id : Symbol,
  words : List[Symbol],
  pref : Int,
  description : [Pos, Alist[Feat, Disj[Symbol]]]
)
```

