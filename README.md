# pdf

Use `pdf.create` to write a single page in Helvetica with WinAnsi text.
Use `pdf.pages` to count pages and `pdf.edit` to replace text or add white rectangles.
Boxes use points from the lower left and page numbers start at one.

The reader handles plain page and object streams and streams compressed with zlib.
Text replacement supports hexadecimal strings shown with Tj and UTF-16BE byte sequences.
Custom font mappings, encrypted documents and other compression filters are unsupported.
A white rectangle covers content visually. It does not erase the underlying data.

Write to a separate file. Check the result before replacing the original.
Run `make test` to exercise creation, page counts, editing and compressed input.
