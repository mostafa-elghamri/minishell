# minishell

*This project has been created as part of the 42 curriculum by moelgham and ykhindou.*

## Description

minishell is a team project from the 42 curriculum. The goal is simple to say and hard to do: build a small shell that behaves like bash. It reads a command line, parses it, and executes it, with pipes, redirections, heredocs, environment variables, builtins, and signal handling.

My teammate ykhindou handled the execution side: fork, execve, pipes, redirections, builtins, signals, and the garbage collector. I handled the parsing pipeline from start to finish: lexer, quote handling, variable expansion, syntax validation, and AST construction. We both reviewed each other's work, and either of us can explain the whole codebase during the evaluation.

## What the shell does

The shell shows a prompt and keeps a working history through readline. It understands single and double quotes, expands environment variables and the last exit status, supports input, output, append, and heredoc redirections, connects commands with pipes, resolves external commands through PATH, and implements the builtins echo, cd, pwd, export, unset, env, and exit. It also handles Ctrl-C, Ctrl-D, and Ctrl-\ the way bash does.

## Instructions

### Compilation

```bash
make
```

The Makefile builds minishell with the usual flags and supports all, clean, fclean, and re. It compiles libft first, then the project.

The readline library must be installed. On 42 machines it is already there. On Debian or Ubuntu you can install it with:

```bash
sudo apt install libreadline-dev
```

### Execution

```bash
./minishell
```

Then you can type any supported command:

```bash
minishell $ echo "hello" | wc -c
6
minishell $ export NAME=moelgham
minishell $ echo $NAME
moelgham
minishell $ cat << EOF
> line one
> line two
> EOF
line one
line two
minishell $ echo $?
0
minishell $ exit
```

### Errors

The shell prints bash style errors on syntax problems and command failures, for example:

```
minishell: syntax error near unexpected token `|'
minishell: export: `1abc=1': not a valid identifier
minishell: cd: /nonexistent: No such file or directory
minishell: abc: command not found
```

## The parsing part

This is the part I wrote and the part I know best. The parsing pipeline has six stages and each one lives in its own file.

### Input formatting

Before anything else, the line needs to be normalized so operators and their arguments are always separated by spaces. A line like this:

```
echo "hello"|wc>>out
```

becomes:

```
echo "hello" | wc >> out
```

The function is input_formating in update_form.c. It walks the input character by character while keeping track of whether we are inside quotes. When it sees a pipe or a redirection, it inserts spaces around it. Anything inside single or double quotes is left alone, which is why echo "a|b" does not get split on the pipe. Doing this first makes the lexer much simpler because it can assume the input is already clean.

### Quote checking

Before tokenization, check_unclosed_quotes in handel_qoutes.c scans the input once and flips two booleans, one for single quotes and one for double quotes. If we reach the end and one of them is still set, the input is invalid. The shell prints minishell: unclosed quotes and sets the exit status to 258, which is what bash does. This runs first because an unclosed quote would break the splitting logic that comes next.

The same file also contains remove_quotes, which strips the quote characters from a token after we have already decided whether expansion should apply. It keeps the content and drops the delimiters.

### Lexer

The split function is custom, called ft_split2 and lives in split_with_str.c. It splits on spaces but respects quotes, so echo "hello world" gives two tokens and not three. Each word becomes a t_token structure with three fields that matter: the raw value, the type, and the quote type. The type is one of word, pipe, input redirection, output redirection, append, or heredoc. The quote type is a single character that records whether the token came from a quoted string, which the heredoc logic later uses to decide if the body should be expanded.

The file analyise_cammnd.c is where the token list is built. It calls ft_split2, then for each word it calls set_tokens_type, which in turn classifies the token. Redirections are handled in analyise_2.c. The function set_basic_token_types deals with the obvious cases like the pipe and the four redirection operators. The function handle_contextual_tokens deals with everything else. A word after a redirection is a filename, a word starting with a dash after another word is an option, and the rest are arguments or the command name itself.

There is one special case worth mentioning. When the previous token is a heredoc operator, the current word is the delimiter, and we record whether it was quoted. That single bit of information is what later disables or enables variable expansion inside the heredoc body.

### Variable expansion

Expansion happens per token, right after the typing, inside set_tokens_type. This is a design choice we made: expanding at lexing time keeps the AST simple because the nodes already carry the final strings, and it also matches the way bash conceptually expands before building structure.

The main function is expand_token in han_var.c. It walks the string character by character and tracks whether we are inside single quotes or double quotes. Inside single quotes, nothing is expanded. Inside double quotes, variables and the exit status are expanded. Outside quotes, the behavior is the same as double quotes.

The actual expansion logic is in handle_dollar_expansion. The case of a question mark is the exit status. The case of zero is the string Minishell, which is what bash prints for $0 of our own shell. The cases of 1, 2, and so on are left as literals because we do not support positional parameters. A dollar sign followed by a valid variable name is looked up in the environment. A dollar sign followed by anything else keeps the dollar sign as is. A dollar sign at the very end of the string also stays.

If a variable does not exist, we substitute an empty string, which is what bash does without set -u.

The heredoc case uses a slightly different version called get_env_in_herdoc, with one extra rule. If the delimiter was quoted, like in cat << 'EOF', expansion is skipped entirely. The check is in the function not_expanded.

### Syntax validation

After tokenization we have an array of tokens and a count. Before building the AST, enhanced_parse_check in pars_cammand.c runs three validators.

The first one, validate_initial_tokens in prs_errour.c, checks that the first token is not a pipe or an operator, and that the last token is not a pipe or a redirection waiting for a file. These are the most common beginner mistakes and bash rejects them with a syntax error.

The second one, validate_token, walks every token and checks its successor. A pipe must be followed by a word. A redirection must be followed by a word. Two operators in a row are rejected.

