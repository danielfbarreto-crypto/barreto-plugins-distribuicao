# BE-ACE | Acessibilidade

[Voltar à central](../../README.md) · [Instalação](../../INSTALACAO.md) · [Ajuda](../../SUPORTE.md)

**Oito botões para modelar, quantificar e documentar piso tátil no Revit 2025 e 2026, com pyRevit.**

## Distribuição disponível

### [Baixar distribuição BE-ACE — V03](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V03)

**TESTE — Revit 2025 e 2026, sem liberação geral.** Em Assets, baixe **BE-ACE-V03.zip**. Extraia tudo e execute **BE-ACE pyRevit\INSTALAR-BE-ACE.bat**. O pacote contém os oito botões e os oito guias em A4/mobile, PDF/PPTX (32 arquivos, iguais aos da V02).

Autorização válida até **31/12/2026 às 23:59:59 (Brasília)**; depois, bloqueia até renovação administrativa. Cada clique confere a autorização pela rede ou VPN Barreto.

**Novidades da V03 (02/12/2026):** mesma extensão para Revit 2025 e 2026; nova autorização assinada; identificadores de 64 bits exigidos pelo Revit 2026; mensagens claras quando falta família; ícones conferidos no padrão Barreto. Nenhuma função foi retirada. Teste sempre em cópia do projeto: arquivo salvo no 2026 não abre no 2025.

O instalador substitui integralmente o BE-ACE anterior, com backup fora das extensões ativas e restauração em falha. Os outros plugins são preservados.

[Download direto: BE-ACE-V03.zip](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/download/BE-ACE-V03/BE-ACE-V03.zip)

[Histórico: BE-ACE V02](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V02) — correção DWG de 12/11/2026, só Revit 2025.

**Correção V02 — 12/11/2026:** resolvida a falha “Extensão do desenho inválida” ao exportar DWG com blocos vazios aninhados, preservando as entidades. Revisão funcional do exportador 2026.11.12.1, testada e aprovada pelo responsável.

[Histórico: BE-ACE V01](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V01)

## Conheça os oito botões

Confira a máscara antes de aplicar modelagem. O projetista continua responsável por conferir o resultado e as condições de acessibilidade do projeto.

### <img src="imagens/PisoAlertaPorta.png" width="44" height="44" alt=""> Piso Alerta Porta

Seleciona portas, mostra a máscara e permite inverter o lado antes de aplicar o alerta no vão útil, a 10 cm. Preserva o alerta externo de banheiros; exclui portas de elevador.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Porta%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Porta%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/PisoAlertaElevador.png" width="44" height="44" alt=""> Piso Alerta Elevador

Seleciona portas de elevador e apresenta as máscaras para conferir o lado. Aplica o alerta no vão útil, com afastamento de 25 cm.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Elevador%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Elevador%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/PisoAlertaEscada.png" width="44" height="44" alt=""> Piso Alerta Escada

Seleciona escadas e apresenta as máscaras antes e depois dos lances atendidos. Usa afastamento de 25 cm e faixa conforme o tráfego; não insere em patamares intermediários.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Escada%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Escada%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/RotaAcessivelModelagem.png" width="44" height="44" alt=""> Rota Acessível

Modela piso tátil direcional a partir das linhas de rota editáveis. Trata ramificações, mudanças de direção e alertas previstos, com prévia antes de aplicar.

[A4 PDF](manuais/A4/Guia%20-%20Rota%20Acess%C3%ADvel%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Rota%20Acess%C3%ADvel%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/UnirAlertaRota.png" width="44" height="44" alt=""> Unir Alerta à Rota

Identifica automaticamente ligações entre alertas e rotas. Mostra a prévia e aplica após confirmação, respeitando impedimentos como paredes, ambiguidades e falta de apoio.

[A4 PDF](manuais/A4/Guia%20-%20Unir%20Alerta%20%C3%A0%20Rota%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Unir%20Alerta%20%C3%A0%20Rota%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/TabelaPisoTatil.png" width="44" height="44" alt=""> Tabela Piso Tátil

Cria ou atualiza seis tabelas de Equipamento especial, filtradas somente por BE-CATEGORIA. As três de orçamento têm BE-ID e uma linha por elemento; as demais são consolidadas.

[A4 PDF](manuais/A4/Guia%20-%20Tabela%20Piso%20T%C3%A1til%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Tabela%20Piso%20T%C3%A1til%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/LimparArquivo.png" width="44" height="44" alt=""> Limpar Arquivo

Diagnostica os itens previstos para limpeza e apresenta um resumo antes de excluir. Protege a vista ativa e suas dependências. Confira a lista antes de confirmar.

[A4 PDF](manuais/A4/Guia%20-%20Limpar%20Arquivo%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Limpar%20Arquivo%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/ExportarPDFDWG.png" width="44" height="44" alt=""> Exportar PDF e DWG

Exporta pranchas selecionadas para PDF e DWG, com opções de nomes e agrupamento. Apresenta arquivos existentes antes de substituí-los; saída organizada em Acessibilidade.

[A4 PDF](manuais/A4/Guia%20-%20Exportar%20PDF%20e%20DWG%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Exportar%20PDF%20e%20DWG%20-%20V02%20-%20Mobile.pdf)

## Dados preenchidos na modelagem

- **BE-ID:** ID do próprio elemento, para rastreabilidade.
- **BE-AMBIENTE:** nome simples do pavimento, como TÉRREO ou 1º PAVIMENTO.
- **BE-INFO:** parâmetro compartilhado oculto, com “Modelado com Propriedade Intelectual Barreto Engenharia”, nos elementos criados ou atualizados pelas rotinas de modelagem.
- **Categoria:** Equipamento especial para as famílias oficiais e tabelas de piso tátil.

Os manuais desta página são os da V02: as telas e os passos não mudaram na V03. O conteúdo preserva as referências funcionais internas aprovadas. As orientações comuns desta homologação estão também no **COMECE-AQUI.txt** do ZIP. As famílias ficam na base corporativa, fora deste pacote.

[Conferir versão e integridade](versao.json)

