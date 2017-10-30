# Versão 1

A VERSÃO 1(V1) do AGCTT (Aloritmo Genético para Course Timetabling), é a versão mais simplificada possível, constituindo o horário de apenas uma turma, sendo esta uma versão teste.
Do FPA, são necessárias as seguintes informações:
* Nomes dos professores (no caso, pela falta da tabela PROFESSORES, os nomes não necessariamente correspondem aos IDs)

* Competências dos professores

* Regime (carga horária)

A V1 contará com 2 AGs e duas funções de Fitness distintas:

* AG1:

1. Genes - Sub-elementos da array [(NomeProfessor,Materia),(NomeProfessor,Materia)]

2. Indivíduo - Array [(NomeProfessor,Materia),(NomeProfessor,Materia)], que será referida como IND1

* AG2:

1. Genes - IND1, que representa cada dia da semana.

2. Indivíduo - Array [IND1, IND1, IND1, IND1, IND1], referida como IND2. 