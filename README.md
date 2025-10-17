 🛒 Modelo Conceitual de E-commerce

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Objetivo do Desafio](#-objetivo-do-desafio)
- [Diagrama Conceitual](#️-diagrama-conceitual)
- [Entidades](#-entidades)
- [Relacionamentos](#-relacionamentos)
- [Refinamentos Implementados](#️-refinamentos-implementados)
- [Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [Como Utilizar](#-como-utilizar)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Próximos Passos](#-próximos-passos)
- [Autor](#-autor)

<br>

---

<br>

## 🎯 Sobre o Projeto

Este projeto apresenta um **modelo conceitual completo** para um sistema de e-commerce, desenvolvido utilizando a notação de Peter Chen (Modelo Entidade-Relacionamento). 

<br>

O diagrama foi elaborado com foco em representar de forma clara e precisa as entidades, relacionamentos e cardinalidades necessárias para a operação de uma plataforma de comércio eletrônico.

<br>

### ✨ Principais Características

- ✅ **7 entidades** principais inter-relacionadas
- ✅ **7 relacionamentos** com cardinalidades definidas
- ✅ **Refinamentos específicos** conforme solicitado no desafio
- ✅ **Formato XML** editável no Diagrams.net
- ✅ **Documentação completa** das regras de negócio

<br>

---

<br>

## 🎓 Objetivo do Desafio

O desafio consiste em criar um **esquema conceitual refinado** para cenário de E-commerce, com as seguintes especificações:

<br>

### 📋 Requisitos Principais

✅ **Cliente PJ e PF** → Uma conta pode ser Pessoa Jurídica (PJ) ou Pessoa Física (PF), mas não ambas simultaneamente

✅ **Pagamento** → O sistema deve permitir cadastro de múltiplas formas de pagamento por cliente

✅ **Entrega** → Implementar controle de status e código de rastreio para cada entrega

✅ **Chaves** → Cuidado especial com definição de Primary Keys (PK) e Foreign Keys (FK)

✅ **Formato** → Diagrama editável em formato .xml compatível com app.diagrams.net

<br>

---

<br>

## 🗂️ Diagrama Conceitual

### 🔍 Visão Geral do Modelo

![](C:\Users\Mr.%20Hunagy\AppData\Roaming\marktext\images\2025-10-16-18-04-48-image.png)

<br>

O modelo conceitual foi desenvolvido seguindo as melhores práticas de modelagem de dados, utilizando:

<br>

- 🔲 **Retângulos** → Representam entidades
- 🔶 **Losangos** → Representam relacionamentos  
- 🔢 **Cardinalidades** → Explícitas (1,1 / 0,N / 1,N) em cada conexão
- 🎨 **Cores consistentes** → Facilitam a leitura visual

<br>

---

<br>

## 📦 Entidades

O modelo é composto por **7 entidades principais**:

<br>

### 1️⃣ **Cliente**

Representa os usuários/compradores da plataforma, com suporte para:

- 👤 **Pessoa Física** → CPF, nome, data de nascimento
- 🏢 **Pessoa Jurídica** → CNPJ, razão social, nome fantasia

<br>

**🔑 Atributos principais:**

- `id_cliente` (PK)
- `tipo_cliente` (PF/PJ)
- `email`
- `telefone`
- `data_cadastro`

<br>

### 2️⃣ **Produto**

Itens disponíveis para comercialização no e-commerce.

<br>

**🔑 Atributos principais:**

- `id_produto` (PK)
- `nome_produto`
- `descricao`
- `preco`
- `categoria`
- `imagem_url`

<br>

### 3️⃣ **Pedido**

Núcleo transacional do sistema, registrando todas as compras.

<br>

**🔑 Atributos principais:**

- `id_pedido` (PK)
- `id_cliente` (FK)
- `data_pedido`
- `valor_total`
- `status_pedido` (aguardando, confirmado, enviado, entregue)

<br>

### 4️⃣ **Fornecedor**

Empresas e parceiros que abastecem o catálogo de produtos.

<br>

**🔑 Atributos principais:**

- `id_fornecedor` (PK)
- `razao_social`
- `cnpj`
- `contato`
- `endereco`

<br>

### 5️⃣ **Estoque**

Controle de disponibilidade e movimentação de produtos.

<br>

**🔑 Atributos principais:**

- `id_estoque` (PK)
- `id_produto` (FK)
- `quantidade_disponivel`
- `quantidade_reservada`
- `localizacao`

<br>

### 6️⃣ **Pagamento**

Gestão de transações financeiras com suporte a múltiplas formas de pagamento.

<br>

**🔑 Atributos principais:**

- `id_pagamento` (PK)
- `id_pedido` (FK)
- `forma_pagamento` (cartão crédito, débito, PIX, boleto)
- `status_pagamento` (pendente, aprovado, recusado)
- `valor_pago`
- `data_pagamento`

<br>

**💡 Refinamento:** Um cliente pode ter múltiplas formas de pagamento cadastradas.

<br>

### 7️⃣ **Entrega**

Informações de logística, rastreamento e status de envio.

<br>

**🔑 Atributos principais:**

- `id_entrega` (PK)
- `id_pedido` (FK)
- `codigo_rastreio`
- `status_entrega` (aguardando, em_transito, entregue, devolvido)
- `endereco_entrega`
- `data_envio`
- `data_entrega_prevista`
- `data_entrega_realizada`

<br>

**💡 Refinamento:** Implementação completa de rastreamento e controle de status.

<br>

---

<br>

## 🔗 Relacionamentos

O modelo estabelece **7 relacionamentos principais**:

<br>

| 🔄 Relacionamento | 📤 Origem  | 📥 Destino | 🔢 Cardinalidade | 📝 Descrição                                            |
| ----------------- | ---------- | ---------- | ---------------- | ------------------------------------------------------- |
| **Gera**          | Cliente    | Pedido     | (1,1) → (0,N)    | Um cliente pode gerar zero ou vários pedidos            |
| **Possui**        | Pedido     | Produto    | (0,N) → (1,N)    | Pedidos contêm produtos (tabela associativa necessária) |
| **Tem**           | Pedido     | Pagamento  | (1,1) → (1,1)    | Cada pedido possui um registro de pagamento             |
| **Registra**      | Pedido     | Entrega    | (1,1) → (1,N)    | Cada pedido gera informações de entrega                 |
| **Fornece**       | Fornecedor | Estoque    | (1,N) → (1,N)    | Fornecedores abastecem o estoque                        |
| **Realiza**       | Produto    | Estoque    | (1,1) → (1,N)    | Produtos têm controle de estoque                        |
| **Reposição**     | Fornecedor | Estoque    | (1,N) → (1,N)    | Movimentação de reabastecimento                         |

<br>

---

<br>

## ⚙️ Refinamentos Implementados

<br>

### 🔹 Cliente PJ e PF

Implementação de especialização para diferenciar tipos de cliente:

<br>

```
Cliente (Entidade Genérica)
    ├── Cliente_PF (herança)
    │   ├── cpf
    │   ├── rg
    │   └── data_nascimento
    └── Cliente_PJ (herança)
        ├── cnpj
        ├── razao_social
        ├── inscricao_estadual
        └── nome_fantasia
```

<br>

**📋 Regra de negócio:** Uma conta não pode ser simultaneamente PF e PJ (especialização exclusiva).

<br>

### 🔹 Múltiplas Formas de Pagamento

Criação de entidade associativa **Forma_Pagamento_Cliente**:

<br>

```
Cliente (1,1) ---- (0,N) Forma_Pagamento_Cliente (0,N) ---- (1,1) Tipo_Pagamento
```

<br>

Permite que cada cliente cadastre múltiplos cartões, contas bancárias e outras formas de pagamento.

<br>

### 🔹 Controle de Entrega

Atributos implementados na entidade **Entrega**:

<br>

- 📦 `codigo_rastreio` → Identificador único para tracking
- 📊 `status_entrega` → Enum (aguardando, em_transito, entregue, devolvido, extravio)
- 🚚 `transportadora` → Empresa responsável pela logística
- 📅 `data_entrega_prevista` e `data_entrega_realizada` → Controle de SLA

<br>

---

<br>

## 🛠️ Tecnologias Utilizadas

<br>

- **[Diagrams.net](https://app.diagrams.net)** → Ferramenta de modelagem de diagramas
- **Notação Peter Chen** → Modelo Entidade-Relacionamento clássico
- **Formato XML** → Garantia de portabilidade e editabilidade
- **GitHub** → Controle de versão e documentação

<br>

---

<br>

## 🚀 Como Utilizar

<br>

### 📋 Pré-requisitos

- Navegador web (para acesso ao app.diagrams.net)
- GitHub Desktop (para versionamento local)

<br>

### 🔽 Abrindo o Diagrama

1. Acesse **[app.diagrams.net](https://app.diagrams.net)**
2. Clique em **"Abrir arquivo existente"**
3. Selecione o arquivo `modelo-conceitual-ecommerce-completo.xml`
4. O diagrama será carregado e estará pronto para edição

<br>

### 📤 Exportando o Diagrama

<br>

**Para PNG/JPG:**

```
File → Export as → PNG/JPEG
```

**Para PDF:**

```
File → Export as → PDF
```

**Para SQL (próxima etapa):**

```
O modelo conceitual pode ser convertido em modelo lógico 
e posteriormente em scripts SQL.
```

<br>

---

<br>

## 📁 Estrutura de Arquivos

<br>

```
📦 ecommerce-modelo-conceitual
 ┣ 📂 assets
 ┃ ┗ 📜 diagrama-ecommerce.jpg
 ┣ 📜 modelo-conceitual-ecommerce-completo.xml
 ┣ 📜 Descricao-do-Desafio1.md
 ┗ 📜 README.md
```

<br>

---

<br>

## 🎯 Próximos Passos

<br>

- [ ] Converter modelo conceitual em modelo lógico
- [ ] Adicionar atributos detalhados em cada entidade
- [ ] Normalização até 3FN (Terceira Forma Normal)
- [ ] Criação de scripts SQL DDL
- [ ] Implementação de procedures e triggers
- [ ] Desenvolvimento de queries de consulta complexas

<br>

---

<br>

## 👨‍💻 Autor

<br>

**Desenvolvido por:** Hormy Soares Filho (Kiko)  
**GitHub:** [@KikoSoares-DataDriven](https://github.com/KikoSoares-DataDriven)  
**Especialização:** Automações, IA e Nocode, Power BI  
**Localização:** Rio Branco, Rio Grande do Sul, Brasil  

<br>

---

<br>

## 📝 Licença

<br>

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

<br>

---

<br>

## 📚 Referências

<br>

- [Notação de Peter Chen - Modelo ER](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
- [Normalização de Banco de Dados](https://www.devmedia.com.br/normalizacao-de-dados-teoria-e-pratica/29665)
- [Documentação Diagrams.net](https://www.diagrams.net/doc/)

<br>

---

### ⭐ Se este projeto foi útil, considere dar uma estrela no repositório!

<br>

**Feito com 💙 e ☕ por [KikoSoares-DataDriven](https://github.com/KikoSoares-DataDriven)**

</div>
