This script languege is used to import middleware into the MMORPG as a script.

# General use

## Important information

* There are only two data_types:
  STRING
  INTEGER

## Syntax

* <$>
>   command symbole
* __
>   spacer for args, use it after every arg

## Tags

* <SCRIPT_NAME> {{script_name}}; <SCRIPT_NAME>__Test Script!
>   sets the name of the script, it uses 1 arg.
* <START_EVENT> {{event_name}}; <START_EVENT>__SERVER_START
>   sets the event when the script should start.
* <AUTHOR> {{author_name}}; <AUTHOR>__Feddis08
>   sets the author of this script.

## Basic functions && variables

* <@s> {{value}}; <$>__<=v>__foo__<@s>Hello World!
>   is a value pointer. Its value is the first arg. It returns only STRING. 

* <@v> {{variable_name}}; <$>__<=v>__foo__<@v>foo2
>   is a value pointer. Its value is the value of that variable.

* <*v> {{variable_name}} {{data_type}}; <$>__<*v>__foo__STRING
>   create a new variable.

* <=v> {{variable_name}} {{value any}}; <$>__<=v>__foo__<@s>Hello World!
>   set the value of a variable.

* <=v,f> {{variable_name[]}} {{function_name}} {{args_for_function}}; <$>__<=v,f>__<@v>message__string.join:__<@s>Hallo, __<@v>player_d_name
>   sets the value of mulitible variables by the return values of a function.

* < ?-> {{tag_id}} <_{{opt}}_> {{value_1}} {{value_2}}; <$>__< ?'->__0__<_==_>__<@v>foo__<@s>Hello
>   does if. If the result of value_1 and value_2 are true when opt is used, then the code will be executed. 
>   opt["==", "!=", "<", ">"];
>   The statement needs a close tag: <-?> {{tag_id}} that's tag_id is identical to the open if tag. <$>__<-?>__0
* consoleLog: {{value STRING}}; <$>__consoleLog:__<@v>foo
>   writes the STRING in the console. 

* debugLog: {{value STRING}}; <$>__debugLog:__<@v>foo
>   writes the STRING in the console only if it is enabled in the config. 

* string.join: {{part_one STRING}} {{part_two STRING}}; <$>__<=v,f>__<@v>foo2__string.join:__<@v>foo__<@s> part two!
>   joins two strings. return: [result STRING];

* integer.+: {{opt_1 ANY}} {{opt_2 ANY}}; <$>__<=v,f>__<@v>result__integer_+:__<@s>1__<@s>1
>   adds opt_1 and opt_2. return: [result INTEGER];

* integer.-: {{opt_1 ANY}} {{opt_2 ANY}}; <$>__<=v,f>__<@v>result__integer_-:__<@s>1__<@s>1
>   subtracts opt_1 and opt_2. return: [result INTEGER];

* integer.*: {{opt_1 ANY}} {{opt_2 ANY}}; <$>__<=v,f>__<@v>result__integer_*:__<@s>1__<@s>1
>   multiplies opt_1 and opt_2. return: [result INTEGER];

* integer./: {{opt_1 ANY}} {{opt_2 ANY}}; <$>__<=v,f>__<@v>result__integer_/:__<@s>1__<@s>1
>   subtracts opt_1 and opt_2. return: [result INTEGER];



