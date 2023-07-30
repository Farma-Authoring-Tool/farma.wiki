# First Steps
To start its development it is necessary to clone the project

### 1. Clone project:
Use the commands below to clone the project:

    $ git clone https://github.com/Farma-Authoring-Tool/farma-api.git

otherwise

    $ git clone git@github.com:Farma-Authoring-Tool/farma-api.git

### 2. Access the project folder
Access the cdms folder:

    $ cd farma-api

### 3. Install the Dependencies:
in the first configuration it is necessary to install the dependencies:

    $ docker compose run --rm api bundle install

### 4. Create database

    $ docker compose run --rm api rails db:create

### 4. Start 

    $ docker compose up api -d

 and access 'loclhost::3000/teams' to view the index screen

### 5. Contribute to the Project:
so it is necessary to ensure that the development is starting with the updated codes and from the main branch, for this the checkout and pull is performed
    $ git checkout main
    $ git pull

after these first steps, it is necessary to create the branch where the development will be carried out
    $ git checkout -b github_user/issue_number/type/issue_description

### 6. Run test:
at the end of development, before committing and pushing, it is necessary to run the tests below

    $ docker compose run --rm api bundle exec rubocop

    $ docker compose run --rm api bundle exec breakman

    $ docker compose run --rm api bundle exec rubycritic --no-browser

    $ docker compose run --rm api bundle exec rails test

otherwise

    $ ./run linters

    $ ./run test