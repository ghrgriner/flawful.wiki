The process below describes how to load the output from Example 1
into Anki to generate two types of flashcards. Detailed descriptions
are provided for the **Text with English Prompt** and **Table with English Prompt**
cards that we described [here](Example-1-(German-flashcards)#Flashcards).

We recommend using the **Table with English Prompt**
cards. Users wishing to create only these cards can replace steps
5-7 below with steps 15-17.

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

5. Close the ‘Fields’ window and select ‘Cards’. Rename the card
to 'One_Line_Per_Field'

6. Select ‘Front Template’ and add the following text:

```
{{en1}}<br>
{{part_of_speech}}<br>
{{de_target_number}}<br>
{{#de1_hint}}
{{de1_hint}}<br>
{{/de1_hint}}
{{#de3_prompt}}
{{de3_prompt}}<br>
{{/de3_prompt}}
```

7. Select ‘Back Template’ and add the following text:

```
{{FrontSide}}

<br>

<hr id=answer>
<br>
{{de1_at1_sd1_color}}<br>

{{#de2}}
{{de2}}<br>
{{/de2}}

{{#de3_color}}
{{de3_color}}<br>
{{/de3_color}}
<br>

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

![Screenshot of an Anki card with 10 rows for face / 'das Gesicht', 1: 'face', 2: 'N', 3: '1', 4: "wash one's ~; ~ cream", 5: 'das Gesicht' (in red font), 6: '-er', 7: 'sich das Gesicht waschen (sich D); die Gesichtscreme (-s)' (second token in red font), 8: 'das Gericht (-e) = dish, meal', 9: a bulleted list of 3 dummy example sentences for 'Gesicht', 10: a bulleted list of 1 dummy example sentence for 'Gesichtscreme'](https://github.com/ghrgriner/flawful/blob/main/img/Anki-Example-Card.png)

The remaining steps describe the creation of the **Table with English Prompt**
cards, which presents the prompts and answers in a table.

15. Select 'Tools' > 'Manage Note Types' > 'Cards'. Next to the
'Card Type' drop-down, select 'Options' and 'Add New Card Type'.
Name the new card type 'Uses_Table'.

16. Select ‘Front Template’ and add the following text:
```
{{de_table_prompt}}<br>
{{#de3_omitted}}
{{de3_prompt}}
{{/de3_omitted}}
```

17. Select 'Back Template' and add the following text.
This only differs from Step 7. in the text before the
`<hr id=additional_info>` line. The text is:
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

An example flashcard is shown below:

![Screenshot of an Anki card with a table with 4 rows and 2 columns in each row / 'das Gesicht', row 1: {'face (N) 1', 'das Gesicht'}, row 2: {'', '-er'}, row 3: {'wash one's ~', 'sich das Gesicht waschen (sich D)', row 4: {'~ cream', 'die Gesichtscreme (-s)'}. The first and fourth rows of the second column are in red font. The card then has a bulleted list of 3 dummy example sentences for 'Gesicht', then a bulleted list of 1 dummy example sentence for 'Gesichtscreme'. The final row of text is 'das Gericht(-e) = dish, meal'.](https://github.com/ghrgriner/flawful/blob/main/img/Anki-Example-Card-With-Table.png)

18. Users can update the 'Styling' section of the 'Cards'
screen as desired. For example, to highlight the `de_pronun` field with a pink background when it's populated,
one can modify the `Back Template` tab as follows:
```
{{#de_pronun}}
<div class='pronun'>{{de_pronun}}</div>
{{/de_pronun}}
```

and then add to the `Styling` tab:
```
.pronun {
  background-color: pink;
  display:inline-block;
}
```

19. When testing is complete, select a card type for use
and delete the other. The **Table with German Prompts**
cards can be created using the modifications
described [here](Example-1-(German-flashcards)#Flashcards).