The third one, has_redirection_error, is a secondary pass focused only on redirections, mostly so we can produce the exact message bash would produce.

Each validator calls err, which prints in the format minishell: syntax error near unexpected token and sets the exit status to 2. If any validator returns true, the parser returns NULL and the executor never sees a broken AST.

### AST construction

Once the tokens are valid, fill_tokens in fii_ast.c builds the tree recursively. For the current position, process_command_tokens in fill.c consumes tokens until it hits a pipe and builds a t_command with arguments and a linked list of redirections. If the next token after that is a pipe, fill_tokens calls itself on the remaining tokens and wraps both sides in a NODE_PIPE. Otherwise it returns a NODE_COMMAND.

For a line like a | b | c, the result is a pipe node whose left side is a and whose right side is another pipe node with b and c. This is the shape the executor expects. It walks the tree recursively and forks at every pipe node.

Redirections are stored as a linked list on the command because order matters. Bash applies them left to right and the last one wins for conflicting descriptors. Heredoc delimiters are marked as quoted or not, and the heredoc preprocessing step reads them all before execution.

### Heredoc preprocessing

The heredoc logic is also mine, and it lives in heredoc.c and the heredoc_utils files. The function preprocess_heredocs_in_ast walks the AST and for every heredoc redirection it forks a child. The child calls readline with a prompt of greater than and space, in a loop, until it sees the delimiter. Each line goes into a pipe. The parent reads from the pipe and stores the content in a temporary file named heredoc_filename_something. Later, during execution, handle_heredoc_redirection opens that file and duplicates it onto standard input, exactly like a normal input redirection. After the command is done, cleanup_all_heredocs unlinks every temporary file.

Variable expansion inside the heredoc body happens in the child so it sees the current environment, but it is disabled if the delimiter was quoted. This matches bash. Signal handling during the heredoc read is subtle. The parent ignores SIGINT so the child can be killed by it without taking down the whole shell.

## The execution part

I did not write this part, but I understand it well enough to explain it.

Builtins that need to modify the shell state, like cd and export, run in the parent process. Redirections around them are handled with a backup and restore of the file descriptors. External commands fork and call execve, with PATH resolution through get_command_path. Errors are reported with the right exit code, 126 for permission denied and 127 for command not found.

Pipelines fork once per command, connect them with dup2, and wait for both children. While waiting, SIGINT is ignored in the parent so Ctrl-C reaches the children. This is what bash does.

Signals are set up in ss.c. SIGINT is caught by handle_sigint, which prints a newline, clears the current line with rl_replace_line, sets the exit status to 130, and redraws the prompt. SIGQUIT is ignored. Children reset both handlers to default before running.

The garbage collector is a very simple design. Every allocation goes through gc_malloc, which stores the pointer in a linked list attached to the shell instance. gc_free_all walks the list and frees everything. There is also gc_track for cases where we did not allocate the pointer ourselves but still need to free it, which is exactly the case for the buffer returned by readline.

## Testing

We tested the shell with manual tests for every builtin, every redirection, and every combination we could think of. We compared exit statuses against real bash, especially after errors, because getting the exit status right is half of what the evaluation looks for.

We also used the community minishell_tester from GitHub to catch edge cases we missed, ran valgrind with leak check on to confirm the garbage collector works, and tested signals with Ctrl-C during cat, during sleep, and during a heredoc.

The bugs I remember fixing on the parsing side were mostly about ordering. Quotes were stripped before expansion, which broke variables inside double quotes, so I had to expand first and then remove quotes. The variable for zero was expanded to an empty string instead of Minishell. Heredocs were expanded even when the delimiter was quoted, which the delimiter_quoted flag fixed. And a line like echo hi>>file without a space before the operator was tokenized wrong, which input_formating now handles.

## What I learned

Parsing looked simple on paper and turned out to be the part where every edge case opens another one. The difference between echo with extra spaces inside quotes and outside quotes, the interaction between quotes and variable expansion, the way quoted heredoc delimiters suppress expansion, the order in which redirects are applied, the difference between a syntax error and a command not found, all of these took reading and rereading and testing against real bash to get right.

The design decision that helped most was keeping two fields in the token, the type and the quote type. Once each token knew what it was and whether it came from quoted text, every stage after it became straightforward. Validation, expansion, AST construction, and heredoc handling all read that information instead of re-parsing the raw strings.

## Resources

The 42 minishell subject. The bash reference manual, which I used mostly for parsing rules, how quotes interact with expansion, what counts as a syntax error, and the exact wording of error messages. The GNU readline documentation. The man pages for fork, execve, and dup2, which I read for context on the execution side. A few articles about writing a shell in C, which I read before starting. And a lot of discussions with peers at 42 about token design, AST shape, and heredoc ordering.

### How AI was used

I used AI as a learning and debugging tool, not as a code generator. Every line in the parsing files was written, tested, and can be explained by me. My teammate can say the same about the execution files.

I used it mainly for three things. First, to understand specific bash behaviors when the manual was not clear enough on its own, like how quotes interact with expansion or why quoted heredoc delimiters disable it. I always verified the answer by running the same input in real bash and comparing.

Second, to debug. When a token was misclassified, or when an unclosed quote made the shell crash, or when the exit status was wrong after a syntax error, I described the symptom and asked for possible causes. I then tested each hypothesis in a small isolated program before touching the parser.

Third, to help me write this README in a way that reads clearly. The technical content, the design decisions, and the descriptions of the code are mine.

I followed the 42 rules carefully. No AI generated code was committed. I can defend every function I wrote, and my teammate can defend every function they wrote. During the defense we are both ready to walk through the parser, the AST, the expansion rules, or the heredoc logic and explain why each choice was made, not just what it does.
