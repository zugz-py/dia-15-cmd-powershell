# Dia 15 Cmd e Powershell
## Comandos praticados

| Comando | Para que serve |
|---|---|
| `ipconfig` | Mostra informações de rede e endereços IP. |
| `netstat -an` | Mostra portas à escuta e conexões de rede. |
| `tasklist` | Lista os processos em execução no Windows. |
| `Get-Process` | Mostra processos, PID e informações sobre CPU e memória pelo PowerShell. |

## O que aprendi

- Identificar conexões de rede ativas.
- Consultar processos pelo CMD e PowerShell.
- Entender a função do processo svchost.
- Reconhecer processos que precisam ser investigados.

### Objetivo

Investigar um serviço do Windows, identificar possíveis
indicadores de persistência e verificar a legitimidade
do executável utilizando PowerShell e VirusTotal.

### Comandos praticados

| Comando | Função |
|---|---|
| `Get-Service` | Listar serviços do Windows. |
| `Where-Object` | Filtrar resultados. |
| `Format-List` | Exibir propriedades detalhadas. |
| `Get-CimInstance` | Consultar informações do sistema. |
| `Select-Object` | Selecionar propriedades específicas. |
| `Get-AuthenticodeSignature` | Verificar assinaturas digitais. |
| `Get-FileHash` | Calcular o hash de um arquivo. |
| `Out-File` | Salvar evidências em arquivos. |
| `Get-Content` | Ler arquivos de texto. |
| `Get-ChildItem` | Listar arquivos e diretórios. |
| `Rename-Item` | Renomear arquivos. |

### Investigação do serviço WinDefend

| Propriedade | Resultado |
|---|---|
| Serviço | WinDefend |
| Executável | MsMpEng.exe |
| Estado | Running |
| Inicialização | Auto |
| Conta | LocalSystem |
| PID observado | 4400 |
| Assinatura digital | Valid |
| Assinante | Microsoft Corporation |
| VirusTotal | 0/57 detecções |

### Conceitos aprendidos

- Persistência através de serviços do Windows.
- Identificação de serviços suspeitos.
- Assinatura digital e integridade de arquivos.
- Investigação de hashes SHA-256.
- Verdadeiro positivo e verdadeiro negativo.
- Falso positivo e falso negativo.
- Coleta e correlação de evidências.

### Evidências

- evidencia01_servico.txt
- evidencia02_propriedades.txt
- evidencia03_executavel.txt
- evidencia04_assinatura.txt
- evidencia05_hash.txt
- evidencia06_virustotal.png

### Classificação do alerta simulado

Falso positivo — classificação preliminar.

### Conclusão da investigação

As evidências coletadas são compatíveis com o
funcionamento legítimo do Microsoft Defender.

A assinatura digital foi validada e nenhum dos 57
mecanismos do VirusTotal classificou o arquivo como
malicioso.

Não foram identificados indícios suficientes de
atividade maliciosa no serviço investigado.

O laboratório demonstrou a importância de correlacionar
diferentes evidências antes de classificar um alerta.

