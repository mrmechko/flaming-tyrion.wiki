DSL Type     | Scala equivalent | Comments|
----|----|----|
`List<T>` | `List[T]` | | 
`AList<A,B>` | | An associative list with `(A,B)` pairs
`Hash<A,B>` | `Map[A,B]` |
`c : Conj[T]` |  | The conjunction of elements of `c` (e.g. `And[T](a,b,c)`)
`d : Disj[T]` |  | The disjunction of elements of `d` (e.g. `Or[T](a,b,c)`)
`x : A | B` | `Either[A,B]` |  |
`m : Maybe[T]` | `Option[T]` |  |
`s : Symbol` | `case class Symbol(name : String)` |  |