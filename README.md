# Sistema EVENTO — Modelo de Domínio e ORM

Projeto backend desenvolvido em **Java** com **Spring Boot** e **Spring Data JPA** como solução do desafio **Modelo de Domínio e ORM** (Formação Desenvolvedor Moderno — DevSuperior).

O sistema gerencia informações de participantes, atividades, categorias e blocos de horários de um evento acadêmico, com mapeamento objeto-relacional completo e carga inicial automática (*seeding*) em banco de dados em memória **H2**.

---

## Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 4.2.0**
- **Spring Web**
- **Spring Data JPA / Hibernate**
- **H2 Database** (banco em memória + H2 Console)
- **Maven**

---

## Modelo Conceitual e Relacionamentos

O domínio foi modelado com quatro entidades principais e uma tabela de associação para o relacionamento muitos-para-muitos:

| Entidade | Tabela no Banco | Descrição | Relacionamentos |
| :--- | :--- | :--- | :--- |
| **`Categoria`** | `tb_categoria` | Classifica as atividades do evento (ex.: *Curso*, *Oficina*). | `1:N` com `Atividade` |
| **`Atividade`** | `tb_atividade` | Representa cursos, palestras ou oficinas com nome, descrição e preço. | `N:1` com `Categoria`<br>`1:N` com `Bloco`<br>`N:N` com `Participante` |
| **`Bloco`** | `tb_bloco` | Define os intervalos de data e hora (`inicio` e `fim`) em que uma atividade ocorre. | `N:1` com `Atividade` |
| **`Participante`** | `tb_participante` | Armazena nome e e-mail único dos inscritos no evento. | `N:N` com `Atividade` (via `tb_atividade_participante`) |

---

## Estrutura do Projeto

```text
src/
└── main/
    ├── java/br/com/fredericoaraujo/desafio02/
    │   ├── entities/
    │   │   ├── Atividade.java
    │   │   ├── Bloco.java
    │   │   ├── Categoria.java
    │   │   └── Participante.java
    │   └── Desafio02Application.java
    └── resources/
        ├── application.properties
        └── import.sql
```

---

## Como Executar o Projeto

### Pré-requisitos
- **JDK 21** instalado
- **Maven** (ou utilização do Maven Wrapper `./mvnw` incluso no projeto)

### Passos para execução

1. Clone o repositório:
   ```bash
   git clone git@github.com:fredericoaraujo/ds-spring_professional-desafio-02-aula-02.git
   cd desafio02
   ```

2. Execute a aplicação via Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(No Windows, utilize `mvnw.cmd spring-boot:run`)*

3. A aplicação iniciará na porta padrão `8080` e executará automaticamente o script `import.sql` para criar e popular o banco de dados.

---

## Inspeção do Banco de Dados (H2 Console)

Com a aplicação em execução, acesse o console web do H2 pelo navegador:

- **URL:** `http://localhost:8080/h2-console`
- **JDBC URL:** `jdbc:h2:mem:testdb`
- **User Name:** `sa`
- **Password:** *(deixe em branco)*

### Consulta de Validação

Você pode executar a consulta SQL abaixo no H2 Console para visualizar todas as entidades e seus relacionamentos populados:

```sql
SELECT 
    p.nome AS participante,
    p.email,
    a.nome AS atividade,
    a.preco,
    c.descricao AS categoria,
    b.inicio,
    b.fim
FROM tb_participante p
INNER JOIN tb_atividade_participante ap ON p.id = ap.participante_id
INNER JOIN tb_atividade a ON ap.atividade_id = a.id
INNER JOIN tb_categoria c ON a.categoria_id = c.id
INNER JOIN tb_bloco b ON b.atividade_id = a.id
ORDER BY p.id, a.id, b.id;
```

---

## Autor

**Frederico Araújo**