 
Synonyms are words that have the same or nearly the same meaning, and their organization are scope of the project.

Homonyms are words that are spelled the same, but have different meanings. They aren't scope of the project. 

----

## Guard against homonyms ##
At [step2_struct.sql](https://github.com/ppKrauss/sql-term/blob/master/src/sql_mode1/step2_struct.sql) there are two constraints to avoid insertion of homonyms in the database: 

* the `UNIQUE(fk_ns,term)` in the `tstore.term`, avoid intra-namespace homonyms.

* the *TRIGGER* function `tstore.input_term()`  checks something like `SELECT term, fk_canonic, COUNT(*) as n` having  `count(*)>1` in  the scope of the namespace group (see mask of `tlib.basemask()` function), avoiding namespace-group homonyms.

