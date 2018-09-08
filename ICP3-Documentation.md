**Team Details:**

**Name**: Aashish Thota

**Class ID**: 51

**Name**: Venkata Sai Teja

**Class ID**: 58

**Objective:**

***

The Aim of this ICP is to develop a web page where we can display calories and weight of the food that is given as input by the user and also be able to here the sound of the food item that we entered.

**Approach:**

***

Technologies and Frameworks used: AngularJS(JavaScript Framework), HTML, CSS

1. First we developed a simple html page where in we embedded a text field and a Button.
   *The input text takes in the value of food item for which we want to get the calorie details
   *Button is used to get the details of food items
2. We then used available API's for text to speech and to get calories details of the food item 
3. We used AngularJS to bind the variables to the paragraph where i displayed the details of food item 
4. We used $http service of AngularJS to request the server. In this application the server is the site where we got the 
API's from.
5. Now when the user types in the food item and click on the button the function assigned to the button gets called
6. Then we get the data from server and store it in data variable .
7. Now we mine for the elements we want to display from the data variable and then we assign them to variables and display them .
8. We also pass the value to watson API and we get to play the audio of the item we entered. 

**INPUT**

***

**Parameters**:

Food item ex:-chicken

**Output:**

***


![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(21).png?raw=true)

**Source Code:**

***


![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(22).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(23).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(24).png?raw=true)
 
**Reference:**

***


[AngularJS](https://www.tutorialspoint.com/angularjs/angularjs_overview.htm)

[Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

[API](https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=7d52b5fd-a33b-48ef-aa9c-2c813eed0085&password=qQx6vUxrAqNq)

**Partners Reference Link**:
https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-3_DOCUMENTATION