# Modelo de Dados

Banco **Cloud Firestore** (NoSQL, orientado a documentos), região `southamerica-east1`.

```mermaid
erDiagram
    residents ||--o{ announcements : publica
    residents ||--o{ meetings : agenda
    residents ||--o{ lostFound : cadastra
    residents ||--o{ suggestions : envia
    meetings ||--o{ rsvps : "tem presenças"
    suggestions ||--o{ votes : "tem votos"
    invites |o--o| residents : "usado por"

    residents {
        string uid PK
        string name
        string unit
        string email
        string phone
        string role "resident | admin"
        bool active
        string pushToken
        string termsVersion
        timestamp termsAcceptedAt
    }
    invites {
        string code PK "CE-XXXX-XXXX"
        string role
        string note
        bool used
        string usedBy
        string usedByName
    }
    announcements {
        string title
        string body
        bool urgent
        string authorId
        string authorName
        timestamp createdAt
    }
    meetings {
        string title
        string description
        string location
        timestamp date
        string minutes "ata"
        number goingCount
        string authorId
        timestamp createdAt
    }
    rsvps {
        string uid PK
        string name
        timestamp createdAt
    }
    lostFound {
        string title
        string description
        string category
        string kind "perdido | encontrado"
        string status "aberto | devolvido"
        string photoUrl
        string photoPath
        array keywords "gerado no servidor"
        string authorId
        timestamp createdAt
    }
    suggestions {
        string title
        string description
        string status "aberta | em_analise | aprovada | recusada"
        number voteCount "gostei"
        number downCount "não gostei"
        string authorId
        timestamp createdAt
    }
    votes {
        string uid PK
        number value "1 ou -1"
        timestamp createdAt
    }
```

## Coleções

| Coleção | Quem escreve | Observações |
|---|---|---|
| `residents/{uid}` | API (criação/papel/ativo) e o próprio morador (nome, endereço, telefone, pushToken) | É a **whitelist**: sem documento ativo, nada é liberado. |
| `invites/{código}` | Somente a API | Fechada para o app. O código usa um alfabeto sem caracteres ambíguos (sem 0/O, 1/I/L). |
| `announcements` | Diretoria | Gera notificação push. |
| `meetings` e `meetings/{id}/rsvps/{uid}` | Diretoria (reunião) e cada morador (a própria presença) | `goingCount` é mantido pelo servidor. |
| `lostFound` | Qualquer morador | `keywords` é preenchido pelo servidor; só o autor ou a diretoria mudam o status. |
| `suggestions` e `suggestions/{id}/votes/{uid}` | Morador (sugestão e o próprio voto); diretoria (status) | `voteCount`/`downCount` são mantidos pelo servidor. |

**Categorias de achados e perdidos:** chaves, documentos, animais, eletrônicos e outros.

## Índices compostos

Definidos em `firestore.indexes.json` para a tela de Achados e Perdidos. Eles combinam `category`, `kind` e `keywords` (array-contains) com `createdAt` em ordem decrescente.

## Cloud Storage

| Caminho | Conteúdo | Regra |
|---|---|---|
| `lostFound/{uid}/{arquivo}` | Fotos dos itens | Só imagens de até 5 MB, gravadas pelo próprio dono, com a claim `resident`. |
