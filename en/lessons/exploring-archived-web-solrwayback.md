---
title: "Searching and Exploring the Archived Web with SolrWayback"
slug: exploring-archived-web-solrwayback
layout: lesson
collection: lessons
date: 2026-12-04
authors:
- Victor Harbo Johnston
reviewers:
- Beatrice Cannelli
- Cassia Takahashi Hosni
editors:
- Caio Mello
review-ticket: https://github.com/programminghistorian/ph-submissions/issues/696
difficulty: 2
activity: presenting
topics: [web-archiving, distant-reading]
abstract: Sources from the archived web offer enormous potential for research. They can, however, be difficult to access as they are stored in technical WARC files built for preservation rather than research. This lesson introduces SolrWayback, an open-source search and discovery tool for web archives, and shows you how to set it up locally and load a small sample of WARC files.
avatar_alt: A circular engraving depicts a sun setting over a calm body of water, with horizontal lines suggesting ripples and reflections and dark foliage along the right-hand shoreline.
doi: 10.46430/phen0138
---

<div class="alert alert-info">
  <h3>Technical context for this lesson</h3>
  <p><em>This box gives an at-a-glance overview of the technical context for this lesson: the software and data it uses, the hardware and services it needs, and the operating systems on which it has been tested.</em></p>
   <dl>
    <dt><b>Computing environments supported:</b></dt>
    <dd>Mac, Linux, Windows.</dd>
    <dt><b>Tested compatibility:</b></dt>
    <dd>macOS Sequoia (version 15), macOS Tahoe (version 26), Ubuntu v 24 LTS.</dd>
    <dt><b>Hardware or resource requirements:</b></dt>
    <dd>4 GB of RAM, 2 GB of free disk space.</dd>
    <dt><b>Software and dependencies:</b></dt>
    <dd markdown="span">SolrWayback (version 5.5.0)[^software]. Java (minimum version 11; version 17 recommended).</dd>
    <dt><b>Data:</b></dt>
    <dd markdown="span">WARC files downloaded from the End of Term Web Archive[^data].</dd>
    <dt><b>External services:</b></dt>
    <dd>Data is downloaded from the End of Term Web Archive during the lesson.</dd>
    <dt><b>Testing information:</b></dt>
    <dd>Tested during peer review in July 2026.</dd>
  </dl>
</div>

{% include toc.html %}


## Lesson Overview

Sources from web archives are important for understanding the 1990s and subsequent decades. These sources are, however, difficult to access. This lesson introduces you to the software SolrWayback, which makes discovering sources in a web archive collection easier and more manageable. Imagine that you are researching a specific topic and want to incorporate sources from a web archive. SolrWayback provides search capabilities not found in other web archiving software. Searching a collection is the first step towards finding relevant sources.

By the end of this lesson, you will be able to:

* Set up SolrWayback on your local computer
* Load sources from the archived web into your SolrWayback instance
* Query, explore, and visualise archived web material using SolrWayback’s search and visualisation tools

### Technical Prerequisites

This lesson requires at least 4GB of RAM and approximately 2GB of free disk space.

