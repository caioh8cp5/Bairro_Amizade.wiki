# API e Gatilhos

Back-end em `functions/`: **Node.js 22 + TypeScript**, publicado como Cloud Functions (2ª geração) na região `southamerica-east1`.

## API REST (Express)

Base: `https://southamerica-east1-champs-elysees-64bb8.cloudfunctions.net/api`

As rotas protegidas exigem o cabeçalho `Authorization: Bearer <token de ID do Firebase>`.

| Método | Rota | Acesso | O que faz |
|---|---|---|---|
| GET | `/health` | Público | Verifica se a API está no ar. |
| POST | `/register` | Público (com convite) | Valida o convite numa transação, cria o usuário e o perfil, marca o convite como usado e define as claims. Exige o aceite dos termos. |
| GET | `/invites` | Diretoria | Lista os convites. |
| POST | `/invites` | Diretoria | Gera um código `CE-XXXX-XXXX` com papel e observação. |
| DELETE | `/invites/:code` | Diretoria | Apaga um convite não usado. |
| PATCH | `/residents/:uid` | Diretoria | Bloqueia/desbloqueia ou muda o papel. Ao bloquear, desativa o login e revoga as sessões. |
| POST | `/me/claims` | Morador | Sincroniza as claims do token (usado antes do upload de fotos). |
| DELETE | `/me` | Morador | Exclui a conta (LGPD): apaga itens, votos e presenças e anonimiza sugestões e comunicados. Recusa se for o único administrador. |

**Respostas de erro**: JSON `{ "error": "mensagem em português" }` com os códigos 400, 401, 403, 404 ou 409.

## Gatilhos (Cloud Functions de eventos)

| Função | Evento | O que faz |
|---|---|---|
| `onVoteWritten` | Voto criado, alterado ou removido | Ajusta `voteCount` e `downCount` pela diferença entre o voto antigo e o novo. |
| `onRsvpCreated` / `onRsvpDeleted` | Presença confirmada ou cancelada | Ajusta `goingCount`. |
| `syncResidentClaims` | Perfil do morador alterado | Mantém as claims `resident` e `admin` iguais ao perfil. |
| `onAnnouncementCreated` | Novo comunicado | Envia push ("URGENTE: …" ou "Novo comunicado: …"). |
| `onMeetingCreated` | Nova reunião | Envia push com a data no horário de Brasília. |
| `indexLostFound` | Item criado ou editado | Gera as `keywords` da busca. |
| `cleanupLostFound` | Item apagado | Apaga a foto no Storage. |
| `cleanupSuggestion` | Sugestão apagada | Apaga os votos. |
| `cleanupMeeting` | Reunião apagada | Apaga as presenças. |
