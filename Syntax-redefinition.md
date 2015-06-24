# Syntax redefinition

There's an option with `ora_te` to define the syntax you prefere to use. 

If you don't like or can't use default syntax that uses `$` as placeholder denotation of numbered placeholders and `{$` and `}` as a denotation for named placeholders (or even you don't like `{%` and `%}` that enclose control structures) you can always redefine it by supplying `a_ph_start`, `a_ph_end`, `a_const_ph_start` and `a_const_ph_end` arguments while calling `compile_...` functions.

But adding up to 4 parameters in each call is tedious.

That's why there's an easy option to define new syntax by creating your own proxy object, that will redefine syntax for all calls. 

Here's the listing for ty_te_twig_proxy UDT.

```plsql
create or replace type ty_te_twig_proxy force as object (
  c_ number(1, 0)
  , CONSTRUCTOR FUNCTION ty_te_twig_proxy ( SELF IN OUT NOCOPY ty_te_twig_proxy ) RETURN SELF AS RESULT
  , member function compile_numbered( a_template_string in clob
      , a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}'
      , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te      
  , member function compile_named( a_template_string in clob
      , a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}'
      , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te                  
  , member function substitute( a_string in clob, a_numbered_replacements ty_p, a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}' ) return clob
  , member function substitute( a_string in clob, a_named_replacements ty_m, a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}' ) return clob
);
/
create or replace TYPE BODY TY_TE_TWIG_PROXY AS

CONSTRUCTOR FUNCTION ty_te_twig_proxy ( SELF IN OUT NOCOPY ty_te_twig_proxy ) RETURN SELF AS RESULT AS
BEGIN
  RETURN;
END ty_te_twig_proxy;

member function compile_numbered( a_template_string in clob
    , a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}'
    , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te AS
BEGIN
  RETURN ty_te.compile_numbered( a_template_string, a_ph_start, a_ph_end, a_constr_ph_begin, a_constr_ph_end );
END compile_numbered;

member function compile_named( a_template_string in clob
    , a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}'
    , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te AS
BEGIN
  RETURN ty_te.compile_named( a_template_string, a_ph_start, a_ph_end, a_constr_ph_begin, a_constr_ph_end );
END compile_named;

member function substitute( a_string in clob, a_numbered_replacements ty_p, a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}' ) return clob AS
BEGIN
  RETURN pk_te.substitute( a_string, a_numbered_replacements, a_ph_start, a_ph_end );
END substitute;

member function substitute( a_string in clob, a_named_replacements ty_m, a_ph_start in varchar2 := '{{', a_ph_end in varchar2 := '}}' ) return clob AS
BEGIN
  RETURN pk_te.substitute( a_string, a_named_replacements, a_ph_start, a_ph_end );
END substitute;

END;
/
```

Note that default argument values for compile functions differ from original. 

This twig syntax proxy is then injected into PK_TE package like
```plsql
create or replace PACKAGE PK_TE AS 
--- ...
  function twig return ty_te_twig_proxy; 
--- ...  
END PK_TE;
/
create or replace PACKAGE BODY PK_TE AS 

g_twig_syntax_proxy ty_te_twig_proxy;
-- ...
function twig return ty_te_twig_proxy as 
begin
  if g_twig_syntax_proxy is null then
    g_twig_syntax_proxy := ty_te_twig_proxy();
  end if;
  return g_twig_syntax_proxy;
end;
END PK_TE;
/
```
So we can call 
```plsql
v_te := pk_te.twig().compile_named( 'a {{table_name}}' );
```
without providing values for placeholder denotation arguments.

## Supported syntaxes

Out of the box there three syntax proxyes that can be accessed through pk_te package. They are

- twig
- django
- old

Django syntax is just an alias for Twig.

The old syntax provides access to old compile functions that support old syntax for loop constructs. See [Old syntax for loops](https://github.com/blza/ora_te/wiki/Old-syntax-for-loops)
