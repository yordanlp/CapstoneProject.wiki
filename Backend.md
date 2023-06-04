# Project Setup

- clone the repo

## Database setup

Run docker instance of postgres using the command "docker run --name ${container name}  -e POSTGRES_USER=${user name} -e POSTGRES_PASSWORD=${password} -e POSTGRES_DB=${db name} -p 5432:5432 -d postgres"


# Instuctions on the migrations
Standing on the BackendApp folder run
- flask db init (to initialize the migrations folder)
-- before running migration, if you introduce a new model, remember to import it in the __init__.py of the models folders so it can be detected by the commands
- flask db migrate (to update the migrations) 
- flask db upgrade (to apply the migrations)

## Backend Setup

- create virtual environment
- pip install -r requirements.txt
- cd into BackendApp folder
- run flask db upgrade