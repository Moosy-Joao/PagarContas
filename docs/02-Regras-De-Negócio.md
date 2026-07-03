# Regras de Negócio

## RN01 - Descrição obrigatória

Toda conta deve possuir uma descrição.

---

## RN02 - Valor válido

O valor da conta deve ser maior que zero.

---

## RN03 - Proprietário da conta

Toda conta deve pertencer a um usuário.

---

## RN04 - Categoria obrigatória

Toda conta deve estar vinculada a uma categoria.

---

## RN05 - Data de vencimento obrigatória

Toda conta deve possuir uma data de vencimento.

---

## RN06 - Contas parceladas

Quando uma conta for parcelada:

- A parcela atual é obrigatória;
- O total de parcelas é obrigatório;
- A parcela atual deve ser maior ou igual a 1;
- A parcela atual não pode ser maior que o total de parcelas.

---

## RN07 - Contas não parceladas

Quando uma conta não for parcelada:

- A parcela atual deve permanecer vazia;
- O total de parcelas deve permanecer vazio.

---

## RN08 - Registro de pagamento

Ao marcar uma conta como paga, a data de pagamento deve ser registrada.

---

## RN09 - Cancelamento de pagamento

Ao desmarcar uma conta como paga, a data de pagamento deve ser removida.

---

## RN10 - Cálculo do status

O status da conta deve ser calculado automaticamente pelo sistema e não poderá ser informado manualmente pelo usuário.

As regras para definição do status são:

- **Paga:** quando a conta possuir uma data de pagamento registrada.
- **Atrasada:** quando a conta não possuir data de pagamento e a data de vencimento for anterior à data atual.
- **Pendente:** quando a conta não possuir data de pagamento e a data de vencimento for igual ou posterior à data atual.

Em qualquer momento, uma conta poderá possuir apenas um dos seguintes status:

- Pendente;
- Paga;
- Atrasada.

---

## RN11 - Isolamento de dados

Um usuário poderá visualizar, cadastrar, editar e excluir apenas as próprias contas.

---

## RN12 - Categorias

Um usuário poderá visualizar, cadastrar, editar e excluir apenas as próprias categorias.
