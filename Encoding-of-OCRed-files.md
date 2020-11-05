# Encoding of OCRed-files

You need to encode the digitized and OCRed (Optical Character Recognition) material as well-formed TEI P5 XML. You can find the TEI P5 guidelines here: http://www.tei-c.org/Guidelines/P5/

## Annotate the following general characteristics of the text and according to TEI P5: ##
* All headers appearing in the text
* The paragraphs containing free-flowing text
* Character styles in the text (italics, bold, and so on)
* Page breaks
* Visual elements other than headers and paragraphs (lines marking a change between sections)
* Lists, tables
* **Additionally, annotate any unclear characters (characters that have been OCRed with a low probability).**

## You need to follow the following instructions for annotation of the abovementioned characteristics: ##
* The root-element shall be <TEI> followed by <text> as a child element and <body> as a child within <text>
* Place Eventual metadata within a <teiHeader> element inside the root element before the <text> element
* Everything else is placed within the <body>-element.
* Normal paragraphs with the first line indented are coded with the element <p>
* Paragraphs without indent are coded as <p rend="noIndent">
* The whole paragraph as indented is coded as <p rend="parIndent">
* Headers are coded as <head>
    - The highest leveled header (the title of the book and the title of each chapter) is plain <head>
    - The next level is <head type="sub1">
    - The third is <head type="sub2">
    - ...
* Annotate every character style as <hi>.
    - Italics is <hi rend="italics">
    - Bold is <hi rend="bold">
    - Expanded is <hi rend="expanded">
    - Expanded italics is <hi rend="expanded italics">
* A poem written in verse is coded as follows:
    - Every poem stanza is a <lg> instead of a <p>
    - Every line is coded within a <l> element
* Lists in the text are coded as follows:
    - Every list is a <list> instead of a <p>
    - Every line/item in the list is coded as <item>
* Tables are coded with a <table> element with every row as a <row> and cells within the rows as <cell>
* Page breaks are coded with an empty element <pb n="[the number of the page, i.e. 25]"/> wherever they appear (they can be within every element), for instance: word <pb n="12"/> word, meaning that the first two words of the example are the last ones on page 11 and the last two words of the example are the first words on page 12
* Horizontal lines between the paragraphs marking a transition between sections should be coded with the empty element <milestone>
* Footnotes are annotated as <note> containing the contents of a footnote. The <note> element should be placed in the text where its marker (for example an asterisk) appears
* Characters or words that are OCR:d with a low probability are annotated with <unclear>

## Replace the following marks and symbols (they are reserved in the XML language for XML processing): ##
| OCRed Character  | Replace With |
| ------------- | ------------- |
| " | ” [Equivalent to Right Double Quotation Mark, Unicode 201D]  |
| &  | &amp;  |
| '  | ’ [Equivalent to Right Single Quotation Mark, Unicode 2019]  |
| <  | &lt;  |
| >  | &gt;  |

**To preserve the original form of all other UFT-8 standard marks and symbols use UTF-8 throughout the text (not Unicode code points).**

## Ignore the following elements of a text (not annotated) ##
* Line breaks in paragraphs (flowing text) are not annotated in any way
* Hyphens at the end of a line are removed, for example: Hel-[line break]singfors is rendered as Helsingfors
* Footers and headers in a page are ignored, not annotated and their contents ignored
* The cover and back cover are ignored