## Resources used to build this web scraper
* [Fireship web scraping guide](https://fireship.io/lessons/web-scraping-guide/)
* [Firebase docs](https://firebase.google.com/docs)

## Why a web scraper?
I made this web scraper to fetch the contents of a commit file, i could not find a way to get what i wanted with the Github api and knew that a web scraper could get me the data i needed.

## What are Firebase functions
Firebase is a cloud platform on which you can host microservices and do a lot more. But i only used the function hosting part. What this allows me to do is run backend code in response to events that are triggered in the frontend, only thing you need to do is send a HTTPS request to the Firebase function.

## The scraper

```javascript
exports.scraper = functions.https.onRequest( async (request, response) => {
	cors(request, response, async () => {
		const body = JSON.parse(request.body);

		const data = await scrapeMetatags(body);

		response.send(data)
	});
});
```
In the piece of code above you can see that i export the function with the name scraper and do a cors request to the location where my function is hosted. I then go and execute the scrapeMetatags function. The scrapeMetatags function gets a variable passed that contains the url to the page that needs to be scraped. I loop through the links that need to be scraped and send a fetch for each url, i then put the contents of the page into the html variable and parse it as a json object.

The page that i am requesting has a files object on it which contains the files of the commit. I loop through those files and based on what kind of file it is i either fetch the contents of the page are send back the url path to the edited file. 

```javascript
const scrapeMetatags = (text) => {
    const urls = Array.from( getUrls(text) );

    const requests = urls.map(async url => {

        const res = await fetch(url);

        const html = await res.text();

		const parsedJSON = JSON.parse(html)

		const files = parsedJSON.files.map(async (file) => {
			if(file.filename.includes('.js') || file.filename.includes('.css') || file.filename.includes('.scss') || file.filename.includes('.mjs') || file.filename.includes('.json') || file.filename.includes('md') || file.filename.includes('.yml')) {
				const res = await fetch(file.raw_url)

				const commitContents = await res.text()
				const commitContentssplit = commitContents.split(/\n/)

				return { filename: file.filename, filecontents: commitContentssplit, patch: file.patch }
			} else if(file.filename.includes('.svg')){
				return { filename: file.filename, commitFile: 'image', imagePath: file.raw_url}
			} else {
				return { filename: file.filename, commitFile: 'image', imagePath: file.raw_url }
			}
		})

        return Promise.all(files) 
    });

    return Promise.all(requests);

}
```