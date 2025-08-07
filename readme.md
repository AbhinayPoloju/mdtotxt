# Piping and Output Redirection Commands Reference

## Output Redirection Operators

| Command/Operator | Syntax | Description | Example |
|------------------|--------|-------------|---------|
| `>` | `command > file` | Redirect stdout to file (overwrite) | `ls > files.txt` |
| `>>` | `command >> file` | Redirect stdout to file (append) | `echo "new line" >> log.txt` |
| `<` | `command < file` | Redirect file content to stdin | `sort < names.txt` |
| `2>` | `command 2> file` | Redirect stderr to file (overwrite) | `ls /nonexistent 2> errors.txt` |
| `2>>` | `command 2>> file` | Redirect stderr to file (append) | `make 2>> build_errors.log` |
| `&>` | `command &> file` | Redirect both stdout and stderr to file | `./script.sh &> output.log` |
| `&>>` | `command &>> file` | Redirect both stdout and stderr to file (append) | `./script.sh &>> output.log` |
| `2>&1` | `command > file 2>&1` | Redirect stderr to wherever stdout is going | `ls /tmp /fake 2>&1 > all_output.txt` |
| `1>&2` | `command 1>&2` | Redirect stdout to stderr | `echo "Error message" 1>&2` |

## File Descriptors

| Descriptor | Name | Description | Example |
|------------|------|-------------|---------|
| `0` | stdin | Standard input | `command 0< input.txt` |
| `1` | stdout | Standard output | `command 1> output.txt` |
| `2` | stderr | Standard error | `command 2> errors.txt` |
| `3-9` | Custom | User-defined file descriptors | `exec 3> custom.log` |

## Piping Commands

| Command/Operator | Syntax | Description | Example |
|------------------|--------|-------------|---------|
| `\|` | `command1 \| command2` | Pipe stdout of command1 to stdin of command2 | `ps aux \| grep nginx` |
| `\|&` | `command1 \|& command2` | Pipe both stdout and stderr to command2 | `make \|& less` |
| `tee` | `command \| tee file` | Write output to both stdout and file | `ls \| tee file_list.txt` |
| `tee -a` | `command \| tee -a file` | Append output to both stdout and file | `date \| tee -a timestamps.log` |

## Advanced Redirection

| Command/Operator | Syntax | Description | Example |
|------------------|--------|-------------|---------|
| `/dev/null` | `command > /dev/null` | Discard output (black hole) | `command > /dev/null 2>&1` |
| `/dev/stdin` | `command < /dev/stdin` | Explicitly use stdin | `cat < /dev/stdin` |
| `/dev/stdout` | `command > /dev/stdout` | Explicitly use stdout | `echo "test" > /dev/stdout` |
| `/dev/stderr` | `command > /dev/stderr` | Explicitly use stderr | `echo "error" > /dev/stderr` |
| `<<<` | `command <<< "string"` | Here-string (pass string as stdin) | `grep "pattern" <<< "test pattern here"` |
| `<<` | `command << EOF` | Here-document (multi-line input) | `cat << EOF > file.txt` |
| `<<-` | `command <<- EOF` | Here-document with tab stripping | `cat <<- EOF` |

## Process Substitution

| Command/Operator | Syntax | Description | Example |
|------------------|--------|-------------|---------|
| `<()` | `command <(other_command)` | Process substitution as input | `diff <(ls dir1) <(ls dir2)` |
| `>()` | `command >(other_command)` | Process substitution as output | `echo "test" > >(cat -n)` |

## Named Pipes (FIFOs)

| Command | Syntax | Description | Example |
|---------|--------|-------------|---------|
| `mkfifo` | `mkfifo pipe_name` | Create a named pipe | `mkfifo mypipe` |
| Using FIFO | `command > pipe & command2 < pipe` | Write to and read from named pipe | `ls > mypipe & cat < mypipe` |

## Common Combinations and Use Cases

| Use Case | Command | Description |
|----------|---------|-------------|
| Silent execution | `command > /dev/null 2>&1` | Suppress all output |
| Log everything | `command > output.log 2>&1` | Capture both stdout and stderr |
| View and save | `command \| tee output.txt` | Display output and save to file |
| Filter and count | `command \| grep pattern \| wc -l` | Count matching lines |
| Sort and unique | `command \| sort \| uniq` | Remove duplicates from sorted output |
| Page through output | `command \| less` | View long output page by page |
| Background logging | `command >> log.txt 2>&1 &` | Run in background with logging |
| Split output | `command \| tee >(grep error) \| grep success` | Process output in multiple ways |

## File Descriptor Manipulation

| Command | Description | Example |
|---------|-------------|---------|
| `exec 3> file` | Open file descriptor 3 for writing | `exec 3> debug.log` |
| `exec 3< file` | Open file descriptor 3 for reading | `exec 3< input.txt` |
| `exec 3<&0` | Duplicate stdin to fd 3 | `exec 3<&0` |
| `exec 3>&1` | Duplicate stdout to fd 3 | `exec 3>&1` |
| `exec 3>&-` | Close file descriptor 3 | `exec 3>&-` |

## Practical Examples

### Example 1: Complete logging
```bash
./script.sh > output.log 2>&1
# Redirects both stdout and stderr to output.log
```

### Example 2: Separate logging
```bash
./script.sh > success.log 2> error.log
# stdout goes to success.log, stderr goes to error.log
```

### Example 3: Conditional processing
```bash
command 2>/dev/null || echo "Command failed silently"
# Suppress errors but handle failure
```

### Example 4: Multiple pipes
```bash
ps aux | grep nginx | awk '{print $2}' | xargs kill
# Find nginx processes, extract PIDs, and kill them
```

### Example 5: Here-document
```bash
cat << EOF > config.txt
server {
    listen 80;
    server_name example.com;
}
EOF
```
