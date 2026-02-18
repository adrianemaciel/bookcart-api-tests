# 📘 BookCart API – Testes de API com Postman

## 🔎 Objetivo

Realizar testes exploratórios e funcionais na API pública [BookCart](https://bookcart.azurewebsites.net/swagger/index.html) utilizando o Postman, com o objetivo de validar:

- Status codes
- Comportamento dos endpoints
- Autenticação via Bearer Token
- Integridade das respostas

Base URL: https://bookcart.azurewebsites.net

---

## 📊 Sumário

| Endpoint                              | Método | Status | Resultado         |
| ------------------------------------- | ------ | ------ | ----------------- |
| /api/Book                             | GET    | 500    | ❌ Erro interno   |
| /api/Book/2                           | GET    | 200    | ✅ OK             |
| /api/Book                             | POST   | 401    | ❌ Não autorizado |
| /api/Book/2                           | DELETE | 401    | ❌ Não autorizado |
| /api/User/validateUserName/{userName} | GET    | 200    | ✅ OK             |
| /api/Book/GetCategoriesList           | GET    | 200    | ✅ OK             |

---

## 🧪 Resultados dos Testes

### 📚 1. Books

#### 🔹 GET – Listar todos os livros

**Endpoint**
GET /api/Book

**Resultado**

```
500 - Internal Server Error
```

**Status:** ❌ Falha  
**Observação:** Endpoint apresenta erro interno no servidor. Outros endpoints relacionados ao recurso Book estão funcionando, indicando falha isolada no método de listagem.

---

#### 🔹 GET – Buscar livro por ID

**Endpoint**
GET /api/Book/2

**Resultado**

```
200 - OK
```

**Status:** ✅ Sucesso  
**Observação:** Livro retornado corretamente quando informado ID válido.

---

#### 🔹 POST – Criar livro

**Endpoint**
POST /api/Book

**Resultado**

```
401 - Unauthorized
```

**Status:** ❌ Falha de autorização  
**Observação:** Mesmo utilizando Bearer Token válido, o endpoint retorna 401. Pode indicar:

- Token inválido
- Endpoint restrito a perfil específico (ex: Admin)
- Problema na configuração de autorização do backend

---

#### 🔹 DELETE – Deletar livro por ID

**Endpoint**
DELETE /api/Book/2

**Resultado**

```
401 - Unauthorized
```

**Status:** ❌ Falha de autorização  
**Observação:** Mesmo com autenticação via Bearer Token, operação não autorizada.

---

### 👤 2. User

#### 🔹 GET – Validar Username

**Endpoint**
GET /api/User/validateUserName/{userName}

**Resultado**

```
200 - OK
```

**Body retornado**

```
true
```

**Status:** ✅ Sucesso  
**Observação:** Endpoint funcional, valida corretamente existência do usuário.

---

### 🗂 3. Categorias

#### 🔹 GET – Listar categorias

**Endpoint**
GET /api/Book/GetCategoriesList

**Resultado**

```
200 - OK
```

**Status:** ✅ Sucesso  
**Observação:** Endpoint retorna corretamente a lista de categorias cadastradas.

## 🧠 Análise Técnica

- A API está operacional (alguns endpoints retornam 200).
- O endpoint `GET /api/Book` apresenta falha interna (500).
- Endpoints de modificação (POST e DELETE) estão protegidos e retornam 401 mesmo com token.
- Possível problema de autorização por perfil ou configuração incorreta de políticas de segurança.
- Evidência de falha isolada no método de listagem de livros.

---

## 🎯 Conclusão

Os testes demonstram:

- Capacidade de análise de status codes
- Validação de autenticação via JWT
- Teste exploratório estruturado
- Identificação de falhas isoladas
- Documentação técnica orientada a QA

### Ferramenta utilizada: **Postman**

### Tipo de teste: **Teste exploratório + funcional**
