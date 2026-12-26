# Phishing para captura de senhas do Facebook

### Ferramentas

- Kali Linux
- setoolkit

### AVISO ÉTICO IMPORTANTE

⚠️ **Este projeto tem finalidade educacional exclusivamente.**

- Use estas técnicas apenas em sistemas que você possui ou tem autorização escrita para testar.
- Escanear ou atacar sistemas sem permissão é crime cibernético.
- Este repositório destina-se ao aprendizado e certificação em segurança da informação (DIO).

### Descrição do Desafio

Este projeto tem como objetivo utilizar a ferramenta setoolkit para criar uma página falsa do Facebook para captura de senhas, conforme desafio da DIO (Digital Innovation School).

### Objetivos de Aprendizagem

Ao concluir este desafio, será possível:

- Aplicar conceitos aprendidos em um cenário real
- Documentar raciocínio técnico e decisões de forma clara e organizada
- Utilizar o GitHub como plataforma para versionamento e exposição do trabalho

### Entrega do Desafio

Para concluir este desafio, é necessário:

- Assistir a todas as vídeo-aulas (não pular nenhuma etapa)
- Criar um repositório público no GitHub contendo:
  - Um arquivo README.md detalhado
  - Qualquer outro arquivo relevante para a compreensão do projeto
  - Opcionalmente, capturas de tela relevantes organizadas em uma pasta /images
- Enviar o link do repositório e uma breve descrição clicando no botão "Entregar Projeto"

### Recursos Úteis

#### Repositório Base

- https://github.com/cassiano-dio/cibersecurity-desafio-phishing

#### Slide

- "Criando um Phishing com Kali Linux.pptx" - Apresentação utilizada no curso.

#### Materiais Complementares sobre GitHub

- GitHub Quick Start - Repositório com Link para Aulas de Git e GitHub
- GitBook: Formação GitHub Certification - Material textual sobre GitHub
- Documentação do GitHub - Guia completo para uso do GitHub
- GitHub Markdown - Guia específico para Markdown no GitHub

### Estrutura do Repositório

```
diophishing/
├── README.md
├── images/
│   └── (capturas de tela do processo)
└── setup/
    └── (scripts e configurações do setoolkit)
```

### Etapas do Using setoolkit

1. Acesso root: `sudo su`
2. Iniciando o setoolkit: `setoolkit`
3. Tipo de ataque: `Social-Engineering Attacks`
4. Vetor de ataque: `Web Site Attack Vectors`
5. Método de ataque: `Credential Harvester Attack Method`
6. Método de ataque: `Site Cloner`
7. Obtendo o endereço da máquina: `ifconfig`
8. URL para clone: `http://www.facebook.com`

### Resultados

![Alt text](./images/capture.png "Optional title")