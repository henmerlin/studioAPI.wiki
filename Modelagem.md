# Modelagem

## Domínio

### Agendamento Trabalho
- trabalhador: Usuário;
- trabalho : Trabalho;
- cliente : Cliente;
- status : Estado Trabalho;
- data;
- data fim;
- observações []: Observação;

### Trabalho
- nome;
- descrição;
- preço : Tabela de Preço;

### Tabela de Preço
- valor;
- data de criação;
- data de atualização;
- trabalho : Trabalho;
- criador : Usuário;

### Observação;
- conteúdo;
- data;
- usuário : Usuário;


### Estado Trabalho
- AGENDADO, CONCLUÍDO, CANCELADO_CLIENTE, CANCELADO_STUDIO;

## Sistema
### Usuário
- nome;
- e-mail;
- senha (hash);
