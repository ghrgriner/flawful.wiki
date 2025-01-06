To load the output from Example 1 into Anki:

1. Add a new profile for testing by selecting ‘Switch Profile’
under the ‘File’ menu.

2. Open the newly created profile.

3. Select ‘Tools’, then ‘Manage Note Types’, then ‘Add’, then
‘Add: Basic’. Name the new note type ‘Flawful Example 1’.

4. Select the note type just created and then ‘Fields’. Enter the
fields in the order they appear in the output file. The ‘tags’
field can be omitted.

5. Close the ‘Fields’ window and select ‘Cards’.

6. Select ‘Front Template’ and add the following text:

```
{{en1}}<br>
{{part_of_speech}}<br>
{{de_target_number}}<br>
{{de_en_add}}
```

7. Select ‘Back Template’ and add the following text:

```
{{FrontSide}} <hr id=answer>
{{de1_at1_sd1_color}}<br>
{{de2}}<br>
<div style='font-family: Liberation Sans; font-size: 14px;'>{{de_pronun}}</div>
{{de3_color}}
<div style='font-family: Liberation Sans; font-size: 14px;'>{{de_xref_color}}</div><br>
{{de_audio}}<br>
<div style='font-family: Liberation Sans; font-size: 14px;'>{{de_conf}}</div>
<div style='font-family: Liberation Sans; font-size: 18px; text-align:center;'>{{de_sentences}}</div> 
<div style='font-family: Liberation Sans; font-size: 18px; text-align:center;'>{{dib_sentences}}</div> 
<div style='font-family: Liberation Sans; font-size: 14px;'>{{de_no_audio}}</div>
```

8. Select ‘Styling’ and add the following text:

```
.DELA {
    color: blue;
}

.DELB {
    color: green;
}

.DELC {
    color: red;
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