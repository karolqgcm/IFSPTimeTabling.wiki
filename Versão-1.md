# Versão 1

## Introdução

A VERSÃO 1(V1) do AGCTT (Aloritmo Genético para Course Timetabling), é a versão mais simplificada possível, constituindo o horário de apenas uma turma, sendo esta uma versão teste.
Do FPA, são necessárias as seguintes informações:
* Nomes dos professores (no caso, pela falta da tabela PROFESSORES, os nomes não necessariamente correspondem aos IDs)

* Competências dos professores

* Regime (carga horária)

A V1 contará com 2 AGs e duas funções de Fitness distintas:

* AG1:

1. Genes - Sub-elementos da array [(NomeProfessor,Materia),(NomeProfessor,Materia)]

2. Indivíduo - Array [(NomeProfessor,Materia),(NomeProfessor,Materia)], que será referida como IND1

* Fitness 1 (FIT1):

1. Professor dá aula daquela competência (comparar com o FPA) = + 100

2. As duas aulas são no mesmo dia = +10

3. A carga horária da aula é completada = +50

* AG2:

1. Genes - IND1, que representa cada dia da semana.

2. Indivíduo - Array [IND1, IND1, IND1, IND1, IND1], referida como IND2. 

* Fitness 2 (FIT2):

1. Todas as matérias da turma são oferecidas = +1000

2. Todos os professores disponíveis estão alocados = +100

4. A carga horária dos professores não ultrapassa o limite = +100

### PseudoCode

    1 Extrair do dump do banco ID dos professores, competências e regime
    2 Inserir em listas
    3 GA1
    4 FIT1 
    5 GA2
    6 FIT2

### EXEMPLO 1

Turma: ADS 6sem
Matérias:

1. PI2 - 8h

2. SEG - 4h

3. DW2 - 4h

4. TOP - 4h

Professores:

1. Nelson (SEG, DW2) - 8h

2. Luciana (PI2, TOP) - 8h 

3. Mario (PI2, TOP) - 12h

4. Henrique (DW2) - 4h


