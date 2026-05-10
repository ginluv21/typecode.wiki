# Custom Lessons

## Lesson file format

Lessons are plain `.txt` files. No special syntax - just the text you want to type.

```
int main(void) {
    printf("hello, world\n");
    return 0;
}
```

Rules:
- UTF-8 encoding
- Any printable characters are allowed
- Newlines are handled automatically (the cursor never stops on `\n`)
- Tab characters work correctly

## Built-in lessons

### Latin (base typing)

Located in `lessons/latin/`. 20 files with increasing difficulty:

| File | Content |
|------|---------|
| `01_home_row.txt` | Home row keys only |
| `02_top_row.txt` | Top row keys |
| `03_bottom_row.txt` | Bottom row keys |
| `04_numbers.txt` | Number row |
| `05_symbols.txt` | Special symbols |
| `06`-`10` | Mixed letters, common words, punctuation, brackets, operators |
| `11`-`15` | Short phrases, code lines, identifiers, easy sentences |
| `16`-`20` | Mixed sentences, code blocks, speed bursts, all keys, final test |

### Programming Languages

Located in `lessons/langs/`. Snippets organized by language:

- `c/` - variables, pointers, structs, loops, functions
- `python/` - basics, lists, functions, classes
- `javascript/` - variables, functions, arrays, async
- `bash/` - commands, loops, conditions
- `go/` - basics, functions, goroutines

## Adding your own lessons

**Option 1 - drop a file into a lessons folder:**

```bash
cp my_snippet.txt lessons/c/06_my_snippet.txt
```

The lesson selector scans the folder automatically - no config needed.

**Option 2 - load any file at runtime:**

Go to **Practice -> Load file** and enter the path to any file on your system. Works with source code, notes, anything.
