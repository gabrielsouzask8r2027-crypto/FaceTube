# FaceTube — base independente

**Slogan:** Sua criatividade vale dinheiro.

Esta é a primeira base web independente criada no repositório. Ela contém uma interface responsiva e navegável para:
- Feed inicial
- Studio com preparação local de rascunho
- Marketplace de influência (estrutura visual)
- Comunidades (estrutura visual)
- Redes conectadas (estado explicitamente não conectado)
- Ganhos do criador (estrutura visual)

## Estado real desta entrega

Esta versão é somente a camada inicial do aplicativo. Ela **não** possui ainda autenticação, banco de dados, upload persistente, publicação de vídeos, pagamentos, painel administrativo real ou integrações OAuth. Não informe aos usuários que as redes estão conectadas ou que pagamentos estão ativos.

## Abrir localmente

Abra `index.html` em um navegador ou publique os arquivos em uma hospedagem de site estático. Para testar o modo offline, sirva por HTTP/HTTPS (service workers não funcionam em `file://`).

## Próximas etapas técnicas

1. Configurar hospedagem independente e domínio.
2. Definir backend e banco de dados com regras de segurança.
3. Criar cadastro/login e perfis.
4. Implementar upload e armazenamento de mídia.
5. Integrar APIs oficiais de redes, conforme elegibilidade e permissões de cada plataforma.
6. Implementar pagamentos reais, webhooks e carteira.
7. Adicionar moderação, denúncias, privacidade e painel administrativo.

Integrações externas exigem credenciais próprias e consentimento do titular. Nunca coloque senhas ou chaves secretas no código do navegador.