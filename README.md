# CEAP 2.0 - Planilha Automatizada de Cálculo de Risco de Erro Judicial

![Versão](https://img.shields.io/badge/versão-2.0--fev2026-blue)
![Licença](https://img.shields.io/badge/licença-MP_4.0-green)
![Status](https://img.shields.io/badge/status-em_produção-success)

## 📋 Sobre o Projeto

O **CEAP 2.0 (Checklist de Erro e Acerto no Processo Penal)** é uma ferramenta operacional desenvolvida para quantificar objetivamente o risco de erro judicial com base em vulnerabilidades cognitivas identificadas durante a investigação e formação da opinio delicti.

Esta planilha automatizada converte respostas qualitativas do checklist em métricas quantitativas de risco, permitindo:

- Classificação objetiva dos casos em níveis de risco (Baixo/Médio/Alto/Crítico)
- Priorização automática para revisão pelas Unidades Especializadas de Revisão Criminal (UERCs)
- Identificação de padrões institucionais de erro
- Monitoramento longitudinal da eficácia das intervenções

## 🧮 Fórmula de Cálculo do Risco Total de Erro (RTE)

O RTE é calculado pela seguinte fórmula:

**RTE = (RRF × 0,40) + (IRH × 0,35) + (IFP × 0,25)**

Onde:
- **RRF** (Risco de Red Flags): Pontuação baseada nos red flags da Camada 1 (0-68 pontos)
- **IRH** (Índice de Reinterpretação Hierárquica): Mede a probabilidade de exculpatórias terem sido reinterpretadas (0-75 pontos)
- **IFP** (Índice de Fixação Prematura): Avalia se houve tunnel vision eliminando hipóteses alternativas (0-70 pontos)

### Classificação Automática

| Faixa de RTE | Classificação | Ação Obrigatória |
|--------------|---------------|------------------|
| 0–25 pontos | Risco Baixo | Denúncia pode ser oferecida sem restrições |
| 26–50 pontos | Risco Médio | Recomenda-se revisão por promotor sênior |
| 51–75 pontos | Risco Alto | Exige revisão obrigatória + justificativa escrita |
| 76–100 pontos | Risco Crítico | Denúncia bloqueada até correção das vulnerabilidades |

## 📁 Estrutura da Planilha

A planilha contém **7 abas interligadas**:

### Aba 1: DADOS DO CASO
Registro inicial com identificação do caso, comarca, tipo penal e promotor responsável.

### Aba 2: CEAP 2.0
Checklist interativo com três camadas:
- **Camada 1**: Red flags processuais (reconhecimento sem blinding, confissão não gravada, etc.)
- **Camada 2**: Índice de Reinterpretação Hierárquica
- **Camada 3**: Índice de Fixação Prematura

Funcionalidades:
- Validação em tempo real com pausa obrigatória de 72h ao marcar red flags
- Alertas contextuais para palavras-chave suspeitas
- Links para jurisprudência

### Aba 3: CÁLCULO DE RISCO
Motor analítico que converte respostas em métricas quantitativas. Contém as fórmulas detalhadas para cada componente.

### Aba 4: DASHBOARD VISUAL
Gráficos dinâmicos atualizados em tempo real:
- Distribuição de risco por categoria
- Tendência temporal
- Red flags mais frequentes
- Correlação RTE × absolvições

### Aba 5: RESULTADOS FINAIS
Acompanhamento longitudinal dos desfechos processuais para validação empírica do modelo.

### Aba 6: RELATÓRIO ESTATÍSTICO
Geração automática de relatórios mensais/semestrais com:
- Resumo executivo
- Top 5 red flags com sugestões de intervenção
- Comparativo com períodos anteriores
- Lista de casos críticos não resolvidos

### Aba 7: CONFIGURAÇÕES
Personalização institucional de parâmetros:
- Limites de cada faixa de risco
- Pesos dos componentes (RRF, IRH, IFP)
- Cores e identidade visual

## 🚀 Como Usar

### Acesso Online
A planilha está disponível online através do QR Code abaixo:
