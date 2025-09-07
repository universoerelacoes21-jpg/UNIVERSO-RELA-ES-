

---

🚀 Prompt otimizado para gerar o projeto

Você é um arquiteto de software e deve gerar automaticamente um projeto completo inspirado no site de streaming Brasil Paralelo, sem copiar textos, imagens ou marca registrada. O projeto deve ser escalável, modular e pronto para deploy.

Crie um sistema com as seguintes camadas:

FRONTEND
- Framework: Next.js (React, TypeScript, SSR/SSG habilitado).
- UI: Tailwind CSS + shadcn/ui.
- Funcionalidades: 
  - Home com carrossel de destaques.
  - Catálogo de vídeos (grid, filtros e busca).
  - Página de vídeo com player HLS, trailer para não-assinantes e descrição.
  - Autenticação (login, registro, recuperação de senha).
  - Área do usuário (perfil, favoritos, histórico).
  - Área pública com SEO otimizado e sitemap.
- PWA habilitado (manifest.json + service worker).
- Dark/light mode.

BACKEND
- Framework: NestJS (Node.js, TypeScript).
- Banco de dados: PostgreSQL (TypeORM).
- Cache: Redis.
- Funcionalidades:
  - CRUD de usuários, vídeos, séries, categorias, assinaturas.
  - Autenticação JWT + refresh token.
  - Sistema de assinatura integrado com Stripe (planos mensal/anual, webhooks).
  - API RESTful segura com validações.
  - Rotas protegidas por roles (user/admin).
  - Upload de vídeos para S3 (ou storage compatível).
  - Geração de links de streaming HLS assinados.
  - Analytics básico (visualizações, retenção).
- Testes com Jest.

ADMIN/CMS
- Painel admin separado dentro do frontend (rota /admin).
- Login restrito a role=admin.
- Gerenciamento de vídeos, categorias, usuários e assinaturas.

INFRA
- Docker + docker-compose (frontend, backend, postgres, redis, nginx reverse proxy).
- CI/CD configurado (GitHub Actions).
- Deploy pronto para Vercel (frontend) e Docker (backend).
- Configuração de variáveis de ambiente (.env.example).

INSTRUÇÕES DE GERAÇÃO
1. Gere a estrutura de diretórios para `frontend/` (Next.js) e `backend/` (NestJS).
2. Em cada parte, já configure:
   - scripts de inicialização,
   - dependências principais,
   - setup do banco (migrations),
   - configuração de autenticação,
   - setup do Stripe sandbox.
3. Adicione exemplos iniciais:
   - 3 vídeos fictícios,
   - 2 categorias,
   - 1 usuário admin,
   - 1 plano de assinatura mensal.
4. Inclua README inicial em cada pasta explicando:
   - como rodar localmente,
   - como configurar variáveis,
   - como fazer build/deploy.

Saída esperada
- Estrutura completa do projeto (arquivos e diretórios) pronta para copiar e usar.
- Código inicial dos principais arquivos (frontend e backend).
- Arquivo docker-compose configurado.
- Documentação mínima para rodar o MVP.

IMPORTANTE:  
Não copie textos, imagens ou marcas da Brasil Paralelo. Use apenas dados fictícios (exemplo: vídeos de natureza, história mundial ou ciência). O foco é replicar as funcionalidades técnicas e arquitetura.


---

👉 Esse prompt já é direto para geração de código e estrutura de projeto.
Se você colar em um gerador como o ChatGPT (modo code) ou no Cursor IDE, ele já começa a criar as pastas, arquivos, dependências e boilerplate do sistema.


