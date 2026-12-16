# Matriz autonomia × risco

A pergunta que separa discurso de governança não é "o agente consegue fazer?".
É: **qual decisão fica com quem, e com que registro?**

Todo caso de uso de agente entra em uma de três zonas. A zona não é do
modelo — é da decisão.

## As três zonas

| Zona | O agente... | Exemplos | Registro mínimo |
|---|---|---|---|
| **Verde — decide sozinho** | Executa e reporta depois | Classificar, resumir, triar, monitorar, montar escala por demanda, responder o repetitivo com base aprovada | Log da ação + fonte usada |
| **Amarela — propõe, humano aprova** | Prepara a decisão, não executa | Priorizar backlog, sugerir preço/desconto, rascunhar comunicação externa, propor mudança de arquitetura ou de custo | Proposta + quem aprovou + quando |
| **Vermelha — nunca faz** | Não executa nem com aprovação automática | Mover dinheiro sem alçada humana, desligar/contratar, assinar, apagar dado, prometer em nome da empresa fora da política | Bloqueio por desenho, não por prompt |

## Como classificar (4 perguntas)

1. **É reversível?** Se desfazer custa mais que fazer, sobe uma zona.
2. **Toca dinheiro, cliente ou reputação?** Se sim, no mínimo amarela.
3. **A decisão tem dono humano nomeado?** Sem dono, não vai pra verde.
4. **Consigo auditar depois?** Se não há trilha, não há autonomia.

## Regras de operação

- Autonomia se **conquista com evidência**: começa na amarela, migra pra
  verde depois de taxa de acerto medida — nunca por entusiasmo.
- Toda zona verde tem **limite** (valor, volume, horário) e **kill switch**
  conhecido pelo time, não só por quem construiu.
- Erro em zona verde vira revisão da matriz, não caça ao culpado: ou a
  classificação estava errada, ou o limite estava frouxo.
- O orquestrador revisa a matriz em ritual fixo (quinzenal no início,
  mensal em regime), com custo e incidente na mesma mesa.

> Sem alçada e registro, orquestração vira só automação com nome bonito.
> Para toda inteligência artificial, tem que ter um Tony Stark — alguém que
> responde pelo resultado.

---
*Artefato do livro [Orquestrador](https://www.amazon.com.br/dp/B0HVQSRYGQ),
de Alexandre Gomes da Silva.*
