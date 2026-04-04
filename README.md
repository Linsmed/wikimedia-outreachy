# wikimedia-outreachy
This is a a micro task for wikimedia as part of prerequisite for the selection of outreachy  May 2026 interns
## Overview

* This task involves working with a list of article data in JavaScript and transforming it into a readable format.

* Each article contains:

* page_id
* creation_date
t* itle

 The goal is to format this data into human-readable sentences and display the results on a web page.

 ##How It Works
1. Input Data
The data is stored as an array of objects, where each object represents an article:

```
{
  "page_id": 6682420,
  "creation_date": "2021-09-13",
  "title": "André Baniwa"
}
```

2. Date Conversion

I created a helper function called convertDate to transform the date from YYYY-MM-DD format into a more readable format.

```
const convertDate = (dateStr) => {
    const date = new Date(dateStr);
    return date.toLocaleDateString("en-US", {
        month: "long",
        day: "2-digit",
        year: "numeric",
    });
};

```
For example:

`2021-09-13 → September 13, 2021`

3. Transforming the Data

I used the .map() method to loop through each article and generate a formatted sentence:

```
const lines = data.map((article) => {
    return `Article "${article.title}" (Page ID ${article.page_id}) was created at ${convertDate(article.creation_date)}.`;
});
```
4. Displaying Results

The formatted sentences are joined into a single string and displayed on the page:

`document.getElementById("results").innerText = lines.join("\n");`

Output Example
```
Article "André Baniwa" (Page ID 6682420) was created at September 13, 2021.
Article "Benki Piyãko" (Page ID 4246775) was created at December 10, 2013.
```

## What I Learned

* While working on this task, I improved my understanding of how to manipulate and display data using JavaScript.

* One important thing I learned was how to use the .map() function to transform arrays. Instead of using a traditional loop, .map() made the code cleaner and easier to read by directly returning a new array of formatted strings.

* I also learned how to work with JavaScript’s Date object. Converting dates into a human-readable format using toLocaleDateString was particularly useful, and I now understand how to customize the output using different formatting options.

* Another concept I practiced was separating logic into functions. By creating the convertDate function, I avoided repeating code and made the program more organized and reusable.

* Additionally, I learned how to dynamically update content in an HTML page using document.getElementById. This helped me understand how JavaScript interacts with the DOM to display results.


## Challenges Faced

* One challenge I encountered was formatting the date correctly. At first, the date output was not in a readable format, but after exploring the toLocaleDateString method and its options, I was able to format it properly at last.

