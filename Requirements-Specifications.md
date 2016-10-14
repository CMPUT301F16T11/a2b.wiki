# Use Cases  
**Use Case: 1**  
**ID: US 01.01.01**  
**Story:** One  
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
* 1 The (logged in) rider selects a starting location
* 2 The rider selects an end location
* 3 The rider submits the request (with a fare offer?)  

**Exceptions:**  
* 1 - If there is no internet connection, system displays an error, loops to step 1 (eventually will use use case 21 instead - v2.0?)


**Use Case: 2**  
**ID: US 01.02.01**  
**Story:** Two  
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
**ID: US 01.03.01**  
**Story:** Three  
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
* 1 A notification appears on the rider's device  

**Exceptions:**  
* If the rider is not connected to the internet
* The data should be stored and sent as soon as the device connects    

**Use Case: 4**  
**Story:** Four  
**ID: US 01.04.01**  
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
 
* 1 The (logged in) rider selects a button to view current requests
* 2 A list of current requests (if any) is populated and displayed to the rider
* 3 The rider selects one of the current requests and views its details
* 4 The rider selects a delete button and a dialog confirms the rider would like to delete the request
* 5 The request is deleted
* 6 The app returns to main activity  

**Exceptions:**
* If the system cannot access the internet or cannot cancel the request for any reason 
* The rider is notified and given the opportunity to try again    

**Use Case: 5**  
**ID: US 01.05.01**  
**Story:** Five      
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
* 1 The (logged in) rider selects a button to view current accepted requests
* 2 The rider selects an accepted request
* 3 The rider selects a button to view details about the driver who accepted the request
* 4 The contact information of the driver is presented to the rider    

**Exceptions:**  
* Contact information not found
* In this case the system should make an immediate note as all users should have signed up with contact information
* Internet connection not working
* The rider should be notified that their connection is not working and given the opportunity to attempt the operation again       

**Use Case: 6**  
**ID: US 01.06.01**  
**Story:** Six  
**Description:** 
A casual rider would like to use the app to provide an reasonable estimation of a fair fare to offer for a trip between two locations.    
**Primary Actor:** The casual rider  
**Supporting Actor(s):** N/A  
**Goal:** To provide a reasonable estimation of a fair fare to offer for a trip between two locations.    
**Pre-conditions:**
* App has access to the internet
* Rider has selected a start and end location  

**Post-conditions:** 
* A fare estimate based on distance between the two locations and time of day/availability of drivers.    

**Basic Flow:**  
* 1 The (logged in) rider selects the start and end locations
* 2 The rider selects a button that provides a fair suggestion
* 3 A fair suggestion is presented to the rider    

**Exceptions:**  
* N/A  

**Use Case: 7**  
**ID: US 01.07.01**  
**Story:** Seven  
**Description:** 
A rider confirms that a request has been completed and officially transfer payment.      
**Primary Actor:** The casual rider  
**Supporting Actor(s):** The driver who has completed the rider's request  
**Goal:** For the rider to close a request as completed and complete payment to the driver    
**Pre-conditions:**
* Driver has accepted and completed the rider's request
* The rider had confirmed the acceptance  

**Post-conditions:** 
* The request is closed as completed, and the rider's payment information is processed.   

**Basic Flow:**  
* 1 The (logged in) rider selects a confirm that they have arrived at the destination
* 2 The rider selects the payment option  

**Exceptions:**  
* 2 Valid Payment information not found -> input payment information

**Use Case: 8**  
**ID: US 01.08.01**  
**Story:** Eight  
**Description:** 
A casual rider would like to confirm an acceptance of their request.    
**Primary Actor:** The casual rider  
**Supporting Actor(s):** The driver who has accepted the rider's request  
**Goal:** To confirm the acceptance of a request.    
**Trigger:** The rider hits the "confirm" button for the request  
**Pre-conditions:**
* At least one request has been made by the rider
* At least one request has been accepted by the driver  

**Post-conditions:** 
* The driver will provide the rider with a ride   
* The rider will provide the driver with the agreed upon payment   

