# Shell Grammar (POSIX.1-2017)

```bnf
program           : linebreak complete_commands linebreak
complete_commands : complete_commands newline_list complete_command
                  | complete_command
complete_command  : list separator_op
                  | list
list              : list separator_op and_or
                  | and_or
and_or            : pipeline
                  | and_or AND_IF linebreak pipeline
                  | and_or OR_IF linebreak pipeline
pipeline          : pipe_sequence
                  | Bang pipe_sequence
pipe_sequence     : command
                  | pipe_sequence '|' linebreak command
```
