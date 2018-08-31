**Team Details:**

**Name**             :Aashish Thota

**Class Id**         :51

**Partner Class Id** :58 

**Objective**

***

The Aim of this Tutorial was to develop a single Web page to display the weather conditions for next 5 hours from the time of request where user gives state and city details.


**Approach**

***

Technologies and Frameworks used: AngularJS(JavaScript Framework), HTML, CSS

1. Initially we developed a basic html page with two input text fields .
   * These text fields take in the values like state name or code and city name.
   * we also embedded a button. This button when clicked displays the weather details of the respective text field values.
2. Next we used AngularJS to embed functionality to button and display details. We first bound the text field values to 
   the variables by using ng-model or ng-bind. 
3. Now we create a controller which takes in values from model and get the weather details and posts it in view.
4. The controller is passed with $http parameter which provides service to read data from the server. now using this parameter we use a service called get where we get the details of weather conditions of the given state and city through an Api.
5. The result retrieved will be in .json format. We read the values from there.
6. After reading the values from the the Api we show them in the next div after the input fields.
7. I used table format to display the weather conditions. As we need to display only 5 hours details i used ng-repeat (AngularJS functionality) to iterate.

 
**Input**

***

**Parameters**:                     
State Code/State Name -Missouri/MO(example)

City                  -Kansas City(example)            



**Source Code**

***

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(14).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(15).png?raw=true)


**Output**

***


It displays weather condition for next five hours.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(13).png?raw=true)


**Reference**

***

[AngularJS](https://www.tutorialspoint.com/angularjs/angularjs_overview.htm)

[Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

[Weather API](https://api.wunderground.com)

Partners Reference Wiki:

https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-2_DOCUMENTATION