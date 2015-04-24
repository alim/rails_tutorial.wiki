The first tutorial will focus on getting basic application scaffold built. Generally, scaffolding in not typically used for creating larger Rails applications, but it's good place to start for learning purposes. For this tutorial, I am assuming you have access to Ruby, Rails, and Git on your system. The demonstration application will use Sqlite 3 as the database, so no database server setup is required.

# Tutorial Steps

To get this part of the tutorial working we need the perform the following steps:

1 - Create the application.

    rails new
    rails_tutorial

2 - Verify that the application and web server are generated properly.
    
     cd rails_tutorial
     rails server
    
3 - Open your browser to http://localhost:3000. The browser should show the "Welcome Aboard" message. Once you see that that you can shutdown the server with a Ctrl-C in your terminal window.

4 - Generate the first application resource _Registration_, which will have the following fields:

    rails generate scaffold Registration name:string description:string uai:string bu:string owner:string

* **name** - for the asset name
* **description** - for a short description
* **uai** - for unique asset identifier
* **bu** - for an owning business unit or department
* owner - for the owner

5 - Run the database migration to create the tables that are needed for the resource. The database migration specification was created with the `rails generate` command above.

    rake db:migrate

6 - Update the `config/routes.rb` file and add the following line after the `resource :registration` line. This line will tell the web server that default resource and action to display to the browser is the _Registration_ resource and the _index_ action and corresponding view.

    root 'registrations#index'

7 - Run the web server again and you should see a simple application to list, create, show, edit and delete an asset registration record.

    rails server (or rails s)

