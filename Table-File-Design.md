# Table File Design

## Intro

Table File contains information about single table.

It's self-explained. That mean it includes all information required to analyze and extract data from a table.

The file is designed to be Copy-On-Write. So write does not block concurrent read.

## File Layout for COW

| MetaPage 0 | MetaPage 1 | Reserved Page | Data Page 0 | Data Page 1 | ... | Data Page N |
|------------|------------|---------------|-------------|-------------|-----|-------------|

- Meta Page (64KB)

There are two meta pages at the beginning of table file.
Fields are listed as below:

| field | size(B) | description |
|-------|---------|-------------|
|magic word|8|Magic word to identify the file format (should be sth like "DORA0000")|
|trx id|8|Transaction id to modify the file. Current root page of the file is the one which has larger transaction id.|
|freelist page|8|Freelist page id, 0 means freelist is embedded in current page.|
|schema page|8|Schema page id, 0 means schema is embedded in current page.|
|column index root page|8|Column index root page, 0 means column index root is embedded in current page.|
|statistics root page|8|Statistics root page, 0 means statistics root is embedded in current page.|
|reserved|16|Reserved bytes, all zeroes |
|free list data length|8|Total bytes of free list, only available if freelist page is 0.|
|free list data|variable length|Free list data |
|schema length|8|Total bytes of schema, only available if schema page is 0.|
|schema data|variable length|Schema data |
|column index data length|8|Total bytes of column index data, only available if column index root page is 0.|
|column index data|variable length|Column index data |
|statistics data length|8|Total bytes of statistics, only available if statistics root page is 0.|
|statistics data|8|Statistics data|
|Unused space|...|...|
|checksum|8|Checksum at end of the page, indicating all writes of last transaction are successfully applied to this file.|

- Reserved page(128KB)

Reserved for future usage.

- Data page(256KB)

Data page stores table data, index, or freelist/schema/column index/statistics that can not be stored in meta page.

Details about data page (todo)
