# Utilizando o Oraculum::ON com o composer em  7 passos!

**1.** Instale o **[Composer](https://getcomposer.org)**

**2.** Crie um diretório para o seu projeto no _Document Root_ do seu **Apache** (/var/www/html, C:\wamp\www, etc)

**3.** Abra o console no diretório criado e execute o seguinte comando:

`composer require oraculum-on/on:dev-master`

**4.** Copie ou mova a pasta **/vendor/oraculum-on/on/exemplo** para **/exemplo**

**5.** Acesse **http://localhost/DIRETORIO/exemplo**. Com isso, deverá exibir uma tela semelhante a imagem a seguir:

![oraculum-home](https://user-images.githubusercontent.com/122139/31801313-0ddd4b00-b526-11e7-8928-e82483fa8343.png)

**6.** Altere a linha número 4 do arquivo **.htaccess** de acordo com o endereço após **http://localhost/**.

**7.** Altere a linha 8 do arquivo **index.php** informando a mesma URL também (porém, com uma barra / no final).

### Com isso você terá feito os ajustes básicos para que o Oraculum::ON funcione corretamente. Explore o fonte de exemplo para entender o funcionamento do framework.