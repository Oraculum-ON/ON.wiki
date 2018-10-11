# Hello World

Crie um arquivo no diretório de controladores (como padrão está localizada em **controls/pages**) chamado **helloworld.php** e inclua o seguinte conteúdo:

```php
<?php  
    use Oraculum\App;  
    class HelloWorldController{  
        public function __construct() {  
            App::loadView('helloworld', 'geral');
        } 
    }
```


 

se desejar pode incluir apenas

```php
<?php 
    use Oraculum\App; 
    App::loadView('helloworld', 'geral');
```

A função **loadView** carrega a _view_ com o nome **helloworld**, utilizando o template geral (views/templates/geral.xml), logo, você deve criar um arquivo **helloworld.php** na pasta das _views_ (como padrão está localizada em **views/pages** mas o caminho também pode ser alterado)

Inclua neste arquivo o que quiser...

Como padrão, os arquivos que vem junto com o Oraculum::ON possuem configurado a função de _front controller_, logo, se você acessar a URL do seu sistema seguido de **helloworld** você deve abrir a página que você acabou de criar...