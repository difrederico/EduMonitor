# Metodologia de Pesquisa - CogniKids

**Sistema de Monitoramento Pervasivo para Educação Inclusiva**

---

## 1. Contextualização e Questão de Pesquisa

### 1.1 Problema de Pesquisa

A educação inclusiva enfrenta desafios críticos de escalabilidade. Dados recentes indicam um **aumento de 44,4% nas matrículas de estudantes com Transtorno do Espectro Autista (TEA)** na educação básica entre 2023 e 2024 (MEC, 2024). Contudo, há uma **lacuna crítica entre a necessidade de suporte individualizado e a capacidade pedagógica disponível**.

Nesse contexto, a literatura recente aponta que **sinais fisiológicos** (frequência cardíaca, condutância eletrotérmica) oferecem janelas de oportunidade para **predição precoce de crises comportamentais** (Imbiriba et al., 2023; Emezie et al., 2024), superando a latência da intervenção reativa baseada apenas em observação visual.

### 1.2 Questão Central de Pesquisa

**"Qual é a viabilidade técnica de uma arquitetura pervasiva IoT distribuída com Machine Learning para detecção contínua e transparente de padrões emocionais em dados biométricos sintéticos, visando fundamentar futuros sistemas de suporte à educação inclusiva?"**

### 1.3 Quadro Teórico: Computação Ubíqua e Calm Technology

O projeto fundamenta-se no **paradigma da Computação Ubíqua (Pervasive Computing)** de Mark Weiser (1991), onde tecnologia se dissolve no ambiente cotidiano, tornando-se invisível e onipresente sem exigir atenção consciente do usuário.

Complementarmente, o conceito de **_Calm Technology_** (Weiser & Brown, 1996) orienta o design do CogniKids: sistemas que **informam sem sobrecarregar** a atenção humana, permitindo que professores e educadores continuem focados na pedagogia enquanto a tecnologia opera transparentemente em background.

---

## 2. Objetivos

### 2.1 Objetivo Geral

Propor e validar **tecnicamente** o CogniKids como uma **Prova de Conceito (PoC)** de um ecossistema ubíquo integrado para monitoramento contínuo de estados emocionais em estudantes neurodivergentes.

### 2.2 Objetivos Específicos

1. **Desenvolver uma arquitetura híbrida resiliente** operando de forma transparente no ambiente escolar, desacoplada de dependências de hardware heterogêneo
2. **Implementar um modelo de Machine Learning (Random Forest)** capaz de detectar crises simuladas com **alta sensibilidade (≥84%)**, habilitando resposta em tempo real
3. **Estruturar um dashboard de visualização** sensível ao contexto, fornecendo suporte à decisão docente com alertas imediatos

### 2.3 Contribuição Científica Principal

Demonstração de **viabilidade técnica e arquitetural** de um **sistema pervasivo de baixo custo e alta disponibilidade**, preenchendo a lacuna identificada na literatura brasileira sobre integração simultânea de:
- Monitoramento fisiológico pervasivo (IoT)
- Machine Learning em tempo real
- Suporte pedagógico imediato
- Design para ambientes educacionais

---

## 3. Arquitetura Técnica

### 3.1 Modelo Arquitetural: Orientação a Eventos em Camadas

O CogniKids foi construído sobre uma **arquitetura distribuída orientada a eventos**, estruturada em **quatro camadas desacopladas**:

```
┌─────────────────────────────────────────┐
│   Camada de Inteligência (IA)           │
│   - Random Forest (100 estimadores)     │
│   - Alertas em tempo real               │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   Camada de Processamento               │
│   - Worker assíncrono Python            │
│   - Redis (buffer sub-ms)               │
│   - MongoDB (persistência)              │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   Camada de Comunicação                 │
│   - MQTT (Mosquitto Broker)             │
│   - Pub/Sub (reduz banda em 93%)        │
│   - TLS para segurança (LGPD)           │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│   Camada de Percepção                   │
│   - Sensores vestíveis simulados        │
│   - BPM, GSR, Índice de Movimento      │
└─────────────────────────────────────────┘
```

