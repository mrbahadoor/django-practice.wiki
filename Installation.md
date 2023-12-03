### 1. list package by pip
Windows: pip freeze<br/>
Linux: python3 -m pip freeze

### 2. Install env
Windows: pip install virtualenv<br/>
Linux: sudo apt install python3.XX-env (XX is python 3 subversion)

### 3. Create env
Windows: python -m venv `myenv`<br/>
Linux: python3 -m venv `myenv`

### 4. Activate env
Windows: source `myenv`/Scripts/activate<br/>
Linux: source `myenv`/bin/activate

### 5. Install django
Windows: pip install django<br/>
Linux: python3 -m pip install django

### 6. Create django project
django-admin startproject `mysite` .

### 7. Run django server
Windows: python manage.py runserver<br/>
Linux: python3 manage.py runserver

Note: Linux uses `python3` instead of `python`
