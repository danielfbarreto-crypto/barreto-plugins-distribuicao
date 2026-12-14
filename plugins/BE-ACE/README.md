# BE-ACE | Acessibilidade

[Voltar à central](../../README.md) · [Instalação](../../INSTALACAO.md) · [Ajuda](../../SUPORTE.md)

**Dez botões para modelar, quantificar e documentar piso tátil no Revit 2025 e 2026, com pyRevit. Funcionam no modelo aberto e nos vínculos.**

## Manual interativo

### [Abrir o Manual BE-ACE](https://claude.ai/artifact/WXoSbiBPjTGzn1JcFacXMJ)

Instalação passo a passo com lista para marcar, um capítulo por botão com prints reais e números clicáveis, e dúvidas frequentes com busca.

## Distribuição disponível

### [Baixar distribuição BE-ACE — V12](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V12)

**TESTE — Revit 2025 e 2026, sem liberação geral.** Em Assets, baixe **BE-ACE-V12.zip**. Extraia tudo e execute **BE-ACE pyRevit\INSTALAR-BE-ACE.bat** com o Revit fechado. Uma instalação serve para o Revit 2025 e o 2026.

Cada clique confere a autorização pela rede ou VPN Barreto. Autorização válida até **31/12/2026 às 23:59:59 (Brasília)**.

**Novidades da V12 (14/12/2026, versão 2026.12.03.15):**

- **Rota Acessível: peça cortada no meio do trecho.** A pedido do consultor de acessibilidade, quando a sobra de um trecho é menor que metade de uma peça, a peça cortada fica no meio do trecho, entre peças inteiras. Com metade ou mais, continua junto do encontro. Vale para todos os trechos.

**Novidades da V11 (14/12/2026, versão 2026.12.03.14), que continuam na V12:**

- **Revisão completa dos 10 botões para o Python do pyRevit (IronPython 2.7):** todas as contas de divisão dão no Revit o mesmo resultado dos testes (antes, dois números inteiros podiam dar resultado arredondado sem aviso).

**Novidades da V10 (11/12/2026, versão 2026.12.03.13), que continuam na V12:**

- **Corrigido o erro "Precision not allowed in integer format specifier"** na Rota Acessível (e nos outros botões de modelagem). Aparecia quando uma medida ou área da tabela era um número inteiro, por exemplo um trecho sem peças.

**Novidades da V09 (11/12/2026, versão 2026.12.03.12), que continuam na V12:**

- **Rota Acessível começa com peça inteira depois da curva.** O direcional parte da borda do alerta do encontro; a peça cortada fica na outra ponta do trecho. O botão Inverter sentido leva o corte para a outra ponta.
- **Prévia com cor e número.** Cada faixa aparece na planta com uma cor e um número, iguais aos da coluna Nº da tabela; faixa a revisar tem contorno vermelho grosso.
- **Mostrar a revisar**, **Mostrar todas** e **Mostrar** em cada linha, nos sete botões de modelagem: a planta mostra as faixas e ESC volta para a janela do plugin.

**Novidades da V08 (11/12/2026, versão 2026.12.03.11), que continuam na V12:**

- **Rota Acessível voltou a funcionar.** A prévia parava com o aviso "Local variable 'obstacles' referenced before assignment". Corrigido e conferido no Revit 2026 e no 2025: trechos retos e em L aplicados, prévia seguinte como "Coberto" e peça apagada volta como "Apto".

**Novidades da V07 (10/12/2026, versão 2026.12.03.10), que continuam na V12:**

- **Faixa mexida à mão não trava mais o botão.** Em todos os botões de modelagem (Porta, Elevador, Escada e Rampa, Rota Acessível, Unir Alerta à Rota e Elemento Suspenso), uma faixa movida ou editada à mão só pede ação na própria linha; o resto do lote é aplicado. Faixa apagada (toda ou em parte) volta desmarcada e é refeita quando você marca a linha.
- **Elemento Suspenso refaz só o que falta**, sem duplicar as peças que ficaram.
- **Botão Mostrar** nas tabelas de Porta, Elevador, Escada e Rampa e Elemento Suspenso: leva ao item no modelo ou no vínculo. ESC volta à vista.
- **Aviso depois do Aplicar** quando alguma peça ficou fora das plantas do pavimento.
- **Vínculo com várias fases:** os ambientes são lidos fase a fase (Porta e Elevador).
- **Vestiário** só entra como prioritário se for acessível (PCD, PNE ou PMR). **Vão de reserva** quando a família da porta não desenha a folha em planta.
- **Modelo central:** o botão avisa antes de mexer se um elemento está em uso por outro usuário ou desatualizado.
- Nomes claros no Desfazer (Ctrl+Z) e registro de erro com data, versão do Revit e botão. Conferido em 10/12/2026 no Revit 2026 e no 2025, em modelos reais com vínculo.

