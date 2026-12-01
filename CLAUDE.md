# gasto-mensal

PWA de controle de gastos mensais (index.html, sw.js, manifest, Firebase).

## Fluxo de trabalho: push automático

O dono do repositório pediu que toda alteração seja publicada sem pedir confirmação:

1. Depois de concluir cada mudança, rode `git pull --rebase` e depois `git add -A`.
2. Faça o commit com mensagem curta em português descrevendo o que mudou.
3. Rode `git push origin main` sem perguntar antes.
4. Se o push falhar (conflito, autenticação), pare e avise.

Ao alterar arquivos em cache pelo service worker (`sw.js`), aumente a versão do cache para que o app atualize nos aparelhos.
