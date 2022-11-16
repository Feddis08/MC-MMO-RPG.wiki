This script languege is used to import middleware into the MMORPG as a script.

# General use

## Important information

There are only two data_types:
  STRING
  INTEGER

## Syntax

<$>
  command symbole
__
  spacer for args, use it after every arg

## Tags

<SCRIPT_NAME> {{script_name}}; <SCRIPT_NAME>__Test Script!
  set the name of the script, it uses 1 arg.
<START_EVENT> {{event_name}}; <START_EVENT>__SERVER_START
  set the event when the script should start.
<AUTHOR> {{author_name}}; <AUTHOR>__Feddis08
  set the author of this script.

## Basic functions && variables

<@s> {{value}}; <$>__<=v>__foo__<@s>Hello World!
  is a value pointer. Its value is the first arg. It returns only STRING.

<@v> {{variable_name}}; <$>__<=v>__foo__<@v>foo2
  is a value pointer. Its value is the value of that variable.

<*v> {{variable_name}} {{data_type}}; <$>__<*v>__foo__STRING
  create a new variable.

<=v> {{variable_name}} {{value any}}; <$>__<=v>__foo__<@s>Hello World!
  set the value of a variable.

<=v,f> {{variable_name[]}} {{function_name}} {{args_for_function}}; <$>__<=v,f>__<@v>message__string.join:__<@s>Hallo, __<@v>player_d_name
  sets the value of mulitible variables by the return values of a function.

consoleLog: {{value STRING}}; <$>__consoleLog:__<@v>foo
  writes the STRING in the console. 

debugLog: {{value STRING}}; <$>__debugLog:__<@v>foo
  writes the STRING in the console only if it is enabled in the config. 
