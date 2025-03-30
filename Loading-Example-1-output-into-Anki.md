This page describes how to create in Anki the card types
for the **Card Type 1 (Table with English Prompt)**
cards that we described [here](Example-1-(German-flashcards)#Flashcards).
Instructions for Card Type 2 and Card Type 3 are provided
[elsewhere](Creating-Card-Types-2-and-3-in-Anki).

In the examples below, we use the Anki syntax

```
{{#field_name}}
...
{{/field_name}}
```
The fields or markup in '...' are only presented if the
`field_name` field is not empty. For further details, consult
the [Anki Manual](https://docs.ankiweb.net).

To load the output from Example 1 into Anki:

1. Add a new profile for testing by selecting ‘Switch Profile’
under the ‘File’ menu.

2. Open the newly created profile.

3. Select ‘Tools’, then ‘Manage Note Types’, then ‘Add’, then
‘Add: Basic’. Name the new note type ‘Flawful Example 1’.

4. Select the note type just created and then ‘Fields’. Enter the
fields in the order they appear in the output file. The ‘tags’
field can be omitted.

5. Close the ‘Fields’ window and select ‘Cards’. The card type
can be renamed if desired.

6. Select ‘Front Template’ and add the following text:
```
{{de_table_prompt}}<br>
{{#de3_omitted}}
{{de3_prompt}}
{{/de3_omitted}}
```

7. Select 'Back Template' and add the following text:
```
{{de_table_answer}}<br>
{{#de3_omitted}}
{{de3_prompt}}<br>
{{de3_color}}<br>
{{/de3_omitted}}

<hr id=additional_info>
<br>
{{#de_pronun}}
<div style='font-size: 14px;'>{{de_pronun}}</div>
{{/de_pronun}}

{{#de_notes}}
<div style='font-size: 14px;'>{{de_notes}}</div>
{{/de_notes}}

{{#de_sentences}}
<div style='font-size: 18px'>{{de_sentences}}</div>
{{/de_sentences}}

{{#dib_sentences}}
<div style='font-size: 18px;'>{{dib_sentences}}</div>
{{/dib_sentences}}

{{#de_xref_color}}
<div style='font-size: 14px;'>{{de_xref_color}}</div>
{{/de_xref_color}}
<br>

{{#de_conf}}
<div style='font-size: 14px;'>{{de_conf}}</div><br>
{{/de_conf}}

<div style='font-size: 14px;'>{{de_audio}}</div>
<div style='font-size: 14px;'>{{de_no_audio}}</div>
```

8. Select ‘Styling’ and insert the following text:
```
.card {
 font-family: arial;
 font-size: 20px;
 text-align: left;
 color: black;
 background-color: white;
}

.DELA {
	color: blue;
}

.DELB {
	color: green;
}

.DELC {
	color: red;
}

th, td {
  padding: 12px;
}

table, th, td {
  border: 1px solid black;
  border-collapse: collapse;
}
```

9. Select ‘Tools’, then ‘Study Deck’, then ‘Add’. Make
a new deck called ‘Flawful Example 1’

10. Import `output_notes.txt` file into the new deck. You may have
to manually select the tags field for import in the last field on
the import screen. Be sure that ‘Deck’ and ‘Notetype’ are
correctly set.

11. At this point, you can start studying notes in the deck and
the text should appear correctly. However, audio will not play as
the audio has not been loaded. This can be confirmed by selecting
‘Tools’ and ‘Check Media’, which will report the number of
files that are missing.

12. Refer to the Anki documentation for the path to the media
directory for your system. For example, on our system, it is:
`~/.local/share/Anki2/[PROFILE_NAME]/collection.media`.

13. To test the audio, either run the example program to generate the
audio, or download the output audio for Example 1 from the repository
[here](../blob/main/src/flawful/examples/output/example1/audio). (These
output audios are only in the git repository and not the Python
package itself.) Copy the audio files to the directory mentioned in
the previous step.

14. Select ‘Tools’ and ‘Check Media’ again. Anki should report
three extra audio files found. (This is because the example program
copied all audio files used by the notes in any chapter, but the
output notes files was subset to Chapter 20 and lower.) The unused
files can be deleted by selecting ‘Delete Unused’ if desired.


An example flashcard is shown below:

![Screenshot of an Anki card with a table with 4 rows and 2 columns in each row / 'das Gesicht', row 1: {'face (N) 1', 'das Gesicht'}, row 2: {'', '-er'}, row 3: {'wash one's ~', 'sich das Gesicht waschen (sich D)', row 4: {'~ cream', 'die Gesichtscreme (-s)'}. The first and fourth rows of the second column are in red font. The card then has a bulleted list of 3 dummy example sentences for 'Gesicht', then a bulleted list of 1 dummy example sentence for 'Gesichtscreme'. The final row of text is 'das Gericht(-e) = dish, meal'.](https://github.com/ghrgriner/flawful/blob/main/img/Anki-Example-Card-With-Table.png)