> [!IMPORTANT]
> **Projeto evoluído e unificado!** Este repositório foi arquivado para preservar histórico e estrelas.  
> Agora toda a tradução de **Final Fantasy X + Final Fantasy X-2 (+ Last Mission)** está reunida no novo instalador/atualizador open-source em **C# / .NET 8** (apenas **17,7 MB**, validação SHA-256 e atualização automática):  
> 👉 **[RodrigoBergenthal/FFX-FFX2-Launcher-PT-BR](https://github.com/RodrigoBergenthal/FFX-FFX2-Launcher-PT-BR)**

---
<h1 align="center">Final Fantasy X-2 HD Remaster — Tradução PT-BR</h1>

<p align="center">
  Projeto gratuito e não oficial de tradução em português do Brasil do
  <strong>FINAL FANTASY X-2 HD Remaster</strong> para Steam, Windows e Steam Deck / Linux.
</p>

## Download (v1.2)

| Arquivo | Descrição | Link |
|---------|-----------|------|
| **FFX2-Traducao-PTBR-Setup.exe** | Instalador Windows (recomendado) | [**Baixar**](https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases/download/v1.2/FFX2-Traducao-PTBR-Setup.exe) |
| **FFX-2-Traducao-PT-BR-v1.2.zip** | Pacote manual (Steam Deck / Linux / Windows) | [**Baixar**](https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases/download/v1.2/FFX-2-Traducao-PT-BR-v1.2.zip) |
| Todas as versões | Histórico completo | [**Releases**](https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases) |

**SHA-256 (v1.2):**
- `FFX2-Traducao-PTBR-Setup.exe`: `8cba3e529fd86b17e4ece4af89d910d3752ea1f72235e1036a1d9f3ea7233d72`
- `FFX-2-Traducao-PT-BR-v1.2.zip`: `fe2cb87b577ff263f38e5f4277ccffdb03fdc73fd7c9f49e9f32b3f3ec959266`

<p align="center">
  <a href="https://manoxande.github.io/FFX-2-Traducao-PT-BR/"><strong>Site do projeto e tutorial</strong></a>
</p>

> **Aviso:** este projeto não possui vínculo, autorização, patrocínio ou endosso da Square Enix.
> O jogo original e atualizado da Steam é obrigatório.

## Novidades da v1.2

- **Compatível com a atualização da Steam de 10/09/2026:** loader `ff10-file-loader.dll` atualizado com os novos offsets (via `ManoXande` v1.2 / PR #10 por `MarcioVinicius`), corrigindo o jogo voltando para inglês
- **Correções de texto e estabilidade:** corrigidos `"Message error!"` em falas e o travamento ao abrir o baú da casa da Dona, em Kilika
- **Busca inteligente** da pasta do jogo nas bibliotecas da Steam (registro, `libraryfolders.vdf`, varredura de discos)
- **Validação correta** do `FFX2_Data.vbf` em `data\` (layout real da instalação Steam)
- **Botão estilizado** “Buscar jogo automaticamente” no tema FFX-2 (azul oceano + borda dourada, 994×48 px)
- **Script alternativo** `scripts/instalar-windows.ps1` para instalação sem o assistente gráfico

Baixe somente pelos links acima ou pela página de [Releases](https://github.com/RodrigoBergenthal/FFX-2-Traducao-PT-BR/releases). Confira sempre o hash SHA-256 publicado na Release.

## O que está traduzido

- Roteiro e diálogos dos eventos, com cerca de 35 mil falas
- Falas, popups e tutoriais de batalha
- Menus e descrições de itens, habilidades, acessórios e Grade de Vestes
- Bestiário e telas de sistema do remaster
- DLC Last Mission
- Fonte ajustada para ã e õ nos diálogos

Alguns nomes, rótulos do menu principal e elementos com limitações técnicas permanecem em inglês. Consulte o `LEIA-ME.txt` para os detalhes.

## Como funciona

O jogo verifica a integridade de seus arquivos originais. Este pacote não substitui o arquivo `FFX2_Data.vbf`.

A tradução utiliza o [External File Loader de ffgriever](https://www.nexusmods.com/finalfantasyxx2hdremaster/mods/150), que permite carregar arquivos adicionais a partir de `data/mods`. O pacote adiciona o loader, arquivos de configuração e conteúdos traduzidos.

## Segurança e verificação

- Baixe apenas pela Release oficial deste repositório
- Confira o hash SHA-256 antes de executar
- O instalador do Windows ainda não possui assinatura digital
- Faça backup dos saves antes de instalar qualquer mod
- Consulte [`SECURITY.md`](SECURITY.md) para orientações de verificação e reporte de problemas

## Estrutura do repositório

- `docs/` — site do projeto publicado pelo GitHub Pages
- `instalador/` — código-fonte do instalador Inno Setup
- `scripts/` — utilitários de instalação e empacotamento
- `LEIA-ME.txt` — instruções completas de instalação, remoção e compatibilidade
- `arquivos-do-jogo/` — área local de empacotamento (binários não versionados)

## Licenciamento

A licença deste repositório abrange **somente o código original** criado para o site, instalador e scripts próprios.

Ela não concede direitos sobre:

- FINAL FANTASY X-2 ou materiais pertencentes à Square Enix e demais titulares
- textos, personagens, imagens, marcas e arquivos derivados do jogo
- External File Loader e outros componentes de terceiros
- a tradução como obra derivada do roteiro original

Consulte [`LICENSE`](LICENSE) e [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

## Créditos

- **External File Loader:** ffgriever
- **Terminologia:** inspirada na tradução do FFX da [Central de Traduções](https://www.centraldetraducoes.net.br/2017/04/traducao-do-final-fantasy-x-hd-remaster-pc.html)
- **Tradução PT-BR:** Carlos Alexandre de Oliveira
- **Processo de trabalho:** engenharia reversa de formatos, ferramentas de tradução assistida por inteligência artificial e revisão humana

## Aviso legal

FINAL FANTASY X-2, seus personagens, textos, imagens e marcas pertencem aos respectivos titulares. Este é um projeto de fã gratuito e não comercial. Não inclui o jogo, não vende acesso e não aceita pagamento condicionado ao download.
