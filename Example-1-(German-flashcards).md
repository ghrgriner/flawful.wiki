# Introduction

This file describes the input and output for Example 1. 
We also give with each field recommendations on how to use
them or whether they are worth the effort to include at all.

All variable names in the input and output notes file are presented
in upper-case on this page for readability, although they are in
lower-case in the example program and input and output text files.

Readers might think this is unnecessarily complicated. We originally
created cards using fields for just an English prompt, part of speech,
a primary German answer (e.g., the noun and article), a secondary German
answer (e.g., the  plural form of the noun), and a field containing
everything else (expressions using the German word, definition(s), etc...).
Prompts for the expressions in the 'everything else' were included with the
English word.

We then realized the cards would be easier to manage and more effective
if the 'everything else' was better organized.

Furthermore, we mention some fields below even when we don't find them 
useful (for the purpose of conveying this recommendation to the reader).

Example 1 is distributed with the package. The input data is available
at
[src/flawful/data/example1/input_notes.txt](../blob/main/src/flawful/data/example1/input_notes.txt) and the program is
available at [src/flawful/examples/example1.py](../blob/main/src/flawful/examples/example1.py).

# Example 1 Primary Input File Structure

## INPUT_NOTE_ID

A unique number or string for the input record with no other
meaning. This should be used as the identifier by the flashcard
software. It seems sensible to ensure this becomes a string that is
unique among all notes in all decks a user has, so the example program
the string ‘FLAWFUL_EX1_’ to the front to create the note ID in
the output file.

* Recommendation: yes, this should be used.

## EN1

English word or words. If the verb takes an object, the object or
prepositional complement, this is usually included in parentheses
after the verb.

* Recommendation: yes, this should be used.

## PART_OF_SPEECH

One-character code indicating the part of speech. For example, we
use ‘N’ (noun), ‘V’, (verb), ‘E’ (expression), ‘O’
(number), ‘P’ (pronoun), ‘A’ for everything else (adjectives,
adverbs, prepositions, conjunctions, etc…).

* Recommendation: yes, this should be used. The broad categorization
of noun vs verb vs everything else is useful. For example, we use
this to check whether all nouns have plurals in DE2 or all verbs
have conjugated forms in DE2. It's also used on the front side of
the flashcard to give an indication whether 'light (noun)', 'light (verb)'
or 'light (adjective)' should be translated. However, further 
disambiguation may be required 'light (not heavy)' vs 'light (not dark)'
in EN1 or DE1_HINT, as appropriate. In any case, we find finer subdivisions are more ambiguous and less
important.

## CAT

Vocabulary category (language-independent). This is
language-independent in the sense that for the note for 'lion', a
valid category is 'ANIMAL', but invalid categories would be 'English
words starting with L', 'German weak nouns', etc... It is OK if a word
has other meanings that don't match the value of this. For example,
'snake' has value 'ANIMAL', but we might give translations of other
meanings of 'snake' or we might give other meanings of a translation of
'snake' in the appropriate field. We validate this against a look-up
table and generate tags of the form ‘cat_[value]’ for each entry
in this comma-delimited list, but we have not yet shared this code
in the example or package.

* Recommendation: we almost never use this and suggest not creating
it by hand. Probably the most important use-case is to identify words
here useful for the user's career. It might then be useful to review
such words before a job interview. But, if a user completes this field
to identify relevant words for their career, they should not feel obliged
to categorize all the other words.

## DE_CAT

Vocabulary category (German). This assigns records to categories
based on characteristics of German words. For example, 'DDO' is used
if any German verb in the DE1 field of the note takes a dative direct
object. We validate this against a look-up table and generate tags
of the form ‘cat_[value]’ for each entry in this comma-delimited
list, but we have not yet shared this code in the example or package.

* Recommendation: we almost never use this.

## ALLCH

