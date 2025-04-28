**Gestão de acesso**

[Doc gestão de acesso](https://learn.microsoft.com/pt-br/sql/relational-databases/security/authentication-access/getting-started-with-database-engine-permissions?view=sql-server-ver15) <br>

[Gestão de usuário 1](https://www.udemy.com/course/banco-de-dados-conceitos-linguagem-sql-e-administracao/learn/lecture/8432924#overview) <br>
[Gestão de usuário 2](https://www.udemy.com/course/banco-de-dados-conceitos-linguagem-sql-e-administracao/learn/lecture/8432928#overview) <br>
[Lição 2: Configurar permissões em objetos de banco de dados](https://docs.microsoft.com/pt-br/sql/t-sql/lesson-2-configuring-permissions-on-database-objects?view=sql-server-ver15) <br>
[Trabalhando com usuário e permissões no SQL SERVER](http://www.linhadecodigo.com.br/artigo/1644/trabalhando-com-usuario-e-permissoes-no-sql-server.aspx)

[Administrando o controle de acesso no SQL Server](https://www.devmedia.com.br/administrando-o-controle-de-acesso-no-sql-server/31602) <br>
[Login e Permissões - Permissões no SQL Server 2008 R2](https://www.devmedia.com.br/login-e-permissoes-permissoes-no-sql-server-2008-r2/24180) <br>
[SQL Server – Como ocultar os databases para usuários não autorizados](https://www.dirceuresende.com/blog/sql-server-como-ocultar-os-databases-para-usuarios-nao-autorizados/) <br>
[AZURE SQL - Autenticação SQL Azure sem Senha - Managed Identity](https://www.youtube.com/watch?v=GDiGylsGTFk) <br>

**Outros:**

[Funções de nível de servidor](https://learn.microsoft.com/pt-br/sql/relational-databases/security/authentication-access/server-level-roles?view=sql-server-ver16) - [[Muito importante]]<br>

Forçar mapeamento/consertar mapeamento:

use [Banco] <br>
go

EXEC sp_change_users_login 'Auto_Fix', '[User]'

Primeiro: você deve criar um login, que é um "cara" que tem permisssão de se logar no SQL Sever

CREATE LOGIN USUARIO WITH PASSWORD = 'senha';

Segundo: você deve criar um usuário para o banco de dados que deseja mapeando esse usuário para o login criado, assim seu usuário conseguirá se logar no SQL Server e entrar no banco de dados desejado.

CREATE USER USUARIO FROM LOGIN USUARIO;

Terceiro: você deve dar ou remover permissões ao usuário porque até o segundo passo o usuário criado só tem direito a entrar no banco de dados, dando as permissões o usuário já pode operar no banco de dados. Se o usuário for comum você pode adicioná-lo apenas as roles de db_reader e db_writer, que permitirá que o usuário faça select, insert, delete e update em todas as tabelas do referido banco de dados.

EXEC SP_ADDROLEMEMBER 'DB_DATAREADER', 'USUARIO'

EXEC SP_ADDROLEMEMBER 'DB_DATAWRITER', 'USUARIO'

Se quiser ver melhor isso na parte gráfica, pode consultar dentro do "Object Explorer" a guia "Security", dentro dela clique em "Login", botão direito em "sa", "Properties", escolha a guia "User Mapping". Aqui você verá as roles do SQL Server pra cada usuário. Caso queira saber o que dá direito a cada role procure no SQL Server Books Online.

