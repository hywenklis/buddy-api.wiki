# 🐾 Buddy API - Wiki

Bem-vindo à documentação técnica do **Buddy API**, a API que conecta abrigos e adotantes para promover a adoção responsável de animais! Esta wiki é o coração da colaboração – explore, aprenda e contribua! 🌟

---

## 🚀 Visão Geral

A **Buddy API** é uma aplicação backend construída com **Java** e **Spring Boot**, projetada para facilitar a adoção de pets. Nossa arquitetura é baseada em **Arquitetura em Camadas por Domínio**, inspirada em **Hexagonal** e **Clean Architecture**, com suporte a modelos legados (V1) e modernos (V2).

- **Status Atual**: Em evolução, com migrações em andamento.
- **Contribua**: [Abra uma issue](https://github.com/hywenklis/buddy-api/issues/new) ou veja os [débitos técnicos](#débitos-técnicos).

---

## 📋 Sumário Interativo

Clique nos links abaixo para explorar a wiki:

- [Arquitetura da Aplicação](#arquitetura)
- [Modelo de Dados e Evolução](#modelo-de-dados)
- [Integrações (Manager API)](#integrações)
- [Débitos Técnicos e Evoluções](#débitos-técnicos)
- [Como Contribuir](#como-contribuir)
- [Feedback e FAQ](#feedback)

---

## 🌐 Navegação Visual

### Arquitetura
![Arquitetura](https://via.placeholder.com/400x200?text=Diagrama+Arquitetura)  
[Detalhes da Arquitetura](#arquitetura) | Veja o [diagrama interativo](#diagrama-arquitetura).

### Modelo de Dados
![Modelo V2](https://via.placeholder.com/400x200?text=Modelo+V2)  
[Explore o Modelo V2](#modelo-de-dados) | Confira a [migração](#migração).

### Integrações
![Fluxo Manager API](https://via.placeholder.com/400x200?text=Fluxo+Manager+API)  
[Saiba mais](#integrações) | Teste no [Swagger](#swagger).

### Débitos Técnicos
![Débitos](https://via.placeholder.com/400x200?text=Débitos+Técnicos)  
[Veja a lista](#débitos-técnicos) | [Contribua](#contribuir).

---

## 🔧 Seções Detalhadas

### Arquitetura
A arquitetura é um **monolito com separação por pacotes**, com o domínio no centro.  
[Diagrama Interativo](#diagrama-arquitetura):  
```mermaid
graph TD
    subgraph Camada_Adaptadores
        A[Camada Web @RestController]
        B[Integrações @FeignClient]
    end
    subgraph Camada_Dominio
        C[Domínio Serviços, Entidades]
    end
    subgraph Camada_Commons
        D[Infraestrutura Exceções, Configs]
    end
    A -->|Chama| C
    B -->|Implementa| C
    A -->|Depende| D
    B -->|Depende| D
    style A fill:#D6EAF8,stroke:#333
    style B fill:#D5F5E3,stroke:#333
    style C fill:#F9E79F,stroke:#333
    style D fill:#EAECEE,stroke:#333