# 🔗 short.ly

Um serviço de encurtamento de URLs desenvolvido com Java 25 e Spring Boot 4.

O sistema permite que usuários autenticados criem, gerenciem e acompanhem URLs encurtadas de forma simples e segura.
Além do redirecionamento para a URL original, a aplicação oferece funcionalidades como autenticação de usuários,
estatísticas de acesso, expiração de links e gerenciamento das URLs cadastradas.

## 🎯 Objetivo

Fornecer uma API REST que permita aos usuários:

- Criar uma conta e autenticar-se;
- Gerenciar suas próprias URLs encurtadas;
- Criar URLs curtas a partir de URLs originais;
- Redirecionar automaticamente para a URL original;
- Consultar informações sobre URLs cadastradas;
- Listar URLs cadastradas;
- Remover URLs;
- Acompanhar estatísticas de acesso.

---

# 📜 Requisitos Funcionais

## 👥 Módulo de Usuários

### RF01 — Cadastro de Usuário

O sistema deve permitir que um visitante crie uma conta.

---

### RF02 — Autenticação

O sistema deve permitir que um usuário autenticado acesse sua conta.

---

### RF03 — Consulta de Perfil

O sistema deve permitir que um usuário consulte seus próprios dados.

---

### RF04 — Atualização de Perfil

O sistema deve permitir que um usuário atualize suas informações cadastrais.

---

### RF05 — Alteração de Senha

O sistema deve permitir que um usuário altere sua senha.

---

### RF06 — Exclusão de Conta

O sistema deve permitir que um usuário exclua sua própria conta.

---

## 🔗 Módulo de URLs

### RF07 — Encurtar URL

O sistema deve permitir que um usuário autenticado informe uma URL e obtenha uma versão encurtada.

---

### RF08 — Redirecionar URL

Ao acessar uma URL encurtada válida, o sistema deve redirecionar automaticamente para a URL original.

---

### RF09 — Consultar URL

O sistema deve permitir consultar as informações de uma URL previamente cadastrada.

As informações devem incluir, no mínimo:

- URL original;
- URL encurtada;
- data de criação;
- status da URL.

---

### RF10 — Listar URLs

O sistema deve permitir listar todas as URLs pertencentes ao usuário autenticado.

---

### RF11 — Remover URL

O sistema deve permitir excluir uma URL encurtada.

Após sua remoção, ela não poderá mais ser utilizada para redirecionamentos.

---

### RF12 — Definir Expiração

O usuário poderá definir uma data ou período de validade para uma URL.

Após a expiração, ela deixará de realizar redirecionamentos.

---

### RF13 — Estatísticas

O sistema deve registrar os acessos realizados em cada URL.

Devem estar disponíveis, no mínimo:

- quantidade de acessos;
- data e hora do último acesso.

---

# 📊 Regras de Negócio

### RN01

Cada usuário deve possuir uma conta única.

### RN02

Cada URL encurtada deve possuir um identificador único.

### RN03

Cada URL pertence a um único usuário.

### RN04

Um usuário poderá gerenciar apenas as URLs de sua propriedade.

### RN05

Uma URL expirada não poderá realizar redirecionamentos.

### RN06

Uma URL removida não poderá ser recuperada.

### RN07

Todo acesso realizado com sucesso deve atualizar as estatísticas da URL.

### RN08

O sistema deve aceitar apenas URLs válidas.

---

# 📜 Requisitos Não Funcionais

### RNF01 — Usabilidade

O sistema deve possuir uma API simples e intuitiva.

### RNF02 — Desempenho

O redirecionamento deve ocorrer sem atrasos perceptíveis ao usuário.

### RNF03 — Disponibilidade

O sistema deve permanecer disponível para consulta e redirecionamentos durante seu período de operação.

### RNF04 — Integridade

Não podem existir duas URLs utilizando o mesmo identificador.

### RNF05 — Persistência

As informações cadastradas devem permanecer armazenadas até sua remoção ou expiração.

### RNF06 — Segurança

- O sistema deve aceitar apenas URLs válidas.
- O acesso às funcionalidades de gerenciamento deve exigir autenticação.
- Um usuário não poderá acessar recursos pertencentes a outro usuário.
- As credenciais dos usuários devem ser armazenadas de forma segura.

### RNF07 — Escalabilidade

O sistema deve suportar o crescimento da quantidade de usuários, URLs cadastradas e acessos sem degradação significativa
do serviço.

### RNF08 — Auditabilidade

As operações de cadastro, autenticação, criação, remoção e acesso às URLs devem ser registradas.

---

# Funcionalidades

## Usuários

- Cadastro de usuários
- Autenticação
- Consulta de perfil
- Atualização de perfil
- Alteração de senha
- Exclusão de conta

## URLs

- Encurtamento de URLs
- Redirecionamento automático
- Consulta de URLs
- Listagem de URLs
- Exclusão de URLs
- Expiração de URLs
- Estatísticas de acesso

---

# API

## Usuários

| Método | Endpoint             | Descrição          |
|--------|----------------------|--------------------|
| POST   | `/users`             | Cadastrar usuário  |
| POST   | `/auth/login`        | Autenticar usuário |
| GET    | `/users/me`          | Consultar perfil   |
| PUT    | `/users/me`          | Atualizar perfil   |
| PATCH  | `/users/me/password` | Alterar senha      |
| DELETE | `/users/me`          | Excluir conta      |

## URLs

| Método | Endpoint           | Descrição                        |
|--------|--------------------|----------------------------------|
| POST   | `/urls`            | Criar uma URL encurtada          |
| GET    | `/{shortCode}`     | Redirecionar para a URL original |
| GET    | `/urls`            | Listar URLs do usuário           |
| GET    | `/urls/{id}`       | Consultar URL                    |
| DELETE | `/urls/{id}`       | Remover URL                      |
| GET    | `/urls/{id}/stats` | Consultar estatísticas           |

---

# Tecnologias

- Java 25
- Spring Boot 4
- Maven

---

# Licença

Este projeto possui finalidade exclusivamente educacional.
