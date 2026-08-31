-- =========================================================================
-- 1) raw.votacao_governador
-- =========================================================================
CREATE TABLE raw.votacao_governador (
    "SG_UF"                       CHAR(2)      NOT NULL,
    "SG_UE"                       CHAR(2),
    "CD_MUNICIPIO"                INTEGER      NOT NULL,
    "NM_MUNICIPIO"                VARCHAR(100) NOT NULL,
    "NR_ZONA"                     INTEGER,
    "NR_SECAO"                    INTEGER,
    "DS_CARGO"                    VARCHAR(50),
    "NR_VOTAVEL"                  INTEGER      NOT NULL,
    "NM_VOTAVEL"                  VARCHAR(150),
    "QT_VOTOS"                    INTEGER      NOT NULL DEFAULT 0,
    "NR_LOCAL_VOTACAO"            INTEGER,
    "SQ_CANDIDATO"                BIGINT,
    "NM_LOCAL_VOTACAO"            VARCHAR(200),
    "DS_LOCAL_VOTACAO_ENDERECO"   VARCHAR(250)
);

 ----INSERT
 
 COPY raw.votacao_governador
FROM 'C:\votacao_governador 2.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ';');

select * from raw.votacao_governador

 
-- =========================================================================
-- 2) raw.ips_brasil_ceara
-- =========================================================================

CREATE TABLE raw.ips_brasil_ceara (
    id        SERIAL PRIMARY KEY,
    municipio VARCHAR(100)  NOT NULL,
    uf        CHAR(2)       NOT NULL,
    indice_de_progresso_social NUMERIC(14,2),
    area_km2 NUMERIC(14,2),
    populacao_2025 NUMERIC(14,2),
    pib_per_capita NUMERIC(14,2),
    necessidades_humanas_basicas NUMERIC(14,2),
    fundamentos_do_bem_estar NUMERIC(14,2),
    oportunidades NUMERIC(14,2),
    nutricao_e_cuidados_medicos_basicos NUMERIC(14,2),
    agua_e_saneamento NUMERIC(14,2),
    moradia NUMERIC(14,2),
    seguranca_pessoal NUMERIC(14,2),
    acesso_ao_conhecimento_basico NUMERIC(14,2),
    acesso_a_informacao_e_comunicacao NUMERIC(14,2),
    saude_e_bem_estar NUMERIC(14,2),
    qualidade_do_meio_ambiente NUMERIC(14,2),
    direitos_individuais NUMERIC(14,2),
    liberdades_individuais_e_de_escolha NUMERIC(14,2),
    inclusao_social NUMERIC(14,2),
    acesso_a_educacao_superior NUMERIC(14,2),
    cobertura_vacinal_poliomielite NUMERIC(14,2),
    hospitalizacoes_por_condicoes_sensiveis_a_atencao_primaria NUMERIC(14,2),
    mortalidade_ajust_cond_sensiveis_atencao_primaria NUMERIC(14,2),
    mortalidade_infantil_ate_5_anos NUMERIC(14,2),
    subnutricao NUMERIC(14,2),
    abastecimento_de_agua_via_rede_de_distribuicao NUMERIC(14,2),
    esgotamento_sanitario_adequado NUMERIC(14,2),
    indice_de_abastecimento_de_agua NUMERIC(14,2),
    indice_de_perdas_de_agua_na_distribuicao NUMERIC(14,2),
    domicilios_com_coleta_de_residuos_adequada NUMERIC(14,2),
    domicilios_com_iluminacao_eletrica_adequada NUMERIC(14,2),
    domicilios_com_paredes_adequadas NUMERIC(14,2),
    domicilios_com_pisos_adequados NUMERIC(14,2),
    assassinatos_de_jovens NUMERIC(14,2),
    assassinatos_de_mulheres NUMERIC(14,2),
    homicidios NUMERIC(14,2),
    mortes_por_acidentes_de_transporte NUMERIC(14,2),
    abandono_no_ensino_fundamental NUMERIC(14,2),
    abandono_no_ensino_medio NUMERIC(14,2),
    distorcao_idade_serie_no_ensino_medio NUMERIC(14,2),
    evasao_no_ensino_medio NUMERIC(14,2),
    ideb_ensino_fundamental NUMERIC(14,2),
    reprovacao_escolar_no_ensino_medio NUMERIC(14,2),
    cobertura_de_internet_movel_4g_5g NUMERIC(14,2),
    densidade_de_internet_banda_larga_fixa NUMERIC(14,2),
    densidade_telefonia_movel NUMERIC(14,2),
    qualidade_de_internet_movel NUMERIC(14,2),
    consumo_de_ultraprocessados NUMERIC(14,2),
    expectativa_de_vida NUMERIC(14,2),
    mortalidade_entre_15_e_50_anos NUMERIC(14,2),
    mortalidades_por_doencas_cronicas_nao_transmissiveis NUMERIC(14,2),
    obesidade NUMERIC(14,2),
    suicidios NUMERIC(14,2),
    areas_verdes_urbanas NUMERIC(14,2),
    emissoes_de_co2e_por_habitante NUMERIC(14,2),
    focos_de_calor NUMERIC(14,2),
    indice_de_vulnerabilidade_climatica_dos_municipios_ivcm NUMERIC(14,2),
    supressao_da_vegetacao_primaria_e_secundaria NUMERIC(14,2),
    acesso_a_programas_de_direitos_humanos NUMERIC(14,2),
    existencia_de_acoes_para_direitos_de_minorias NUMERIC(14,2),
    indice_de_atendimento_a_demanda_de_justica NUMERIC(14,2),
    resposta_a_processos_previdenciarios NUMERIC(14,2),
    resposta_a_processos_familiares NUMERIC(14,2),
    taxa_de_congestionamento_liquida_de_processos NUMERIC(14,2),
    acesso_a_cultura_lazer_e_esporte NUMERIC(14,2),
    gravidez_na_adolescencia_19 NUMERIC(14,2),
    indice_de_vulnerabilidade_das_familias_do_cadunico_ivcad NUMERIC(14,2),
    pracas_e_parques_em_areas_urbanas NUMERIC(14,2),
    familias_em_situacao_de_rua NUMERIC(14,2),
    paridade_de_genero_na_camara_municipal NUMERIC(14,2),
    paridade_de_negros_na_camara_municipal NUMERIC(14,2),
    violencia_contra_indigenas NUMERIC(14,2),
    violencia_contra_mulheres NUMERIC(14,2),
    violencia_contra_negros NUMERIC(14,2),
    empregados_com_ensino_superior NUMERIC(14,2),
    mulheres_empregadas_com_ensino_superior NUMERIC(14,2),
    nota_mediana_no_enem NUMERIC(14,2)
);

