## Connect with Client- Socket setting  
This is a connection operation for socket communication with the clients - **Muzzle Detection Application**.  

**_At this time, communication between the Server and Client proceeds after the imaged is converted into byte._**  
***

`Server receive`  

_**From Muzzle Detection Application**_, photo taken by user is sent to Server.  

`Server send`  

_**To Muzzle Detection Application**_, the final analysis completed photo will be sent to the Client.  

  
***

### Step 1. Define a Server Socket with your Port Number  

`address = ("(IP ADDRESS HERE)", (PORT NUMBER HERE))`  

`s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`  

`s.bind(address)`  

### Step 2. Enables to receive Client connection requests.  

`s.listen(1)`  

### Step 3. Communicate with Client.  
![image](https://user-images.githubusercontent.com/73987361/162985477-a0bb678f-15b2-44d2-afdd-e34e2d91e004.png)
  
* Every Communication proceeds after being converted into bytes.