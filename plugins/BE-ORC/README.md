# BE-ORC | Quantitativo por ambiente (Orçamento)

[Voltar à central](../../README.md) · [Instalação](../../INSTALACAO.md) · [Ajuda](../../SUPORTE.md)

**Cinco botões para preencher a localização de cada peça (ambiente ou pavimento), gerar as tabelas do orçamento, exportar para o Excel e conferir se tudo o que está modelado entra nas tabelas. Revit 2025 e 2026, com pyRevit. Vale para todas as disciplinas prediais.**

## Manual interativo

### [Abrir o Manual BE-ORC](https://claude.ai/artifact/1uxHWdh4KjSmZC4jJ9Z3RW)

Instalação passo a passo com lista para marcar, os cinco botões com prints reais e números clicáveis, testador do nome do arquivo e dúvidas frequentes com busca.

## Distribuição disponível

### [Baixar distribuição BE-ORC — V06](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ORC-V06)

**LIBERADA — Revit 2025 e 2026, para todos os projetistas (17/12/2026).** Em Assets, baixe **BE-ORC-V06.zip**. Extraia tudo e execute **BE-ORC pyRevit\INSTALAR.bat**. O instalador troca somente a guia BE-ORC do seu usuário; os outros plugins são preservados. Com o Revit aberto, ele atualiza só o que mudou e pede **pyRevit > Reload**.