COPY raw.ips_brasil_ceara
    (municipio, uf, indice_de_progresso_social, area_km2, populacao_2025, pib_per_capita, necessidades_humanas_basicas, fundamentos_do_bem_estar, oportunidades, nutricao_e_cuidados_medicos_basicos, agua_e_saneamento, moradia, seguranca_pessoal, acesso_ao_conhecimento_basico, acesso_a_informacao_e_comunicacao, saude_e_bem_estar, qualidade_do_meio_ambiente, direitos_individuais, liberdades_individuais_e_de_escolha, inclusao_social, acesso_a_educacao_superior, cobertura_vacinal_poliomielite, hospitalizacoes_por_condicoes_sensiveis_a_atencao_primaria, mortalidade_ajust_cond_sensiveis_atencao_primaria, mortalidade_infantil_ate_5_anos, subnutricao, abastecimento_de_agua_via_rede_de_distribuicao, esgotamento_sanitario_adequado, indice_de_abastecimento_de_agua, indice_de_perdas_de_agua_na_distribuicao, domicilios_com_coleta_de_residuos_adequada, domicilios_com_iluminacao_eletrica_adequada, domicilios_com_paredes_adequadas, domicilios_com_pisos_adequados, assassinatos_de_jovens, assassinatos_de_mulheres, homicidios, mortes_por_acidentes_de_transporte, abandono_no_ensino_fundamental, abandono_no_ensino_medio, distorcao_idade_serie_no_ensino_medio, evasao_no_ensino_medio, ideb_ensino_fundamental, reprovacao_escolar_no_ensino_medio, cobertura_de_internet_movel_4g_5g, densidade_de_internet_banda_larga_fixa, densidade_telefonia_movel, qualidade_de_internet_movel, consumo_de_ultraprocessados, expectativa_de_vida, mortalidade_entre_15_e_50_anos, mortalidades_por_doencas_cronicas_nao_transmissiveis, obesidade, suicidios, areas_verdes_urbanas, emissoes_de_co2e_por_habitante, focos_de_calor, indice_de_vulnerabilidade_climatica_dos_municipios_ivcm, supressao_da_vegetacao_primaria_e_secundaria, acesso_a_programas_de_direitos_humanos, existencia_de_acoes_para_direitos_de_minorias, indice_de_atendimento_a_demanda_de_justica, resposta_a_processos_previdenciarios, resposta_a_processos_familiares, taxa_de_congestionamento_liquida_de_processos, acesso_a_cultura_lazer_e_esporte, gravidez_na_adolescencia_19, indice_de_vulnerabilidade_das_familias_do_cadunico_ivcad, pracas_e_parques_em_areas_urbanas, familias_em_situacao_de_rua, paridade_de_genero_na_camara_municipal, paridade_de_negros_na_camara_municipal, violencia_contra_indigenas, violencia_contra_mulheres, violencia_contra_negros, empregados_com_ensino_superior, mulheres_empregadas_com_ensino_superior, nota_mediana_no_enem)
