# Levantamento de Requisitos

## Objetivo

Desenvolver um aplicativo para controle de contas domésticas, substituindo o uso de anotações em papel por um sistema simples, organizado e de fácil utilização.

---

# Requisitos Funcionais

## RF01 - Cadastro de Contas

O sistema deve permitir o cadastro de contas contendo as seguintes informações:

- Descrição;
- Valor;
- Data de vencimento;
- Categoria;
- Fixa (Sim/Não);
- Parcelada (Sim/Não);
- Parcela atual (quando parcelada);
- Total de parcelas (quando parcelada);
- Data do pagamento (opcional);
- Observações (opcional).

---

## RF02 - Gerenciamento de Contas

O sistema deve permitir que o usuário:

- Cadastre contas;
- Edite contas;
- Exclua contas;
- Visualize todas as contas;
- Visualize apenas contas pendentes;
- Visualize apenas contas pagas;
- Marque uma conta como paga;
- Marque uma conta como pendente;
- Pesquise contas pela descrição;
- Filtre contas por mês.

---

## RF03 - Autenticação

O sistema deve possuir autenticação por usuário.

Cada usuário deverá possuir:

- Login;
- Senha.

---

## RF04 - Isolamento de Dados

Cada usuário poderá acessar apenas seus próprios dados.

O sistema deve impedir que um usuário:

- Visualize contas de outro usuário;
- Edite contas de outro usuário;
- Exclua contas de outro usuário.

Todas as contas deverão estar vinculadas ao usuário proprietário.

---

## RF05 - Categorias

O sistema deve permitir que cada usuário:

- Cadastre categorias;
- Edite categorias;
- Exclua categorias;
- Visualize apenas suas próprias categorias.

Cada conta deverá estar vinculada a uma categoria.

---

## RF06 - Dashboard

Ao acessar o sistema, o usuário deverá visualizar:

- Valor total das contas pendentes;
- Valor total das contas pagas;
- Quantidade de contas pendentes;
- Quantidade de contas pagas;
- Próximas contas a vencer;
- Contas vencidas;
- Botão para cadastrar uma nova conta.

O dashboard deverá exibir apenas informações do usuário autenticado.

---

## RF07 - Histórico

O sistema deverá permitir consultar meses anteriores.

O usuário poderá:

- Selecionar um mês e um ano;
- Visualizar todas as contas do período;
- Visualizar contas pagas;
- Visualizar contas pendentes;
- Visualizar contas atrasadas;
- Visualizar o total gasto no mês.

O histórico deverá permanecer disponível após o pagamento das contas.