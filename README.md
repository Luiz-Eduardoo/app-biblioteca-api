# Biblioteca API - Spring Boot (Back-End)

[![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.11-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-0A66C2)](#)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-educacional-lightgrey)](#-licença)

Projeto introdutório de **Desenvolvimento Web Back-End** com **Java + Spring Boot**, criado para demonstrar uma API REST simples no VS Code.

---

## 📚 Sumário

- [📌 Sobre o projeto](#-sobre-o-projeto)
- [✨ Destaques](#-destaques)
- [🧰 Tecnologias utilizadas](#-tecnologias-utilizadas)
- [🗂️ Estrutura do projeto](#-estrutura-do-projeto)
- [✅ Pré-requisitos](#-pré-requisitos)
- [🚀 Passo a passo no VS Code](#-passo-a-passo-no-vs-code)
- [🖼️ Screenshots](#-screenshots)
- [🧪 Executar testes](#-executar-testes)
- [🔍 Endpoints úteis](#-endpoints-úteis)
- [📚 Observações](#-observações)
- [👨‍🏫 Contexto acadêmico](#-contexto-acadêmico)
- [📄 Licença](#-licença)

---

🎯 Objetivo da atividade
Desenvolver uma API REST de Biblioteca Universitária utilizando Spring Boot, aplicando arquitetura em camadas e integração com banco de dados em memória (H2).

O projeto simula o fluxo real de uma aplicação back-end moderna:

Cliente → API → Banco de Dados → Resposta

Ao final da atividade, o(a) estudante deverá ser capaz de:

✔ criar e executar uma API Spring Boot no VS Code
✔ organizar o projeto em arquitetura em camadas (controller, service, repository, model)
✔ implementar operações CRUD
✔ simular regras de negócio (empréstimo e devolução)
✔ testar endpoints com ferramentas HTTP (Postman, Insomnia ou Thunder Client)
✔ documentar a execução com evidências visuais padronizadas

🧱 Escopo funcional obrigatório
A API deverá permitir as seguintes operações:

📘 Listar livros
🔎 Buscar livro por ID
➕ Cadastrar livro
✏ Atualizar livro
❌ Remover livro
📚 Simular empréstimo de livro
📥 Simular devolução de livro
🧪 Expor endpoint de teste para validar que a API está ativa

⚙️ Requisitos técnicos obrigatórios
O projeto deverá utilizar:

Java 17

Spring Boot

Maven (preferencialmente com Maven Wrapper)

Spring Web

Spring Data JPA

H2 Database

Lombok (opcional, porém recomendado)

Arquitetura em camadas

Estrutura mínima esperada do projeto:

biblioteca-api
│
├── controller
│   └── LivroController.java
│
├── service
│   └── LivroService.java
│
├── repository
│   └── LivroRepository.java
│
├── model
│   └── Livro.java
│
└── BibliotecaApiApplication.java
🚀 Guia de desenvolvimento (passo a passo)
Etapa 1 — Preparação do ambiente
Verifique a instalação do Java:

java -version
Versão esperada: Java 17

Instalar:

Visual Studio Code

Extension Pack for Java

Spring Boot Extension Pack

Etapa 2 — Criação do projeto
No VS Code:

1️⃣ Abrir a paleta de comandos

Ctrl + Shift + P
2️⃣ Executar:

Spring Initializr: Create a Maven Project
Configurações do projeto:

Language: Java
Group: com.facens
Artifact: biblioteca-api
Packaging: Jar
Java: 17

Dependências:

Spring Web

Spring Data JPA

H2 Database

Lombok

Spring Boot DevTools

Etapa 3 — Configuração do banco H2
No arquivo application.properties, configurar o banco em memória.

Resultado esperado:

✔ API executando com banco em memória
✔ Console do banco disponível em:

http://localhost:8080/h2-console
Etapa 4 — Modelagem da entidade
Criar a classe Livro contendo, no mínimo:

id

titulo

autor

emprestado

dataEmprestimo (ou campo equivalente)

Etapa 5 — Repositório
Criar a interface:

LivroRepository
Estendendo:

JpaRepository<Livro, Long>
Etapa 6 — Camada de serviço
Implementar LivroService contendo regras de negócio para:

CRUD completo

empréstimo de livro (não permitir emprestar livro já emprestado)

devolução de livro (não permitir devolver livro não emprestado)

Etapa 7 — Controller e endpoints
Criar LivroController com mapeamento base:

/livros
Endpoints obrigatórios:

GET    /livros
GET    /livros/teste
GET    /livros/{id}

POST   /livros

PUT    /livros/{id}

DELETE /livros/{id}

PUT    /livros/{id}/emprestar
PUT    /livros/{id}/devolver
Etapa 8 — Dados iniciais (recomendado)
Criar arquivo:

data.sql
Para inserir livros de exemplo automaticamente na inicialização da aplicação.

Etapa 9 — Execução da aplicação
Executar o projeto utilizando Maven Wrapper.

No terminal:

Windows:

.\mvnw.cmd spring-boot:run
Linux / macOS:

./mvnw spring-boot:run
Aplicação disponível em:

http://localhost:8080
Etapa 10 — Testes de cenário (obrigatórios)
Executar e evidenciar os seguintes fluxos:

📘 Consulta de catálogo

GET /livros
➕ Cadastro de livro

POST /livros
🔎 Consulta por ID

GET /livros/{id}
✏ Atualização

PUT /livros/{id}
📚 Empréstimo

PUT /livros/{id}/emprestar
📥 Devolução

PUT /livros/{id}/devolver
❌ Remoção

DELETE /livros/{id}
🧪 Critérios de avaliação
Serão considerados:

✔ Estrutura do projeto organizada em camadas
✔ Funcionamento correto dos endpoints
✔ Integração com banco H2 funcional
✔ Coerência das regras de negócio
✔ Qualidade da documentação no README
✔ Evidências visuais completas e legíveis

📦 Entregáveis
O(a) aluno(a) deverá entregar:

1️⃣ Link do repositório GitHub do projeto

2️⃣ Arquivo README.md contendo:

objetivo do projeto

tecnologias utilizadas

instruções de execução

endpoints disponíveis

exemplos de testes

3️⃣ Pasta screenshots/ contendo evidências obrigatórias

4️⃣ Código-fonte completo e funcional

🖼️ Evidências obrigatórias (screenshots)
Sugestão mínima de capturas:

estrutura do projeto no VS Code

aplicação executando no terminal

endpoint /livros/teste no navegador

listagem de livros

cadastro via Postman ou Insomnia

console H2 com tabela ou consulta

🚨 Regras importantes
A atividade é individual.

Entregas fora do prazo poderão sofrer desconto de nota.

O repositório deve estar acessível para correção.

Código copiado sem entendimento poderá ser desconsiderado na avaliação.

💡 Dica estratégica
Não foque apenas em “fazer funcionar”.

Procure compreender:

a responsabilidade de cada camada da aplicação

o fluxo completo entre cliente, API e banco de dados

como as regras de negócio são aplicadas no serviço

Quem domina essa base evolui com muito mais facilidade para validações, segurança e documentação de APIs nas próximas semanas. 🚀