FROM 'C:\IPS Brasil 2026 - Tabela de Dados_CE (1).csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',', ENCODING 'UTF8');

select * from raw.ips_brasil_ceara

-- =========================================================================
-- 3) TABELAS DE DIMENSÃO
-- =========================================================================

-- dim_municipio -------------------------------------------------------
CREATE TABLE dinheiro.dim_municipio (
    sk_municipio     INTEGER PRIMARY KEY,
    cd_municipio_tse INTEGER NOT NULL,
    nm_municipio     VARCHAR(100) NOT NULL,
    sg_uf            CHAR(2) NOT NULL,
    area_km2         NUMERIC(12,2),
    populacao_2025   BIGINT,
    pib_per_capita   NUMERIC(14,2)
);

-- dim_candidato_parlamentar --------------------------------------------
CREATE TABLE dinheiro.dim_candidato_parlamentar (
    sk_candidato  INTEGER PRIMARY KEY,
    nr_candidato  INTEGER NOT NULL,
    nm_candidato  VARCHAR(150) NOT NULL,
    ds_cargo      VARCHAR(50)  NOT NULL
);
-- dim_indicador_ips -----------------------------------------------------
CREATE TABLE dinheiro.dim_indicador_ips (
    sk_indicador       INTEGER PRIMARY KEY,
    nm_indicador       VARCHAR(100) NOT NULL,
    nm_dimensao_ips    VARCHAR(100) NOT NULL,
    nm_componente_ips  VARCHAR(100) NOT NULL
);

- =========================================================
-- dinheiro.dim_indicador_ips
-- Estrutura hierárquica fixa do IPS Brasil 2026 (3 dimensões,
-- 12 componentes, 57 indicadores) — não depende da RAW.
-- =========================================================
 
INSERT INTO dinheiro.dim_indicador_ips (sk_indicador, nm_indicador, nm_dimensao_ips, nm_componente_ips) VALUES
-- Necessidades Humanas Básicas
(1,  'Cobertura Vacinal (poliomielite)',                                   'Necessidades Humanas Básicas', 'Nutrição e Cuidados Médicos Básicos'),
(2,  'Hospitalizações por Condições Sensíveis à Atenção Primária',         'Necessidades Humanas Básicas', 'Nutrição e Cuidados Médicos Básicos'),
(3,  'Mortalidade Ajustada por Condições Sensíveis à Atenção Primária',    'Necessidades Humanas Básicas', 'Nutrição e Cuidados Médicos Básicos'),
(4,  'Mortalidade Infantil até 5 anos',                                    'Necessidades Humanas Básicas', 'Nutrição e Cuidados Médicos Básicos'),
(5,  'Subnutrição',                                                        'Necessidades Humanas Básicas', 'Nutrição e Cuidados Médicos Básicos'),
(6,  'Abastecimento de Água Via Rede de Distribuição',                     'Necessidades Humanas Básicas', 'Água e Saneamento'),
(7,  'Esgotamento Sanitário Adequado',                                     'Necessidades Humanas Básicas', 'Água e Saneamento'),
(8,  'Índice de Abastecimento de Água',                                    'Necessidades Humanas Básicas', 'Água e Saneamento'),
(9,  'Índice de Perdas de Água na Distribuição',                           'Necessidades Humanas Básicas', 'Água e Saneamento'),
(10, 'Domicílios com Coleta de Resíduos Adequada',                         'Necessidades Humanas Básicas', 'Moradia'),
(11, 'Domicílios com Iluminação Elétrica Adequada',                        'Necessidades Humanas Básicas', 'Moradia'),
(12, 'Domicílios com Paredes Adequadas',                                   'Necessidades Humanas Básicas', 'Moradia'),
(13, 'Domicílios com Pisos Adequados',                                     'Necessidades Humanas Básicas', 'Moradia'),
(14, 'Assassinatos de Jovens',                                             'Necessidades Humanas Básicas', 'Segurança Pessoal'),
(15, 'Assassinatos de Mulheres',                                           'Necessidades Humanas Básicas', 'Segurança Pessoal'),
(16, 'Homicídios',                                                         'Necessidades Humanas Básicas', 'Segurança Pessoal'),
(17, 'Mortes por Acidentes de Transporte',                                 'Necessidades Humanas Básicas', 'Segurança Pessoal'),
 
