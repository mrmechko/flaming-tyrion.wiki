## Lexicon-And-Ontology

```scala
case class LexiconAndOntology(
  concepts : Map[Symbol, Concept],
  senses   : Map[List[Symbol], List[Sense]],
  morphs   : Map[Word, List[Morph]]
)
```


## Lex Entry

```scala
case class LexEntry(
  id : Symbol,
  words : List[Symbol],
  pref : Int,
  description : [Pos, AList[Feat, Disj[Symbol]]]
)
```

