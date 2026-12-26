# Degradação do 2,4-D por *Cupriavidus pinatubonensis* JMP134: genes *tfd*

Trabalho prático de Laboratórios de Bioinformática, Mestrado em Bioinformática, Universidade do Minho, 2026/2027.

## Sobre o trabalho

A bactéria *Cupriavidus pinatubonensis* JMP134 degrada o herbicida 2,4-D com enzimas codificadas no plasmídeo pJP4 (NZ_AY365053). Este repositório reúne a análise de quatro genes da via:

| Gene | Enzima | UniProt | Localização | Responsável |
|---|---|---|---|---|
| *tfdA* | 2,4-D/α-cetoglutarato dioxigenase | P10088 | fora dos clusters | PREENCHER |
| *tfdB* | Clorofenol hidroxilase | P27138 | cluster I | PREENCHER |
| *tfdC* | Clorocatecol 1,2-dioxigenase | P0A396 | cluster I | PREENCHER |
| *tfdD* | Cloromuconato cicloisomerase | P05404 | cluster I | Ana Monteiro |

## Organização

- `environment.yml`: programas e pacotes necessários
- `tfdA`, `tfdB`, `tfdC`, `tfdD`: uma pasta por gene, com o notebook, os dados e os resultados

## Como correr

```bash
git clone https://github.com/AnaMonteiro954/Trabalho_grupo_labs.git
cd Trabalho_grupo_labs
conda env create -f environment.yml
conda activate labs-tfd
jupyter lab
```

Abrir o notebook do gene, na pasta onde está, e correr todas as células por ordem.

O BLAST remoto pode demorar horas. Por isso, o resultado está guardado no repositório, e o notebook usa-o quando existe.

## Metodologia

1. Sequências obtidas por código no NCBI e na UniProt
2. Homólogos: BLASTp contra a refseq_protein
3. Alinhamento múltiplo: MAFFT, comparado com Clustal Omega e MUSCLE
4. Trimming: trimAl
5. Árvore filogenética: IQ-TREE 3

Os critérios de cada gene estão indicados no respetivo notebook.

## Próximos passos

Domínios (InterProScan), estrutura das proteínas, regulação, variantes e síntese da turma.


## Referência principal

Laemmli, C. M., Leveau, J. H. J., Zehnder, A. J. B., & van der Meer, J. R. (2000). Characterization of a second *tfd* gene cluster for chlorophenol and chlorocatechol metabolism on plasmid pJP4 in *Ralstonia eutropha* JMP134(pJP4). *Journal of Bacteriology, 182*(15), 4165–4172. https://doi.org/10.1128/JB.182.15.4165-4172.2000
