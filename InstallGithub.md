# Baixando o Oraculum::ON diretamente do Github!

**1.** Acesse a página do **[Oraculum::ON](https://github.com/Oraculum-ON/ON)** e clique em **Clone or Download** > **Download Zip**

**2.** Descompacte em um diretório no _Document Root_ do seu **Apache** (/var/www/html, C:\wamp\www, etc)

**3.** Acesse **http://localhost/DIRETORIO/exemplo**. Com isso, deverá exibir uma tela semelhante a imagem a seguir:

![oraculum-home](https://user-images.githubusercontent.com/122139/31801313-0ddd4b00-b526-11e7-8928-e82483fa8343.png)

**4.** Altere a linha número 4 do arquivo **.htaccess** de acordo com o endereço após **http://localhost/**.

**5.** Altere a linha 8 do arquivo **index.php** informando a mesma URL também (porém, com uma barra / no final).

### Com isso você terá feito os ajustes básicos para que o Oraculum::ON funcione corretamente. Explore o fonte de exemplo para entender o funcionamento do framework.