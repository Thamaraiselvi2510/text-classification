# Rule-Based Sentiment Classification

This project implements a simple rule-based sentiment classifier in
Python.\
The classifier evaluates a single word and categorizes it as **good**,
**bad**, or **normal** based on predefined positive and negative word
lists.

## Files

### `rule_based_sentiment.py`

This script contains: - A list of positive words - A list of negative
words - A function `classify_word(word)` that: - Normalizes and checks
the input word - Returns `"good"` if it is positive - Returns `"bad"` if
it is negative - Returns `"normal"` otherwise

## How It Works

1.  The input word is stripped and converted to lowercase.
2.  The classifier checks if it appears in the positive set.
3.  If not, it checks the negative set.
4.  If it appears in neither, the label defaults to `"normal"`.

## Example

``` python
for test in ["no"]:
    print(test, "->", classify_word(test))
```

Output:

    no -> normal

## Usage

Run:

``` bash
python rule_based_sentiment.py
```

You can extend the lists of positive and negative words to improve
classification accuracy.

## License

This project is free to use and modify.