**Basic Flow:**  
* 1 The (logged in) rider selects a button to view current accepted requests
* 2 The rider selects an accepted request
* 3 The rider confirms this acceptance by touching a button
* 4 A dialog confirms to the rider that the confirmation has been completed      

**Exceptions:**  
* N/A   

**Use Case: 9**  
**ID: US 02.01.01**  
**Story:** Nine and Ten  
**Description:** 
A user (rider or driver) would like to view the status of a request that they have either made, accepted or confirmed.      
**Primary Actor:** The user (rider or driver)    
**Supporting Actor(s):** N/A 
**Goal:** To view the status of a request     
**Trigger:** The user selects the detail view of a request 
**Pre-conditions:**
* At least one request has been made or accepted by the user 

**Post-conditions:** 
* The status of the request is not effected by this action   

**Basic Flow:**  
* 1 The (logged in) user selects a button to view current requests involving them
* 2 The user selects the request in question
* 3 A detail view (activity) is loaded

**Exceptions:**  
* 2 Request not found -> return to 1    

**Use Case: 10**  
**ID: US 03.01.01**  
**Story:** Eleven  
**Description:** 
A user creates a profile with a unique username and their contact information    
**Primary Actor:** The user  
**Supporting Actor(s):** N/A  
**Goal:** To create a profile for the user with a unique username and contact information    
**Trigger:** The user hits the "sign up" button  
**Pre-conditions:**
* Connection to the internet

**Post-conditions:** 
* The account and account information is update   
* The user is automatically signed into the service   

**Basic Flow:**  
* 1 The user views the welcome page
* 2 The user selects "sign up"
* 3 The user is prompted to enter a unique username 
* 4 The user is prompted to enter contact info (phone number, email)
* 5 The user's account is recorded
* 6 The user is automatically signed in     

**Exceptions:**  
* 3 The username chosen is not unique -> loop to 3 until unique
* 4 Invalid phone number, email -> loop to 4 until valid
* 5 Cannot record account -> notify the user and reset to step 1
* 5 sign in failed -> notify the user and reset to step 1         

**Use Case: 11**  
**ID: US 03.02.01**  
**Story:** Twelve  
**Description:** 
A user would like to edit the contact information in their profile    
**Primary Actor:** The user (rider or driver)  
**Supporting Actor(s):** N/A  
**Goal:** To edit the profile for the user    
**Trigger:** The user hits the "edit" button in "myprofile"  
**Pre-conditions:**
* Connection to the internet
* The user is logged in
* The user is in the "myprofile" view

**Post-conditions:** 
* The account information is updated   

**Basic Flow:**  
* 1 The user views the main page
* 2 The user selects my profile button
* 3 The user selects the edit button 
* 4 The user is prompted to edit contact info (phone number, email)
* 5 The user's changes are recorded upon hitting "save"
* 6 Return to main screen     

**Exceptions:**  
* 4 Invalid contact info -> Return to 2 after notifying the user
* 5 Changes could not be saved -> Notify the user and return to 2 
         
**Use Case: 12**  
**ID: US 03.03.01**  
**Story:** Thirteen  
**Description:** 
A user would like to find out more information about another user     
**Primary Actor:** The user  
**Supporting Actor(s):** The other user (who primary actor is finding info about) 
**Goal:** To view the contact information for another user    
**Trigger:** The user hits the "clickable" username in any view  
**Pre-conditions:**
* Connection to the internet
* Logged in
* Access to the username (ie there is no "search for users" functionality)

**Post-conditions:** 
* N/A  

**Basic Flow:**  
* 1 The user views any page with another username on it
* 2 The user selects the username
* 3 The user is presented with the contact information associated with that username     

**Exceptions:**  
* 3 User not found -> back to 1
   
**Use Case: 13**  
**ID: US 04.01.01**  
**Story:** Fourteen  
**Description:** 
A driver browses through nearby (or to any geo-location) requests  
**Primary Actor:** The driver
**Supporting Actor(s):** Riders placing requests
**Goal:** To view nearby requests (what should this radius be?)    
**Trigger:** The driver requests to view requests near a specific geolocation  
**Pre-conditions:**
* Connection to the internet

