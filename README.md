# 🏥 Análise de Atendimentos e Fluxo de Pacientes no Pronto-Socorro

Este projeto realiza uma análise exploratória de dados (EDA) e estatística detalhada sobre o tempo de espera no pronto-socorro, correlacionando-o com o perfil demográfico dos pacientes, níveis de triagem de risco clínico, tipos de convênio e os desfechos finais do atendimento.

---

## 📋 Visão Geral do Projeto

O principal objetivo é entender os gargalos no tempo de atendimento de uma unidade hospitalar e validar a consistência e integridade das informações geradas pelo sistema de triagem de risco.

### 🛠️ Estrutura dos Dados Originais
O projeto baseia-se em duas tabelas principais unificadas via chave comum `paciente_id`:
1. **Pacientes (`pacientes.csv`)**: Contém dados cadastrais como `paciente_id`, `nome_ficticio`, `data_nascimento`, `sexo` e dados de convênio.
2. **Atendimentos (`atendimentos.csv`)**: Contém dados clínicos específicos da visita, como `data_hora_chegada`, `sintoma_principal`, `nivel_triagem` (protocolo de Manchester), `tempo_espera_min` e `desfecho`.

---

## 🔍 Etapas de Preparação e Saneamento

Durante a exploração inicial, foram realizados os seguintes procedimentos fundamentais para garantir a qualidade da análise:

*   **Integração de Dados (`Merge`)**: Cruzamento das bases cadastral e clínica para consolidar o histórico completo de cada atendimento (`df_paciente_atendimento`).
*   **Cálculo da Idade Dinâmica**: Conversão de strings de data para `datetime` e cálculo preciso da idade dos pacientes no exato momento da chegada ao pronto-socorro.
*   **Identificação de Inconsistência Temporal**: Detecção de registros com idade negativa devido a um comportamento inesperado no script gerador (`gerar_bases.py`), onde datas de nascimento futuras (até 2026) foram associadas a atendimentos passados (2025).
*   **Tratamento de Dados**: Criação de um subset saneado (`df_idade_valida`) contendo apenas idades válidas ($\ge 0$) para análises de distribuição etária corretas.

---

## 📈 Principais Análises & Métricas

### ⚡ Tempo de Espera Geral
*   **Média Geral**: ~63.40 minutos
*   **Mediana**: 51.00 minutos
*   **Desvio Padrão**: ~51.79 minutos (alta dispersão)
*   **Amplitude**: 358 minutos (de 0 min a quase 6 horas de espera máxima)

### 🚦 Triagem de Risco (Manchester)
Análise do tempo de espera estratificado por prioridade clínica:
*   **Vermelho** (Emergência imediata)
*   **Laranja** (Muito urgente)
*   **Amarelo** (Urgente)
*   **Verde** (Pouco urgente)
*   **Azul** (Não urgente)

*A relação esperada é que maior gravidade resulte em menor tempo de espera.*

### 💳 Tipo de Convênio e Desfechos
*   Avaliação se há disparidade de tempo de espera entre beneficiários do **SUS** vs. **Convênios Privados**.
*   Investigação de como o tempo de espera pode influenciar o desfecho final do paciente (ex: alta, internação, encaminhamento ou evasão/não comparecimento).

---

## 🖥️ Tecnologias Utilizadas
*   **Python 3**
*   **Pandas & NumPy** (Manipulação, fusão e saneamento dos dados)
*   **Plotly Express** (Visualizações interativas e distribuição por boxplots)
*   **Matplotlib & Seaborn** (Histrogramas e análise de frequência de idades)
```
