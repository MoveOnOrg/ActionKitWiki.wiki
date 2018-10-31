### Using merge files for targeting only

ActionKit allows using merge files for targeting, but requires merge files have multiple headers, assuming merge files are also populating content. You can work around this, and use merge files only for targeting, by adding an empty column with a random name to your merge file CSV, e.g. `,empty`.

### Workaround for overly large mergefiles

Mergefile upload size limit an obstacle to the mailing of your dreams? Try create a key-value index for merge file columns with longer but repetitive values and replacing the long values with the keys, then generating a series of  `{% if %}` snippets for the mailing that translate those keys into the replaced values. This worked nicely for a GOTV mailing in 2018.