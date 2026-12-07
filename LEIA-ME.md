# NI — Nunes Invest | Private Academy

## Publicação na Vercel
1. Extraia o ZIP. Envie o conteúdo da pasta (incluindo `api`, `private`, `public`, `vercel.json`, `package.json`) para um repositório **privado** no GitHub.
2. Vercel > Add New > Project > importe esse repositório. Framework Preset: Other. Root Directory: raiz. Deixe o Output Directory conforme `vercel.json` (public). Não substitua a configuração por uma publicação estática: o login usa uma Function.
3. Na Vercel, em Storage/Marketplace, conecte Upstash Redis ao projeto (ou crie um Redis no https://console.upstash.com/ e copie as credenciais REST). Verifique se o ambiente Production contém um par completo de variáveis: `KV_REST_API_URL` e `KV_REST_API_TOKEN` (criadas pela integração Vercel), ou `UPSTASH_REDIS_REST_URL` e `UPSTASH_REDIS_REST_TOKEN`. Não precisa duplicar, renomear ou revelar as credenciais. Atualize o código no mesmo projeto para preservar as variáveis existentes.
4. Em Settings > Environment Variables, adicione `NI_ADMIN_PASSWORD` e `NI_STUDENT_PASSWORD` com as senhas escolhidas para Arthur Felix e Gustavo, respectivamente. Use as senhas combinadas ou, preferencialmente, senhas novas e fortes. Não publique credenciais no GitHub. A plataforma aceita somente esses dois nomes (sem distinção de maiúsculas/minúsculas).
5. Faça Deploy/Redeploy. Abra o domínio. Se o Redis ou as senhas estiverem ausentes, o login não abrirá acesso.

Alternativa pelo terminal: dentro da pasta extraída, `npx vercel` para vincular o projeto; configure as mesmas quatro variáveis no painel; depois `npx vercel --prod`. Não use apenas o upload de um HTML ou hospedagem estática.

## Funcionamento
- Arthur Felix: administrador e aluno. Gustavo: aluno. Não há cadastro público.
- Autenticação validada no servidor, conteúdo da academia servido somente mediante sessão válida. Cookie HttpOnly, Secure, SameSite Strict, expira em 12 horas; logout revoga a sessão. Limite de dez tentativas por usuário/IP a cada 15 minutos. Senhas ficam nas variáveis de ambiente, não no HTML.
- Progresso das 54 aulas por conta, armazenado no Redis. Diário fica apenas no navegador e separado por conta. Provas são corrigidas no navegador, não são certificação formal.
- Painel administrativo atualiza a cada 30 segundos. Online = último sinal há menos de 90 segundos com sessão válida. Sinais enviados apenas em aba visível e com interação recente (até 5 minutos); não mede atenção, nem reprodução do YouTube. A atividade mais recente é por conta, não por dispositivo. Se houver várias abas/dispositivos, a última sinalização prevalece.
- A tela de login avisa os membros sobre o registro de atividade. Não registra IP no painel, senhas digitadas, histórico de navegação externo ou anotações do diário. O limite de tentativas usa um hash de IP/nome com expiração. Dados de atividade/progresso permanecem no Redis até remoção pelo responsável. Não reutilize senhas que já utiliza em outros serviços. Para revogar sessões após trocar senhas, exclua as chaves de sessão com prefixo `ni:v1:session:` no Redis.
- Imagens locais reaproveitadas da versão anterior, novas ilustrações vetoriais de investimentos e marketing, emblema NI e animações CSS 3D. Os vídeos são externos; disponibilidade, incorporação e conteúdo podem mudar. Há link direto ao YouTube. Sem áudios sintetizados.

## Fontes de configuração
- https://vercel.com/docs/functions/runtimes/node-js
- https://vercel.com/docs/environment-variables
- https://upstash.com/docs/redis/howto/vercelintegration

Atenção: este pacote não cria a conta Vercel, o banco real ou as variáveis na sua conta. Configure antes de publicar. O teste local utiliza um simulador da API Redis; a integração real precisa ser validada depois de conectar o banco.
