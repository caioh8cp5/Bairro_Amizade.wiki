# Arquitetura

Arquitetura **cliente-servidor serverless**. O app React Native lê e escreve direto no Firestore, protegido por Security Rules. As operações sensíveis passam por uma **API Express** em Cloud Functions, e as regras de negócio que não podem depender do app rodam em **gatilhos** (triggers) no servidor.

## C4 — Nível 1: Contexto

```mermaid
flowchart TB
    Morador([Morador<br/>usa o app no celular])
    Diretoria([Diretoria da associação<br/>publica e administra])
    Sistema[[App Champs Élysées<br/>comunicação privada do bairro]]
    Google[(Serviços Google<br/>FCM, e-mail de senha)]

    Morador --> Sistema
    Diretoria --> Sistema
    Sistema --> Google
    Google -->|push e e-mails| Morador
```

## C4 — Nível 2: Containers

```mermaid
flowchart TB
    User([Morador / Diretoria])

    subgraph Celular
        App[App móvel<br/>React Native + Expo + TypeScript]
    end

    subgraph Firebase["Firebase / Google Cloud (São Paulo)"]
        Auth[Firebase Authentication<br/>e-mail e senha + custom claims]
        FS[(Cloud Firestore<br/>dados + Security Rules)]
        ST[(Cloud Storage<br/>fotos + Storage Rules)]
        API[API REST<br/>Node.js + Express em Cloud Functions]
        TRG[Gatilhos<br/>Cloud Functions de eventos]
        FCM[Cloud Messaging<br/>notificações push]
        MON[Crashlytics + Analytics]
        HOST[Hosting<br/>política de privacidade]
    end

    User --> App
    App -->|login| Auth
    App -->|leitura em tempo real e escrita validada| FS
    App -->|upload de fotos| ST
    App -->|HTTPS + token de ID| API
    App --> MON
    API --> Auth
    API --> FS
    FS -->|eventos| TRG
    TRG --> FS
    TRG --> ST
    TRG --> FCM
    TRG --> Auth
    FCM --> App
```

## C4 — Nível 3: Componentes

### App (`app/src/`)

```mermaid
flowchart LR
    subgraph Telas["app/ — telas (Expo Router)"]
        L[_layout.tsx<br/>guardas de rota, push, monitoramento]
        T[abas: avisos, agenda, achados, ideias, perfil]
        F[formulários e detalhes]
        A[admin/]
    end
    subgraph Lib["lib/ — lógica"]
        AU[auth.tsx<br/>sessão e perfil do morador]
        HK[hooks.ts<br/>consultas em tempo real]
        AP[api.ts<br/>cliente da API REST]
        NT[notifications.ts]
        MO[monitoring.ts]
        FB[firebase.ts]
    end
    subgraph UI["ui/ — componentes acessíveis"]
        C[components, theme, vote-button, date-time-field]
    end
    Telas --> Lib
    Telas --> UI
    Lib --> FB
```

### Back-end (`functions/src/`)

| Arquivo | Responsabilidade |
|---|---|
| `api.ts` | API Express: cadastro com convite, convites, gestão de moradores, claims, exclusão de conta. |
| `triggers.ts` | Regras de negócio dos gatilhos: votos (sugestões e enquetes), presenças, palavras-chave e textos das notificações (inclusive o aviso particular de pendência). |
| `push.ts` | Envio de notificações pelo FCM: para todos (em lotes) ou para um morador só, com limpeza de tokens inválidos. |
| `keywords.ts` | Normalização de texto e geração dos termos da busca. |
| `index.ts` | Apenas liga as funções aos eventos e define a região (`southamerica-east1`). |

## Decisões técnicas

| Decisão | Motivo |
|---|---|
| **Firebase (serverless)** | Não há servidor para manter; tem cota gratuita adequada a um bairro, dados em São Paulo, autenticação pronta e tempo real. |
| **API Express para operações sensíveis** | Criar contas, usar convites e excluir contas exige o Admin SDK, que nunca pode ficar no app. |
| **Gatilhos para contadores** | Se o app somasse os votos, um cliente modificado poderia fraudar. No servidor, o placar é sempre consistente. |
| **Custom claims (`resident`, `admin`)** | As regras do Storage não leem o Firestore sem custo extra; a claim no token resolve a autorização das fotos. |
| **Palavras-chave geradas no servidor** | O Firestore não tem busca textual; prefixos normalizados permitem buscar com `array-contains` usando índices. |
| **Voto anônimo** | O voto de cada morador só é legível por ele; o servidor soma os totais. Assim nem um app modificado descobre em quem cada um votou. |
| **Pendência em coleção separada** | `billing/{uid}` tem regras próprias (só o morador e a diretoria); o perfil continua sem dado financeiro e o registro some ao regularizar (minimização de dados, LGPD). |
| **Presidência** | Evita que um admin remova outro: uma única conta (a mais antiga, na migração) controla os administradores e só sai do cargo transferindo-o. |
| **Expo + EAS Build** | Um único código TypeScript; o APK/AAB é gerado na nuvem, sem Android Studio. |

## Por que não é "só um CRUD"

O app é a interface; **as regras de negócio estão no servidor**. Nada que importa (acesso, votos, presença, busca) depende de o cliente ser honesto:

- **Convite de uso único em transação.** Dois cadastros simultâneos com o mesmo código não passam.
- **Autorização em camadas.** Security Rules no banco, claims no Storage e verificação de token na API. Um morador bloqueado perde o acesso imediatamente, e a hierarquia da diretoria (presidência) é aplicada no servidor.
- **Contadores derivados.** Voto único com troca de opinião, enquetes com voto anônimo somado em transação e contagem de presença mantidos por gatilhos.
- **Busca indexada.** As palavras-chave são geradas no servidor, combinadas com filtros e paginação.
- **Notificações.** Envio em lote, sem duplicar aparelhos, com autolimpeza.
- **LGPD.** A exclusão de conta apaga os dados em cascata e anonimiza o que é coletivo.
- **Limpezas automáticas.** Ao apagar um item, sugestão ou reunião, as fotos e subcoleções somem junto.

## Segurança

- **Firestore** (`firestore.rules`): todo acesso exige um `residents/{uid}` com `active == true`.
  - Cada coleção valida os campos permitidos, os tamanhos e os valores.
  - O morador só lê o próprio perfil (endereço, e-mail e telefone ficam visíveis só para a diretoria) e só altera nome, endereço, telefone e token de push.
  - Votos e pendências (`billing`) são lidos só pelo próprio morador; a pendência também pela diretoria.
  - `invites` é inacessível para o app.
- **Storage** (`storage.rules`): só aceita imagens de até 5 MB, gravadas na pasta do próprio usuário, por quem tem a claim `resident`.
- **API**: verifica o token de ID do Firebase em cada rota protegida. As rotas de administração exigem `role == admin`. Ao bloquear um morador, a API desativa o login e revoga os tokens.
- **Segredos**: nenhum fica no repositório. A configuração web do Firebase é pública por natureza; a proteção real está nas regras.