**Post-conditions:** 
* Should not have any effect on requests, status, etc   

**Basic Flow:**  
* 1 The driver views the main page
* 2 The driver selects a geolocation, either their current location or manually
* 3 The driver touches the search for requests nearby button     

**Exceptions:**  
* 2 Cannot find location -> reset to 1     

**Use Case: 14**  
**ID: US 04.02.01**  
**Story:** Fifteen  
**Description:** 
A driver searches open requests using a keyword   
**Primary Actor:** The driver  
**Supporting Actor(s):** riders sending requests with relevant keyword  
**Goal:** To display all requests containing the keyword in their description    
**Trigger:** The driver chooses search by keyword  
**Pre-conditions:**
* Connection to the internet

**Post-conditions:** 
* Should not change any requests or statuses   

**Basic Flow:**  
* 1 The driver views the main page
* 2 The driver selects the search button
* 3 The driver chooses to search by keyword 
* 4 The driver enters the keyword 
* 5 A clickable list of corresponding open requests is displayed to the driver

**Exceptions:**  
* 5 No corresponding requests found -> Loop back to 1 after notifying the driver         

**Use Case: 15**  
**ID: US 05.01.01**  
**Story:** Sixteen  
**Description:** 
A driver wants to accept an open request as well as payment upon completion   
**Primary Actor:** The driver  
**Supporting Actor(s):** the rider  
**Goal:** To accept an open request and payment    
**Trigger:** The driver accepts an open request, and then completes said request  
**Pre-conditions:**
* Connection to the internet
* An open request exists for the driver to accept

**Post-conditions:** 
* The request is completed   
* Payment has been made
* The driver has completed the request  

**Basic Flow:**  
* 1 The driver views open requests
* 2 The drives accepts a request
* 3 The rider confirms the acceptance 
* 4 The driver drives the rider and marks the request as complete
* 5 The rider processes payment and marks the request as complete     

**Exceptions:**  
* 3 Rider does not confirm acceptance -> Timeout??
* 4 Driver does not drive the rider -> Give rider option to protest? 
* 5 rider does not correctly process payment -> notify the rider

**Use Case: 16**  
**ID: US 05.02.01**  
**Story:** Seventeen  
**Description:** 
A driver views all pending accepted requests      
**Primary Actor:** The driver  
**Supporting Actor(s):** Riders who submitted the accepted requests 
**Goal:** To display all pending accepted requests for the driving, including location, description and confirmation status      
**Trigger:** The driver hits the "pending requests" button    
**Pre-conditions:**
* Connection to the internet
* Logged in  

**Post-conditions:** 
* No change in status or requests   

**Basic Flow:**  
* 1 The driver selects the pending requests button
* 2 The driver is shown a list of pending requests (if any) that he/she has accepted
* 3 Touching a specific requests brings up a detailed view including location, confirmation status, time, etc  

**Exceptions:**  
* 2 No requests found -> Notify user and return to main screen
       
**Use Case: 17**  
**ID: US 05.03.01**  
**Story:** Eighteen  
**Description:** 
A driver wants to see if an accepted request is confirmed    
**Primary Actor:** The driver  
**Supporting Actor(s):** The rider confirming the acceptance  
**Goal:** To display confirmation status of an accepted request    
**Trigger:** The driver selects a specific accepted request from the pending requests list  
**Pre-conditions:**
* Connection to the internet
* pending requests list is up
* At least one pending/accepted request exists

**Post-conditions:** 
* Should not change requests or status   

**Basic Flow:**  
* 1 The driver selects a specific pending request from pending requests list (see case 16)
* 2 The confirmation status of the request is displayed    

**Exceptions:**  
* 1 There are no pending requests -> See use case 16 exceptions     

