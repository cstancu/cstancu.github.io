# Codruț Stancu

**Building Compilers & Runtime Systems**

I work on [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/) at Oracle in Zürich. I lead the development of its program analysis engine and layered images.

I’m interested in how much we can learn about a program before we run it, and what a compiler can do with that information.

[codrutstancu.com](https://codrutstancu.com/) · [CV (PDF)](https://codrutstancu.com/Codrut-Stancu-CV.pdf) · [Email](mailto:codrut.stancu@oracle.com) · [GitHub](https://github.com/cstancu) · [LinkedIn](https://www.linkedin.com/in/codrutstancu/)

## Selected work

### [The GraalVM Native Image program analysis engine](https://github.com/oracle/graal/blob/master/substratevm/src/com.oracle.graal.pointsto/src/com/oracle/graal/pointsto/PointsToAnalysis.java) · Project

Which methods can a virtual call reach if we haven’t seen all the subclasses yet? I extended Native Image’s points-to analysis to handle a partially open world. With [layered images](https://github.com/oracle/graal/issues/7626), a new subclass can appear in a later layer. With [Project Crema](https://github.com/oracle/graal/issues/11327), it can be loaded at run time.

### [A smaller attack surface with GraalVM Native Image](https://medium.com/graalvm/a-smaller-attack-surface-with-graalvm-native-image-6eed57bbde4d) · Article

A JSON request meant to set someone’s name wipes a file. In the native executable, both bugs survive, but so does the file. Closed-world analysis breaks the attack chain.

### [Scaling type-based points-to analysis with saturation](https://www.youtube.com/watch?v=cJ7ldLgQJ0E) · PLDI 2024

Some variables can point to objects of so many types that tracking each type buys us very little. In this talk I explain when we can stop and how much work that saves.

## Publications

**[SkipFlow: Improving the Precision of Points-to Analysis using Primitive Values and Predicate Edges](https://dl.acm.org/doi/pdf/10.1145/3696443.3708932)**\
David Kozak, Codrut Stancu, Tomáš Vojnar, Christian Wimmer\
*CGO 2025* · [PDF](https://dl.acm.org/doi/pdf/10.1145/3696443.3708932) · [DOI](https://doi.org/10.1145/3696443.3708932)

**[Finding Cuts in Static Analysis Graphs to Debloat Software](https://codrutstancu.com/papers/issta24main-p124-p-85f6731c5b-78970-submitted.pdf)**\
Christoph Blumschein, Fabio Niephaus, Codrut Stancu, Christian Wimmer, Jens Lincke, and Robert Hirschfeld\
*ISSTA 2024* · [PDF](https://codrutstancu.com/papers/issta24main-p124-p-85f6731c5b-78970-submitted.pdf) · [DOI](https://doi.org/10.1145/3650212.3680306)

**[Scaling Type-Based Points-to Analysis with Saturation](https://codrutstancu.com/papers/pldi24main-p251-p-89d83f7443-75213-final.pdf)**\
Christian Wimmer, Codrut Stancu, David Kozak, and Thomas Würthinger\
*PLDI 2024* · [PDF](https://codrutstancu.com/papers/pldi24main-p251-p-89d83f7443-75213-final.pdf) · [DOI](https://doi.org/10.1145/3656417) · [Talk by Codrut Stancu](https://www.youtube.com/watch?v=cJ7ldLgQJ0E)

**[Comparing Rapid Type Analysis with Points-To Analysis in GraalVM Native Image](https://codrutstancu.com/papers/3617651.3622980.pdf)**\
David Kozak, Vojin Jovanovic, Codrut Stancu, Tomáš Vojnar, and Christian Wimmer\
*MPLR 2023* · [PDF](https://codrutstancu.com/papers/3617651.3622980.pdf) · [DOI](https://doi.org/10.1145/3617651.3622980) · [Talk by David Kozak](https://www.youtube.com/watch?v=yJierMrYF3s)

**[Initialize once, start fast: application initialization at build time](https://codrutstancu.com/papers/3360610.pdf)**\
Christian Wimmer, Codrut Stancu, Peter Hofer, Vojin Jovanovic, Paul Wögerer, Peter B. Kessler, Oleg Pliss, and Thomas Würthinger\
*OOPSLA 2019* · [PDF](https://codrutstancu.com/papers/3360610.pdf) · [DOI](https://doi.org/10.1145/3360610) · [Talk by Christian Wimmer](https://www.youtube.com/watch?v=L6cGWDd3ZJc)

**[Safe and Efficient Hybrid Memory Management for Java](https://codrutstancu.com/papers/p81-stancu.pdf)**\
Codrut Stancu, Christian Wimmer, Stefan Brunthaler, Per Larsen, Michael Franz\
*ISMM 2015* · [PDF](https://codrutstancu.com/papers/p81-stancu.pdf) · [DOI](https://doi.org/10.1145/2754169.2754185) · [Talk by Christian Wimmer](https://www.youtube.com/watch?v=3JphI1Z0MTk)

**[Comparing Points-to Static Analysis with Runtime Recorded Profiling Data](https://codrutstancu.com/papers/p157-stancu.pdf)**\
Codrut Stancu, Christian Wimmer, Stefan Brunthaler, Per Larsen, Michael Franz\
*PPPJ 2014* · [PDF](https://codrutstancu.com/papers/p157-stancu.pdf) · [DOI](https://doi.org/10.1145/2647508.2647524)

**[AVid: Annotation Driven Video Decoding for Hybrid Memories](https://codrutstancu.com/papers/06507022.pdf)**\
Codrut Stancu, Luis Bathen, Nikil Dutt, Alex Nicolau\
*ESTIMedia 2012* · [PDF](https://codrutstancu.com/papers/06507022.pdf) · [DOI](https://doi.org/10.1109/ESTIMedia.2012.6507022)

## Earlier work

The points-to analysis in Native Image grew out of my work at [Oracle Labs](https://apexapps.oracle.com/pls/apex/r/labs/labs/intro) during my PhD at [UC Irvine](https://uci.edu/), where I worked with [Michael Franz](https://www.michaelfranz.com/). My [dissertation](https://escholarship.org/uc/item/2kv6w8m4) explored how to combine region allocation and garbage collection in Java.

At [Mozilla](https://www.mozilla.org/en-US/), I worked on type inference for [Shumway](https://github.com/mozilla/shumway), an ActionScript virtual machine written in JavaScript.

[View my CV (PDF)](https://codrutstancu.com/Codrut-Stancu-CV.pdf)

---

[codrut.stancu@oracle.com](mailto:codrut.stancu@oracle.com) · [Site maintenance](BUILD.md)
