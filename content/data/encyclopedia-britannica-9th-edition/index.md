+++
title = "Encyclopedia Britannica: Ninth edition: A machine-readable text transcription"
authors = ["Peter Melville Logan"]
date = 2026-12-09
description = "The Nineteenth-Century Knowledge Project presents a machine-readable transcription of the ninth edition of Encyclopedia Britannica (1875–89) in TEI XML and plain text."

[extra]
doi = "10.34770/cc4m-p541"
pdc_url = "https://datacommons.princeton.edu/discovery/catalog/doi-10-34770-cc4m-p541"
+++

Produced by the Nineteenth-Century Knowledge Project

Directed by [Peter Melville Logan](https://orcid.org/0000-0003-2362-8282), Visiting Professor of English, [King's College, London](https://ror.org/0220mzb33), and Emeritus Professor of English, [Temple University](https://ror.org/00kx1jb78), <peter.logan@temple.edu>

### Funded by:

[_National Endowment for the Humanities_](https://ror.org/02vdm1p28)

[_Institute of Museum and Library Services_](https://ror.org/030prv062) via [_Drexel University_](https://ror.org/04bdffz58)

[_Temple University_](https://ror.org/00kx1jb78)

Released: 2022-24

Languages: English

## **Project Description**

The [Nineteenth-Century Knowledge Project](https://tu-plogan.github.io) (KP) uses historical editions of _Encyclopedia Britannica_ to understand how knowledge was constructed and how it changed during the long nineteenth century. We undertook the project with the understanding that there are many forms of knowledge or knowledge traditions (Burke). Our research focus is on the "official" or dominant form of knowledge. We are studying it in order to better understand how changing social values impact the nature of official knowledge over time.

We are supplying two separate data sets: the full text of the 7<sup>th</sup> (1830-42) and 9<sup>th</sup> (1875-89) editions of _Britannica_. We have released these two data sets in both TEI-encoded and plain text formats. Two further historical editions are in progress.

### _Why Britannica?_

This encyclopedia was the most authoritative general reference source in English during the nineteenth century. It provides a pre-curated data set of what constituted official knowledge at the time. It also reflects the endemic prejudices of Victorian Britain, endorsing the racism of the British Empire and the disempowerment of women through domestic ideology. These were not flaws or blemishes in some ideal construction of knowledge. Rather, they demonstrate the degree to which official knowledge always incorporates prevailing social values in its construction and is never not socially constituted. These biases also demonstrate the degree to which race and gender were imbricated in the construction of knowledge in the 19<sup>th</sup> century, and that makes these documents valuable to researchers interested in all aspects of the history of knowledge.

Excellent work has been done to identify bias and stereotypes in data sets using different machine learning methods. (See for example: Babaeianjelodar, et al.; Beelen, et al.; Bode; Charlesworth, et al.; Chen, et al.; Durrheim, et al.; Nelson; Petrolini, et al.) However, the majority of such work is done with present-day materials, due to the ready availability of data sets like Wikipedia and databases of journal articles.

Nineteenth-century studies could benefit by bringing similar methods to bear on nineteenth-century data, and _Britannica_ is a logical choice. Unfortunately, existing textual data for historical _Britannica_ editions (from Hathi Trust, Internet Archive, and the National Library of Scotland) are produced by fully automated, uncorrected Optical Character Recognition (OCR) methods that produce high error rates that can impact the validity of study results.

### _Data curation_

This weakness in existing textual data led us to create "Encyclopedia Britannica: A machine-readable text transcription." With the help of an NEH Digital Humanities Advancement Grant in 2018, the we successfully digitized text from four editions of _Britannica_ (Logan and Greenberg)_._

- 3rd ed. 18 vols., 1788-1797
- 7th ed. 21 vols. 1830-1842
- 9th ed. 25 vols. 1875-1889
- 11th ed. 29 vols. 1910-1911

These editions were of comparable size and consisted primarily of original articles (Kogan), and so they have the least redundancy in the data. Together, they comprise a temporal map of British knowledge and its transformation from the French Revolution to WWI. To date we have released the 7<sup>th</sup> and 9<sup>th</sup> editions.

The subject metadata of the data set (described below) makes it possible to create subsets of entries within particular knowledge domains, such as engineering. Such subsets also provide a basis for comparative studies that identify difference between and among knowledge domains.

### _Other potential uses_

- _Historians:_ Because the collection spans 120 years, historians of knowledge will welcome it as a new means to track changes in dominant ideas over time.
- _Linguists:_ The collection provides a fresh data set to explore language usage during the nineteenth century.
- _Geographers:_ The Encyclopedia includes geographic coordinates for many places discussed in the text, making it possible for geographers to create maps from the data set.
- _Teachers:_ Victorianists working on nineteenth-century culture and its products can benefit from researching topics in the data set and using individual entries for teaching.

### _Overlapping data_

The best textual data currently available is from Project Gutenberg, who published corrected textual data for 65% of the 11<sup>th</sup> edition, and it is the gold standard for OCR-derived text. We reached out to its creator, Don Kretz, and he is now collaborating with us on refining our textual data. In addition, we are incorporating his textual data for that part of the 11<sup>th</sup> edition.

## **Collection & Creation Methodology**

### _Collection_

High-resolution public domain images of the selected four editions are readily available from online archives. We chose specific sources based on the reproduction quality of the images.

- Encyclopaedia Britannica. 9th ed. 25 vols. NY: Charles Scribner's Sons, 1875-1889._[^1]_
  - Print source in UC Berkeley Library. Internet Archive, JP2 format. Digitized by California Digital Archive.

### _Data creation_

We used ABBYY FineReader (AFR) to run Optical Character Recognition (OCR) on all text in the editions.[^2] Since we wanted a data set for text mining, we did not OCR images, marginal glosses, catchwords, or running headers. Tabular data is uncorrected in the TEI edition and omitted from the TXT edition.

Undergraduate research assistants did the bulk of the OCR work, funded by the [National Endowment for the Humanities](https://cutt.ly/3r5Ek3q). Pages have a 2-column layout, and students manually blocked out the two text columns, excluding images and their captions.

{{ figure(src="ocr-text-regions.png", caption="A scanned Britannica page on reptiles showing the two text columns outlined in green for OCR.", id="ocr-text-regions") }}

Because footnote numbers are smaller than regular text, OCR had difficulty identifying them. To solve this problem, the student RAs added symbols in the text to indicate marginal and footnote sigla.[^3] They also created separate text regions for their note text, to improve our ability to identify and isolate notes in the material. Note text was then inserted into the text at the point of the sigla.­­­­

We achieved accuracy rates of >99.5% for the 7<sup>th</sup> and 9<sup>th</sup> editions.

### _Data Processing_

We output OCR data as a DOCX file for each print page (because it is an XML-format and the version of AFR we used did not output directly to XML). Dr. Logan used XSLT in Oxygen to transform DOCX into TEI.[^4] Graduate Research Assistants at Temple University created a Python script that concatenated the TEI page files into a continuous file. The script then chunked the file at the beginning of each encyclopedia entry and generated a separate file for each entry. _All data is stored as one entry per file._

The script also extracted data from a spreadsheet to add page metadata to the files. Prof. Logan created additional Python scripts to correct common OCR errors and refine the output. Don Kretz created PHP scripts to identify and remove soft hyphens by comparing hyphenated words to other instances of the same token in the edition and to correct additional OCR errors. Scripts and XSLT stylesheets used to produce this edition are available to review at <https://github.com/TU-plogan/kp-editions-PUL/tree/main/code>.
### _Indexing_

Working with the [Metadata Research Center](https://mrc.cci.drexel.edu/research/) (MRC) at Drexel University, we added subject metadata for every entry in the two editions, using controlled vocabularies whose terms link to named authority files. We used an automated vocabulary server, [HIVE2](https://cci.drexel.edu/mrc/research/hive/), that was created by the MRC to generate index terms using the RAKE algorithm. We supplemented index terms with Named Entity Recognition results from Stanford University's [Stanza](https://stanfordnlp.github.io/stanza/), to increase our accuracy for two fields: General Entities (NER Topics) and Location (NER Geo). At the end of the procedure, we added index terms to the &lt;teiHeader&gt; section of each entry file, using Python. A full description of the procedure is available at [KP/Automated Metadata Procedure](https://tu-plogan.github.io/source/c_auto_md_process.html).

**Data Structure**

Directory structure: The two editions have identical parallel storage structures. The top-level directory for each is labelled eb + the edition number: eb09. Each edition has three directories within it.

1. TXT contains the current plain text version,
2. XML is for the TEI edition,
3. ZIP has compressed versions of both the TXT and XML directories.

The TXT and xml directories contain the full text of the _Britannica_ edition, and each is subdivided into directories for files that begin with an alphabetical letter and are contained in a named volume of the print encyclopedia. Thus, a1 contains all entries beginning with "A" in volume 1 of the 9th edition. This system prevents directories from becoming too unwieldy, as several letters span thousands of entries and multiple encyclopedia volumes.

<div class="joplin-table-wrapper"><table><tbody><tr><th><pre><code>eb09</code></pre></th><th></th><th></th><th></th></tr><tr><td></td><td><pre><code>TXT </code></pre></td><td></td><td></td></tr><tr><td></td><td></td><td><pre><code>a1</code></pre></td><td></td></tr><tr><td></td><td></td><td></td><td><pre><code>kp-eb0901-000101-0016.txt
kp-eb0901-000101-0016m.yaml</code></pre></td></tr><tr><td></td><td></td><td></td><td><pre><code>kp-eb0901-000201-0017.txt
kp-eb0901-000201-0017.yaml</code></pre></td></tr><tr><td></td><td></td><td></td><td><pre><code>kp-eb0901-000202-0017.txt
kp-eb0901-000202-0017.yaml
...</code></pre></td></tr><tr><td></td><td></td><td><pre><code>a2</code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>a3 </code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>b3</code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>…</code></pre></td><td></td></tr><tr><td></td><td><pre><code>XML</code></pre></td><td><pre><code>a1</code></pre></td><td><pre><code>kp-eb0901-000101-0016.xml
kp-eb0901-000201-0017.xml
kp-eb0901-000202-0017.xml
...</code></pre></td></tr><tr><td></td><td></td><td><pre><code>a2</code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>a3</code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>b3 </code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>…</code></pre></td><td></td></tr><tr><td></td><td><pre><code>ZIP</code></pre></td><td></td><td></td></tr><tr><td></td><td></td><td><pre><code>TXT</code></pre></td><td></td></tr><tr><td></td><td></td><td><pre><code>XML</code></pre></td><td></td></tr></tbody></table></div>

In addition to its plain text (.TXT) files, the TXT directory also includes parallel files containing metadata specific to the TXT file. These are the same indexing terms included in the TEI files. We have encoded them as "sidecar" files; these have the same base filename but use a simple markup language (YAML) that can be opened in any plain-text editor. If you only want the TXT files, you can easily filter out the sidecars. If you want to work with subject term metadata and plain text files, you will find this format helpful.

For a complete inventory of directories in the data sets for both the 7<sup>th</sup> and 9<sup>th</sup> editions, please seen the README.txt in the root directory of the edition.

Filenames: Filenames are designed so that (1) files are alphabetically ordered in their original sequence, and (2) the source can be easily located in the print edition.

- _Example:_ "kp-eb0901-000101-0016.txt"
  - kp = Knowledge Project
  - \-eb0901 = _Encyclopedia Britannica_, 9th ed., print vol. 1
  - \-000101 = print page 0001, 1st entry on the page
  - \-0016 = last 4 digits of the source image file name (insures uniqueness)
  - .txt/.xml = plain text (txt) or TEI (xml).

TXT files use the following conventions:

- Page header includes the edition title, version number, source acknowledgement, license, and edition, volume, and page number for the entry.
- Page breaks are indicated within running text as \[edition:volume:page\], i.e. \[9:2:105\].
- Footnotes are included in line at the point of the siglum with a caret followed by bracketed text: ^\[1. Note text\].

XML files include the following:

- TEI header includes complete metadata for the edition, contributors, funders, editorial principles, a change log, and other information recommended by the TEI.
- Index terms are in the &lt;profileDesc&gt; section of the &lt;teiHeader&gt;. Each includes a prefaced URI for the named authority file.
- Page breaks include a prefaced URI for the online source image. URI resolves to full URL when output to display formats.
- Footnotes and marginal notes are included in-line at the point of the siglum.

Editorial practices are fully documented at [KP/Editorial Standards](https://tu-plogan.github.io/source/c_editorial_standards.html).

File sizes for the 9<sup>th</sup> edition:

| **version** | **format**       | **segment** | **size** | **\# of files** | **date**   |
| ----------- | ---------------- | ----------- | -------- | --------------- | ---------- |
| 1.0         | TEI (XML)        | A-J         | 242 MB   | 9,605           | 2023-02-28 |
| 1.0         | TEI (XML)        | K-Z         | 215 MB   | 8,167           | 2023-02-28 |
| 1.0         | Plain text (TXT) | A-Z         | 170 MB   | 17,772          | 2022-11-01 |

## **Licensing**

All text is CC BY 4.0.

## **CONTRIBUTORS**

### Editor

[Dr. Peter M. Logan](https://orcid.org/0000-0003-2362-8282), Emeritus Professor of English, [Temple University](https://ror.org/04bdffz58)

### Consultants

#### Data Management

Don Kretz, Distributed Proofreading

#### Data Mining

[Dr. Matthew L. Jockers](https://orcid.org/0000-0001-5599-3706), Senior Engineering Research Manager, [Apple](https://ror.org/059hsda18)

#### Knowledge Organization

[Dr. Joseph T. Tennis](https://orcid.org/0000-0003-1506-2549), Professor, School of Information, [University of Washington](https://ror.org/00cvxb145)

#### Metadata

[Dr. Jane Greenberg](https://orcid.org/0000-0001-7819-5360), Alice B. Kroeger Professor of Information Science; Director, Metadata Research Center; [Drexel University](https://ror.org/04bdffz58)

#### Text Encoding

[Dr. Marcus Bingenheimer](https://orcid.org/0000-0002-9102-9217), Academic Director of the Loretta C. Duckworth Scholars Studio; Assoc. Professor of Religion and Asian Studies, [Temple University](https://ror.org/04bdffz58)

[Dr. Julia Flanders](https://orcid.org/0000-0002-4199-0130), Professor of Practice in English; Director, Digital Scholarship Group, [Northeastern University](https://ror.org/04t5xt781)

### Production

#### Metadata

[Samantha Grabus](https://orcid.org/0000-0003-4670-5690), PhD. Candidate, Information Science, [Drexel University](https://ror.org/04bdffz58)

[Sonia Pascua](https://orcid.org/0000-0002-2587-2134), Ph.D. Candidate, Information Science, [Drexel University](https://ror.org/04bdffz58)

#### Python

[Luling Huang](https://orcid.org/0000-0003-0139-1771), Ph.D. Candidate, Media and Communication, [Temple University](https://ror.org/04bdffz58)

Gary Scales, Ph.D. Candidate, History, [Temple University](https://ror.org/04bdffz58)

Andrea Siotto, Ph.D. Candidate, History, [Temple University](https://ror.org/04bdffz58)

#### OCR

Bethany Farrell, Ph.D. Student, Art History, [Temple University](https://ror.org/04bdffz58)

Ian Gates, English, [Temple University](https://ror.org/04bdffz58)

Tyler Gittelman, English and Education, [Temple University](https://ror.org/04bdffz58)

Madeline Hammell, English and Art, [Temple University](https://ror.org/04bdffz58)

James Kopaczewski, Ph.D. Student, History, [Temple University](https://ror.org/04bdffz58)

Nhan Nguyen, Business, [Temple University](https://ror.org/04bdffz58)

Joyce Rasing, M.S. Student, Geography and Urban Studies, [Temple University](https://ror.org/04bdffz58)

Katie Rogers, English, [Temple University](https://ror.org/04bdffz58)

Rachel Stover, English, [Temple University](https://ror.org/04bdffz58)

#### Technical Support

Jordan Hample, Academic Information Technology and Support Technician, the Loretta C. Duckworth Scholars Studio of [Temple University](https://ror.org/04bdffz58) Libraries

David Lacy, Director of Library Technology and Knowledge Management Services, [Temple University](https://ror.org/04bdffz58) Libraries

{% bibliography() %}

Babaeianjelodar, M. et al. "Quantifying Gender Bias in Different Corpora." _29th World Wide Web Conference (WWW)_, edited by Quanta Comp Taiwan Mobile Co Ltd Chunghwa Telecom Microsoft Taipei City Govt Dept Informat Technol Zoom F. E. T. Web Good Elta H. D. Elta Technol Co Ltd Facebook Yahoo Res Pinterest Assoc Comp Machinery et al., Assoc Computing Machinery, Apr 20-24 2020, pp. 752-59. doi:10.1145/3366424.3383559.

Beelen, Kaspar et al. "Whose News? Critical Methods for Assessing Bias in Large Historical Datasets." _Computational Humanities Research_, vol. 1, 2025, doi:10.1017/chr.2025.10007.

Bode, Katherine. "Why You Can't Model Away Bias." _Modern Language Quarterly_, vol. 81, no. 1, 2020, pp. 95-124, doi:10.1215/00267929-7933102.

Burke, Peter. _A Social History of Knowledge, II. From the Encyclopédie to Wikipedia._ Polity, 2012.

Charlesworth, T. E. S. et al. "Gender Stereotypes in Natural Language: Word Embeddings Show Robust Consistency across Child and Adult Language Corpora of More Than 65 Million Words." _Psychol Sci_, vol. 32, no. 2, 2021, pp. 218-40, doi:10.1177/0956797620963619.

Chen, J. W. et al. "A General Methodology to Quantify Biases in Natural Language Data." _ACM CHI Conference on Human Factors in Computing Systems (CHI)_, edited by Assoc Comp Machinery Acm Sigchi et al., Assoc Computing Machinery, Apr 25-30 2020. doi:10.1145/3334480.3382949.

Durrheim, K. et al. "Using Word Embeddings to Investigate Cultural Biases." _Br J Soc Psychol_, 2022, pp. 617-29, doi:10.1111/bjso.12560.

Kogan, Herman. _The Great EB: The Story of the Encyclopaedia Britannica._ University of Chicago Press, 1958.

Logan, Peter Melville and Jane Greenberg. "Developing the Data Set of Nineteenth-Century Knowledge." Office of the Digital Humanities, White Paper for HAA-261228-18, National Endowment for the Humanities, 31 May 2021.

Nelson, L. K. "Leveraging the Alignment between Machine Learning and Intersectionality: Using Word Embeddings to Measure Intersectional Experiences of the Nineteenth Century Us South." _Poetics_, vol. 88, 2021, p. 14, doi:10.1016/j.poetic.2021.101539.

Petrolini, M. et al. "Automatic Detection of Sensitive Data Using Transformer-Based Classifiers." _Future Internet_, vol. 14, no. 8, 2022, p. 15, doi:10.3390/fi14080228.

Roe, Glenn et al. "Discourses and Disciplines in the Enlightenment: Topic Modeling the French Encyclopédie." _Frontiers in Digital Humanities_, vol. 2, 2016, doi:10.3389/fdigh.2015.00008.
{% end %}

[^1]: Scribner's was the official American publisher of _Britannica._

[^2]: While the educational version of ABBYY is proprietary, it had the highest accuracy of any available OCR programs at the time and achieved cleaner output than the available open-source software.

[^3]: See <https://tu-plogan.github.io/source/t_code_fnotes.html>.

[^4]: The educational version of Oxygen is also proprietary but there was no comparable open-source solution available for large-scale XML processing and management when we began this project.
