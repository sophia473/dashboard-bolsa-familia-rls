# 📊 Dashboard Analytics - Programa Bolsa Família (2026)
> **Status do Projeto:** 🟢 Concluído | **Formato de Entrega:** `.pbip` (Power BI Project)

---

## 📌 1. Visão Geral do Projeto
Este repositório contém o ecossistema de Business Intelligence desenvolvido para a auditoria, monitoramento e análise de distribuição de renda do **Programa Bolsa Família**, com dados posicionados no período de competência de **Janeiro de 2026**.

O grande diferencial técnico deste projeto é a separação rígida de visualização baseada no perfil do usuário através de **Segurança em Nível de Linha (RLS)**, garantindo governança de dados e simulando um cenário real de infraestrutura corporativa/governamental.

---

## 🛠️ 2. Arquitetura e Engenharia de Dados (ETL)
O processo de extração, transformação e carregamento foi executado via **Power Query**, garantindo otimização de performance para grandes volumes de registros.

### Principais Etapas de Tratamento:
*   **Conversão de Tipos e Moeda:** A coluna de proventos foi tipada rigorosamente como `Número Decimal Fixo (Moeda)` para evitar perdas de arredondamento em cálculos agregados.
*   **Sanitização da Competência Temporal:** A coluna original `MÊS COMPETÊNCIA` foi desmembrada estrategicamente em duas colunas de texto purificadas: `ANO` (`2026`) e `MES` (`01`), reduzindo a granularidade desnecessária de datas completas e otimizando o motor de compressão *VertiPaq*.
*   **Tabela de Usuários Dinâmicos:** Criação e modelagem da tabela `dim_usuarios_rls` para cruzamento de e-mails institucionais com chaves de acesso regionais.

---

## 📐 3. Modelagem de Dados (Star Schema)
O modelo segue rigorosamente as boas práticas do ecossistema de BI, estruturado em um esquema estrela (**Star Schema**). Esta arquitetura evita loops de filtragem e garante máxima velocidade de resposta nas medidas DAX.

### Entidades do Modelo:
*   `fato_bolsa_familia` (Tabela Fato): Contém o histórico transacional dos repasses, chaves geográficas e chaves de beneficiários.
*   `dim_regioes` (Tabela Dimensão): Tabela de busca (Lookup) contendo o mapeamento de UFs e suas respectivas macrorregiões brasileiras.
*   `dim_usuarios_rls` (Tabela Dimensão de Segurança): Mapeamento de e-mails de gestores e permissions locais de visualização.
*   `Tabela_Medidas` (Tabela de Suporte): Repositório isolado contendo exclusivamente as métricas e regras de negócio DAX do projeto.

---

## 🧪 4. Métricas e Fórmulas DAX Implementadas
As regras de negócio foram criadas utilizando funções DAX otimizadas. Abaixo estão listadas as principais fórmulas criadas na `Tabela_Medidas`:

```dax
// 1. Totalização do Volume de Recursos Financeiros Repassados
Total Repasses = SUM(fato_bolsa_familia[VALOR PARCELA])

// 2. Contagem Única de Beneficiários Atendidos no Período
Total de Beneficiários = DISTINCTCOUNT(fato_bolsa_familia[NIS FAVORECIDO])

// 3. Cálculo do Ticket Médio por Benefício Concedido
Ticket Medio = DIVIDE([Total Repasses], [Total de Beneficiários], 0)

// 4. Quantidade Absoluta de Municípios Alcançados pelo Programa
Municípios Atendidos = DISTINCTCOUNT(fato_bolsa_familia[NOME MUNICÍPIO])

🔒 5. Estrutura de Segurança Implementada (RLS)
Para simular as regras de conformidade e LGPD do Ministério, foram implantadas duas camadas distintas de Row-Level Security (RLS):

🅰️ Camada Estática (Filtros por Perfil Regional)
Papéis fixos criados na guia de modelagem com filtragem direta na dimensão geográfica dim_regioes:

Admin: Sem restrições (Acesso irrestrito a todo o território nacional).

Gestor_CentroOeste: [Regiao] = "Centro-Oeste"

Gestor_Nordeste: [Regiao] = "Nordeste"

Gestor_Norte: [Regiao] = "Norte"

Gestor_Sudeste: [Regiao] = "Sudeste"

Gestor_Sul: [Regiao] = "Sul"

🌐 Camada Dinâmica (Filtro por Usuário Logado)
Para mitigar a manutenção manual de múltiplos perfis, foi criada a função Gestor_Regional_Dinamico aplicada na tabela dim_usuarios_rls. O sistema captura a credencial do usuário no momento do login e filtra automaticamente a árvore de relacionamentos:

🖥️ 6. Design e Distribuição do Relatório
O dashboard foi projetado com técnicas de UI/UX, utilizando um tema pastel de alto contraste para facilitar a leitura visual prolongada. Ele é composto por duas páginas principais:

Visão Geral (Nacional): Dashboard estratégico focado no gerenciamento macro, exibindo KPIs consolidados do país, distribuição financeira por região e a distribuição de municípios por faixa de valor investido.

Detalhes Regionais (Analítico): Tela operacional voltada para a investigação detalhada de dados de acordo com a permissão do usuário. Inclui filtros refinados por UF, gráficos com ranking de municípios ("Top Cidades") e uma matriz aberta com a listagem exaustiva de cidades pertencentes à área de atuação do gestor logado.