
# FSCN - Fast Simple Component Notation

**Author:** [Pablo427](https://github.com/FSMN)  
**License:** Apache Version 2.0

---

## 1. Introduction

Modern information systems require multiple components, often consisting of a mix of different technologies and tiers. These systems are inherently hybrid and complex in terms of their architecture. Faced with this complexity, I began searching for a simple alternative to UML—a notation that would allow me to model components in an intuitive way, aligned with human perception. This idea ultimately led me to define FSCN: Fast Simple Component Notation.

## 2. Main idea

The core idea of RapidGraph is to define system components through the connections between them rather than by explicitly naming each node. Instead, symbolic badges on the connecting lines identify the type or role of each component. Surprisingly, this minimalist approach brings significant clarity to complex systems by emphasizing relationships over detailed labels, making models easier to understand and more intuitive.

## 3. Defined symbols (ofcourse anybody can extend that or change meaning)

![RapidGraph diagram](https://raw.githubusercontent.com/p3lk7i/RapidGraph25/main/symbols.png)

## 4. Example schema

![RapidGraph diagram](https://raw.githubusercontent.com/p3lk7i/RapidGraph25/main/system.png)

We see here that BOT sync data between SAP and database. Blazor app done in server side talk to database and also to API. REST api talk to database.
We don't have to describe boxes in any way we just use symbols on arrows to show what type of component is on the other end. In strang way I found 
that clear and easy to follow :)

## 5. Summary

The proposed graphical notation can be a base for modeling and creation of companion tools that will implement it. I found it easy to follow after 
understanding the symbols it become easy to identify schema of the systems. 
