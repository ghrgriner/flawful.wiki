This page is intended to provide a non-technical summary of how we set up
flashcards to learn a foreign language. Code is provided in this package
that implements the principles described here.

For the sake of concreteness, and for consistency with the example provided
in this package, we describe the situation where an English language speaker
is learning German.

# Types of Cards Created

## Cards From Primary Input File

We have a flat primary input file that maps English word(s) or phrase(s)
to German word(s) or phrase(s). We will only
mention words in the remainder of this document, but these comments also apply
to phrases. The file has other fields that are described [here](Example-1-(German-flashcards)).
From this input file, we first generate two types of cards:

* **Card Type 1**: Cards where the prompt is in English and the answer is in German, and

* **Card Type 2**: Cards where the prompt is in German and the answer is in English

For both these previous card types, we also have prompts for related words,
expressions using the word, perhaps compounds words that include the base word.
We present these prompts and answers in a table, so we will refer to this as a
'table of expressions'. This table of expressions is especially useful for the
case where a given English word translates in different contexts to different
German words, as then a prompt for each such context can be provided.

For a given note (input row), we do not in general study both cards. Instead,
we assign each note a chapter that represents the order we are studying the
words. For the notes below some chapter cut-off or for notes that have multiple
primary German answers, we study the cards with English
on front, and above the cut-off we study the cards with German on front. In
the example code, we use Chapter 5 as a cut-off, but in practice, we use a
cut-off a little above the CEFR B1 level.

As an aside, learners should not feel pressure to be able to produce every word actively.
For example, the instructions for the Goethe Institute DTZ test note that
test-takers should have a good passive command of the vocabulary in the list
they provide. They do not state what proportion of words a test-taker must
actively know.

If there was a one-to-one relationship between German and English word(s) and
phrase(s), these cards would be sufficient. However, there are sometimes cases
where there are many German synonyms for the same English word. We want to be
able to recognize these synonyms, but in many situations we do not care about
being able to produce them all. Therefore, we [flag](Flagging-Synonyms) these synonyms with a
special character (e.g., '°' or '†'). The purpose for this is twofold. First,
when we study the card, we know we are not required to produce these words
for the answer. We might try to do so anyway, but if we fail, we don't count
the card wrong. Second, the example code will automatically generate notes for
a third type of flashcard for these flagged word as follows:

* **Card Type 3a**: These cards have the German word on the front. The back
will be a German or English word, and perhaps additional information. However,
they will not have a hint or a table of expressions. 

This third type is generated automatically. We have a field where the definitions
of the German words can be stored, and we use shorthand, such as '4=2 (additional comment)'
to indicate that the answer for the fourth German word in the primary answer field
is the second German word in the same field. The additional comment is also automatically
placed on the backside of the card. We also allow the shorthand '4: definition and comment'
for the cases where we don't think any of the other German words in the primary answer field
would be a suitable definition for word 4.

The advantage of this approach is it is reusing information that is already on the notes 
for **Card Types 1 and 2**. The disadvantages are that (1) we must be careful to update the
definition field when we add or remove words from the primary answer, (2) giving hints and
providing a table of expressions in this format would be complicated and is therefore not
supported.

## Cards From Additional Input File

To resolve the limitations of **Card Type 3a**, we create an additional input file that
will be used to generated a fourth card type. The expectation is that a German word will
be on the front, or perhaps a German cloze phrase. This input file has fields that support
adding hints and a table of expressions.

* **Card Type 3b**:  one note for every row in this additional input file. We call this
'Card Type 3b' instead of 'Card Type 4' because we implement Card Types 3a and 3b using
a single Anki Card Type.

# Note Types

The four card types described above are implemented using two note types. The first note
type is used for Card Types 1 and 2, and the second is used for Card Types 3a and 3b.

# Order Words are Studied and Integration with Textbooks or Other Study Plans

Retention of words will be higher if the user does drills that requires production
of the words being studied. Furthermore, language is more than just vocabulary. We therefore
strongly suggest users follow a textbook or some other organized study plan. Ideally,
this study plan would have a vocabulary list already made that can then be fed into
the provided program. The chapters from the study plan can be used to define the order
the words are studied, either by sorting the output notes file by chapter, or by
assigning a tag for every chapter and filtering by tag when studying. Users can override
this automatically calculated chapter, if desired.

# Images

We have seen it suggested that users should have an image on the card instead
of English, so that the user does not over-rely on always translating to English. This
seems like a reasonable suggestion for words where a picture is closely associated with
the word. For more complex phrases or words not easily represented by a picture,
we are less certain of the benefit. In any case, we do not use images on our cards, but
the program could be extended relatively easily to support them.

# Pre-Made Decks
To be completed ...

# AI-Made Decks
To be completed ...
