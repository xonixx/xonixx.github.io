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

## Overview of the field

## Implementation

### Challenges

## Optimization


