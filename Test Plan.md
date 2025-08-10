# **Test Plan – HR Panel in Benefits Application**

---

### **1\.  Introduction**

**The HR panel of the Benefits application is currently under test. This panel allows HR users to manage** employees’ benefits. It is used to manage accounts, assign tokens for various benefits, monitor employee token balances and usage. 

### **2\. In scope**

* **Functionalities:**

  * Adding, editing and deleting employees

  * Assigning and removing tokens

  * Generating and viewing reports

  * Data validation in forms

  * Correct UI display and menu access  
      
  * Filtering of employees

### **3\. What will NOT be tested?**

* Member (employee) panel

* Integration with external services (e.g. payments, benefits providers)

* Performance testing

* Testing on mobile devices

* Automated testing 

### **4\. Risks in executing this test plan**

* Possible misconfigurations in access rights 

* Incomplete or invalid test data

* Delays in test environment availability 

* Limited time to manually cover all features

* Requirements changes during testing

### **5\. Assumptions**

* ### User roles (HR, Member) are correctly implemented. 

* ### Test environment is stable  

* ### All HR panel features to be tested are deployed. 

* ### Functional specs and business rules are available. 

* ### Token logic (allocation, usage, rollover) is implemented. 

* ### No major UI changes during the test cycle. 

* ### Developer or PO is available for support. 

* ### 

### 

### **5\. Resources needed**

* **People:**

  * QA tester (test design, execution, reporting)

  * Developer (bug fixing, clarifications)

  * HR expert (functional input)

* **Data:**

  * Test accounts with different HR and member roles

  * Tokens and benefits set up in test database

* **Tools:**

  * Bug tracker (Jira) for logging and tracking issues

  * Test management tool (Qase)  for test case tracking

  * Slack/email/Teams for team communication

### **6\. Testing timeline**

* **Test planning:** 2 workdays

* **Test case writing:** 3 workdays

* **Test execution:** 7 workdays

* **Reporting and regression:** 2 workdays  
   **Total:** 14 workdays

### **7\. Test environment and tools**

* **Operating system:** Windows 10 and Windows 11

* **Browsers:** Latest versions of Google Chrome, Microsoft Edge and Firefox

* **Devices:** Laptop and desktop PC

* **Testing approach:** Manual testing only,  
   bug reporting with Jira,  
   test case tracking with Qase

