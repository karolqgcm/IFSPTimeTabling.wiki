# Versão 1

## Introdução

A VERSÃO 1(V1) do AGCTT (Aloritmo Genético para Course Timetabling), é a versão mais simplificada possível, constituindo o horário de apenas uma turma, sendo esta uma versão teste.
Do FPA, são necessárias as seguintes informações:
* Nomes dos professores (no caso, pela falta da tabela PROFESSORES, os nomes não necessariamente correspondem aos IDs)

* Competências dos professores

* Regime (carga horária)

A V1 contará com 2 AGs e duas funções de Fitness distintas:

| AG1 | |
| ---- | ---------- |
| Genes | Sub-elementos da array [(NomeProfessor,Materia),(NomeProfessor,Materia)]|
| Indivíduo | Array [(NomeProfessor,Materia),(NomeProfessor,Materia), fit], que será referida como IND1|

| Fitness 1 (FIT1) | |
| ---- | ---------- |
| Professor dá aula daquela competência (comparar com o FPA) | + 30 |
| As duas aulas são no mesmo dia | +10 |
| As duas aulas são do mesmo professor | +10 |
| As duas aulas são diferentes, mas dadas pelo mesmo professor, ou as duas aulas são iguais, dadas por diferentes professores | -20 |

| AG2 | |
| ---- | ---------- |
| Genes | IND1, que representa cada dia da semana |
| Indivíduo | Array [(IND1, IND1, IND1, IND1, IND1), fit], referida como IND2. |

| Fitness 2 (FIT2) |  |
| ---- | ---------- |
| Todas as matérias da turma são oferecidas | +1000 |
| Todos os professores disponíveis estão alocados | +100 |
| A carga horária dos professores não ultrapassa o limite | +100 |
| A carga horária da aula é completada | +50 |

## PseudoCode

    1 Extrair do dump do banco ID dos professores, competências e regime
    2 Inserir em listas
    3 AG1
    4 FIT1 
    5 AG2
    6 FIT2

## AG1

### Criar população

    1 populacao = {}
    2 de 0 até len(populacao) faça:
    3    ind[2] = {}
    4    de 0 até 2 faça:
    5        p = escolha 1 da lista de professores
    6        d = escolha 1 da lista das disciplinas
    7        gene = {p, d}
    8        ind.push(gene)
    9    x.push(ind)
    
### Crossover

    1 mae = escolha 1 individuo da populacao
    2 pai = escolha 1 individuo da populacao
    3 SE mae != pai FACA:
    4     filho = {mae.gene[0], pai.gene[1], 0}
    5     populacao.push(filho)

### Mutação
    1 escolha 1 individuo da populacao
    2 p = escolha 1 da lista de professores
    3 d = escolha 1 da lista das disciplinas
    4 individuo.gene[1] = (p,d)

### Seleção
    1 setar numero maximo de individuos numMax 
    2 novaGeracao[numMax] = {}
    3 sort população por fitness
    4 FOR i=0 ATE numMax, i++:
    5     novaGeracao.push(populacao(i))
    6 populacao = novaGeracao

### FIT1

    1 PARA CADA individuo EM populacao FACA:
    2     PARA CADA gene EM individuo FACA:
    3         PARA CADA displina EM dicionarioProfessores(gene.professor) FACA:
    4             SE gene.disciplina == dicionarioProfessores(gene.professor):
    5                 individo.fit += 40
    6     SE gene[0].disciplina == gene[1].disciplina FACA:
    7                 individo.fit += 10
    8     SE gene[0].professor == gene[1].professor FACA:
    9                 individo.fit += 10
    10     SE gene[0].disciplina == gene[1].disciplina E gene[0].professor != gene[1].professor OU 
          gene[0].disciplina != gene[1].disciplina E gene[0].professor == gene[1].professor FACA:
    11                 individo.fit -= 30
    
    
    
## EXEMPLO 1

Turma: ADS 6sem
Matérias:

