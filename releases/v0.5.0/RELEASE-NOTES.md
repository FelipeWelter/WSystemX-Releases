# WSystemX v0.5.0 — Estável

Versão estável para Windows 10 e 11 x64, baseada na v0.5.0-beta.2.

- Relatórios PDF de sessões de jogos com FPS, frametime e lacunas das amostras.
- Navegação com Voltar e Alt + seta esquerda, Central de Ajuda e Guia de Funções revisados.
- Manutenção programada, reparo e inicialização com confirmações e proteções do Windows.
- Benchmarks por componente e compatibilidade com a captura universal do WSystemX.
- Consultas SMART periódicas e resumo de conexão, velocidade e endereços em Redes.
- Atualizador com verificação de origem, tamanho e SHA-256 e confirmação antes de instalar.

As preferências e o histórico permanecem em `%LOCALAPPDATA%\PCToolkit`. A disponibilidade de sensores depende do hardware e das permissões do Windows.

Consulte BUILD-INFO.json, COMMIT.txt, VALIDATION.json e SHA256SUMS.txt para identificar a compilação e verificar o instalador. O estado da assinatura Authenticode consta em BUILD-INFO.json; o hash de integridade não substitui a assinatura do editor.

Validação: 23 grupos aprovados em Windows, instalação limpa, atualização da beta.2, recuperação de interrupção e preservação de preferências e histórico SQLite em identidade de teste isolada. O instalador não possui assinatura Authenticode.
