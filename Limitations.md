- The handling of tokenized fields is a bit messy in the package. It would probably
  be cleaner to store the tokens as separate variables in the input file. However,
  there are a few notes where we have a large number of German tokens and this would
  imply a large number of columns in the input spreadsheet. Nevertheless, the package
  could probably be improved by moving any tokenization of input strings into lists to a 
  preprocessing stage and then just work with lists in the core functions of the
  package. This will reduce the dependence of the package on the authors' tokenization
  preferences (e.g., the decision to sometimes delimit `de2` with a comma and sometimes
  with a semi-colon).
