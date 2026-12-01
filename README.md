# Python Registration and Login Exercise

A 2022 Jupyter exercise that implements a terminal-style registration and login flow in Python. It explores how a program collects input, checks account rules, and persists records across runs using a local text file.

## Program flow

The menu routes to registration, login, or a lookup demonstration. Registration checks the requested username, collects an email and password, checks confirmation, and appends a record. Login reads the file and compares the supplied credentials. The email and password helper functions illustrate string checks and repeated prompts.

The project uses Python's standard library and a comma-separated text file as a teaching aid. Records contain plaintext passwords, and the lookup path can reveal a stored password. Keep the exercise offline and use invented credentials only. An application handling real accounts would need hashed password storage, a time-limited reset flow, and tests for empty input, duplicate users, and malformed records.

The exercise uses menu branching, string validation, dictionary lookup, and text-file I/O. The observable outcomes are successful registration, credential match or rejection, and duplicate-name handling. It includes no performance measurements.

## Run a local demonstration

Open the [notebook](RegLog.ipynb) in Jupyter. Work in a disposable copy with an empty `textfile.txt` beside the notebook. Run the setup and menu cells and register a fictional account. Check that signing in with the same values succeeds, a wrong password fails, and a duplicate username is rejected. The text file is the only persistent state.
