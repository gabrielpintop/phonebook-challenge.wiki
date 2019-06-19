### The implementation of the PhoneBook can be seen here https://gabrielpintop.github.io/phonebook-challenge/

- As Heroku is being used on it's free plan, the first request of each function may fail, if the server was shutdown, as the server takes some time to prepare to receive the request. Also, due to the use of a free mySQL database and the limit of connections and session time, is possible that some requests failed due to this. But trying to make the request again should fix any problem.

# Implementation

Based on the fact that Java is one of the main languages used in LiveVox (as far as I remember) and that it is also one of the main and most known languages nowdays, I decided to implement all the back end logic with it. And taking into account that React JS is going to be the main front end framework in the related company projects, plus all the capabalities and advantages that it offers, I decided to also use it. 

Additional to this, and with the intention of implementing a scalable solution, I choose an architecture based on micro services. So for each implemented functionality a different logic and server would be used. Thanks to this decision, each function is going to have it's own resources and will be able to handle the requests with the full potential of the machine it's deployed. Also, this approach allow to increase or decrease the total available resources such as RAM and CPU, based on the needs of the system so at the end of the day, the resources will be used of the best way possible and based on the requests that the system needs to handle.

There are multiple platforms that allow the implementation of the micro services, but looking for a fast implementation I decided to used Heroku, which is not as cheaper as for example AWS, but allows a fast deployment and has autoscaling features. 

Talking about the front, as they are simply static files (when compiled) it is possible to host them on different platforms, even in free ones, such as GitHub pages, which was the one that I finally used. 

Related to the database, I used a mySQL database provided by CleverCloud. This database has some restrictions, as it only allows 5 simultaneous connections and 10 mb of data. 

Finally, all the provided information can be summarized in the following diagram:

![Phonebook Diagram](https://raw.githubusercontent.com/gabrielpintop/phonebook-challenge/master/PhoneBook/diagram/PhonebookDiagram.jpg)

* For information about how to run the back and front implementantions, please go to the README of each project.

- [Front](https://github.com/gabrielpintop/phonebook-challenge/tree/master/phone-book-front)
- [Back](https://github.com/gabrielpintop/phonebook-challenge/tree/master/phone-book-back)

