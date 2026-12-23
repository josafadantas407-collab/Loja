# Catálogo Express Logistics

Catálogo responsivo com produtos e categorias editáveis, carrinho, pedidos gravados no Firestore, fotos no Firebase Storage, importação/exportação CSV, personalização da loja e acesso administrativo.

## Ativar no Firebase

1. No projeto `express-logistics-fe913`, habilite **Authentication > Sign-in method > E-mail/senha** e crie o usuário `josafadantas407@gmail.com`. Não compartilhe a senha e não crie telas públicas de cadastro.
2. Crie/ative **Firestore Database** e **Storage** no console. O Storage pode solicitar a ativação de faturamento, conforme as condições atuais do Firebase.
3. Instale o Firebase CLI, autentique-se e execute `firebase deploy --only firestore:rules,storage,hosting` na pasta do repositório. As regras limitam alterações administrativas ao e-mail autorizado.
4. Use o endereço do Firebase Hosting para compartilhar o catálogo. O arquivo HTML também pode ser aberto diretamente no GitHub Pages.

O PIN `1818` é apenas uma etapa adicional da interface; ele não é segredo e não substitui a autenticação. A proteção real de produtos, configurações, fotos e pedidos é aplicada pelas regras do Firebase e pelo login do e-mail autorizado.

## Fotos, planilha e pedidos

- No painel, envie logomarca e fotos de produtos da galeria (JPG, PNG, WebP ou GIF com menos de 5 MB) ou informe uma URL HTTPS.
- Exporte os produtos como CSV, edite em uma planilha e importe o arquivo para atualizar os produtos existentes ou adicionar novos.
- Os pedidos são gravados na nuvem e aparecem em tempo real no painel. Para receber notificações do navegador, mantenha o painel aberto e permita avisos no dispositivo.
- Depois de gravar o pedido, o cliente pode abrir o WhatsApp `+55 91 99244-4054` com a mensagem preenchida e tocar em **Enviar**. O navegador não pode enviar mensagens automaticamente; automação sem a ação do cliente exige a WhatsApp Business Platform e um backend.
- No pagamento parcelado, a entrada é 50% e os 8% de juros são aplicados ao saldo restante.
