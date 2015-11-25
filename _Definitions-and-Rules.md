#Definitions and Rules

It is important to understand a couple of definitions and rules around text messaging before you delve into the API or code. Please know the following well.


####What is a short code?
An SMS short code is a 5-6 digit phone number that is used by businesses to opt-in consumers to their SMS programs, and then used to send text message coupons, offers, promotions, etc. to those customers that had previously opted-in.


####What is a keyword?
An SMS keyword is the word or phrase sent in the body of the message to the short code that identifies what program or business the customer is attempting to opt-in to. Within Text Ripple keywords act as a grouping mechanism and can be synonymous with the term text club.

Within Text Ripple keywords are one word (no spaces) consisting of only letters and numbers. Keywords are case-insensitive and cannot contain special characters.


####I have a list of phone numbers, can I start sending them text messages?
No!!! You cannot legally send messages to customers without expressed written consent. You may send messages to those customers that have already opted-in. The API provides a couple of methods/actions to retrieve your customers and their information.

If you do have written consent from a customer, their number must be submitted (opted-in) the very same day or it should be voided. We additionally implement a double opt-in procedure. When your software notifies the customer to join, that customer must reply in a text message the word "yes" to confirm their enrollment. As a safeguard, you will not be able to send text messages to customers that do not confirm.