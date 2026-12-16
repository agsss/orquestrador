# Modernização de legado sem parar a operação

Legado em produção não se troca como peça de museu. Ele fatura, atende
cliente e paga salário enquanto você moderniza. O playbook é estrangular,
não explodir.

## Princípios

1. **A operação manda.** Nenhuma etapa pode piorar a experiência de quem
   usa hoje em nome do desenho de amanhã.
2. **Estrangulamento progressivo:** o novo nasce ao lado do velho,
   captura uma fatia de tráfego/uso por vez, e o velho encolhe até
   poder ser desligado sem cerimônia.
3. **Reversibilidade em cada passo:** feature flag, rota de volta e
   critério de rollback escritos antes do deploy, não durante o incidente.

## Sequência prática

| Etapa | O que fazer | Sinal de avanço |
|---|---|---|
| 1. Mapa | Inventário do legado por impacto em receita, cliente e risco — não por idade da tecnologia | Top 5 dores com número |
| 2. Costura | Camada de integração/API na frente do legado; quem consome para de falar direto com o monólito | Novos consumidores só via costura |
| 3. Fatias | Migrar caso de uso por caso de uso, do menor risco para o maior valor | % de tráfego no novo subindo |
| 4. IA no ciclo | Agentes em triagem, teste, documentação e monitoramento — com matriz de autonomia, não no escuro | Lead time e retrabalho caindo |
| 5. Desligamento | Aposentar módulo por módulo, com comunicação executiva e economia registrada | Custo do legado caindo no P&L |

## War room (quando algo quebra)

- Um dono da decisão, nomeado antes do incidente.
- Comunicação executiva em cadência fixa: impacto, hipótese, próximo
  checkpoint — sem ruído técnico para quem decide.
- O líder orquestra; quem sabe mexer no console, mexe. Confundir os
  papéis no meio da crise é como nascem os piores incidentes.
- Post-mortem em até uma semana, corrigindo desenho e processo —
  não procurando culpado.

## O que medir

- Disponibilidade e experiência durante a transição (não só no fim).
- Custo operacional da plataforma, mês a mês.
- Velocidade de entrega das squads antes/depois de cada fatia.
- Quanto do legado ainda decide alguma coisa — meta: zero, com data.

---
*Artefato do livro [Orquestrador](https://www.amazon.com.br/dp/B0HVQSRYGQ),
de Alexandre Gomes da Silva.*
