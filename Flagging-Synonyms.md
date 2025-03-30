In the documentation for this package, we refer to 'flagging' words or tokens.
By this, we mean marking them with a user-defined annotation, like '°' or '†'
that has some special meaning.

The general idea is that we study some cards where English is on the front,
and the target language (German in this case) is on the back. In our notes,
the primary answer is in `de1`, which is the translation(s) of `en1`.

The point is that are sometimes (or often) multiple German words with the
same meaning, so there may be more than one entry in
`de1`. This makes the card more difficult.
Furthermore, we do not think it is particularly useful to make ourselves
remember all possible German synonyms for a given English word. It would
be a challenging task to come up with all possible *English* synonyms for
a given English word!

Instead, if there
are a lot of synonyms, we mark the less common words with a character that
we call a flag (e.g., '°' or '†'). When a word is flagged, we allow the
card to be considered 'right' even we can't produce the flagged word(s). We
use '†' to indicate that the word or phrase is included unflagged elsewhere
in our database, and we use '°' otherwise.

We still want to ensure we have receptive knowledge of a flagged word, so
the [code for Example 1](https://github.com/ghrgriner/flawful/blob/main/src/flawful/examples/example1.py)
calls a function in [de1_flagged.py](https://github.com/ghrgriner/flawful/blob/main/src/flawful/examples/de1_flagged.py)
that makes notes (that will be turned into flashcards)
where tokens that only appear as flagged in `de1` are the front sides
of the cards.

The back side of each card is obtained by parsing `de_notes` 
to look for tokens that are formatted in a certain way or by defaulting to
`en1`. This last part is perhaps unnecessarily complex and there doesn't
seem to be a good way to automatically extract hints or expressions for the
cards for these flagged words. Therefore, users may want to consider simply
keeping the raw data for the flashcards for the flagged words in a separate
flat input file and processing that file similarly to the main file
processed in [example1.py](https://github.com/ghrgriner/flawful/blob/main/src/flawful/examples/example1.py).

# Graying-Out Flagged Rows in Prompt / Answer Table

The example program can be modified to gray-out flagged rows of
the generated HTML table.
In [example1.py](https://github.com/ghrgriner/flawful/blob/main/src/flawful/examples/example1.py),
define `tr_class` and pass a class attribute for each row in the `tokenized_tr_class` parameter when calling
`make_prompt_and_answer_table`.

```
def tr_class(prompt_str, flags, sep=';'):
    ret_list = []
    flag_set = set(flags)
    for item in prompt_str.split(sep):
        ret_list.append('flag' if not flag_set.isdisjoint(item) else '')
    return sep.join(ret_list)

...

make_rv = [
    flawful.make_prompt_and_answer_table(
        prompts=[r[0],''], answers=[r[1],r[2]],
        tokenized_prompts=r[3], tokenized_answers=r[4],
        tokenized_tr_class=tr_class(r[4], flags),
        drop_empty_rows=True)
    for r in df[['de1_prompt','de1_at1_sd1_color','de2','de3_prompt',
                 'de3_color']].values
          ]
```

Then, update the CSS styling in the note template for Anki:
```
.flag {
  background-color: lightgray;
}
```