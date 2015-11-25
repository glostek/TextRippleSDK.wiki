#Getting Started

It is important to understand a couple of definitions and rules around text messaging before you delve into the API or code. Please know the following well.

####What is a short code?
An SMS short code is a 5-6 digit phone number that is used by businesses to opt-in consumers to their SMS programs, and then used to send text message coupons, offers, promotions, etc. to those customers that had previously opted-in.

####What is a keyword?
An SMS keyword is the word or phrase sent in the body of the message to the short code that identifies what program or business the customer is attempting to opt-in to. Within Text Ripple keywords act as a grouping mechanism and can be synonymous with the term text club.

####I have a list of phone numbers, can I start sending them text messages?
No!!! You cannot legally send messages to customers without expressed written consent. You may send messages to those customers that have already opted-in. Further on you will learn how to retrieve those customers.

If you do have written consent from a customer to receive text messages from you, their number must be submitted the very same day or it should be voided. We additionally implement a double opt-in procedure. After you ask your customer to join, they must reply in a text message the word "yes" to confirm their enrollment. 

Before you can start using the Text Ripple API or SDK you must first create an account. Please visit our website at <https://www.textripple.com/enroll> to enroll. Please note that we do not offer any free accounts or test accounts for developers at this time.

After your account is created, login to your dashboard at <https://clients.textripple.com/>. Navigate to the Tools section and click on the API icon. From here you can retrieve your client id (cid) and api secret (sec) that are necessary to make any calls or configure your SDK.

When creating your account, you had to choose a keyword. A keyword 