### Week 1:
I decided to choose for the 'healthy food checker' user story. I made this decision, because I think its very cool to make an application that allows users to scan a barcode
After deciding which user story I want to work with for the upcoming weeks, I decided to make a wireframe. I thought the wireframe would be helpful during writing code.

<img src="https://github.com/samclarkb/Food-app/blob/main/static/images/wireframe1.png" width="750">

### Week 2:
After a while I noticed that I struggled a lot with making the structure of the application. Because of that I decided to  make a mote detailed version of the wireframe from last week. Now I've also wrote down the HTML tag so the structure is more clear to me. This detailed version helped me a lot during programming the structure.

<img src="https://github.com/samclarkb/Food-app/blob/main/static/images/wireframe2.png" width="750">

### Week 3:
This week I was focussed on turning one Javascript file (sript.js) into modules. The goal of working with modules is a better overview and a more readable code. Now, I've devided one big javascript file into separate Javascript files. Every  separate Javascript file has a specific purpose. For instance, the Javascript file named *fetch.js* only contains a script that causes the fetch.

Structure of the modules:

<img src="https://github.com/samclarkb/Food-app/blob/main/static/images/modules.png" width="150">

I had a pretty big struggle with the application this week. Every time when the app Scanned a barcode the scan button would disappear. After a whole day of struggling I came to the following solution:

```JS 
let barcodeScanned = false

if (!barcodeScanned) {
	document
		.querySelector('main>div:nth-of-type(2)>div:nth-of-type(4)')
		.remove()
	barcodeScanned = true
}
```



### Week 4:

In the final week I made the third, and final, version of the activity diagram: 

<img src="https://github.com/samclarkb/Food-app/blob/main/static/images/activityDiagram.png" width="750">

On the last day I was busy with refactoring my code. I had put all the Html elements with div's, so i had to clean my code. The code was divided in three divs: title, camera + button section and the results page. Because of the title and the subtitle I replaced the first div with a header tag. I replaced the second div for a section and the third div for an article. While replacing the div's for semantic HTML elements, the app broke. When the app scanned a product the results weren't shown to the user. Fortunately, after a while I found the solution.


