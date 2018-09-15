**Team Details**

**Class ID**  :51
**Name** : Aashish Thota

**Class ID ** :58
**Name** : Venkata Sai Teja

**Objective**

***

The Aim of this tutorial is to develop a Android Application to prompt user for his credentials and then after logging in he should be able to translate text from one language to another language. And after the user is done with his translation he should be able to logout.

**Approach:**

***
We used Android Studio to develop android application.
1. Firstly we created a login design page in activity_main.xml page. The Main activity is our first page to launch when we run the application. Here we inserted two input fields for username and password,this can be done by drag and drop method. In the same way add button as well.

2. Now add functionality to the button . We can bind the button to the Onclick function. when the button is clicked the crendentials function gets executed and then it exaluates the if loop .If the username and password are true then the control is directed to translate activity. Else the fields are empted and the same login page gets displayed.

3. After translate acitivity gets displayed the user types in a word which he wants to get translated. Then clicks on translate button. When it gets clicked then the spinner is assigned to spinner object then the values stored in list are passed to ArrayAdapter Class. This class displays the Strings in the view that is in the Spinner. When the user Selects the language from list it is assigned to the variable "Selected" then from the Hash Map get the value for the key selected. The value is nothing but the language code.

4. The code and the typed in text is then passed to the api link. And the api is read using the OkHttpClient. The OkHttpClient creates the request queue and handles all the requests. The response is in JSON Format. The Json File is then parsed using JSONObject and JSONArray classes. 

5. After Parsing the Translated text is retrieved and then displayed it in the text view by using setTextView Method. 

6. Then user clicks the Logout button at it redirects back to the login page. It is done by using Intent class.

**INPUT** 

***
Username 
Password
Source Text
Destination Language
 
**OUTPUT:**

***

**Source Code:**

***
`protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_translate);


        language.put("English","en");language.put("Arabic","ar");language.put("Dutch","nl");language.put("Greek","el");language.put("Italian","it");
        language.put("Spanish","es");language.put("Chinese","zh");language.put("Marathi","mr");language.put("Punjabi","pa");language.put("Tamil","ta");
        language.put("Telugu","te");language.put("French","fr");language.put("Hindi","hi");language.put("Swedish","sv");language.put("Japanese","ja");
        List<String> options= new ArrayList<String>(language.keySet());
        Spinner spinner=(Spinner) findViewById(R.id.spinner);
        ArrayAdapter<String> languageadapter= new ArrayAdapter<String>(this,R.layout.support_simple_spinner_dropdown_item,options);
        languageadapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        spinner.setAdapter(languageadapter);
        spinner.setOnItemSelectedListener(this);
        result1=(TextView)findViewById(R.id.result);
    }`

