DW — IPS x Eleição para Governador (Ceará)
===========================================

Data Warehouse construído para o Trabalho do Módulo 1 de SQL: cruza o Índice
de Progresso Social (IPS Brasil 2026) dos municípios do Ceará com o resultado
da eleição para Governador, para investigar se existe relação entre
desenvolvimento social e comportamento eleitoral por município.

Projeto em dupla — Erico Cardoso e Matheus Bandeira

OBJETIVO
--------
Construir a arquitetura de um Data Warehouse, realizar o processo de ETL
inteiramente em SQL, estruturar os dados em modelagem dimensional (fatos e
dimensões) e carregar o resultado em um dashboard no Power BI.


ARQUITETURA
-----------
O banco (PostgreSQL) está organizado em dois schemas:

raw — dados brutos, carregados sem tratamento, na granularidade original das
fontes:
  - raw.ips_brasil_ceara: IPS Brasil 2026, recorte Ceará (1 linha por
    município, 57 indicadores em colunas).
  - raw.votacao_governador: resultado da votação para Governador, por
    zona/seção eleitoral (fonte TSE).

dinheiro — o Data Warehouse propriamente dito, em esquema dimensional
(constelação de fatos com dimensões conformadas).


MODELO DIMENSIONAL
-------------------

Dimensões:

  dim_municipio
    Grão: 1 linha por município do Ceará

  dim_candidato_parlamentar
    Grão: 1 linha por candidato/cargo

  dim_indicador_ips
    Grão: 1 linha por indicador do IPS (57), com hierarquia
    dimensão -> componente -> indicador

Fatos:

  fato_ips_indicador
    Grão: município x indicador
    Medida: vl_indicador
    Aditividade: NÃO aditiva (taxas/índices — agregar por média,
    idealmente ponderada por população)

  fato_votacao_governador
    Grão: município x candidato
    Medida: qt_votos
    Aditividade: totalmente aditiva

As duas fatos compartilham dim_municipio, o que permite analisar IPS e
eleição lado a lado sem duplicar o cadastro de municípios.


VIEWS 
----------------------------
  vw_ips_indicador_municipio
    Fato do IPS achatado com dimensão/componente/indicador.

  vw_resultado_eleicao_municipio
    Fato de votação achatado, com % de votos e ranking do candidato
    por município.

  vw_panorama_municipio
    1 linha por município: IPS geral, PIB per capita, população,
    candidato vencedor, % de votos, e ranking pronto dos 10
    maiores/menores IPS (rank_maior_ips, rank_menor_ips) — evita
    depender de DAX no Power BI.


ETL (100% SQL)
---------------
Dois pontos técnicos centrais do processo:

1. Reconciliação de nomes de município entre fontes — a votação (TSE) traz
   nomes em CAIXA ALTA sem acento (EUSEBIO); o IPS traz em formato legível
   com acento (Eusébio). O JOIN normaliza os dois lados com
   UPPER(unaccent(...)).

2. Unpivot da planilha do IPS — a fonte chega "larga" (1 coluna por
   indicador). Em vez de escrever 57 SELECTs manuais, o unpivot é feito
   convertendo cada linha em JSON (to_jsonb) e abrindo em pares chave/valor
   com jsonb_each_text, casando cada chave com o sk_indicador
   correspondente.



DASHBOARD (Power BI)
---------------------
Duas páginas, conectadas às views do schema dinheiro:

  Página 1 — mapa do Ceará por candidato vencedor, ranking dos 10
  municípios com maior/menor IPS, total de votos por candidato.

  Página 2 — gráfico de dispersão (IPS geral x % de votos do candidato
  vencedor, tamanho = população, cor = candidato), a visualização
  central do trabalho.


PRINCIPAIS DECISÕES E DESAFIOS
-------------------------------
  - Separação em dois fatos (não um só) por terem grãos e naturezas de
    medida diferentes.
  - Distinção entre medida aditiva (qt_votos) e não aditiva
    (vl_indicador) — decisão explícita de modelagem, não um detalhe
    técnico incidental.
  - Ranking dos municípios resolvido com RANK() já na view, para que o
    filtro no Power BI seja apenas "menor ou igual a 10", sem
    necessidade de medidas DAX.


STACK
-----
PostgreSQL (schemas raw e dinheiro, extensão unaccent) + Power BI.
