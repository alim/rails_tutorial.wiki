The first tutorial will focus on getting basic application scaffold built. Generally, scaffolding in not typically used for creating larger Rails applications, but it's good place to start for learning purposes. For this tutorial, I am assuming you have access to Ruby, Rails, and Git on your system. The demonstration application will use Sqlite 3 as the database, so no database server setup is required.

# Tutorial Steps

To get this part of the tutorial working we need the perform the following steps:

1. Create the application.
    
     rails new rails_tutorial
    
1. Verify that the application and webserver are generated properly.
    
     cd rails_tutorial
     rails server
    
1. Open your browser to http://localhost:3000. The browser should show the "Welcome Aboard" message. Once you see that that you can shutdown the server with a Ctrl-C in your terminal window.
