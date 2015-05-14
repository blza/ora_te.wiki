# What is ora_te?
ora_te is a simple PL/SQL project consisting of UDTs and a package that together enable one to work with templates inside varchar2 or clob varibles and literals the way one usually does in PHP.

So say we can have varchar2 value `'String with {$template}'` and with the help of ora_te we can substitute a value `'marvelous template'` instead of placeholder resulting in a new value `'String with marvelous template'`.

#Working through example code
The easiest way to understand how to work with ora_te is by working through an example code.
```plsql
declare
  v_te_num ty_te;
  v_te_name ty_te;
  procedure print( a in varchar2 ) as 
  begin
    dbms_output.put_line( a );
  end;
begin
  -- working with compiled versions of template expressions

  v_te_num := ty_te.compile_numbered( '$1-$2-$3 $1-$2-$4' );
  print( pk_te.substitute( v_te_num, ty_p( 'Ob', 'la', 'di', 'dah' ) ) );
  print( pk_te.substitute( v_te_num, ty_p( 'Be', 'bapa', 'lupa', 'baby' ) ) );

  v_te_name := ty_te.compile_named( 'I''ve been {$what} you {$when}.' );
  print( 
    pk_te.substitute( 
      v_te_name, ty_m(
        ty_p( 'what', 'missing' )
        , ty_p( 'when', 'lately' ) 
      ) 
    )  
  );
  print( 
    pk_te.substitute( 
      v_te_name, ty_m(
        ty_p( 'what', 'dreaming of')
        , ty_p( 'when', 'at night' ) 
      ) 
    )  
  );

  -- substitution through direct calls of pk_te.substitute functions

  print( pk_te.substitute( '$1-$2-$3 $1-$2-$4', ty_p( 'Ob', 'la', 'di', 'dah' ) ) );
  print( 
    pk_te.substitute( 
      'I''ve been {$what} you {$when}.', ty_m(
        ty_p( 'what', 'missing' )
        , ty_p( 'when', 'lately' ) 
      ) 
    )  
  );
end;
```
As you might guessed we will get the following in the DBMS_OUTPUT
```
Ob-la-id Ob-la-dah
Be-bapa-lupa Be-bapa-baby
I've been missing you lately.
I've been dreaming of you at night.
Ob-la-id Ob-la-dah
I've been missing you lately.
```

##Two ways to work with template expressions
We've just seen two ways to work with ora_te
- Through creating compiled template expression of type `ty_te` and then passing instances of it to `pk_te.substitute functions`.
- Or by calling `pk_te.substitute` functions directly passing template expressions as varchar2 or clob values.

First way is good and efficient when you plan to reuse the same compiled template expression several times during the invocation of your PL/SQL logic, say in a loop.

Second one is good when you want to substitute the values instead of placeholders once in a while.

##Two types of placeholders 
As you may mentioned there are two types of placeholders in the example code
- templates with numbered placeholders `'I have $1 today'`
- templates with named placeholders `'I have {$what} today'`

Note that numbered placeholders always start with 1, not 0.

##How exactly should I work with compiled template expressions?
To get the instance of compiled template expression (UDT `ty_te`) call one of it's static functions
```plsql
 STATIC FUNCTION TY_TE COMPILE_NUMBERED(A_TEMPLATE_STRING IN CLOB, 
                                        A_PH_START IN VARCHAR2 DEFAULT '$') RETURN TY_TE
```
if we are searching for numbered placeholders in string or 
```plsql
 STATIC FUNCTION TY_TE COMPILE_NAMED(A_TEMPLATE_STRING IN CLOB, 
                                     A_PH_START IN VARCHAR2 DEFAULT '{$', 
                                     A_PH_END IN VARCHAR2 DEFAULT '}') RETURN TY_TE
```
if we are searching for named ones.

These functions return the instance of `ty_te` with internal representation of parsed template expression that consists of string parts and placeholders that can be efficiently replaced with desired values later. 

**If no placeholders were found in string (ones we are haunting for) `null` is returned.**

