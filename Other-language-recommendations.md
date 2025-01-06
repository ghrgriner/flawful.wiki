Although Example 1 considers the German language, the principles
and structure proposed apply to other languages as well with little
modification needed. The variable names for the target language
should start with a consistent prefix. In Example 1, ‘DE’ was
used as the prefix for all German fields, and a different prefix
should be chosen for a different language. The [ISO-639 language
codes](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes)
are a reasonable starting point. On this page, we use ‘XX’ to
refer to this new prefix.

The contents in the secondary answer field (DE2 in Example 1)
will depend on the language. It may be desirable to add additional
structured fields, i.e. so that XX2 and XX3 both contain well-defined
forms or derivatives of the information in XX1, while XX4 contains
the more arbitrary alternate definitions and expressions that were
in DE3. Of course, alternate names can be chosen, nothing requires a
field name to simply be of the form XXn. For example, when studying
a language with imperfective and perfective verb forms, it may make
sense to have XX1 be the imperfective form(s), XX2 be the perfective
form(s), and XX1C and XX2C be conjugation information entered using a
short character code in the input that is expanded to longer output
with a function like Example 1’s `preprocess_de_conf`. Structured
information for forms other than verbs can be placed in XX2 and
XX3, if necessary. Users will likely want to write a variant of
`de2_check_problems` to check that structured fields have the expected
number of tokens.
