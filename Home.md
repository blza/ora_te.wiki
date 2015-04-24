# What is ora_te?
ora_te is a simple PL/SQL project consisting of one UDT (`ty_te`) and a package (`pk_te`) that together or separately enable one to work with templates inside varchar2 or clob varibles and literals the way one usually does in PHP.

So say we can have varchar2 value `'String with {$template}'` and with the help of ora_te we can substitute a value `'marvelous template'` instead of placeholder resulting in a new value `'String with marvelous template'`.

#Types of templates
Currently ora_te supports two types of templates:
- templates with numbered placeholders `'I have $1 today'` (Numbered placeholders always start with 1, not 0)
- templates with named placeholders `'I have {$what} today'`

# Denotation of placeholders
You can use any characters or strings to denote the beginning and the end of placeholder, so say instead of `$` we could use `?` resulting in `'I have ?1 today'` or `{{` and `}}` for named placeholders resulting in `'I have {{what}} today'`.

**You though can not use empty strings instead of `a_ph_start`, `a_ph_end`**

You can provide denotation strings when calling `ty_te.compile_...` functions or `pk_te.substitute` functions.

# Working with ora_te
There's two ways of working with ora_te
- Through creating compiled template expression of type `ty_te` and then passing instances of it to `pk_te.substitute functions`.
- Or by calling `pk_te.substitute` functions directly passing template expressions as varchar2 or clob values.

First way is good and efficient when you plan to reuse the same compiled template expression several times during the invocation of your PL/SQL logic, say in a loop.

Second one is good when you want to substitute the values instead of placeholders once in a while.

## Working with compiled version of template expression
To get the instance of compiled template expression (UDT `ty_te`) call one of it's static functions
```plsql
 STATIC FUNCTION TY_TE COMPILE_NUMBERED(A_TEMPLATE_STRING IN CLOB, 
                                        A_PH_START IN VARCHAR2 DEFAULT '$') RETURN TY_TE
```
or 
```plsql
 STATIC FUNCTION TY_TE COMPILE_NAMED(A_TEMPLATE_STRING IN CLOB, 
                                     A_PH_START IN VARCHAR2 DEFAULT '{$', 
                                     A_PH_END IN VARCHAR2 DEFAULT '}') RETURN TY_TE
```
These functions return the instance of `ty_te` with internal representation of parsed template expression that consists of string parts and placeholders that can be efficiently replaced with desired values later. 

Optional `A_PH_START` and `A_PH_END` parameters can be passed to function to change the default denotation of placeholder beginning and ending.

**If no placeholders were found in string `null` is returned.**

Resulting instance should be passed to appropriate `pk_te.substitute` function to substitute values instead of placeholders.

Here's an example of compiling numbered and named template expressions
```plsql
declare
  v_te1 ty_te;
  v_te2 ty_te;
begin
  v_te1 := ty_te.compile_numbered( '$1-$2-$3 $1-$2-$4' );
  v_te2 := ty_te.compile_named( 'I''ve been {$what} you {$when}.' );
-- ...
```
Now we are ready to substitute some values instead of placeholders. To do this we are calling one of the overloaded versions of `pk_te.substitute` functions that accept `ty_te` as a parameter.

Continuing our example code
```plsql
-- ...
  dbms_output.put_line( pk_te.substitue( v_te1, pk_te.p( 'Ob', 'la', 'di', 'dah' ) ) );
  dbms_output.put_line( pk_te.substitue( v_te1, pk_te.p( 'Be', 'bapa', 'lupa', 'baby' ) ) );
  dbms_output.put_line( 
    pk_te.substitue( 
      v_te2, pk_te.m(
        pk_te.p( 'what', 'missing' )
        , pk_te.p( 'when', 'lately' ) 
      ) 
    )  
  );
  dbms_output.put_line( 
    pk_te.substitue( 
      v_te2, pk_te.m(
        pk_te.p( 'what', 'dreaming of')
        , pk_te.p( 'when', 'at night' ) 
      ) 
    )  
  );

end;
```
As you might guess we will get
```
Ob-la-id Ob-la-dah
Be-bapa-lupa Be-bapa-baby
I've been missing you lately.
I've been dreaming of you at night.
```
in DBMS Output.

Note, that we reused the same instances of `ty_te` twice in a row and it was done without overhead of parsing the same template string multiple times (as it was compiled, read parsed, first).

## On using special pk_te.p and pk_te.m types
Note the usage of `pk_te.p` and `pk_te.m` as an arguments for `pk_te.substitute` functions.

###pk_te.p
`pk_te.p` is a kind of syntactic sugar for substituting numbered parameters instead of placeholders. So first elements is substituted instead of `$1` placeholder, second instead of `$2` and so on. 

Formally `pk_te.p` is defined as a `table of varchar2`.

*Passing `pk_te.p` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for numbered placeholders. Otherwise `pk_te.substitute` will throw an exception.*

###pk_te.m
`pk_te.m` is a kind of syntactic sugar for substituting named parameters instead of placeholders in key-value manner. 

Formally `pk_te.m` is a `table of p` so we can easily define key-value pairs:
```plsql
pk_te.m( pk_te.p( 'key1', 'value1' ), pk_te.p( 'key2', 'value2' ), ... )
```
So `value1` is substituted instead of `{$key1}` placeholder and so on. 

*Passing `pk_te.m` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for named placeholders. Otherwise `pk_te.substitute` will throw an exception.*

**NB: If the placeholder is present in template expression, but is missing from `p` or `m` it will be replaced with empty string**

## Directly passing strings with template expressions into pk_te.substitute functions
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
if we are to work with named placeholders and placeholder-value pairs.

Converting previous example to direct calls well result in:
```plsql
begin
  dbms_output.put_line( pk_te.substitue( '$1-$2-$3 $1-$2-$4', pk_te.p( 'Ob', 'la', 'di', 'dah' ) ) );
  dbms_output.put_line( 
    pk_te.substitue( 
      'I''ve been {$what} you {$when}.', pk_te.m(
        pk_te.p( 'what', 'missing' )
        , pk_te.p( 'when', 'lately' ) 
      ) 
    )  
  );
end;
```
Getting
```
Ob-la-id Ob-la-dah
I've been missing you lately.
```
as a result

**NB: Same rule applies. If the placeholder is present in template expression, but is missing from `p` or `m` it will be replaced with empty string**

## Deciding between compiled ty_te and direct call
Profiling results show that it's cost effective to use compiled instances of `ty_te` if you plan to reuse them 3 and more times during one invocation of PL/SQL logic.

Consider using compiled instances of ty_te for some kind of template expressions caching mechanism if you are to implement one.


