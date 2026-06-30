Exporting content from the Research Database in BagIt format.

# Overview

The BagIt feature allows you to select one or more works from your repository using the [BagIt standard](https://www.rfc-editor.org/info/rfc8493/) to export content from your repository to any system that accepts bags.

* You can select and export works from the Works page in the administrator dashboard.
* You can search and manage bags from the Exports page in the dashboard.
* You can download a Bag using a download link that lets you copy the zipped bag to your local system or another system.

RDB Bags conform to the BagIt standard, and have the following RDB specific features:

* Each bag includes a metadata.csv file in its root directory that contains one row of metadata for each work included in the bag.
* The data directory contains a subdirectory for each included work. The directory is named using the work's ID in RDB - i.e. files for the work accessed via https://researchdatabase.minneapolisfed.org/concern/publications/2j62s5134 will be in the directory named data/2j62s5134 .
* Work IDs in bags are always stored in a canonical order so that we avoid inadvertently recreating bags with identical items. Items are listed in lexical order by ID; this matches the order folders will display under the data directory in each bag.
* The downloadable zip file uses the ID of the first work in the bag to generate unique names. If multiple bags include the same starting item (but other varying items), additional bags will have counter digits added to their filename before the file extension.

**NOTE:** The export and download functionality is restricted to administrators. This means the download link cannot be used directly by a third-party system, you will need to login as an administrator first and download the file locally.

## Getting Started

RDB provides two methods to export works in the repository to BagIt:

* **Single work export:** Creates a bag containing the files and metadata for a single Publication, Conference Proceeding, or Dataset.
    * a. Find the work in the Works page in the admin dashboard,
    * b. Click the Select button in the Actions column,
    * c. Click the Create BagIt Export link from the Select button in the Actions column.

      <img width="547" height="405" alt="image" src="https://github.com/user-attachments/assets/c1ba97f9-1bee-4e90-bafd-f1e93b205c0b" />

    * d. Your request will be submitted for background processing and you will be redirected to the Exports page where you can view the status of your request.
    * e. Once the background job is done and you click refresh on the page, you will have a link to download your new Bag:

      <img width="548" height="247" alt="image" src="https://github.com/user-attachments/assets/72c37f0a-7c97-47e1-a827-1985202c5752" />


* **Multiple work export:** Creates a bag containing multiple files and associated metadata for one or more works. The process is very similar to single work export, except that you can use the work selection checkboxes on the Works page to select more than one work at a time.
    * a. Open the Works page in the admin dashboard,
    * b. Use the Filter, Search, and Pagination options to show the work you want to export,
    * c. Click the Checkbox next to each of the work you want to include in your bag,
    * d. Click the Create BagIt Export button just above the list of works

      <img width="582" height="422" alt="image" src="https://github.com/user-attachments/assets/b900dcfb-6c3f-4e8f-955a-86e5cf2198e5" />

    * e. Your request will be submitted for background processing and you will be redirected to the Exports page where you can view the status of your request.
    * f. Once the background job is done and you refresh on the page, you will see a link to download the new Bag.

## Bag Structure
Bags conform to the BagIt standard; however, the standard is meant to be very flexible so there are still a number of choices unique to each local implementation. In particular, we have made the following decisions:
* Works are identified by their 9-character Repository ID
* There is a top-level tag-file named `metadata.csv` which contains a subset of metadata for each item in the bag.
* Files attached to each work are in a unique directory under the `data` directory.
    * Each work folder is named using the work's Repository ID
* The full metadata for each work is serialized to JSON and stored in a tag file in the `metadata` directory.
    * Each metadata file is named using the work's Repository ID
* Directory contents are not inherently ordered; file and subdirectory names are conventionally sorted lexically

**EXAMPLE**
For a bag containing IDs 9880vq965, bg257f046, and qj72p712h, the structure would look like this:

```
.
├── bag-info.txt
├── bagit.txt
├── data                            // One subdirectory for each work included in the bag
│   ├── 9880vq965                   // Directory name uses the Repository ID
│   │   └── AK-Page-4.pdf           // Exact binary copy of each file attached to the work
│   ├── bg257f046
│   │   └── Samvera_Camp_-_tent.png
│   └── qj72p712h
│       └── 2-C%C5%93urs-Recto.tiff
├── manifest-sha256.txt             // We use SHA-256 checksums
├── metadata                        // Metadata tag file directory  
│   ├── 9880vq965.json                  // One file for each work
│   ├── bg257f046.json                  // Name uses the repository ID
│   └── qj72p712h.json                  // All available metadata serialized to JSON
├── metadata.csv                    // Custom tag file with one row per work in bag, contains subset of common metadata
├── tagmanifest-md5.txt
└── tagmanifest-sha1.txt
```


## Additional Features

Export management
* Export Jobs can be sorted and filtered by any of the attributes displayed in the columns. Just click on the sorting arrow next to the attribute name.
* Items in a particular bag can be displayed by clicking on the item count or ⓘ (info) icon listed with each. This will cause a pop-up to display details about the Bag including the ID and title of each included work.
  
  <img width="706" height="446" alt="image" src="https://github.com/user-attachments/assets/7cf21820-e848-4213-8eff-c8f9a8780548" />

* You can search for bags with a specific work in them by pasting the work's ID in the search box on the Exports page.
* You cannot create a new bag with identical items as an existing bag. You must delete the existing bag first.
* If you make modifications to a work after it has been bagged, the bagged version will not be updated. If you want an updated bag, you will need to delete the original export and re-bag the updated work(s).
​