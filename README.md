# Portal Contábil — Sistema de Gestão para Escritório de Contabilidade

> Projeto real, em desenvolvimento, de um portal/sistema de gestão para escritório de contabilidade, com **área do cliente** e **painel administrativo**, voltado também a marketing e captação de clientes.
>
> Esta vitrine de portfólio apresenta o projeto com **dados 100% fictícios**. Nenhum dado real de cliente, documento, contato ou credencial é exibido aqui.


---

## O problema

Escritórios de contabilidade pequenos e médios costumam atender clientes por canais dispersos — WhatsApp, e-mail, pastas de arquivos e planilhas. Isso gera:

- documentos perdidos ou enviados em versões duplicadas;
- cliente sem visibilidade do andamento das suas obrigações;
- retrabalho da equipe respondendo sempre as mesmas perguntas;
- captação de novos clientes sem um funil organizado.

## A solução

Um portal único onde o cliente acompanha sua vida contábil e a equipe do escritório gerencia a operação:

| Módulo | O que faz |
|---|---|
| **Login e perfis** | Acesso separado para cliente e equipe administrativa |
| **Dashboard** | Visão geral: pendências, vencimentos, documentos recentes e avisos |
| **Documentos** | Envio, organização e visualização de documentos (incl. PDF) |
| **Financeiro** | Acompanhamento de cobranças, honorários e status de pagamento |
| **Agenda** | Compromissos, prazos e lembretes de obrigações |
| **Chat / Mensagens** | Comunicação direta cliente ↔ escritório dentro do portal |
| **Notificações** | Alertas de prazos, novos documentos e respostas |
| **Perfil e serviços** | Dados do cliente e serviços contratados |
| **Blog / conteúdo** | Publicações para marketing de conteúdo |
| **Formulários e leads** | Captação de interessados com registro organizado |
| **Atendimento via WhatsApp** | Ponte para o canal que o cliente já usa |

## Stack técnica

- **TypeScript** em todo o projeto (front-end e back-end)
- **React** com hooks (`useState`, `useEffect`, `useMemo`, `useRef`)
- **TanStack React Query** (`useQuery`, `useMutation`, `useQueryClient`) para cache, sincronização e estado de servidor
- **Actions tipadas compartilhadas** entre cliente e servidor — o contrato da API é um tipo TypeScript importado dos dois lados (`import type { Actions } from "../../server/src/actions"`), o que elimina divergência entre front e back
- **Schema no servidor** definindo o modelo de dados
- **Upload e visualização de PDF** integrados à interface
- SDK da plataforma de hospedagem do projeto para recursos de interface e arquivos

## Arquitetura

```
portal-contabil/
├── client/
│   └── src/
│       └── App.tsx            # Aplicação React (área do cliente + painel admin)
└── server/
    └── src/
        ├── actions.ts         # Actions tipadas (contrato cliente ↔ servidor)
        └── schema.ts          # Modelo de dados
```

**Fluxo de dados:**

1. A interface React dispara consultas e mutações via React Query.
2. As chamadas usam as **actions tipadas** — o TypeScript valida em tempo de compilação o que entra e o que sai de cada operação.
3. O servidor executa a action sobre o **schema** de dados e devolve o resultado tipado.
4. O React Query atualiza o cache e a tela reage sem recarregamento manual.

Essa abordagem dá segurança de tipos de ponta a ponta: se um campo muda no servidor, o front-end acusa o erro antes de ir para produção.

## Prévia demonstrativa

A pasta [`previa/`](previa/) contém uma **prévia HTML estática** do sistema, como se estivesse no ar, com dados fictícios:

- **Dashboard** com indicadores e pendências
- **Documentos** com status de envio/análise
- **Financeiro** com cobranças e vencimentos
- **Agenda** com compromissos e prazos
- **Chat** cliente ↔ escritório

Basta abrir `previa/index.html` em qualquer navegador — não precisa de servidor nem de instalação.

## Como rodar (projeto original)

> O código original roda na plataforma do projeto, que abstrai build, banco de dados e deploy. Por isso não há `package.json`/configuração de bundler exposta no repositório de progresso.

Para evoluir o projeto fora dessa plataforma, o caminho recomendado é:

```bash
# 1. Criar um repositório público separado, só com o código
# 2. Inicializar o projeto React + TypeScript (ex.: Vite)
npm create vite@latest portal-contabil -- --template react-ts
cd portal-contabil
npm install @tanstack/react-query

# 3. Migrar client/src e server/src, componentizando o App.tsx
# 4. Definir banco de dados e ORM no servidor
# 5. Rodar em desenvolvimento
npm run dev
```

## Estado atual e próximos passos

O projeto está **em desenvolvimento** (progresso registrado até 21/12/2026), com os módulos principais implementados na aplicação.

Evoluções planejadas/recomendadas:

- [ ] **Componentizar** o front-end (hoje concentrado em um único `App.tsx` extenso) em componentes e páginas reutilizáveis
- [ ] **Testes** automatizados (unitários e de integração)
- [ ] **CI** para validação automática a cada commit
- [ ] **Deploy de demonstração** pública com dados fictícios
- [ ] **Histórico de commits incremental**, mostrando a evolução do desenvolvimento
- [ ] Separação do código de portfólio de documentos internos/prompts do projeto

## Autor

**Lucas da Silva Souza (Luckas)** — Santa Cruz, Rio de Janeiro/RJ
Desenvolvedor fullstack em formação prática, com experiência anterior em atendimento/comercial e manutenção/telecom em campo.
GitHub: [@LuckasSouzahd](https://github.com/LuckasSouzahd)

---

*Projeto de cliente real; esta vitrine usa apenas dados fictícios para demonstração. Código-fonte original em repositório privado.*