Resulting instance should be passed to appropriate `pk_te.substitute` function to substitute values instead of placeholders.

Note, that in the example we reused the same instances of `ty_te` twice in a row and it was done without overhead of parsing the same template string multiple times.

## And what about those direct calls to pk_te.substitute functions?
We can bypass the creation of `ty_te` instance and directly call one of two `pk_te.substitute` functions
```plsql
CLOB SUBSTITUTE(A_STRING IN CLOB, 
                 A_NUMBERED_REPLACEMENTS IN P, 
                 A_PH_START IN VARCHAR2 DEFAULT '$') RETURN CLOB
```
if we want to search and replace numbered placeholders, and
```plsql
CLOB SUBSTITUTE(A_STRING IN CLOB, 
                 A_NAMED_REPLACEMENTS IN M, 
                 A_PH_START IN VARCHAR2 DEFAULT '{$', 
                 A_PH_END IN VARCHAR2 DEFAULT '}') RETURN CLOB
```
if we are to work with named placeholders.

## What are those ty_p and ty_m you are passing to substitute functions?
###ty_p
`ty_p` is a kind of syntactic sugar for substituting numbered parameters instead of placeholders. So first elements is substituted instead of `$1` placeholder, second instead of `$2` and so on. 

Formally `ty_p` is an SQL-level UDT defined as a `table of clob`.

*Passing `ty_p` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for numbered placeholders. Otherwise `pk_te.substitute` will throw an exception.*

###ty_m
`ty_m` is a kind of syntactic sugar for substituting named parameters instead of placeholders in key-value manner. 

Formally `ty_m` is an SQL-level UDT defined as `table of ty_p` so we can easily define key-value pairs:
```plsql
ty_m( ty_p( 'key1', 'value1' ), ty_p( 'key2', 'value2' ), ... )
```
So `value1` is substituted instead of `{$key1}` placeholder and so on. 

*Passing `ty_m` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for named placeholders. Otherwise `pk_te.substitute` will throw an exception.*

**NB: If the placeholder is present in template expression, but is missing from `p` or `m` it will be replaced with empty string**


# What else should I know?
## Denotation of placeholders
You can use any characters or strings to denote the beginning and the end of placeholder, so say instead of `$` we could use `?` resulting in `'I have ?1 today'` or `{{` and `}}` for named placeholders resulting in `'I have {{what}} today'`.

**You though can not use empty strings instead of `a_ph_start`, `a_ph_end`**

You can provide denotation strings when calling `ty_te.compile_...` functions or `pk_te.substitute` functions.

## Invocation from SQL statements
As ty_p, ty_m and ty_te are SQL-level types, template expression compilation and invocation of substitute commands can be done from SQL statements
```sql
with o as (
  select ty_te.compile_numbered( '$1 $2, i''m #$3!' ) te from dual
)
select pk_te.substitute( o.te, ty_p( 'Hi', 'there', rownum ) )
from all_objects, o
where rownum < 10
```

## Deciding between compiled ty_te and direct call
Profiling shows that it's cost effective to use compiled instances of `ty_te` if you plan to reuse them 3 and more times during one invocation of PL/SQL logic.

Consider using compiled instances of `ty_te` for some kind of template expressions caching mechanism if you are to implement one.

There's a way to efficiently reuse compiled template expression inside PL/SQL packages with the help of package level variables and without compromising readability.
```plsql
create or replace package body pk_tst as
  g_te ty_te;
  procedure efficient_reuse_of_te as 
  begin
    if g_te is null then
      g_te := ty_te.compile_numbered( 'Your large template $1' );
    end if;
    pk_te.substitute( g_te, ty_p( 'here' ) );
  end;
end;
```
If you use this technique remember that package level variables eat PGA.

## Adding more sugar
By creating synonyms for ty_p and ty_m, you can add even more syntactic sugar to your code
```plsql
v_clob := pk_te.substitute( 
  v_te
  , m( 
    p( 'key1', 'value1' )
    , p( 'key2', 'value2' )
    , p( 'key3', 'value3' )
  )
);
```

