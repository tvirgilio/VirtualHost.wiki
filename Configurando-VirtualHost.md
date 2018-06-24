**########  CRIANDO UM VIRTUAL HOST  ########**

**########  PRE-REQUISITO  #######**

# apt-get update
# apt-get install apache2

**########  EDITAR O ARQUIVO APACHE2  #######**

# vim /etc/apache2/apache2.conf

**#### Adicianar ao final do arquivo ####**

<VirtualHost *:80>
		ServerAdmin Site1
		DocumentRoot /var/www/html/site1
</VirtualHost>

<VirtualHost *:80>
		ServerAdmin Site2
		DocumentRoot /var/www/html/site2
</VirtualHost>

**########  CONFIGURANDO O ARQUIVO DE HOSTS  #######**

127.0.0.1   localhost
127.0.0.1   dominio.com
127.0.0.1   site1
127.0.0.1   site2

**######  CRIANDO OS DIRETORIOS VIRTUAIS DOS SITES   #####**

# mkdir /var/www/html/site1 
# mkdir /var/www/html/site2

**########  ATRIBUINDO PERMISSAO  #######**

# chmod 775 /var/www/html/site1
# chmod 775 /var/www/html/site2

**######  CRIANDO ARQUIVO DE TESTE   #####**
# cd /var/www/html/site1
# vim index.html

<html>
 	<head>
 		<meta charset="UTF-8">
   		<title> Site 1</title>
  	</head>
  	<body>
  		<center>
   			 <h1>
   		 		Seja Bem vindo ao Site 1 !
   		 	</h1>
   		 </center>
  	</body>
</html>

# cd /var/www/html/site2
# vim index.html

<html>
 	<head>
 		<meta charset="UTF-8">
   		<title> Site 2</title>
  	</head>
  	<body>
  		<center>
   			 <h1>
   		 		Seja Bem vindo ao Site 2 !
   		 	</h1>
   		 </center>
  	</body>
</html>

**######  REINICINADO SERVIDOR APACHE2   #####**

# systemctl restart apache2.service







