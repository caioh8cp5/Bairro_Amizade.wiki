# Requisitos

## Requisitos funcionais

| ID | Requisito | Onde está implementado |
|---|---|---|
| RF01 | A diretoria gera códigos de convite (whitelist) para novos moradores, com perfil morador ou administrador. | `app/src/app/admin/convite-novo.tsx`, `POST /invites` |
| RF02 | Somente quem possui convite válido consegue criar conta; quem não está na whitelist ativa não acessa nenhum dado. | `POST /register`, `firestore.rules`, `storage.rules` |
| RF03 | A diretoria pode bloquear e desbloquear moradores e promovê-los a administrador. | `app/src/app/admin/index.tsx`, `PATCH /residents/:uid` |
| RF04 | A diretoria publica comunicados no mural, podendo marcá-los como urgentes. | `aviso-novo.tsx`, `(tabs)/index.tsx` |
| RF05 | A diretoria agenda reuniões (título, data/hora, local, pauta) e registra a ata. | `reuniao-nova.tsx`, `reuniao/[id].tsx` |
| RF06 | O morador confirma ou cancela presença em reuniões; o app mostra quantos confirmaram. | `reuniao/[id].tsx`, gatilhos `onRsvpCreated/Deleted` |
| RF07 | O morador cadastra itens perdidos ou encontrados com título, descrição, categoria, foto e status. | `achado-novo.tsx`, `achado/[id].tsx` |
| RF08 | O morador busca itens por texto e filtra por categoria e tipo, com paginação. | `(tabs)/achados.tsx`, `functions/src/keywords.ts` |
| RF09 | O morador envia sugestões e vota uma única vez em cada uma (gostei/não gostei), podendo mudar o voto. | `ideia-nova.tsx`, `ui/vote-button.tsx`, gatilho `onVoteWritten` |
| RF10 | A diretoria altera o status das sugestões (aberta, em análise, aprovada, recusada). | `ideia/[id].tsx` |
| RF11 | Os moradores recebem notificação push de novos comunicados e reuniões. | `functions/src/push.ts`, `lib/notifications.ts` |
| RF12 | O morador edita seus dados e pode excluir a própria conta (LGPD). | `(tabs)/perfil.tsx`, `DELETE /me` |
| RF13 | O morador recupera a senha por e-mail e pode mostrar/ocultar a senha ao digitar. | `login.tsx`, `ui/components.tsx` (Field) |
| RF14 | O morador cria enquetes com 2 a 10 opções, de resposta única ou múltipla; o voto é anônimo e o autor ou a diretoria encerram a enquete. | `ideia-nova.tsx`, `ui/poll.tsx`, gatilho `onVoteWritten` |
| RF15 | A diretoria marca e retira a pendência (inadimplência) de um morador, que recebe uma notificação particular e vê um aviso no app. | `admin/index.tsx`, `ui/pending-notice.tsx`, `PATCH /residents/:uid`, gatilho `onBillingWritten` |
| RF16 | Só a presidência promove ou remove administradores, bloqueia administradores e gera convites de administrador; a presidência só muda por transferência. | `api.ts` (`ensurePresident`, `POST /residents/:uid/president`), `admin/index.tsx` |

## Requisitos não funcionais

| ID | Requisito | Como é atendido |
|---|---|---|
| RNF01 | Segurança: toda regra de acesso é validada no servidor, nunca apenas no app. | Security Rules do Firestore/Storage, API com Admin SDK, custom claims |
| RNF02 | Desempenho: respostas em menos de 2 segundos. | Firestore em tempo real na região São Paulo (`southamerica-east1`), consultas indexadas e paginadas |
| RNF03 | Acessibilidade para todas as idades. | Fonte base de 18 pt, alto contraste, botões grandes, rótulos de acessibilidade (`ui/theme.ts`, `ui/components.tsx`) |
| RNF04 | Privacidade e LGPD. | Termo de consentimento no cadastro, política de privacidade pública, exclusão de conta com anonimização |
| RNF05 | Integridade dos dados: votos e presenças não podem ser fraudados pelo app; votos são anônimos. | Um documento por morador (id = uid), legível só por ele, e contadores mantidos só por Cloud Functions |
| RNF06 | Qualidade: cobertura de testes do back-end ≥ 75%. | Jest + emuladores, verificado no CI (≈ 98%) |
| RNF07 | Observabilidade: falhas em produção precisam ser registradas. | Firebase Crashlytics e Analytics |
| RNF08 | Disponibilidade: o sistema funciona sem o computador do desenvolvedor. | APK instalável + serviços gerenciados do Firebase |
