One of Ferrit's [selling points](https://github.com/ferritreader/ferrit/wiki/FAQ#what-are-the-advantages-to-using-ferrit-over-reddit) its lightness in comparison to Reddit's web interface. This page will compare the amount of time and data required to load a page in full on either service.

Last tested on Oct 11, 2022; results from [yellowlab tools](https://yellowlab.tools/), and courtesy of [@shruuub](https://github.com/shruuub). Note that Libreddit, and not Ferrit, it tested, since Ferrit at the time of this test had not yet been released.

|                        | [Libreddit](https://yellowlab.tools/result/gediwc3w6o)|[Reddit](https://yellowlab.tools/result/gediwsbyi4)|
|------------------------|---------------|-------------|
| Requests               | 58            | 175         |
| Resource Size (card ui)| 4.53 MB       | 9.37 MB     |
| JS execution time      | **61 ms**     | **1915 ms** |