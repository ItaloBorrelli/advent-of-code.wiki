# `parsec` Parsing

Using `parsec` in 2024 and `read_S_to_P` in 2022, here are some reminders of how to use parsers.

|Parser|What it does|
|-|-|
|`digit`|Parse a digit.|
|`string`|Parse the exact given string.|
|`many`|Parse 0 or more of the next parser.|
|`many1`|Parse 1 or more of the next parser.|
|`optional`|Runs a parser that is allowed to fail. If it doesn't find the content the parser continues on.|
|`try`|Runs a parser that is allowed to fail. If it doesn't find the content the parser backtracks and can reuse that input later.|

There are two main ways of writing a parser. The first is with the `do` notation, which is generally easier to understand, and the other is with fun operators, combinators, controls and applicatives.

Let's take an example where we take a list from a file where each row has an integer, a space, and then a string, or is empty and we want to get a tuple composed of those of type `Maybe (Int, String)`.

```txt
123 abc
1 ghf

69420 eee
```

Let's show both methods with this example:

## `do`

We can write a parser that returns the number and string, sequencing the process of the string as the parser reads it, and one that applies it with many:

```hs
parseLine :: Parser (Int, String)
parseLine = do
  number_portion <- read <$> many1 digit -- take at least one digit into number and apply read to the parser
  _ <- space -- look for a space character
  string_portion <- many1 anyChar -- take at least one character into the string_portion
  return (number_portion, string_portion)

parseAll :: Parser [Maybe (Int, String)]
parseAll = many (optional parseLine) `sepEndBy` newline 
```

## Without `do`