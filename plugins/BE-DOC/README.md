# BE-DOC | Documentação

[Voltar à central](../../README.md) · [Instalação](../../INSTALACAO.md) · [Ajuda](../../SUPORTE.md)

**Quatro botões para fechar a documentação do projeto: salvar o RVT compactado, limpar o arquivo, exportar as pranchas em PDF e DWG e diagnosticar uma prancha pesada antes de exportar. Revit 2025 e 2026, com pyRevit. Vale para todas as disciplinas.**

## Manual interativo

### [Abrir o Manual BE-DOC](https://claude.ai/artifact/7shc9XqHP6ZZUuUk8D3DLe)

Instalação passo a passo com lista para marcar, os quatro botões com prints reais e números clicáveis e dúvidas frequentes com busca.

## Distribuição disponível

### [Baixar distribuição BE-DOC - V02](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-DOC-V02)

**VERSÃO DE TESTE - Revit 2025 e 2026.** Em Assets, baixe **BE-DOC-V02.zip**. Extraia tudo e execute **BE-DOC pyRevit\INSTALAR-BE-DOC.bat** com o Revit fechado. O instalador troca somente a guia BE-DOC do seu usuário; os outros plugins são preservados. Quem tem a V01 instala por cima.

**Novo na V02:** o Exportar PDF e DWG avisa quando uma prancha está pesada, deixa o DWG dela de fora por padrão e oferece uma conferência rápida (arquivo -CONFERENCIA, que não serve para entrega).

**Antes:** tenha o pyRevit instalado (versão atual 7.1.0; o instalador BE-DOC não instala o pyRevit). Baixe [pyRevit_7.1.0.26319_signed.exe](https://github.com/pyrevitlabs/pyRevit/releases/download/v7.1.0.26319%2B1907/pyRevit_7.1.0.26319_signed.exe), que instala só para o seu usuário, sem administrador. Feche o Revit, instale, abra o Revit uma vez e feche antes de rodar o INSTALAR-BE-DOC.bat.

Cada clique confere a autorização pela rede ou VPN Barreto. Arquivo salvo no 2026 não abre no 2025.

[Download direto: BE-DOC-V02.zip](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/download/BE-DOC-V02/BE-DOC-V02.zip)

Versão anterior: [BE-DOC-V01](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-DOC-V01).

**Deu erro ou tem sugestão?** Mande o print da mensagem para Daniel Barreto pelo WhatsApp, dizendo o nome do arquivo e o botão usado. O botão do WhatsApp está no fim do [manual](https://claude.ai/artifact/7shc9XqHP6ZZUuUk8D3DLe).

## Conheça os quatro botões

### <img src="imagens/SalvarCompactado.png" width="44" height="44" alt=""> Salvar compactado (painel Documentação)

Salva o RVT com a opção Compactar do Revit, que reduz o tamanho do arquivo. Marque **Manter compactação no Salvar/Ctrl+S deste arquivo** e clique **Aplicar opção** para que todo Salvar deste arquivo, neste computador, saia compactado. Desmarque e aplique para voltar ao Salvar normal.

### <img src="imagens/LimparArquivo.png" width="44" height="44" alt=""> Limpar Arquivo (painel Documentação)

Mostra as vistas e tabelas que não estão em nenhuma prancha e quantos itens não utilizados existem. Ao confirmar, retira essa lista e roda o Limpar não utilizados até zerar. Preserva pranchas, vistas em pranchas, a vista ativa e as vistas primárias delas. Um único Ctrl+Z desfaz tudo.

### <img src="imagens/ExportarPDFDWG.png" width="44" height="44" alt=""> Exportar PDF e DWG (painel Documentação)

Marque as pranchas, escolha PDF, DWG ou ambos e confira o destino. Os arquivos vão para **Empreendimento\03-PDF** e **Empreendimento\02-DWG**, com o nome escolhido (nome da prancha ou regra).

Antes de exportar, o botão mede as pranchas marcadas. Se alguma estiver pesada, ele mostra o tamanho e o tempo estimados e a família que mais pesa, e pergunta o que fazer:
- **Pular o DWG das pesadas (padrão):** o PDF sai normal e o DWG dessas pranchas não é gerado.
- **Conferência rápida:** as famílias mais pesadas ficam escondidas só durante a exportação; o arquivo sai com **-CONFERENCIA** no nome e não serve para entrega. O modelo não muda.
- **Gerar tudo:** exporta como está; pode demorar muito e usar muita memória.

No fim, um resumo mostra o tamanho e o tempo de cada arquivo. DWG acima de 80 MB é gravado como o DWG nativo do Revit, com aviso; PDF acima de 15 MB também gera aviso.

### <img src="imagens/DiagnosticarPrancha.png" width="44" height="44" alt=""> Diagnosticar Prancha (painel Documentação)

Com uma prancha aberta, mede cada vista: elementos do modelo e dos vínculos, segmentos estimados e as famílias que mais pesam. Mostra o resultado na janela do pyRevit e grava **Diagnostico_Prancha_<número>.csv** na Área de Trabalho. Não altera o modelo. Use antes de exportar uma prancha que gerou DWG ou PDF grande.

## Dados alterados

- O Limpar Arquivo altera o modelo numa única operação: Ctrl+Z desfaz.
- O Salvar compactado grava o RVT; a opção do Ctrl+S fica guardada por arquivo e por usuário.
- O Exportar e o Diagnosticar não alteram o modelo. Na conferência rápida, o que é escondido volta ao normal no fim da exportação.

O passo a passo de cada botão está no [manual interativo](https://claude.ai/artifact/7shc9XqHP6ZZUuUk8D3DLe); o **LEIA-ME.txt** do ZIP traz o que mudou e o que testar.

[Conferir versão e integridade](versao.json)
