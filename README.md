Bootcamp DIO Cibersegurança - Projeto Final Agent AI
Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades
Projeto prático desenvolvido para o Bootcamp Santander - Cibersegurança do Zero à Prática da DIO .

Objetivo do Projeto
Construir e configurar uma extensão de segurança personalizada ( Agent Skill ) para um agente inteligente ( Hermes Agent ), capacitando o agente a realizar análises defensivas de código, identificar vulnerabilidades comuns, classificar riscos e sugeir correções seguras.

Aviso Ético: Todo o conteúdo deste repositório tem finalidade educacional e defensiva, voltado para prevenção de falhas e boas práticas de desenvolvimento seguro.

Tecnologias Utilizadas
Agente de IA: Agente Hermes ( hermes-agent)
Gerenciamento de Ambiente: Python +uv
Padrão de Extensão: Agent Skills ( SKILL.mdcom metadados YAML e instruções em Markdown)
Editor: VS Code
Estrutura do Repositório
desafio-guardai/
├── assets/                          # Prints de evidência do laboratório
├── skills/
│   └── guardai-security/
│       └── SKILL.md                 # Extensão de segurança personalizada
├── .gitignore
└── README.md


Passo a Passo e Evidências

1. Instalação e Configuração do Agente Hermes
Configuração do ambiente local no Windows utilizando o repositório oficial do Hermes Agent e o assistente de setup (hermes setup):

Configuração do agente Hermes Figura 1: Configuração inicial do Hermes Agent concluída no terminal.
<img width="828" height="301" alt="image" src="https://github.com/user-attachments/assets/087587ca-da59-4d2b-adf2-c56f49d4fb50" />


2. Criação da Extensão de Segurança (SKILL.md)
Desenvolvimento da habilidade guardai-securitycom foco em triagem de código, classificação de severidade, impacto na tríade CIA e recomendações de correção defensiva:
<img width="728" height="771" alt="image" src="https://github.com/user-attachments/assets/14a04a51-9e3d-4741-8c38-bd85cfe80caf" />



Estrutura da Skill GuardAI - Parte 1  2a: Cabeçalho e gatilhos da extensão de segurança ( SKILL.md).
<img width="604" height="876" alt="image" src="https://github.com/user-attachments/assets/09f36702-0606-43e7-90d0-6b336c7a8279" />



Estrutura da Skill GuardAI - Parte 2  2b: Fluxo de análise — compreensão do cenário e explicação do conceito.
<img width="613" height="796" alt="image" src="https://github.com/user-attachments/assets/900fb3a2-894e-4da4-b06e-de5ba158ec88" />



Estrutura da Skill GuardAI - Parte 3  2c: Fluxo de análise — avaliação de risco, impacto, probabilidade e severidade.
<img width="598" height="854" alt="image" src="https://github.com/user-attachments/assets/9a202695-0e4b-45f5-8f1b-3768499a48e8" />



Estrutura da Skill GuardAI - Parte 4  2d: Processo de investigação e recomendação de melhorias defensivas.
<img width="612" height="813" alt="image" src="https://github.com/user-attachments/assets/03738b61-deaa-45eb-921d-d082d4b9586f" />



Estrutura da Skill GuardAI - Parte 5  2e: Verificação do aprendizado e formato estruturado das respostas.
<img width="618" height="752" alt="image" src="https://github.com/user-attachments/assets/1f407ed9-7307-4fb8-a852-d1a044ef36a2" />




Estrutura da Skill GuardAI - Parte 6  2f: Regras de conduta defensiva da habilidade.
<img width="832" height="699" alt="image" src="https://github.com/user-attachments/assets/33a5d1b4-c139-4fd0-a3d4-3dc45c45fd03" />



3. Teste Prático de Análise de Vulnerabilidades
Validação do agente analisando um trecho de código ou configuração de teste e retornando o relatório com risco, impacto e correção segura:

Teste do GuardAI  3: GuardAI identificando riscos e reforçando a correção defensiva.

Conclusão
A criação de demonstrações baseadas em SKILL.mdexibição como agentes de IA pode ser especializada para atuar como apoio na revisão de segurança e detecção precoce de vulnerabilidades, reforçando boas práticas como validação de entradas, proteção de credenciais e princípio de menor privilégio.
