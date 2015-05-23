Contents
- [What is ora_te?](https://github.com/blza/ora_te/wiki#what-is-ora_te)
- [Installation]((https://github.com/blza/ora_te/wiki#installation)
- [Working through example code](https://github.com/blza/ora_te/wiki#working-through-example-code)
  - [Two types of placeholders ](https://github.com/blza/ora_te/wiki#two-types-of-placeholders)
  - [Two ways to work with template expressions](https://github.com/blza/ora_te/wiki#two-ways-to-work-with-template-expressions)
    - [Working with compiled template expressions](https://github.com/blza/ora_te/wiki#working-with-compiled-template-expressions)
    - [Using direct calls to pk_te.substitute functions](https://github.com/blza/ora_te/wiki#using-direct-calls-to-pk_tesubstitute-functions)
  - [Wrapping substitution values with `ty_p` and `ty_m`](https://github.com/blza/ora_te/wiki#wrapping-substitution-values-with-ty_p-and-ty_m)
  - [Working with loop structures](https://github.com/blza/ora_te/wiki#working-with-loop-structures)
    - [Loop construct](https://github.com/blza/ora_te/wiki#loop-construct)
- [What else should you know?](https://github.com/blza/ora_te/wiki#what-else-should-you-know)
  - [Nested loops are supported](https://github.com/blza/ora_te/wiki#nested-loops-are-supported)
  - [Denotation of placeholders](https://github.com/blza/ora_te/wiki#denotation-of-placeholders)
  - [Invocation from SQL statements](https://github.com/blza/ora_te/wiki#invocation-from-sql-statements)
  - [Deciding between compiled ty_te and direct call](https://github.com/blza/ora_te/wiki#deciding-between-compiled-ty_te-and-direct-call)
  - [Adding more sugar](https://github.com/blza/ora_te/wiki#adding-more-sugar)

# What is ora_te?
`ora_te` is a PL/SQL project consisting of UDTs and packages that together enable one to work with templates inside varchar2 or clob varibles and literals the way one usually does in PHP.

So say we can have varchar2 value `'String with {$template}'` and with the help of ora_te we can substitute a value `'marvelous template'` instead of placeholder resulting in a new value `'String with marvelous template'`.

You might wonder, how replacing one substring with another will help you to get your job done. Keep reading and the magic will reveal itself. But first let's talk about installation.

# Installation
Just download all files and run deploy_te.sql from the root directory.

UDTs and the packages are self contained, no additional dependencies. Only one sequence is created during deployment. You only have to have Resource role to deploy ora_te.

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
  /* Working with compiled versions of template expressions */

  /* First compile template expression */
  v_te_num := ty_te.compile_numbered( '$1-$2-$3 $1-$2-$4' );
  /* Then substitute values */
  print( pk_te.substitute( v_te_num, ty_p( 'Ob', 'la', 'di', 'dah' ) ) );
  print( pk_te.substitute( v_te_num, ty_p( 'Be', 'bapa', 'lupa', 'baby' ) ) );
  /* Compile */
  v_te_name := ty_te.compile_named( 'I''ve been {$what} you {$when}.' );
  /* Substitute */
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

  /* Substitution through direct calls of pk_te.substitute functions */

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

##Two types of placeholders 
As you may noticed there are two types of placeholders in the example code
- numbered placeholders `'I have $1 today'`
- named placeholders `'I have {$what} today'`

> Note that numbered placeholders always start with 1, not 0.

##Two ways to work with template expressions
We've just seen two ways to work with ora_te
- Through creating compiled template expression of type `ty_te` and then passing instances of it to `pk_te.substitute functions`.
- Or by calling `pk_te.substitute` functions directly passing template expressions as varchar2 or clob values.

First way is good and efficient when you plan to reuse the same compiled template expression several times during the invocation of your application logic, say in a loop.

Second one is good when you want to substitute the values instead of placeholders once in a while.

###Working with compiled template expressions
To get the instance of compiled template expression (UDT `ty_te`) call one of it's static functions
```plsql
STATIC FUNCTION COMPILE_NUMBERED( A_TEMPLATE_STRING IN CLOB
      , A_PH_START IN VARCHAR2 := '$', A_PH_END IN VARCHAR2 := ''
      , A_LOOP_PH_BEGIN VARCHAR2 := '{%', A_LOOP_PH_BODY VARCHAR2 := '%', A_LOOP_PH_END VARCHAR2 := '%}' ) RETURN TY_TE
```
if we are searching for numbered placeholders in string or 
```plsql
STATIC FUNCTION COMPILE_NAMED( A_TEMPLATE_STRING IN CLOB
      , A_PH_START IN VARCHAR2 := '{$', A_PH_END IN VARCHAR2 := '}'
      , A_LOOP_PH_BEGIN VARCHAR2 := '{%', A_LOOP_PH_BODY VARCHAR2 := '%', A_LOOP_PH_END VARCHAR2 := '%}' ) RETURN TY_TE
```
if we are searching for named ones.

These functions return the instance of `ty_te` with internal representation of parsed template expression that consists of string parts and placeholders that can be efficiently replaced with desired values later. 

> If no placeholders were found in string (ones we are haunting for) just a string wrapped in ty_te instance is returned.

Resulting instance should be passed to appropriate `pk_te.substitute` function to substitute values instead of placeholders.

> Note, that in the example we reused the same instances of `ty_te` twice in a row and it was done without overhead of parsing the same template string multiple times.

### Using direct calls to pk_te.substitute functions
We can bypass the creation of `ty_te` instance and directly call one of two `pk_te.substitute` functions
```plsql
FUNCTION SUBSTITUTE( A_STRING IN CLOB, A_NUMBERED_REPLACEMENTS P
  , A_PH_START IN VARCHAR2 := '$', A_PH_END IN VARCHAR2 := '' ) RETURN CLOB;
```
if we want to search and replace numbered placeholders, and
```plsql
FUNCTION SUBSTITUTE( A_STRING IN CLOB, A_NAMED_REPLACEMENTS M
  , A_PH_START IN VARCHAR2 := '{$', A_PH_END IN VARCHAR2 := '}' ) RETURN CLOB;
```
if we are to work with named placeholders.

## Wrapping substitution values with `ty_p` and `ty_m`
To actually replace placeholders in template expression one should pass values wrapped either in `ty_p` or `ty_m` UDTs into `pk_te.substitute` functions
###ty_p
`ty_p` is a kind of syntactic sugar for substituting numbered parameters instead of placeholders. So first elements is substituted instead of `$1` placeholder, second instead of `$2` and so on. 

Formally `ty_p` is an SQL-level UDT defined as a `table of clob`.

> Passing `ty_p` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for numbered placeholders. Otherwise `pk_te.substitute` will throw an exception.

###ty_m
`ty_m` is a kind of syntactic sugar for substituting named parameters instead of placeholders in key-value manner. 

Formally `ty_m` is an SQL-level UDT defined as `table of ty_p` so we can easily define key-value pairs:
```plsql
ty_m( ty_p( 'key1', 'value1' ), ty_p( 'key2', 'value2' ), ... )
```
So `value1` is substituted instead of `{$key1}` placeholder and so on. 

> Passing `ty_m` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for named placeholders. Otherwise `pk_te.substitute` will throw an exception.*

> **NB!** If the placeholder is present in template expression, but is missing from `p` or `m` it will be replaced with empty string**

## Working with loop structures
You may noticed `A_LOOP_PH_BEGIN VARCHAR2 := '{%', A_LOOP_PH_BODY VARCHAR2 := '%', A_LOOP_PH_END VARCHAR2 := '%}'` parameters in signature of `ty_te.compile_...` functions. Now it's time to unleash the beast. 

The great power of `ora_te` comes from the ability to use loop structures in template expressions. Here's real world example of using loops.
```plsql
declare
  v_te ty_te;
  v_merge_stmt varchar2( 32767 char );
  v_join_by varchar2( 30 char ) := 'id_';
  v_dest_tbl varchar2( 30 char ) := 'dummy_test';
begin
  v_te := ty_te.compile_named( '
merge into {$dest_table} t1
using {$tmp_table} t2
on ( t1.{$join_by} = t2.{$join_by} )
when matched then
  update set {%1%t1.{$column_name} = t2.{$column_name}%\r\n  , %}
delete where t2.status_code = ''D''
when not matched then insert( {$join_by}
  , {%1%{$column_name}%\r\n  , %}
) values ( {$seq_name}.nextval
  , t2.{$join_by}
  , {%1%t2.{$column_name}%\r\n  , %}
) 
where t2.status_code <> ''D''
-- other loop /* {%2%$1%-|n%} */
' );
  select pk_te.substitute( 
      v_te
      , ty_m( 
        ty_p( 'dest_table', v_dest_tbl )
        , ty_p( 'tmp_table', 'tmp_dummy_test' ) 
        , ty_p( 'join_by', v_join_by ) 
        , ty_p( 'seq_name', 'seq_dummy_id' )
      )
      , cursor ( 
        select ty_m( ty_p( 'column_name', column_name ) )
        from user_tab_columns 
        where table_name like upper( v_dest_tbl ) 
          and column_name not like upper( v_join_by )
      )
      , cursor ( select ty_p( 'a' ) from dual union all select ty_p( 'b' ) from dual )
    )
  into v_merge_stmt 
  from dual;
  dbms_output.put_line( v_merge_stmt );
end;
```
And the result for given arbitrary table
```
desc dummy_test
Name Null     Type              
---- -------- ----------------- 
ID_  NOT NULL NUMBER(38)        
COL1          VARCHAR2(30 CHAR) 
COL2          NUMBER(38) 
```
will be
```
merge into dummy_test t1
using tmp_dummy_test t2
on ( t1.id_ = t2.id_ )
when matched then
  update set t1.COL1 = t2.COL1
  , t1.COL2 = t2.COL2
delete where t2.status_code = 'D'
when not matched then insert( id_
  , COL1
  , COL2
) values ( seq_dummy_id.nextval
  , t2.id_
  , t2.COL1
  , t2.COL2
) 
-- other loop /* a-b */
```
###Loop construct
In this example almost all functionality of working with loop structures is exposed. First of all notice special loop constructs within template expression. They have a form 
```
{%<outer_loop_number>%<loop_internal_template_expression>%<loop_options_string>%}
```
`{%`, `%`, `%}` come from `A_LOOP_PH_BEGIN`, `A_LOOP_PH_BODY`, `LOOP_PH_END VARCHAR2` parameters in signature of `ty_te.compile_...`. They denote the beginning of loop structure, the string that encloses internal template expression and the end of loop structure.
####`<outer_loop_number>`
You can define variable number of loop structures within template expression but each of them can refer only to 9 "outer loops". Those "outer loop number" just selects one of 9 cursors to take substitution values from. And these cursors are passed as an optional arguments to versions of `pk_te.substitute` functions. **Remember, you can only process loop structures if you are working with compiled versions of template expressions.**

Those 9 cursor arguments of `pk_te.substitute` functions are of type sys_refcursor. In the PL/SQL code it's convenient to use `select into` statement when obtaining clob value from `pk_te.substitute`. Using it we can define cursor in place instead of declaring variable and opening cursor for some select.
```plsql
  select pk_te.substitute( 
      v_te
      , ty_m( 
        ty_p( 'dest_table', v_dest_tbl )
        , ty_p( 'tmp_table', 'tmp_dummy_test' ) 
        , ty_p( 'join_by', v_join_by ) 
        , ty_p( 'seq_name', 'seq_dummy_id' )
      )
      , cursor ( 
        select ty_m( ty_p( 'column_name', column_name ) )
        from user_tab_columns 
        where table_name like upper( v_dest_tbl ) 
          and column_name not like upper( v_join_by )
      )
      , cursor ( select ty_p( 'a' ) from dual union all select ty_p( 'b' ) from dual )
    )
  into v_merge_stmt 
  from dual;
```
Note that cursors in the example return either instances of `ty_m` if we target loop structure with named placeholders within it or instances of `ty_p` if loop structure has numbered placeholders.

By default loop structure inherits the type of placeholders `compile` function is searching for. So if we compile template expression for named placeholders default loop structure placeholder type is 'named'. This behavior can be redefined with the help of `<loop_options_string>`.
#### `<loop_options_string>` 
`<loop_options_string>` is defined as
```
<loop_options_string> := [<concat_iterations_by>]|[<type_of_placeholder>]|[<a_ph_start>]|[<a_ph_end>]
```
All parts are optional (as denoted by enclosing in `[``]`).

- `<concat_iterations_by>` is a string that is inserted in between each individual cursor iteration substitution. `\r`, `\n`, `\t` are special characters that are replaced with chr(13), chr(10), chr(9) accordingly. 
- `<type_of_placeholder>` must be either `w` or `n`. `w` tells to search for named placeholders within `<loop_internal_template_expression>`, `n` - for numbered.
- With `<a_ph_start>`,`<a_ph_end>` you can redefine corresponding `a_ph_start`, `a_ph_end` for `<loop_internal_template_expression>`.

_Notice that loop structure for 2nd cursor in the above example is compiled for numbered placeholders. That was archived by setting `<type_of_placeholder>` option to `n.`_

# What else should you know?
## Nested loops are supported
Loops can be nested so the following template expression can be appropriately processed
```
update {$table_name}
set {%1%{$column_name} = -{$column_name}  /* all columns: {%1%{$column_name}%, %} */%, %} 
where {%1%{$column_name} <> 0% or %}
/* {%2%$1%-|n%} */
``` 

## Denotation of placeholders
You can use any characters or strings to denote the beginning and the end of placeholder, so say instead of `$` we could use `?` resulting in `'I have ?1 today'` or `{{` and `}}` for named placeholders resulting in `'I have {{what}} today'`.

> You can only use empty string for `a_ph_end` when compiling or substituting numbered placeholders. In all other cases usage of empty `a_ph_start`, `a_ph_end` will result in exception!**

> Also you can provide different values for `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` while compiling template expression. Note however that `a_ph_start`, `a_ph_end` might not be equal to one of `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` plus neither of `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` can be empty strings.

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

