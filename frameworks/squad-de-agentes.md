# Squad de agentes: papéis e rituais

Você não escala agentes contratando mais agentes. Escala desenhando papéis,
limites e rituais — do mesmo jeito que escala um time humano.

## Papéis

| Papel | Quem | Responsabilidade |
|---|---|---|
| **Orquestrador** | Humano (líder) | Define o quê e o porquê, dono do P&L, da matriz de autonomia e do resultado |
| **Agente executor** | IA | Faz a tarefa dentro da zona verde; propõe na amarela |
| **Agente revisor** | IA (modelo/contexto distinto) | Critica a saída do executor antes dela virar decisão ou ir ao cliente |
| **Agente observador** | IA + dashboards | Monitora custo, latência, erro e desvio; alerta antes de virar incidente |
| **Especialistas humanos** | Engenharia, produto, dados, CX | Donos das decisões vermelhas e da qualidade do que o agente consome |

Regra simples: **quem executa não é quem aprova** — vale pra gente e pra agente.

## Rituais

- **Planejamento (semanal):** quais casos de uso entram, em que zona, com
  qual métrica de sucesso e qual teto de custo.
- **Checkpoint de autonomia (quinzenal):** taxa de acerto por caso de uso;
  o que sobe de zona, o que desce, o que desliga.
- **Revisão de custo (mensal, junto do P&L):** custo por caso de uso contra
  custo evitado e receita gerada. Agente sem conta é hobby.
- **Post-mortem (por incidente):** a falha foi de classificação, de limite,
  de dado ou de desenho? Corrige a matriz, não só o prompt.

## Sinais de que o squad está maduro

- Nenhum agente sem dono humano nomeado.
- Nenhuma zona verde sem limite e kill switch testados.
- Custo de IA aparece no mesmo relatório que receita e NPS.
- O time sabe dizer, para cada agente: o que ele decide, o que ele propõe
  e o que ele nunca faz.

---
*Artefato do livro [Orquestrador](https://www.amazon.com.br/dp/B0HVQSRYGQ),
de Alexandre Gomes da Silva.*