The lesson also requires a valid Java installation of at least version 11. Java 17 is preferred. Mac users can install Java 17 using their preferred method; [Homebrew](https://formulae.brew.sh/formula/openjdk@17) is recommended, as it provides a simple way of installing Java on macOS. Windows users, please follow the installation guide provided by [Oracle](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html). The SolrWayback bundle used in this lesson does not run on Java versions older than 11.

The bundle also requires `JAVA_HOME`, an environment variable that tells applications where Java is installed, to be set correctly. On most Mac installations this happens automatically, while Windows users need to set it manually, which can be done by following this [guide](https://perma.cc/EY27-4LJU).

Administrative access is required to run the startup commands on Windows.

Finally, while beginner-friendly guidance will be provided, a basic familiarity with the command line will be helpful to follow this lesson. You can refer to the _Programming Historian_ lessons on the [Bash Command Line](/en/lessons/intro-to-bash) for Mac and Linux users and [PowerShell](/en/lessons/intro-to-powershell) for Windows users.

### Lesson Structure

The lesson is divided into six sections: 

1. Web archives and SolrWayback
2. Downloading the software
3. Starting up the software
4. Acquiring WARC files
5. Indexing
6. Querying and Visualising

The archived web offers enormous potential as a source of research data, but accessing and using these sources can be challenging. The first section of this lesson outlines some of the challenges of working with the archived web. It then explores how a tool such as SolrWayback can help historians and other humanities scholars use the archived web as source material.

The next four sections cover installing and launching the software, and loading data into it. The final section explores how the archived web can be investigated using SolrWayback[^software], including its built-in visualisation tools. The lesson uses archived websites from the End of Term Web Archive, which preserves U.S. government websites at the end of presidential administrations. It uses a subset of the full collection as its main example dataset, as the complete collection contains more than 15 TB of data. Throughout the lesson, you will explore this subset of the archive through research questions relating to U.S. politicians’ views on immigration following the 2008 presidential election.

## Web Archives and SolrWayback

The World Wide Web has existed for more than 30 years, and during this period it has radically transformed how people communicate and interact with each other.

The live web, however, is ephemeral, as web content is continually changed or removed, meaning that earlier versions are often no longer available. Much of the material that has appeared on the web is preserved by web archiving institutions. The archived web is an exceptionally rich primary source for investigating histories of the 1990s and 2000s, but historians have been reluctant to engage with this material.[^1] This lesson will introduce you to working with material from the archived web on your personal computer.

When institutions such as the Internet Archive (IA), the Royal Danish Library (RDL) or the Bibliothèque nationale de France (BnF) archive the internet, they store the data in [WARC files](https://perma.cc/SJ9Y-VSWP). WARC files can be daunting to work with if you are unfamiliar with them, due to their technical nature and archival structure.[^2] Their primary objective is to ensure that the archived web can be saved for posterity and therefore prioritise effective long-term preservation above usability. This lesson teaches a method to unlock the potential of WARC files as a source for research. To do this, the lesson introduces the open-source software SolrWayback.

[SolrWayback](https://doi.org/10.5281/zenodo.18314399) is an open-source search and discovery tool developed primarily by the Royal Danish Library and designed to make archived web content searchable and viewable in a single solution. Other tools for playback do exist, such as [pywb](https://perma.cc/3KW9-9YFX). However, no other tool currently provides the search and discovery possibilities that SolrWayback does. Through this software, you can search for individual words and phrases across your collection. You can also use it to identify the parts of a collection most relevant to your research. The software provides multiple ways to export subsets of the data for further analysis.[^3]

## Software Download

To get started with SolrWayback, first download the software from the SolrWayback GitHub page. The software can be installed in several ways, but this lesson uses the bundle release, which is the most common installation method. To get started, navigate to the [release page](https://github.com/netarchivesuite/solrwayback/releases) of SolrWayback and download version 5.5.0 (this was the newest version when this lesson was written).

Once you've downloaded the correct version, unzip the file where you want it on your computer. The unzipped directory will have the name: `solrwayback_package_5.5.0`. Inside the directory, a folder named `properties` exists. Please copy the two files from inside this folder to your home directory. On a Mac this directory is `/Users/yourUsername`; on Linux it is `/home/yourUsername`; and on Windows it is located at `C:\Users\yourUsername\`. You are now ready to start SolrWayback. The next sections of this lesson are operating-system dependent, so they will contain separate sections for Linux/Mac and Windows, respectively.

## Start Up

With the bundle downloaded and the properties files copied to your home directory, you are ready to start the software. To do this, enter two commands in a terminal. Follow the instructions below for your operating system.

The two commands start the two parts of the application. The first command starts the web server that is included in the application. The second command starts the search engine in the application.

First, you need to navigate to the SolrWayback bundle that you downloaded in the previous step in your command line interface (CLI). On a Mac, locate `solrwayback_package_5.5.0` in Finder, right-click the folder, and select *New Terminal at Folder* from the menu. On Windows 11, the same behaviour can be achieved by opening the `solrwayback_package_5.5.0` directory in File Explorer and then right clicking somewhere in the directory. Here, you should see an *Open in Terminal* option. 

With a CLI opened and located in the correct location, you are now ready to start the application. The commands vary a little depending on your operating system. Please follow the part applicable to your system below. 

### Linux/Mac

To start the two parts of the application on Linux or Mac you need to run the following two commands:

To start the interface, type the following into your terminal: `./tomcat-9/bin/startup.sh`

To start the search engine in the application, type this command into your terminal: `./solr-9/bin/solr start -c`

There are also commands for closing both parts of the system: `./tomcat-9/bin/shutdown.sh` and `./solr-9/bin/solr stop` respectively. If you restart your computer or run any of the shutdown commands, you will need to run the start up commands again.

### Windows

To start the two parts of the application on Windows, you need to navigate to two different directories inside the current directory and run the following commands:

To start the interface, navigate to `tomcat-9\bin\` by typing `cd .\tomcat-9\bin`. From here, you can start the first part of the application by typing `startup.bat` and pressing Enter. This might open another CLI. It is important that you let this window stay open.

To start the search engine in the application, you need to navigate back to the outer level of the bundle directory. To do this, type `cd ../..` when you are inside the `tomcat-9\bin` directory. This command moves you up two levels, and from there you can now move into the `solr-9\bin\` directory by typing `cd solr-9\bin\`. From here, you can type `solr.cmd start -c` to start the search engine of the application.

There are also commands for closing both parts of the system: `shutdown.bat` and `solr.cmd stop` when you are located in their respective directories. If you restart your computer or run any of the shutdown commands, you will need to run the start up commands again.

Now you have SolrWayback running. To verify that it runs, you can access the application in your web browser by entering the URL: `http://localhost:8080/solrwayback/`. When accessing the application by URL, it is important to remember to type in the full address. Here you should see the front page of the application, which looks like this:

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-01.png" alt="Screenshot of the SolrWayback front page showing the search bar, toggle buttons, and empty results area" caption="Figure 1. SolrWayback front page" %}

You have now started the application successfully and are ready to acquire the WARC files used in this lesson from the End of Term Web Archive and make them searchable in the system.

## Acquiring WARC Files

In this lesson, you will work with WARC files from the End of Term Web Archive (EOTWA)[^data]. This web archive collection originates from a collaborative initiative between the Library of Congress, the Internet Archive, the University of North Texas, the California Digital Library, and the U.S. Government Printing Office.

The collection preserves U.S. government websites at the end of presidential administrations.[^4] The EOTWA has done this systematically since 2008, with its collections growing exponentially with each election.

<div class="table-wrapper" markdown="block">

| Dataset                | Compressed Size of all WARCs |
| ---------------------- | ---------------------------- |
| EOT-2004               | 6.42 TB
| EOT-2008               | 15.32 TB                     |
| EOT-2012               | 41.42 TB                     |
| EOT-2016               | 284 TB                       |
| EOT-2020               | 266.04 TB                    |
| EOT-2024               | 2.29 PB                      |

</div>


Extracting WARC files from this archive is challenging because the documentation is highly technical. In this lesson, you will download six WARC files from the EOT-2008 collection to use as your dataset.

Together, these six WARC files total less than 1 GB, representing only a fraction of the full 2008 collection. The files have been randomly selected from the EOT-2008 collection and are available to download at the following links:

- Sample WARC file 1: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060129-00186-dp01.cdlib.org.warc.gz>
- Sample WARC file 2: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060157-00299-dp01.cdlib.org.warc.gz>
- Sample WARC file 3: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060327-01089-dp01.cdlib.org.warc.gz>
- Sample WARC file 4: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060354-00090-dp01.cdlib.org.warc.gz>
- Sample WARC file 5: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060400-01090-dp01.cdlib.org.warc.gz>
- Sample WARC file 6: <https://eotarchive.s3.amazonaws.com/crawl-data/EOT-2008/segments/CDL-004/warc/CDL-20090514060442-00040-dp01.cdlib.org.warc.gz>

For now, save these files in their own directory or leave them in your Downloads folder. You need to be able to find them again in the following section, which covers indexing. It is possible to complete the lesson using fewer WARC files, but keep in mind that the lesson uses all six files. If you choose to use fewer files, the data available to you will not be the same as the examples in this lesson. This means that you might not get the same results when following the lesson.

## Indexing

<div class="alert alert-warning">
Before you start the indexing process, please make sure that you are using a compatible Java version. Java 17 is preferred, but versions 21 and 23 also work. This can be checked by executing the command <code>java -version</code> in your terminal.
</div>

SolrWayback uses a search engine named [Solr](https://perma.cc/D27F-A8EA). To make your WARC files available for querying in SolrWayback, you need to index them in Solr. This process is dependent on your operating system, just like the start-up above. 

The first thing you need to do is move the WARC files you downloaded previously to their permanent location. For this lesson, please move them into the directory `indexing/warcs1` inside the `solrwayback_package_5.5.0` directory. Once indexed, WARC files cannot be moved without breaking playback. If you move them, you will need to rebuild the index. After moving the files to their intended location, run the following commands in your command-line interface (CLI), such as Terminal or PowerShell.

If you encounter errors during indexing and want to run the process again, please delete the log files from `solrwayback_package_5.5.0/indexing/status` before following the indexing guide for your operating system again. If your terminal is closed before indexing is complete, you may need to reindex the collection to see all the webpages in SolrWayback.

### Linux/Mac

To index your WARC files from the directory `solrwayback_package_5.5.0/indexing/warcs1` move to the directory `indexing` by running the following command in your terminal: `cd ./indexing`. Afterwards, run the command: `THREADS=2 ./warc-indexer.sh warcs1/*`. This will start the indexing process.

### Windows

To index your WARC files from the directory `solrwayback_package_5.5.0/indexing/warcs1` move to the directory `indexing` by running the following command in your terminal: `cd ./indexing`, then run the following bat-file in your terminal: `batch_warcs1_folder.bat`. This will start the indexing process.

<div class="alert alert-warning">
On Windows it is very important that you follow the directions above explicitly and move into the directory before you run the <code>.bat</code>-file.
</div>

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-02.png" alt="Terminal window on a Mac displaying scrolling output produced during WARC file indexing" caption="Figure 2. Terminal output when indexing on a Mac" %}

This indexes all documents in the `warcs1` folder. Your terminal will display output showing indexing progress. This is expected.

<div class="alert alert-warning">
Indexing is the heaviest part of setting up the application and can take up to 10 to 15 minutes on consumer hardware. When the indexing has finished, your terminal will return to an interactive state, represented by a prompt such as <code>$</code>, and now you should be able to see the indexed documents in the SolrWayback web interface.
</div>

To confirm that the documents have been indexed, you can go to the application at the URL: `http://localhost:8080/solrwayback/` and type `*:*` in the search box. This is a wildcard query that fetches all documents available in the application. This should return 6,025 results.

You have now indexed your WARC files into SolrWayback and can begin exploring their contents. To add more WARC files after finishing this lesson, place them in the `warcs1` or `warcs2` folder and re-run the indexing command.

## Querying, Navigating, and Visualising

You are now ready to start exploring your collection and discover sources that could be used to answer research questions related to politicians' views on immigration using the End of Term collection from 2008.

To analyse politicians' views on immigration, a starting point could be a simple search query for the word `immigration`. In your small subset of the overall collection, this query provides you with 233 results. If you click the top result coming from the URL `http://localhost:8080/solrwayback/services/web/20090514060646/http://bilirakis.house.gov/index.php?option=com_content&task=view&id=193&Itemid=132`, you are presented with a replayed version of the archived webpage.

This webpage was harvested from Congressman Bilirakis' website on 14 May 2009. When you first view the archived page, it appears visually incomplete. To understand why, consider how the web, and by extension the archived web, is structured. The web is inherently fragmented, meaning that when you view a website, the text could be stored on one server and an image on another.[^5] 

This fragmentation of source material also means that you cannot expect sources to be shown in a complete state in the lesson collection that you are working with here. Parts of the resources that are used to construct the webpage simply aren't available in the small subset of archived material used in this lesson. The replay would almost certainly be more complete with a larger portion of the EOTWA collection.  

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-03.png" alt="Archived playback of the Bilirakis congressional website from 2009 rendered with missing images and broken layout due to incomplete archiving" caption="Figure 3. Playback of Bilirakis website from 2009" %}

To get an overview of how an individual site has been archived, SolrWayback provides a small but useful toolbar when an archived site is shown. By opening the toolbar in the top left corner and then clicking the button `View page resources`, you can get information on how the individual resources from the currently shown page have been archived. This explains why the replayed site shows mostly links and text. 

The resource overview below shows that sixteen resources that were part of the live webpage are missing from your archived version. If you were working with the complete EOTWA collection, the replay would likely be more complete, as the missing resources are most likely stored in other WARC files available from the End of Term Web Archive.

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-04.png" alt="SolrWayback page resource overview panel listing sixteen resources from the Bilirakis website that were not captured in the archive" caption="Figure 4. Missing resources from Bilirakis website" %}

### Querying

The search field in SolrWayback supports a multitude of complex search functionalities. They can, however, be hard to navigate when using the software for the first time. The search box supports the standard query types found in any information retrieval system or library database. 

This includes traditional use of [Boolean operators](https://perma.cc/LC8B-CLPH) such as AND, OR, and NOT. They must be entered in uppercase or else the search technology understands them as search terms instead of Boolean operators. An overview of advanced search terms can be found in the table, drawing on examples relevant for the research question related to immigration in this lesson: 

<div class="table-wrapper" markdown="block">

| Feature | Example Query | Result Count | Notes |
|---------|---------------|--------------|-------|
| Boolean **OR** | `immigration OR immigrant` | 341 | Uppercase operators required; broadens results compared to `immigration` (233). |
| Boolean **AND** | `immigration AND mexican` | 4 | Narrows results; words must appear in the same document. |
| Boolean grouping (AND/OR) | `immigration OR (mexican AND immigrant)` | N/A | Use parentheses to group terms. |
| Wildcard `*` | `immigra*` | 349 | Matches any word beginning with *immigra* (e.g., immigrant, immigration). |
| Wildcard `?` | `Analy?e` | 112 | Replaces a single character; captures American/British spellings (analyse/analyze). |
| Phrase search (quotes) | `"mexican immigrant"` | N/A | Requires the words to appear adjacent; differs from `mexican AND immigrant` (which only requires co‑occurrence in a document). |

</div>

The searching strategies above are commonly available in all sorts of information retrieval systems and they provide a basis for constructing complex queries. SolrWayback also provides searching capabilities that are tailored specifically to searching archived web material. 

The [warc-indexer](https://doi.org/10.5281/zenodo.18183416) parsed and analysed content and metadata for each document during the indexing step above. In practice, this means much of the metadata is searchable in specific *fields*. A specific field can contain one type of content and only that type. 

For instance, all documents have the field `content_length` which contains a number representing how much content is available in the given document. A long text document would have a high number in this field, whereas a short status update or an almost empty website would have a much lower number in this field. 

Searchable fields can be inputted as a query following the syntax: `fieldname:value`. To find documents with a content length of exactly 500, use: `content_length:500`. In your collection this returns zero results. This is due to the fact that content lengths are often hard to specify directly. 

Luckily SolrWayback supports *range queries*. This is a type of query that specifies an interval or limit on the number in a field. A range query follows the syntax `fieldname:[value TO value]`. To query for web pages with a content length between 1,000 and 5,000, use: `content_length:[1000 TO 5000]`, which returns 620 results. The range query syntax can also be used to define either an upper or lower limit. To do so, an asterisk takes the place of the open end of the range query. To query for documents with a content length of less than 1,000, use `content_length:[* TO 1000]`; for documents with a content length above 5,000, use `content_length:[5000 TO *]`.

The section above uses the field `content_length` as the primary example of how to query with a field. SolrWayback contains multiple such fields. The quickest way to view them is to run a wildcard query (`*:*`) and then click the `View data fields` button shown below:

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-05.png" alt="Close-up of the View data fields button located below an entry in the SolrWayback search results list" caption="Figure 5. Where to find data fields" %}

When you click this button, a list of available fields appears. Here you see fields such as `content`, `content_type`, `crawl_date`, `elements_used`, `links` and many more. Most of these fields can be used in queries just as the `content_length` above. These fields can be used in multiple ways to construct very niche searches. For now, it is enough to know where to find them for future reference.

#### Grouped Search and URL Search

You have now learned the basics of how the search field functions. As you will see throughout the rest of this lesson, SolrWayback contains many ways to navigate the archived web as a source. Right below the search bar, two important toggle buttons are available. The two toggles presented here are `Grouped search` and `URL Search`. 

Throughout this lesson, you are working with a small subset of a larger collection. When working with the archived web, you will often sift through millions of documents, including multiple copies of identical documents, as archiving technologies capture URLs even when an identical copy of the source already exists in the collection. 

The `Grouped Search` functionality in SolrWayback collapses results with the same URL into a single result when ticked. This can be very useful when exploring collections containing a larger number of sources. 

The `URL Search` button provides another useful function. It is particularly helpful in a common situation: when you have a collection of material and want to find a specific webpage at a particular URL.

For example, in this small collection you’re working with, you might want to find the webpage of Congresswoman Virginia Foxx and you know that her web page was archived from the following URL: `http://foxx.house.gov/index.cfm?sectionid=102&sectiontree=&pageNum=51`. 

If you copy this URL directly into the search field and try to search for it, no results will appear. If, however, you tick the `URL Search` button and rerun your search, you will find a result. Why is this so, you may ask? URLs often contain special characters such as '&' and '#'. When you ticked the `URL Search` box, you instructed the software to handle these characters directly as part of the URL and therefore you get a valid result in this case. 

Keeping both of these buttons in mind will help you retrieve the results you are actually looking for as you work your way through a collection of material from the archived web.

#### Relationship Between Search and Facets

Until now, the lesson has been focused on how to search through the search bar. Another step in the search process is to apply facets to filter out unwanted material.

Run a new `*:*` query and then have a look at the resulting page. Here you get some useful information on the left of the screen. These are facets that give you an overview of content in your collection and they can tailor your search. When a facet is clicked, it will be applied to your query and only documents with that value in the faceted field will be included in the result. 

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-06.png" alt="Left-hand facet panel in SolrWayback showing filter options for content type, domain, and crawl year" caption="Figure 6. SolrWayback facets" %}

Facets can also be used to get an overview of how the material in the collection is distributed across different domains, content types, or crawl years, amongst others. One important thing to mention in relation to facets is the relationship between entries in the search bar and the application of facets.

Apply facets last, because changing the search box input resets the query and removes all applied facets. You have now learned how to search through the search box and make use of the facets for filtering a search result.

### Navigation

Moving from search to reading and navigation of archived webpages can seem simple at first but there are some aspects of navigation that need to be addressed. Any result from a search can be clicked and will then open a playback version of the archived webpage in a new browser window. 

When reading an archived webpage, keep the web's inherent media format in mind. Material from the archived web is sometimes referred to as reborn digital material to emphasise that the archived version may differ from the original live version (or born digital version) as a result of the processes of collection and preservation.[^6] 

The archived web (and the live web) is inherently fragmented. This fragmentation is important when investigating an archived webpage, as the page you are viewing is likely constructed from multiple resources, such as text, images and files. The resources making up a replayed page may have been harvested at different times and stitched together to appear as a coherent source.[^7] This is not a limitation specific to SolrWayback, but a general feature of systems that reconstruct and replay archived web pages. 

The archived website can be navigated in the same manner as a live website. Live and archived versions of web material are strongly dependent on hyperlinks for navigation.[^8] 

Navigating the live web, however, differs in an important way from navigating archived links. In a web archive, clicking a link in an open document can shift the temporal context. These shifts are rarely made visible to users. Because browsing the live web is second nature, you likely click through multiple links each day without thinking about it. Clicking a link in SolrWayback’s playback view works in the same way, but you need to be aware that the temporal context may change without your knowledge. To illustrate this behaviour, consider the following example:

Imagine that you are interested in Congressman Gus Bilirakis’s website because it explicitly states his position on immigration. The website was archived on 14 May 2009. In the complete archive, multiple copies of its homepage would probably exist. When researching the webpage, you might click on links such as ‘Newsroom’ or ‘Issues’. The playback software would then redirect you to an archived version of the linked page with a harvest time closest to that of the current page, but it’s important to keep in mind that the linked page may have been harvested at a very different time from the initial webpage. 

This behaviour is difficult to demonstrate using your small subset of the EOTWA collection, as you have limited access to archived versions of linked pages. Let’s use the Bilirakis website to explore what would happen if you were interested in the congressman’s views on education. You might have developed a theory about a connection between elected members of Congress’s views on immigration and education. You would therefore be interested in following the link to his webpage on education.

When you click this link, you would be taken to an archived version of his webpage on education. However, you might also have unknowingly shifted between time periods. You started on a page archived on 14 May 2009, but the link you followed might lead to a version from an entirely different year. In effect, you could have travelled through time without realising it. The linked page might not have been archived on 14 May 2009, or even during 2009 at all.

If this is the case and the archive has a version of the requested page from 2008, 2010 or 2015, the playback engine in the software would show the version of the page that is closest in time. But it would not tell you that your temporal context has shifted. 

In SolrWayback and other Wayback-based web archives, such as the Internet Archive, you can, however, always check the harvest date and time by reading the archival URL. Return to the Bilirakis front page in your SolrWayback collection which should be available at the following URL: `http://localhost:8080/solrwayback/services/web/20090514061634/http://bilirakis.house.gov/index.php?option=com_search&searchword=index.php?option=com_search&searchword=The%20Congenital%20Heart%20Futures%20Act&submit=Search&searchphrase=any&ordering=newest`. 

The `/web/20090514061634` part of the URL would also be present if you had accessed the source in the Internet Archive or any other Wayback-based web archive. The 14-digit number is a timestamp in the format YYYYMMDDHHMMSS. When you click a link in SolrWayback, this date changes to the version closest in time to the page you came from. In SolrWayback, harvest date information can also be read in the toolbar accessible in the top left corner of the playback view. 

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-07.png" alt="Archived webpage playback in SolrWayback with an arrow indicating the toolbar toggle icon in the top left corner" caption="Figure 7. Toolbar location" %}

The toolbar provides a human-readable version of the harvest date and a quick overview of how much material is available on the given page. The time of collection can also be read either directly from the URL or in the toolbar.

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-08.png" alt="Expanded SolrWayback playback toolbar showing the human-readable harvest date and a summary count of available page resources" caption="Figure 8. Toolbar content" %}

Remember that this timestamp changes when you click a link, because each source was collected individually. This resembles traditional library frameworks, just as the searching capabilities above did.[^9]

When working with vast amounts of sources, which is often the case when working with the archived web, it is important to document your methodology and how you found the sources in the first place. This is true for all types of research, but researchers often forget to describe this important methodological part of doing research with born digital or reborn digital sources.[^10] 

SolrWayback includes a navigation tracking feature that records your actions as you use the software. This navigation history can then be downloaded and used to support a methodological argument, provide transparency about source discovery, or keep a personal record of the sources you have already investigated.[^11] The Navigation History button is available below the search box on the front page of the application; clicking it downloads a JSON file with your history.  

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-09.png" alt="The Navigation History download button located below the search box on the SolrWayback front page" caption="Figure 9. Button for downloading navigation history" %}

### Tools for Visualisation

Collections of archived web material are often extremely large. Access to web archive collections should include tools that help researchers navigate large volumes of material.[^12] SolrWayback provides built-in tools for distant reading of archived web material. These tools can be found in the toolbox highlighted below.

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-10.png" alt="The toolbox icon button highlighted below the SolrWayback search bar" caption="Figure 10. Button for opening the toolbox" %}

The following section provides a brief overview of how these tools can be used to explore your collection and discover sources that may be relevant to the initial research question of this lesson. To make sure you can follow along, please run a query for everything: `*:*`. Then click the toolbox icon, and the following page will appear:

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-11.png" alt="SolrWayback toolbox panel listing five tools: Wordcloud, Link Graph, Domain stats, Link graph Gephi export, and Ngram Netarchive, each with an input field" caption="Figure 11. View of the SolrWayback toolbox" %}

The toolbox currently contains five different tools:

- Wordcloud
- Link Graph
- Domain stats
- Link graph Gephi export
- Ngram Netarchive

These visualisation tools allow you to explore material grouped by domain. A domain is the core identifying part of a web address. Many individual web pages can belong to the same domain; for example, `nasa.gov` is the domain for pages such as `https://www.nasa.gov/` and `https://www.nasa.gov/missions/`. All input boxes contain `kb.dk` as the default example domain. In the steps below, you will need to change this to a domain that is represented in your small collection, for example `house.gov`.

The `wordcloud` tool generates domain-wide wordclouds. These wordclouds can provide an overview of which words are most frequently used across archived pages from a specific domain. To see an example of how this works and how this could help you gain an overview of websites associated with the U.S. Congress, enter `house.gov` in the field to the left and click `Create wordcloud`. 

This generates a wordcloud of the most frequently used terms across pages from the `house.gov` domain in your collection. You could use this, for example, to explore whether words such as `immigration` appear frequently across the `house.gov` domain.

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-12.png" alt="Word cloud visualisation showing the most frequently occurring terms across the house.gov domain, with larger words indicating higher frequency" caption="Figure 12. Example wordcloud of house.gov" %}

The next tool, the `Link Graph` tool, is central if you want to understand or investigate the linked nature of the web. Network analysis can be used for exploring how parts of the collection refer to other parts. It is not, however, as accurate as link analysis of the live web.[^13] Please click the `Link Graph` tool at the top of the toolbox and then input `house.gov` into the input field. Make sure that link direction is set to outgoing before you click generate. 

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-13.png" alt="Network graph showing outgoing links from house.gov to other domains, with nodes representing domains and edges representing hyperlinks" caption="Figure 13. Example linkgraph of house.gov" %}

What you see here are the domains that are linked to from webpages on `house.gov`.You can also produce a graph of incoming links. This is often a more complex task, but SolrWayback makes it easier by using information already available in its index. To generate the graph, select the *ingoing* radio button and click *generate* again. However, for `house.gov` in your collection, this produces a meaningless graph with no edges. 

If you change the domain from `house.gov` to `wikipedia.org` you can get a feel of how a graph of ingoing links looks. This link graph tool provides an accessible entrypoint to getting started with link analysis of archived web material. 

For more complex link analysis, the `Link graph Gephi export` tool can export data in a format compatible with the network analysis software Gephi. For an introduction to network analysis, see [Exploring and Analyzing Network Data with Python](/en/lessons/exploring-and-analyzing-network-data-with-python) by John Ladd et al.

Next in line is the `Domain stats` tool. This tool visualises statistics about a single domain at different levels of granularity. To get an understanding of how this tool works enter `house.gov` in the input box. The X-axis defaults to the years 1998 to 2027. This can be changed in the two timeframe boxes. The scale of the X-axis can also be customised down to daily intervals. 

When you click *generate*, a combined line chart appears. This combined chart visualises four distinct counts: number of pages, incoming links, average page size in characters, and size in kilobytes. You can hide individual lines by clicking their corresponding colours in the legend at the top of the visualisation. You can also render all four charts individually by clicking the `Show Individual Charts` button. 

The domain statistics can be used to investigate temporal changes in the archived material. Your subset from the total collection was collected on the same day in 2009 and therefore there are not enough datapoints to create a meaningful visualisation. An example of how the graph could look with more data from a different collection is shown here.

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-14.png" alt="Combined line chart from the domain stats tool showing four metrics over time: number of pages, ingoing links, average page size in characters, and size in kilobytes" caption="Figure 14. Example of visualising domain stats from a much bigger collection" %}

The last tool in the toolbox is the `Ngram Netarchive` tool. You can use this tool to visualise how frequently a term appears in the collection over time. Multiple terms can be shown on the same graph at once by searching for them individually. For instance, you can add terms such as `immigrant`, `immigration`, and `foreigner` to the visualisation and if you then had material from multiple years, the visualisation would represent how often the words were present in the collection. 

{% include figure.html filename="en-or-exploring-archived-web-solrwayback-15.png" alt="Ngram line chart showing the frequency of the search terms immigrant, immigration, and foreigner across the collection over time" caption="Figure 15. Example of an Ngram search for the words 'immigrant', 'immigration', and 'foreigner' across your collection" %}

This type of visualisation investigates trends in usage of different words. Collections from web archives are very strictly bound to the collecting practices of holding institutions such as the Internet Archive or the Royal Danish Library. This means that spikes in these visualisations need to be treated with care, as they could just as easily reflect changes in collecting practices rather than actual changes in the prevalence of the term.

The functionality of the toolbox can support you in initial distant readings of material in your collection. Overview tools, such as the ones introduced above, can be good entrypoints for getting to understand what is in a collection and explore which queries could be applied to find sources that are relevant for your research question. For further distant reading or quantitative approaches researchers often export data from SolrWayback.[^14] Data can be exported in many formats from the front page of the application.

## Conclusion: A New World of Source Material Emerges

This lesson has introduced SolrWayback, an application for exploring archived web material. You have been briefly introduced to the storage format WARC, which is a standard format across web archiving systems used to store archived web content. 

You’ve successfully installed SolrWayback on your local computer and downloaded and indexed a very small subset of material from the End of Term Web Archive, making it available for discovery in the software. The material used as an example in the lesson is freely accessible and a larger portion of the collection can be acquired from the EOTWA itself.

SolrWayback enables you to perform complex searches across archived web material without requiring you to know the precise URL of a page you want to find. By searching and navigating archived web sources in SolrWayback, you can take a problem-driven approach where research questions drive the exploration. This lesson has shown you how to construct complex queries, discover and navigate archived web material while remaining attentive to the temporal complexity of web archives. 

SolrWayback also includes tools for the initial distant reading of archived web collections. This toolbox can provide a starting point for further computational analysis. Some of these tools are particularly useful when working with larger collections containing material captured at different times, as they can help you investigate changes over time. With these methods in hand, you are prepared to begin exploring larger collections of archived web material.


## Endnotes
[^software]: Egense, T., Eskildsen, T., Lauridsen, J., O'Brien, B., Jackson, A., Bellony, L., Thøgersen, J., & Johnston, V. H. (2026). SolrWayback (Version 5.5.0) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.22768996](https://doi.org/10.5281/zenodo.22768996).

[^data]: Alam, S., & Phillips, M. E. (2026). End of term datasets. End of Term Web Archive. [https://eotarchive.org/data/](https://eotarchive.org/data/).

[^1]: Jane Winters, ‘Breaking in to the Mainstream: Demonstrating the Value of Internet (and Web) Histories’, *Internet Histories* 1 (2017): 173–79, [https://doi.org/10.1080/24701475.2017.1305713](https://doi.org/10.1080/24701475.2017.1305713).

[^2]: Emily Maemura, ‘All WARC and No Playback: The Materialities of Data-Centered Web Archives Research’, *Big Data & Society* 10, no. 1 (2023): 20539517231163172, [https://doi.org/10.1177/20539517231163172](https://doi.org/10.1177/20539517231163172); Nick Ruest et al., ‘Creating Order from the Mess: Web Archive Derivative Datasets and Notebooks’, *Archives and Records* 43, no. 3 (2022): 316–31, [https://doi.org/10.1080/23257962.2022.2100336](https://doi.org/10.1080/23257962.2022.2100336).

[^3]: Michael Kurzmeier, ‘Contextualizing and Unlocking Political Web Defacements for Research’, *Journal of Digital History*, no. preprint (2025).

[^4]: Tracey Seneca et al., ‘It Takes a Village to Save the Web’, *DttP: Documents to the People* 40, no. 1 (2012): 12–15.

[^5]: Niels Brügger, *The Archived Web: Doing History in the Digital Age* (The MIT Press, 2018).

[^6]: Brügger, *The Archived Web: Doing History in the Digital Age*, 22–23; Emily Maemura, ‘All WARC and No Playback: The Materialities of Data-Centered Web Archives Research’, 8.

[^7]: John Berlin et al., ‘To Re-Experience the Web: A Framework for the Transformation and Replay of Archived Web Pages’, *ACM Trans. Web* 17, no. 4 (2023): 28:1–28:49, [https://doi.org/10.1145/3589206](https://doi.org/10.1145/3589206).

[^8]: Niels Brügger, *The Archived Web: Doing History in the Digital Age*, 28–30.

[^9]: Kieran Hegarty, ‘The Invention of the Archived Web: Tracing the Influence of Library Frameworks on Web Archiving Infrastructure’, *Internet Histories* 6, no. 4 (2022): 432–51, [https://doi.org/10.1080/24701475.2022.2103988](https://doi.org/10.1080/24701475.2022.2103988), 447.

[^10]: Lara Putnam, ‘The Transnational and the Text-Searchable: Digitized Sources and the Shadows They Cast’, *The American Historical Review* (Oxford) 121, no. 2 (2016): 377–402, [https://doi.org/10.1093/ahr/121.2.377](https://doi.org/10.1093/ahr/121.2.377); Helle Strandgaard Jensen, ‘Digital Archival Literacy for (All) Historians’, *Media History* 27, no. 2 (2021), [https://doi.org/10.1080/13688804.2020.1779047](https://doi.org/10.1080/13688804.2020.1779047).

[^11]: Victor Harbo Johnston, ‘Introducing Reproducible Navigation of a Web Archive: SolrWayback Navigation Tracker’, *Computational Humanities Research*, 13 April 2026, 1–8, [https://doi.org/10.1017/chr.2026.10030](https://doi.org/10.1017/chr.2026.10030).

[^12]: Ruest et al., ‘Creating Order from the Mess’; Helen Hockx-Yu, ‘Access and Scholarly Use of Web Archives’, *Alexandria: The Journal of National and International Library and Information Issues* 25, no. 1–2 (2014): 113–27, [https://doi.org/10.7227/ALX.0023](https://doi.org/10.7227/ALX.0023); Mark Bell et al., ‘Chapter 2: Web Archives and the Problem of Access: Prototyping a Researcher Dashboard for the UK Government Web Archive’, in *Archives, Access and Artificial Intelligence: Working with Born-Digital and Digitized Archival Collections*, ed. Lise Jaillant (Bielefeld University Press, 2022), [https:///doi.org/10.1515/9783839455845-003](https:///doi.org/10.1515/9783839455845-003).

[^13]: Niels Brügger, ‘Historical Network Analysis of the Web’, *Social Science Computer Review* (Los Angeles, CA) 31, no. 3 (2013): 306–21, [https://doi.org/10.1177/0894439312454267](https://doi.org/10.1177/0894439312454267).

[^14]: Kurzmeier, ‘Contextualizing and Unlocking Political Web Defacements for Research’.
