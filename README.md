# Fundeio_script

Conjunto de scripts MATLAB para tratar dados de um fundeio hidrográfico e gerar matrizes usadas em análises de temperatura, salinidade, oxigênio, material particulado em suspensão (MPS) e correntes ADCP.

Os scripts são uma automatização das etapas descritas por Bergamo et al. (2002). Este repositório não é um pacote pronto para instalação: os programas usam caminhos, nomes de arquivos e parâmetros definidos diretamente no código.

## Fluxo de processamento

### 1. Dados CTD e hidrográficos

1. Trate os dados do CTD com `ctd_ini_teos` e gere um arquivo `.mat` contendo `TC1`, `SA1`, `D2` e, opcionalmente, `OD1`. O programa `ctd_ini_teos` não está neste repositório.
2. Ajuste `load`, `nest`, `mx` e `oxii` em `hidro_TABELA2.m`. O intervalo `cteos` aparece na variante `hidro_TABELA2_kassandra.m`.
3. Execute `hidro_TABELA2.m`. Ele gera `dados_matriz.mat` com `PP1`, `TT1`, `SS1`, `DD1`, `nest` e `z`; também pode incluir `OO1`.
4. Ajuste `oxii` e `sp` em `hidro_NOVA2.m`. Este script carrega `dados_matriz.mat` e gera `dados_hidro.mat` com `SS`, `TT`, `MM` e `OO`, conforme os flags habilitados.

`hidro_TABELA2.m` chama `hidro_NOVA2.m` ao final. Portanto, para executar o fluxo completo, os dois scripts devem estar no mesmo diretório de trabalho do MATLAB.

### 2. MPS

1. Ajuste `mx` e o `load` em `mps_interpz_tabela2.m`.
2. Execute o script com uma tabela texto contendo concentração de superfície, fundo e profundidade.
3. O resultado é `dados_matriz_MPS.mat`, com a variável `MPS`.
4. Em `hidro_NOVA2.m`, defina `sp = 1` e ajuste o `load` de `dados_matriz_MPS.mat` para incluir MPS em `dados_hidro.mat`.

### 3. Dados ADCP

1. Crie `lista.txt` com os nomes dos arquivos `.ve` do ADCP.
2. Ajuste o número de horas, `l` e `z` em `adp_matriz_fund_13h_Novo.m` ou na variante apropriada.
3. Execute o script. Ele lê os arquivos `.ve`, `.vn` e `.hdr`, separa os dados por hora e gera arquivos `ve_prof_horaN.dat` e `vn_prof_horaN.dat`.
4. Ajuste `nest` e `mx` em `decomp_TABELA_CM_PRF2.m` e execute-o. O resultado é `corrente_matriz.mat`, com `PCU1`, `VE1`, `VN1` e `HOR`.
5. Ajuste a declinação magnética e o ângulo de inclinação ao norte em `decomp_NOVA2.m`.
6. Execute `decomp_NOVA2.m`. O resultado é `dados_ADCP.mat`, com `VN`, `VE`, `VT` e `DIR`.

O manual chama o programa de tabela de `decomp_tabela2`; neste repositório, o arquivo correspondente é `decomp_TABELA_CM_PRF2.m`.

### 4. Isopletas

`isopleta_mare_NOVA.m` carrega `dados_hidro.mat` e `dados_ADCP.mat`, além dos arquivos de cores e da variação de nível da maré. Ajuste `posicao_mare`, os limites dos gráficos, o tamanho da fonte e o valor de `a2` antes de executar.

O script espera arquivos auxiliares que não estão no fluxo principal do repositório, incluindo `zl_31.dat`, arquivos de cores e dados da maré.

## Arquivos principais

| Arquivo | Função |
| --- | --- |
| `hidro_TABELA2.m` | Monta `dados_matriz.mat` a partir dos dados CTD tratados. |
| `hidro_NOVA2.m` | Converte os dados hidrográficos em matrizes dimensionadas para isopletas. |
| `mps_interpz_tabela2.m` | Interpola MPS entre superfície e fundo. |
| `adp_matriz_fund_13h_Novo.m` | Lê dados ADCP e cria os arquivos por hora. |
| `decomp_TABELA_CM_PRF2.m` | Monta `corrente_matriz.mat` a partir dos arquivos ADCP por hora. |
| `decomp_NOVA2.m` | Corrige declinação/rotação e gera `dados_ADCP.mat`. |
| `isopleta_mare_NOVA.m` | Gera as isopletas com a variação de nível da superfície livre. |
| `subrotinas/` | Funções auxiliares usadas pelos scripts, incluindo `uv2intdir`, `uv2intdir2`, `weim` e suavização. |

