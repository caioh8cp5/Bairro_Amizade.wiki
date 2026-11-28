# Navegação e Fluxos

A navegação usa o **Expo Router**: cada arquivo em `app/src/app/` é uma tela. O arquivo `_layout.tsx` usa `Stack.Protected` para decidir o que cada pessoa pode abrir:

- **sem login**: apenas `login` e `cadastro`;
- **morador ativo**: as abas e as telas de detalhe;
- **diretoria**: também as telas de publicação e de administração.

## Mapa de telas

```mermaid
flowchart TD
    Login[Login] --> Cadastro[Primeiro acesso com convite]
    Cadastro --> Priv[Privacidade]
    Login -->|entrou| Tabs

    subgraph Tabs[Abas]
        Avisos[Avisos]
        Agenda[Agenda]
        Achados[Achados]
        Ideias[Ideias]
        Perfil[Perfil]
    end

    Avisos -->|diretoria| AvisoNovo[Novo comunicado]
    Agenda --> Reuniao[Reunião: presença e ata]
    Agenda -->|diretoria| ReuniaoNova[Nova reunião]
    Achados --> Achado[Detalhe do item]
    Achados --> AchadoNovo[Novo item]
    Ideias --> Ideia[Sugestão ou enquete: votos e status]
    Ideias --> IdeiaNova[Nova sugestão ou enquete]
    Perfil --> Priv
    Perfil -->|diretoria| Admin[Administração: moradores e convites]
    Admin --> ConviteNovo[Novo convite]

    Push((Notificação push)) -.-> Avisos
    Push -.-> Reuniao
```

## Fluxo 1 — Convite e cadastro (controle de acesso)

```mermaid
sequenceDiagram
    actor D as Diretoria
    actor M as Novo morador
    participant App
    participant API as API (Cloud Functions)
    participant FS as Firestore
    participant Auth as Firebase Auth

    D->>App: Gerar convite (papel + observação)
    App->>API: POST /invites
    API->>FS: invites/CE-XXXX-XXXX
    D-->>M: Compartilha o código (WhatsApp)
    M->>App: Código, nome, endereço, e-mail, senha, aceite
    App->>API: POST /register
    API->>FS: Transação: reserva o convite (uso único)
    API->>Auth: Cria o usuário
    API->>FS: residents/{uid} active=true + convite usado
    API->>Auth: Custom claims (resident/admin)
    App->>Auth: Login automático
```

## Fluxo 2 — Achados e Perdidos com foto e busca

1. O morador toca em **Cadastrar item**, escolhe o tipo, a categoria e uma foto.
2. O app envia a foto ao Cloud Storage (`lostFound/{uid}/…`). A regra do Storage confere a claim `resident` e o limite de 5 MB.
3. O app grava o documento em `lostFound` com o status `aberto`. As Security Rules validam os campos.
4. O gatilho `indexLostFound` gera as `keywords` (sem acentos, prefixos a partir de 3 letras).
5. Outro morador busca por "chav". A consulta usa `array-contains` nas keywords junto com os filtros, com paginação de 10 itens.
6. O autor marca o item como **devolvido**. Se o item for excluído, o gatilho `cleanupLostFound` apaga a foto.

## Fluxo 3 — Sugestão com voto único

1. O morador envia uma sugestão. Ela nasce com o status `aberta` e os contadores zerados, o que é exigido pelas regras.
2. Outro morador vota 👍. O app grava `suggestions/{id}/votes/{uid}` com `value: 1`. Como o id é o uid, cada morador tem um único voto.
3. O gatilho `onVoteWritten` calcula a diferença entre o voto antigo e o novo e atualiza `voteCount` e `downCount` de forma atômica.
4. Se o morador trocar para 👎 ou retirar o voto, o gatilho faz o ajuste. O app nunca escreve nos contadores.
5. A diretoria muda o status para **aprovada**, e todos veem a mudança em tempo real.

## Fluxo 4 — Enquete com voto anônimo

1. O morador escolhe **Enquete** em "Nova sugestão ou enquete", escreve a pergunta e de 2 a 10 opções (ao preencher a última, aparece um campo novo) e decide se aceita várias respostas.
2. As regras validam a enquete: número de opções, tamanho de cada uma e totais começando em zero.
3. Quem vota grava `suggestions/{id}/votes/{uid}` com `choices` (os índices escolhidos). Só o próprio morador lê esse documento.
4. O gatilho `onVoteWritten` compara o voto antigo com o novo, numa transação, e atualiza `optionCounts` e o número de votantes.
5. Todos veem só os totais e as porcentagens. O autor ou a diretoria encerram a enquete, e aí ninguém mais vota.

## Fluxo 5 — Pendência (inadimplência)

1. Na Administração, a diretoria toca em **Marcar como inadimplente**.
2. A API grava `billing/{uid}`, que só o morador e a diretoria leem.
3. O gatilho `onBillingWritten` envia uma notificação **só para esse morador**.
4. O app mostra um aviso fixo nos Avisos e no Perfil.
5. Ao marcar como adimplente, o registro é apagado, o aviso some e o morador recebe "Pendência regularizada".

## Fluxo extra — Comunicado com notificação push

A diretoria publica um aviso. O gatilho `onAnnouncementCreated` chama `notifyResidents`, que:
- envia para todos os moradores ativos, exceto o autor;
- usa o FCM, em lotes de até 500 aparelhos;
- limpa os tokens de aparelhos que não existem mais.

Ao tocar na notificação, o app abre direto na tela certa.