Cada estágio opera de forma **autônoma e transparente**, refletindo os princípios fundamentais da Computação Ubíqua.

### 3.2 Justificativas Técnicas por Camada

#### **Camada de Comunicação: Por que MQTT?**

A escolha do protocolo **MQTT** foi baseada em três critérios objetivos:

| Critério | MQTT | HTTP/REST | AMQP |
|----------|------|-----------|------|
| **Modelo** | Pub/Sub (sem polling) | Request/Response | Pub/Sub com overhead |
| **Economia de banda** | -93% vs HTTP | Baseline | -40% vs HTTP |
| **Overhead de cabeçalho** | 2 bytes (mín.) | ~60 bytes | ~8 bytes |
| **Adequação a IoT** | ✅ Otimizado | ❌ Pesado | ⚠️ Complexo |

**Broker Mosquitto**: Software livre, auditado pela comunidade, suporte nativo TLS, conformidade LGPD.

#### **Camada de Processamento: Por que Redis?**

O **Redis** foi selecionado como buffer de mensagens (em vez de RabbitMQ ou Kafka) porque:

- **Latência sub-milissegundo**: Estrutura de dados em memória, operação `BRPOP` nativa
- **Simplicidade operacional**: Sem dependências complexas de broker dedicado
- **Desacoplamento elástico**: Desacopla ingestão de processamento, evitando saturação sob carga variável
- **Perfil de carga esperado**: ~27 sensores simultâneos em ambiente escolar

#### **Persistência: Por que MongoDB?**

- **Esquema flexível**: Permite incorporar novos tipos de sensores sem migrações custosas
- **Consultabilidade JSON nativa**: Dados já serializados em JSON na camada de percepção
- **Heterogeneidade evolutiva**: Registros fisiológicos variam conforme iterações do sistema

---

## 4. Metodologia de Dados

### 4.1 Justificativa para Dados Sintéticos

**Nota Ética Crítica**: A pesquisa com dados biométricos de crianças é considerada **sensível pela legislação brasileira** (LGPD Art. 11, Resolução CNS nº 466/2012). Nesta fase de PoC, o objetivo é **validar viabilidade técnica** antes de submissão a Comitê de Ética em Pesquisa e coleta com participantes reais.

### 4.2 Geração de Dados Sintéticos

**Método**: Cadeias de Markov de primeira ordem

**Distribuição**: 12.000 registros em **4 estados emocionais**:
- Calmo (repouso)
- Ativo (atividade física normal)
- Tenso (elevação autonômica moderada)
- **Crise** (desregulação emocional)

### 4.3 Parametrização Fisiológica (Literatura Biomédica Pediátrica)

Os intervalos de **BPM**, **GSR** e **Movimento** foram calibrados com base em:

| Métrica | Estado | Intervalo | Referências |
|---------|--------|-----------|-------------|
| **BPM** | Calmo | 60-80 | Gonzalez-Barral et al. (2025) |
| **BPM** | Crise | 130-160+ | Singh (2022), Puli & Kushki (2020) |
| **GSR** | Calmo | 0.5-2µS | Kreibig (2021) |
| **GSR** | Crise | 5-15µS | Mazefsky & White (2021) |
| **Movimento** | Ativo | 100-300 | Deng & Rattadilok (2022), Ali (2023) |

**Ruído Gaussiano**: Incorporado para mimetizar artefatos de sensores vestíveis (Tang et al., 2024), aumentando robustez do modelo e reduzindo risco de overfitting (Shorten & Khoshgoftaar, 2021).

---

## 5. Modelo de Machine Learning

### 5.1 Algoritmo: Random Forest