**Novidades da V06 (09/12/2026, versão 2026.12.03.7), que continuam na V12:**

- **Não precisa mais de nível N.A.** Em todos os botões, a faixa fica no nível onde encosta: o nível do modelo aberto mais próximo da cota do piso (até 0,30 m), com qualquer nome. Sem nenhum perto, vale o mais alto abaixo do piso; numa rampa externa abaixo de todos os níveis, vale o mais baixo.
- **Piso inclinado no Piso Alerta Escada e Rampa.** Rampas modeladas como piso inclinado (5% ou mais) entram na lista como "Piso inclinado" e podem ser selecionadas junto com escadas e rampas, no modelo ou no vínculo.
- **Aplicar sempre explica.** No Piso Alerta Porta, o Aplicar fica ativo sempre que há portas na lista; se nenhuma estiver apta, o aviso mostra o motivo de cada porta em Revisar.
- Conferido no Revit 2026 em 09/12/2026 num modelo real com vínculo: portas sem erro de nível e quatro rampas do vínculo reconhecidas como piso inclinado.

**Novidades da V05 (09/12/2026, versão 2026.12.03.6), que continuam na V12:**

- **Aplicar mostra o motivo numa janela de aviso.** Antes, quando nada podia ser aplicado, o motivo ficava só numa linha vermelha pequena e parecia que o botão "não fazia nada". Vale para todos os botões com Aplicar.
- **Nada marcado:** no Piso Alerta Porta e no Elevador o aviso diz quantas portas estão aptas, em Revisar ou em Conflito, e lembra que por padrão só as prioritárias vêm marcadas.
- **Máscara atualizada:** se você mudou cor, material, largura ou lado, o aviso pede para clicar em Aplicar de novo.

**Deu erro?** Aperte **Shift + tecla do Windows + S**, arraste em volta da mensagem, abra o WhatsApp de Daniel Barreto, cole com **Ctrl + V** e envie, dizendo o nome do arquivo e o botão usado. O passo a passo está no fim do manual.

**Novidades da V04 (08/12/2026, versão 2026.12.03.5), que continuam na V12:**

- **Vínculos em todos os botões de modelagem:** portas, paredes, pisos, ambientes, escadas, rampas, elevadores, botoeiras e elementos suspensos podem estar no modelo aberto ou num vínculo carregado. As peças são sempre criadas no modelo aberto; o vínculo não é alterado.
- **Dois botões novos:** Piso Alerta Elemento Suspenso e Piso Alerta por Pontos.
- **Piso Alerta Escada e Rampa:** Tabelas 5, 6 e 7 da NBR 16537:2024, rampas com inclinação de 5% ou mais e patamares.
- **Piso Alerta Porta:** marca por padrão só as portas prioritárias (controle de acesso, entradas e sanitários acessíveis).
- **Piso Alerta Elevador:** alerta do lado da botoeira; o Unir liga a rota por esse lado.
- **Rota Acessível:** encaixe nas faixas de escada e rampa, ligação entre lances e afastamento de obstáculos.
- Conferido no Revit 2026 em 08/12/2026: autorização dos dez botões e abertura de todas as janelas num modelo real com vínculo.

O instalador substitui integralmente o BE-ACE anterior, com backup fora das extensões ativas. Os outros plugins são preservados. Teste sempre em cópia do projeto: arquivo salvo no 2026 não abre no 2025.

[Download direto: BE-ACE-V12.zip](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/download/BE-ACE-V12/BE-ACE-V12.zip)

[Histórico: BE-ACE V11](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V11) - 14/12/2026, revisão completa para o IronPython 2.7.

[Histórico: BE-ACE V10](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V10) — 11/12/2026, corrigido o erro "Precision not allowed".

[Histórico: BE-ACE V09](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V09) — 11/12/2026, peça inteira depois da curva e prévia com cor e número.

[Histórico: BE-ACE V08](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V08) — 11/12/2026, Rota Acessível voltou a funcionar.

[Histórico: BE-ACE V07](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V07) — 10/12/2026, faixa mexida à mão não trava e botão Mostrar (a Rota Acessível não funcionava nesta versão).

[Histórico: BE-ACE V06](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V06) — 09/12/2026, sem nível N.A. e piso inclinado.

[Histórico: BE-ACE V05](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V05) — 09/12/2026, aviso no Aplicar.

[Histórico: BE-ACE V04](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V04) — 08/12/2026, dez botões, modelo e vínculos.

[Histórico: BE-ACE V03](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V03) — 02/12/2026, oito botões, primeira versão para Revit 2025 e 2026.

[Histórico: BE-ACE V02](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V02) — correção DWG de 12/11/2026, só Revit 2025.

