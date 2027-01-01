---
layout: post
title: 'TODO'
description: 'TODO'
image: TODO
---

# I've added bitwise operators to GoAWK

_December 2026_ <span class="no-llm">**TODO** No LLM was used to write this article</span>
                                    
## Motivation

Since the time I've experimented with [bytebeats](bytebeat_gawk.md) I realized I'm missing the full-fledged bitwise operators support in AWK.

For another reason on my current job project we highly depend on int64. We generate an int64 unique ID in which we pack a timestamp, application ID and data center ID. I don't want to [shell-out to bc](gawk_coprocess_speedup.md) to process them in my auxiliary AWK scripts.

Overall this brought me to an even more ambitious idea - to **TODO**. In my letter to [Ben Hoyt](https://benhoyt.com/), the author of GoAWK, I write:

> ...
> 
> I can elaborate a bit on my motivation. I'm lazily contemplating on the idea of creating an extended dialect of AWK for my personal experiments. Codename awk2 🙂. I'm thinking of multiline strings, built-in separate list vs hashmap data types, separate numeric data type for ints with better precision, like int64 or even BigInt, maybe built-in DB/JSON APIs + any other goodies, like some of the useful extensions of GAWK that I occasionally use.
>
> I want to keep it terse as it is (with autovivification), ergonomic, and try to fit the additions without introducing too much additional noise to the syntax (this is where Perl has failed).
>
> But I want to keep the minimalistic spirit of AWK. For example, I don't want to introduce classes or even first-class functions, modules/namespaces, etc. I want to keep it conceptually very simple, single file executable, the same as AWK itself. I also wish for more powerful regexps, like PCRE instead of ERE, with GoAWK I get this for free.
>
> Naturally I considered GoAWK as my starting point in this journey 😂.
> 
> ...

## Result

In my later email to Ben I write:

> Hi Ben!
> 
> I thought this might be interesting to you.
> 
> I've managed to add an int64 data type to GoAWK, it works seamlessly side-by-side with the default float64 representation. On top of that I've added bitwise operators. Had quite some problems with | and >> due to conflicts with the existing AWK syntax.
> 
> For a validation I implemented in it one of my favourite bytebeats YOUTUBE-LINK
> 
> The branch with my changes https://github.com/xonixx/goawk/tree/int64

Here is the YouTube link I've sent to Ben (please turn down the volume a bit before you click, just in case):

[![Bytebeat with AWK #2](https://img.youtube.com/vi/p2vtvzRQnGA/0.jpg)](https://www.youtube.com/watch?v=p2vtvzRQnGA)

Let me show you yet another code example.

```awk
function showBits(v,   i, mask, res) {
  mask = 0x80_00_00_00_00_00_00_00

  for (i = 0; i < 64; i++) {
    if (i > 0)
      if (i % 32 == 0)
        res = res "┇"
      else if (i % 8 == 0)
        res = res "┆"
    res = res ((v & mask) != 0 ? "1" : "0")
    mask >>>= 1
  }

  return res
}

BEGIN {
  printf "%25s : %s\n", "1234",                      showBits(1234)
  printf "%25s : %s\n", "0x80_00_00_00_00_00_00_00", showBits(0x80_00_00_00_00_00_00_00)
  printf "%25s : %s\n", "1<<63>>1",                  showBits(1<<63>>1)
  printf "%25s : %s\n", "1<<63>>>1",                 showBits(1<<63>>>1)
  printf "%25s : %s\n", "-1",                        showBits(-1)
}
```

This produces output:
```
                     1234 : 00000000┆00000000┆00000000┆00000000┇00000000┆00000000┆00000100┆11010010
0x80_00_00_00_00_00_00_00 : 10000000┆00000000┆00000000┆00000000┇00000000┆00000000┆00000000┆00000000
                 1<<63>>1 : 11000000┆00000000┆00000000┆00000000┇00000000┆00000000┆00000000┆00000000
                1<<63>>>1 : 01000000┆00000000┆00000000┆00000000┇00000000┆00000000┆00000000┆00000000
                       -1 : 11111111┆11111111┆11111111┆11111111┇11111111┆11111111┆11111111┆11111111
```

### What is implemented
      
#### 1. Seamless int64 support          
Historically AWK supported only double precision floats as the only numeric data type (`float64`).

In my implementation I add a seamless integration of double precision ints (`int64`) alongside with floats.  

This works in such a way that, roughly, each operation involving at least one float will result in float. Contrary if all operands are ints - the result is int (except for division, more on this later).

#### 2. Bitwise operators
          
Binary:
| Operators    | Operation                |
|--------------|--------------------------|
| `&` `&=`     | bit and                  |
| `\|` `\|=`   | bit or                   |
| `^` `^=`     | bit xor\*                |
| `<<` `<<=`   | bit left shift           |
| `>>` `>>=`   | bit right shift          |
| `>>>` `>>>=` | bit unsigned right shift |

\* `^` was repurposed from traditional AWK exponentiation for bit xor support. Instead, `**` is left as exponentiation operator. Reused the idea of Gawk here.
         
<div style="border: 1px #ccc dotted; padding: 1px 20px; border-radius: 10px;background: #fafffa">

☝️ Let's remind a difference between `>>` and `>>>`

- `>>` **Arithmetic right shift** (aka **signed right shift**) - fills the vacated left bits with the original sign bit 
- `>>>`	**Logical right shift** (aka **unsigned right shift**) - fills the vacated left bits with zeros

The behavior difference of the two shifts only shows on negative numbers.

Example:

| Expression  | Binary representation                                                     | Result                |
|-------------|---------------------------------------------------------------------------|-----------------------|
| `-12`       | `11111111┆11111111┆11111111┆11111111┇11111111┆11111111┆11111111┆11110100` | `-12`                 |
| `-12 >> 3`  | `11111111┆11111111┆11111111┆11111111┇11111111┆11111111┆11111111┆11111110` | `-2`                  |
| `-12 >>> 3` | `00011111┆11111111┆11111111┆11111111┇11111111┆11111111┆11111111┆11111110` | `2305843009213693950` |

Roughly speaking, `>>>` is needed when the language only has signed numeric type. Otherwise `>>` is enough to cover both roles based on signed/unsigned type of the operand. Therefore, I decided I need to add `>>>`, similarly to Java. 

</div>

Unary:
| Operator | Operation                    |
|----------|------------------------------|
| `~`      | bit not (bitwise complement) |


Clearly, bitwise operators require int operands. Therefore, floats will convert to ints before invoking the operator.
  
#### 3. Integer division operator

Initially, I tried to make the division operand logic the same, i.e. `floar / int -> float`, `int / float -> float`, `float / float -> float` but **`int / int -> int`**. But this quickly proved to be too backward-incompatible. So, integer division `//` was introduced. 

So now we have:
| Division operators | Operation                    |
|----------|------------------------------|
| `/` `/=`       | float division (as now) |
| `//` `//=`       | integer division |

Integer division first casts both operands to int. 

The idea came from Python, Lua. 

#### 4. Hexadecimal int literals

Similarly to JS, Java, Python, Go, etc.
                           
- `0xFF`
- `0xCafeBabe`

Please note, hexadecimal fractions (ex.: `0x2.1p10`) are not supported, though. 
                    
#### 5. Underscores in number literals
    
Similarly to JS, Java, Python, Go, etc.

- `10_000_000`
- `0x80_00_00_00_00_00_00_00`
- `1_2.3_4`

Please note, octal literals (ex.: `0644` or `0o644`) are not supported, though (at least, yet).

Apparently, both hexadecimals and underscores are backward-incompatible changes, because they change how AWK parses the existing code. GoAWK has `-d` switch that outputs an approximation of the parsed AST. Compare how this parses now:
```
$ ./goawk -d 'BEGIN { print 0x10, 10_000 }'
BEGIN {
    print 16, 10000
}
```

and how it parses in POSIX AWK:
```
$ goawk -d 'BEGIN { print 0x10, 10_000 }'
BEGIN {
    print 0 x10, 10 _000
}
```

(`0x10` is the string concatenation of `0` and the variable `x10`, and `10_000` is a concatenation of `10` and the variable `_000`)  

## Overview of the field

### JavaScript

From [link](https://www.w3schools.com/js/js_bitwise.asp):

>JavaScript stores numbers as 64 bits floating point numbers, but all bitwise operations are performed on 32 bits binary numbers.
> 
>Before a bitwise operation is performed, JavaScript converts numbers to 32 bits signed integers.
> 
>After the bitwise operation is performed, the result is converted back to 64 bits JavaScript numbers.

Obviously, JS numbers representation is the same as in AWK, so I could perfectly borrow the implementation approach. It proved to be working by the scale of the JS ecosystem. Somehow I didn't want to, because this gives me only `int32` whereas I wish for `int64`.
                                                     
One peculiarity is that all shift operators only use the lowest 5 bits of the shift count (effectively, modulo 32). So `5 << 33` is the same as `5 << 1`. 

Otherwise, JS implements the standard C semantics of bitwise operators.

### GAWK

The GAWK's approach to the question is beautifully described in https://www.gnu.org/software/gawk/manual/html_node/Bitwise-Functions.html.
 
First thing to note, GAWK supports a set of bitwise functions instead of operators.

I would say GAWK bitwise semantics is at once better and worse, than the one of JS.

Better:

- It gives 53 bits ints precision (vs 32 for JS)

Worse:

- It doesn't support negatives
- It allows you to do bitwise operations on numbers more than 2^53, but you can get unexpected results due to precision loss in double ↔ int conversions. Reminder: doubles can exactly represent every integer under 2^53, whereas only even ones in range 2^53 - 2^54, only multiples of 4 in the range 2^54 - 2^55 and so on. 

Example of this inconsistency:
```sh
$ gawk 'BEGIN { print or(lshift(1, 54),4) }'
18014398509481988 # GOOD

$ gawk 'BEGIN { print or(lshift(1, 54),5) }'
5                 # ???

$ gawk 'BEGIN { print or(lshift(1, 54),8) }'
18014398509481992 # GOOD
```

Compare to my implementation:
```sh
$ ./goawk 'BEGIN { print (1 << 54 | 4) }'
18014398509481988 # GOOD

$ ./goawk 'BEGIN { print (1 << 54 | 5) }'
18014398509481989 # GOOD

$ ./goawk 'BEGIN { print (1 << 54 | 8) }'
18014398509481992 # GOOD
```
   
### Lua

In the recent versions Lua uses the very same idea for the numeric type to have two underlying representations (float + int). I'm almost certain that my design decision here has been affected by the one of Lua. 

## Challenges

Before starting the implementation I've envisioned quite a few challenges. You see, the [syntax of AWK is really ad-hoc](awk_tech_notes.md#about-awk-syntaxgrammar). I was afraid I can not simply fit the operators into the existing language without breaking something. Probably, there was a reason Gawk chose an approach with functions instead of operators, I thought.

I did some prior analysis to try to identify where I will have problems.

- `|` - bitwise OR
  - Can clash with `print items | command`
  - Can clash with `command | getline`
- `^` - Is taken for exponentiation, plan to repurpose
- `~` - unary bitwise negation
  - Check how it plays with AWK's regex match operator `s ~ /regex/`
  - the conflict is in parsing `a ~b` as concatenation of `a` and `~b` or as match `a ~ b`
    - but this is the same conflict as in `a - b` as concatenation of `a` and `-b` or as subtraction `a - b` and this is solved, so probably, not a big deal.
- `>>` - right shift
  - we have a clash with AWK's print-to-file redirection `print items >> output-file`. But somehow this is not a problem for `>`.

Later, when it came to integer division `//` I found yet another conflict: a clash with the empty regex literal. 
               
It appeared though, the major part of the items above didn't cause much trouble. This is because using the same token in different syntactic context automatically resolve a potential ambiguity.

## Implementation

Conceptually, the main idea for this piece of work was to add bitwise operators support equivalent to the one of C: https://www.eecs.northwestern.edu/~wkliao/op-prec.htm

I observed that current AWK existing operators precedence rules https://www.gnu.org/software/gawk/manual/html_node/Precedence.html roughly match the C precedence above.

So generally it should be possible to insert the missing binary operators to match the C grouping/precedence.

To better understand what will follow I advise first to read two writings by Ben Hoyt on GoAWK architecture:
- [GoAWK, an AWK interpreter written in Go](https://benhoyt.com/writings/goawk/)
- [Optimizing GoAWK with a bytecode compiler and virtual machine](https://benhoyt.com/writings/goawk-compiler-vm/)

Let's remind real quick. The execution in GoAWK roughly consists of the following steps

1. Lexing
2. Parsing to AST
3. Compiling AST to bytecode
4. Executing the bytecode on the VM

In my change I needed to make changes at each step.
         
Overall the diff that show the essence of the changes (not includes optimization) is https://github.com/xonixx/goawk/compare/master...9ca15c50d7 

### Lexer

Previously both `1.23` and `123` produced a `NUMBER` token. Now `1.23` keeps to be `NUMBER`, however `123` is lexed as a new token `INT`.

Also, the following new tokens are added: 

| token | represents | duplicates token |
| --- | --- | --- |
| `BIT_AND` | `&` | |
| `BIT_AND_ASSIGN` | `&=` | |
| `BIT_XOR` | `^` | |
| `BIT_XOR_ASSIGN` | `^=` | |
| `BIT_LSHIFT` | `<<` | |
| `BIT_LSHIFT_ASSIGN` | `<<=` | |
| `BIT_OR_ASSIGN` | `\|=` | |
| `BIT_RSHIFT_ASSIGN` | `>>=` | |
| `BIT_RSHIFT_UNSIGNED` | `>>>` | |
| `BIT_RSHIFT_UNSIGNED_ASSIGN` | `>>>=` | |
| `DIV_INT` | `//` | |
| `DIV_INT_ASSIGN` | `//=` | |
| `BIT_OR` | `\|` | `PIPE` |
| `BIT_NOT` | `~` | `MATCH` |
| `BIT_RSHIFT` | `>>` | `APPEND` |
         
Since `^`, `^=` were repurposed from exponentiation to xor, the following tokens were changed:

| token | now represents |
| --- | --- |
| `POW` | `**` |
| `POW_ASSIGN` | `**=` |

Also, the lexing logic was adjusted to cover lexing hexadecimals and numbers with underscores. In both cases I tried to be consistent with the lexing rules in Go/Java.  
## Optimization

TODO PeekToken why need?


