Compiler Design: Top-Down and Bottom-Up Parsing

This project demonstrates two important parsing techniques used in compiler design:

Top-Down Parsing

Bottom-Up Parsing

The implementation is written in Python and shows how expressions are tokenized and parsed using grammar rules.

Project Overview

Parsing is a core phase of a compiler where a sequence of tokens is analyzed according to grammar rules.
This project compares two approaches:

Top-Down Parser – starts from the start symbol and tries to derive the input string.

Bottom-Up Parser – starts from the input string and reduces it to the start symbol.

Both approaches are implemented using arithmetic expressions.

Example expression:

3 + 4 * 5
Files in the Project
TOA_IM(Top down).ipynb
TOA_IM-PLEMENTATION.ipynb
Top Down Notebook

Implements a parser that:

Reads tokens

Checks grammar rules

Builds the parse structure from root to leaves.

Bottom Up Notebook

Implements:

Tokenization using regex

Reduction rules

Expression evaluation through grammar reduction.

Top-Down Parsing

Top-down parsing begins from the start symbol and tries to match the input expression step by step.

Main components in the code:

Parser class

Token navigation

Grammar rule checking

Recursive parsing

Concept used:

E → E + T | E - T | T
T → T * F | T / F | F
F → (E) | number
Bottom-Up Parsing

Bottom-up parsing works in the opposite direction.

Steps:

Tokenize the input expression

Apply reduction rules

Convert tokens into grammar symbols

Reduce until reaching the start symbol.

Example tokenization:

Input: 3+4*5
Tokens: [3, +, 4, *, 5]

Then reductions are applied according to grammar rules.

Technologies Used

Python

Regular Expressions

Jupyter Notebook

Basic Compiler Design Concepts

How to Run

Install Python

Open Jupyter Notebook

pip install notebook
jupyter notebook

Open the notebooks

TOA_IM(Top down).ipynb
TOA_IM-PLEMENTATION.ipynb

Run the cells to see parsing results.

Learning Objectives

This project helps understand:

Lexical tokenization

Context-free grammar

Recursive parsing

Expression evaluation

Difference between parsing strategies

Future Improvements

Add parse tree visualization

Support more grammar rules

Convert to a full compiler front-end

Add error handling

Build GUI for expression parsing
