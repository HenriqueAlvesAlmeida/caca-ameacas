<div align="center">

# 🛡️ Caça-Ameaças

*Removedor de vírus e de "coisas estranhas" para Windows: usa o motor do Defender e ainda vasculha os esconderijos que os vírus usam para voltar.*

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.0-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Funcional-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

[*⬇️ Baixar a versão mais recente*](https://github.com/HenriqueAlvesAlmeida/caca-ameacas/releases/latest)

</div>

<p align="center"><img src="docs/captura-coisas-estranhas.png" alt="Caça-Ameaças" width="820"/></p>

## 💡 Por que este projeto existe

Depois de passar por uma invasão, ficou claro para mim que o antivírus sozinho não mostra tudo: o que mais incomoda é aquilo que fica escondido e volta toda vez que o PC liga - uma tarefa agendada, um proxy trocado, uma extensão forçada no navegador. Eu queria uma ferramenta que mostrasse isso de forma clara e deixasse eu decidir o que remover, com volta atrás se precisar.

## 🎯 Objetivo

Fazer uma faxina completa no Windows em poucos cliques: remover vírus conhecidos, encontrar o que está fora do comum, neutralizar com segurança (com quarentena e ponto de restauração) e liberar espaço.

## ✨ O que ele faz

- *Faxina completa*: atualiza o Defender, faz a verificação rápida e procura coisas estranhas
- Verifica inicialização, tarefas agendadas, serviços, processos, Winlogon, IFEO e AppInit_DLLs
- Detecta arquivo hosts alterado e proxy/PAC - técnica comum dos vírus bancários brasileiros
- Encontra exclusões escondidas no Defender, extensões forçadas, gatilhos no WMI e atalhos de navegador alterados
- Pega arquivos disfarçados, como `Boleto.pdf.exe`
- Nota ALTO / MÉDIO / BAIXO para cada item, com base no local, nome, assinatura digital e linha de comando
- Quarentena com restauração e consulta ao VirusTotal só pelo hash
- Aba *Limpeza*: temporários, cache dos navegadores, restos do Windows Update e mais

## 📸 Capturas de tela

<p align="center">
  <img src="docs/captura-inicio.png" width="400"/>
</p>

## 🛠️ Feito com

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/> <img src="https://img.shields.io/badge/.NET%20Framework%204.8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Framework 4.8"/> <img src="https://img.shields.io/badge/Microsoft%20Defender-444?style=flat-square" alt="Microsoft Defender"/> <img src="https://img.shields.io/badge/WMI-444?style=flat-square" alt="WMI"/> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell"/>

## 🚀 Como usar

1. Baixe o `CacaAmeacas.exe` na aba *Releases*
2. Dê dois cliques e aceite o pedido de administrador
3. Na aba *Início*, clique em *Faxina completa*
4. Na aba *Coisas estranhas*, revise os itens ALTO e MÉDIO (já vêm marcados) e clique em *Neutralizar marcados*
5. Reinicie o PC e procure de novo; se algo voltou, use *Verificação offline* na aba Antivírus

## ⌨️ Comandos

| Comando | O que faz |
|---|---|
| `CacaAmeacas.exe` | Abre o programa |
| `CacaAmeacas.exe /demo` | Modo demonstração com dados fictícios, sem mexer no PC |

## 📋 Requisitos

- Windows 10 ou 11
- .NET Framework 4.8 (já vem no Windows)
- Permissão de administrador

## 🔒 Segurança e limites

- Nada é apagado sem você mandar
- Ponto de restauração antes de neutralizar; tudo vai para a quarentena e pode ser restaurado
- O VirusTotal recebe só a impressão digital (SHA-256), nunca o arquivo
- Item suspeito não é necessariamente vírus - na dúvida, verifique antes de neutralizar
- Nenhum removedor recupera arquivos já criptografados por ransomware: o que salva é backup

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/caca-ameacas/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] Verificação própria de persistência + Defender
- [x] Quarentena com restauração e aba Limpeza
- [ ] Testar em Windows real
- [ ] Assinatura digital do executável

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar, e o programa pronto fica na aba Releases. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>
