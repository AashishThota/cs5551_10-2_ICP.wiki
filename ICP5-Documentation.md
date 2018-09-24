**Team Details**

**Class ID**  :51

**Name** : Aashish Thota

**Class ID** : 58

**Name** : Venkata Sai Teja

**Objective**

***
The Aim of this tutorial is to create an Application to display user location along with his latitude and longitude .

**Source Code** :

***
[ICP5 Link](https://github.com/AashishThota/cs5551_10-2_ICP/tree/master/icp5)

**ScreenShots** : 

***

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot_20180923-213617.png?raw=true)


![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot_20180923-213622.png?raw=true)


![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot_20180923-213626.png?raw=true)


![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot_20180923-213643.png?raw=true)

**Approach:**

***
1.Here in the below code we are getting permission to access User Device Location.
This can be done by asking user to give permissions. First it checks whether the application has permission else the control is passed to ActivityCompact.requestPermission . And is handled by onRequestPermissionResult method.

 ![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(63).png?raw=true)

2. Then we are getting the users Device Location . There are some Inbulit operations and classes which are used to retrieve the location. FusedLocationProviderClient is one among them.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(64).png?raw=true)

3. This is the callback function used when map Fragment is executed. Here we are enabling the location and posting a marker to make it visible.

![](https://github.com/AashishThota/cs5551_10-2_ICP/blob/master/photos/Screenshot%20(65).png?raw=true)

**Reference ** :

***

[Location Api Usage](https://developers.google.com/maps/documentation/geolocation/intro?hl=en_US)

**Partner's GitHub Link** :

***
https://github.com/saiteja1015/CS5551_10-2_ICP/wiki/ICP-5_DOCUMENTATION