**Seleção**: Random Forest foi escolhido por:
- ✅ Robustez a ruído fisiológico
- ✅ Estabilidade em conjuntos desbalanceados
- ✅ Captura de interações não-lineares entre variáveis
- ✅ Desempenho consolidado em aplicações biomédicas (Zhou et al., 2023; Kim et al., 2022)

### 5.2 Configuração de Hiperparâmetros

```python
RandomForest(
    n_estimators=100,
    max_depth=6,              # Prioriza generalização
    class_weight='balanced',  # Sensibilidade em classes raras
    random_state=42
)
```

**Justificativa**: Estudos contemporâneos (Mantovani & Rossi, 2021) demonstram que esses hiperparâmetros fornecem equilíbrio favorável entre **acurácia** e **interpretabilidade**, especialmente com ruído e distribuições heterogêneas.

### 5.3 Estratégia de Avaliação

- **Partição de dados**: 80% treino / 20% teste (holdout)
- **Estratificação**: Mantém proporção relativa entre perfis emocionais
- **Desbalanceamento**: Mitigado por ponderação automática (`class_weight='balanced'`)

---

## 6. Resultados Experimentais

### 6.1 Performance do Classificador

| Métrica | Classe Normal | Classe Crise | Geral |
|---------|---------------|--------------|-------|
| **Precision** | 90% | 77% | — |
| **Recall** | 85% | **84%** ⭐ | — |
| **F1-Score** | 0.87 | 0.80 | — |
| **Acurácia Global** | — | — | **85%** |
| **AUC-ROC** | — | — | **0.91** |

**Interpretação**: 
- O **Recall de 84% para Crises** é prioritário em contexto de segurança escolar, indicando que o sistema identifica **84% dos eventos de risco reais**, minimizando falsos negativos.
- **AUC de 0.91** confirma excelente discriminação entre estados normais e de crise.

### 6.2 Importância das Características

```
Frequência Cardíaca (BPM):    ~45%  ⭐⭐⭐⭐⭐
Condutância da Pele (GSR):    ~30%  ⭐⭐⭐⭐
Índice de Movimento:          ~25%  ⭐⭐⭐
```

**Validação fisiológica**: Resultado corrobora que a **biometria interna (SNA)** é marcador mais confiável de desregulação emocional do que agitação motora isolada (que pode refletir atividades lúdicas ou estereotipias benignas).

### 6.3 Análise de Erros: Casos Limítrofes

#### **Falsos Negativos (Crises não detectadas)**: 61% em BPM<135bpm
- **Interpretação**: Manifestações de **shutdown ou dissociação** (Porges, 2022)
- **Fenômeno**: Resposta autonômica reduzida, contrariando agitação motora típica
- **Implicação**: Necessidade futura de incorporar **variáveis contextuais** (recreio, deslocamento, atividade física)

#### **Falsos Positivos (Alarmes falsos)**: 48% de picos pós-exercício
- **Interpretação**: Elevação cardíaca de atividade física interpretada como estresse
- **Solução**: Contexto (horário de recreio/aula de educação física)

---

## 7. Testes de Infraestrutura: Latência e Escalabilidade

### 7.1 Cenário de Teste

- **Volume**: Injeção de 50.000 registros via MQTT
- **Equivalência**: ~27 sensores simultâneos, transmitindo 1 Hz por 30 minutos
- **Métrica**: Tempo total sensor → persistência

### 7.2 Resultados de Latência

| Métrica | Valor | Status |
|---------|-------|--------|
| **Latência Média** | **50,27 ms** | ✅ Excelente |
| **P95 (95º percentil)** | **119,03 ms** | ✅ Real-time |
| **Requisito máximo** | 500 ms | ✅ 4x de margem |
| **Taxa de perda** | 0% | ✅ 100% entregue |

### 7.3 Significância para Sistemas Pervasivos

Latências inferiores a **500ms** são requeridas para que **intervenções pedagógicas** sejam consideradas em "tempo real" do ponto de vista humano (Tanenbaum & Van Steen, 2023). O CogniKids opera com **margem de segurança de 4x**, garantindo responsividade mesmo em **cenários de pico**.

