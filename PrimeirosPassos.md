# Hello World

Crie um arquivo no diretório de controladores (como padrão está localizada em **controls/pages**) chamado **helloworld.php** e inclua o seguinte conteúdo:

```php
<?php  
    use ON\App;  
    class HelloWorldController{  
        public function __construct() {  
            App::loadView()  
                ->addTemplate('geral') 
                ->loadPage('helloworld'); 
            } 
        }
```


 

se desejar pode incluir apenas

```php
<?php 
    use ON\App; 
    App::loadView() 
        ->addTemplate('geral') 
        ->loadPage('helloworld');
```

A função **loadPage** carrega a _view_ com o nome **helloworld**, logo, você deve criar um arquivo **helloworld.php** na pasta das _views_ (como padrão está localizada em **views/pages** mas o caminho também pode ser alterado)

Inclua neste arquivo o que quiser...

Como padrão, os arquivos que vem junto com o Oraculum::ON possuem configurado a função de _front controller_, logo, se você acessar a URL do seu sistema seguido de **helloworld** você deve abrir a página que você acabou de criar...