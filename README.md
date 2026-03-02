# EduMonitor

**Um sistema inteligente para monitorar e apoiar crianças com necessidades neurodivergentes em ambiente escolar.**

O projeto consiste em um sistema que combina Internet das Coisas (IoT), Machine Learning e análise em tempo real para detectar crises comportamentais e enviar alertas imediatos a educadores.

---

## O Problema

Crianças com transtornos do espectro autista (TEA), TDAH e outras condições neurodivergentes frequentemente enfrentam crises comportamentais em ambiente escolar. Os educadores necessitam de ferramentas para:

- Detectar sinais de crise antes que escalem (frequência cardíaca elevada, agitação, mudanças de temperatura).
- Agir rapidamente com alertas em tempo real.
- Acompanhar tendências e padrões ao longo do tempo.
- Comunicar com pais e responsáveis sobre o bem-estar da criança.

---

## Como Funciona

```text
┌──────────────────────────────────────────────────────┐
│  Pulseira IoT (M5Stack)                              │
│  Coleta: frequência cardíaca, temperatura, movimento │
└────────────────┬─────────────────────────────────────┘
                 │ (enviada via WiFi/MQTT)
                 ▼
┌──────────────────────────────────────────────────────┐
│  Backend Flask + Machine Learning                    │
│  - Processa dados em tempo real                      │
│  - Detecta padrões de crise                          │
│  - Gera alertas automáticos                          │
└────────────────┬─────────────────────────────────────┘
                 │ (API REST)
                 ▼
┌──────────────────────────────────────────────────────┐
│  Interface Web (Streamlit)                           │
│  - Dashboard para professores                        │
│  - Resumo para pais                                  │
│  - Histórico e análises                              │
└──────────────────────────────────────────────────────┘
```

---

## Guia de Inicialização Rápida

### Opção 1: Com Docker (Recomendado)

Requisitos:
- Docker e Docker Compose instalados
- Windows PowerShell, macOS Terminal ou Linux Bash

```bash
# 1. Entre no diretório do backend
cd backend

# 2. Copie o arquivo de configuração
cp .env.example .env

# 3. Inicie todos os serviços (API, banco de dados, MQTT, etc.)
docker-compose up -d

# 4. Em outro terminal, inicie o frontend
cd ../frontend
pip install -r requirements.txt
streamlit run app.py

# Acesse em: http://localhost:8501
```

**Credenciais de teste:**
- Email: `professor@test.dev`
- Senha: `teste123`

---

### Opção 2: Apenas Frontend (Sem Docker)

Para explorar a interface visual isoladamente:

```bash
cd frontend
pip install -r requirements.txt
streamlit run app.py
```

O sistema funcionará com dados locais de demonstração.

---

## Fluxo de Uso do Educador

1. **Autenticação**: Acesso ao sistema com perfil de educador.
2. **Painel de Controle**: Visão geral da turma e alertas em tempo real.
3. **Detalhes do Estudante**: Acesso aos dados biométricos ao vivo, histórico de crises e gráficos de tendências estruturadas.
4. **Tomada de Ação**: Recebimento de notificações em tempo real para padrões anormais, permitindo intervenção pedagógica adequada.

---

## Estrutura do Projeto

```text
EduMonitor/
├── backend/              # API Flask + Banco de dados
│   ├── app.py           # Aplicação principal
│   ├── docker-compose.yml
│   ├── requirements.txt
│   └── ...
├── frontend/            # Interface web (Streamlit)
│   ├── app.py           # Aplicação principal
│   ├── modules/         # Páginas (login, dashboard, etc.)
│   ├── utils/           # Funções auxiliares
│   └── requirements.txt
├── iot-device/          # Firmware da pulseira (MicroPython)
│   ├── main.py
│   ├── config.example.py
│   └── ...
└── docs/                # Documentação extra
```

---

## Contribuições Científicas

Este projeto apresenta inovações em três eixos principais:

1. **Detecção em Tempo Real**
   - Modelo de Machine Learning para reconhecimento de crises comportamentais a partir de sinais biométricos.
   - Processamento de fluxo de dados e geração de alertas automáticos.

2. **Integração IoT e IA**
   - Dispositivo wearable de baixo custo integrado com infraestrutura inteligente no backend.
   - Decisão distribuída: coleta de dados local aliada a processamento centralizado.

3. **Aplicação Educacional Inclusiva**
   - Sistema de apoio contínuo a estudantes neurodivergentes.
   - Interface acessível projetada para educadores e responsáveis.

**Para detalhes metodológicos completos, consulte [METODOLOGIA.md](METODOLOGIA.md).**

---

## Arquitetura Técnica

| Camada | Tecnologia | Função |
|--------|-----------|--------|
| **IoT** | MicroPython, M5Stack StickC Plus2 | Coleta biométrica |
| **Backend** | Python, Flask, MongoDB, Redis, MQTT | Processamento e alertas |
| **Frontend** | Python, Streamlit, Plotly | Interface visual |
| **ML** | Scikit-learn, Pandas | Detecção de anomalias |
| **Infra** | Docker, Docker Compose | Containerização |

---

## Documentação Adicional

Documentos de suporte após a inicialização do projeto:

- **[Quickstart Frontend](frontend/QUICKSTART.md)** - Guia rápido do frontend
- **[Integração](frontend/INTEGRACAO.md)** - Comunicação entre componentes
- **[Backend README](backend/scripts/README.md)** - Scripts e utilitários

---

## Perguntas Frequentes

### É obrigatório o uso da pulseira IoT?
Não obrigatoriamente para fins de demonstração. A interface pode ser explorada com dados simulados. Contudo, para uso em produção, o dispositivo M5Stack é necessário.

### Posso utilizar com minha própria pulseira ou smartwatch?
Atualmente, o sistema encontra-se otimizado para o M5Stack StickC Plus2. A adaptação para outros dispositivos requer modificações específicas no firmware e no backend.

### Como realizar a configuração do Wi-Fi e credenciais de API?
Para o correto funcionamento, edite o arquivo `iot-device/config.py` e o arquivo `backend/.env` com as respectivas credenciais.

### Qual o tempo estimado para o treinamento do modelo de Machine Learning?
O modelo pré-treinado já está incluído (`backend/model.joblib`). O retreinamento com novos dados pode variar de 5 a 30 minutos, a depender do volume de informações processadas.

---

## Próximos Passos

1. Explorar o painel de controle utilizando dados de teste.
2. Ajustar parâmetros e limites operacionais no arquivo `config.py`.
3. Configurar conectividade, banco de dados e perfis reais institucionais.
4. Implementar o sistema para produção utilizando Docker.

---

## Licença

Este projeto é classificado para uso acadêmico e educacional.

---

## Suporte

Dúvidas técnicas ou solicitações de melhorias devem ser direcionadas à documentação técnica nos arquivos `.md` do projeto.
