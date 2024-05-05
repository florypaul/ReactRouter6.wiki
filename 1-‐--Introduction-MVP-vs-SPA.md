**React Router** is used for setting client side routing in a Single Page application. 
https://scrimba.com/learn/reactrouter6/

### MPA vs SPA 
Multi Page Application Vs Single Page Application 

![image](https://github.com/florypaul/Questions/assets/101526610/0e60a155-f789-45f3-8e82-c952a60ebe91)
![image](https://github.com/florypaul/Questions/assets/101526610/ff48c05d-1fbb-4655-ad42-6ad4b1f3941d)

![image](https://github.com/florypaul/Questions/assets/101526610/f9a71e9b-b138-49ae-b0dc-4d5694275e92)
![image](https://github.com/florypaul/Questions/assets/101526610/537261b4-8f19-4d3f-a6c0-4993be8d3bb8)

In MPA - the entire home page loads and when about page is requested then again the entire page loads with the about page details
![image](https://github.com/florypaul/Questions/assets/101526610/ca39dce0-0602-4880-a29a-19adafcaf709)
![image](https://github.com/florypaul/Questions/assets/101526610/0aec3209-d51a-446f-aef6-690083043862)


Single Page Application
The website loads only one document one time and the app will make incremental updates when state changes or fetch request is made

When a request is made the server does not load complete html page but sends a complete react application to the browser. When about us page is requested the maybe the server will send data in JSON format and only portions of the page gets updated. 

![image](https://github.com/florypaul/ReactRouter6/assets/101526610/dfbf9b4f-0c1e-460b-986d-7d140f00ea2a)
![image](https://github.com/florypaul/ReactRouter6/assets/101526610/97ca6382-8254-46d3-9462-82943e4e13e1)

On the client side the real difference that we'll see is that the entire page won't load when we go from one page to the other. Only the home page content get swapped out with the about page content, this is because the entire react app was loaded in the initial render phase and it already knew what content is needed when about page is requested

![image](https://github.com/florypaul/ReactRouter6/assets/101526610/8ddc5130-6eba-4cb3-867e-0b1b2b389728)
![image](https://github.com/florypaul/ReactRouter6/assets/101526610/5fe35e6a-0f58-4157-a2c0-876fc0e128a6)



