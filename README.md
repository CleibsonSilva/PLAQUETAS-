# Leuco: Correria nas Veias — V2.0
Jogo educativo sobre o sistema circulatório.

## Regras para as próximas atualizações
- O nome do jogo é "Leuco: Correria nas Veias". A sigla usada nas primeiras versões foi um engano e não deve voltar.
- Personagem: Leuco, um glóbulo branco. Trajes sempre originais.

## Publicação
Envie todos os arquivos para a raiz do GitHub Pages.

## Ligar o ranking online
1. Em console.firebase.google.com, crie um projeto e depois um "Realtime Database".
2. Na aba Regras, cole o texto abaixo e publique.
3. Copie o endereço do banco para `config.js` e envie o arquivo ao GitHub.

```json
{"rules":{"ranking":{".read":true,".indexOn":["score"],"$id":{".write":"!data.exists()",
".validate":"newData.hasChildren(['name','score','stars','acc']) && newData.child('name').isString() && newData.child('name').val().length <= 24 && newData.child('score').isNumber() && newData.child('score').val() <= 100000"}}}}
```
O ranking é público: peça aos alunos que usem apelido, não o nome completo.