**Use Case: 18**  
**ID: US 05.04.01**  
**Story:** Nineteen  
**Description:** 
A driver is notified when an acceptance (an open request marked as accepted) has been confirmed by a rider    
**Primary Actor:** The driver  
**Supporting Actor(s):** the rider 
**Goal:** To notify the driver of a confirmed acceptance    
**Trigger:** The rider confirms the acceptance  
**Pre-conditions:**
* Connection to the internet
* Logged in 
* Driver has accepted at least one request

**Post-conditions:** 
* An android system notification has appeared notifying the driver of the confirmation  

**Basic Flow:**  
* 1 The rider confirms the acceptance
* 2 A notification appears on the driver's device, informing of this development     

**Exceptions:**         

**Use Case: 19**  
**ID: US 08.01.01**  
**Story:** Twenty  
**Description:** 
Offline storage of accepted requests (by driver)    
**Primary Actor:** the driver  
**Supporting Actor(s):** riders submitting requests  
**Goal:** To allow the driver to view accepted requests even while offline    
**Trigger:** The driver loads the "pending requests" view 
**Pre-conditions:**
* No connection to internet
* the driver has accepted at least one request

**Post-conditions:** 
* No change in requests or status   

**Basic Flow:**  
* 1 The driver views the main page
* 2 The driver selects pending requests
* 3 The driver is notified that he/she is offline and cached data will be used 
* 4 The driver selects the "accepted" option from the dropdown
* 5 The accepted requests are presented to the driver in a clickable listview     

**Exceptions:**  
* 3 No pending requests found in cache -> Notify user and reset to 1

**Use Case: 20**  
**ID: US 08.02.01**  
**Story:** Twenty-one  
**Description:** 
A rider views requests they have submitted despite not being connected to the internet   
**Primary Actor:** The rider  
**Supporting Actor(s):** N/A  
**Goal:** To allow the rider to view submitted requests even without internet connection (ie cached submitted requests)      
**Trigger:** The rider selects the "my requests" option from the dropdown menu in the  
**Pre-conditions:**
* No connection to internet
* The rider has submitted at least one request

**Post-conditions:** 
* No change in status or requests   

**Basic Flow:**  
* 1 The rider views the main page
* 2 The rider selects "pending requests"
* 3 The rider is warned that they are offline and cached data will be used
* 4 The rider is selects "my requests" from the dropdown filter menu
* 5 A clickable listview of the pending requests from this rider is displayed

**Exceptions:**  
* 3 No pending requests found in cache -> reset to 1 after notifying the rider        

**Use Case: 21**  
**ID: US 08.03.01**  
**Story:** Twenty-two  
**Description:** 
A rider makes a request while offline, to be immediately sent once connectivity is restored.  
**Primary Actor:** The rider  
**Supporting Actor(s):** N/A  
**Goal:** To store a request offline until connectivity is restored, at which point to submit said request      
**Trigger:** The user creates a new request while offline  
**Pre-conditions:**
* No internet connection 

**Post-conditions:** 
* Request is submitted upon re-connection   

**Basic Flow:**  
* 1 The rider views the main page
* 2 The rider selects the new request button
* 3 The rider fills out the details and submits the request as normal 
* 4 The rider is notified that they are offline and the request will be saved and sent once connectivity is restored     

**Exceptions:**  
* See exceptions in case 1, these apply here as well (except for no internet connection)

**Use Case: 22**  
**ID: US 08.04.01**  
**Story:** Twenty-three  
**Description:** 
A driver accepts a request while offline to be sent once connectivity is restored      
**Primary Actor:** The driver  
**Supporting Actor(s):** the rider who sent the request  
**Goal:** To store the acceptance until connectivity is restored, and then submit the acceptance      
**Trigger:** The driver accepts a request in the usual manner while offline    
**Pre-conditions:**
* No connection to the internet
* At least one request exists  

**Post-conditions:** 
* The request is accepted once connectivity is restored    

**Basic Flow:**  
* 1 The driver views the main page
* 2 The driver views (cached) pending requests 
* 3 The driver is warned that he/she is offline and cached data will be used 
* 4 The driver selects "not accepted" from the dropdown filter menu
* 5 The driver selects a specific request 
* 6 The driver selects "accept" while in the detailed view
* 7 When connectivity is restored, the acceptance is sent   

