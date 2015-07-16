DSL Type     | Scala equivalent | Comments|
----|----|----|
`List<T>` | `List[T]` | | 
`AList<A,B>` | | An associative list with `(A,B)` pairs (bi-directional map?)
`Hash<A,B>` | `Map[A,B]` |
`c : Conj[T]` |  | The conjunction of elements of `c` (e.g. `And[T](a,b,c)`)
`d : Disj[T]` |  | The disjunction of elements of `d` (e.g. `Or[T](a,b,c)`)
`x : A | B` | `Either[A,B]` |  |
`m : Maybe[T]` | `Option[T]` |  |
`s : Symbol` | `case class` |  |


## Conjunctions and Disjunctions

**Will says:**
*Conjunctions and Disjunctions of concepts are themselves concepts of the same type. They can be named, defined, related to other concepts, and used in restrictions. `Conj` is implemented with inheritance by an appropriately-typed concept with empty slots, and `Disj` is implemented with lists starting with OR. Feature/map lists can be merged as appropriate.*

Values that can be used in conjunctions are monoid-able.  Disjunction behavior is still a little unclear to me.  I think it translates to 'one-of'.  Depending on how it's used, that means `Symbol` could be more typed (i.e. `Symbol @@ Word`).  However, this has the down side of not being able to hold multiple types in the same list (without `shapeless`, which I don't want).  Alternatively, something like `EndsWith[T]` [refined](https://github.com/fthomas/refined) could work