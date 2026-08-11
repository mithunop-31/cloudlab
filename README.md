// 1. Create a new email message object
Messaging.SingleEmailMessage email = new Messaging.SingleEmailMessage();

// 2. Set your email address (Replace with your actual email)
String[] toAddresses = new String[] {'mithunomprakash11@gmail.com'};
email.setToAddresses(toAddresses);

// 3. Set the Subject and Body of the email
email.setSubject('Hello from Salesforce Developer Console!');
email.setPlainTextBody('Success! This email was sent using Apex code in the Developer Console.');

// 4. Send the email
Messaging.sendEmail(new Messaging.SingleEmailMessage[] { email });

// 5. Print a confirmation message to your logs
System.debug('🚀 Email command sent to Salesforce servers!');
