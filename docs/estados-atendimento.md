# Estados do atendimento

Situações que o atendimento passa no sistema, gravadas na coluna `status` da tabela `atendimento`.

```mermaid
stateDiagram-v2
    [*] --> AGUARDANDO_TRIAGEM : Recepção abre o atendimento (H05)
    AGUARDANDO_TRIAGEM --> AGUARDANDO_MEDICO : Enfermagem grava a triagem e a classificação (H08 e H09)
    AGUARDANDO_MEDICO --> AGUARDANDO_MEDICO : Enfermagem reclassifica a cor (H09)
    AGUARDANDO_MEDICO --> EM_ATENDIMENTO : Médico abre o atendimento pelo painel (H12)
    EM_ATENDIMENTO --> EM_ATENDIMENTO : Médico registra medicações e orientações (H13)
    EM_ATENDIMENTO --> CONFIRMADO : Médico confirma e registra a alta (H14)
    AGUARDANDO_TRIAGEM --> CANCELADO : Recepção cancela com motivo (H15)
    AGUARDANDO_MEDICO --> CANCELADO : Recepção cancela com motivo (H15)
    EM_ATENDIMENTO --> CANCELADO : Recepção cancela com motivo (H15)
    CONFIRMADO --> [*]
    CANCELADO --> [*]
```

## Regras

1. Ao abrir o atendimento, o sistema gera o número em sequência (AT0001, AT0002...) e o atendimento já entra em `AGUARDANDO_TRIAGEM`. Se dois atendimentos forem abertos ao mesmo tempo e o número repetir, o sistema calcula de novo, até 5 vezes.
2. Não abre outro atendimento se o paciente já tem um em andamento (qualquer situação antes de `CONFIRMADO` ou `CANCELADO`).
3. A fila de triagem mostra os atendimentos em `AGUARDANDO_TRIAGEM` por ordem de abertura. A triagem grava os sinais vitais, as queixas e a classificação Manchester e manda o atendimento para `AGUARDANDO_MEDICO`.
4. A reclassificação só é aceita em `AGUARDANDO_MEDICO` e usa a mesma rota da triagem. A tela reenvia os sinais vitais, então eles continuam gravados.
5. O painel do médico mostra `AGUARDANDO_MEDICO` e `EM_ATENDIMENTO`, ordenado pela cor (Vermelho, Laranja, Amarelo, Verde, Azul) e, na mesma cor, por quem foi triado primeiro.
6. Quando o médico abre o atendimento, ele vai para `EM_ATENDIMENTO` e a enfermagem não pode mais reclassificar.
7. Medicações (nome e posologia) e orientações só são gravadas em `EM_ATENDIMENTO`.
8. A alta só é registrada em `EM_ATENDIMENTO`, gravando a data e hora em `data_hora_confirmacao`. O atendimento sai do painel do médico.
9. Antes de `CONFIRMADO` ou `CANCELADO`, a recepção pode alterar o paciente do atendimento (pelo CPF) e a data e hora de chegada.
10. Só a recepção cancela, pela consulta de atendimento. O cancelamento exige motivo, é aceito em qualquer situação antes de `CONFIRMADO` e grava `motivo_cancelamento` e `data_hora_cancelamento`.
11. `CONFIRMADO` (Confirmado / Alta) e `CANCELADO` são finais. O atendimento continua aparecendo na consulta, mas recusa alteração e cancelamento.
12. O `ENUM` da coluna `status` também tem `ABERTO`, que é o valor padrão, mas o sistema não usa: todo atendimento é aberto direto em `AGUARDANDO_TRIAGEM`.

## Onde cada mudança acontece no back-end

| Mudança | Rota |
|---|---|
| Abrir atendimento | `POST /api/atendimentos` |
| Fila de triagem | `GET /api/atendimentos/aguardando-triagem` |
| Gravar triagem e reclassificar | `POST /api/triagem` |
| Painel do médico | `GET /api/medico/fila` |
| Médico abre o atendimento | `POST /api/medico/atender/AT0001` |
| Medicações e orientações | `POST /api/medico/medicacoes/AT0001` |
| Confirmar e dar alta | `POST /api/medico/alta/AT0001` |
| Alterar atendimento | `PUT /api/atendimentos/AT0001` |
| Cancelar com motivo | `POST /api/atendimentos/AT0001/cancelar` |
