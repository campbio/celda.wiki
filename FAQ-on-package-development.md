### What should I do if I see the `Error in doc_parse_raw` error in Travis report?
```
Error in doc_parse_raw(x, encoding = encoding, base_url = base_url, as_html = as_html,  : 
  Opening and ending tag mismatch: expr line x and equal_assign [y]
```
This error is due to the use of `=` assignments in the file. A quick way to fix them is to run `styler::style_file("<FILENAME>")`. Note this will change the coding style of all codes in the file.
