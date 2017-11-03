### Directory structure of libraries
Mangapie expects a directory structure to look like the following
- Manga1-top-directory
  - A Name
  - Another Name
- Manga2-top-directory
  - Yet Another Name
  - Strange, this name

If, for some **very strange** reason, your directory structure looks like
- Manga1-top-directory
  - Name (Someone-Something)
  - [Someone] Name v01-25 (Complete)

Then I advise you to create another directory with symbolic links to these.  
I would also advise you to name them according to what MangaUpdates has them as.
```
mkdir Manga && cd Manga
ln -s "/path/to/manga/[Something] Name (Complete)" "Name"
```