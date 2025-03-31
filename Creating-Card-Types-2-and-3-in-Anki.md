We have [elsewhere](Loading-Example-1-output-into-Anki) provided detailed instructions how to create Card Type 1 
in Anki. On this page, we provide the front and back templates and styling for Card Types 2 and 3.

# Card Type 2
This card type should be added to the same note type as Card Type 1.
Select `Tools > Manage Note Types` and select the appropriate note type and
click `Cards`. In the next window, select the `Options` menu on the line
that has the drop-down for the card types, and select `Add Card Type`.

## Front Template
```
{{de3_rev_table_prompt}}<br>

{{#de3_rev_omitted}}
{{de3}}<br>
{{/de3_rev_omitted}}
```

## Back Template
We recommend the same back template as for Card Type 1,
except the block at the beginning of the template
should be replaced. The block that should be removed is:
```
{{de_table_answer}}<br>
{{#de3_omitted}}
{{de3_prompt}}<br>
{{de3_color}}<br>
{{/de3_omitted}}
```
The new block should be:
```
{{de_rev_table}}<br>
{{#de3_rev_omitted}}
{{de3_rev_table_prompt}}<br>
{{de3_color}}<br>
{{/de3_rev_omitted}}
```


## Styling
We recommend the same styling as for Card Type 1.

# Card Type 3
This card type requires its own note type. Add a note type as described 
in steps (3) - (5) in the [instructions for creating Card Type 1](Loading-Example-1-output-into-Anki)
and then add the templates and styling given below.

## Front Template
```
{{#no_table}}
{{de1}}<br>
{{answer_lang}}
{{/no_table}}

{{#has_table}}
{{de_table_prompt}}
{{/has_table}}
```

## Back Template
```
{{#no_table}}
{{de1_color}}<br>
{{answer_lang}}<br>
{{de2}}
<hr id=answer>
{{part_of_speech}}<br>
{{en1}}<br>
{{de_defs}}<br>
<br>
{{de_audio}}

{{/no_table}}

{{#has_table}}
{{de_table_answer}}

{{#pronun}}
<br>
{{pronun}}
{{/pronun}}

{{#notes}}
<br>
{{notes}}
{{/notes}}

{{#de_audio}}
<br>
{{de_audio}}
{{/de_audio}}

{{/has_table}}
```

## Styling
We recommend the same styling as for Card Type 1 with the following addition:
```
.highlight {
 color: DarkBlue;
 display:inline-block;
}
```
This is because the example program assigns a HTML class of `highlight` 
to items in the DE3 and DE3_PROMPT fields that were enclosed in single
braces and then removes the braces. This addition formats such text as blue.

# Additional Enhancements
Users can use the `div` tag in the card templates to assign other classes
to fields and format them in the Styling window. For example, to highlight
the `pronun` field in pink, we have on the back template this section:
```
{{#pronun}}
<br>
<div class=pronun>{{pronun}}</div>
{{/pronun}}
```
We then have this in the Styling window:
```
.pronun {
	background-color: pink;
 display:inline-block;
}
```