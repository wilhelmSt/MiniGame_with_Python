# Validação do `game.py` contra as regras

Este documento compara o código atual com as regras em [REGRAS.md](REGRAS.md).
Os bugs marcados com 🐞 foram **reproduzidos** com scripts de teste. Nenhum código foi
alterado.

## Resumo

| # | Tema | Situação |
|---|---|---|
| 1 | Valor das cartas (cabeças de boi) | ✅ Correto |
| 2 | Ordem de resolução (menor carta primeiro) | ✅ Correto |
| 3 | Menor diferença / ordem crescente | ✅ Correto |
| 4 | 6ª carta pega a fileira | ✅ Correto |
| 5 | Carta mais baixa que todas → escolhe fileira | ✅ Correto (com ressalvas de UX) |
| 6 | Vencedor = menos pontos | ✅ Correto |
| 7 | Número de fileiras (5 em vez de 4) | ⚠️ Diverge |
| 8 | Limite de pontos (60 em vez de 66) | ⚠️ Diverge |
| 9 | Fim do jogo no meio da rodada | ⚠️ Diverge |
| 10 | Escolha simultânea e escondida | ⚠️ Diverge (limitação do terminal) |
| 11 | `dashboardCards` pode sair do índice | 🐞 Bug |
| 12 | Nova rodada quebra o jogo | 🐞 Bug grave |
| 13 | Sem validação do número de jogadores | 🐞 Bug |
| 14 | Entradas sem validação | 🐞 Bug |

## O que está correto ✅

**1. `cardsValue` (linhas 3–14).** O 55 vale 7, múltiplos de 11 valem 5, múltiplos de 10
valem 3, outros múltiplos de 5 valem 2 e o resto vale 1. A soma das 104 cartas dá 171,
como no jogo original.

**2. Ordem de resolução.** `cartasJogadas.sort()` (linha 106) resolve as cartas da menor
para a maior.

**3. Regras 1 e 2 (linhas 117–129).** O laço procura a maior "última carta da fileira" que
seja menor que a carta jogada, o que equivale à menor diferença.

**4. Regra 3 (linhas 150–159).** Quando a última carta está na coluna 4 (5ª posição), o
jogador soma as 5 cartas, perde esses pontos e sua carta passa a ser a primeira da fileira.

**5. Regra 4 (linhas 132–144).** Se nenhuma fileira serve, o jogador escolhe uma linha,
perde os pontos dela e inicia a fileira com sua carta.

**6. Vencedor (linhas 205–213).** Vence quem tem mais "vida", ou seja, quem perdeu menos
pontos. Empates mostram todos os vencedores.

Teste de uma jogada simulada (fileira 1 cheia com `10,12,14,16,18`; jogadas 20, 5 e 33):

- O 5 foi resolvido primeiro, o jogador escolheu a linha do 70 e perdeu 3.
- O 20 seria a 6ª carta, então o jogador pegou `10+12+14+16+18` e perdeu 7.
- O 33 entrou depois do 30.

O resultado bate com as regras.

## Divergências das regras ⚠️

O README diz que o projeto é uma "versão reduzida", então algumas diferenças podem ser
intencionais. Se não forem, ajuste-as.

**7. Cinco fileiras em vez de quatro.** `createDashboard` cria `[[0]*6 for i in range(5)]`
(linha 20) e `dashboardCards` preenche 5 linhas (linha 176). O jogo original usa **4**. A
sexta coluna também nunca é preenchida, porque a fileira é recolhida antes; bastariam 5.
Mudar para 4 fileiras exige trocar o `range(5)` nas duas funções.

**8. Vida 60 em vez de 66.** `createPlayers` começa com `"vida": 60` (linha 54). No
original, o jogo acaba aos **66** pontos. "Vida" que desce até 0 funciona como placar, só o
valor inicial é diferente.

**9. O jogo acaba no meio da rodada.** O laço interno (linha 199) checa `isAlive()` depois
de **cada turno**. Pela regra, os pontos contam no **fim da rodada** (10 turnos), e o jogo
termina ali. Hoje, se alguém chega a 0 no 3º turno, a rodada para e quem ia pegar cartas
depois não perde pontos.

**10. A escolha não é simultânea nem escondida.** `rodada()` pede as cartas em sequência e
imprime a mão de cada jogador no mesmo terminal. Todos veem as cartas uns dos outros e as
jogadas anteriores. Num jogo local de terminal isso é difícil de evitar, mas dá para
melhorar: limpar a tela entre jogadores (`print("\n" * 50)` ou `os.system("clear")`) e
mostrar a mesa antes de cada escolha.

## Bugs 🐞

**11. `dashboardCards` pode dar `IndexError` (linha 177).**

```python
dashboard[i][0] = cards[random.randint(0, len(cards))]
```

`random.randint` **inclui** o limite superior, então às vezes sorteia `len(cards)`, que não
existe. A chance é de cerca de 1/100 por carta. Reproduzido forçando o sorteio:
`IndexError: list index out of range`.

Correção: `random.choice(cards)` ou `randint(0, len(cards) - 1)`. O mesmo vale para
`reciveCards`, que já usa `- 1`.

**12. Quebra ao começar a segunda rodada (linhas 216–222).** Quando as mãos acabam:

```python
createCards()
createDashboard()
dashboardCards()                              # já remove as cartas da mesa de `cards`
printDashboard()
removeCardsFromCards(listDashboardCards())    # tenta remover de novo
```

`dashboardCards()` já tira as cartas da mesa do baralho, então `removeCardsFromCards`
falha com `ValueError: list.remove(x): x not in list`. **Todo jogo que passa da primeira
rodada quebra aqui.** Correção: apagar a chamada `removeCardsFromCards(...)`.

**13. Sem validação do número de jogadores (linha 192).**

- Com 5 fileiras sobram 99 cartas, o que dá no máximo **9** jogadores. Com 10 jogadores
  `reciveCards` quebra: `ValueError: empty range in randrange(0, 0)`. Com 4 fileiras
  (regra oficial), o máximo seria 10.
- 0 ou 1 jogador são aceitos. A regra pede no mínimo 2.

**14. Entradas sem validação.**

- `int(input())` (linhas 99, 133 e 192) quebra com `ValueError` se o usuário digitar algo
  que não é número.
- A escolha de linha (linha 133) aceita qualquer número: `0` vira índice `-1` (última
  linha), e `7` dá `IndexError`.
- A pergunta "Escolha qual linha deseja substituir" não diz **qual jogador** nem **qual
  carta**, e a mesa não é mostrada antes. Quem escolhe não sabe os pontos de cada fileira.

## Observações menores

- `replaceLine`, `removeVida` e `removeCarta` percorrem todos os jogadores procurando o dono
  da carta. Funciona, mas guardar `(carta, jogador)` em `cartasJogadas` seria mais simples.
- A ordem `removeVida` → `removeCarta` importa, porque `removeVida` precisa da carta ainda
  na mão. Está certa hoje, mas é frágil.
- A mão é mostrada fora de ordem. Usar `sorted(...)` ajuda o jogador.
- Os dois `while` iguais aninhados (linhas 198–199) poderiam virar um só laço por rodada.
