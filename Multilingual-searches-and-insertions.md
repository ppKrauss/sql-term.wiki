The search functions can use language-independent operators, as `=` and `LIKE` operators, and can use language-dependent (see note section below). The mask selects the namespaces to be searched, so, selects languages. When mask selects more than one language, each `to_tsquery()` is adapted also to that language, and all can be cached. So there are two ways to search,

* with constant language scan: when mask have only one bit.
* with dynamic language scan: when mask is a "or".

This search must be used also before each INSERT instruction, to avoid "duplicates"... But what is a duplication, is a project decision, and can be configurable:

 1. when namespace have `group_unique` property flaging (true), the search before insert is performed with a or-mask with all grouped namespaces.
 2. when namespace have `group_unique` property in false, the search before insert is performed with a one-bit-mask (so specific language, and free to repeat same term in other language).
 3. when `group_unique` is false and `group_exceptsimple` is true, the search before insert is performed with a one-bit-mask but a complementar searching (UNION) is performed for avoid duplication with "code namespaces" (`simple` language). 

## The COUNTRY-wayta example
... see [sql_mode1/nsCountry_build.sql](https://github.com/ppKrauss/sql-term/blob/master/src/sql_mode1/nsCountry_build.sql)  ... see big changes in results,  when config changes.

## NOTE

See 

```sql
WHERE (t.fk_ns&p_nsmask)::boolean 
      AND kx_tsvector @@ to_tsquery(kx_regconf,p_qs)
```
at *tlib.search_tab()* function in [sql_mode1/step3_lib.sql](https://github.com/ppKrauss/sql-term/blob/master/src/sql_mode1/step3_lib.sql).