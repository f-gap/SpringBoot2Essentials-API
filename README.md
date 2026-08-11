# 🍃 Spring Boot 2 Essentials API

[![Java Version](https://img.shields.io/badge/Java-11%2B-orange?style=for-the-badge&logo=java)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.x-brightgreen?style=for-the-badge&logo=spring)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-3.x-red?style=for-the-badge&logo=apachemaven)](https://maven.apache.org/)

API RESTful desenvolvida em **Java** com **Spring Boot 2**, criada para consolidar os conceitos essenciais de desenvolvimento backend, seguindo o treinamento *Spring Boot 2 Essentials* do DevDojo.

---

## 🛠️ Tecnologias e Ferramentas

* **Java 11+**
* **Spring Boot 2.x**
* **Spring Web MVC** (Construção da API REST)
* **Spring Data JPA / Hibernate** (Persistência de Dados)
* **H2 Database / MySQL** (Banco de dados em memória/relacional)
* **Lombok** (Injeção de dependências e eliminação de boilerplate code)
* **Spring Boot DevTools** (Live reload durante o desenvolvimento)
* **Maven** (Gerenciamento de dependências)

---

## 📐 Estrutura do Projeto

O projeto utiliza a arquitetura em camadas para manter as responsabilidades separadas:

```text
src/main/java/academy/devdojo/springboot2/
├── controller/    # Camada de entrada (Exposição dos endpoints REST)
├── service/       # Regras de negócio e validações
├── repository/    # Abstração do banco de dados (Spring Data JPA)
├── domain/        # Entidades de domínio mapeadas para o banco
├── requests/      # DTOs para entrada e atualização de dados
├── handler/       # Tratamento global de exceções
└── exception/     # Classes de exceção personalizadas
```

---

## 🚀 Endpoints da API

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/animes` | Lista todos os registros (com suporte a paginação) |
| `GET` | `/animes/find?name=...` | Busca registros filtrando por nome |
| `GET` | `/animes/{id}` | Busca um registro por ID |
| `POST` | `/animes` | Cadastra um novo registro |
| `PUT` | `/animes` | Atualiza um registro existente |
| `DELETE` | `/animes/{id}` | Remove um registro por ID |

---

## 💻 Como Executar o Projeto Localmente

### Pré-requisitos
* **Java 11** ou superior instalado
* **Git** instalado

### Passo a Passo para Iniciar a Aplicação

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/f-gap/SpringBoot2Essentials-API.git](https://github.com/f-gap/SpringBoot2Essentials-API.git)
   ```

2. **Entrar no diretório do projeto:**
   ```bash
   cd SpringBoot2Essentials-API
   ```

3. **Executar a aplicação:**
    * **Windows (PowerShell / CMD):**
      ```bash
      .\mvnw.cmd spring-boot:run
      ```
    * **Linux / macOS:**
      ```bash
      ./mvnw spring-boot:run
      ```

4. A aplicação estará ativa em `http://localhost:8080`.

---

## 📖 Passo a Passo: Como Usar a API

Você pode testar a API utilizando um cliente HTTP como **Postman**, **Insomnia** ou diretamente pelo terminal via **cURL**.

### 1️⃣ Cadastrar um novo registro (POST)
Envie uma requisição HTTP `POST` para criar um registro na base de dados.

* **URL:** `http://localhost:8080/animes`
* **Corpo da requisição (JSON):**
```json
{
  "name": "Naruto"
}
```
* **Exemplo via cURL:**
```bash
curl -X POST http://localhost:8080/animes \
  -H "Content-Type: application/json" \
  -d '{"name": "Naruto"}'
```

---

### 2️⃣ Listar todos os registros (GET)
Retorna a lista de registros cadastrados (suporta paginação).

* **URL:** `http://localhost:8080/animes`
* **Exemplo via cURL:**
```bash
curl -X GET http://localhost:8080/animes
```

---

### 3️⃣ Buscar por ID (GET)
Retorna os detalhes de um registro específico pelo seu identificador.

* **URL:** `http://localhost:8080/animes/1`
* **Exemplo via cURL:**
```bash
curl -X GET http://localhost:8080/animes/1
```

---

### 4️⃣ Buscar por Nome (GET)
Filtra os registros pelo nome informado na *query string*.

* **URL:** `http://localhost:8080/animes/find?name=Naruto`
* **Exemplo via cURL:**
```bash
curl -X GET "http://localhost:8080/animes/find?name=Naruto"
```

---

### 5️⃣ Atualizar um registro (PUT)
Atualiza os dados de um registro existente.

* **URL:** `http://localhost:8080/animes`
* **Corpo da requisição (JSON):**
```json
{
  "id": 1,
  "name": "Naruto Shippuden"
}
```
* **Exemplo via cURL:**
```bash
curl -X PUT http://localhost:8080/animes \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Naruto Shippuden"}'
```

---

### 6️⃣ Remover um registro (DELETE)
Exclui um registro da base de dados pelo seu ID.

* **URL:** `http://localhost:8080/animes/1`
* **Exemplo via cURL:**
```bash
curl -X DELETE http://localhost:8080/animes/1
```