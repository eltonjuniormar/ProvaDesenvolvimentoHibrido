# Catalogo - Prova A2 de Desenvolvimento Hibrido

App Expo herdado de outra equipe. Ele lista produtos da API https://dummyjson.com/products,
mostra o detalhe de cada produto com avaliacoes salvas no Firebase (Firestore) e permite favoritar.
A equipe saiu e o app nao roda mais.

## Aluno

- Nome: Elton Martins Junior
- Matricula: 1250113764

## Como rodar

```bash
npm install
npx expo start
```

Depois abra no navegador (tecla `w`), no emulador Android (tecla `a`) ou no Expo Go pelo QR Code.

## Questao 1 - Defeitos que impediam o app de funcionar

| Arquivo | O que estava errado | Como corrigi |
|---|---|---|
| App.js | Importava `ProdutoScreen`, arquivo que nao existe. O app nem abria. | Troquei o import para `DetalheScreen`. |
| App.js | O `NavigationContainer` nao estava dentro do `FavoritosProvider`, entao os favoritos nao funcionavam e o app quebrava ao abrir. | Envolvi o `NavigationContainer` com `<FavoritosProvider>`. |
| ListaScreen.js | Enviava `id` para a tela de detalhe, mas a tela de detalhe esperava `produtoId`. O detalhe ficava preso no carregando. | Passei a enviar `{ produtoId: item.id }`. |

## Questao 2 - Avaliacoes no Firebase

- ID do meu projeto Firebase:

## Questao 4 - Problemas escondidos

| Arquivo | Problema | Risco | Como corrigi |
|---|---|---|---|
| | | | |
