# Testes e Qualidade

## Testes automatizados

Os testes ficam em `functions/test/` e usam **Jest + ts-jest**. Eles rodam contra os **emuladores do Firebase** (Auth e Firestore), e não contra o banco real.

| Arquivo | O que cobre |
|---|---|
| `api.test.ts` | Todas as rotas da API com Supertest: cadastro, convite repetido, permissões de administrador, presidência e transferência, pendência, bloqueio e exclusão de conta. |
| `rules.test.ts` | As Security Rules com `@firebase/rules-unit-testing`: o que cada perfil pode e não pode ler e escrever, inclusive privacidade dos perfis, pendências, enquetes e voto anônimo. |
| `triggers.test.ts` | A contagem de votos com troca de opinião, os totais das enquetes, as presenças, as palavras-chave e os textos de notificação. |
| `push.test.ts` | O envio em lotes de 500, a remoção de duplicados e autor, o envio para um morador só e a limpeza de tokens inválidos (FCM simulado). |
| `keywords.test.ts` | A normalização de acentos e a geração de prefixos. |

**Resultado atual:** 94 testes e cerca de **98% de cobertura de linhas** no back-end. O mínimo exigido no `jest.config.js` é 75%.

Para rodar (é preciso ter Java 21 por causa dos emuladores):

```bash
cd functions
npm install
npm test
```

## CI/CD — GitHub Actions

O arquivo `.github/workflows/ci.yml` roda em todo push e pull request.

```mermaid
flowchart LR
    P[push / PR] --> A[app<br/>typecheck + lint]
    P --> B[backend<br/>build + testes nos emuladores + cobertura]
    B --> S[SonarCloud<br/>análise estática + quality gate]
    A --> D{main?}
    S --> D
    D -->|sim, com credencial configurada| DEP[deploy no Firebase]
```

- As actions de terceiros são fixadas por SHA, e as dependências são instaladas com `--ignore-scripts`.
- O deploy automático só roda se o segredo `FIREBASE_SERVICE_ACCOUNT` estiver configurado no repositório.

## Análise estática — SonarCloud

- Projeto: https://sonarcloud.io/project/overview?id=caioh8cp5_Bairro_Amizade
- A configuração fica em `sonar-project.properties`. A análise cobre `app/src` e `functions/src`, e a cobertura vem do relatório LCOV do Jest.
- O Quality Gate exige que o código novo não tenha bugs nem vulnerabilidades e mantenha a cobertura.

## Lint e tipagem do app

```bash
cd app
npm run typecheck   # TypeScript estrito
npm run lint        # ESLint (config do Expo) + regras do React Compiler
```

## Monitoramento em produção

- **Firebase Crashlytics**: registra falhas e erros capturados (`lib/monitoring.ts`, `ErrorBoundary` em `_layout.tsx`).
- **Firebase Analytics**: registra as telas visitadas, para saber quais módulos os moradores mais usam.
- Os dois são ligados apenas ao identificador interno da conta, sem nome ou e-mail. Isso está descrito na política de privacidade.

## Avaliação de usabilidade

O questionário **SUS (System Usability Scale)** será aplicado com 10 moradores. A meta é uma média acima de 75 pontos.