**Exceptions:**  
* 3 There are no cached requests -> notify the driver and reset to 1

**Use Case: 23**  
**ID: US 10.01.01**  
**Story:** Twenty-four  
**Description:** 
Specifiy start and end locations on a map for a request  
**Primary Actor:** The rider  
**Supporting Actor(s):** N/A  
**Goal:** To set location data on requests by geolocation on visual map.      
**Trigger:** The rider selects the first geolocation on the map    
**Pre-conditions:**
* Connected to the internet
* Location services??? - Do we actually need this?   

**Post-conditions:** 
* The rider is in a position where they can complete their request (with other details) involving these two geolocations    

**Basic Flow:**  
* 1 The rider selects a location on the map
* 2 The rider selects the second location on the map
* 3 The rider chooses to make a new request   

**Exceptions:**  
* N/A

**Use Case: 24**  
**ID: US 10.02.01**  
**Story:** Twenty-five  
**Description:** 
A driver views start and end locations associated with a request directly on a map     
**Primary Actor:** The driver  
**Supporting Actor(s):** the rider who sent the request  
**Goal:** To display the start and end geo locations of the request on the map      
**Trigger:** The driver selects "view" in the request detail page    
**Pre-conditions:**
* At least one request exists

**Post-conditions:** 
* The locations are shown on the map
* Should not effect status or requests   

**Basic Flow:**  
* 1 The driver views the main page
* 2 The driver views pending requests
* 3 The driver enters the detail view for a specific request
* 4 The driver selects "view" 
* 5 The driver is shown the locations on a map   

**Exceptions:**  
* N/A


