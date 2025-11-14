# Bem-vindo à Wiki do Buddy API!

Esta Wiki serve como a documentação técnica central para o projeto Buddy API. O objetivo é fornecer a todos os contribuidores, novos e antigos, uma compreensão clara da nossa arquitetura, fluxos de dados e decisões de design.

O `README.md` principal é nosso "cartão de visitas". **Esta Wiki é nosso manual de engenharia.**

## Navegação

Para entender o projeto, recomendamos a leitura na seguinte ordem:

1.  **[Arquitetura da Aplicação](https://github.com/hywenklis/buddy-api/wiki/Arquitetura-da-Aplicação)**
    * Uma visão de alto nível de como o projeto é estruturado (Arquitetura Hexagonal).
2.  **[Modelo de Dados e Evolução](https://github.com/hywenklis/buddy-api/wiki/Modelo-de-Dados-e-Evolução)**
    * Diagramas e explicações do nosso schema de banco de dados, incluindo a migração do V1 para o V2.
3.  **[Fluxo de Autenticação e Segurança](https://github.com/hywenklis/buddy-api/wiki/Fluxo-de-Autenticação-e-Segurança)**
    * Como o JWT, Cookies, Spring Security e detecção de origem funcionam juntos.
4.  **[Fluxo de Verificação de E-mail](https://github.com/hywenklis/buddy-api/wiki/Fluxo-de-Verificação-de-E-mail)**
    * Um mergulho profundo em nosso fluxo assíncrono de ponta a ponta, envolvendo Redis e integrações.
5.  **[Integrações (Manager API)](https://github.com/hywenklis/buddy-api/wiki/Integrações-(Manager-API))**
    * Como funciona nossa camada "Anti-Corrupção" para falar com APIs externas, incluindo cache de token.
6.  **[Débitos Técnicos e Evoluções](https://github.com/hywenklis/buddy-api/wiki/Débitos-Técnicos-e-Evoluções)**
    * Uma lista de melhorias planejadas e débitos técnicos que precisamos resolver.