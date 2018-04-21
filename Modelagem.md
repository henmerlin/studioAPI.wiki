# Modelagem

## Domínio

### Trabalho

- trabalhador: Usuário;
- cliente : Cliente;
- status : Estado Trabalho;
- data;
- data fim;
- observações []: Observação;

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
