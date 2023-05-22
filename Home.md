# Project Setup

- clone the repo

## Backend Setup

- create virtual environment
- pip install -r requirements.txt
- cd into BackendApp folder
- run flask db upgrade

## Database setup

Run docker instance of postgres using the command "docker run --name ${container name}  -e POSTGRES_USER=${user name} -e POSTGRES_PASSWORD=${password} -e POSTGRES_DB=${db name} -p 5432:5432 -d postgres"