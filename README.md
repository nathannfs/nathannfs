<img src="assets/banner.png" alt="Nathan Ferreira Santos, Full-Stack Software Engineer" width="100%">

Sertãozinho, SP · aberto a trabalho remoto · [nathannfs.com](https://nathannfs.com) · [LinkedIn](https://www.linkedin.com/in/nathannfs) · nathann.santoss2@gmail.com

---

## Sobre

Trabalho com SaaS multi-tenant em produção, do modelo de dados ao contêiner que sobe. Hoje toco duas plataformas na OMD do Brasil.

Na primeira, um SaaS de gestão agrícola, escrevi o backend em NestJS, Prisma e PostgreSQL, com arquitetura em camadas de domínio, casos de uso e repositórios. Também containerizei a aplicação e escrevi o pipeline de deploy, o que permitiu tirar a plataforma do Google App Engine.

Na segunda, uma plataforma de telemetria de frotas, escrevi a estrutura inicial do projeto: o monorepo em Turborepo, a modelagem em Drizzle, o isolamento multi-tenant por Row Level Security aplicado por requisição e os dados geoespaciais em PostGIS. Hoje seis desenvolvedores trabalham sobre ela.

Antes de programar profissionalmente passei dois anos em engenharia elétrica e mecatrônica na indústria. É de onde vem meu interesse por telemetria, MQTT e dado de dispositivo.

## No que estou mexendo agora

- Migrando um SaaS de agendamento de Supabase para infraestrutura própria: VPS com Coolify, Postgres em contêiner, Next 16 e Drizzle, preservando o RLS via `SET LOCAL`.
- Estudando o que muda no isolamento de tenant quando o controle sai do PostgREST e passa a ser feito na borda da aplicação.

## Como eu trabalho

Algumas coisas que eu defendo em code review, para você saber no que está se metendo.

**Controle de acesso mora no banco.** Row Level Security em vez de confiar que toda query da aplicação lembrou do `where tenant_id`. Uma porta só, e ela falha alto se ninguém declarou o tenant:

```mermaid
flowchart LR
    W["Widget no site<br/>do cliente"] --> API["API HTTP"]
    A["Atendente<br/>WhatsApp"] --> API
    API --> D["Camada de domínio"]
    P["Painel<br/>Server Components"] --> D
    D --> T["withTenant()<br/>SET LOCAL app.current_tenant"]
    T --> PG[("PostgreSQL<br/>Row Level Security")]
```

O painel chama o domínio direto, sem dar a volta pela própria API por HTTP. O widget e o atendente passam pela API porque são clientes externos de verdade e precisam de contrato versionado. Uma implementação da regra, três consumidores.

**Invariante que o banco consegue garantir, o banco garante.** Overbooking, por exemplo, é constraint de exclusão no Postgres, não `if` no código da aplicação.

**Regra de negócio não sabe o que é HTTP.** É o que permite a mesma função servir a rota e o Server Component sem duplicar nada.

**Teste no que quebra caro:** regra de negócio, política de acesso, cálculo de disponibilidade. Não persigo cobertura.

**Migration é arquivo versionado**, nunca clique em painel. Foi o que deixou uma migração inteira de plataforma virar portabilidade em vez de reescrita.

**Documento a decisão, não o código.** O nome da função diz o que ela faz. O porquê de eu ter escolhido de propósito um caminho pior vai para o SPEC.

## Stack

| | |
|---|---|
| **Linguagens** | TypeScript, JavaScript, SQL |
| **Backend** | Node.js, NestJS, Fastify, Express, APIs REST, Prisma, Drizzle |
| **Frontend** | React, Next.js, Angular, TailwindCSS, React Query, React Hook Form, Zod |
| **Dados** | PostgreSQL, PostGIS, Row Level Security, Redis, MQTT |
| **Infra** | Docker, Docker Compose, Nginx, Caddy, GitHub Actions, DigitalOcean |
| **Testes** | Vitest, Playwright |
| **Arquitetura** | multi-tenancy, DDD, SOLID, RBAC, monorepo (Nx, Turborepo) |

## Projetos

### Público

**[portfolio-dev](https://github.com/nathannfs/portfolio-dev)** · Next.js 15, React 19, TypeScript, Drizzle, PostgreSQL

Meu portfólio, no ar em **[nathannfs.com](https://nathannfs.com)**. Não é página estática: os projetos ficam no Postgres e são editados por uma área administrativa com NextAuth, as traduções em pt-BR e inglês moram numa coluna aditiva (adicionar idioma não migra dado), e `sitemap`, `robots` e `llms.txt` são gerados a partir do banco.

### Privados

São produtos que eu vendo, por isso o código é fechado. Se quiser olhar qualquer um deles, me chama que eu libero seu acesso.

**Plataforma de agendamento multi-tenant** · Next.js, Drizzle, PostgreSQL, Docker

Cerca de 13 mil linhas. Isolamento por Row Level Security, com 16 políticas sobre 29 tabelas. Tem painel administrativo, widget para embutir em site de terceiro e API própria. Trava de overbooking feita com constraint de exclusão no Postgres. Roda em VPS com Docker Compose, proxy reverso e backup diário. Regras de negócio e políticas de acesso cobertas por testes em Vitest e Playwright.

**Atendente de WhatsApp com IA** · Node.js, TypeScript, WhatsApp Cloud API

Integração multi-tenant com a API oficial da Meta. Lê a mensagem do cliente, consulta serviços e horários por API e registra o agendamento durante a conversa.

**Gerador de currículos** · Next.js, PostgreSQL, Stripe

SaaS com cobrança em três moedas, roteamento entre Stripe e PIX conforme o país, e internacionalização com next-intl.

## Experiência

| Período | Onde | O quê |
|---|---|---|
| 2025 a hoje | OMD do Brasil | Desenvolvedor full-stack em duas plataformas SaaS |
| 2024 a 2025 | Drivetech | Analista de Inovação: web em Next.js, mobile em React Native, APIs em Fastify |
| 2022 a 2024 | Drivetech | Engenharia elétrica e mecatrônica, de estagiário a desenhista pleno |

**Formação:** pós-graduação em Engenharia de Software (Descomplica, 2025) e tecnólogo em Mecatrônica Industrial (Fatec Sertãozinho, 2023).

**Idiomas:** português nativo. Inglês avançado em leitura e escrita técnica, conversação intermediária.
