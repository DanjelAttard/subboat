# SubBoat

A .NET 10.0 console application that discovers the longest English word where removing each individual letter results in another valid English word.

## Project Overview

This project originated from a simple linguistic puzzle: removing any letter from the word "boats" results in valid English words (b**o**ats→oats, b**o**ats→bats, **b**oats→oats, boa**t**s→boas, boat**s**→boat).

SubBoat extends this concept to find the longest English word that satisfies this property—a word where removing each of its letters (one at a time) produces another valid English word.

### Approach: Spec-Driven Development

This project is part of a portfolio showcase using [spec-driven development](https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ebe5d9f29), specifically spec-anchored methodology. The specification (this README) serves as the primary guide for AI-assisted development.

## Algorithm

The application follows this three-step approach:

### 1. Parse Dictionary
- **Input**: Load `words_alpha.txt` (one word per line)
- **Data Structure**: Create a dictionary/map where:
  - **Key**: Word length (integer)
  - **Value**: HashSet or List of words of that length (for O(1) or O(log n) lookup)
- **Output**: A complete length-indexed dictionary of all valid English words
- **Implementation Notes**: Normalize words (convert to lowercase), handle edge cases like empty lines

### 2. Search for Candidate
- **Starting Point**: Begin with the longest word length in the dictionary (typically 20+ characters)
- **Iteration**: For each word at the current length:
  - **Validation Loop**: For each letter position in the word (0 to word.length - 1):
    - Create a subword by removing the letter at that position
    - Check if this subword exists in the dictionary at length-1
    - If any removal does NOT produce a valid word, reject this candidate and move to the next word
  - **Success Condition**: If ALL letter removals produce valid words, this word satisfies the condition
- **Backoff**: If no valid word is found at the current length, decrement length and repeat
- **Termination**: Stop when a valid word is found or when length reaches a minimum (e.g., 2)

### 3. Display Result
- **Output**: Print the discovered word to the console
- **Optional**: Display additional information such as:
  - The word length
  - All valid subwords created by removing each letter
  - Search statistics (words examined, length levels checked)

## Prerequisites

- .NET 10.0 SDK or later

## Building

```bash
dotnet build
```

## Running

```bash
dotnet run --project SubBoat
```

## Project Structure

- `SubBoat/Program.cs` - Main application entry point
- `SubBoat/SubBoat.csproj` - Project configuration file

## Data Source

This project uses the English word list from [dwyl/english-words](https://github.com/dwyl/english-words) (`words_alpha.txt`). Special thanks to the dwyl project for maintaining this comprehensive English word dictionary.
