# How to use old syntax

Starting from version 1.0.3 compile functions that support old syntax for loops can be accessed trough syntax proxy `pk_te.old().compile_...` (instead of `ty_te.compile_...`).

Read more about Syntax redefinition [here](https://github.com/blza/ora_te/wiki/Syntax-redefiniton).


# Excerpts from the old wiki - Working with loop structures

You may noticed `A_LOOP_PH_BEGIN VARCHAR2 := '{%', A_LOOP_PH_BODY VARCHAR2 := '%', A_LOOP_PH_END VARCHAR2 := '%}'` parameters in signature of `ty_te.compile_..._old` functions and some refcur parameters in `pk_te.substitue` functions. Now it's time to learn their meaning.

To recall
```plsql
static function compile_numbered_old( a_template_string in clob
      , a_ph_start in varchar2 := '$', a_ph_end in varchar2 := ''
      , a_loop_ph_begin varchar2 := '{%', a_loop_ph_body varchar2 := '%', a_loop_ph_end varchar2 := '%}' ) return ty_te
```

```plsql
static function compile_named_old( a_template_string in clob
      , a_ph_start in varchar2 := '{$', a_ph_end in varchar2 := '}'
      , a_loop_ph_begin varchar2 := '{%', a_loop_ph_body varchar2 := '%', a_loop_ph_end varchar2 := '%}' ) return ty_te
```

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
##Loop construct
This example exposes almost all functionality of working with loop structures. First of all notice special loop constructs within template expression. They have a form 
```
{%<outer_loop_number>%<loop_internal_template_expression>%[<loop_options_string>]%}
```

> `[]` denotes optional part.

`{%`, `%`, `%}` come from `A_LOOP_PH_BEGIN`, `A_LOOP_PH_BODY`, `LOOP_PH_END` VARCHAR2 parameters in signature of `ty_te.compile_...`. They denote the beginning of loop structure, the string that encloses internal template expression and the end of loop structure.

_You can provide your own values for `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` while compiling template expression. Note however that `a_ph_start`, `a_ph_end` might not be equal to one of `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` plus neither of `a_ph_loop_begin`, `a_ph_loop_body` and `a_ph_loop_end` can be empty strings._

###`<outer_loop_number>`
You can define arbitrary number of loop structures within template expression but each of them can refer only to 9 "outer loops". Those "outer loop number" just selects one of 9 cursors to take substitution values from. And these cursors are passed as an optional arguments to versions of `pk_te.substitute` functions. 

**Remember, you can only process loop structures if you are working with compiled versions of template expressions.**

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
### `<loop_options_string>` 
`<loop_options_string>` is defined as
```
<loop_options_string> := [<concat_iterations_by>]|[<type_of_placeholder>]|[<a_ph_start>]|[<a_ph_end>]
```
All parts are optional (as denoted by enclosing in `[``]`).

- `<concat_iterations_by>` is a string that is inserted in between each individual cursor iteration substitution. So it acts as a second parameter of `listagg` Oracle function.
> `\r`, `\n`, `\t` are special characters that are replaced with chr(13), chr(10), chr(9) accordingly. 
- `<type_of_placeholder>` must be either `w` or `n`. `w` tells to search for named placeholders within `<loop_internal_template_expression>`, `n` - for numbered.
- With `<a_ph_start>`,`<a_ph_end>` you can redefine corresponding `a_ph_start`, `a_ph_end` for `<loop_internal_template_expression>`.

_Notice that loop structure for 2nd cursor in the above example is compiled for numbered placeholders. That was archived by setting `<type_of_placeholder>` option to `n.`_
