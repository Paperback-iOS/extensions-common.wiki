# This page is under construction
## Required Methods
### getMangaDetails
`async getMangaDetails(mangaId: string): Promise<Manga>`

A manga ID is defined by the source developer. However IDs are provided to Paperback in other functions, will be given to this function in the same format.

Given an ID, this async function should return a filled out Manga object.

Example Implementation:
```typescript
async getMangaDetails(mangaId: string): Promise<Manga> {

    // Create a request object which when executed, will yield a HTML page containing the data needed to fill out a Manga object
    const request = createRequestObject({
        url: `https://yourwebsite.com/manga/${mangaId}`,
        method: 'GET'
    })


    /*
    Execute the request, and retrieve the HTML page
    this.requestManager is provided to you by the parent class. Always use this to make requests.
    The second parameter is the number of retries the app is allowed to make, if the request fails the first time.
    */
    const data = await this.requestManager.schedule(request, 1)  

    // Prepare to parse the page using CheerioJS (Class object included by parent class)
    let $ = this.cheerio.load(data.data)

    // -- Parse all of the information here --
    // ALWAYS use the createManga({ }) wrapper when returning 
    return createManga({
        id: mangaId,
        titles: ... 
        // etc
    }) 
}
```

## Optional Methods