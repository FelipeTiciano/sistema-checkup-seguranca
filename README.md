# Sistema de Checkup de Segurança

Projeto em Python para análise básica de segurança e desempenho do sistema.

## Funcionalidades

- Uso de CPU, RAM e disco.
- Listagem dos cinco primeiros processos ativos no terminal.
- Identificação do IP local da máquina.
- Verificação simples da presença do processo do Windows Defender.
- Geração de relatório local.

## Privacidade do relatório

O relatório pode conter o IP local e informações sobre o estado do computador. Para evitar que esses dados sejam enviados ao Git por acidente, o arquivo é salvo fora da pasta do projeto:

- Windows: `%LOCALAPPDATA%\SistemaCheckupSeguranca\relatorio.txt`
- Linux/macOS: `~/.local/state/SistemaCheckupSeguranca/relatorio.txt` (ou no diretório definido por `XDG_STATE_HOME`).

Não publique nem compartilhe o relatório sem revisar seu conteúdo. A verificação do Defender é apenas uma checagem simples do nome do processo; ela não comprova que o antivírus está atualizado, ativo ou protegendo o sistema.

## Tecnologias

- Python
- psutil

## Como executar

Instale a dependência:

```bash
pip install psutil
```

Execute:

```bash
python checkup.py
```

## Objetivo

Simular um diagnóstico inicial de suporte técnico e segurança da informação.
