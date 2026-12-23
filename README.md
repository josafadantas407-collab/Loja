# Catálogo Express Logistics

O catálogo permite cadastrar produtos no painel administrativo, adicionar itens ao carrinho e receber pedidos em tempo real pelo Firestore.

## Configuração no Firebase

1. Abra o projeto `express-logistics-fe913` no Firebase Console.
2. Em **Authentication > Sign-in method**, habilite **E-mail/senha**.
3. Em **Authentication > Users**, crie o usuário que será usado no painel administrativo.
4. Em **Firestore Database**, crie o banco de dados e publique as regras de `firestore.rules`.
5. Hospede o arquivo HTML em um serviço com HTTPS, como GitHub Pages ou Firebase Hosting.

Somente usuários autenticados podem cadastrar, editar ou excluir produtos e administrar pedidos. Clientes podem consultar o catálogo e criar pedidos sem login.
