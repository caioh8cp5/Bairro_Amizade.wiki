# Histórias de Usuário

**Atores:** **Morador** (usuário convidado e ativo) e **Diretoria** (morador com papel de administrador). O **Visitante** é quem ainda não tem conta.

## Controle de acesso

**HU01 — Primeiro acesso com convite.** Como visitante, quero criar minha conta com o código que a diretoria me enviou, para acessar o app da associação.
- O código tem o formato `CE-XXXX-XXXX` e pode ser colado direto da mensagem do WhatsApp.
- Um código só pode ser usado uma vez; código inválido ou usado mostra uma mensagem clara.
- É obrigatório aceitar os termos de privacidade.

**HU02 — Gerar convite.** Como diretoria, quero gerar um convite com uma observação (ex.: "Rua X, 120") e compartilhá-lo, para cadastrar um novo morador.
- Posso escolher se o convite é de morador ou de administrador.
- Posso copiar só o código ou compartilhar a mensagem pronta.
- Posso apagar um convite que ainda não foi usado.

**HU17 — Presidência.** Como presidente da associação, quero ser o único a promover ou remover administradores, para que um admin não tire o acesso de outro.
- Admins comuns cuidam só dos moradores.
- Ninguém altera a presidência; ela só muda quando a própria presidência transfere o cargo.

**HU03 — Bloquear morador.** Como diretoria, quero bloquear quem se mudou do bairro, para que ele perca o acesso imediatamente.
- A sessão do bloqueado é derrubada e ele não consegue ler nenhum dado.

## Comunicação

**HU04 — Publicar comunicado.** Como diretoria, quero publicar um aviso, marcando se é urgente, para que todos os moradores fiquem sabendo.
- Os moradores recebem uma notificação push ("URGENTE: …" quando urgente).
- Somente a diretoria vê o botão de publicar e só ela consegue gravar (regra no servidor).

**HU05 — Ler o mural.** Como morador, quero ver os comunicados mais recentes e saber quantos ainda não li.

## Reuniões

**HU06 — Agendar reunião.** Como diretoria, quero marcar uma reunião com data, hora, local e pauta, e depois registrar a ata.

**HU07 — Confirmar presença.** Como morador, quero confirmar ou cancelar minha presença, para que a diretoria saiba quantos vão comparecer.
- Cada morador conta uma única vez; o total é atualizado em tempo real.

## Achados e Perdidos

**HU08 — Cadastrar item.** Como morador, quero cadastrar algo que perdi ou encontrei, com foto e categoria, para que os vizinhos me ajudem.

**HU09 — Buscar item.** Como morador, quero buscar por texto (ex.: "chave") e filtrar por categoria e tipo, para achar um item rapidamente.
- A busca ignora acentos e maiúsculas e funciona com parte da palavra (mínimo 3 letras).
- Os resultados são carregados de 10 em 10.

**HU10 — Marcar como devolvido.** Como autor do item, quero marcá-lo como devolvido, para que ninguém mais procure por ele.

## Sugestões

**HU11 — Enviar sugestão.** Como morador, quero propor uma melhoria para o bairro.

**HU12 — Votar.** Como morador, quero dizer se gostei ou não de uma sugestão, uma única vez, podendo mudar de opinião.
- Votar de novo no mesmo botão retira o voto.

**HU16 — Criar enquete.** Como morador, quero fazer uma pergunta com opções (ex.: "Qual o melhor dia para o mutirão?"), para decidir algo com os vizinhos.
- De 2 a 10 opções; posso permitir várias respostas.
- O voto é anônimo: todos veem só os totais e porcentagens.
- Como autor, posso encerrar e reabrir a enquete.

**HU13 — Responder sugestão.** Como diretoria, quero mudar o status da sugestão (em análise, aprovada, recusada) para dar retorno aos moradores.

## Pendências

**HU18 — Marcar pendência.** Como diretoria, quero marcar um morador como inadimplente, para que ele seja avisado de forma discreta.
- O morador recebe uma notificação só para ele e vê um aviso fixo no app até regularizar.
- Só o morador e a diretoria sabem da pendência; ao regularizar, o registro é apagado.

## Conta e privacidade

**HU19 — Ver a senha.** Como morador, quero mostrar a senha enquanto digito, para não errar no login e no cadastro.

**HU14 — Editar perfil.** Como morador, quero corrigir meu nome, endereço e telefone.

**HU15 — Excluir conta.** Como morador, quero excluir minha conta e meus dados (LGPD).
- Itens, fotos, votos e presenças são apagados; sugestões e comunicados ficam, mas sem o meu nome.
- O único administrador não pode se excluir, para a associação não ficar sem gestão.

## Diagrama de casos de uso

```mermaid
flowchart LR
    V([Visitante])
    M([Morador])
    D([Diretoria])

    V --- UC1[Criar conta com convite]
    M --- UC2[Ler comunicados]
    M --- UC3[Confirmar presença em reunião]
    M --- UC4[Cadastrar e buscar achados e perdidos]
    M --- UC5[Enviar e votar em sugestões e enquetes]
    M --- UC6[Editar perfil / excluir conta]
    D --- UC7[Gerar convites]
    D --- UC8[Bloquear moradores]
    D --- UC9[Publicar comunicado]
    D --- UC10[Agendar reunião e registrar ata]
    D --- UC11[Mudar status de sugestões]
    D --- UC12[Marcar pendência de morador]
    P([Presidência]) --- UC13[Promover/remover admins e transferir o cargo]
    P -. também é .-> D
    D -. também é .-> M
```
