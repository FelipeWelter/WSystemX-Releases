> **v0.5.0:** pacote validado; publicação pública pendente de processamento pelo GitHub Actions. O instalador disponível abaixo é o da v0.4.0.

# WSystemX

**Monitore o hardware, diagnostique o Windows e analise o desempenho dos seus jogos.**

Desenvolvido por **Felipe Welter**, o WSystemX é um aplicativo desktop para **Windows 10 e 11 (x64)**, construído com **C# / .NET 10 e WPF**.

Este é o **repositório público oficial de distribuição**. O código-fonte e o histórico de desenvolvimento permanecem no repositório privado `FelipeWelter/PC-Toolkit`.

## Versão atual

**WSystemX v0.4.0 — Estável**

[**Baixar instalador Windows x64**](https://github.com/FelipeWelter/WSystemX-Releases/releases/download/v0.4.0/WSystemX-v0.4.0-win-x64-Setup.exe) · [Notas e arquivos da versão](https://github.com/FelipeWelter/WSystemX-Releases/releases/tag/v0.4.0) · [SHA256SUMS.txt](https://github.com/FelipeWelter/WSystemX-Releases/releases/download/v0.4.0/SHA256SUMS.txt)

<details>
<summary>Detalhes do instalador e verificação SHA-256</summary>

- **Arquivo:** `WSystemX-v0.4.0-win-x64-Setup.exe`
- **Tamanho:** 112.542.807 bytes
- **SHA-256:** `a6fc9b7ba3ac1b73d5430abd4626592cc9fd31fa02b2636edf1577de3fb08a73`
- **Distribuição:** instalador Windows x64; o runtime .NET é incluído no pacote.

</details>

## WSystemX em uso

![Dashboard do WSystemX com a Central de saúde e indicadores de CPU, GPU, RAM e armazenamento](docs/images/dashboard-v0.3.3-rc.1.png)

*Dashboard capturado na versão candidata v0.3.3-rc.1.*

- **Visão geral.** Consulte as temperaturas de CPU e GPU, a utilização da memória e o espaço ocupado no disco pelo Dashboard.
- **Desempenho em jogos.** Abra uma sessão gravada para analisar gráficos de FPS e frametime, identificar picos e consultar as métricas de 1% low e 0,1% low.
- **Monitoramento em tempo real.** Acompanhe os últimos 60 segundos de temperatura e utilização de CPU e GPU e o histórico de uso da RAM.

## Principais recursos

| Área | Recursos |
| --- | --- |
| **Dashboard** | Visão geral de CPU, GPU, RAM, armazenamento, bateria e indicadores de saúde do computador. |
| **Hardware** | Inventário, sensores, temperaturas e dados disponíveis dos componentes. |
| **Jogos e FPS** | Monitoramento de FPS e frametime, histórico de sessões, executáveis cadastrados e overlay (OSD) personalizável. |
| **Armazenamento** | Discos e volumes, utilização de espaço, consultas SMART e análise controlada de temporários. |
| **Rede** | Adaptadores, Wi-Fi, Bluetooth, tráfego e ferramentas de diagnóstico de conectividade. |
| **Windows** | Eventos, drivers, Windows Update, Microsoft Defender e Firewall. |
| **Manutenção** | Monitoramento ao vivo e histórico de picos de processador e memória por aplicativo. |
| **Histórico e relatórios** | Registros locais e exportações de informações coletadas. |
| **Central opcional** | Conexão por token protegido, envio de CPU/RAM/discos e IPs locais; funciona enquanto o aplicativo estiver aberto. |
| **Diagnóstico do atualizador** | Etapa, destino sem parâmetros, causas internas e Copiar diagnóstico, mantendo as validações de certificados e integridade. |
| **Configurações** | Preferências de monitoramento, alertas, aparência, OSD, dados e atualizações. |

A disponibilidade de sensores, RPM de ventoinhas, SMART, captura de FPS e outros dados depende do hardware, dos drivers, das permissões e dos recursos suportados pelo Windows. Uma leitura indisponível não equivale a um valor zero.

## Instalação

1. Baixe o instalador oficial na seção **Versão atual**.
2. Opcionalmente, confira o SHA-256 com `Get-FileHash` no PowerShell.
3. Execute o instalador e confirme as solicitações do Windows.
4. Abra o WSystemX e configure suas preferências.

A instalação pode exigir privilégios de administrador. O Windows Defender, SmartScreen e UAC continuam aplicando suas proteções conforme as configurações do sistema.

## Atualizações: Estável e Beta

O WSystemX consulta as releases deste repositório e permite escolher o canal de atualização:

- **Estável:** versões finais publicadas, sem incluir pré-lançamentos.
- **Beta:** versões candidatas disponíveis para testes, além das versões finais elegíveis.

O atualizador verifica a origem HTTPS, o tamanho e o **SHA-256** do instalador. A instalação requer confirmação do usuário; não é silenciosa. As preferências e o histórico local são mantidos fora dos arquivos de instalação, em `%LOCALAPPDATA%\PCToolkit`.

**Importante:** a compatibilidade do fluxo de atualização foi verificada, mas isso não substitui a recomendação de manter backup dos dados antes de grandes mudanças de versão.

## Segurança e integridade

O instalador **v0.4.0 não possui assinatura digital Authenticode**. Essa funcionalidade foi adiada; portanto, o Windows pode apresentar avisos de reputação ou confirmação. Não desative as proteções do Windows para instalar o aplicativo.

O SHA-256 permite verificar a integridade dos bytes baixados, mas **não substitui uma assinatura digital que autentique o desenvolvedor**. Baixe sempre pelo repositório oficial e confira os arquivos publicados.

O arquivo SHA256SUMS.txt da release contém o hash do instalador.

## Histórico de versões

As versões anteriores e os pré-lançamentos permanecem disponíveis na [página de Releases](https://github.com/FelipeWelter/WSystemX-Releases/releases). O repositório público hospeda os **artefatos de distribuição**, e não o código-fonte privado do aplicativo.

<img width="1920" height="1080" alt="Captura de tela 2026-11-16 214604" src="https://github.com/user-attachments/assets/a817215b-269c-42a2-8bd9-a339b224d1c5" />

<img width="1920" height="1080" alt="Captura de tela 2026-11-16 204658" src="https://github.com/user-attachments/assets/5a1e0f60-363f-4a45-8365-4f5bda6a901c" />

<img width="1920" height="1080" alt="Captura de tela 2026-11-16 204717" src="https://github.com/user-attachments/assets/4a850238-86bd-43ec-86fb-c62fcc8cfc13" />

<img width="1920" height="1080" alt="Captura de tela 2026-11-16 214704" src="https://github.com/user-attachments/assets/b998df57-32ad-4420-9af9-dc4e1780d6ca" />



**Desenvolvido por Felipe Welter** · [GitHub](https://github.com/FelipeWelter)
