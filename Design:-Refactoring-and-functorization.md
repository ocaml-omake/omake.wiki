Currently, the module design of OMake isn't really attractive. Components are not isolated but share a lot of type definitions and helper functions. This is a burden for long-time maintenance, e.g. we couldn't easily replace the evaluater by a bytecode compiler.

The idea is to isolate the following components, so that they are either standalone modules without prerequisites, or are defined as functors that take the prerequisite components as functor arguments:

 - Fundamentals
    * data types, etc.
 - File system access
    * Omake_node, plus a module that abstracts any file system access
 - Evaluator
    * Omake_value_type, Omake_ir
    * lexer, parser, compiler
    * no built-ins
 - Executor
    * runs external commands
 - Shell
    * defines commands that can be run either internally or externally
    * abstracts over pipelines, redirections, etc.
 - Builder
    * Omake_rule, Omake_target, Omake_build
    * dependency hierarchy (rules, targets, etc.)
    * file system cache (e.g. which files have already been built)
    * runs over the deps and emits commands to execute
