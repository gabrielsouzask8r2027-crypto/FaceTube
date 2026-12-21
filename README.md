# FaceTube — Sua criatividade vale dinheiro

Projeto web independente do FaceTube, preservando a identidade visual de feed vertical com navegação flutuante.

## O que já está implementado

- Interface responsiva com feed vertical e navegação superior, lateral e inferior.
- Cadastro, login, logout e recuperação de senha pelo Supabase Auth.
- Perfis básicos criados automaticamente no cadastro.
- Publicação de vídeos MP4, WebM e MOV até 50 MB no Supabase Storage.
- Feed público de vídeos publicados.
- Curtidas e descurtidas persistentes.
- Comentários persistentes.
- Seguir e deixar de seguir criadores.
- Compartilhamento do link da página.
- Regras de segurança RLS nas tabelas e no armazenamento de mídia.

## O que ainda não está concluído

- Mensagens privadas em tempo real.
- Comunidades e grupos.
- Marketplace completo e campanhas pagas.
- Carteira, pagamentos reais e repasses a criadores.
- Integrações OAuth oficiais com Instagram, Facebook, TikTok, YouTube e outras redes.
- Ferramentas completas do Art Studio, moderação e painel administrativo.
- Testes finais de ponta a ponta e publicação pública confirmada.

As tabelas iniciais de campanhas, transações e conexões sociais já existem no banco, mas isso não significa que pagamentos ou redes externas estejam ativos.

## Tecnologia

- Front-end: HTML, CSS e JavaScript.
- Autenticação, banco de dados e armazenamento: Supabase.
- Hospedagem pública: GitHub Pages (a ativar nas configurações do repositório).

A chave Supabase usada no navegador é uma chave publicável. Nunca colocar chaves secretas ou service_role no front-end.

## Publicação

O repositório inclui um workflow em `.github/workflows/pages.yml`. No GitHub, abra **Settings → Pages** e selecione **GitHub Actions** como fonte. Depois, cada envio para a branch `main` dispara a publicação.

## Limites e segurança

- O bucket de vídeos é privado; o acesso usa URLs assinadas e políticas de Storage.
- Nunca pedir senhas de Instagram, Facebook ou outras plataformas dentro do FaceTube.
- Integrações sociais exigem aplicativos OAuth próprios, análise/aprovação das plataformas e permissões adequadas.
- Pagamentos só devem ser ativados depois de integrar um provedor, validar webhooks e testar o fluxo financeiro.
