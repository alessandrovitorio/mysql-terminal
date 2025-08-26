# 🐬 MySQL no Terminal – Guia Prático Completo

Neste guia vamos aprender a **usar o MySQL pelo terminal** e também a **criar usuários com permissões diferentes**.  
Assim, cada aluno poderá entender a importância de permissões no banco de dados.

---

## 🚪 1. Entrar no MySQL
No **terminal** (Prompt de Comando/PowerShell):

```bash
mysql -u root -p
```

* `-u root` → conecta como usuário root  
* `-p` → pede a senha  

Se a senha estiver em branco, apenas pressione **Enter**.

---

## 📦 2. Bancos de Dados

Comandos básicos:

```sql
SHOW DATABASES;          -- lista todos os bancos
CREATE DATABASE escola;  -- cria um banco chamado escola
USE escola;              -- seleciona o banco escola
DROP DATABASE escola;    -- apaga o banco escola
```

---

## 📑 3. Tabelas

Dentro do banco `escola`:

```sql
CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    idade INT,
    curso VARCHAR(50)
);

SHOW TABLES;        -- mostra todas as tabelas
DESCRIBE alunos;    -- mostra a estrutura da tabela
DROP TABLE alunos;  -- apaga a tabela
```

---

## ✍️ 4. Manipulação de Dados

```sql
INSERT INTO alunos (nome, idade, curso)
VALUES ('Maria', 20, 'Informática');

INSERT INTO alunos (nome, idade, curso)
VALUES ('João', 18, 'Administração');

SELECT * FROM alunos;  -- consulta todos os registros

UPDATE alunos SET idade = 21 WHERE nome = 'Maria';

DELETE FROM alunos WHERE nome = 'João';
```

---

## 👤 5. Criando Usuários

Somente o usuário **root** pode criar outros usuários:

```sql
CREATE USER 'aluno'@'localhost' IDENTIFIED BY '1234';
```

### ✅ Curiosidade:
Você pode criar usuários que se conectam de **qualquer host** usando `%`:

```sql
CREATE USER 'aluno'@'%' IDENTIFIED BY '1234';
```

---

## 🔑 6. Permissões

### Estrutura do comando

```sql
GRANT <permissão> ON <banco>.<tabela> TO '<usuario>'@'<host>';
```

### Tipos de permissões

| Categoria     | Permissão        | O que faz                   |
| ------------- | ---------------- | --------------------------- |
| Dados         | `SELECT`         | Ler dados (consultar)       |
|               | `INSERT`         | Inserir registros           |
|               | `UPDATE`         | Alterar registros           |
|               | `DELETE`         | Apagar registros            |
| Estrutura     | `CREATE`         | Criar bancos/tabelas        |
|               | `ALTER`          | Alterar tabelas             |
|               | `DROP`           | Apagar tabelas/bancos       |
| Administração | `ALL PRIVILEGES` | Todas as permissões         |
|               | `GRANT OPTION`   | Permite repassar permissões |

### Exemplos práticos

```sql
-- Usuário só pode consultar a tabela alunos
GRANT SELECT ON escola.alunos TO 'prof'@'localhost';

-- Usuário pode consultar e inserir em todas as tabelas do banco escola
GRANT SELECT, INSERT ON escola.* TO 'aluno'@'localhost';

-- Usuário tem controle total em todos os bancos
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
```

---

## 🔍 7. Conferir e Remover Permissões

Ver o que um usuário tem:

```sql
SHOW GRANTS FOR 'aluno'@'localhost';
```

Remover permissões:

```sql
REVOKE INSERT, UPDATE ON escola.* FROM 'aluno'@'localhost';
```

Aplicar mudanças:

```sql
FLUSH PRIVILEGES;
```

---

## 🧹 8. Remover Usuários

```sql
DROP USER 'aluno'@'localhost';  -- apaga o usuário
```

### Curiosidade:
Tentar remover um usuário que ainda possui permissões requer que você **revogue as permissões primeiro**, ou use `DROP USER ... CASCADE` (dependendo da versão do MySQL).

---

## 🕵️ 9. Listar Usuários

```sql
SELECT user, host FROM mysql.user;
```

Isso mostra todos os usuários criados no MySQL e de quais hosts eles podem se conectar.

---

## 🚀 10. Prática Sugerida em Aula

1. Cada aluno cria seu próprio usuário (`aluno1`, `aluno2`, etc.).  
2. O professor concede permissões diferentes:

   * `aluno1` → apenas **SELECT**  
   * `aluno2` → **SELECT** e **INSERT**  
   * `aluno3` → **ALL PRIVILEGES**

3. Todos tentam:

   * Consultar dados (`SELECT`)  
   * Inserir novos alunos (`INSERT`)  
   * Alterar idade (`UPDATE`)  
   * Apagar registros (`DELETE`)  

4. Observem **quem consegue e quem não consegue**, entendendo na prática a importância das permissões.

---
## 🧹 11. Remover/Excluir

### Excluir registros de uma tabela

```sql
-- Apaga todos os registros de João
DELETE FROM alunos WHERE nome = 'João';

-- Apaga todos os registros da tabela
DELETE FROM alunos;
```

### Apagar tabelas

```sql
DROP TABLE alunos;  -- apaga a tabela inteira
```

### Apagar bancos de dados

```sql
DROP DATABASE escola;  -- apaga o banco de dados inteiro
```

### Apagar usuários

```sql
DROP USER 'aluno'@'localhost';  -- remove o usuário
```

💡 **Dica:** Para remover um usuário que ainda possui permissões, primeiro revogue as permissões ou use `DROP USER ... CASCADE` (dependendo da versão do MySQL).



## 🛑 12. Sair do MySQL

```sql
exit;
```

---