-- Fundamentos do Bem-estar
(18, 'Abandono no Ensino Fundamental',                                     'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(19, 'Abandono no Ensino Médio',                                           'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(20, 'Distorção Idade-Série no Ensino Médio',                              'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(21, 'Evasão no Ensino Médio',                                             'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(22, 'Ideb Ensino Fundamental',                                            'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(23, 'Reprovação Escolar no Ensino Médio',                                 'Fundamentos do Bem-estar', 'Acesso ao Conhecimento Básico'),
(24, 'Cobertura de Internet Móvel (4G/5G)',                                'Fundamentos do Bem-estar', 'Acesso à Informação e Comunicação'),
(25, 'Densidade de Internet Banda Larga Fixa',                             'Fundamentos do Bem-estar', 'Acesso à Informação e Comunicação'),
(26, 'Densidade Telefonia Móvel',                                          'Fundamentos do Bem-estar', 'Acesso à Informação e Comunicação'),
(27, 'Qualidade de Internet Móvel',                                        'Fundamentos do Bem-estar', 'Acesso à Informação e Comunicação'),
(28, 'Consumo de ultraprocessados',                                        'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(29, 'Expectativa de Vida',                                                'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(30, 'Mortalidade entre 15 e 50 anos',                                     'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(31, 'Mortalidades por Doenças Crônicas Não Transmissíveis',               'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(32, 'Obesidade',                                                          'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(33, 'Suicídios',                                                          'Fundamentos do Bem-estar', 'Saúde e Bem-estar'),
(34, 'Áreas Verdes Urbanas',                                               'Fundamentos do Bem-estar', 'Qualidade do Meio Ambiente'),
(35, 'Emissões de CO₂e por Habitante',                                     'Fundamentos do Bem-estar', 'Qualidade do Meio Ambiente'),
(36, 'Focos de Calor',                                                     'Fundamentos do Bem-estar', 'Qualidade do Meio Ambiente'),
(37, 'Índice de Vulnerabilidade Climática dos Municípios (IVCM)',          'Fundamentos do Bem-estar', 'Qualidade do Meio Ambiente'),
(38, 'Supressão da Vegetação Primária e Secundária',                       'Fundamentos do Bem-estar', 'Qualidade do Meio Ambiente'),
 
-- Oportunidades
(39, 'Acesso a Programas de Direitos Humanos',                             'Oportunidades', 'Direitos Individuais'),
(40, 'Existência de Ações para Direitos de Minorias',                      'Oportunidades', 'Direitos Individuais'),
(41, 'Índice de Atendimento à Demanda de Justiça',                         'Oportunidades', 'Direitos Individuais'),
(42, 'Resposta a Processos Previdenciários',                               'Oportunidades', 'Direitos Individuais'),
(43, 'Resposta a Processos Familiares',                                    'Oportunidades', 'Direitos Individuais'),
(44, 'Taxa de Congestionamento Líquida de Processos',                      'Oportunidades', 'Direitos Individuais'),
(45, 'Acesso à Cultura, Lazer e Esporte',                                  'Oportunidades', 'Liberdades Individuais e de Escolha'),
(46, 'Gravidez na Adolescência (<19)',                                     'Oportunidades', 'Liberdades Individuais e de Escolha'),
(47, 'Índice de Vulnerabilidade das Famílias do CadÚnico (IVCAD)',         'Oportunidades', 'Liberdades Individuais e de Escolha'),
(48, 'Praças e Parques em Áreas Urbanas',                                  'Oportunidades', 'Liberdades Individuais e de Escolha'),
(49, 'Famílias em Situação de Rua',                                        'Oportunidades', 'Liberdades Individuais e de Escolha'),
(50, 'Paridade de Gênero na Câmara Municipal',                             'Oportunidades', 'Inclusão Social'),
(51, 'Paridade de Negros na Câmara Municipal',                             'Oportunidades', 'Inclusão Social'),
(52, 'Violência Contra Indígenas',                                        'Oportunidades', 'Inclusão Social'),
(53, 'Violência Contra Mulheres',                                         'Oportunidades', 'Inclusão Social'),
(54, 'Violência Contra Negros',                                           'Oportunidades', 'Inclusão Social'),
(55, 'Empregados com Ensino Superior',                                    'Oportunidades', 'Acesso à Educação Superior'),
(56, 'Mulheres Empregadas com Ensino Superior',                           'Oportunidades', 'Acesso à Educação Superior'),
(57, 'Nota Mediana no Enem',                                              'Oportunidades', 'Acesso à Educação Superior');

-- =========================================================
CREATE EXTENSION IF NOT EXISTS unaccent;
 
-- =========================================================
-- dinheiro.dim_municipio
-- Base: raw.votacao_governador (tem o código TSE, obrigatório)
-- Enriquecida com: raw.ips_brasil_ceara (área, população, PIB per capita)
-- =========================================================
INSERT INTO dinheiro.dim_municipio
    (sk_municipio, cd_municipio_tse, nm_municipio, sg_uf, area_km2, populacao_2025, pib_per_capita)
SELECT
    ROW_NUMBER() OVER (ORDER BY v.cd_municipio_tse)      AS sk_municipio,
    v.cd_municipio_tse,
    v.nm_municipio,
    v.sg_uf,
    i.area_km2,
    i.populacao_2025::BIGINT,
    i.pib_per_capita
FROM (
    SELECT DISTINCT
        "CD_MUNICIPIO" AS cd_municipio_tse,
        "NM_MUNICIPIO" AS nm_municipio,
        "SG_UF"        AS sg_uf
    FROM raw.votacao_governador
) v
LEFT JOIN raw.ips_brasil_ceara i
    ON UPPER(unaccent(i.municipio)) = UPPER(unaccent(v.nm_municipio));
 
-- =========================================================
-- dinheiro.dim_candidato_parlamentar
-- Base: raw.votacao_governador, candidatos distintos
-- =========================================================
INSERT INTO dinheiro.dim_candidato_parlamentar
    (sk_candidato, nr_candidato, nm_candidato, ds_cargo)
SELECT
    ROW_NUMBER() OVER (ORDER BY nr_candidato) AS sk_candidato,
    nr_candidato,
    nm_candidato,
    ds_cargo
FROM (
    SELECT DISTINCT
        "NR_VOTAVEL" AS nr_candidato,
        "NM_VOTAVEL" AS nm_candidato,
        "DS_CARGO"   AS ds_cargo
    FROM raw.votacao_governador
) c;

-- =========================================================================
-- 4) TABELAS FATO
-- =========================================================================
 
-- ---------------------------------------------------------------
-- fato_ips_indicador
-- Grão: 1 linha por município x indicador do IPS
-- ---------------------------------------------------------------
CREATE TABLE dinheiro.fato_ips_indicador (
    sk_municipio  INTEGER NOT NULL REFERENCES dinheiro.dim_municipio(sk_municipio),
    sk_indicador  INTEGER NOT NULL REFERENCES dinheiro.dim_indicador_ips(sk_indicador),
    vl_indicador  NUMERIC(14,4),
    PRIMARY KEY (sk_municipio, sk_indicador)
);
 
-- ---------------------------------------------------------------
-- fato_votacao_governador
-- Grão: 1 linha por município x candidato (votos agregados)
-- ---------------------------------------------------------------
CREATE TABLE dinheiro.fato_votacao_governador (
    sk_municipio  INTEGER NOT NULL REFERENCES dinheiro.dim_municipio(sk_municipio),
    sk_candidato  INTEGER NOT NULL REFERENCES dinheiro.dim_candidato_parlamentar(sk_candidato),
    qt_votos      BIGINT  NOT NULL,
    PRIMARY KEY (sk_municipio, sk_candidato)
);
 
-- =========================================================================
-- 5) ETL - carga das fatos a partir da RAW
-- =========================================================================
 
-- ---------------------------------------------------------------
-- 2.1) fato_ips_indicador
-- A tabela raw.ips_brasil_ceara está "larga" (1 coluna por indicador).
-- Fazemos o UNPIVOT via jsonb_each_text (to_jsonb da linha) e casamos
-- cada coluna com seu sk_indicador através do mapa abaixo (mesma ordem
-- usada na carga de dim_indicador_ips).
-- ---------------------------------------------------------------
WITH mapa_indicador (sk_indicador, col_key) AS (
    VALUES
    (1, 'cobertura_vacinal_poliomielite'),
    (2, 'hospitalizacoes_por_condicoes_sensiveis_a_atencao_primaria'),
    (3, 'mortalidade_ajust_cond_sensiveis_atencao_primaria'),
    (4, 'mortalidade_infantil_ate_5_anos'),
    (5, 'subnutricao'),
    (6, 'abastecimento_de_agua_via_rede_de_distribuicao'),
    (7, 'esgotamento_sanitario_adequado'),
    (8, 'indice_de_abastecimento_de_agua'),
    (9, 'indice_de_perdas_de_agua_na_distribuicao'),
    (10, 'domicilios_com_coleta_de_residuos_adequada'),
    (11, 'domicilios_com_iluminacao_eletrica_adequada'),
    (12, 'domicilios_com_paredes_adequadas'),
    (13, 'domicilios_com_pisos_adequados'),
    (14, 'assassinatos_de_jovens'),
    (15, 'assassinatos_de_mulheres'),
    (16, 'homicidios'),
    (17, 'mortes_por_acidentes_de_transporte'),
    (18, 'abandono_no_ensino_fundamental'),
    (19, 'abandono_no_ensino_medio'),
    (20, 'distorcao_idade_serie_no_ensino_medio'),
    (21, 'evasao_no_ensino_medio'),
    (22, 'ideb_ensino_fundamental'),
    (23, 'reprovacao_escolar_no_ensino_medio'),
    (24, 'cobertura_de_internet_movel_4g_5g'),
    (25, 'densidade_de_internet_banda_larga_fixa'),
    (26, 'densidade_telefonia_movel'),
    (27, 'qualidade_de_internet_movel'),
    (28, 'consumo_de_ultraprocessados'),
    (29, 'expectativa_de_vida'),
    (30, 'mortalidade_entre_15_e_50_anos'),
    (31, 'mortalidades_por_doencas_cronicas_nao_transmissiveis'),
    (32, 'obesidade'),
    (33, 'suicidios'),
    (34, 'areas_verdes_urbanas'),
    (35, 'emissoes_de_co2e_por_habitante'),
    (36, 'focos_de_calor'),
    (37, 'indice_de_vulnerabilidade_climatica_dos_municipios_ivcm'),
    (38, 'supressao_da_vegetacao_primaria_e_secundaria'),
    (39, 'acesso_a_programas_de_direitos_humanos'),
    (40, 'existencia_de_acoes_para_direitos_de_minorias'),
    (41, 'indice_de_atendimento_a_demanda_de_justica'),
    (42, 'resposta_a_processos_previdenciarios'),
    (43, 'resposta_a_processos_familiares'),
    (44, 'taxa_de_congestionamento_liquida_de_processos'),
    (45, 'acesso_a_cultura_lazer_e_esporte'),
    (46, 'gravidez_na_adolescencia_19'),
    (47, 'indice_de_vulnerabilidade_das_familias_do_cadunico_ivcad'),
    (48, 'pracas_e_parques_em_areas_urbanas'),
    (49, 'familias_em_situacao_de_rua'),
    (50, 'paridade_de_genero_na_camara_municipal'),
    (51, 'paridade_de_negros_na_camara_municipal'),
    (52, 'violencia_contra_indigenas'),
    (53, 'violencia_contra_mulheres'),
    (54, 'violencia_contra_negros'),
    (55, 'empregados_com_ensino_superior'),
    (56, 'mulheres_empregadas_com_ensino_superior'),
    (57, 'nota_mediana_no_enem')
)
INSERT INTO dinheiro.fato_ips_indicador (sk_municipio, sk_indicador, vl_indicador)
SELECT
    m.sk_municipio,
    mi.sk_indicador,
    NULLIF(j.value, '')::NUMERIC
FROM raw.ips_brasil_ceara t
CROSS JOIN LATERAL jsonb_each_text(to_jsonb(t)) AS j(key, value)
JOIN mapa_indicador mi
    ON mi.col_key = j.key
JOIN dinheiro.dim_municipio m
    ON UPPER(unaccent(m.nm_municipio)) = UPPER(unaccent(t.municipio));
 
-- ---------------------------------------------------------------
-- 2.2) fato_votacao_governador
-- Agrega os votos (que na RAW estão por zona/seção) no grão
-- município x candidato.
-- ---------------------------------------------------------------
INSERT INTO dinheiro.fato_votacao_governador (sk_municipio, sk_candidato, qt_votos)
SELECT
    m.sk_municipio,
    c.sk_candidato,
    SUM(v."QT_VOTOS") AS qt_votos
FROM raw.votacao_governador v
JOIN dinheiro.dim_municipio m
    ON m.cd_municipio_tse = v."CD_MUNICIPIO"
JOIN dinheiro.dim_candidato_parlamentar c
    ON c.nr_candidato = v."NR_VOTAVEL"
   AND c.ds_cargo     = v."DS_CARGO"
GROUP BY m.sk_municipio, c.sk_candidato;
 -- =========================================================================
-- 3) VIEWS =======================
-- ---------------------------------------------------------------
-- 3.1) vw_ips_indicador_municipio
-- Fato IPS já "achatado" com os atributos das dimensões.
-- ---------------------------------------------------------------
CREATE VIEW dinheiro.vw_ips_indicador_municipio AS
SELECT
    m.nm_municipio,
    m.sg_uf,
    m.populacao_2025,
    m.pib_per_capita,
    di.nm_dimensao_ips,
    di.nm_componente_ips,
    di.nm_indicador,
    f.vl_indicador
