# BE-ORC | Quantitativo por ambiente (Orçamento)

[Voltar à central](../../README.md) · [Instalação](../../INSTALACAO.md) · [Ajuda](../../SUPORTE.md)

**Cinco botões para preencher a localização de cada peça (ambiente ou pavimento), gerar as tabelas do orçamento, exportar para o Excel e conferir se tudo o que está modelado entra nas tabelas. Revit 2025 e 2026, com pyRevit. Vale para todas as disciplinas prediais.**

## Distribuição disponível

### [Baixar distribuição BE-ORC — V01](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ORC-V01)

**TESTE — Revit 2025 e 2026, sem liberação geral.** Em Assets, baixe **BE-ORC-V01.zip**. Extraia tudo e execute **BE-ORC pyRevit\INSTALAR.bat**. O instalador troca somente a guia BE-ORC do seu usuário; os outros plugins são preservados. Com o Revit aberto, ele atualiza só o que mudou e pede **pyRevit > Reload**.

**Antes:** tenha o pyRevit instalado (versão atual 7.1.0; o instalador BE-ORC não instala o pyRevit). Baixe [pyRevit_7.1.0.26319_signed.exe](https://github.com/pyrevitlabs/pyRevit/releases/download/v7.1.0.26319%2B1907/pyRevit_7.1.0.26319_signed.exe), que instala só para o seu usuário, sem administrador. Feche o Revit, instale, abra o Revit uma vez e feche antes de rodar o INSTALAR.bat.

Cada clique confere a autorização pela rede ou VPN Barreto. Teste sempre em cópia do projeto: arquivo salvo no 2026 não abre no 2025.

[Download direto: BE-ORC-V01.zip](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/download/BE-ORC-V01/BE-ORC-V01.zip)

## A disciplina vem do nome do arquivo

Os botões são os mesmos para todas as disciplinas. A disciplina é lida no nome do arquivo (MOD-ARQ, MOD-ELE, MOD-HIDRO, MOD-EST...) ou na pasta da disciplina, e aparece sempre no título e na faixa **DISCIPLINA** de cada janela, onde dá para trocar. Nas instalações, os ambientes vêm do vínculo da Arquitetura.

## Conheça os cinco botões

### <img src="imagens/CriarParametro.png" width="44" height="44" alt=""> Criar Parâmetro (painel Padronização)

Cria o parâmetro **BE-AMBIENTE** oficial em Dados de identidade e o vincula às categorias que geram quantitativo, de todas as disciplinas. Um BE-AMBIENTE fora do padrão é migrado. Rode antes dos outros.

### <img src="imagens/Quantitativo.png" width="44" height="44" alt=""> Quantitativo (painel Orçamento)

Grava o BE-AMBIENTE de cada peça pela regra da disciplina: ambiente ("12 - DML"), pavimento, PAVIMENTO - SISTEMA, MARCA - PAVIMENTO, equipamento de origem da rede ou subsistema do SPDA. O que a regra não resolve vira pendência, decidida na janela vendo a peça na planta.

### <img src="imagens/Tabelas.png" width="44" height="44" alt=""> Tabelas (painel Orçamento)

Copia as tabelas de quantidades da disciplina **que estão em prancha**, iguais às originais, com a coluna Localização, e dá à cópia o nome da tabela mais " - ORÇAMENTO". As originais não mudam.

### <img src="imagens/Exportacao.png" width="44" height="44" alt=""> Exportação (painel Orçamento)

Leva as cópias " - ORÇAMENTO" para o Excel no timbrado Barreto (capa e uma aba por tabela) e grava o CSV padrão do orçamento. Quantidades vão como número, com a unidade no formato da célula. Sugere a pasta 04-QUANT da disciplina.

### <img src="imagens/Conferencia.png" width="44" height="44" alt=""> Conferência (painel Conferência)

Confere se tudo o que está modelado na disciplina aparece nas tabelas que vão ao orçamento e lista o que falta por categoria e tipo. **Ver em 3D** abre a vista BE-ORC CONFERÊNCIA com as peças isoladas: fora das tabelas em vermelho, mobiliário em azul. Exporta a lista para o Excel com os IDs.

## Dados preenchidos

- **BE-AMBIENTE:** localização da peça para o orçamento (ambiente, pavimento ou grupo da regra da disciplina).
- O Quantitativo, as Tabelas e a vista 3D da Conferência alteram o modelo numa única operação: Ctrl+Z desfaz. A Exportação não altera o modelo.

Os guias A4 e mobile ainda não foram feitos: o **LEIA-ME.txt** do ZIP explica cada botão e o que testar.

[Conferir versão e integridade](versao.json)
