# Business Manager files

Reference and board-renderer text for the Business Manager bot template.

A Business Manager bot downloads these 8 files on its first run and reads them
as plain files. Before it uses a file, it checks the file's SHA-256 against the
value written in its own skill text (also listed in `SHA256SUMS`). A file that
does not match is not used.

Files are pinned by tag. Do not edit a tagged release; publish a new tag
instead.
