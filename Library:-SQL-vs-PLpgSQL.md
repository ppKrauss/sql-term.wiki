...

##Examples
Compare the [`term_lib.score_pairs(text,text[],jsonb)`](https://github.com/ppKrauss/sql-term/blob/master/src/ini1.sql) function with this first version of `term_lib.score_pairs(text,text[],jsonb)`, that was "pure SQL",
```sql
CREATE FUNCTION term_lib.score_pairs(
	--
	-- Wrap for term_lib.score_pairs() using jsonb as input and output.
	-- Ex. SELECT * FROM term_lib.score_pairs('foo'::text, array['foo','bar','foos','fo','x'],'{"id":3333}'::jsonb);
	-- 
	text,             	-- 1. qs, query string or ref. term.
	text[],           	-- 2. list, compared terms.
	JSONB			-- 3. all other parameters (see conventions for 'cut', 'lim', etc.)
) RETURNS JSONB AS $f$
	WITH j AS( SELECT term_lib.jparams(
		$3,
		'{"cut":null,"lim":null,"sc_func":"std","sc_maxd":50,"osort":true,"otype":"l"}'::jsonb
	) AS p )
	SELECT jsonb_agg( to_jsonb(t.jj) )
	FROM  (SELECT term_lib.score_pairs_tab(
			$1, 			$2,
			(j.p->>'cut')::int, 	(j.p->>'lim')::int, 
			j.p->>'sc_func', 	(j.p->>'sc_maxd')::int, 
			(j.p->>'osort')::boolean
		       ) as jj
		FROM j
	) t,  j;
$f$ LANGUAGE SQL IMMUTABLE;
```
There are some "human readable" drawbacks, solved in a PL/pgSQL implementation, and performance issues, also solved with PL/pgSQL.