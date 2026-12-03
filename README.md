# Refund — Solicitação de reembolso

Projeto de estudo da [Rocketseat](https://www.rocketseat.com.br/), implementado por [Carlos Leonello](https://github.com/carlosleonello) para praticar eventos e manipulação do DOM com JavaScript.

O Refund permite montar uma lista de despesas para reembolso. Cada item exibe o nome, o ícone da categoria e o valor em reais. Ao adicionar ou remover uma despesa, a aplicação atualiza a quantidade de itens e o valor total.

## Como usar

1. Informe o nome da despesa, como **Almoço**.
2. Selecione uma categoria entre **Alimentação**, **Hospedagem**, **Serviços**, **Transporte** e **Outros**.
3. Digite o valor em centavos. Por exemplo, `3250` aparece no campo como **R$ 32,50**.
4. Clique em **Adicionar despesa**. O item aparece em **Minhas solicitações**, e o cursor volta ao campo de nome para o próximo lançamento.
5. Para excluir um item, clique no ícone de remoção ao lado do valor.

As despesas ficam na página durante o uso. Ao recarregá-la, a lista volta a ficar vazia.

## Como executar

Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/carlosleonello/refund-template-main.git
cd refund-template-main
```

Abra o arquivo `index.html` no navegador. O projeto funciona sem instalar dependências.

## Tecnologias e conceitos praticados

- **HTML** para estruturar o formulário e a lista de despesas.
- **CSS** com Flexbox e media queries para adaptar a interface a diferentes tamanhos de tela.
- **JavaScript** para tratar o envio do formulário, criar os itens da lista e recalcular o total.
- **Formatação monetária** com `toLocaleString()` para exibir valores em reais no padrão brasileiro.
- **Delegação de eventos** para tratar a remoção de qualquer despesa com um único listener de clique na lista.
