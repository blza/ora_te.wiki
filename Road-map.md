1. Implement partial substitution, so the result of it will be another compiled template expression.
2. Implement filters (in Twig terms) for uppercase, lowercase and init cap.
3. Implement support of PL/SQL collections in addition to ty_p and ty_m UDSs in `substitute` functions.
4. Implement helper functions producing ty_p and ty_m objects from delimited strings.
5. Enable optional throwing of an exception when not all varialbles are substituted.
6. Enable passing of variables of different types to constructor of ty_p, not only textual.
7. ? Implement support of NVARCHAR2 ?