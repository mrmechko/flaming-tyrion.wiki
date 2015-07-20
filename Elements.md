This page is being replaced by Classes which provides a translation of the lisp classes into scala case classes

## Relation:

```scala
case class Relation(
  to    : Concept,
  from  : Concept,
  label : Symbol //can be inherit or overlap
)
```

**Example:**  The relations in the xml below map roughly to:
```scala
List(
  Relation('ont::event, 'ont::abnormality, 'inherit),
  Relation('wn::|abnormality%1:04:00, 'ont::abnormality, 'overlap), 
  Relation('wn::|irregularity%1:04:00, 'ont::abnormality, 'overlap)
)
```

```xml
<concept name="ont::abnormality">
 <relation label="inherit">
  ont::event
 </relation>
 <relation label="overlap">
  wn::|abnormality%1:04:00|
  wn::|irregularity%1:04:00|
 </relation>
 ...
</concept>
```

**Question:** Do `relation`s nested within sub-classes of concept (e.g. `sem-frame`) ever map to other `ont-type` concepts or do they only map to templates?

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