# API e Gatilhos

Back-end em `functions/`: **Node.js 22 + TypeScript**, publicado como Cloud Functions (2ª geração) na região `southamerica-east1`.

## API REST (Express)

Base: `https://southamerica-east1-champs-elysees-64bb8.cloudfunctions.net/api`

As rotas protegidas exigem o cabeçalho `Authorization: Bearer <token de ID do Firebase>`.

| Método | Rota | Acesso | O que faz |
|---|---|---|---|
| GET | `/health` | Público | Verifica se a API está no ar. |
| POST | `/register` | Público (com convite) | Valida o convite numa transação, cria o usuário e o perfil, marca o convite como usado e define as claims. Exige o aceite dos termos. |
| GET | `/invites` | Diretoria | Lista os convites. (Na primeira chamada de um admin, se ainda não houver presidência, o admin ativo mais antigo assume.) |
| POST | `/invites` | Diretoria | Gera um código `CE-XXXX-XXXX` com papel e observação. Convite de administrador só pela presidência. |
| DELETE | `/invites/:code` | Diretoria | Apaga um convite não usado. |
| PATCH | `/residents/:uid` | Diretoria | Bloqueia/desbloqueia, muda o papel ou marca/retira a pendência (`delinquent`). Ao bloquear, desativa o login e revoga as sessões. Mudar papel e mexer em admins exige a presidência; a presidência não pode ser alterada. |
| POST | `/residents/:uid/president` | Presidência | Transfere a presidência para outro morador ativo, que vira administrador. |
| POST | `/me/claims` | Morador | Sincroniza as claims do token (usado antes do upload de fotos). |
| DELETE | `/me` | Morador | Exclui a conta (LGPD): apaga itens, votos, presenças e pendência e anonimiza sugestões e comunicados. Recusa se for a presidência ou o único administrador. |

**Respostas de erro**: JSON `{ "error": "mensagem em português" }` com os códigos 400, 401, 403, 404 ou 409.

## Gatilhos (Cloud Functions de eventos)

| Função | Evento | O que faz |
|---|---|---|
| `onVoteWritten` | Voto criado, alterado ou removido | Sugestão: ajusta `voteCount` e `downCount`. Enquete: numa transação, ajusta `optionCounts` e o número de votantes. |
| `onBillingWritten` | Pendência marcada ou retirada | Envia uma notificação só para o morador ("Aviso da associação" ou "Pendência regularizada"). |
| `onRsvpCreated` / `onRsvpDeleted` | Presença confirmada ou cancelada | Ajusta `goingCount`. |
| `syncResidentClaims` | Perfil do morador alterado | Mantém as claims `resident` e `admin` iguais ao perfil. |
| `onAnnouncementCreated` | Novo comunicado | Envia push ("URGENTE: …" ou "Novo comunicado: …"). |
| `onMeetingCreated` | Nova reunião | Envia push com a data no horário de Brasília. |
| `indexLostFound` | Item criado ou editado | Gera as `keywords` da busca. |
| `cleanupLostFound` | Item apagado | Apaga a foto no Storage. |
| `cleanupSuggestion` | Sugestão apagada | Apaga os votos. |
| `cleanupMeeting` | Reunião apagada | Apaga as presenças. |
