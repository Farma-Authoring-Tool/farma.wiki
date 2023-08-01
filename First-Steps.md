# First Steps
To start its development it is necessary to clone the project

### 1. Fork CDMS repository
Visit [github.com/Farma-Authoring-Tool/farma-api](https://github.com/Farma-Authoring-Tool/farma-api) and fork it.

### 2. Clone project:

Use the commands below to clone the project.

with ssh configuration in git:

    $ git clone git@github.com:Farma-Authoring-Tool/farma-api.git

otherwise

    $ git clone https://github.com/Farma-Authoring-Tool/farma-api.git

### 3. Access the project folder
Access the cdms folder:

    $ cd farma-api

### 4. Install the Dependencies:
in the first configuration it is necessary to install the dependencies:

    $ docker compose run --rm api bundle install

### 5. Create database

    $ docker compose run --rm api rails db:create

### 6. Start 

    $ docker compose up api -d

 and access 'loclhost::3000/teams' to view the index screen

## Developing your contribution to the Project:

### 1. Update the Development Environment

it is necessary to ensure that the development is starting with the updated codes and the main branch, for this the checkout and pull is performed

    $ git checkout main
    $ git pull


### 2. Specify your Contribution

and choose an issue from the backlog to develop, or create a new task and turn it into an issue

* The title of the issue should be used as issue_description
* The number of the issue should be used as issue_number

Visit [Farma-Authoring-Tool/projects](https://github.com/orgs/Farma-Authoring-Tool/projects/1) and.

after these first steps it is necessary to create the branch where the enterprise will be carried out, to name this branch it is necessary to follow the standards of the project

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