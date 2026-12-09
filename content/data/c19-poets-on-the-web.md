+++
title = "C19 Poets on the Web: iWeb Collocates for Nineteenth-Century American Poets"
authors = ["Sera-Ann Hargrove", "Micah Bateman"]
date = 2026-12-09
description = "Using the iWeb corpus of 22 million web pages, this dataset identifies words that commonly occur near the names of nineteenth-century American poets."

[extra]
doi = "10.34770/rvf7-bw38"
pdc_url = "https://datacommons.princeton.edu/discovery/catalog/doi-10-34770-rvf7-bw38"
+++

## Creators: 

Hargrove, Sera-Ann (University of Iowa) <sera-ann-hargrove@uiowa.edu>  
Bateman, Micah (University of Iowa) <micah-bateman@uiowa.edu> 


## Funder(s)

University of Iowa

## Date of creation & date(s) of updates

Creation: February 12-October 20, 2025

Updates: N/A, static dataset

## Language(s)

English



## **Brief Project Description** 

This dataset compiles top website collocates, or lexical associations, between nineteenth-century American poets and 22 million web pages using an index of poets from "Songs of Ourselves: The Circulations and Citations of Nineteenth-Century American Poetry on Twitter" (2024) searched across [English-Corpora.org](http://english-corpora.org)'s _iWeb: The Intelligent Web-Based Corpus_ (2018). Following literary studies' platform turn that has used Internet data toward describing the online social functions, associations, and canonicities of contemporary and historical texts and authors, this dataset shows what words online commonly occur within close proximity to each author. Melanie Walsh, for one, uses platform circulation data to describe James Baldwin's online reception within the Black Lives Matter movement. Moreover, she and Maria Antoniak employ platform data from Goodreads to chart online readers' understanding of the canon of "classics," which may differ from sedimented canonical understandings. Yuerong Hu extends the application of Goodreads data to its Chinese sibling platform Douban for a cross-national approach to limning mass online reader tastes. Jennifer Burek Pierce uses platform data and observations to describe the social formations and functions of John and Hank Greens' online Nerdfighter fandom. And Bateman shows how certain already-canonized poetic texts come to textualize American social tragedies, political contests, and online social movements. In these ways, Internet data from mostly non-professional readers (which likely includes some professional readers as well as trolls and bots) helps researchers understand the contemporary online receptions of authors and texts in ways supported by traces and data that didn't exist in previous print eras. There was no "like" count in the nineteenth-century periodical, nor systematic and quantitative ranking of literary objects according to a reading public's consensus tastes. So for literary researchers with presentist, twenty-first century, or reception concerns, platform data such as this set of collocates can provide meaningful context for how literary objects operate within certain publics. For instance, a collocate search for "Emily" + "Dickinson" returns "Walt" and "Whitman" as well as "Robert" and "Frost" as the most frequent author collocates, suggesting that Dickinson online is a close lexical associate of Whitman and Frost as (presumably) one of three chief American schoolroom poets. Dickinson's 24th most frequent collocate, "feathers," reveals that her most closely associated poem online may be "'Hope' is the thing with feathers." The dataset does not measure historical relationships among nineteenth-century poets themselves but rather patterns of co-occurrence in contemporary web discourse, providing evidence of how those poets are currently remembered online. These collocates can demonstrate how online users and creators have thought of nineteenth-century poets collectively, adding further insight into the authorial canonicities of what Simone Murray calls "the digital literary sphere" as well as to studies of "poetry in public."  

Poetry in public is both a scholarly discourse and a specialized branch of studying literature's public uses. To facilitate the study of poetry in public, this dataset builds upon a sibling dataset, "Songs of Ourselves: The Circulations and Citations of Nineteenth-Century American Poetry on Twitter," as well as research by, among many others, Joan Rubin (_Songs of Ourselves: The Uses of Poetry in America_). The focus on poets in this dataset also reflects the availability of an existing index derived from the sibling dataset, allowing the present dataset to build directly upon prior work examining the circulation of nineteenth-century American poetry online. Compiled from _The Cambridge Companion to Nineteenth-Century American Poetry_ and supplemented by resources on African American poets and nineteenth-century Black women poets, the index was designed to provide a broad representation of nineteenth-century American poetic culture and enables comparison across datasets. While scholars of poetry in public have demonstrated the distinctive cultural positions poets are often made to occupy, poetry on public platforms is frequently deployed alongside literary prose as a source of ostensibly secular, elevated, and timeless wisdom through which readers textualize grave events or authenticate social actors and movements. This is also to say that "C19 Poets on the Web" is not exclusively a matter of poetry, as many poets whose online collocations were measured are also known prominently as writers of prose. So collocates for crossover writers and collocates for writers whose recognition came primarily from other fields should not necessarily be taken as evidence for poetic reception exclusively. Rather, collocate metrics for these writers can be taken to outline broader patterns of online authorial reception, and ranked collocates could tell us how relatively these writers are associated online with poetry versus other competing legacies.  


## Collection & Creation Methodology

Each author from an index of nineteenth-century American poets from a sister dataset was searched as a phrasal string using the collocates search function from [English-Corpora.org](http://english-corpora.org) to search the _iWeb_ corpus: <https://www.english-corpora.org/iweb/> through personal researcher access. Author strings were determined by the original index (see "Songs of Ourselves"). A parameter of four words to the right or left of the search string was chosen for collocates, and the top 100 collocates were used to create a sheet for each author in a Google Sheets project. Columns of visual information were excluded to create text-based CSVs. Exported CSVs were checked for formatting consistency. An Apps Script was run to export each sheet into an individual CSV file with normalized naming conventions.

## Data Structure

Each author corresponds with a CSV file with filename "lastname_firstname_middle.csv". Files are 3 KB or under. For each CSV:

Data for each author are organized across five columns down 100 rows of the top 100 collocates, or fewer rows for lower-frequency authors:  
A: the collocate, or the word frequently associated with the search string within four words to the left or right.

B ("FREQ"): the number of times the search string and the collocate occur within four-word proximity across the corpus.  
C ("ALL"): the total number of times the collocate appears in the corpus.

D ("%"): the percentage of the collocate's total uses within the corpus that occur within four words of the search string.

E ("MI"): the Mutual Information score, a statistical measure of collocational strength. Higher MI scores indicate that a collocate appears near the search string more often than would be expected from its overall frequency in the corpus.

## Ethics

Harm to web authors is mitigated using non-consumptive, anonymous "big" data. No confidential data is used or reflected. Data is public and not subject to institutional review.

The data, however, is contextual. The _iWeb_ corpus is scraped from millions of web pages, and many websites contain multiple pages. So for instance, much of the frequency of "walt whitman" is from the large, online _Walt Whitman Archive_; thus "archive" is a top collocate for Whitman, and a single site accounts for much of his mention frequency. Or, many authors have schools and monuments associated with them, so "high" and "school" can be top collocates, which may not necessarily bear much information about the broader cultural associations with those authors.

## Format

The data are formatted as Comma Separated Values (CSV), a plain-text, non-proprietary format that can be opened with common spreadsheet applications.

## Statement of Collaboration

This project branches off of another, "Songs of Ourselves: The Circulations and Citations of Nineteenth-Century American Poetry on Twitter," using an index compiled by Caitlin Matheis. Sera-Ann Hargrove pulled initial collocate searches for each author of the index into a multi-sheet spreadsheet project and provided initial data cleaning. Micah Bateman wrote the above and supervised all aspects of the project as well as developed scripts using ChatGPT to further clean the data and export individual sheets as separate CSV files with standardized file names.

## Versioning

The data cannot be updated until/unless the _iWeb_ corpus is updated, which it has not been since 2018 as of 2026. Future versions could incorporate additional poets if the underlying index of searchable writers is expanded or revised.

 
 
{% bibliography() %}

Bateman, Micah. "Incorporating multitudes: Whitman, occupy, and liberalism's neutrality fantasy." _Expressive Networks: Poetry and Platform Cultures_, ed. Matthew Kilbane. Amherst College Press, 2025. 91-126, <https://www.fulcrum.org/epubs/q524jr70t?locale=en#/OEBPS/xhtml/ch11.xhtml%23c6>.  

Davies, Mark. The iWeb Corpus. 2018, [www.english-corpora.org/iweb/](http://www.english-corpora.org/iweb/).  

Hu, Yuerong, et al. "Comparative analysis of classics book review data created by users across Douban and Goodreads." _Digital Scholarship in the Humanities_, vol. 41, suppl. 1, 2026, pp. i89–i106.

Matheis, Caitlin, and Micah Bateman. _Songs of Ourselves: The Circulations and Citations of Nineteenth-Century American Poetry on Twitter_. Princeton University, 2024, doi:10.34770/fbhp-c751.

Murray, Simone. _The Digital Literary Sphere: Reading, Writing, and Selling Books in the Internet Era_. JHU Press, 2018.  

Pierce, Jennifer Burek. _Narratives, Nerdfighters, and New Media_. University of Iowa Press, 2020.  

Rubin, Joan Shelley. _Songs of Ourselves: The Uses of Poetry in America_. Harvard UP, 2007.  

Walsh, Melanie, and Maria Antoniak. "The Goodreads 'Classics': A Computational Study of Readers, Amazon, and Crowdsourced Amateur Criticism." _Journal of Cultural Analytics_, vol. 6, no. 2, 2021.

Walsh, Melanie. "Tweets of a Native Son: The Quotation and Recirculation of James Baldwin from Black Power to #BlackLivesMatter." _American Quarterly_, vol. 70, no. 3, 2018, pp. 531–559.

{% end %}

## **Licensing & Rights**

CC-BY 4.0

## **Data Citation**

Hargrove, Sera-Ann, and Micah Bateman. (2026). _C19 Poets on the Web: iWeb Collocates for Nineteenth-Century American Poets_ [Data set]. Princeton Data Commons. <https://doi.org/10.34770/rvf7-bw38>
