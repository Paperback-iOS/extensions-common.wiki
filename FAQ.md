## FAQ

In each of the source methods, I am returning a MangaID, and sometimes a ChapterID? What if I need two different MangaIDs for two different functions? 



Below is a flowchart on how data flows between methods within Paperback. It is possible to return different IDs as need be, as long as it's consistent.

***Case 1: The Manga is being selected from the 'Search' view***
![Case 1](https://i.ibb.co/nB7VKvV/Library.png)

***Case 2: The manga is being loaded from the library***
![Case 2](https://i.ibb.co/JrRJkNr/Library2.png)