[Histórico: BE-ACE V01](https://github.com/danielfbarreto-crypto/barreto-plugins-distribuicao/releases/tag/BE-ACE-V01)

## Conheça os dez botões

Confira a máscara antes de aplicar modelagem. O projetista continua responsável por conferir o resultado e as condições de acessibilidade do projeto. O passo a passo de cada botão está no [manual interativo](https://claude.ai/artifact/WXoSbiBPjTGzn1JcFacXMJ).

### Painel Modelagem

### <img src="imagens/PisoAlertaPorta.png" width="44" height="44" alt=""> Piso Alerta Porta

Lê as portas do modelo e dos vínculos, mostra a máscara e permite inverter o lado antes de aplicar o alerta no vão útil, a 10 cm. Por padrão marca só as prioritárias: controle de acesso, entradas e sanitários acessíveis.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Porta%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Porta%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/PisoAlertaElevador.png" width="44" height="44" alt=""> Piso Alerta Elevador

Lê as portas de elevador e as botoeiras do modelo e dos vínculos. Aplica o alerta no vão útil, do lado da botoeira, com afastamento de 25 cm.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Elevador%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Elevador%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/PisoAlertaEscada.png" width="44" height="44" alt=""> Piso Alerta Escada e Rampa

Lê escadas e rampas do modelo e dos vínculos e aplica as faixas no início e no fim dos lances, conforme as Tabelas 5, 6 e 7 da NBR 16537:2024. Rampas com 5% ou mais e patamares acima de 2,10 m também recebem alerta; o botão Exigir/Dispensar resolve os casos de projeto.

[A4 PDF](manuais/A4/Guia%20-%20Piso%20Alerta%20Escada%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Piso%20Alerta%20Escada%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/PisoAlertaSuspenso.png" width="44" height="44" alt=""> Piso Alerta Elemento Suspenso — novo

Alerta sob elementos suspensos que a bengala não detecta (extintor, hidrante, bebedouro, TV e outros salientes), conforme a NBR 16537:2024, item 6.8. Seleciona no modelo, nos vínculos ou todos da vista ativa.

### <img src="imagens/PisoAlertaPontos.png" width="44" height="44" alt=""> Piso Alerta por Pontos — novo

Faixa de alerta paralela a dois pontos clicados na planta, para cancelas, catracas, balcões e outros itens sem botão próprio. Você marca o 1º e o 2º ponto e clica do lado onde a faixa vai ficar (ou escolhe os dois lados). Afastamento de 0,00 a 2,00 m e prolongamento de 0,00 a 1,00 m.

### <img src="imagens/RotaAcessivelModelagem.png" width="44" height="44" alt=""> Rota Acessível

Modela piso tátil direcional a partir das linhas de rota editáveis, inclusive sobre pisos de vínculos. Trata ramificações, mudanças de direção, encaixe nas faixas de escada e rampa e afastamento de obstáculos, com prévia antes de aplicar.

[A4 PDF](manuais/A4/Guia%20-%20Rota%20Acess%C3%ADvel%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Rota%20Acess%C3%ADvel%20-%20V02%20-%20Mobile.pdf)

### <img src="imagens/UnirAlertaRota.png" width="44" height="44" alt=""> Unir Alerta à Rota

Identifica as ligações entre alertas e rotas. Mostra a prévia e aplica após confirmação, respeitando paredes, ambiguidades e falta de apoio. No elevador, liga pelo lado da botoeira.

[A4 PDF](manuais/A4/Guia%20-%20Unir%20Alerta%20%C3%A0%20Rota%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Unir%20Alerta%20%C3%A0%20Rota%20-%20V02%20-%20Mobile.pdf)

### Painel Tabelas

### <img src="imagens/TabelaPisoTatil.png" width="44" height="44" alt=""> Tabela Piso Tátil

Cria ou atualiza seis tabelas de Equipamento especial, filtradas somente por BE-CATEGORIA. As três de orçamento têm BE-ID e uma linha por elemento; as demais são consolidadas.

[A4 PDF](manuais/A4/Guia%20-%20Tabela%20Piso%20T%C3%A1til%20-%20V02%20-%20A4.pdf) · [Mobile PDF](manuais/Mobile/Guia%20-%20Tabela%20Piso%20T%C3%A1til%20-%20V02%20-%20Mobile.pdf)

### Painel Documentação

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
- **Nível:** as peças ficam na cota medida do piso, associadas ao nível onde encostam (o mais próximo da cota do piso, qualquer nome).

Os guias em PDF desta página são os da V02: valem para os botões que já existiam, mas não mostram as opções de vínculo nem os dois botões novos. O [manual interativo](https://claude.ai/artifact/WXoSbiBPjTGzn1JcFacXMJ) está atualizado para a V12. As famílias ficam na base corporativa, fora deste pacote.

[Conferir versão e integridade](versao.json)
