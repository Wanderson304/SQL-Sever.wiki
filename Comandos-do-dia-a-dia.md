**Comandos do dia a dia**

Obs:<br>

- As palavras entre colchetes devem ser substituídas pelas informações do seu sistema.<br>
- Os colchetes não fazem parte do código.<br>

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

-- DDL CRIANDO IDEX<br>
CREATE INDEX ix_func1 ON funcionario(data_nasc)<br>
CREATE INDEX ix_func2 ON funcionario(cidade, pais),br>

-- ADICIONANDO UM NOVO CAMPO NA TABELA<br>
ALTER TABLE funcionario ADD genero CHAR(1);<br>

-- RENOMEANDO CAMPO DA TABELA. RENOMEADO O CAMPO 'edereco' pra 'ender'.<br>
EXEC Sp_rename 'funcionario.endereco', 'ender', 'COLUMN'<br>

-- ALTERANDO O TIPO DE COLUNA<br>
ALTER TABLE funcionario ALTER COLUMN ender VARCHAR(30)<br>

-- EXCLUINDO CAMPO DA COLUNA.<br>
ALTER TABLE funcionario DROP COLUMN genero;<br>

-- RENOMEAR UMA TABELA<br>
EXEC Sp_rename 'FUNCIONARIO', 'FUNC'<br>


-- Criando base de dados teste.<br>
CREATE DATABASE teste;<br>

-- EXCLUINDO UM BANCO DE DADOS;<br>
DROP DATABASE teste;

-- EXCLUINDO TABLE<br>
DROP TABLE SALARIO;<br>

-- EXCLUINDO TABLE<br>
DROP TABLE FUNC;

-- ALTER VIEW<br>
ALTER VIEW v_funcionario

-- EXCLUINDO VIEN <br>
DROP VIEW v_funcionario;

-- EXCLUIR INDEX<br>
DROP INDEX ix_func1;

-- EXCLUIR FUNÇÃO <br>
DROP FUNCTION func_salario;

-- EXCLUIR TRIGGER<br>
DROP TRIGGER trig_func_salario;

-- DDL TRUCANTE - LIMPAR OS DADOS DE UMA TABELA.<br>
TRUNCATE TABLE CIDADES;

-- DDL TRUCANTE VERIFICANDO<br>
USE AdventureWorks2012<br>

-- FAZENDO BK EM TABELAS TEMPORARIAS<br>
-- Inserindo dados da tabela person.Password na tabela temporária #HJTEMP <br>
SELECT * INTO [#HJTEMP] FROM person.Password<br>

-- Selecionando a tabela temporária.<br>
select * from #HJTEMP


-- ANALISE DE REGISTRO ANTES DO TRUNCATE<br>
-- EXIBIR TODOS OS REGISTROS<br>
SELECT count(*) AS AntesTrucanteCount<br>
FROM person.Password
GO

-- DDL TRUCANTE APAGAR DADOS DA TABELA<br>
TRUNCATE TABLE person.Password<br>
GO

-- VERIFICAR A TABELA APÓS O TRUNCATE<br>
SELECT COUNT(*) AS DepoisTrucanteCount<br>
FROM humanresources.JobCandidate

-- POPULANDO A TABELA COM OS DADOS DA TABELA TEMPORÁRIA<br>
INSERT INTO person.Password<br>
SELECT * FROM #HJTEMP

-- Verificar espaço usado <br>
EXEC sp_spaceused <br>







