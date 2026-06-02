# ☕ Sistema de Pedidos — Sorveteria

API REST para gerenciamento de pedidos de uma sorveteria, desenvolvida com **Spring Boot**.

-----

## 📋 Sobre o Projeto

Projeto acadêmico de back-end que simula o sistema de pedidos de uma sorveteria. A API permite criar, consultar, atualizar e remover pedidos, seguindo os princípios REST.

-----

## ✨ Funcionalidades

- ✅ CRUD completo de pedidos
- ✅ Endpoints REST documentados
- ✅ Arquitetura em camadas (Controller, Service, Repository)

-----

## 🛠️ Tecnologias

|Tecnologia |Uso                          |
|-----------|-----------------------------|
|Java       |Linguagem principal          |
|Spring Boot|Framework back-end           |
|Maven      |Gerenciamento de dependências|
|REST API   |Padrão de comunicação        |

-----

## 🚀 Como Rodar

### Pré-requisitos

- Java 17+
- Maven

### Passos

```bash
# Clone o repositório
git clone https://github.com/Angel0fTheNight/sorveteria_springboot_pedidos.git

# Entre na pasta
cd sorveteria_springboot_pedidos

# Execute com Maven
mvn spring-boot:run
```

A API estará disponível em `http://localhost:8080`

-----

## 📡 Endpoints

|Método|Rota           |Descrição             |
|------|---------------|----------------------|
|GET   |`/pedidos`     |Lista todos os pedidos|
|GET   |`/pedidos/{id}`|Busca pedido por ID   |
|POST  |`/pedidos`     |Cria novo pedido      |
|PUT   |`/pedidos/{id}`|Atualiza pedido       |
|DELETE|`/pedidos/{id}`|Remove pedido         |

-----

## 👨‍💻 Autor

**Cauan Augusto** — [GitHub](https://github.com/Angel0fTheNight) · [LinkedIn](https://linkedin.com/in/cauan-augusto198b48325)
