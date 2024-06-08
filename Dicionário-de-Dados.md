# Base de dados
A base de dados do sistema não deverá ser um SGBD, todas informações devem ser armazenadas em um único arquivo de extensão JSON com o nome _**contatos.json**_.
As informações devem ser armazenadas em forma de lista, onde cada índice da lista armazena os dados de um único contato.
## Estrutura da lista
Cada índice da lista possuem os seguintes campos separados por linha: 

| Nome | Tipo | Restrições | Descrição |
| ----------- | ----------- | ----------- |------------ |
| Nome | Varchar(100)| Mínimo 1 caracter, máximo 100 caracteres | Nome do contato|
| Email | Varchar(100)| Mínimo de 10 caracteres, máximo de 100 caracteres, deve conter 1 @ e 1 .com | Endereço de e-mail do contato| | 
| Telefones | Varchar(15) | Deve conter obrigatóriamente 15 caracteres | Número de telefone fixo do contato
| Celulares| Varchar(16)| Deve conter obrigatóriamente 16 caracteres | Número de telefone celular do contato| 


