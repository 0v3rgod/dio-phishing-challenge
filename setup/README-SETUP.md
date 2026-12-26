# Setup do setoolkit para Página Falsa do Facebook

Este documento descreve os passos para configuração da ferramenta setoolkit no Kali Linux.

## Prerequisites

- Kali Linux instalado
- Permissões de root (necessário para o setoolkit)
- Network configurado corretamente

## Instruções de Instalação

O setoolkit já vem pré-instalado no Kali Linux. Caso necessário, pode ser instalado via:

```bash
apt-get update
apt-get install -y setoolkit
```

## Etapas para Criação da Página Falsa

1. Inicie o setoolkit:
   ```bash
   setoolkit
   ```

2. Selecione o vector de ataque:
   - `1. Social-Engineering Attacks`

3. Selecione o método de ataque:
   - `2. Website Attack Vector`

4. Selecione o estilo de engenharia social:
   - `3. Credential Harvesting (Page Credential Harvesting)`.

5. Selecione o template:
   - `99. Custom Page` (para criar uma página personalizada do Facebook)

6. Especifique o URL para a página falsa:
   - Digite o caminho onde a página será salva

7. Configure o servidor HTTP para captura:
   - O setoolkit iniciará um servidor HTTP na porta 80 (ou 8080)

8. Defina o endereço IP da vítima:
   - Use o IP da sua máquina ou configure o encaminhamento de porta

## Capturas de Tela

Adicione capturas de tela do processo na pasta `images/`.

## Considerações Éticas

- Testar apenas em ambientes próprios ou com autorização explícita
- Não usar credenciais capturadas para acesso não autorizado
- Relatório de findings para fins de aprendizado e melhoria de segurança