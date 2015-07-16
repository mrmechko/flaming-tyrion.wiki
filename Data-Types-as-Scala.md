DSL Type     | Scala equivalent | Comments|
----|----|----|
`List<T>` | `List[T]` | | 
`AList<A,B>` | | An associative list with `(A,B)` pairs (bi-directional map?)
`Hash<A,B>` | `Map[A,B]` |
`c : Conj[T]` |  | The conjunction of elements of `c` (e.g. `And[T](a,b,c)`)
`d : Disj[T]` |  | The disjunction of elements of `d` (e.g. `Or[T](a,b,c)`)
`x : A | B` | `Either[A,B]` |  |
`m : Maybe[T]` | `Option[T]` |  |
`s : Symbol` | `case class` or `Symbol` |  |

## Scala's `Symbol` type

Scala has a `Symbol` case class, initialized with either `'symbolName` or `Symbol("symbolName")`.  This provides a unique symbol throughout.  Symbols may be tagged for type-safety if necessary (or convenient).  

## Conjunctions and Disjunctions

**Will says:**
*Conjunctions and Disjunctions of concepts are themselves concepts of the same type. They can be named, defined, related to other concepts, and used in restrictions. `Conj` is implemented with inheritance by an appropriately-typed concept with empty slots, and `Disj` is implemented with lists starting with OR. Feature/map lists can be merged as appropriate.*

Values that can be used in conjunctions are monoid-able.  Disjunction behavior is still a little unclear to me.  I think it translates to 'one-of'.  Depending on how it's used, that means `Symbol` could be more typed (i.e. `Symbol @@ Word`).  However, this has the down side of not being able to hold multiple types in the same list (without `shapeless`, which I don't want).  Alternatively, something like `EndsWith[T]` [refined](https://github.com/fthomas/refined) could work

## Implementations

### `AList[A,B]`

A naive solution to `AList[A,B]` would be add a couple methods to the `List` class in scala with two new operators : `getLeft(a : A)` and `getRight(b : B)`.  Of course, this depends on how long `ALists` can be and how often they're searched.

```scala
class AList[A,B](self : List[(A,B)]) {
  def <?|(a:A) = self.filter(_._1 == a).headOption
  def ?>(b:B) = self.filter(_._2 == b).headOption
}
//defined class AList

implicit def alist[A,B](self : List[(A,B)]) = new AList(self)
//warning: there was one feature warning; re-run with -feature for details
//alist: [A, B](self: List[(A, B)])AList[A,B]

scala> val l = List((1, "a"), (2, "b"))
l: List[(Int, String)] = List((1,a), (2,b))

scala> l <?| "b"
res6: Option[(Int, String)] = Some((2,b))

scala> l |?> 1
res7: Option[(Int, String)] = Some((1,a))

class AListOps[A](a : A) {
  def <?(l : AList[A,_]) = l @| a
}
//defined class AListOps

implicit def toAListOps[A](a : A) = new AListOps[A](a)
//warning: there was one feature warning; re-run with -feature for details
//toAListOps: [A](a: A)AListOps[A]

scala> 1 <? l
res8: Option[(Int, String)] = Some((1,a))
```