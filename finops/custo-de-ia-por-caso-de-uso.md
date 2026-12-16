# FinOps de IA: custo por caso de uso

IA sem unidade de custo é discurso. A unidade certa não é "quanto gastamos
com IA no mês" — é **quanto custa cada caso de uso por resultado entregue**.

## A conta (por caso de uso, por mês)

Custo total = tokens/modelo + infraestrutura + integração + revisão humana + retrabalho por erro
Resultado = custo evitado + receita gerada + risco reduzido
Unitário = Custo total ÷ resultados entregues (ex.: custo por atendimento resolvido, por documento processado, por decisão apoiada)

## Checklist de revisão

- [ ] Cada caso de uso tem dono, zona de autonomia e teto mensal de custo?
- [ ] O custo unitário está caindo com escala — ou só o volume está subindo?
- [ ] Retrabalho por erro está na conta, ou escondido no time que corrige?
- [ ] Modelo menor/resumo/cache resolveria 80% por uma fração do custo?
- [ ] Latência tem preço? (resposta lenta que derruba conversão é custo)
- [ ] Existe alerta de desvio de custo antes da fatura, não depois?
- [ ] O caso de uso sobrevive à pergunta: "se desligar amanhã, quem sente?"

## Armadilhas clássicas

1. **Celebrar volume, não resultado.** Milhão de interações com NPS caindo
   é prejuízo com gráfico bonito.
2. **Esconder a revisão humana.** Se cada saída precisa de um humano
   conferindo, esse humano é parte do custo — e talvez o desenho esteja
   na zona errada.
3. **Comparar com zero.** O concorrente do agente é o processo atual
   (planilha, fila, retrabalho), não a perfeição.
4. **Otimizar token e ignorar P&L.** Baratear a chamada e perder receita
   na jornada é economia burra.

Na liderança do Minha Claro (60M de usuários/mês, 30 squads), automação e
IA entraram na mesma mesa que NPS e custo operacional: NPS +10 pontos e
custo operacional −30%. É esse o padrão: **agente bom aparece no P&L e na
experiência do cliente ao mesmo tempo.**

---
*Artefato do livro [Orquestrador](https://www.amazon.com.br/dp/B0HVQSRYGQ),
de Alexandre Gomes da Silva.*
