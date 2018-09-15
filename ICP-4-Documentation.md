**Team Details**

**Class ID**  :51

**Name** : Aashish Thota

**Class ID:**58

**Name** : Venkata Sai Teja

**Objective**

***

The Aim of this tutorial is to develop a Android Application to prompt user for his credentials and then after logging in he should be able to translate text from one language to another language. And after the user is done with his translation he should be able to logout.

**Approach:**

***
We used Android Studio to develop android application.
1. Firstly we created a login design page in activity_main.xml page. The Main activity is our first page to launch when we run the application. Here we inserted two input fields for username and password,this can be done by drag and drop method. In the same way add button as well.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(25).png?raw=true)



2. Now add functionality to the button . We can bind the button to the Onclick function. when the button is clicked the crendentials function gets executed and then it exaluates the if loop .If the username and password are true then the control is directed to translate activity. Else the fields are empted and the same login page gets displayed.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(26).png?raw=true)


3. After translate acitivity gets displayed the user types in a word which he wants to get translated. Then clicks on translate button. When it gets clicked then the spinner is assigned to spinner object then the values stored in list are passed to ArrayAdapter Class. This class displays the Strings in the view that is in the Spinner. When the user Selects the language from list it is assigned to the variable "Selected" then from the Hash Map get the value for the key selected. The value is nothing but the language code.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(27).png?raw=true)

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
![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(28).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(29).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(30).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(31).png?raw=true)

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(32).png?raw=true)

**Source Code:**

***

**LINK**: [Code Link](https://github.com/AashishThota/cs5551_10-2_ICP/tree/master/Icp)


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

`public void translate(View v) {
        EditText Word = (EditText) findViewById(R.id.word);
        value = Word.getText().toString();
        String url = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + value + "&" +
                "lang=en-" + destinationLang + "&[format=plain]&[options=1]&[callback=set]";
        OkHttpClient client = new OkHttpClient();
        Request request = new Request.Builder().url(url).build();
        client.newCall(request).enqueue(new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {
                System.out.println(e.getMessage());
            }

            @Override
            public void onResponse(Call call, Response response) throws IOException {
                String answer = response.body().string();
                try {
                    JSONObject reader = new JSONObject(answer);
                    JSONArray text = reader.getJSONArray("text");

                        x=text.get(0).toString();
                        Log.d("okHttp", reader.toString());

                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            Log.d("xvalue",x);
                            result1.setText(x);
                        }
                    });

                } catch (JSONException e1) {
                    e1.printStackTrace();
                }

            }
        });

    }
}`


**References:**

***
 [Android](https://www.tutorialspoint.com/android/)

**Partners Reference Link:**

[partner link](https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-4_DOCUMENTATION)
https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-4_DOCUMENTATION


**Additional Questions:**

***

**Difference Between Relative ,Linear, Constrained and Framework:**

In Linear Layout we have two sub types vertical linear and horizontal linear. In vertical part a objects are position in horizontal way i.e side by side. In horizontal part the objects are positioned in vertical way i.e one below the other.

In constrained Layout we give Constrains to the object i.e we specify the distace between objects and the screen frame.

In relative Layout we position the object beside other object. we set the position of the object relative to other object.

In Framework Layout we have option to position objects one over the other i.e we can make them overlap.

**Do Android App have Main Method** 

Android appilaction does not have a main function but to have a main activity . We describe a activity as main activity in the manifest.xml file. With out Specifying the main activity in manifest file the application does not know which activity to launch first.

**Difference Between  implicit and explicit Intends**

***
Explicit Intends are used when we know which activity class to run in our own app but where as implicit intent we specify general action which can be handled by another app component also.