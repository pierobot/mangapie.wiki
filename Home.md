Welcome to the mangapie wiki!

### Directory structure of libraries
Mangapie expects a directory structure to look like the following
- Manga1
  - A Name
  - Another Name
- Manga2
  - Yet Another Name
  - Strange, this name

If, for some very strange reason, your directory structure looks like
- Manga1
  - Name (Someone-Something)
  - [Someone] Name (Complete)

Then I advise you to create another directory with symbolic links to these.
```
mkdir Manga && cd Manga
ln -s "/path/to/manga/name" "SimpleNameHere"
```