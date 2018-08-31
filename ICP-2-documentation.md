Team Details:

Name             :Aashish Thota
Class Id         :51
Partner Class Id: 58 

Objective:

The Aim of this Tutorial was to develop a single Web page to display the weather conditions for next 5 hours from the time of request where user gives state and city details.

Approach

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
 
Input

Parameters:                     
State Code/State Name -Missouri/MO(example)
City                  -Kansas City(example)            

Source Code

`
<!DOCTYPE html>
<html lang="en" ng-app="weatherapp">
<head>
    <meta t="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.4/angular.min.js" type="application/javascript"></script>
    <meta charset="UTF-8">
    <title>login</title>
    <style>
        .weatherModule {
            background: #f2f2f2;
            height: 150px;
            width: 250px;
            border: 1px dashed #ccc;
            padding: 1em;
        }
         .input
        {
            max-width: 800px;
            color: #555;
            font-size: 18px;
            margin: auto;
            padding: 10px;
             text-align: center;
        }
    </style>
    <script>
        var app = angular.module('weatherapp', []);
        app.controller('weatherController', function ($scope,$http) {
            $scope.show = function (city1, code1) {

                $http.get('https://api.wunderground.com/api/36b799dc821d5836/hourly/q/'+code1+'/'+city1+'.json').success(function(data) {

                   $scope.tempArr = data.hourly_forecast;

                })

            };
        });
    </script>
</head>

<body background="https://d2v9y0dukr6mq2.cloudfront.net/video/thumbnail/SZMXphYEipbdr8zi/beautiful-clouds-close-up-weather-background_skp3rq4r__F0000.png" >
<<h1 style="text-align: center; font-family: 'Droid Serif'"><strong>WEATHER DETAILS</strong></H1>
<div  ng-controller="weatherController">

    <div class="input">
        <label style="font-family: 'Comic Sans MS'">  CITY</label>: <input ng-model="city"></input>

        <label style="font-family: 'Comic Sans MS'">STATE CODE</label>: <input ng-model="code" ></input>
        <br/><br/>
        <button type="button" class="btn btn-dark" ng-click="show(city, code)" value="weather details">weather details</button>
        <br/><br/>
    </div>
    <div id="showWeather" >
        <table class="table" style="margin: auto; height:250px;width: 450px">
            <td ng-repeat="x in tempArr" ng-if="$index<5" style=" padding-left: 7.5px;
  padding-right: 7.5px;"><img src={{x.icon_url}}><br/><br/>{{x.temp.english}}<br/><br/>
                {{x.condition}}<br/><br/></td>
        </table>
    </div>
</div>

</body>
</html>
`

Output

It displays weather condition for next five hours.
