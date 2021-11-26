**Gestão de Usuários**

[Administrando o controle de acesso no SQL Server](https://www.devmedia.com.br/administrando-o-controle-de-acesso-no-sql-server/31602) <br>
[Login e Permissões - Permissões no SQL Server 2008 R2](https://www.devmedia.com.br/login-e-permissoes-permissoes-no-sql-server-2008-r2/24180) <br>

Forçar mapeamento/consertar mapeamento:

use [Banco] <br>
go

EXEC sp_change_users_login 'Auto_Fix', '[User]'
