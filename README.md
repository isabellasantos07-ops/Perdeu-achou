# Perdeu & Achou

**Sistema de Achados e Perdidos da Escola**

---

##  Nome do Projeto
**Perdeu & Achou** (nome provisório)

---

##  O que é o sistema?
É um sistema web que ajuda alunos e funcionários a registrar objetos perdidos ou encontrados dentro da escola.  
Os usuários podem cadastrar informações sobre o objeto e procurar por itens já registrados no sistema.

---

##  Problema
Muitos alunos perdem materiais escolares, garrafas, casacos e outros objetos, mas **não existe uma forma organizada** de localizar esses itens.  
Além disso, dependendo da escola (principalmente pública), alguns alunos podem pegar objetos que não são deles.

---

##  Solução e Benefícios
Os objetos encontrados poderão ser registrados rapidamente, aumentando as chances de devolução ao dono.

**Benefícios:**
- Economia de tempo na procura dos objetos
- Organização dos itens encontrados
- Maior chance de recuperar pertences perdidos
- Menos chance de os objetos serem "pegos" por outras pessoas

---

##  Requisitos Funcionais
- O sistema deve permitir **cadastrar objetos perdidos**
- O sistema deve permitir **cadastrar objetos encontrados**
- O sistema deve permitir **pesquisar objetos**
- O sistema deve permitir **anexar fotos dos objetos**
- O sistema deve permitir **marcar um objeto como devolvido**

---

##  Requisitos Não Funcionais
- O sistema deve utilizar **banco de dados MySQL**
- O sistema deve possuir **login de usuários** (estudantes e funcionários)
- O sistema deve carregar as informações em **até 5 segundos**
- O sistema deve armazenar **senhas criptografadas**

---

## 🗄️ Estrutura do Banco de Dados

```sql
CREATE TABLE usuarios (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    senha VARCHAR(255) NOT NULL,
    tipo_usuario ENUM('aluno','funcionario') NOT NULL,
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE objetos (
    id_objeto INT AUTO_INCREMENT PRIMARY KEY,
    nome_objeto VARCHAR(100) NOT NULL,
    descricao TEXT,
    categoria VARCHAR(50),
    status_objeto ENUM('perdido','encontrado','devolvido') NOT NULL,
    local_ocorrencia VARCHAR(100),
    data_ocorrencia DATE,
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    id_usuario INT,
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);

CREATE TABLE fotos (
    id_foto INT AUTO_INCREMENT PRIMARY KEY,
    url_foto VARCHAR(255),
    id_objeto INT,
    FOREIGN KEY (id_objeto) REFERENCES objetos(id_objeto)
);

CREATE TABLE devolucoes (
    id_devolucao INT AUTO_INCREMENT PRIMARY KEY,
    data_devolucao DATE,
    observacao TEXT,
    id_objeto INT UNIQUE,
    id_usuario INT,
    FOREIGN KEY (id_objeto) REFERENCES objetos(id_objeto),
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);