## Variantes e arquivos históricos

O repositório contém versões alternativas e antigas que não fazem parte do fluxo principal descrito no manual:

- `adp_matriz.m` e `adp_matriz_kassandra.m`;
- `hidro_TABELA2_kassandra.m`;
- `versoes_anteriores/`, com versões anteriores de `hidro`, `decomp` e `mps`;
- `desktop.ini`, arquivos de metadados criados pelo Windows.

Não há garantia de que essas variantes tenham a mesma configuração ou resultados dos scripts principais. Para reproduzir o manual, use os arquivos da raiz descritos acima.

## Requisitos e configuração

- MATLAB compatível com os comandos usados pelos scripts.
- Os dados de entrada devem estar no diretório de trabalho do MATLAB.
- A pasta `subrotinas/` deve estar no caminho do MATLAB.
- Os parâmetros `nest`, `mx`, `l`, `z`, `cteos`, `oxii`, `sp`, `angulo` e `decl` são definidos dentro dos scripts.
- Os arquivos de entrada (`ctd_FUN_1.mat`, `lista.txt`, arquivos `.ve/.vn/.hdr`, `mps_f1.txt`, `zl_31.dat` e arquivos de cores) não são fornecidos pelo repositório.

Os scripts usam `clear all`, `close all`, `clc`, `eval`, `load` e `save` com nomes fixos. Antes de executar, confira os nomes das variáveis e dos arquivos no código.

## Manual completo convertido do DOCX

O texto abaixo foi convertido do arquivo [`doc/MANUAL DOS SCRIPTS.docx`](doc/MANUAL%20DOS%20SCRIPTS.docx) para Markdown.

### Manual dos scripts para gerar automaticamente as tabelas do Bergamo et al. (2002)

Laboratório de Hidrodinâmica Costeira, Estuarina e Águas Interiores da Universidade Federal do Maranhão (LHiCEAI/UFMA).

#### 1.1 — Tratar os dados do CTD

Primeiramente é necessário rodar os dados do CTD no `ctd_ini_teos`, que resulta em um arquivo `.mat`. Onde os dados são:

- `TC1` — Temperatura TEOS-10
- `SA1` — Salinidade usando TEOS-10
- `D2` — Densidade convencional usando TEOS-10
- `O` — Oxigênio em µmol/kg

Figura 1 — Tabela gerada no programa dos dados tratados de salinidade em um fundeio de 13 horas.

#### 2.1 — Criando tabela do CTD

No programa `hidro_TABELA2`:

1. Carregar o arquivo `.mat` gerado no `ctd_ini_teos`.
2. Colocar o número de coletas realizadas no `nest` (ex.: 13).
3. Modificar o `mx` (número de linhas da tabela final — ex.: 272). Esse valor vai depender do número de coletas realizadas e da profundidade da região. É recomendado colocar um valor alto (ex.: 1000) e depois trocar para o tamanho dos dados.
4. Colocar no `cteos` o intervalo usado no `ctd_ini_teos` (ex.: 1 metro ou 0,5).
5. Trocar o `oxii` se for rodar os dados de oxigênio dissolvido (`sim = 1`; `não = 0`).
6. Rodar o programa após os passos acima.

Tal programa resulta em um arquivo `dados_matriz.mat`. Onde os dados são:

- `TT1` — Temperatura
- `SS1` — Salinidade
- `DD1` — Densidade convencional
- `OO1` — Oxigênio
- `PP1` — Profundidade da matriz
- `nest` — Número de coletas realizadas
- `z` — Variação do nível

Tal arquivo já pode ser rodado no hidro do Bergamo et al. (2002) ou para a isopleta com variação da superfície livre.

#### 2.2 — Matriz para isopleta nova

No programa `hidro_NOVA2`:

1. Será feito o `load` do arquivo gerado pelo `hidro_TABELA2`.
2. Trocar o `oxii` se for rodar os dados de oxigênio dissolvido (`sim = 1`; `não = 0`).
3. Trocar o `sp` se for rodar os dados de MPS (`sim = 1`; `não = 0`), matriz gerada no tópico 2.3.
4. Rodar o programa após os passos acima.

Resulta em um arquivo `dados_hidro.mat`. Onde os dados são:

- `TT` — Temperatura
- `SS` — Salinidade
- `DD` — Densidade convencional
- `OO` — Oxigênio
- `zz` — Variação do nível com `smooth`

Esse arquivo pode ser aberto no programa `isopleta_mare_NOVA`.

#### 2.3 — Matriz dos dados de MPS

Abrir o programa `mps_interpz_tabela2`.

A tabela necessária desse programa é de 3 dados: concentração da superfície, fundo e profundidade (observação: profundidade do `hidro_TABELA2`, na variável `z`).

Figura 2 — Matriz `z` que representa a variação do nível ao longo das 13 horas.

1. Modificar o `mx` (observação: número de linhas do `dados_matriz.mat`).
2. Arrumar o `load` do arquivo `.txt`.
3. Rodar o programa após os passos acima.

Resulta em um arquivo `dados_matriz_MPS.mat`:

- `MPS` — Matriz do MPS na coluna com mesma dimensão do `hidro_TABELA2`.

Esse arquivo é usado no `hidro_NOVA2` para gerar a isopleta do MPS.

#### 3.1 — Tratar o dado do ADCP

1. Criar um arquivo `lista.txt`, onde se deve escrever o `nome_dos_dados_do_ADCP.ve`.
2. Colocar o número de coleta no `nest` (ex.: 13).
3. Colocar o número de pulsos para cada hora no `l` (observação: se a aquisição dos dados foi feita em 120 s, seriam 30 pulsos por hora).
4. Colocar as profundidades em `z` (observação: profundidade do `hidro_TABELA2`, na variável `z`).

Observação: caso haja mais de 13 horas, será necessário adicionar as horas extras no programa ou pegar com Laila; há uma versão feita para 60 horas.

O programa gera vários arquivos `.dat`.

#### 4.1 — Para criar tabela do ADCP

Abrir o programa `decomp_TABELA_CM_PRF2`:

1. Colocar o número de coleta no `nest` (ex.: 13).
2. Modificar o `mx` (observação: número de linhas do `dados_matriz.mat`).
3. Rodar o programa após os passos acima.

Resulta em um arquivo `corrente_matriz.mat`:

- `PCU1` — Profundidade
- `VE1` — Componente leste
- `VN1` — Componente norte
- `HOR` — Hora de coleta

Tal arquivo já pode ser rodado no `decomp` de Bergamo et al. (2002) ou para a isopleta com variação da superfície livre.

#### 4.2 — Matriz do ADCP para isopleta nova

Abrir o programa `decomp_NOVA2`:

1. O programa faz o `load` do arquivo gerado pelo `decomp_TABELA_CM_PRF2`.
2. Colocar o ângulo de inclinação ao norte (ex.: `angulo = -70`).
3. Colocar o ângulo da declinação magnética (ex.: `decl = -21`).

Observação: mais informações sobre a decomposição estão no livro de Miranda et al. (2002).

Rodar o programa após os passos acima.

Resulta em um arquivo `dados_ADCP.mat`:

- `VN` — Componente longitudinal
- `VE` — Componente transversal
- `VT` — Velocidade total
- `DIR` — Direção do vetor

Esse arquivo pode ser aberto no programa `isopleta_mare_NOVA`.

#### 5.1 — No programa Bergamo et al. (2002)

Os dados usados nos programas desses autores são `dados_matriz.mat` e `corrente_matriz.mat`. Sendo apenas necessário modificar os `load` desses programas (`decomp` e `hidro`).

Seguindo as etapas da apostila confeccionada por Bergamo et al. (2002), visto que foram apenas automatizadas as gerações das tabelas.

#### 6.1 — Isopleta

1. Arrumar as pastas dos dados e `colorbar`.
2. Abrir o programa `isopleta_mare_NOVA`.
3. O programa faz o `load` dos dados gerados pelos programas `hidro_NOVA2` e `decomp_NOVA2`.
4. Necessário a variação da maré gerada no programa `decomp` (Bergamo et al., 2002) ou pela tabela do Excel usando os dados da DHN. Tentar fazer um programa para gerar isso.
5. Fazer o ajuste da `posicao_mare`.
6. Arrumar o `plot` e tamanho da fonte da figura ao seu gosto.
7. Se necessário, mexer no valor `+2` da variável `a2`, para sobrepor dados da isopleta.

Figura 3 — Exemplo da nova isopleta de um fundeio realizado no CESM.

## Licença

Este projeto é distribuído sob a [Licença MIT](LICENSE).
