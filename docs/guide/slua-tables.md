---
layout: default
title: Tables
---

## TABLES

In SLua, a table is the fundamental and most versatile tool for organizing data.
- Think of a table as an organized box where every item we put inside (the **value**) has a unique label (the **key**) so we can look it up later.
- This combination of a key and its associated value is called a **key-value pair**, similar in structure to JSON objects or Second Life's Linkset Data.
- While other programming languages have separate data types for lists, arrays, dictionaries, and objects, SLua uses tables for all of them.
- Even SLua's built-in libraries—such as `table`, `string`, `math`, and `ll`—are tables containing functions and constants.

Tables are flexible containers with very few rules about what they can hold:
- **Values** can be of any data type: numbers, strings, booleans, vectors, rotations, functions, and even other tables.
- **Keys** can also be almost any type—most commonly numbers or strings, as well as UUIDs—**except `nil`**.
- Assigning `nil` as a value removes that entry from the table, while trying to use `nil` as a key causes a runtime error. *(Note that an empty string `""` is a valid value and key, not `nil`.)*

A few important behaviors to keep in mind when working with tables:
- **Dynamic size:** Tables don't have a fixed size; they grow and shrink automatically as we add or remove items, up to the available script memory.
- **Stored in script memory:** Like any other variable, tables live in script memory and are cleared when the script is reset or saved.
- **Mutable and passed by reference:** Tables are modified directly in place, and variables store a *reference* to a table rather than a separate copy.
  - If we write `local copy = original`, both variables point to the exact same table; changing one also changes the other.

All tables work the same way under the hood, but in practice we mostly use them with two main "personalities":
- **As an array:** An ordered sequence of items where the keys are consecutive integer numbers starting at `1` (`1`, `2`, `3`, ...), ideal for a list of similar things like names or scores.
- **As a dictionary:** A collection of labeled information where keys are descriptive (like `"name"`, `"age"`, and `"city"` for a person, or a user's UUID).
  - Unlike arrays, dictionaries have no guaranteed order—entries are stored internally for fast lookup, so looping through them produces an unpredictable order.
- We can also **nest** tables inside one another, such as an array of dictionaries or a dictionary of dictionaries, to represent complex, structured data.

