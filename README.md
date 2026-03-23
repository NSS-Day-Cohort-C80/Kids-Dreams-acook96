# Events and Debugging Assessment

Time to assess how well you have learned to use the debugging tools in Chrome Dev Tools, and writing click event listeners. This application is to show kids with illnesses and the memories the would like to make. Celebrities sign up to help kids make memories.

> 🧨 Make sure you answer the vocabulary and understanding questions at the end of this document before notifying your coaches that you are done with the project

## Event Listeners to Create

1. When the kid name is clicked, it should display their wish.
1. When the celebrity name is clicked, it should display their sport.
1. The pairings list should should contain the pairing in the following format.
    ```html
    {child name} will be making memories with {celebrity name}, a {celebrity sport} star, by {child wish}
    ```

Below is an animation showing how the application should look when complete and how the event listeners should work.

<img src="./images/debugging-events-assessment.gif" width="700px">

## Setup

Your instruction team will provide a link for you to create your assessment repository. Once your repo is created, clone it to your machine.

1. Make sure you are in your `workspace` directory.
1. `git clone {github repo SSH string}`.
1. `cd` into the directory it creates.
1. `code .` to open the project code.
1. Use the `serve` command to start the web server.
1. Open the URL provided in Chrome.

Make sure your Developer Tools are open at all times while working on this project. Use the messages provided in the Console to determine what code needs to be fixed or implemented, and use breakpoints in the Sources tab to step through your code as you debug.

## Vocabulary and Understanding

Before you click the "Complete Assessment" button on the Learning Platform, add your answers below each question and make a commit.

1. When a child is clicked on in the browser, which module contains the code that will execute on that event happening? Can you explain the algorithm of that logic?
   > The module containing the code that's executed is within the event listener in Kids.js. When an element is clicked, the browser runs the click event, which in this case compares the click target type with the logic inside the function, and then runs the specific instructions in the if statement.
2. In the **Pairings** module, why must the `findCelebrityMatch()` function be invoked inside the `for..of` loop that iterates the kids array?
   > Because the return value of findCelebrityMatch() (the objects in the array of celebrities matched with a child's id) is what gives the Pairings() function access to the properties of the matched celebrity.
3. In the **CelebrityList** module, can you describe how the name of the sport that the celebrity plays can be displayed in the window alert text?
   > When the html gets added to the DOM, it is added with the dataset containing information about the celebrity, including the sport they play. The click event accesses that dataset, and uses it in a string interpolation inside the window.alert.
4. Can you describe, in detail, the algorithm that is in the `main` module?
   > The necessary functions that are responsible for rendering the html for their respective modules are imported. Then the #container id is selected and assigned to a variable. Afterwards the html is added and assigned using both direct input of html and string interpolation, and finally, the value of the mainContainer.innerHTML is set to the value of applicationHTML, which holds all of the html for the web page. This gets inserted into whatever tag has the #container id inside index.html.