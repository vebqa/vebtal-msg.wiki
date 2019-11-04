# Commands 

| command          | target                    | value  | description                                      |
|------------------|---------------------------|--------|--------------------------------------------------|
| Open 	           | path/to/myMessage.msg     |        | open an outlook msg file                         |
| close            |                           |        | close an opened msg file                         | 
| extractAttachment| number                    | path   | extract attachment with the given number and save to path |			
| storeText        | regex                     | buffer | stores the result of a regex to a buffer         |
| verifySubject    | text                      |        | verify a given subject                           |
| verifyText       | text                      |        | verify a given text                              |
| verifyDisplayTo  | Receivers‘ Display Name   |        | verify the display name of a Recipient in To/CC  |                     
| verifyDisplayFrom| Senders‘ Display Name     |        | verify the display name of Sender                |                       
| verifyEmailTo    | email address of Receiver |        | verify the email address of a Recipient in To/CC |
| verifyEmailFrom  | email address of Sender   |        | verify the email address of Sender               |
| verifyNumberAttachments | Number             |        | verify that the mail has the given number of attachments |