# Gerar Build para Produção

### Primeira Etapa

Gerar o build na branch de pre-production 
Comando: `npm run build:prod -- --base-href /GerenciamentoDeGastos/`
<img width="1357" height="355" alt="image" src="https://github.com/user-attachments/assets/be864cde-458b-437a-a6b5-e0c3d3c75f24" />

### Segunda Etapa

Vai ser gerado arquivos e a pasta /browser dentro da pasta /docs, deve se selecionar todos os arquivos, exceto aqueles que já estão na raiz da pasta docs e colar na raiz da pasta e excluir a pasta /browser estando vazia.

<img width="323" height="236" alt="image" src="https://github.com/user-attachments/assets/bb2fba76-193e-4b35-8e19-4251f943980b" />

### Terceira Etapa

Após completar a segunda etapa, apenas faça o commit e atualize a branch.

<img width="1119" height="214" alt="image" src="https://github.com/user-attachments/assets/97e8c73b-d8de-4664-9016-4954b89e4d2a" />

Faça um PR da pre-production -> production