| Sigla | Carga Horaria |
| ------| ------------- |
| PI2   | 8h            |
| SEG   | 4h |
| DW2 | 4h |
| TOP | 4h |

Professores:
 
| Nome | Disciplinas | Horas disponíveis |
| ---- | ---------- | -------------- |
| Nelson| SEG, DW2 | 8h |
| Luciana | PI2, TOP | 8h | 
| Mario | PI2, TOP | 12h |
| Henrique | DW2 | 4h |

### Exemplo 1.1

Entradas

| Dado | Valor | 
| ---- | ---------- |
| Número de indivíduos da população inicial | 20 |
| Número de cruzamentos | 10 |
| Porcentagem de mutação | 10 |
| Número de gerações | 10 |

Resultados

```
    DADOS DA GERAÇÃO #0      
    Média de fitness3      
    Máximo de fitness50      
    Mínimo de fitness-20 
    
    DADOS DA GERAÇÃO #1
    Média de fitness16
    Máximo de fitness100
    Mínimo de fitness0
    
    DADOS DA GERAÇÃO #2
    Média de fitness30
    Máximo de fitness130
    Mínimo de fitness0
    
    DADOS DA GERAÇÃO #3
    Média de fitness48
    Máximo de fitness145
    Mínimo de fitness15
    
    DADOS DA GERAÇÃO #4
    Média de fitness66
    Máximo de fitness160
    Mínimo de fitness30
    
    DADOS DA GERAÇÃO #5
    Média de fitness84
    Máximo de fitness200
    Mínimo de fitness45
    
    DADOS DA GERAÇÃO #6
    Média de fitness101
    Máximo de fitness250
    Mínimo de fitness45
    
    DADOS DA GERAÇÃO #7
    Média de fitness117
    Máximo de fitness300
    Mínimo de fitness45
    
    DADOS DA GERAÇÃO #8
    Média de fitness133
    Máximo de fitness350
    Mínimo de fitness50
    
    DADOS DA GERAÇÃO #9
    Média de fitness151
    Máximo de fitness400
    Mínimo de fitness60
```

## AG2

### Criar individuo

```
criarIndividuoAG2(populacaoAG1)
 
    ARRAY: individuoAG2

    DE 0 ATE 5 FACA:
      ind = ESCOLHA ALEATORIO DE populacaoAG1
      individuoAG2.adicione(ind)
    RETORNE individuoAG2
```

### Criar população

```
criarPopulacaoAG2(numeroIndividuos, populacaoAG1)

    ARRAY: populacaoAG2
    INTEIRO: numeroIndividuos

    DE 0 ATE numeroIndividuos FACA:
      populacaoAG2.adicione(criarIndividuoAG2(populacaoAG1))
    RETORNE populacaoAG2
```
### Crossover

```
crossOver(populacaoAG2, nCruzamentos)
   
    ARRAY: mae, pai, filho
    INTEIRO: nCruzamentos

    DE 0 ATE nCruzamentos FACA:
      mae = ESCOLHA ALEATORIO DE populacaoAG2
      pai = ESCOLHA ALEATORIO DE populacaoAG2
      SE mae != pai FACA:
        filho = [mae[0], mae[1], mae[2], pai[3], pai[4]]
        populacaoAG2.adicione(filho)
    RETORNE populacaoAG2
   
```

### Mutação

```
mutacaoAG2(populacaoAG1,populacaoAG2,porcentagemMutacaoAG2)

    ARRAY: individuo

    SE int aleatorio <= porcentagemMutacaoAG2:
      individuo[4] = ESCOLHA ALEATORIO DE populacaoAG1
    RETORNE populacaoAG2

```

### Seleção

```
selecaoAG2(numeroIndividuosAG2, populacaoAG2)

```

### FIT2

```
fitnessAG2(populacaoAG2)
    ARRAY: individuo, disciplinas

    PARA CADA individuo FACA: 
      SE disciplinas ESTÁ CONTIDO EM individuo[sigla]:
        individuo[fitness] +=1000
```


### Criar AG2

```
criarAG2(populacaoAG2)

```