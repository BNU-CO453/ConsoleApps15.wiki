Why do you need a Ticket and a TicketMachine.  You need to follow the Single Responsibility principle (see link)

[The Single Responsibility Principle](https://medium.com/@severinperez/writing-flexible-code-with-the-single-responsibility-principle-b71c4f3f883f)

Yes you could do everything inside the TicketMachine class.  But the **purpose ** of a Ticket machine is to accept money and return a Ticket.

A train or bus ticket is from a departure location to a destination location.  So the purpose of the Ticket is to provide a receipt to the user of the machine that they have purchased a ticket for a particular journey.  So the Ticket class is responsible for storing and printing the information for a journey.  A single ticket is for one journey.

The Machine on the other hand has to issues many tickets, and I have simplified the requirements by saying that only three different journeys can be purchased.  So you can, like some students have, create a ticket from scratch each time a user selects that particular journey.  That way the TicketMachine only needs to have one Ticket at a time.

The problem is that you need to notify the user what journeys are available, so if you are not careful you will end up with the information about these journeys duplicated.  Once when you create a ticket for say Amersham, and once when you print out the details of the Amersham journey.  The TicketMachine is no use unless it can display a list of possible journeys to the user.

Please see

[Software Design Principles Dry and Kiss](https://dzone.com/articles/software-design-principles-dry-and-kiss)

So I am suggesting that the Ticket Machine should contain 3 tickets one for each of the possible journeys.  When the user asks, the machine can print out the details of each ticket.  (try not to write the same code three times).  When the user selects which destination they require, the machine can then copy the details of one of the existing Tickets and issue that Ticket copy to the user (ticket.print()).

That is the logic.  You are just starting to code so I don’t expect you to understand everything straight away.  Those three principles will haunt your coding forever, so you will eventually understand how useful they are.