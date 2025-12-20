<details>

<summary><strong>BUG-001 — [OneWalmart.com]: Duplicate Search Bars Displayed</strong></summary>

**Description:**  
On the OneWalmart mobile, the search results page displays two visible search bars that both serve the same purpose.


**Replication Steps:**  
1. Navigate to https://one.walmart.com  
2. Log in with valid credentials  
3. Open the main menu and navigate to the top of the page  
4. Click on the search bar and perform a search  
5. Observe the results page  



**Expected Behavior:**  
Only one search bar should appear on the results page.

**Actual Behavior:**  
The webpage loads with **two search bars**, causing redundancy and possible user confusion.


**Environment:**  
- Device: Google Pixel 7a  
- Browser: Chrome 140.0.7339.124 (Mobile)

**Category Type:** User Experience, User Interface  

**Priority Level:** Medium  

**Who Is Affected:** Current and past Walmart associates  


**Attachments:**  
![1000002568 (1)](https://github.com/user-attachments/assets/db741721-3dcb-4930-a584-10910ccbf46a)


**Created By:** Jasmine Villarreal  
</details>

<details>
<summary><strong>BUG-002 — [Celeste Zoo]: Front Page Text Cut-Off</summary></strong>

**Description:**  
The opening text block on the Celeste Zoo homepage becomes unreadable at 100% zoom due to noticeable text cut-off.

**Replication Steps:**  
1. Navigate to:  
   - Pet Adoption  
   - Celestial Zoo Pet Rescue  
2. Locate the first paragraph on the website  
3. View text at default zoom level (100%)

**Expected Behavior:**  
Text should wrap naturally with consistent line spacing across all zoom levels. The entire paragraph should remain fully visible.

**Actual Behavior:**  
The text appears cramped and cuts off on the right side next to the image. Users must zoom out to ~75% to read the full paragraph, which also reduces spacing clarity.

**Environment:**  
- Browser: Chrome  
- Version: 141.0.3537.92

**Category Type:** User Experience, User Interface  

**Priority Level:** Very Low  

**Who Is Affected:** Potential adopters  

**Attachments:**  
<img width="600" height="280" alt="bug in the wild  (1)" src="https://github.com/user-attachments/assets/49e610be-df2f-4605-ab68-7fa2ba543665" />


**Created By:** Jasmine Villarreal  
</details> 

<details>

<summary><strong>BUG-003 — [Microflexinfra]: "Get in Touch" Career Button returns error</summary></strong>

**Description:**  
The ‘Get in Touch’  button on the Careers page of [MICROFLEXINFRA - Home](http://microflexinfra.com/)  returns a 404 Not Found error when clicked.

**Replication Steps:**  
1. Navigate to Microflexinfra.com

2. On the top of the homepage, click “Careers.”

3. On the Career page, click on “Get In Touch.”

4. Observe the Service error 404 results. 


**Expected Behavior:**  
The “Get in Touch” button should redirect the user to the correct webpage.

**Actual Behavior:**  
Users encounter a 404 server error, with no available workaround to access the intended page.


**Environment:**  
- Device: Windows 11 Lenovo
- Browser: Chrome 143.0.3650.80

**Category Type:** Backend

**Priority Level:** High

**Who Is Affected:** Potential workers and those interested in applying for jobs

**Attachments:**  

https://github.com/user-attachments/assets/d315cd09-58bc-4c72-a0b4-efb7b7d028c6

**Created By:** Jasmine Villarreal  
</details>

<details>
<summary><strong>BUG-004 — [Bissu Makeup]:Translated elements staying in Spanish</summary></strong>

**Description:**  
Some UI elements on the English version of the Bissu Makeup website are still appearing in Spanish and creating inconsistency, and may confuse English speakers. 

**Replication Steps:**  
1. Navigate to https://www.bissu1.com

2. Ensure that the site is displaying in English

3. Scroll down the homepage and observe the results

4. Scroll back up to shop more on top of the page

5. Observe additional product category titles still being labeled in Spanish


**Expected Behavior:**  
All UI elements should have been translated correctly into English

**Actual Behavior:**  
Spanish text is sprinkled around the website


**Environment:**  
- Device: Windows 11 Lenovo
- Browser: Chrome 142.0

**Category Type:** User Experience, User Interface

**Priority Level:** Medium

**Who Is Affected:** English users

**Attachments:**  
<img width="700" height="350" alt="jira ticket2" src="https://github.com/user-attachments/assets/b568366e-bafd-461f-b93e-cccb1780a72f" />


<img width="600" height="300" alt="jt1" src="https://github.com/user-attachments/assets/c1bd40c5-9996-4221-adc6-2c65b70caf0c" />


**Created By:** Jasmine Villarreal  
</details>

<details>
<summary><strong>BUG-005 — [ThriftBooks.com] Reading rewards spinner remains visible</summary></strong>

**Description:**  
The reading rewards section at the bottom displays a loading spinner that never finishes loading, and makes the UI appear stuck 

**Replication Steps:**  
1. Navigate to [ReadingRewards | New & Used Books from ThriftBooks](https://www.thriftbooks.com/readingrewards/)

2. Scroll down towards the bottom of the page

3. Observe the loading spinner

**Expected Behavior:**  
Reading Reward content should load properly, or an error message should appear. 

**Actual Behavior:**  
Spinner is constant and visible indefinitely, with no content loading properly. 


**Environment:**  
- Device: Windows 11 Lenovo
- Browser: Chrome Chrome Application Version: 142.0.7444.171

**Category Type:** User Experience, User Interface

**Priority Level:** Medium

**Who Is Affected:** Customers and users who are interested in reading the rewards program

**Attachments:**  

https://github.com/user-attachments/assets/c0f2381f-9d55-4a6e-a76f-b51551431755


**Created By:** Jasmine Villarreal  
</details>

<details>
<summary><strong>BUG-006 — [Penmen Online Store] Unlabeled home button</summary></strong>

**Description:**  
When the user navigates to the customer login, an unlabeled button is visible on the right of the user login field. Upon further examination, when the button is clicked on, it will navigate users back to the homepage.

**Replication Steps:**  
1. Navigate to [SNHU Retail - Home](https://penmenshop.merchorders.com/index.php)

2. In the top left corner, click the Groups dropdown 

3. Select Admin from the list 

4. On the navigated login page, you can see the unlabeled button.

**Expected Behavior:**  
The clickable button should be appropriately labeled to ensure users are aware of the purpose of the button. 

**Actual Behavior:**  
An unlabeled blue button appears on the login page. When clicked, it redirects users to the homepage without any label.


**Environment:**  
- Device: Windows 11 Lenovo
- Browser: Chrome Chrome Application Version: 141.0.3537.57

**Category Type:** User Experience, User Interface

**Priority Level:** Low

**Who Is Affected:** Current and potential customers.

**Attachments:**  

<img width="700" height="350" alt="bug in the wild " src="https://github.com/user-attachments/assets/adb02e29-43ad-465c-9336-d5626aaaa2c3" />



**Created By:** Jasmine Villarreal  
</details>

<details>

<summary><strong>BUG-007 —[FlowersOnMain] Lehi Florist broken external link</strong></summary>

**Description:**  
When the user scrolls down to the Facebook icon link, it will redirect to a Facebook page, but it shows an error message. “This Content isn’t available right Now.”

**Replication Steps:**  
1. Navigate to website: https://www.flowersonmainutah.com/\

2. Scroll down to the bottom of the page, where the social media icon groups are

3. Click the Facebook icon

4. Observe the resulting Facebook page. 




**Expected Behavior:**  
By clicking on the social media icon, it should redirect users to a public social media business page.

**Actual Behavior:**  
The Facebook page opens to an error reading “this content isn't available right now.” 


**Environment:**  
- Device: Google Windows 11 Lenovo Laptop
- Browser: Chrome 141.0.3537.92 

**Category Type:** Customers

**Priority Level:** High

**Who Is Affected:** Current and past Walmart associates  


**Attachments:**  
<img width="1086" height="671" alt="image-20251027-055233" src="https://github.com/user-attachments/assets/310f41d9-b9de-4a4f-93d4-bfd4a18cb007" />


**Created By:** Jasmine Villarreal  
</details>

<details>

<summary><strong>BUG-008 —[Zulu Grille] Duplicate Restaurants Location</strong></summary>

**Description:**  
When navigating to the Locations section of the official Zulu Grille website, the addresses shown are the exact same ones with two different names.

Thanksgiving point is on the top of the first “location”, and the text is compressed with the same information as the  Lehi location.

Lehi is shown with the correct information. 

**Replication Steps:**  
1. Navigate to [Zulu | Home](https://www.zulugrille.com/)

2. On the top right navigation bar, click on location

3. Observer results

4. Observe the resulting Facebook page. 




**Expected Behavior:**  
The website should only reflect open locations with no duplicates, so users are given correct contact and address information.

**Actual Behavior:** 
There is one duplicate location, and the website is missing one of the new locations(South Jordan).


**Environment:**  
- Device: Google Windows 11 Lenovo Laptop
- Browser: Chrome  142.0.3595.94

**Category Type:** Customers

**Priority Level:** Low
**Who Is Affected:** Potential and Returning Customers


**Attachments:**  
<img width="600" height="300" alt="jira bug 3  " src="https://github.com/user-attachments/assets/6f36beb8-ef66-4a74-8ba5-fccef136c223" />


**Created By:** Jasmine Villarreal  
</details>

<details>

<summary><strong>BUG-009 -[IronLung.com] Redirect buttons unusable</strong></summary>

**Description:**  
On the movie theater selection section of the Iron Lung movie page, the “Get Showtimes”  button is non-functional. When it is clicked, it does not redirect the user or open any external movie theater links as expected.


**Replication Steps:**  
1. Navigate to https://ironlung.com/ 

2. On the top left hamburger menu, press “BUY TICKETS.” 

3. Scroll down and select a movie theater from the list. 

4. Press the “Select Theater” button


**Expected Behavior:**  
The user should be redirected to the selected movie theater with movie information and dates.

**Actual Behavior:** 
Pressing the “Find Showtimes” button does not redirect users to the movie theater; instead, the button is non-functional and does not have navigation or error messages.


**Environment:**  
- Device: Google Windows 11 Lenovo Laptop
- Browser: Chrome  Version 143.0.3650.66 

**Category Type:** 
Backend, User Experience 

**Priority Level:** Medium

**Who Is Affected:**
Customers and users who are interested in getting showtimes at local theaters


**Attachments:**  


https://github.com/user-attachments/assets/0785a424-bda4-4da1-a2a7-e37949fa1c53



**Created By:** Jasmine Villarreal  
</details>