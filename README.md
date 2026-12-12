# 🍺 Beer Stock API — DIO

API REST para gerenciamento de estoque de cervejas, desenvolvida a partir do projeto da Digital Innovation One (DIO), na Expert Class sobre testes unitários e TDD.

## 🎯 Objetivo

Desenvolver e validar funcionalidades de gerenciamento de estoque utilizando testes automatizados, aplicando conceitos de JUnit 5, Mockito e Hamcrest.

## 🚀 Funcionalidades

- Cadastro de cervejas.
- Consulta de cervejas pelo nome.
- Listagem de cervejas.
- Exclusão por identificador.
- Incremento de estoque.
- Decremento de estoque.
- Validação de regras de negócio e tratamento de exceções.

## 🛠️ Tecnologias utilizadas

- Java 17
- Spring Boot 2.7.18
- Maven
- JUnit 5
- Mockito
- Hamcrest
- H2 Database
- Lombok
- MapStruct

## 🧪 Testes automatizados

A suíte de testes foi executada com sucesso:

**23 testes executados, sem falhas ou erros.**

- 13 testes de serviço (`BeerServiceTest`).
- 9 testes de controller (`BeerControllerTest`).
- 1 teste de inicialização (`BeerstockApplicationTests`).

## ⚙️ Como executar

### Pré-requisitos

- JDK 17 ou superior.
- Git.
- IDE de sua preferência.

### Clonar o repositório

```bash
git clone https://github.com/Fabrijcs/beer_api_digital_innovation_one.git
```

Entre na pasta do projeto:

```bash
cd beer_api_digital_innovation_one
```

### Executar a aplicação

No Windows:

```bash
mvnw.cmd spring-boot:run
```

### Executar os testes

No Windows:

```bash
mvnw.cmd clean test
```

A API estará disponível em:

`http://localhost:8080/api/v1/beers`

## 📚 Referência do desafio

Projeto desenvolvido a partir da Expert Class da Digital Innovation One:

**Desenvolvimento de testes unitários para validar uma API REST de gerenciamento de estoques de cerveja.**

[Slides da aula](https://drive.google.com/file/d/1KPh19mvyKirorOI-UsEYHKkmZpet3Ks6/view?usp=sharing)

## 👨‍💻 Autor

**Joyne Alex**

Estudante de Análise e Desenvolvimento de Sistemas, com interesse em desenvolvimento Java, Backend e Quality Assurance.

---

Projeto desenvolvido para fins educacionais e de aprendizado.