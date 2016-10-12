**Use Case: 1**  
**Id: US 01.01.01**  
**Description:** 
A casual rider's car will not start and is in a rush to arrive. He uses a2b by selecting the start and end locations for the trip, and then requesting a ride between those two locations.  
**Primary Actor:** The casual rider  
**Supporting Actor(s):** Any drivers considering the request  
**Goal:** To submit a request for a ride between the two locations to the a2b system.  
**Pre-conditions:** 
* App has access to the internet. 
 
**Post-conditions:**
* A request between the two locations is submitted to a2b servers.  

**Basic Flow:**  
* The (logged in) rider selects a starting location
* The rider selects an end location
* The rider submits the request (with a fare offer?)  

**Exceptions:**  
* If there is no internet connection, system displays an error
* System returns to submit request screen to allow for a second try      

**Use Case: 2**  
**Id: US 01.02.01**  
**Description:** 
A casual rider is unsure of what/how many current requests they have. She would like to use a2b to view a list of these current requests.  
**Primary Actor:** The casual rider  
**Supporting Actor(s):** N/A  
**Goal:** To view all current ride requests.  
**Pre-conditions:**
* App has access to the internet.  

**Post-conditions:** 
* All ride requests, if any, are displayed in a clear fashion.  

**Basic Flow:**  
* The (logged in) rider selects a button to view current requests
* A list of current requests (if any) is populated and displayed to the rider  

**Exceptions:**  
* N/A     

**Use Case: 3**  
**Id: US 01.03.01**  
**Description:** 
A casual rider should be notified of whether or not his request has been accepted in real time.    
**Primary Actor:** The casual rider  
**Supporting Actor(s):** Driver(s) who have accepted the request  
**Goal:** To immediately notify the rider of an accepted request when a driver chooses to do so  
**Pre-conditions:** 
* Rider has submitted at least one request
* At least one driver has accepted said request  

**Post-conditions:** 
* The rider has been notified of the acceptance over the standard android notification system  

**Basic Flow:**  
* A notification appears on the rider's device  

**Exceptions:**  
* If the rider is not connected to the internet
* The data should be stored and sent as soon as the device connects    

**Use Case: 4**  
**Id: US 01.04.01**  
**Description:** 
A casual rider had submitted a request, but no longer wishes to employ the services of an a2b driver.  
**Primary Actor:** The casual rider  
**Supporting Actor(s):** N/A    
**Goal:** To cancel a current ride request    
**Pre-conditions:**
* At least one ride request exists    

**Post-conditions:**
* The ride request in question is cancelled   
 
**Basic Flow:** 
 
* The (logged in) rider selects a button to view current requests
* A list of current requests (if any) is populated and displayed to the rider
* The rider selects one of the current requests and views its details
* The rider selects a delete button and a dialog confirms the rider would like to delete the request
* The request is deleted
* The app returns to main activity  

**Exceptions:**
* If the system cannot access the internet or cannot cancel the request for any reason 
* The rider is notified and given the opportunity to try again    

**Use Case: 5**  
**Id: US 01.05.01**  
**Description:** 
A casual rider would like to get in contact with a driver who has accepted one of their requests, either by phone number or by email.    
**Primary Actor:** The casual rider  
**Supporting Actor(s):** The driver who has accepted the rider's request  
**Goal:** To provide the contact information of a driver who has accepted a rider's request to said rider    
**Pre-conditions:**
* App has access to the internet
* At least one request has been made by the rider
* The driver has accepted at least one request made by the rider  

**Post-conditions:** 
* The driver's contact information is presented to the rider in a clear, readable fashion    

**Basic Flow:**  
* The (logged in) rider selects a button to view current accepted requests
* The rider selects an accepted request
* The rider selects a button to view details about the driver who accepted the request
* The contact information of the driver is presented to the rider    

**Exceptions:**  
* Contact information not found
* In this case the system should make an immediate note as all users should have signed up with contact information
* Internet connection not working
* The rider should be notified that their connection is not working and given the opportunity to attempt the operation again       