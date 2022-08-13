scriptArgs: pass command line arguments from `rre` or `rrt` into scripts

Make `var` and `let` work like JavaScript (e.g. scan whole scope and subscopes before running).

`do{}while(cond);`

`yield()` call in extendScript

`evalExtendScript()` instruments code and adds `yield()` calls around `;` and so on

Create instrumented copies of script files - e.g. jsx -> jsxi (instrumented). Each `yield()` call has a unique id, and Tightener collects stats (how often called...). Based on stats, jsxi -> jsxo (optimized) with less `yield()` calls

Command line script `launch <coordinatorshorthand>`

Illustrator plug-in

Add Tightener as a DLL into the ExtendScript engine, so all ExtendScript-enabled apps can interact with Tightener, even without plugins

Add Tightener into the PHP interpreter so we can call Tightener directly from web server PHP code and interact with a remote InDesign Server by way of Tightener

Add Tightener into the Python interpreter

Add Tightener into UXP

Gateway coordinators to provide cron service (run job once or recurring). Jobs can be added to config.ini

Gateway coordinators to provide triggering service (run job when trigger is detected). Triggers can be added to config.ini

Gateway coordinators to provide sync monitoring services (e.g. for DropBox, OneDrive,...) to trigger jobs when sync is complete