**User Stories**  
**Story One**  
_Story for US 01.01.01_  
Billy is in a rush. It's -30 degree Celsuis outside and his car won't start because he left the radio on overnight. He has a big meeting in about thirty minutes and no time to waste. He remembers that last night he downloaded and signed up for the next "big thing app," at the request of his friends. He loads up a2b on his phone and requests a ride from his current location, his house, to his workplace. Billy is an excellent example of an average a2b user with an average request.   
**Story Two**  
_Story for US 01.02.01_  
Jamie had a rough night. She was at a fundraiser for a charitable event but under the stress of her upcoming report due at work, she started to grab a drink or two at the toonie bar. Now she has had far too much to drink, definitely too much to drive home. She usually uses a2b in situations like this, but she cannot for the life of her remember if she already called a car through a2b. Frustrated, she pulls out her phone and pulls up current requests under her account. Jamie is an excellent example of an average a2b user with an average request.  
**Story Three**  
_Story for US 01.03.01_  
Jamie realised that she had already hailed a car on a2b after checking her current requests, so she goes back to the party and tries to act sensible in front of her friend who invited her. It's been a good while since she checked and she has completely lost track of time. Her phone buzzes and she checks it. It's a notification from a2b, her car has arrived. Happy to put the night behind her, Jamie says her goodbyes and heads out to the car. Jamie is an excellent example of an average a2b user receiving an average notification.  
**Story Four**  
_Story for US 01.04.01_  
Billy is frustrated. He is still waiting for his a2b car to arrive. He knows that if he misses this meeting it will be the third time this month he has missed such an event and is likely to be fired. He runs back into his car and in desperation keeps turning the ignition slowly watching his hopes die as the engine clicked in response. Finally, out of nowhere, the engine sputters to life as he turns the key. Billy is excited, but not so excited that he forgets to cancel his a2b. Before he shifts his car out of park (distracted driving is bad after all), he loads a2b on his phone and cancels his previous driving request. There may or may not be a fee associated with this late cancellation. Billy is an excellent example of an average a2b user with an average request.  
**Story Five**  
_Story for US 01.05.01_  
Jamie is outside and she cannot for the life of her find her a2b car. She is an a2b expert however, and she knows that she can contact her a2b driver through the app. She loads up her driver information, which includes the driver's email and phone number, and selects the phone number. This automatically redirects to her phone application with the number pre-dailed. Jamie is an excellent example of an average a2b user with an average request.  
**Story Six**  
_Story for US 01.06.01_  
Raine is an extremely successful real estate agent. Part of her success comes from arranging rides for clients who do not have their own transportation to prospective properties. While she can usually drive her clients, sometimes she gets them to use an app like a2b to pick them up on the promise of later reimbursement. She needs to see which service generally offers the most reasonable fares. She brings up a2b and tests a few different locations for trips for a fair fare estimate on each. Raine is an example of a power user, but she is using functionality that an average user would also use.  
**Story Seven**  
_Story for US 01.07.01_  
Jamie is finally home. She waves goodbye to her new friend, Billy, who was recently fired for missing a meeting for the third time this month and is now spotlighting as an a2b driver. She pulls out her phone and confirms the ride as well as the payment. Jamie is an excellent example of an average user making an average request.  
**Story Eight**  
_Story for US 01.08.01_  
Meeri is in a highly populated part of the city at a time when not many people need rides. She requests an a2b ride and notices that multiple drivers have accepted. She checks which driver has the highest rating and confirms that acceptance. Meeri is an excellent example of an average user making an average interaction with a2b.  
**Story Nine**  
_Story for US 02.01.01_  
Billy is one of the most popular a2b drivers in the city. Finally having found his true calling, Billy is finally applying his creativity to his job. With charging cables, complimentary candy and water, and an AUX cable so rider can play their own music, some have compared Billy's services to that of a limo. Billy doesn't let this success change him. He knows at the end of the day the job is about accepting requests and giving rides. He loads up a2b and checks that status of his last drive request. Unfortunately it appears that the user chose to confirm a different acceptance. With a sigh he decides to stop for donuts before calling it a day. Billy is an excellent example of an average driver making an average request.  
**Story Ten**  
_Story for US 02.01.01_  
Jamie missed her bus and wants to be home on time for the first episode of "Luke Cage." She realises that "Luke Cage" is a streaming original, however her roommate insisted she would start watching without her if she did not get home by 6. Frantically she pulls out her phone and requests an a2b. She notices that the driver she had the night before has accepted her request after checking the status of her requests. Happily she confirms the acceptance. Riding with Billy had been like being in a limo! Jamie is an excellent example of an average user making an average request.  
**Story Eleven**  
_Story for US 03.01.01_  
Billy remembers when his whole life changed. He was at his friend's house for board game night when Alli kept telling him about this new app called a2b. Billy wasn't a fan of Alli, so he quickly downloaded the app so he could end the conversation. But that wasn't enough for Alli, he also had to sign up. Muttering to himself, Billy creates a unique username, a profile and adds his contact information. Billy is an excellent example of an average user signing up for a2b for the first time.  
**Story Twelve**  
_Story for US 03.02.01_  
Billy is doing really well for himself. He has so much money now that he decides to set up his own private email server. After failing miserably he decides to just make a new account online. He changes his profile on a2b to reflect this change in his contact information. Billy is an excellent of an average rider or driver, making an average request.  
**Story Thirteen**  
_Story for US 03.03.01_  
Jamie really misses Billy and the inviting limo-like atmosphere of his car. She decides to keep requesting rides until she comes across his username again. a2b does not condone this type of usage. When his username finally comes up she touches it and brings up his contact information. Happily, she cancels her request and calls Billy asking him if he wants to get donuts. While this situation is anything but average, the request to bring up contact information for a specific user is an average request.  
**Story Fourteen**  
_Story for US 04.01.01_  
Billy is in a great mood. It's been a year and a half since he started driving for a2b. Now he and his fiance are looking for a property with the help of the wonderful real estate agent who often uses a2b to provide transport for customers. With a content sigh he pulls out the root of his happiness, his a2b app. He decides to search for any requests in his area by clicking the "target" button to load his current location. He finds one nearby and heads out. Billy is an excellent example of a driver making an average request.  
**Story Fifteen**  
_Story for 04.02.01_  
At her fiance's insistence, Jamie has decided to try her hand at a2b driving. She dislikes driving but her fiance insisted it was the "root of all happiness." This annoyed Jamie, so she decided to try her hand at driving to prove him wrong. She doesn't want to drive too far because the roads are bad. Because of this she searches for requests in her neighbourhood with the keyword "Mill Woods." She finds a suitable request and accepts it. Jamie is an excellent example of an average driver making an average request.  
**Story Sixteen**  
_Story for 05.01.01_  
Billy sees another request he likes, with a fare he thinks is reasonable. He finishes his donut and accepts the request. Billy is an excellent example of an average driver making an average request.  
**Story Seventeen**  
_Story for 05.02.01_  
Like many a2b drivers, Jamie is _loving_ her experience. She is accepting practically every request she sees! Things are getting out of hand and she loads up a menu which shows her all requests that she has currently agreed to and pending to help keep track. Here she can view the description of each request, as well as the locations required. Jamie is an example of a power user making a more complex request.  
**Story Eighteen**  
_Story for US 05.04.01_  
Jamie is notified that one of her acceptances has been confirmed. She dismisses the notification and heads out to the location.  
**Story Nineteen**  
_Story for US 05.03.01_  
Jamie realises she forgot which acceptance had been confirmed. She pulls over, pulls out the app and checks her currently confirmed rides. She checks the location and hits the road again. Jamie is an excellent example of an average driver making an average request.  
**Story Twenty**  
_Story for US 08.01.01_  
Billy's car breaks down inside of a tunnel. He has no signal. He quickly checks his list of accepted requests and with relief sees that he had only accepted one recently. This shouldn't hurt his rating too harshly. Billy is an example of the slightly higher than average amount of bad luck with cars that an average person might experience. He is also an excellent example of an average driver with an average request.  
**Story Twenty One**  
_Story for US 08.02.01_  
Raine had recently requested a ride on a2b. To her surprise it was one of her real estate clients who was driving. Unfortunately she was now stuck in a no signal zone and he still hadn't arrived. She double-checks the list of requests made that is automatically saved for offline viewing on her a2b app to make sure she did indeed enter the right request. While Raine is likely to be waiting for a long time, she is an excellent example of an average user making an average request.  
**Story Twenty Two**  
_Story for US 08.03.01_  
Frustrated, Raine loads in another request, hoping that whenever she gets a glimpse at signal again it will send. Luckily she doesn't wait long, as her phone connects briefly and the request is automatically sent. Raine is an excellent example of an average user making an average request.  
**Story Twenty Three**  
_Story for US 08.04.01_  
Jamie doesn't understand why Billy has so much bad luck with cars. As she is waiting for him to gather his things from his car before she picks him up in the tunnel, she realises her a2b has automatically downloaded a list of current requests for offline viewing. She selects an acceptance of one, knowing that when she leaves the tunnel and enters signal zone, the acceptance will automatically be sent. Jamie is an excellent example of using foresight to optimise her efficiency. She is also an excellent example of an average a2b driver making an average request.  
**Story Twenty Four**  
_Story for US 10.01.01_  
Billy is lost. He needs to go back to the start, to a simpler time. He walks outside, in his heart music is playing. He pulls out his phone and decides to request a ride on a2b for the first time in what feels like a lifetime. He pulls out the phone and selects two random points on the map as his start and end point. He then begins to laugh as he has no intention of confirming any of the acceptances. That's right, Billy is slowly becoming the villain of this story. Despite this, his request including locations that he selected on the map as geo-locations, is an excellent example of an average user's average request.  
**Story Twenty Five**  
_Story for US 10.02.01_  
Jamie is lost. She doesn't know how she got here. Her entire life is falling apart. In desperation she looks at a request sent to her from a user. She sees the start and end geo locations on the request. Perhaps there are answers there, at the start. She gets in her car and drives, one last time. It's her last time because she's sick of driving and wants to be a rider more than a driver now, nothing that dramatic. Regardless, checking the start and end of geo locations of a request is an average driver making an average request. As we've seen however, Jamie's life is anything but average.            
