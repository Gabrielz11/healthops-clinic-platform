# HealthOps SaaS — Sistema de Gestão Clínica

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=flat-square&logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=flat-square&logo=postgresql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.x-orange?style=flat-square&logo=rabbitmq)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=flat-square&logo=docker)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

> **HealthOps SaaS** é uma API backend desenvolvida em Java com Spring Boot para gestão clínica multi-tenant, permitindo que clínicas gerenciem pacientes, médicos, agendas e consultas em uma plataforma segura, escalável e preparada para evolução com mensageria, auditoria, IA e estoque hospitalar.

---
Em desenvolvimento

## 📋 Índice ( O início )

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Stack Técnica](#stack-técnica)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Como Executar](#como-executar)
- [Documentação da API](#documentação-da-api)
- [Testes](#testes)
- [Roadmap](#roadmap)
- [Licença](#licença)

---

## Sobre o Projeto

O **HealthOps SaaS** é um sistema de gestão clínica desenvolvido como projeto de portfólio backend em Java, simulando um produto SaaS real que poderia ser utilizado por múltiplas clínicas, consultórios e pequenos centros médicos dentro de uma única plataforma.

O projeto foi concebido para demonstrar domínio prático em desenvolvimento backend corporativo com Java moderno, abrangendo desde autenticação segura e regras de negócio complexas até mensageria assíncrona, multi-tenancy e testes automatizados.

### Por que este projeto é relevante?

Diferente de um CRUD simples, o HealthOps SaaS envolve problemas reais de sistemas corporativos:

- **Segurança** com JWT e controle de papéis por perfil
- **Multi-tenancy** para isolamento de dados entre clínicas
- **Regras de negócio** reais para gestão de consultas médicas
- **Mensageria assíncrona** com RabbitMQ para notificações
- **Banco de dados relacional** com migrações versionadas via Flyway
- **Testes automatizados** com JUnit 5, Mockito e Testcontainers
- **Containerização** com Docker e Docker Compose

---

## Funcionalidades

### v1.0 — Primeira versão

| Módulo | Funcionalidade |
|---|---|
| 🔐 Autenticação | Login com e-mail e senha, geração de token JWT |
| 🏥 Clínicas | Cadastro e gestão de clínicas (multi-tenant) |
| 👤 Usuários | Cadastro de usuários por clínica com perfis de acesso |
| 🧑‍⚕️ Pacientes | Cadastro, listagem, edição, busca e desativação |
| 👨‍⚕️ Médicos | Cadastro, listagem, edição, busca e desativação |
| 📅 Agenda Médica | Definição de horários disponíveis por médico |
| 📋 Consultas | Agendamento, cancelamento e reagendamento |
| 🔔 Notificações | Publicação de eventos no RabbitMQ (criação, cancelamento, reagendamento) |
| 📊 Dashboard | Indicadores gerenciais básicos da clínica |
| 📖 Documentação | Swagger/OpenAPI integrado |
| 🐳 Docker | Ambiente completo com Docker Compose |
| 🧪 Testes | Testes unitários e de integração |

### Perfis de acesso

| Perfil | Permissões |
|---|---|
| `ADMIN` | Acesso total à clínica |
| `MANAGER` | Gestão operacional e relatórios |
| `RECEPTIONIST` | Agendamentos, pacientes e consultas |
| `DOCTOR` | Visualização da própria agenda e consultas |

### Status de consulta

```
SCHEDULED → CONFIRMED → COMPLETED
                      ↘ NO_SHOW
SCHEDULED → CANCELLED
SCHEDULED → RESCHEDULED → (nova consulta criada)
```

---

## Stack Técnica

### Backend

| Tecnologia | Versão | Uso |
|---|---|---|
| Java | 21 | Linguagem principal |
| Spring Boot | 3.x | Framework principal |
| Spring Web | — | API REST |
| Spring Security | — | Autenticação e autorização |
| Spring Data JPA | — | Persistência de dados |
| Bean Validation | — | Validação de DTOs |
| Lombok | — | Redução de boilerplate |
| MapStruct | — | Mapeamento de objetos |
| Flyway | — | Migrações de banco de dados |

### Infraestrutura

| Tecnologia | Versão | Uso |
|---|---|---|
| PostgreSQL | 16 | Banco de dados principal |
| RabbitMQ | 3.x | Mensageria assíncrona |
| Docker | — | Containerização |
| Docker Compose | — | Orquestração local |

### Segurança

| Tecnologia | Uso |
|---|---|
| JWT (JSON Web Token) | Autenticação stateless |
| BCrypt | Hash de senhas |

### Documentação

| Tecnologia | Uso |
|---|---|
| Swagger / OpenAPI 3 | Documentação interativa da API |

### Testes

| Tecnologia | Uso |
|---|---|
| JUnit 5 | Framework de testes |
| Mockito | Mocks e stubs |
| Spring Boot Test | Testes de integração |
| Testcontainers | Infraestrutura real em testes |

---

## Arquitetura

O projeto segue uma **arquitetura em camadas** com organização modular por domínio de negócio.

```
src/main/java/com/healthops
│
├── config              # Configurações gerais (CORS, Beans, etc.)
├── security            # JWT, filtros e configuração do Spring Security
├── common              # Classes utilitárias e compartilhadas
│
├── clinic              # Módulo de clínicas (multi-tenant)
├── user                # Módulo de usuários e autenticação
├── patient             # Módulo de pacientes
├── doctor              # Módulo de médicos
├── appointment         # Módulo de consultas e agenda
├── notification        # Módulo de notificações (RabbitMQ)
├── dashboard           # Módulo de indicadores e relatórios
└── audit               # Módulo de auditoria de ações
```

Cada módulo segue a seguinte estrutura interna:

```
patient
├── controller      # Endpoints REST
├── dto             # Objetos de transferência de dados
├── entity          # Entidades JPA
├── repository      # Interfaces de persistência
├── service         # Regras de negócio
├── mapper          # Conversão entity ↔ DTO (MapStruct)
└── exception       # Exceções do domínio
```

### Multi-tenancy

O isolamento de dados entre clínicas é feito via coluna `clinic_id` nas tabelas principais. Todas as operações são filtradas pelo contexto da clínica autenticada no token JWT.

---

## Pré-requisitos

Certifique-se de ter instalado:

- [Java 21+](https://adoptium.net/)
- [Maven 3.9+](https://maven.apache.org/)
- [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/)

---

## Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/healthops-clinic-platform.git
cd healthops-clinic-platform
```

### 2. Suba a infraestrutura com Docker Compose

```bash
docker-compose up -d
```

Isso irá subir os seguintes containers:

| Container | Porta | Descrição |
|---|---|---|
| `postgres` | `5432` | Banco de dados PostgreSQL |
| `rabbitmq` | `5672` / `15672` | Broker de mensagens + Management UI |
| `app` | `8080` | Aplicação Java Spring Boot |

### 3. Acesse a aplicação

| Recurso | URL |
|---|---|
| API Base | `http://localhost:8080/api/v1` |
| Swagger UI | `http://localhost:8080/swagger-ui.html` |
| RabbitMQ UI | `http://localhost:15672` (guest/guest) |

### 4. Executar localmente (sem Docker para a app)

```bash
# Suba apenas o banco e o RabbitMQ
docker-compose up -d postgres rabbitmq

# Execute a aplicação
./mvnw spring-boot:run
```

---

## Documentação da API

A documentação interativa está disponível via **Swagger UI** em:

```
http://localhost:8080/swagger-ui.html
```

Principais endpoints:

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Autenticação e geração de token JWT |
| `POST` | `/api/v1/clinics` | Cadastro de nova clínica |
| `GET` | `/api/v1/patients` | Listagem de pacientes da clínica |
| `POST` | `/api/v1/patients` | Cadastro de paciente |
| `GET` | `/api/v1/doctors` | Listagem de médicos da clínica |
| `POST` | `/api/v1/doctors` | Cadastro de médico |
| `GET` | `/api/v1/schedules` | Consulta de agenda médica |
| `POST` | `/api/v1/appointments` | Agendamento de consulta |
| `PATCH` | `/api/v1/appointments/{id}/cancel` | Cancelamento de consulta |
| `PATCH` | `/api/v1/appointments/{id}/reschedule` | Reagendamento de consulta |
| `GET` | `/api/v1/dashboard` | Indicadores da clínica |

---

## Testes

Execute a suíte de testes completa:

```bash
./mvnw test
```

Exemplos de casos de teste cobertos:

- ✅ Login com credenciais válidas e inválidas
- ✅ Cadastro e validação de paciente
- ✅ Cadastro e validação de médico
- ✅ Agendamento de consulta
- ✅ Bloqueio de conflito de horário
- ✅ Cancelamento e reagendamento de consulta
- ✅ Publicação de evento no RabbitMQ
- ✅ Isolamento de dados por clínica (multi-tenant)

---

## Roadmap

### v1.0 — MVP ✅
- [x] Autenticação JWT
- [x] Multi-tenancy por clínica
- [x] Gestão de pacientes e médicos
- [x] Agenda e agendamento de consultas
- [x] Notificações com RabbitMQ
- [x] Dashboard básico
- [x] Swagger e Docker

### v2.0 — Evolução Planejada 🔜
- [ ] Prontuário básico (sintomas, diagnóstico, conduta)
- [ ] Faturamento e controle de pagamentos
- [ ] Cadastro de convênios e planos de saúde
- [ ] Upload de documentos e exames
- [ ] Auditoria completa de eventos do sistema
- [ ] Integração com IA para resumo de atendimento
- [ ] Módulo de estoque hospitalar

---

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).

---
<p align="center">
  Desenvolvido como projeto de portfólio backend em Java · HealthOps SaaS
</p>
