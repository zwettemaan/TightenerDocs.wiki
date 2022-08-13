Make `var` and `let` work like JavaScript (e.g. scan whole scope and subscopes before running).

`do{}while(cond);`

`yield()` call in extendScript

`evalExtendScript()` instruments code and adds `yield()` calls around `;` and so on

Create instrumented copies of script files - e.g. jsx -> jsxi (instrumented). Each `yield()` call has a unique id, and Tightener collects stats (how often called...). Based on stats, jsxi -> jsxo (optimized) with less `yield()` calls

Command line script `launch <coordinatorshorthand>`