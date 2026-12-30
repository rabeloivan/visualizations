# Visualizations

Step-by-step drawings of C and of the computer that runs it, for 42 students and anyone learning, that show what the code
does in memory:

- **[C fundamentals](#c-fundamentals):** bits, data types, pointers, arrays, strings and vectors.
- **[The computer](#the-computer):** from a grain of sand to logic gates, memory, programs and the cache.
- **[42 projects](#42-projects):** `libft`, `ft_printf`, `get_next_line` and `push_swap`, function by function.
- **Code next to the picture:** most sections put the code beside the memory it changes, before and after.
- **Common mistakes:** the fundamentals and `libft` drawings end with a summary that lists the usual errors.

> Unofficial, not affiliated with 42.

I made these visualizations for my own study. I am sharing them because they may help others too.

![Part of the bits and bytes drawing: three bit masks applied to the number 42, bit by bit, next to the C functions that do it](assets/bit-masks.png)

## Install

There is nothing to install: click a drawing below and it opens in [Excalidraw](https://excalidraw.com), in your browser.

To keep a copy of all of them:

```bash
git clone https://github.com/rabeloivan/visualizations.git
```

<details>
<summary><b>How do I open the files I downloaded?</b></summary>

Drag a `.excalidraw` file into [excalidraw.com](https://excalidraw.com), or open it in VS Code with the
[Excalidraw extension](https://marketplace.visualstudio.com/items?itemName=pomdtr.excalidraw-editor).

</details>

<details>
<summary><b>Excalidraw asks to replace my content.</b></summary>

Excalidraw keeps the last drawing you opened, and the new one takes its place. If it was a drawing from this page, click
**Replace my content**: nothing is lost. If it was yours, save it first, or open the link in a private window.

</details>

## Usage

Each drawing is one large canvas, split into numbered sections. Read them in order: the later ones use the earlier ones.
Scroll to move, and hold `Ctrl` or `Cmd` while you scroll to zoom.

A drawing can open in the middle. Press `Shift+1` to zoom out, then scroll up to the title and section 1.

### C Fundamentals

Start here if C is new to you, in this order:

| Drawing | What it explains |
| --- | --- |
| [Bits and bytes](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/c-fundamentals/1-bits-and-bytes.excalidraw) | Base 2, hexadecimal, bitwise operators, shifts, masks, flags and byte order |
| [Data types](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/c-fundamentals/2-data-types.excalidraw) | Integers, `char`, `bool`, `float`, `size_t`, overflow and conversions |
| [Pointers, arrays, strings and vectors](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/c-fundamentals/3-pointers-arrays-strings-vectors.excalidraw) | Addresses, pointers to pointers, `argv` and an array that grows |

### The Computer

What is under the code. It can be read before or after C, and it refers to the C fundamentals for some details.

| Drawing | What it explains |
| --- | --- |
| [How a computer works](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/computer/how-a-computer-works.excalidraw) | Transistors, logic gates, addition, memory, instructions, the clock and the cache |

### 42 Projects

These drawings contain the code of a finished solution. If you are doing the project, try it yourself first.

| Project | Drawing | What it explains |
| --- | --- | --- |
| `libft` | [C library](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/libft/1-libc.excalidraw) | The functions rewritten from the C library, from `ft_isalpha` to `ft_strdup` |
| `libft` | [Additional functions](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/libft/2-additional.excalidraw) | New strings, `ft_split`, `ft_itoa` and output |
| `libft` | [Linked lists](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/libft/3-lists.excalidraw) | Creating, joining, walking, copying and freeing nodes |
| `ft_printf` | [The whole project](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/ft_printf/ft_printf.excalidraw) | Variable arguments, each conversion, write errors and the Makefile |
| `get_next_line` | [The whole project](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/get_next_line/get_next_line.excalidraw) | The static buffer, each call step by step, every `malloc` and `free`, and the bonus |
| `push_swap` | [Parsing](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/push_swap/parse.excalidraw) | From the arguments to the stack: flags, numbers, duplicates and ranks |
| `push_swap` | [Stacks and operations](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/push_swap/core.excalidraw) | The ring buffer and the operations, such as `sa`, `pb` and `rra` |
| `push_swap` | [Metrics](https://excalidraw.com/#url=https://raw.githubusercontent.com/rabeloivan/visualizations/main/push_swap/metrics.excalidraw) | Checking if the stack is sorted, and measuring its disorder |

The code of three of them is public: [libft](https://github.com/rabeloivan/libft),
[ft_printf](https://github.com/rabeloivan/ft_printf) and [get_next_line](https://github.com/rabeloivan/get_next_line).

## Acknowledgments

These visualizations were made with [Claude](https://claude.com) and [Excalidraw](https://excalidraw.com).

[How a computer works](#the-computer) is based on a [video by Charles Zheng](https://www.instagram.com/p/Dev8BHVBea_/).

## License

MIT. See [LICENSE](LICENSE).
