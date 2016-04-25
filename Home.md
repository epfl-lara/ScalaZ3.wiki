ScalaZ3 is a library to use the [Z3 SMT Solver](http://research.microsoft.com/en-us/um/redmond/projects/z3/) with the [Scala programming language](http://www.scala-lang.org). It is developed primarily at [EPFL](http://www.epfl.ch), but contributions from everyone are welcome.

The API for ScalaZ3 is available at [[http://lara.epfl.ch/~psuter/ScalaZ3/api/]]. Some older documentation is also hosted at EPFL on [this page](http://lara.epfl.ch/w/ScalaZ3).

A paper (system description) describes some implementation details and was presented at [CADE 2011](http://cade23.ii.uni.wroc.pl/). The reference is:

> Ali Sinan Köksal, Viktor Kuncak, and Philippe Suter. _Scala to the Power of Z3: Integrating SMT and Programming_. CADE 2011, pp. 400-406.

A Java API binding has since been published in the [https://github.com/Z3Prover/z3](Z3 repository). This binding relies on Java finalizers to perform GC which is unfortunately unreliable for our use cases. ScalaZ3 3.0 tries to get the best of both worlds by relying on the automatically generated (and hopefully maintained) JNI binding provided by Z3 but relies on a free-buffer for more predictable GC.