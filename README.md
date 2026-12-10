# Materials Dashboard

Pacote para publicar o painel como site estático (ex.: Vercel).

Arquivos:
- index.html: o painel (página única)
- site.webmanifest: informações para instalar como app
- icons/: logo em SVG, PNGs de favicon (16, 32, 48), apple-touch-icon (180), ícones 192/512, maskable 512 e favicon.ico

Observação: o painel usa o banco embutido do Claude. Para publicar fora dele, é preciso trocar o acesso aos dados (ver a conversa do projeto).

## Firebase

1. No console do Firebase, ative **Authentication > Sign-in method > Anonymous**.
2. Em **Firestore Database > Regras**, cole o conteúdo de `firestore.rules` e publique.
3. As fotos ficam no próprio Firestore (coleção `fotos`), então o Storage não é necessário e não precisa de plano pago.

Sem o passo 1, o painel não consegue entrar no banco e mostra o estado offline.
