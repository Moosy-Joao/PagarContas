# Modelo de Domínio

## Objetivo

Este documento descreve as entidades que compõem o domínio do sistema **PagarContas**, seus relacionamentos e responsabilidades.

As entidades representam os principais conceitos do negócio e servem como base para a implementação do sistema.

---

# Entidades

Atualmente, o domínio é composto pelas seguintes entidades:

- Usuário
- Categoria
- Conta

---

# Usuário

## Responsabilidade

Representa uma pessoa autenticada no sistema.

Cada usuário possui acesso exclusivo às suas próprias informações.

### Atributos

- Id
- Nome
- Email
- SenhaHash
- CriadoEm
- AtualizadoEm

### Relacionamentos

Um usuário pode possuir:

- Várias contas;
- Várias categorias.

---

# Categoria

## Responsabilidade

Organizar as contas cadastradas pelo usuário.

### Atributos

- Id
- UsuarioId
- Nome
- CriadoEm
- AtualizadoEm

### Relacionamentos

Uma categoria:

- Pertence a um usuário;
- Pode estar associada a várias contas.

---

# Conta

## Responsabilidade

Representa uma despesa cadastrada pelo usuário.

Uma conta pode ser fixa ou parcelada e possui informações necessárias para seu acompanhamento até o pagamento.

### Atributos

- Id
- UsuarioId
- CategoriaId
- Descricao
- Valor
- DataVencimento
- DataPagamento
- EhFixa
- EhParcelada
- ParcelaAtual
- TotalParcelas
- Observacoes
- CriadoEm
- AtualizadoEm

### Relacionamentos

Uma conta:

- Pertence a um usuário;
- Pertence a uma categoria.

---

# Observações

Nesta primeira versão do domínio não existe uma entidade **Pagamento**.

O pagamento será representado pela propriedade **DataPagamento** da entidade **Conta**.

Caso o sistema evolua para suportar pagamentos parciais, estornos ou múltiplos pagamentos para uma mesma conta, uma entidade **Pagamento** poderá ser adicionada futuramente.
