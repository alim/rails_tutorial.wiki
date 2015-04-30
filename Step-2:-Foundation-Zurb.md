# A Little Eye Candy
To get a feel of how we can add some spice to our little sample Rails application, we will be using a UI framework called [Foundation Zurb.](http://foundation.zurb.com/docs/). It is a responsive UI framework that includes a combination of predefined CSS (actually SCSS) definitions and Javascript functions. We'll be adding the framework, a navigation bar, and dressing up the index view. 

The other popular framework is [Bootstrap](http://getbootstrap.com/) from Twitter. The *Bootstrap* framework is probably more popular, because it is very easy to get a full UI up and running. Foundation Zurb seems to be favored by the UX designers that want more flexibility in designing the interface.

# Steps

1 - Clone previous step
   
    git clone -b step_1_scaffold
    cd rails_tutorial
    bundle install
    rake db:migrate

2 - Update Gemfile with Foundation Zurb with:

    gem 'foundation-rails'

3 - Install

    bundle
    rails g foundation:install

4 - Remove app/assets/stylesheets/scaffold.scss and review foundation_and_overrides.scss

5 - Modify views/layouts/application_html.erb

    <nav class="top-bar" data-topbar role="navigation">
      <ul class="title-area">
        <li class="name">
          <h1><a href="#">Asset Manager</a></h1>
        </li>
         <!-- Remove the class "menu-icon" to get rid of menu icon. Take out "Menu" to just have icon alone -->
        <li class="toggle-topbar menu-icon"><a href="#"><span>Menu</span></a></li>
      </ul>

      <section class="top-bar-section">
        <!-- Right Nav Section -->
        <ul class="right">
          <li class="active"><%= link_to 'Assets', root_url %></li>

          <li class="has-dropdown">
            <a href="#">Button Dropdown</a>

            <ul class="dropdown">
              <li><a href="#">First link</a></li>
              <li class="active"><a href="#">Active link</a></li>
            </ul>
          </li>
        </ul>
      </section>
    </nav>

    Update the "yield section"

    <div class='row'>
      <div columns='small-12 columns' >
        <%= yield %>
      </div>
    </div>

6 - Update the views/registrations/index.html.erb file

    Add page header

    <div class='row'>
      <div class='columns-12 small'>
        <div class="page-header">

          <h1>Listing Registrations</h1>

          <p>
            This page shows the current list of registered assets.
          </p>

          <br>

          <p id="notice"><%= notice %></p>

        </div>
      </div>
    </div>


    Wrap table in a row and column specification and set table width

    <div class='row'>
      <div class='small-12 columns'>
        <table width='100%'>
          .... other table code
      </div>
    </div>

    Wrap new link and create button out of the link. We can also make it radius and small

    <div class='row'>
      <div class='small-12 columns'>

        <%= link_to 'New Registration', new_registration_path, class: 'button' %>

      </div>
    </div>

7 - Update the assets/stylesheets/foundation_and_overrides.scss. Uncomment all colors in section c. Change table colors as follows:

    $table-even-row-bg: $gainsboro;
    $table-head-bg: $base;
