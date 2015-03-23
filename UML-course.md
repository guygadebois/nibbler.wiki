#Tutorial 
http://www.objectmentor.com/resources/articles/umlClassDiagrams.pdf

#Cheat sheet
http://www.loufranco.com/wp-content/uploads/2012/11/cheatsheet.pdf

#Differences between Association, ~~Agregation~~ and Composition

*following http://aviadezra.blogspot.fr/2009/05/uml-association-aggregation-composition.html advices*

##Association
- Weak Association (**simple arrow** *optionally labeled "Association"*): one of its methods includes parameter of ClassB instance, or returns instance of ClassB. 
- Strong Association (**cardinal arrow**): holds reference to ClassB instance

##~~Agregation~~
Martin Fowler suggest that the aggregation link should not be used at all because it has no added value and it disturb consistency, Quoting  Jim Rumbaugh "Think of it as a modeling placebo".

##Composition
ClassA is deleted then ClassB is also deleted as a result. (**full diamond**)

*The composition link shows that a class (container, whole) has exclusive ownership over other class/s (parts), meaning that the container object and its parts constitute a parent-child/s relationship.*

*Unlike association and aggregation, in the composition relationship, the composed class cannot appear as a return type or parameter type of the composite class,  thus changes in the composed class cannot be propagated to the rest of the system. Consequently, usage of composition limits complexity growth as the system grows.*

#UML Symbols
    + (public) 
    - (private)
    # (protected)
