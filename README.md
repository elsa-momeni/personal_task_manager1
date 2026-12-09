# Personal Task Manager
![Static Badge](https://img.shields.io/badge/python-blue?logo=python&logoColor=white)

A simple task manager built with Python for learning git and github

# Features
- add multiple tasks
- save tasks
- load saved tasks
- admin mode
- set task priority

## Taks priority
each task can have one of these priority levels:
- low
- medium
- high

## Requirments 
- Python
- python-dotenv


## Project Structure
```text
personal_task_manager1/
│   .env.example
│   .gitignore
│   main.py
│   README.md
│   requirments.txt
│   tasks.py
│
├───Images/
│       Animation.gif
│       image.png
│
```

## Installation
Installl he required packasges:

```bash
python -m pip insall -r requirments.txt
```

## Envioirment Setup
create a `.env` file in the project folder

Use `.env.example` as a templete

Add your admin password

```env
admin_pass=your_password_here
```

replace `your_password_here` with your own admin password

## Run the Program
run the main file:
```bash
python main.py
```
## Screanshot
![personal_task_manager1_screeanshot](Images/image.png)

## Demo
![personal_task_manager1_demo](Images/Animation.gif)