Chapters and sections from
[Deutsch im Blick](https://coerll.utexas.edu/dib/) or
[Grimm Grammar](https://coerll.utexas.edu/gg/) that the words were
taken from. This field is not used in the example program. Nevertheless,
the field is provided to illustrate that when notes contain
multiple words and words can appear in multiple chapters, it becomes
messy to link words to chapters using a single field. For this reason,
we recommend assigning most chapters using reference lists.

* Recommendation: not needed

## DECH

Chapter field used by the example program. Although we note in the
discussion for ALLCH above the limitations of assigning the chapter
in the input notes file, we do find it to be useful for words not in
a reference list, or when we want to study a word earlier than the
chapter assigned in the reference list. In the example input notes
file, one note has a value populated to illustrate the functionality.

* Recommendation: moderately useful

## DE1

Primary German answer, comma-delimited. This is the German translation
of EN1. It is not required there be the same number of comma-delimited
tokens in this field as there are in EN1. Words used in Germany
should be included in this field, unless the description in EN1
makes it clear that this is a non-German term. Words used in Austria
or Switzerland should be put in AT1 or SD1, respectively. Words not
used in all three countries, will be followed in this field by '(D)',
'(D/A)', or '(D/CH)' to indicate the country or countries it is used in, although
this indication is likely incomplete and is often only populated when
AT1 or SD1 is populated.

We [flag](Flagging-Synonyms) answers that we consider optional. For example,
sometimes a card has many translations of the same English word, and
as a result the flashcard has more information than it is practical to
remember. As mentioned at the page linked above, we provide code to
automatically generate flashcards for the flagged words, since the
intention is that the user should not make themselves produce the word
when saying the card answer. There is also example code in the package
to automatically create a prompt for use on the front of a flashcard
showing the number of required (not flagged) answers and number of total
answers, e.g., (‘2/3’).

* **Nouns**: We include the definite article, unless the noun isn’t
usually used with a definite article (e.g., many country names). If
the noun takes a prepositional complement, this may be included
in parentheses after the noun if the corresponding prepositional
complement is in the EN1 field. Otherwise, we place the prepositional
complement would be in DE3.

* **Adjectives**: If the adjective takes a prepositional complement,
this may be included in parentheses after the noun if the corresponding
prepositional complement is in the EN1 field. Otherwise, we place
the prepositional complement in DE3.

* **Prepositions**: We include the case the object takes in brackets
following the preposition, e.g., ‘[acc.]’, [dat.]’, ‘[gen.]’,
‘[acc./dat.]’.

* **Verbs**: We include the infinitive form. In addition, we include
verbal complements as follows:

  - For non-reflexive verbs, we indicate in parentheses after
  the infinitive the objects taken, with ‘/’ separating
  alternatives. If there are many alternatives, we recommend putting
  only one or two here and putting the rest in DE3 with prompts
  in DE3_PROMPT. For example ‘(jdm/etw D)’, ‘(jdn)’. We use
  ‘ZUS’ as shorthand for ‘etw zu tun’, and ‘~ dass’ if
  the verb can take a clausal object beginning with dass. If the
  verb takes a prepositional complement, we sometimes use A, G, or D
  to indicate the case of the object for readability, if we feel it
  isn’t necessary to indicate whether the object is ‘etwas’ or
  some form of ‘jemand’. Optional objects are in brackets inside
  the parentheses.

  - For reflexive verbs, we present the reflexive object and any
  complements before the verb (since that is the correct order for
  the infinitive). Brackets still indicate optional objects, but if
  the verb can exist with  or without ‘sich’, we do not bracket
  ‘sich’ and instead have a token for each variant. ‘sich putzen,
  putzen ([jdn/etw])’. If the reflexive verb also has a prepositional
  complement, e.g., ‘sich an etw A erinnern’, it may be necessary
  to include the desired headword the note should be matched to in
  DE_XREF, which in this case would be ‘sich erinnern’ and/or
  ‘erinnern’, depending on the convention used by the reference
  lists and audio files.

Finally, we do note that while we have made this field comma-delimited,
this is problematic when expressions contain commas. For example,
‘it’s nice to meet you’ translates to ‘es ist nett, Sie kennen
zu lernen’. We replace the comma with a dash in our input notes in
this case, but a potential better solution would be to allow quoting
of non-delimiter commas in the input notes. Users could choose to
use semi-colon as a delimiter instead, but at least for now, the
`check_de2_problems` function only supports a comma-delimited DE1.

## DE_PRONUN

Pronunciation notes. For selected words some pronunciation
  information is given. This is usually an indication of the stressed
  vowel or whether an '-ie' ending is one syllable (IPA: ‘i:’)
  or two (IPA: -i̯ə). For short vowels, `‘[v]’` is converted to a
  vowel with an underdot as a pre-composed character (if it exists) and
  otherwise by putting character U+0323 after the vowel `'v'`.
  For long vowels, `'[[v]]'` is replaced with `'<u>v</u>'` to generate
  underlined text in the flashcards. This field
  is not meant to be populated for every word or note, only problematic
  ones, although we do try add all words ending in '-ie' or beginning
  with the prefix 'un-'.  Other than the '-ie' and 'un-' words, foreign words
  are most likely to be included, since they may inherit the stress
  pattern or other pronunciation irregularities from the original
  language. Other pronunciation notes are included here if necessary.

* Recommendation: we suggest including this, but only for problematic words.

## DE2

Secondary German answer, comma or semi-colon delimited, as
described below. This field contains plural forms for nouns,
irregular comparatives and superlatives for adjectives, and the
three principal parts for verbs (or for more advanced verbs, an
indication if the verb is strong or weak). For nouns and verbs the
field should be tokenized.

* **Nouns**
  - Nominative plural endings are given.
   '-' indicates that the plural is the same as the nominative
   singular.  '\_', '___' and '<>' all (equivalently) mean there is
   no plural, perhaps because the plural was given in DE1 or the
   singular form in DE1 is not declinable. Double quotation marks are
   not used as abbreviation for an umlaut, the word or ending is in
   such cases written in its entirety. Some or all plural forms are
   sometimes written in their entirety if DE1 has a lot of tokens,
   to make more clear the plural form for the various DE1 entries.
  - Weak masculine nouns have ‘[n-dekl]’ or ‘[n-dgs]’ added
  after the plural ending. (The latter is
   used if the genitive singular has an '-s' added after the
   -n). Masculine nouns whose plural ends in ‘-en’ or ‘-n’
   have ‘[not: n-dekl]’ added when they are not weak nouns.
  - This is a comma-delimited field with the same number of tokens
  as the
   comma-delimited DE1 variable, except, if DE1 contains the string
   '(in)' (e.g., 'der Nachbar(in)') and has only one token, then
   two tokens are expected in DE2 (i.e., the masculine and feminine
   plural should be given). If DE1 has more than one token, then only
   the masculine form is given in DE2 and ';' is used as a delimiter.
  - The plural for nouns that decline as adjectives is entered as
  '-n/-'. These are entered in DE1
   matching the template 'der/die Verwandte(r)'.
  - '⇐' (left arrow) is used as a shorthand to fill a token if
  the plural
   has already been given for a previous token with the same
   ending. Here, ending refers to the last word in a compound word
   but doesn't refer to suffixes like '-keit' or '-ung'. For example,
   for DE1 = 'der Mann, der Ehemann', DE2 = 'Männer, ⇐' instead
   of the redundant 'Männer, -männer'. This shorthand isn't used
   if DE1 has a lot of tokens.

* **Verbs**
  - Words in early chapters list the three ‘principal parts’ of the
  verbs, i.e., the 3rd person singular present, third person singular
  past, and the past participle (including ‘ist’ or ‘hat/ist’
  if the/a helper is ‘sein’).  - If there are multiple verbs in
  DE1, then this field is
   semicolon-delimited with the same number of tokens as tokens
   in DE1.  There is a check for this in `check_de2_problems`.
  - The abbreviations 'sg:' and 'wk:' are sometimes used to mark
  strong and
   weak verbs even when the principal forms are provided.
  - Especially for for more advanced words, we may simply indicate
  'wk', 'sg',
   'mix', or 'irr' as the whole token.  - 'wk' is used even for new
   verbs, as it provides sufficient
     information on how the verb should be conjugated, assuming the
     user is familiar with separable/inseparable prefixes, verbs
     ending in '-ieren', etc...
   - 'sg' as a stand-alone token is used if the strong endings for
   the verb
     are provided in another token, or if the ending is common.
   - 'mix' as a shorthand is similar to 'sg', but is used when the
   base of the verb is
     mixed-declension verbs (bringen, denken, etc...).
   - 'irr' the verb is a common irregular verb (sein, haben). In
   this case,
     the principal forms are never listed.
   - The above stand-alone abbreviations should always provide at
   least the
     first principal form (er present tense) if the verb begins with
     a prefix that can be separable or inseparable: über, unter, um,
     durch, wieder, wider, hinter. There is also a check for this in
     `check_de2_problems`.

* Recommendation: yes, include

## DE1_HINT

A hint (if necessary) for DE1.

* Recommendation: yes, include. We only use this on a small proportion
of cards, say ~5%.

## DE_NOTES

Other notes about the answer. We recommend this contain information
about alternate meanings for the words in DE1. This field is printed
on the back side of the card, but it is not parsed in the example
program. If entries in DE1 are marked with '°', there might be
entries in this field of the format 'x=y', where x and y represent
positions in DE1. For example, '3=1' means the third token in DE1
has the same meaning as the first, and we may (in the future)
generate a flashcard with the third entry from DE1 as the Question
and the first entry as the Answer. We also use ‘x≈y’ to indicate
similar, but not identical, meaning, with the same possible future
functionality.

Additional information may follow ‘x=y’ in
  parentheses, and we will likely also pass this through to the
  flashcard answer.

  Usage notes give other meanings that can be obtained from the
  headword.  Numbers refer to the entry position in DE1. Sometimes or
  often, the additional meaning takes different complements, in which
  case these are provided in parentheses using the same format in DE1,
  although the English complement may be omitted if the meaning can
  be inferred without it.

* Recommendation: this is useful when it contains information on
the differences in meanings of the words in DE1. Sometimes we
also use this to give different meanings for each DE1 word.
For this latter case, it is less useful because we don't
consider this field as part of the answer we must know in order
to consider the card 'right'. This 'x=y' syntax to indicate 
equivalent or near-equivalent definitions is minimally useful.
Probably, we would be better off generating the necessary definitions
by just using a second input spreadsheet.

## DE3

Tertiary German answer, semi-colon delimited. This contains phrases
or expressions containing the headword(s), compound words containing
the headwords, variants (e.g., perhaps the noun form if the headword
is a verb or adjective), etc...
  For brevity, 
  we use `~` to indicate where the headword goes in the expression
  (as long as it is not ambiguous). Parsing of tokens is only done (1) to
  match tokens to reference lists or audio files, (2) to check that
  DE3 and DE3_PROMPT have the same number of tokens (if they don't,
  we will not put them in the table format below), (3) check that
  if either the prompt or answer is [flagged](Flagging-Synonyms), the other is as well,
  (4) check that flagged tokens don't contain `~`, so that we can
  automatically generate a card for each flagged token, if desired.

- Example:
  - DE3 contains `der Täter ist (der Polizei)/(seinen Verfolgern)/(aus Gefängnis) entkommen; der Armut entkommen/entfliehen; der Realität entfliehen`
  - DE3_PROMPT contains `the culprit escaped the police/(his pursuers)/(from prison); ~ (2) poverty; escape from reality`

The Python program in the package can turn the card into a table:
|             |                     | 
|:----------- | :------------------ |
| escape V 2  | entkommen [jdm/etw], entfliehen (aus etw / vor etw), auskommen [jdm]° |
|             | sg: entkommt, entkam, ist entkommen; sg: entfliehen, entfloh, ist entflohen; sg |
| the culprit escaped the police/(his pursuers)/(from prison) | der Täter ist (der Polizei)/(seinen Verfolgern)/(aus Gefängnis) entkommen |
| ~ (2) poverty | der Armut entkommen/entfliehen |  
| escape from reality | der Realität entfliehen | 

We consider the above to be a pretty difficult card and therefore we make another note with other meanings of 'escape' (e.g., 'der Name entfällt mir' = 'the name escapes me')

* Recommendation: very useful, but care should be taken not to 
include too many expressions on a single card.  We do find it helpful
to have expressions on the same card when showing the differences
in meaning for different German words that mean the same English word.
In other situations, we find it less important to keep multiple
expressions on the same card and it is probably best to split them
onto separate cards to minimize the information on a single card.
For example, 4 or 5 unrelated expressions that use the same German word
should probably not be on the same card. For example, consider the
expressions 'sich zur Wehr setzen', 'etw in Brand setzen (o. stecken)', 'sich an die Spitze setzen', 'sich zum Ziel setzen, ZUS'
meaning 'defend oneself', 'set sth on fire', 'put oneself at the head', 'set oneself the goal to do sth'.
These should probably be on separate cards since there is no real relationship
between the expressions, other than the fact all use 'setzen'.

## DE3_PROMPT

Prompts for the tokens in DE3. This should be a semi-colon delimited
field that is the same length as DE3. In the example the prompts are
written in English, but German prompts could also be used.
We also might put '(2)' in the prompt to indicate two answers with
the same meaning should be  generated. 

* Recommendation: yes, this is needed since DE3 is needed.

## DE_CONF

German words that we may or do confuse with this word. This
  includes verbs with the same base or words that are similar in
  the sense of almost the same letters, even if etymologically
  different. The general idea here is that when one studies a card,
  one should not try to make oneself produce the information in this
  field. But, if one gets the card wrong, then it is easy to check what
  the right answer is. We do not recommend assigning chapter to the
  note based on the words in this list, nor do we recommend producing
  audio for words in this list.  If we want an entry here that is is
  long and used multiple places in the input file, we usually use an
  abbreviation in the input file that is replaced by the full string
  by the Python program. For example, we might have 'VBZIEHEN' here in
  the input file and replace it with a string that has all the German
  verbs that have 'ziehen' as a base and their English definitions.

Recommendation: we find this useful (otherwise it's just information 
that would end up bloating DE_NOTES). However, we initially thought
we would use this as stated above to contrast verbs with the same
base. In reality, we use this more as a 'See related' field for words
with a similar meaning (or rarely) that sound the same.

## AT1

Words specific to Austria, comma-delimited. We put information that
  would normally go in DE2 in parentheses after each word if necessary.
  We do not currently use the '°' marker in this field, and the example
  program does not support such use.The example program has code where
  a prompt is automatically generated with the number of words in the
  answer from DE1, AT1, and SD1 (e.g., ‘2/3 + A:1’) indicates two
  required words in DE1, one optional word in DE1, and one word in AT1.

Recommendation: we use this minimally, but we do find it useful to
have in the prompt when an Austrian or Swiss word is meant to be
produced.

## SD1

Words specific to Switzerland, comma-delimited. Like AT1, but words
specific to Switzerland. See AT1 for details.

Recommendation: same as AT1

## DIB_SENTENCES

Example sentence(s) from *Deutsch im Blick* or *Grimm Grammar*, semi-colon delimited. We
sometimes use audio from complete sentences taken from *Deutsch im
Blick* or *Grimm Grammar*. The text is stored in this field. It is
separate from DE3 because (1) inclusion in DE3 makes it hard to read,
and (2) we include the sentences purely as audio examples and do not
include the sentence as a flashcard answer we must produce. If users
have example sentences from reference lists, we recommend they store
example sentences in the reference lists and do not put them in their
input notes file. See the DE_SENTENCES field in the example program
for an example that uses sentences from reference lists.

Recommendation: This is not needed in general. We include this because
we used our deck to study 'Deutsch im Blick', but it wouldn't be of
use to somebody else,  other than providing audio examples.

## DE_XREF

German headword cross-references, semi-colon delimited. This should
be populated with the headword from the
  reference list when the headword cannot be determined by parsing the
  token using a simple parsing function, or when a reference list
  has chosen a headword variant that doesn’t match the parsing
  results. The same applies when matching to audio files, but for
  brevity, we only refer to reference lists in the remainder of
  this field note. In the context of these examples, it’s useful
  to remember that a reasonable default parsing function to obtain
  the potential headword is to remove any definite article at the
  beginning of the token, and then take the part of the token before
  the first bracket, left parenthesis, or comma.

  Reasons for mismatch between the input notes and reference lists
  include: (1) DE1/DE3 has a reflexive pronoun before the verb, while
  a reference list might have put it in parentheses after the verb;
  (2) inconsistent recording of adjectives or determiners that don't
  have a predicate form (DE1 = ‘welch-’, while the reference list
  has ‘welcher’); (3) word only used in a set expression and the
  expression itself is in DE1/DE3, while the word is in the reference
  list; (4) adjectives where the spreadsheet has '*adjective*' recorded
  and the reference list has '*adjective* sein' or vice-versa; (5)
  spreadsheet has headword in singular and reference list has plural,
  or vice-versa; (6) variance in how pairs of adverbs/conjunctions are
  recorded (e.g., 'entweder … oder …’ vs ‘entweder ... oder
  ...’ vs ‘entweder oder’, where the first two phrases differ
  in that the first uses the pre-composed Unicode character U+2026
  and the second uses ‘.’).

  This field is usually just the headword(s) as recorded in the
  reference list, delimited by semi-colons. However, it we do mark
  some verbs with a parenthetical note when the verb only exists
  in the reflexive form. This is useful to know because we do not
  want to put a reflexive verb in this field without making sure any
  non-reflexive definitions are also contained in the spreadsheet.

* Recommendation: yes, we use this

## DE_XREF_IGNORE_CH

German cross-references without chapter assignment, semi-colon
delimited. This functions like DE_XREF, but can be used
when the headwords should not be used for chapter assignment. (That
is, for this field, the appropriate element of the `assign_chapter`
parameter to `tag_audio_and_markup` is `False`.) This can be
useful if there is a verb with a simple meaning introduced in one
chapter and a second meaning introduced in a much later chapter. We
don’t want the second note to be assigned the same chapter as the
first note, so we enter the word in DE1 in the second note in such
a way that it gives a lookup key that does not match the headword
for the earlier chapter. However, the second lookup key might not
match the audio files either. In this field, we can put a headword
for linking to the audio files without assigning the chapter.

* Recommendation: we don't use this

## COMMENTS

Comments. This field is in the input notes file and is meant to
explain the point(s)-of-emphasis for the included notes for package
users working through the example. It is not a field we would include
when studying.

* Recommendation: we would not use this when studying.

# Example 1 Output File Structure For Card Types 1 and 2

The following fields are new in the output or modified from the
input. Other fields in the example are passed through unmodified to
the output.

* **NOTE_ID**: ‘FLAWFUL_EX1_’ appended to the front of
INPUT_NOTE_ID.

* **DE_TARGET_NUMBER**: New field representing a string giving the
number of required answers in DE1, optional answers in DE1, answers
in AT1, and answers in CH1 (e.g., in format '2/3 + A: 1’ or
‘2 + A/CH: 1’).

* **DE1_AT1_SD1_COLOR**: Tokens from DE1, AT1, and SD1 where each
token has an HTML font tag added indicating the reference list with
the minimum chapter the word was found in (or no tag added for tokens
not in any reference list). The HTML style can then be set in Anki
to change the color of the text according to the tag.

* **DE3_COLOR**: Tokens in DE3 updated with tags, as described above
for DE1, AT1, and SD1.

* **DE_TABLE_ANSWER**: A string containing an HTML table with the
prompts and answers. The first row has EN1, PART_OF_SPEECH, and
DE_TARGET_NUMBER in the first column and DE1_AT1_SD1_COLOR in the
second. The second row has DE2 in the second column and is not
printed if DE2 is empty. Additional rows have tokens from DE3_PROMPT
in the first column and tokens from DE3_COLOR in the second column.
The additional rows are not added if the number of tokens in these
two fields are not equal. In this case, DE_OMITTED is set to 'Y'.

* **DE_TABLE_PROMPT**: Like DE_TABLE_ANSWER, but the second column
is empty.

* **DE3_OMITTED**: 'Y' if DE3 or DE3_PROMPT contained data but were
omitted from DE_TABLE_PROMPT and DE_TABLE_ANSWER because the number
of tokens in DE3 and DE3_PROMPT did not match.

* **DE_REV_TABLE**: Like DE_TABLE_ANSWER, but the German words are
in the first column and the English words are in the second.

* **DE_REV_TABLE_PROMPT**: Like DE_REV_TABLE, but the second column
is empty.

* **DE3_REV_OMITTED**: 'Y' if DE3 or DE3_PROMPT contained data but were
omitted from DE_TABLE_PROMPT and DE_TABLE_ANSWER because the number
of tokens in DE3 and DE3_PROMPT did not match. In other words, it is
identical to DE3_OMITTED but we have created a separate variable
so that each table has its own indicator in case we want to let the
logic for the forward and reverse tables diverge in the future.

* **DE_XREF_COLOR**: Tokens in DE_XREF updated with tags, as described
above for DE1, AT1, and SD1.

* **DE_XREF_IGNORE_CH**: Tokens in DE_XREF_IGNORE_CH updated with tags,
as described above for DE1, AT1, and SD1.

* **CHAPTER**: Minimum calculated chapter for the note as the minimum
from DECH and across all reference lists a headword from the note
was found in (for DE1, AT1, SD1, DE3, and DIB_SENTENCES).

* **DE_AUDIO**: String with Anki syntax to play audio file(s) for all
the headwords with audio found in DE1, AT1, SD1, DE3, DIB_SENTENCES,
and DE_XREF.

* **DE_NO_AUDIO**:  ‘no audio’ if DE_AUDIO is an empty string,
and ‘’ otherwise.

* **DE_PRONUN**: DE_PRONUN updated, converting `‘[[v]]’` to
`‘<u>v</u>’` (to show long vowels with underlining) and `‘[v]’`
to a vowel with an underdot as a pre-composed character (if it exists)
and otherwise by putting character U+0323 after the vowel v.

* **DE_CONF**: DE_CONF updated, converting ‘VBZIEHEN’ to a string
with all the German words in the example with ‘ziehen’ as a base,
along with their English definitions.

* **DE_SENTENCES**: All sentences found in the reference list(s)
for a given word in a single HTML string as an unordered list or lists.

* **Tags**: Tags of form ‘Ch[N]’ for all chapters in DECH and
‘FC[N]’ for the first chapter from DECH or any reference list
the word appears in, and ‘In[list_id]’ for the reference lists
the words appear in.

# Example 1 Additional Input File Structure

* **ID**:
A unique number or string for each input row.

* **DE1**:
This is analagous to DE1 on the primary input file, except this should be a
single word or phrase and not a token-delimited list

* **DE_HEADWORD**:
If populated, will generate the headword for merging to
the flagged records in the primary input file.
Otherwise, DE1 will be used. The purpose of the merge
is described [below](#example-1-output-file-structure-for-card-types-3a-and-3b).

* **DE2**:
This has a similar meaning as DE2 on the primary input file.

* **DE_ANSWER**: 
The meaning of DE1 in German (optional). This
can be a semi colon delimited list. The number of items in
the list is only relevant when creating the prompt, so the
user knows how many meanings they are expected to produce.

* **EN_ANSWER**:
The meaning(s) of DE1 in English (optional). At least one of
DE_ANSWER or EN_ANSWER should be populated.

* **NOTES**:
This has the same purpose as DE_NOTES in the primary input
file, except unlike the primary input file, this field will
never be parsed for synonyms.

* **PRONUN**:
This has the same meaning as DE_PRONUN in the primary input file.

* **DE1_HINT**: 
This has the same meaning as in the primary input file.

* **PART_OF_SPEECH**:
This has the same meaning as in the primary input file.

* **CHAPLIST**:
This has the same meaning as in the primary input file.

* **DE3P_[N]**, **DE3D_[N]**, and **DE3E_[N]** (or **DE3** and **DE3_PROMPTS**):
These are fields used to generate additional rows of prompts and answers in
the table on the front and back of the card. DE3 and DE3_PROMPTS can be
provided with the same meaning as in the primary input file.
However, we recommend users provide the each token for DE3 and DE3_PROMPT
in a a separate field as follows:
  - DE3P_[N] : The Nth token for DE3_PROMPTS
  - DE3D_[N] : The Nth token for DE3 (in German)
  - DE3E_[N] : The Nth token for DE3 (in English)

The example code provided shows how to create DE3 and DE3_PROMPT internally.
It combines DE3D_[N] and DE3_E[N] when making DE3 and adds a hint to the
front of the value of DE3P_[N] when making DE3_PROMPT so the user knows if
an answer in German or English is expected. Tokens are only added to
DE3 and DE3_PROMPT if DE3P_[N] is populated. In such a case, at least one
of DE3D_[N] or DE3E_[N] should be populated.

# Processing the Additional Input File
The function `flawful.add.create_tl_additional_output` can be used to
create the output dataset for Card Types 3a and 3b. There are two important
points when calling this function:

1. The function expects the input data frame(s) to use the names listed above,
  except in variable names `de` is replaced with `tl` (meaning 'target language')
  and `en` is replaced with `nl` (meaning 'native language'). (Similarly, the `de3d_`
  prefix becomes `tl3t_` and the `de3e_` prefix becomes `tl3n_`.)
2. The function will not tokenize any fields. The convention is that a variable
  name of `var_list` should be the tokenized version of `var`. This is to
  make the function as flexible as possible. For a few fields, both the
  untokenized and tokenized fields must be provided, which sacrifices a bit of
  efficiency for flexibility. Tokens will have white-space stripped within the
  function. In simple cases, tokenization can done as shown below, which splits
  the strings in `var` using a ';' separator and puts the resulting list into
  `var_list`:

```
df['var_list'] = df.var.map(lambda x: x.split(';'))
```

See the docstring for the function for the fields where list format is required.

# Example 1 Output File Structure For Card Types 3a and 3b

Records for Card Type 3a are generated if a token in DE1 in the input
file was flagged, and if the headword for this token does not appear without
a flag in DE1 as well. The data sets for Card Type 3a and 3b are 
merged by headword before outputting, so that if a Card Type 3b is generated
for a given headword, the information from Type 3b is what will be
presented in Anki. However, the Type 3a information is also exported on
the note for reference.

For Card Type 3a, the following output fields are used (although they
might be blank): NOTE_ID, EN1, PART_OF_SPEECH, DE_DEFS, ANSWER_LANG,
DE1, DE2, DE_PRONUN, DE_AUDIO, DE1_COLOR, CHAPTER, NO_TABLE, Tags.
The NO_TABLE field is always 'Y' for this card type. The NOTE_ID is 'HW_'
added to the front of the extracted headword.

For Card Type 3b, the following output files are used (again, they
might be blank): NOTE_ID, DE_AUDIO, CHAPTER, DE_TABLE_ANSWER, DE_TABLE_PROMPT,
HAS_TABLE, PRONUN, NOTES. The HAS_TABLE field is always 'has_table'
for this card type and NO_TABLE is always ''. The NOTE_ID is 'AD_' 
added to the front of the ID input field. The other fields from
Card Type 3a will also be populated if the headword met the criteria
for generating Card Type 3a.

# Flashcards

Using the output notes file, flashcards can then be created as follows:

* **Card Type 1 (Table with English Prompt)**:  The front of the cards can be DE_TABLE_PROMPT,
followed by DE3_PROMPT (only if DE3_OMITTED is populated). The back of the cards
can be DE_TABLE_ANSWER, followed by DE3_PROMPT and DE3_COLOR (again,
only if DE3_OMITTED is populated). The back can then conclude with the fields
DE_PRONUN, DE_NOTES, DE_SENTENCES, DIB_SENTENCES, DE_XREF_COLOR,
DE_XREF_IGNORE_CH_COLOR, DE_CONF, DE_AUDIO, and DE_NO_AUDIO.

* **Card Type 2 (Table with German Prompt)**:  The front of the cards can be DE_REV_TABLE_PROMPT,
followed by DE3 (only if DE3_REV_OMITTED is populated). The back of the cards
can be DE_REV_TABLE, followed by DE3_COLOR and DE3_PROMPT (again,
only if DE3_REV_OMITTED is populated). The back can then conclude with the fields
DE_PRONUN to DE_NO_AUDIO listed in the previous bullet.

* **Card Type 3**: For the front, if NO_TABLE is populated (Card Type 3a) 
then DE1 and ANSWER_LANG are displayed, and if HAS_TABLE is populated (Card Type 3b)
then DE_TABLE_PROMPT is displayed. For the back, if NO_TABLE is populated, then
DE1_COLOR, ANSWER_LANG, DE2, PART_OF_SPEECH, EN1, and DE_NOTES are displayed, and if
HAS_TABLE is populated, then DE_TABLE_ANSWER, PRONUN, NOTES, and DE_AUDIO are displayed.

Users that don't like the appearance of the HTML table can modify it or
simply present the fields as text. For example, the text equivalent of the
first bullet above would be:

* **Card Type 1 (Text with English Prompt)**: The front has the EN1,
PART_OF_SPEECH, DE_TARGET_NUMBER, DE1_HINT, and DE3_PROMPT fields.
The back of the cards can repeat the front fields and add DE1_AT1_SD1_COLOR,
DE2, and DE3_COLOR. The back can then conclude with the fields
DE_PRONUN to DE_NO_AUDIO listed in the first bullet.

Similarly, a **Card Type 2 (Text with German Prompt)** card can be made if desired.
Note that Card Type 3a never presents data in a table format, and Card Type 3b
only presents data in a table format.

Detailed instructions for creating Anki decks as described for the first and
fourth bullet are located at
[Loading Example 1 Output into Anki](Loading-Example-1-Output-into-Anki).
