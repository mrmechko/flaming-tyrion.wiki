# Concepts

Concepts are (?)

* [ont-type](#ont-type)
* [sem-feats](#sem-feats)
* [sem-frame](sem-frame)
* [syn-feats](syn-feats)
* [syn-sem](syn-sem)
* [entailments](entailments)

A concept has a unique symbol, a list of aliases, and a list of references.

The DSL contains the following non-OntType entities labelled as concepts

```xml
<concept name="abstr-obj" />
<concept name="phys-obj" />
<concept name="proposition" />
<concept name="situation" />
<concept name="time" />
<concept name="t" />
<concept name="+">
<concept name="-">
```

## ont-type

**AFAIK:** An `ont-type` is a grouping of a symbol with a list of aliases for that symbol and a list of references.