---

## 8. Considerações Éticas e Conformidade Regulatória

### 8.1 Conformidade Legal

- ✅ **LGPD** (Lei nº 13.709/2018, Art. 11 — dados biométricos de menores)
- ✅ **Resolução CNS nº 466/2012** (diretrizes bioéticas)
- ✅ **Privacy by Design**: Minimização de dados, anonimização, controle de acesso baseado em função
- ✅ **Security by Design**: TLS, proteção de dados em trânsito/repouso

### 8.2 Próximos Passos para Fase Real

1. Submissão a **Plataforma Brasil** (CEP/CONEP)
2. Consentimento institucional, familiar e assentimento do estudante
3. Validação clínica com profissionais de saúde mental e educação especial

---

## 9. Limitações e Ameaças à Validade

### 9.1 Validade Ecológica

- ⚠️ Dados são **sintéticos**, não reais
- ⚠️ Simulação estocástica não captura **plenamente** a complexidade fenomenológica de crises em crianças neurodivergentes
- ⚠️ **Degradação esperada** de performance em dados reais (Gulrajani & Lopez-Paz, 2021)

### 9.2 Ausências Metodológicas

- ❌ Sem **validação clínica**: Nenhum profissional de saúde mental avaliou pertinência dos alertas
- ❌ Sem **testes de usabilidade**: Ergonomia do wearable e aceitação estudantil não validadas
- ❌ **Definição operacional de crise** (limiares fisiológicos apenas), não clínica

### 9.3 Tamanho e Generalizabilidade

- ⚠️ Dataset de 12.000 registros é adequado para PoC, mas requer **escala muito maior** para estudos reais (n > 100.000)
- ⚠️ Sem teste em **diferentes faixas etárias**, comorbidades ou contextos culturais

---

## 10. Agenda de Pesquisa Futura

### Curto Prazo (6-12 meses)
- [ ] Coleta de dados reais rotulados por observadores treinados (pós-aprovação ética)
- [ ] Re-treinamento de modelo com dados empíricos
- [ ] Estudo de aceitação com estudantes e professores

### Médio Prazo (12-24 meses)
- [ ] Estudo piloto controlado (com vs. sem sistema)
- [ ] Análise de UX (usabilidade do dashboard)
- [ ] Integração com sistemas gerenciais escolares (SGE)

### Longo Prazo (24+ meses)
- [ ] Validação em múltiplas escolas (n > 500 estudantes)
- [ ] Modelo federado (aprendizado sem centralizar dados sensíveis)
- [ ] Suporte a múltiplos wearables (Apple Watch, Fitbit, etc.)

---

## 11. Conclusão

O CogniKids representa uma **validação técnica preliminar** de um sistema pervasivo integrado para educação inclusiva. Embora limitado ao ambiente de simulação e sujeito a futuras validações empíricas, os resultados demonstram:

✅ **Viabilidade arquitetural** de integração IoT + IA + pedagogia  
✅ **Performance ML aceitável** (84% recall em detecção de crises)  
✅ **Latência adequada** para operação em tempo real (50ms média)  
✅ **Conformidade regulatória** (LGPD, CNS, Privacy-by-Design)  

O sistema preenche uma **lacuna científica crítica**: a ausência de ecossistemas que unam monitoramento fisiológico pervasivo, inteligência artificial em tempo real e suporte pedagógico imediato — três dimensões necessárias para educação inclusiva genuinamente tecnologicamente aumentada.

**Próximo passo**: Submissão a comitê de ética para validação com dados reais, transformando esta PoC em evidência empírica robusta.

---

**Data**: Março de 2026  
**Status**: Prova de Conceito (PoC) — Validação Técnica Completada  
**Próxima Fase**: Aprovação Ética + Coleta de Dados Reais