FROM dinheiro.fato_ips_indicador f
JOIN dinheiro.dim_municipio m     ON m.sk_municipio = f.sk_municipio
JOIN dinheiro.dim_indicador_ips di ON di.sk_indicador = f.sk_indicador;
 
-- ---------------------------------------------------------------
-- 3.2) vw_resultado_eleicao_municipio
-- Fato de votação achatado, com % de votos do candidato dentro do
-- município (window function).
-- ---------------------------------------------------------------
CREATE VIEW dinheiro.vw_resultado_eleicao_municipio AS
SELECT
    m.nm_municipio,
    m.sg_uf,
    c.nm_candidato,
    c.ds_cargo,
    f.qt_votos,
    SUM(f.qt_votos) OVER (PARTITION BY f.sk_municipio)                AS total_votos_municipio,
    ROUND(
        100.0 * f.qt_votos / NULLIF(SUM(f.qt_votos) OVER (PARTITION BY f.sk_municipio), 0)
    , 2)                                                               AS pct_votos_municipio,
    RANK() OVER (PARTITION BY f.sk_municipio ORDER BY f.qt_votos DESC) AS posicao_no_municipio
FROM dinheiro.fato_votacao_governador f
JOIN dinheiro.dim_municipio m           ON m.sk_municipio = f.sk_municipio
JOIN dinheiro.dim_candidato_parlamentar c ON c.sk_candidato = f.sk_candidato;
 
-- ---------------------------------------------------------------
-- 3.3) vw_panorama_municipio
-- Cruzamento central do trabalho: 1 linha por município com o
-- IPS geral, PIB/população e o candidato vencedor da eleição.
-- ---------------------------------------------------------------
CREATE VIEW dinheiro.vw_panorama_municipio AS
SELECT
    m.nm_municipio,
    m.sg_uf,
    m.populacao_2025,
    m.pib_per_capita,
    i.indice_de_progresso_social AS ips_geral,
    v.nm_candidato                AS candidato_vencedor,
    v.qt_votos                    AS votos_vencedor,
    v.total_votos_municipio,
    v.pct_votos_municipio         AS pct_votos_vencedor
FROM dinheiro.dim_municipio m
LEFT JOIN raw.ips_brasil_ceara i
    ON UPPER(unaccent(i.municipio)) = UPPER(unaccent(m.nm_municipio))
LEFT JOIN dinheiro.vw_resultado_eleicao_municipio v
    ON v.nm_municipio = m.nm_municipio
   AND v.posicao_no_municipio = 1;

