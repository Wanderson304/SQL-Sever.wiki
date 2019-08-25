**Comandos do dia a dia**

-- Alterando o estado da base para SINGLE_USER<br>
ALTER DATABASE Nome_da_Base<br>
SET SINGLE_USER<br>
WITH ROLLBACK IMMEDIATE;<br>

-- Alterando o estado da base para MULTI_USER<br>
ALTER DATABASE Nome_da_Base<br>
SET MULTI_USER;<br>

-- Alterando o estado da base para READ_ONLY<br>
ALTER DATABASE Nome_da_Base<br>
SET READ_ONLY;<br>



