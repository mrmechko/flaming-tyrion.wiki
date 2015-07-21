# Classes
* Provenance
* InputText
* Concept
  * Concept trait
  * ConceptCore
  * SemFrames
  * SemFeats
  * Entailment
  * Semantics
  * SynSem
  * SynFeats
  * Syntax
  * Sense
* Relation
* RoleRestrMap
* SynSemMap
* MorphMap
* BaseWord
* Word
* Lexicon

### Provenance
Where a concept, relation, or input-text came from.
```scala
case class Provenance(
  name : Symbol, //the name of the annotator or resource (not including version),
  version : Option[String], //the version of the resource
  filename : Option[String], //the name of the specific file within the resource (should be nil if there is only one file)
  recordNumber : Option[String], //the index of the record within the file (byte number, line number, sentence number, etc.; resource-specific)
  further : ? //further provenance info, specifying where the named resource got its information from
)
```

### Input Text

```scala
case class InputText ( //A chunk of text (usually a sentence) to be used as input to the parser.
  text : String, //the text itself
  provenance : Option[Provenance],
  lattice : List[Message], //a list of TextTagger-like messages to the parser
  lfRoot : Symbol, //the ID of the root term in lf-terms.
  lfTerms: List[LFTerm], //the list of LF terms output by the gloss system.
  syntaxTree : SyntaxTree //the syntax tree output by the gloss system.
)
```

```scala
trait Concept {
  def core : ConceptCore
}
  /** 
   *  Building this as a trait is actually quite a pain since each concept would have to implement it.
   *  Instead, define a case class ConceptCore which each concept must have
   *  An abstract top-level concept class. Different aspects of lexical concepts
   *  are their own subclasses, which may be aggregated or inherited from to form
   *  completely defined concepts and (with morphs) senses.
   **/
case class ConceptCore(
   name : Symbol, //the name of the concept
   //?? (intern (symbol-name (gensym "C")) :lexicon-data))
   aliases : Symbol, //alternative names for the concept
   references : (or (cons concept t) standard-object)),
   //conses and non-relation class instances that contain references to this concept (used when merging concepts for newly-discovered aliases)
   definitions : List[InputText], //textual definitions of the concept
   examples : List[InputText] //examples of the concept in context
   out : List[Relation] //the list of relations where this is the source
   in : List[Relation]  //the list of relations where this is the target
   provenance : Option[Provenance]
)
```

### Relation

```scala
case class Relation (
  /**
   *  A labeled, directed link between two concepts.
   *  Is the whole Option[Disj[Concept]] thing necessary?
   **/
  source : Option[Disj[Concept]]
  label : Symbol //NOTE: may be :inherit, :overlap, :subtype-of, :nominalization
  target : Option[Disj[Concept]]
  provenance : Option[Provenance]
)
```

### Role-Restr-Map
```scala
  /**
   *  A semantic role and a restriction of the concepts that may play that role.
   **/
case class RoleRestrMap(
  roles : List[SemRole], // the semantic role name(s)"
  restriction : Disj[Conj[Concept]], //"the concept restricting what may play that role"
  optional : Boolean //"t if a player of this role is not required to be present"
)
```

### SemFrame
```lisp
(defclass-simple sem-frame (concept)
  "A semantic frame."
  maps : List[RoleRestrMap]
)
```

### SemFeats
```lisp
(defclass-simple sem-feats (concept)
  "Legacy semantic features."
  ((feats sem-feat) features "" nil))
```

### Entailments
```lisp
(defclass-simple entailments (concept)
  "A list of entailment rules applicable to a concept, as strings."
  ((list-of string) rules "" nil))
```

### Semantics
```lisp
(defclass-simple semantics (concept)
  "A grouping of semantic concept parts with no syntactic parts."
  ((maybe-disj sem-frame) sem-frame)
  ((maybe-disj sem-feats) sem-feats)
  ((maybe-disj entailments) entailments)
  )
```

### SynSemMap
```lisp
(defclass-simple syn-sem-map ()
  "(see slot docs)"
  (syn-arg syn-arg "the syntactic argument name")
  (syn-cat syn-cat "the POS/phrase tag of the argument")
  ((maybe (maybe-disj symbol)) head-word
   "the head word of the argument (often the preposition when syn-cat is PP)"
   nil)
  ((maybe sem-role) sem-role "the semantic role played by the argument" nil)
  (boolean optional "t if this argument is not required to be present" t)
  )
```

### SynSem
```lisp
(defclass-simple syn-sem (concept)
  "A syntactic frame with maps from syntactic arguments to semantic roles"
  ((list-of syn-sem-map) maps "a single map from an argument to a role" nil)
  )
```

### SynFeats
```lisp
(defclass-simple syn-feats (concept)
  "a simple feature/value map used by the grammar"
  ((feats syn-feat) features "" nil))
```

### Syntax
```lisp
(defclass-simple syntax (concept)
  "A grouping of syntactic concept parts with no semantic parts."
  ((maybe-disj syn-sem) syn-sem)
  ((maybe-disj syn-feats) syn-feats)
  (list template-call "the template name and arguments that returned this syntax, if any" nil)
  )
```

### Word
```lisp
(defclass-simple word ()
  "A word or multiword expression."
  (symbol first-word "the first or only word")
  ((list-of symbol) remaining-words "all the words except the first and the particle" nil)
  ((maybe symbol) particle "the separable part of certain verbs" nil)
  )
```

### MorphMap
```lisp
(defclass-simple morph-map ()
  "(see slot docs)"
  (syn-feats syn-feats "syntactic features implied by this form of the word" nil)
  (word morphed "the inflected form")
  )
```

### Morph
```lisp
(defclass-simple morph ()
  "A set of inflected forms for a particular word and part of speech."
  (pos pos)
  ((list-of morph-map) maps "" nil)
  ((list-of (cons symbol list)) irregularities
   "Lisp forms describing how this morph is different from the default for this POS and base word."
   nil)
  )
```

### `BaseWord(w : Word)`
```lisp
(defun base-word (m)
  "Get the 'morphed' word that is actually the base form (assuming there is one)."
    (declare (type morph m))
  (let ((required-feats
          (case (pos m)
            (N '((agr |3S|)))
            (V '((vform base)))
            (otherwise '((form none)))
	    )))
    (morphed
      (find-if
        (lambda (mm)
	  (when (syn-feats mm)
	    (null (first (nth-value 2
		(unify-feats required-feats (features (syn-feats mm))))))))
	(maps m)
	))))
```

### Sense
```lisp
(defclass-simple sense (concept)
  "A concept with all the parts, plus a morph."
  (morph morph)
  ((maybe-disj syntax) syntax)
  ((maybe-disj semantics) semantics)
  )
```

### LexiconAndOntology
```lisp
(defclass-simple lexicon-and-ontology ()
  "A database of words, concepts, and relationships among them."
  ((hash :to concept) concepts
   "Map from concept names to instances of the concept class."
   (make-hash-table :test #'eq)
   )
  ((hash :from (list-of symbol) :to (list-of sense)) senses
   "Map from lists of word symbols to senses of those words. Senses are mapped
    from their first words as well as their full multiwords, and particle verbs
    are also mapped from a version without the particle. Morphed versions of
    all of these are also mapped."
   (make-hash-table :test #'equalp)
   )
  ((hash :from word :to (list-of morph)) morphs
   "Map from base-form word objects to default morphs for those base forms."
   (make-hash-table :test #'equalp)
   )
  )
```