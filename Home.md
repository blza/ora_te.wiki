Contents
- [Changelog](https://github.com/blza/ora_te/wiki#changelog)
- [What is ora_te?](https://github.com/blza/ora_te/wiki#what-is-ora_te)
- [Installation](https://github.com/blza/ora_te/wiki#installation)
- [Using `ora_te`](https://github.com/blza/ora_te/wiki#using-ora_te)
  - [Using numbered placeholders](https://github.com/blza/ora_te/wiki#using-numbered-placeholders)
  - [Using named placeholders](https://github.com/blza/ora_te/wiki#using-named-placeholders)
  - [Skipping compilation](https://github.com/blza/ora_te/wiki#skipping-compilation)
  - [Obtaining compiled template expressions](https://github.com/blza/ora_te/wiki#obtaining-compiled-template-expressions)
    - [Denotation of placeholders](https://github.com/blza/ora_te/wiki#denotation-of-placeholders)
  - [Substituting values](https://github.com/blza/ora_te/wiki#substituting-values)
  - [Working with IF constructs](https://github.com/blza/ora_te/wiki#working-with-if-constructs)
  - [Working with FOR constructs](https://github.com/blza/ora_te/wiki#working-with-for-constructs)
    - [FOR construct](https://github.com/blza/ora_te/wiki#for-construct)
- [What else should you know?](https://github.com/blza/ora_te/wiki#what-else-should-you-know)
  - [Nested control structures are supported](https://github.com/blza/ora_te/wiki#nested-control-structures-are-supported)
  - [Invocation from SQL statements](https://github.com/blza/ora_te/wiki#invocation-from-sql-statements)
  - [Deciding between compiled ty_te and a direct call](https://github.com/blza/ora_te/wiki#deciding-between-compiled-ty_te-and-a-direct-call)
  - [Adding more sugar](https://github.com/blza/ora_te/wiki#adding-more-sugar)
  - [Defining your own syntax](https://github.com/blza/ora_te/wiki#defining-your-own-syntax)

### Changelog
The last version brings support for IF constructs and a new syntax for FOR constructs that replaces an old syntax of LOOP structures. If you were using loop structures or just wonder how the old syntax looked like read [Old syntax for loops](https://github.com/blza/ora_te/wiki/Old-syntax-for-loops).
Old syntax is not deprecated and can be invoked using [Syntax redefinition](https://github.com/blza/ora_te/wiki/Syntax-redefinition).

Those interested in future releases pleas check the [Road map](https://github.com/blza/ora_te/wiki/Road-map).

# What is ora_te?
`ora_te` is a PL/SQL project consisting of UDTs and packages that together enable one to work with templates inside varchar2 or clob varibles and literals the way one usually does in languages like PHP.

So we can have varchar2 value `'String with {$template}'` and with the help of ora_te we can substitute a value `'marvelous template'` instead of placeholder resulting in a new value `'String with marvelous template'`.

You might wonder, how replacing one substring with another will help you getting your job done. Keep reading and the magic will reveal itself. But first there's a short talk about installation.

# Installation
Just download all files and run `deploy_te.sql` from the `src` directory.

UDTs and packages are self contained, no additional dependencies. Only one sequence is created during deployment. You only have to have Resource role to deploy ora_te.

#Using `ora_te`

The general idea behind template engines is providing an elegant way to substitute variable contents instead of placeholders in string variables and literals.

Let's see how that can be done with `ora_te`.

## Using numbered placeholders

Sometime it's convenient to use numbered placeholders (like `$1`, `$2` and so on) in strings. They occupy little space on screen, but don't bear any particular meaning. The meaning of each placeholder can only be infered from a contex. Consider the following string
```plsql
'truncate table $1.$2@$3'
```
By looking at it we can infer that `$1` stands for table owner, `$2` for table name and `$3` for database link name.

To actually replace given placeholders with some values we can use the following code.

```plsql
declare
  v_te ty_te;
  v_clob clob;
begin
  v_te := ty_te.compile_numbered( 'truncate table $1.$2@$3' );
  v_clob := pk_te.substitute( v_te, ty_p( 'hr', 'employee', 'superdome' ) );
  dbms_output.put_line( v_clob );
end;
```
As expected we will get `truncate table hr.employee@superdome` in the DBMS_OUTPUT.

Let's break this example step by step.

1. First we declare a variable of type `ty_te`. Nothing special here.
2. Then we instantiate it using static function of it's own type `compile_numbered`, passing the string with numbered placeholders. During the call of `compile_numbered` given string is parsed and stored in inner structures of `ty_te` instance ensuring that found placeholders can be effectively replaced with actual values later.
3. Next we substitute actual values contained in the build on the fly instance of `ty_p` calling `pk_te.subsitute` function.

Pretty easy.

This example exposes the general pattern of working with `ora_te`.

1. First compile (parse) string with placeholders to obtain an instance of `ty_te`.
2. To substitute actual values call `pk_te.substitue` function providing compiled `ty_te` and desired values packed into a helper structure.

Helper structure `ty_p` is defined as `table of clob` so it's just a syntactic sugar helping us neatly pack values into a kind of array. All `$1` placeholders will be replaced with a first element of `ty_p`, all `$2` by a second and so on.

> Note that numbered placeholders always start with 1, not 0.

## Using named placeholders

As numbered placeholders bear little meaning they make it hard to decipher the original intent of the code author. Looking at the string
```plsql
'select *
from $1employee a
join ($2) b
 on (a.$3=b.$3)
$4'
```

it's hard to guess the meaning of all placeholders. But it becomes obvious when you look at the following string
```plsql
'select *
from {$opt_scheme_with_dot}employee a
join ({$subquery}) b
 on (a.{$join_by}=b.{$join_by})
{$where_clause}'
```
That's why `ora_te` supports named placeholders.

Here's how to substitute real values to generate the select statement.

```plsql
declare
  v_te ty_te;
  v_clob clob;
begin
  v_te := ty_te.compile_named( '
select *
from {$opt_scheme_with_dot}employee a
join ({$subquery}) b
 on (a.{$join_by}=b.{$join_by})
{$where_clause}'
  );
  v_clob := pk_te.substitute( 
    v_te
    , ty_m( 
      ty_p( 'opt_scheme_with_dot', null ) 
      , ty_p( 'subquery', 'select * from dual' ) 
      , ty_p( 'join_by', 'dummy' ) 
      , ty_p( 'where clause', 'where dummy = 1' ) 
    )
  );
  dbms_output.put_line( v_clob );
end;
```

The general usage pattern stays the same. But notice that we've used `compile_named` static function to obtain the instance of `ty_te`. Plus we used a combination of two helper objects: `ty_m` and `ty_p`. 

Helper structure `ty_m` is defined as `table of ty_p`. Using `ty_p` and `ty_m` we can pack values to be substituted into a kind of associative map. This time `ty_p` just packs a key (a placeholder name) and a value, while `ty_m` contains the collection of such key-value pairs.

## Skipping compilation

There's an option to skip compilation part directly passing string with placeholders into `pk_te.substitute` functions.

```plsql
declare
  v_clob clob;
begin
  v_clob := pk_te.substitute( 'truncate table $1.$2@$3', ty_p( 'hr', 'employee', 'superdome' ) );
  v_clob := pk_te.substitute( '
select *
from {$opt_scheme_with_dot}employee a
join ({$subquery}) b
 on (a.{$join_by}=b.{$join_by})
{$where_clause}'
    , ty_m( 
      ty_p( 'opt_scheme_with_dot', null ) 
      , ty_p( 'subquery', 'select * from dual' ) 
      , ty_p( 'join_by', 'dummy' ) 
      , ty_p( 'where clause', 'where dummy = 1' ) 
    )
  );
end;
```

Compilation is good and efficient when you plan to reuse the same compiled template expression several times during the invocation of your application logic, say in a loop.

Skipping compilation is good when you want to substitute values instead of placeholders once in a while.

The drawback of skipping compilation is that direct `pk_te.substitute` calls do not support interpretation of internal control structures (see [Working with IF constructs](https://github.com/blza/ora_te/wiki#working-with-if-constructs), [Working with FOR constructs](https://github.com/blza/ora_te/wiki#working-with-for-constructs)).

## Obtaining compiled template expressions

Let's recall how exactly to obtain an instance of compiled template expression.

To get the instance of compiled template expression (UDT `ty_te`) call one of it's static functions
```plsql
create or replace type ty_te force as object (
-- ...
  , static function compile_numbered( a_template_string in clob
      , a_ph_start in varchar2 := '$', a_ph_end in varchar2 := ''
      , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te      
  
  , static function compile_named( a_template_string in clob
      , a_ph_start in varchar2 := '{$', a_ph_end in varchar2 := '}'
      , a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}' ) return ty_te            
-- ...
);
```

These functions return the instance of `ty_te`  with internal representation of parsed template expression that consists of string parts and placeholders that can be efficiently replaced with desired values later. 

_If no placeholders were found in string (ones we are haunting for) just a string wrapped in `ty_te` instance is returned._

### Denotation of placeholders
Note `A_PH_START` and `A_PH_END` arguments. With the help of them you can alter default placeholder apperience.

You can use almost any characters or strings to denote the beginning and the end of placeholder, so say instead of `$` we could use `?` resulting in `'I have ?1 today'` or `{{` and `}}` for named placeholders resulting in `'I have {{what}} today'`.

There though some restrictions on values to be used as `a_ph_start` and `a_ph_end`:

1. `a_ph_start` and `a_ph_end` may not be equal to each other. Otherwise `compile_...` functions trow an exception.
2. You can only use empty string for `a_ph_end` when compiling or substituting numbered placeholders. In all other cases usage of empty `a_ph_start`, `a_ph_end` will result in an exception!

Check out [Syntax redefinition](https://github.com/blza/ora_te/wiki/Syntax-redefinition) if you prefer using kind of Twig (or Django) syntax for placeholders (`{{palaceholder}}`) instead of default syntax resembling pure PHP templates.

## Substituting values

In order to substitute actual values instead of placeholders you should call one of overridden `substitute` functions from `pk_te` package.

```plsql
function substitute( a_te in ty_te, a_numbered_replacements ty_p
    , a_c1 in pk_te.refcur := null, a_c2 in pk_te.refcur := null, a_c3 in pk_te.refcur := null, a_c4 in pk_te.refcur := null, a_c5 in pk_te.refcur := null, a_c6 in pk_te.refcur := null, a_c7 in pk_te.refcur := null, a_c8 in pk_te.refcur := null, a_c9 in pk_te.refcur := null 
  ) return clob;
function substitute( a_te in ty_te, a_named_replacements ty_m
    , a_c1 in pk_te.refcur := null, a_c2 in pk_te.refcur := null, a_c3 in pk_te.refcur := null, a_c4 in pk_te.refcur := null, a_c5 in pk_te.refcur := null, a_c6 in pk_te.refcur := null, a_c7 in pk_te.refcur := null, a_c8 in pk_te.refcur := null, a_c9 in pk_te.refcur := null 
  ) return clob;
   
function substitute( a_string in clob, a_numbered_replacements ty_p, a_ph_start in varchar2 := '$', a_ph_end in varchar2 := '' ) return clob;
function substitute( a_string in clob, a_named_replacements ty_m, a_ph_start in varchar2 := '{$', a_ph_end in varchar2 := '}' ) return clob;
```

Note that functions that accept string with placeholders also accept optional `a_ph_start` and `a_ph_end` arguments, thus making it possible to redefine placeholder apperience.

_Also remeber, that passing `ty_p` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for numbered placeholders. Otherwise `pk_te.substitute` will throw an exception._

_Plus passing `ty_m` in `pk_te.substitute` function is appropriate only if we are also passing `ty_te` compiled for named placeholders. Otherwise `pk_te.substitute` will throw an exception._

**The general rule is if the placeholder is present in template expression, but is missing from `ty_p` or `ty_m` instances it will be replaced with an empty string.**

## Working with IF constructs

You may noticed `a_constr_ph_begin varchar2 := '{%', a_constr_ph_end varchar2 := '%}'` parameters in signature of `ty_te.compile_...` functions and some refcur parameters in `pk_te.substitue` functions. 

Let's start with `a_constr_ph_begin`, `a_constr_ph_end` and corresponding values `{%`, `%}`. These char sequences are used to denote control structures within template expressions.

> You can provide your own values for `a_const_ph_begin`, `a_const_ph_end` while compiling template expression. Note however that `a_ph_start`, `a_ph_end` might not be equal to `a_constr_ph_begin` or `a_const_ph_end` plus neither of `a_const_ph_begin` and `a_const_ph_end` can be empty strings.

First control structure to get familiar with is IF construct. It has the following form:
```
{% if (<condition>)%}<true_subexpression>[{% else %}<false_subexpression>]{% endif %}
```

Else part and false_subexpression are optional. 

So here's and example of using IF construct:
```plsql
declare
  v_te ty_te;
  v_clob clob;
begin
  v_te := ty_te.compile_numbered( 
    q'#select * from {$table_name}{% if ( '{$dblink}' is not null )%}@{$dblink}{% endif %}#'
  );
  v_clob := pk_te.substitute( v_te, ty_m( ty_p( 'table_name', 'dummy' ), ty_p( 'dblink', null ) ) );
  v_clob := pk_te.substitute( v_te, ty_m( ty_p( 'table_name', 'dummy' ), ty_p( 'dblink', 'superdome' ) ) );
end;
```
During the invocation of this anonymous block v_clob will be set to `select * from dummy` at first and then it will be set to `select * from dummy@superdome`.

A condition can have a form of any valid template expression, and it gets evaluated during substitution. Plus it can include any advanced logic that is supported by PL/SQL. For example you could use `regexp_like` function:
```plsql
  v_te := ty_te.compile_numbered( 
    q'#select * from {$table_name}{% if ( regexp_like( '{$dblink}', 'dome' ) )%}@{$dblink}{% endif %}#'
  );
```

> You may noticed that IF construct syntax resembles Twig or Django syntax and is actually inspired by Twig.

## Working with FOR constructs
Now lets look at another contros structure: FOR construct.

The great power of `ora_te` comes from the ability to use loop structures in template expressions. Here's real world example of using loops with FOR constructs.
```plsql
declare
  v_te ty_te;
  v_merge_stmt varchar2( 32767 char );
  v_join_by varchar2( 30 char ) := 'id_';
  v_dest_tbl varchar2( 30 char ) := 'dummy_test';
begin
  v_te := ty_te.compile_named( q'#
merge into {$dest_table} t1
using {$tmp_table} t2
on ( t1.{$join_by} = t2.{$join_by} )
when matched then
  update set {% for cur:1 | join( '\r\n  , ' ) %}t1.{$column_name} = t2.{$column_name}{% endfor %}
delete where t2.status_code = 'D'
when not matched then insert( {$join_by}
  , {% for cur:1 | join( '\r\n  , ' ) %}{$column_name}{% endfor %}
) values ( {$seq_name}.nextval
  , t2.{$join_by}
  , {% for cur:1 | join( '\r\n  , ' ) %}t2.{$column_name}{% endfor %}
) 
where t2.status_code <> 'D'
-- other loop /* {% for cur:2 | join( '-' ) | n %}$1{% endfor %} */
#' );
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
###FOR construct
This example exposes almost all functionality of working with FOR constructs. They have the following form:
```
{% for cur:<cursor_number> [| <filter1> [| <filter2> ... ]] %}<inner_template_expression>{% endfor %}
```

####`<cursor_number>`
You can define arbitrary number of FOR constructs within template expression but each of them can refer only to 9 cursors by using cursor number. Those cursor numbers just select one of 9 cursors to take substitution values from. And these cursors are passed as an optional arguments to `pk_te.substitute` functions. 

**Remember, you can only process FOR and IF structures if you are working with compiled versions of template expressions.**

Those 9 cursor arguments of `pk_te.substitute` functions are of type sys_refcursor. In the PL/SQL code it's convenient to use `select into` statement when obtaining clob value from `pk_te.substitute`. Using it we can define cursor in place instead of declaring variable and opening cursor for some statement.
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

By default loop structure inherits the type of placeholders `compile` function is searching for. So if we compile template expression for named placeholders default loop structure placeholder type is 'named'. This behavior can be redefined with the help of filters or options.
#### Filters (options)
In FOR construct cursor number can be followed by number of filters (or options) separated by `|` character.

Supported options are
- `join( 'string' )` - given string is inserted in between each individual cursor iteration substitution. So it acts as a second parameter of `lis`tagg` Oracle function.
> `\r`, `\n`, `\t` are special characters that are replaced with chr(13), chr(10), chr(9) accordingly. 
- `numbered` / `n` or `named` / `w` - redefines default compilation type for inner template expression (see the 
last FOR construct with cursor number 2 in the above example, it redefines the compilation type for it's internal template expression to be `numbered` with the help of `n` option )
- `ph_start( 'string' )`, `ph_end( 'string' )` - redefine a_ph_start, a_ph_end for functions that will handle compilation of internal template expresiion.

Options can have arbitrary ordering.

# What else should you know?
## Nested control structures are supported
Loops can be nested so the following template expression can be appropriately processed
```
update {$table_name}
set {%for cur:1 | join( ', ' ) %}{$column_name} = -{$column_name}  /* all columns: {%for cur:1 | join ( ', ' )%}{$column_name}{% endfor %}{% endfor %} 
``` 

IF constructs can also be nested, also FOR constructs can be nested within IF constructs and vice vera.

## Invocation from SQL statements
As `ty_p`, `ty_m` and `ty_te` are SQL-level types, template expression compilation and invocation of substitute commands can be done from SQL statements
```sql
with o as (
  select ty_te.compile_numbered( '$1 $2, i''m #$3!' ) te from dual
)
select pk_te.substitute( o.te, ty_p( 'Hi', 'there', rownum ) )
from all_objects, o
where rownum < 10
```

## Deciding between compiled ty_te and a direct call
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

## Defining your own syntax
Check out [Syntax redefinition](https://github.com/blza/ora_te/wiki/Syntax-redefinition) if you want to use your own denotation of placeholders and control structures, or would like to use an alternative preinstalled syntax (Twig-Django).

