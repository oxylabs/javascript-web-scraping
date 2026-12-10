# JavaScript Web Scraping

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [What is JavaScript web scraping?](#what-is-javascript-web-scraping)
- [Required software](#required-software)
- [Set up Node.js project](#set-up-nodejs-project)
- [Installing Node.js packages](#installing-nodejs-packages)
- [JavaScript web scraping – a practical example](#javascript-web-scraping-a-practical-example)
- [Scraping the genre](#scraping-the-genre)
- [Scraping book listings](#scraping-book-listings)
- [Handling pagination](#handling-pagination)
- [Saving scraped data to CSV](#saving-scraped-data-to-csv)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is JavaScript web scraping?

JavaScript web scraping means collecting public page data from Node.js rather than from Python —
fetching the HTML with an HTTP client, querying it with a jQuery-like selector API, and writing the
result out. For a team that already runs Node, it keeps the scraper in one language and one
deployment.

This tutorial builds that scraper against a practice bookstore: project setup, selectors, a listing
page, pagination, and a CSV at the end. Axios does the fetching and Cheerio the parsing, which means
no browser is started — worth knowing, because a page that builds itself in the browser will come
back empty from this approach.

## Required software
There are only two pieces of software that will be needed:

1. Node.js (which comes with npm—the package manager for Node.js)
2. Any code editor

## Set up Node.js project
Before writing any code to web scrape using node.js, create a folder where JavaScript files will be stored. These files will contain all the code required for web scraping.

Once the folder is created, navigate to this folder and run the initialization command:

```bash
npm init -y
```

## Installing Node.js packages

```bash
npm install axios
```

```bash
npm install axios cheerio json2csv
```

## JavaScript web scraping – a practical example

One of the most common scenarios of web scraping with JavaScript is to scrape e-commerce stores. A good place to start is a fictional book store http://books.toscrape.com/. This site is very much like a real store, except that this is fictional and is made to learn web scraping.

### Creating selectors
The first step before beginning JavaScript web scraping is creating selectors. The purpose of selectors is to identify the specific element to be queried.

Begin by opening the URL http://books.toscrape.com/catalogue/category/books/mystery_3/index.html in Chrome or Firefox. Once the page loads, right-click on the title of the genre, Mystery, and select Inspect. This should open the Developer Tools with `<h1>Mystery</h1>` selected in the Elements tab.

![](https://images.prismic.io/oxylabs-sm/OWYyNGNmOWItMzBjYS00NjJjLWIyY2YtNDU1MGYyM2FjMjQz_copy-selector-for-web-scraping-with-node-js.jpg?auto=compress,format&rect=0,0,1222,720&w=1222&h=720&fm=webp&dpr=2&q=50)

The simplest way to create a selector is to right-click this `h1` tag in the Developer Tools, point to Copy, and then click Copy Selector. This will create a selector like this:

```css
#content_inner > article > div.row > div.col-sm-6.product_main > h1
```

This selector is valid and works well. The only problem is that this method creates a long selector. This makes it difficult to understand and maintain the code.

After spending some time with the page, it becomes clear that there is only one h1 tag on the page. This makes it very easy to create a very short selector:

```css
h1
```

## Scraping the genre
The first step is to define the constants that will hold a reference to Axios and Cheerio.

```javascript
const cheerio = require("cheerio");
const axios = require("axios");
```

The address of the page that is being scraped is saved in the variable URL for readability

```javascript
const url = "http://books.toscrape.com/catalogue/category/books/mystery_3/index.html";
```

Axios has a method `get()` that will send an HTTP GET request. Note that this is asynchronous method and thus needs await prefix:


```javascript
const response = await axios.get(url);
```

If there is a need to pass additional headers, for example, User-Agent, this can be sent as the second parameter:

```javascript
const response = await axios.get(url, {
      headers: 
      {
        "User-Agent": "custom-user-agent string",
      }
    });
```

This particular site does not need any special header, which makes it easier to learn.

Axios supports both the Promise pattern and the async-await pattern. This tutorial focuses on the async-await pattern. The response has a few attributes like headers, data, etc. The HTML that we want is in the data attribute. This HTML can be loaded into an object that can be queried, using cheerio.load() method.

```javascript
const $ = cheerio.load(response.data);
```

Cheerio’s `load()` method returns a reference to the document, which can be stored in a constant. This can have any name. To make our code look and feel more like jQuery web scraping code, a $ can be used instead of a name.

Finding this specific element within the document is as easy as writing . In this particular case, it would be .

The method `text()` will be used everywhere when writing web scraping code with JavaScript, as it can be used to get the text inside any element. This can be extracted and saved in a local variable.

```javascript
const genre = $("h1").text();
```

Finally, `console.log()` will simply print the variable value on the console.

```javascript
console.log(genre);
```

To handle errors, the code will be surrounded by a try-catch block. Note that it is a good practice to use console.error for errors and console.log for other messages.

Here is the complete code put together. Save it as genre.js in the folder created earlier, where the command npm init was run.

```javascript
const cheerio = require("cheerio");
const axios = require("axios");
const url = "http://books.toscrape.com/catalogue/category/books/mystery_3/index.html";

async function getGenre() {
  try {
    const response = await axios.get(url);
    const document = cheerio.load(response.data);
    const genre = document("h1").text();
    console.log(genre);
  } catch (error) {
    console.error(error);
  }
}
getGenre();
```

The final step to run this web scraping in JavaScript is to run it using Node.js. Open the terminal and run this command:

```javascript
node genre.js
```

The output of this code is going to be the genre name:

```javascript
Mystery
```

Congratulations! This was the first program that uses JavaScript and Node.js for web scraping. Time to do more complex things!

## Scraping book listings
Let’s try scraping listings. Here is the same page that has a book listing of the Mystery genre – http://books.toscrape.com/catalogue/category/books/mystery_3/index.html

First step is to analyze the page and understand the HTML structure. Load this page in Chrome, press F12, and examine the elements. 

Each book is wrapped in `<article>` tag. It means that all these books can be extracted and a loop can be run to extract individual book details. If the HTML is parsed with Cheerio, jQuery function `each()` can be used to run a loop. Let’s start with extracting title of all the books. Here is the code:

```javascript
const books = $("article"); //Selector to get all books
books.each(function () 
           { //running a loop
		title = $(this).find("h3 a").text(); //extracting book title
		console.log(title);//print the book title
			});
```

As it is evident from the above code that the extracted details need to be saved somewhere else inside the loop. The best idea would be to store these values in an array. In fact, other attributes of the books can be extracted and stored as a JSON in an array.

Here is the complete code. Create a new file, paste this code and save it as books.js in the same folder that where npm init was run:

```javascript
const cheerio = require("cheerio");
const axios = require("axios");
const mystery = "http://books.toscrape.com/catalogue/category/books/mystery_3/index.html";
const books_data = [];
async function getBooks(url) {
  try {
    const response = await axios.get(url);
    const $ = cheerio.load(response.data);
 
    const books = $("article");
    books.each(function () {
      title = $(this).find("h3 a").text();
      price = $(this).find(".price_color").text();
      stock = $(this).find(".availability").text().trim();
      books_data.push({ title, price, stock }); //store in array
    });
    console.log(books_data);//print the array
  } catch (err) {
    console.error(err);
  }
}
getBooks(mystery);
```

Run this file using Node.js from the terminal:

```bash
node books.js
```

This should print the array of books on the console. The only limitation of this JavaScript code is that it is scraping only one page. The next section will cover how pagination can be handled.

## Handling pagination 

The listings like this are usually spread over multiple pages. While every site may have its own way of paginating, the most common one is having a next button on every page. The exception is the last, which will not have a next page link.

The pagination logic for these situations is rather simple. Create a selector for the next page link. If the selector results in a value, take the href attribute value and call `getBooks` function with this new URL recursively.

Immediate after the `books.each()` loop, add these lines:

```javascript
if ($(".next a").length > 0) {
      next_page = baseUrl + $(".next a").attr("href"); //converting to absolute URL
      getBooks(next_page); //recursive call to the same function with new URL
}
```

Note that the href returned above is a relative URL. To convert it into an absolute URL, the simplest way is to concatenate a fixed part to it. This fixed part of the URL is stored in the baseUrl variable


```javascript
const baseUrl ="http://books.toscrape.com/catalogue/category/books/mystery_3/"
```

Once the scraper reaches the last page, the Next button will not be there and the recursive call will stop. At this point, the array will have book information from all the pages. The final step of web scraping with Node.js is to save the data.

## Saving scraped data to CSV
If web scraping with JavaScript is easy, saving data into a CSV file is even easier. It can be done using these two packages —fs and json2csv. The file system is represented by the package fs, which is in-built. json2csv would need to be installed using npm install json2csv command

```bash
npm install json2csv
```

after the installation, create a constant that will store this package’s Parser.

```javascript
const j2cp = require("json2csv").Parser;
```

The access to the file system is needed to write the file on disk. For this, initialize the `fs` package.

```javascript
const fs = require("fs");
```

Find the line in the code where an array with all the scraped is available, and then insert the following lines of code to create the CSV file.

```javascript
const parser = new j2cp();
const csv = parser.parse(books_data); // json to CSV in memory
fs.writeFileSync("./books.csv", csv); // CSV is now written to disk
```

Here is the complete script put together. This can be saved as a .js file in the node.js project folder. Once it is run using node command on terminal, data from all the pages will be available in books.csv file.

```javascript
const fs = require("fs");
const j2cp = require("json2csv").Parser;
const axios = require("axios");
const cheerio = require("cheerio");
 
const mystery = "http://books.toscrape.com/catalogue/category/books/mystery_3/index.html";
 
const books_data = [];
 
async function getBooks(url) {
  try {
    const response = await axios.get(url);
    const $ = cheerio.load(response.data);
 
    const books = $("article");
    books.each(function () {
      title = $(this).find("h3 a").text();
      price = $(this).find(".price_color").text();
      stock = $(this).find(".availability").text().trim();
      books_data.push({ title, price, stock });
    });
    // console.log(books_data);
    const baseUrl = "http://books.toscrape.com/catalogue/category/books/mystery_3/";
    if ($(".next a").length > 0) {
      next = baseUrl + $(".next a").attr("href");
      getBooks(next);
    } else {
      const parser = new j2cp();
      const csv = parser.parse(books_data);
      fs.writeFileSync("./books.csv", csv);
    }
  } catch (err) {
    console.error(err);
  }
}
 
getBooks(mystery);
```

Run this file using Node.js from the terminal:

```bash
node books.js
```

## Practical use cases

| Use case | What the Node stack gives you |
| --- | --- |
| Catalogue and listing data | Cheerio selectors over fetched HTML |
| Price and stock snapshots | One field per product, scheduled |
| Scraping inside an existing Node service | No second runtime or language |
| Paginated result sets | A loop over the page parameter, as shown above |
| Feeding a JSON API | Objects straight out of the parser, no conversion |
| Spreadsheet-ready exports | The CSV step at the end of this guide |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is JavaScript good for web scraping?

For static HTML, yes — Axios and Cheerio are quick to write and quick to run. For pages rendered in
the browser you need a headless browser or a rendering API instead.

### Cheerio or Puppeteer?

Cheerio parses HTML you already have; Puppeteer drives a real browser. Cheerio is far lighter, so
reach for Puppeteer only when the content is not in the fetched HTML.

### Why is my Cheerio selector returning nothing?

Most often the markup never contained it. Log the fetched HTML and search it before changing the
selector.

### How do I avoid hammering the target?

Space the requests out and stop on errors rather than retrying in a tight loop. Scheduling matters
more than concurrency for a scraper you want to keep running.

### Can I run this on a schedule?

Yes — cron, a CI schedule or any job runner. The script takes no arguments and writes a CSV, so it
drops into a scheduled job unchanged.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javascript-web-scraping&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
