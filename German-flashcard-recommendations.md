# Introduction

When describing the input notes file for [Example
1](Example-1-(German-flashcards)) we discuss recommended deck contents
in terms of the fields to include in a notes file, but we did not go
into detail on the contents of DE1 and DE3.

To summarize, we recommend allowing DE1 to contain multiple German
words with the same English meaning, but we have not described how
many words to include. We also recommend that DE3 contain expressions,
closely related words, or alternate definitions for the words in DE1,
with the prompts for these answers in DE3_PROMPT.

We describe here some principles for adding words and
expressions to DE3. We do not describe DE2 on this page, as [we
recommend](Example-1-(German-flashcards)#DE2) that values in this
field are set according to the values in DE1.

As we did when discussing the Example 1 input notes file, we refer
to fields in the input notes file using upper-case for readability,
although the names are lower-case in the example program and actual
text file.

# Recommendations

For early chapters, we recommend the following contents:

* If the word is a month or season, add ‘im ~’ to DE3 and ‘in
~’ to DE3_PROMPT.

* If the word is a day of the week, add ‘am ~’ to DE3 and ‘on
~’ to DE3_PROMPT.

* If the word is a location in a city, add the expressions ‘I am
at/in the ~’, ‘I go to the ~’, in order to learn the appropriate
preposition used as well as to start practicing cases with fixed
expressions.

* If the word is a country that takes a definite article, add the
expressions ‘I live in ~’, ‘I travel to ~’. For other countries
that don’t take the definite article, pick a few countries to add
these expressions, but it doesn’t seem necessary to add for all.

* Include prepositional complements of adjectives, and verbs.

- Some common verbs with prepositional complements are listed
[here](https://coerll.utexas.edu/gg/gr/vphr_01.html).

* Indicate objects of verbs as described in the DE3 section
[here](Example-1-(German-flashcards#DE3)).

* If the verb is reflexive, add an expression or phrase in DE3 where
the verb is conjugated to practice the correct order. For example,
DE1 = ‘sich freuen auf etw A’, DE3 = ‘ich freue mich auf ...’,
DE3_PROMPT = ‘I am looking forward to …’.

* It is relatively common for reference lists to include example
complete sentences for each word in the list (e.g., the Goethe
Institute does this for the words in their alphabetical word lists
for A1, A2, B1, and B2), but we typically don’t require ourselves
to be able to produce the whole sentence as part of the answer to
the flashcard. Instead, we might extract a key expression from the
sentence.

For later chapters, we are more flexible about expressions to include
in DE3, but we do try to limit the number to, say, no more than 3 to
5. Our rationale here is we aim to build fluency by ensuring we can
produce words not only in isolation, but in meaningful chunks. For
example, instead of learning the word for ‘subscription’, we
would like to able to say ‘subscription to [Newspaper XYZ]’, and
‘sign up for/cancel/renew a subscription’. The content of the
expressions might include:

* The prepositions, adjectives, or verbs commonly used with a noun

* The noun form of an adjective. If this is formed just be adding
a suffix to the adjective, we might just enter the suffix (e.g.,
‘-keit’, ‘-heit’), although if the noun exists in a reference
list or in an audio file, we typically enter the full word to link
to these resources.

* Compound nouns that have the noun in DE1 as a component

* The nouns commonly used with an adjective or verb

* Idiomatic expressions, etc…

We do recommend users be mindful of the fact that adding expressions
increases a card’s difficulty. For example, if one adds a
C1 expression to a card with a B1 word in DE1, one may end up
failing the card when studying because the C1 expression is too
difficult. This could lead to the delay in learning other B1 or B2
words because the failed cards remain in the deck for study. For
this reason, if we add expressions or words with a much higher
difficulty level than the DE1 field, we typically mark the word as
optional using ‘°’. We may then include the higher-difficulty
expression in a DE1 field on its own card either explicitly in the
input notes deck, or automatically by extracting expressions marked
with ‘°’ and using them as the prompt for a flashcard. (See
discussion [here](Example-1-(German-flashcards)#DE3) for the proposed
functionality.)

We recognize that including multiple items to be learned in a flashcard
violates a principle of atomicity that is often stated — that flashcards
are best kept as simple as possible. We do
encourage users to try to keep their cards simple and if a expression is
consistently the only incorrect answer on a card, to mark it with ‘°’
or move it to its own card. However, we do feel that fluency requires
understanding the differences between closely related words, and
therefore it is more effective to have a single card containing these
closely related words where the user must explain the difference in
usage as part of the answer instead of separate cards for each German
word or expression.
