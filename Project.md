The online movie review and ticket booking system provides the user with the complete information of the movie according to which the user can book the tickets in a local theatre nearby.
The booking system will help users to watch movies at theatres by booking tickets online instantly. It would overall save the time to manually go to the booking counter and get the movie ticket.
Our booking system would help users determine which movies are available in the theatres nearby to their location and help them choose movies by the reviews given by movie critics' who had previously watched the movie. This would help them in making better decisions for watching other movies.
API: To receive international showtimes of movies around the world, we are going to use Internationalshowtimes API   https://api.internationalshowtimes.com/ and for the payment gateway we are going to use Paytm's API http://paywithpaytm.com/developer/paytm_api_doc/ for processing user transactions.
Three potential users are: ticket-buyers,movie critics/bloggers and theatre managers.
Three potential domain objects: movies, reviews and movie tickets
Three goals that a user could accomplish by going to our website are:
1) user can view the movie rating through which would help him choose the movie.
2) user can book the tickets by selecting the seats by the user's choice
3) users can pay online for the tickets by using their credit cards

Relations between other users are:
1) ticket-buyers view movie critics' ratings of the movie
2) ticket-buyers can contact theatre managers

1) movie critics' are followed by ticket-buyers.
2) movie critics' send follow other critics' 

1) Theatre managers can send messages or contact ticket-buyers'
2) Theatre managers can follow critics'

Relations to the domain objects are:
1) ticket-buyers buy movie-tickets
2) ticket-buyers read reviews

1) Critics' give reviews
2) Critics' watch movies

1) Theatre-managers give out movie-tickets
2) Theatre-managers read movie reviews

Relations between other domain objects are:
1) A movie has many reviews
2) A movie has many movie-tickets

1) A review has description about one movie
2) A review affects the number of movie-tickets available

1) Many movie tickets belong to a movie
2) Movie tickets remaining depend on the number of good reviews 