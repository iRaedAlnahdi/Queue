# Queue (C++)

A fixed-capacity queue built on a dynamic array, written as a class template.

## Operations

| Method | What it does |
|---|---|
| `equeue(x)` | Adds an item at the back |
| `dqueue()` | Removes the item at the front |
| `front()` / `back()` | Reads the first / last item |
| `length()` / `maxSize()` | Current size / capacity |
| `display()` | Prints the queue |

## Files

- `queue.h`: the `queue<type>` template
- `main.cpp`: a short demo

## Build

Open `OPQueue.sln` in Visual Studio, or:

```bash
g++ -std=c++17 main.cpp -o queue && ./queue
```
