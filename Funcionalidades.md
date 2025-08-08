# Documentação das Funcionalidades do Sistema Kitanda

## Visão Geral

A Kitanda é um sistema de gerenciamento para lojas online Open source que oferece diversas funcionalidades para administração de produtos, categorias, clientes, configurações da loja e outros aspectos do e-commerce.

Além disso, o Kitanda conta com integração nativa com o Asaas, uma plataforma de pagamentos que permite automatizar cobranças, acompanhar recebimentos e gerenciar transações financeiras de forma prática e segura.

## Telas e Funcionalidades - Painel Administrativo

### Menu Principal

- [Painel](#1-dashboard)
- [Produtos](#2-gerenciamento-de-produtos)
- [Vendas](#9-vendas)
- [Clientes](#3-gerenciamento-de-clientes)
- [Administração](#5-configurações)
- [Novidades](#6-gerenciamento-de-posts)
- [Minha Loja](#4-minha-loja)
- [Posts](#6-gerenciamento-de-posts)
- [Perfil](#7-configurações-de-conta)

---

### 1. Dashboard

- **Exibe métricas principais**:

  - Total de vendas
  - Vendas aguardando pagamento
  - Gráficos de desempenho por período
  - Total de clientes

---

### 2. Gerenciamento de Produtos

- **Listagem de produtos**:

  - Exibe nome, preço, status na vitrine e data de criação
  - Filtros por exibição e busca
  - Opção para marcar produtos para vitrine ("Sim"/"Não")
  - Exportação

- **Listagem de categorias**:

  - Mostra nome da categoria e data de criação

---

### 3. Gerenciamento de Clientes

- **Lista completa de clientes**:

  - Dados exibidos: Nome, Email, Telefone, CPF, Total de Pedidos, Primeira e Última Compra
  - Função de exportação

---

### 4. Minha loja

1. **Personalização da Loja**

   **Campos disponíveis**:

   - **Upload de logo**
   - **Nome da Loja**
   - **Redes Sociais**:

     - Instagram
     - Facebook
     - TikTok

   - **Informações de contato**:

     - Telefone
     - Site

   - **Mini Bio**

2. **Configuração de Endereço**

   **Campos obrigatórios**:

   - **CEP** (formato XXXXX-XXX)
   - **Logradouro** (nome da rua/avenida)
   - **Número**
   - **Complemento** (opcional)
   - **Bairro**
   - **Cidade**
   - **Estado**

3. **Integração Asaas (Gateway de Pagamentos)**

   **Configurações financeiras**:

   - **E-mail Asaas** (vinculado à conta de recebimentos)

---

### 5. Configurações

- **Personalização da Loja**:

  - Título da página
  - Descrição do site para SEO
  - Configurações de cores
  - Upload de logo
  - Limite de itens exibidos na vitrine

- **Cadastro de Usuários**:

  - Campos obrigatórios: Nome, Função, E-mail
  - Seleção de perfil/função do usuário
  - Opções de notificação por e-mail
  - Verificação de e-mail existente

- **Listagem de usuários cadastrados**:

  - Exibe nome, e-mail, telefone e função
  - Status de conta

---

### 4. Aparência

- **Customização visual**:

  - Cores principais
  - Cores de botões e hover
  - Configurações de carregamento
  - Tipografia e estilos de texto
  - Temas da Loja

- **Configuração do Rodapé**:

  - Links para Política de Privacidade e Perguntas Frequentes
  - Redes sociais (Facebook, Instagram, WhatsApp, etc.)
  - Informações de contato (telefone, e-mail)
  - Endereço físico

- **Gerenciamento de Política de Privacidade**:

  - Editor de política de privacidade

- **Criação e edição de páginas**:

  - Listagem de páginas existentes
  - Filtro por data de criação
  - Opção para criar novas páginas
  - Busca por título de página

---

### 6. Gerenciamento de Posts

- **Listagem de posts**:

  - Mostra título e data de publicação
  - Exportação

- **Listagem de categorias**:

  - Mostra nome da categoria e data de criação

---

### 7. Configurações de Conta

- **Redefinição de senha**:

  - Envio de e-mail para redefinição
  - Instruções para criar nova senha

---

### 8. Configurações de Webhook

- **Configuração de notificações**:

  - Ativação/desativação do webhook
  - Nome do webhook
  - E-mail para notificações (até 50 caracteres)
  - Configuração da fila de sincronização (Sequencial)

---

### 9. Vendas

**Estrutura da tabela:**

- **Pedido ID**: Identificador único da transação (ex: 080901)
- **Nome do Produto**: Produto vendido
- **Email**: Email do cliente
- **Status**: Situação atual do pedido
- **Valor**: Total da venda (formatado em R\$)
- **Método**: Forma de pagamento utilizada
- **Data Pedido**: Data e hora da transação
