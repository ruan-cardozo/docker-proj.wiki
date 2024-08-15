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

* manage.py: Este pequeno mas poderoso script serve como porta de entrada para vários comandos de gerenciamento do Django. É a ferramenta através da qual você inicia o servidor de desenvolvimento, cria aplicações, executa migrações, e mais. manage.py é a batuta do maestro, guiando as atividades do seu projeto.
* my_project/settings.py: Como o nome sugere, este arquivo abriga as configurações que configuram seu projeto Django. De configurações de banco de dados a listas de middleware, é aqui que você define como sua aplicação funciona. É semelhante ao blueprint que molda a estrutura do comportamento do seu projeto.
* my_project/urls.py: O expedidor de URL - codificado em urls.py - mapeia URLs para visualizações. Este ficheiro determina que vista é apresentada quando um URL específico é acedido. É como um roteiro que orienta os utilizadores através das complexidades das páginas da sua aplicação.
* my_project/wsgi.py: Abreviação de Web Server Gateway Interface, wsgi.py serve como ponto de entrada para sua aplicação quando implantada em um servidor de produção. É a ponte que liga a sua aplicação ao servidor Web, permitindo-lhe tratar os pedidos de entrada.
* my_project/asgi.py: Semelhante ao wsgi.py, o asgi.py é o ponto de entrada para servidores Web assíncronos. Significa Asynchronous Server Gateway Interface e facilita o tratamento de pedidos HTTP assíncronos.
my_project/__init__.py: Este ficheiro, aparentemente despretensioso, contém a magia que transforma um diretório num pacote Python. É essencial para organizar e importar módulos em seu projeto


![image](https://github.com/user-attachments/assets/b7ba62bf-abf8-417b-bde3-df2ce6ab0b92)

* project_name: O diretório raiz do seu projeto.
* project_name/project_name: Este diretório interno contém as definições e a configuração principais do projeto.
* app1, app2: Estas são as aplicações individuais que cria dentro do projeto.
* static: Aloja ficheiros estáticos como CSS, JavaScript e imagens.
* media: Armazena ficheiros carregados pelo utilizador.
* templates: Contém modelos HTML.

## Convenções de nomenclatura
A consistência nas convenções de nomenclatura melhora a legibilidade do código. Siga estas convenções:

* Apps: Use nomes em minúsculas, com sublinhados em vez de espaços. Exemplo: my_app.
* Modules: Use nomes em minúsculas com sublinhados para ficheiros de módulo. Exemplo: meu_modulo.py.
* Classes: Use CamelCase para nomes de classes. Exemplo: MyClass.
* Functions and variables: Use letras minúsculas com sublinhados para nomes de funções e variáveis. Exemplo: minha_função

# Design de código modular

Organize sua base de código em componentes modulares, fazendo com que cada componente se concentre em uma tarefa específica. Isso torna o código mais fácil de entender, testar e manter.

* Apps: Divida seu projeto em vários aplicativos com base na funcionalidade. Cada aplicativo deve ser independente, lidando com um recurso específico.
* Views: Mantenha suas visualizações concisas e focadas no tratamento de solicitações HTTP. Utilize vistas baseadas em classes para uma melhor organização.
* Models: Organize os modelos de uma forma que reflicta a estrutura de dados do seu projeto. Utilize a herança de modelos e campos relacionados.
* Templates: Utilize a herança de modelos para evitar a duplicação de código. Crie modelos reutilizáveis e mantenha-os organizados.
* Utils: Para funções ou classes utilitárias que são utilizadas em todo o projeto, crie um módulo utils na sua aplicação.

https://medium.com/django-unleashed/django-project-structure-a-comprehensive-guide-4b2ddbf2b6b8