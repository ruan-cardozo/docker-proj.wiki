# Ambiente virtual python

## Como acessar o ambiente virtual do python ? 

To access a Python virtual environment, follow these steps:

### 1. **Create a Virtual Environment (if you haven't already):**
   - Navigate to your project directory.
   - Run the following command to create a virtual environment:
     ```bash
     python -m venv venv_name
     ```
   - Replace `venv_name` with the name you want to give your virtual environment.

### 2. **Activate the Virtual Environment:**
   The method to activate the virtual environment depends on your operating system.

   - **On Windows:**
     ```bash
     venv_name\Scripts\activate
     ```

   - **On macOS/Linux:**
     ```bash
     source venv_name/bin/activate
     ```

   - **On PowerShell (Windows):**
     ```bash
     .\venv_name\Scripts\Activate.ps1
     ```

   Once activated, your terminal prompt should change to show the name of the virtual environment.

### 3. **Deactivate the Virtual Environment:**
   When you're done working, you can deactivate the virtual environment by simply running:
   ```bash
   deactivate
   ```

### 4. **To acess again after Deactivate the Virtual Environment: **
   You need to navigate to the proj files and run:
   ```bash
   source <ENV_NAME>/bin/activate
   ```

This returns you to the global Python environment.

***

# Django

## Como organizar um projeto com django ? 
```bash
django-admin startproject <project_name>
```

```bash
python manage.py startapp <app_name>
```

![image](https://github.com/user-attachments/assets/7dc8fab9-89ff-43be-b02d-470c237d0287)


https://medium.com/django-unleashed/django-project-structure-a-comprehensive-guide-4b2ddbf2b6b8