**Antes:** tenha o pyRevit instalado (versão atual 7.1.0; o instalador BE-ORC não instala o pyRevit). Baixe [pyRevit_7.1.0.26319_signed.exe](https://github.com/pyrevitlabs/pyRevit/releases/download/v7.1.0.26319%2B1907/pyRevit_7.1.0.26319_signed.exe), que instala só para o seu usuário, sem administrador. Feche o Revit, instale, abra o Revit uma vez e feche antes de rodar o INSTALAR.bat.

Cada clique confere a autorização pela rede ou VPN Barreto. Teste sempre em cópia do projeto: arquivo salvo no 2026 não abre no 2025.

[Download direto: BE-ORC-V06.zip](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/download/BE-ORC-V06/BE-ORC-V06.zip)

**Novo na V06 (instale já):** Canteiro, Implantação e infra leem **todas as peças** do modelo (telhados, pilares, mobiliário, equipamentos, calhas); painel e montante de **parede cortina** seguem a parede; **Grupos de modelo** (containers) recebem o BE-AMBIENTE e o Pavimento. As tabelas " - ORÇAMENTO" **mantêm a classificação da tabela original** (sem linhas com "<varia>") e saem **sem os elementos dos vínculos**; a tabela original não muda. Depois de instalar, rode Quantitativo e Tabelas de novo: as cópias antigas se ajustam sozinhas. Quem tem a V01 a V05 só precisa rodar o INSTALAR.bat da V06.

**Na V05:** a faixa **DISCIPLINA** ganha 16 disciplinas, no fim da lista: Implantação, Elevadores, Subestação, Piscina, Canteiro de Obras, Terraplenagem, Pavimentação, Contenção, Abastecimento de Água, Esgotamento Sanitário, Rede de Energia, Rede de Dados, Iluminação Pública, Sinalização Viária, Geométrico e Irrigação (siglas das pastas 03-INFRA e 04-PREDIAL). **MOD-IMP agora abre em Implantação**; a Impermeabilização é a **PDI**. Regra geral das novas: dentro de um ambiente, o ambiente; fora do prédio, PAVIMENTO - ÁREA EXTERNA; tubos, PAVIMENTO - SISTEMA. Elas rodam sem o vínculo da Arquitetura.

**Na V04:** as tabelas " - ORÇAMENTO" ganham a coluna **Pavimento** (o nível do próprio Revit, centralizado) logo antes da **Localização**, com a classificação Descrição, Pavimento e Localização. As cópias antigas são ajustadas sozinhas, sem apagar, quando você roda o **Tabelas**. Rodar um botão de novo num arquivo pronto agora diz **"Já existe e está certo"**.

**Na V03:** o botão **Tabelas** cria a cópia de **toda tabela que está em prancha**, de qualquer categoria e nome; só fica fora a tabela sem nenhuma peça.

**Na V02:** a Exportação ganhou três opções em "Quais tabelas": **Do orçamento**, **Em prancha** e **Escolher**.

**Deu erro ou tem sugestão?** Mande o print da mensagem para Daniel Barreto pelo WhatsApp, dizendo o nome do arquivo e o botão usado. O botão do WhatsApp está no fim do [manual](https://claude.ai/artifact/1uxHWdh4KjSmZC4jJ9Z3RW).

## A disciplina vem do nome do arquivo

Os botões são os mesmos para todas as disciplinas. A disciplina é lida no nome do arquivo (MOD-ARQ, MOD-ELE, MOD-HIDRO, MOD-EST...) ou na pasta da disciplina, e aparece sempre no título e na faixa **DISCIPLINA** de cada janela, onde dá para trocar. Nas instalações, os ambientes vêm do vínculo da Arquitetura. Desde a V05 também Implantação, Elevadores, Subestação, Piscina e as disciplinas de infra (CAN, TER, PAV, CONT, SAA, SES, SAE, SAD, SIP, SIN, GEO, IRR), que rodam sem o vínculo; MOD-IMP é Implantação e MOD-PDI é Impermeabilização.

## Conheça os cinco botões

### <img src="imagens/CriarParametro.png" width="44" height="44" alt=""> Criar Parâmetro (painel Padronização)

Cria o parâmetro **BE-AMBIENTE** oficial em Dados de identidade e o vincula às categorias que geram quantitativo, de todas as disciplinas. Um BE-AMBIENTE fora do padrão é migrado. Rode antes dos outros.

### <img src="imagens/Quantitativo.png" width="44" height="44" alt=""> Quantitativo (painel Orçamento)

Grava o BE-AMBIENTE de cada peça pela regra da disciplina: ambiente ("12 - DML"), pavimento, PAVIMENTO - SISTEMA, MARCA - PAVIMENTO, equipamento de origem da rede ou subsistema do SPDA. O que a regra não resolve vira pendência, decidida na janela vendo a peça na planta.

### <img src="imagens/Tabelas.png" width="44" height="44" alt=""> Tabelas (painel Orçamento)

Copia **toda tabela de quantidades que está em prancha**, de qualquer categoria (só fica fora a que não tem nenhuma peça), igual à original, com as colunas Pavimento (centralizada) e Localização no fim, classificada por Descrição, Pavimento e Localização (mantendo antes as classificações da tabela original), sem os elementos dos vínculos, e dá à cópia o nome da tabela mais " - ORÇAMENTO". As originais não mudam. Cópias antigas são ajustadas sozinhas; rodando de novo, a janela diz "Já existe e está certa".

### <img src="imagens/Exportacao.png" width="44" height="44" alt=""> Exportação (painel Orçamento)

Leva para o Excel no timbrado Barreto (capa e uma aba por tabela) as tabelas escolhidas em "Quais tabelas": **Do orçamento** (cópias " - ORÇAMENTO"), **Em prancha** (todas as tabelas colocadas em prancha) ou **Escolher** (marque as que quiser entre todas do projeto). Grava também o CSV padrão do orçamento. Quantidades vão como número, com a unidade no formato da célula. Sugere a pasta 04-QUANT da disciplina.

### <img src="imagens/Conferencia.png" width="44" height="44" alt=""> Conferência (painel Conferência)

Confere se tudo o que está modelado na disciplina aparece nas tabelas que vão ao orçamento e lista o que falta por categoria e tipo. **Ver em 3D** abre a vista BE-ORC CONFERÊNCIA com as peças isoladas: fora das tabelas em vermelho, mobiliário em azul. Exporta a lista para o Excel com os IDs.

## Dados preenchidos

- **BE-AMBIENTE:** localização da peça para o orçamento (ambiente, pavimento ou grupo da regra da disciplina).
- O Quantitativo, as Tabelas e a vista 3D da Conferência alteram o modelo numa única operação: Ctrl+Z desfaz. A Exportação não altera o modelo.

O passo a passo de cada botão está no [manual interativo](https://claude.ai/artifact/1uxHWdh4KjSmZC4jJ9Z3RW); o **LEIA-ME.txt** do ZIP traz o que mudou e o que testar.

[Conferir versão e integridade](versao.json)
