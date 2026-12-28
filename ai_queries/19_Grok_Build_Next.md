You have been helping me with a project to implement a Javascript code library for the CITE Architecture. The project is in a repository at: <https://github.com/Eumaeus/cite-architecture.js>.

The point of all of this work is to enable building cool, useful, stable, and reproducible applications in Javascript for sharing, presenting, browsing, and analyzing digital editions of texts, on a foundation of self-describing plain-text libraries.

In that repository, the directory `ai_queries` has a record of (my side of) our conversation thus far. 

The API documentation, evolving as the code is built, is at `apis.md`.

Our last conversation was at <https://x.com/i/grok/share/6e13f8a7670b486c87a4c319dfed858f>.

We had gotten to the point of having working code in `js/ctslibrary.js`, passing initial tests in `js/test-ctslibrary.js`.

I am gradually building tests for `CtsLibrary`.

## New Task

Now that I have leveled-up with Grok Build, I would value guidance on how to proceed.

I am closing in on the documentation for CITE2-URNs, and code and tests therefor. 

I need to document the overall CEX format.

I need to document how CITE-Relations work.

The last addition to the spec was "CITE Data Models", which was a way of adding additional information about CITE-Collections. [Neel Smith](https://github.com/neelsmith) has his own stuff. I was mostly using this to identify `text` properties that have specific formats. A property of a CITE collection that is `text` *might* be JSON, or Markdown, or GeoJSON, or HTML. CITE Data Models was my way, perhaps not fully thought through, of identifying that. The idea was that it would fail gracefully… if an app did not know about CITE Data Models, it would just pass the property value along as text. If it was aware, it could process Markdown, resolve GeoJSON to a map, or whatever.

Always, the idea of CEX is to be the "Voyager Golden Record", a self-describing, self-contained library of interrelated humanist data.

I am ready to do the work of writing the API, as I have been doing, with frequent editorial input from you.