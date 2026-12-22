# 🎸 Gestor de Cifras e Repertórios — Suplemento para PowerPoint (VSTO)

Transforme o Microsoft PowerPoint em uma estação completa para gerenciamento de cifras, organização de repertórios e projeção ao vivo em missas, grupos de oração e ensaios.

[![Baixar Instalador](https://img.shields.io/github/v/release/vpshard/GestorDeCifras?label=Download%20Instalador%20Windows&color=10b981&style=for-the-badge&logo=windows)](https://github.com/vpshard/GestorDeCifras/releases/latest/download/Setup_GestorDeCifras.exe)

---

## ✨ Principais Recursos

* **Transposição Inteligente (`Tom +1` / `Tom -1`):** Altera a tonalidade de toda a música instantaneamente (com suporte a `#` e `b`), mantendo o alinhamento milimétrico entre os acordes e as sílabas da letra.
* **Capotraste (Violão) e Transpose (Teclado):**
  * **Capo:** Insere a etiqueta visual (`CAPO 1ª (G#)`) e recalcula automaticamente o **Tom Real** ao subir ou descer casas, sem alterar os acordes escritos no slide.
  * **Transpose:** Indica a transposição eletrônica (`TRANSPOSE +1 (G#)`) com cálculo automático do **Tom Real**.
* **Ajuste Rápido de Contraste (Tema Claro / Escuro):** Alternância em um clique entre **Tema Escuro** (palcos e ambientes com pouca luz) e **Tema Claro** (ambientes muito iluminados) em todos os slides da apresentação, salvando o tema ativo diretamente nas propriedades do arquivo `.pptx`.
* **Dicionário Rápido de Acordes (Pop-up):** Exibe instantaneamente o diagrama de montagem para **Violão/Guitarra** (com múltiplas posições pelo Sistema CAGED e navegação `◀ / ▶`) e as notas no **Teclado**, com suporte a pestanas, acordes diminutos/meio-diminutos (`°`, `º`, `dim7`, `Ø`, `m7(b5)`) e leitura automática do acorde selecionado no slide.
* **Formatação Automática e Colunas:** Padroniza fontes, cores de acordes/refrão e espaçamentos com um clique (`⚡ Tudo`), além de dividir músicas extensas em colunas lado a lado (`▥ Colunas`).
* **Importação e Exportação ChordPro (`.cho`, `.chordpro`, `.pro`, `.crd` e `.txt`):**
  * **Importação múltipla:** Separa automaticamente várias músicas de um mesmo arquivo pelas diretivas `{new_song}` / `{ns}` (1 música = 1 slide), reconhecendo `{title:}`, `{artist:}`, `{key:}`, `{capo:}` e refrões (`{soc}`/`{eoc}`).
  * **Exportação fiel:** Converte repertórios ou slides individuais para o padrão universal ChordPro usando alinhamento visual pelas coordenadas reais do PowerPoint (`BoundLeft`/`BoundWidth`).
* **Importador de PDF Seletivo (`📄 Importar PDF`):** Extrai cifras e letras diretamente de arquivos PDF escolhendo apenas as páginas desejadas (ex.: `7`, `7-8`, `2, 5-6`), com preservação do alinhamento horizontal dos acordes, pré-visualização editável e opção de importar **tudo no mesmo slide (1 música)** ou **1 página por slide (várias músicas)**.
* **Importação Direta da Web e QR Code:** Baixa cifras diretamente de URLs já formatadas para o slide e gera QR Codes de áudio/vídeo em áreas livres da tela.
* **Gerenciador Completo de Repertórios:** Cria, duplica, ordena (arrastar e soltar) e projeta repertórios inteiros em tela cheia sem precisar duplicar slides na apresentação.
* **Exportação Multiplataforma (PC e Celular):**
  * **PC / Projeção (`.PDF` e `.PPTX`):** Exporta o repertório completo (`Letra e Cifra`) ou limpo (`Somente Letra`) mantendo o layout horizontal original.
  * **Celular / Smartphone (`.PDF` Vertical):** Gera um PDF em formato retrato (`9:16`) com fonte grande e somente a letra, ideal para distribuir aos cantores e assembleia via WhatsApp.
  * **ChordPro (`.CHO`) e WhatsApp (`.TXT`):** Exporta cifras no formato aberto ChordPro ou gera a lista numerada do repertório pronta para compartilhar.

---

## 📸 Conheça a Interface

### 1. Aba Exclusiva na Faixa de Opções (Ribbon)
Acesso completo a todas as ferramentas de criação, importação (Web, PDF e ChordPro), Dicionário de Acordes, Tema Claro/Escuro, transposição, formatação visual e configurações diretamente no menu do PowerPoint.

![Aba do Gestor de Cifras na Ribbon do PowerPoint](docs/images/aba_ribbon.png)

---

### 2. Barra Flutuante de Edição Rápida
Barra compacta e responsiva (com ajuste automático para diferentes monitores e escalas de DPI) organizada com cores funcionais para edição ágil durante o ensaio: `Tom +1/-1`, `Capo`, `Transpose`, `Refrão`, `Quebrar/Juntar linhas`, `Colunas`, `Cores`, `Tudo (Slide Atual)`, `Tema`, `Acorde`, `ChordPro / TXT`, `Importar Web` e `Importar PDF`.

![Barra Flutuante de Edição Rápida](docs/images/barra_edicao.png)

---

### 3. Painel Lateral Integrado
Permite navegar entre repertórios, buscar músicas no acervo (com botão de alternância **`SL`** ordem dos slides / **`AZ`** ordem alfabética natural) e iniciar a projeção sem sair da tela de edição do PowerPoint.

![Painel Lateral Integrado](docs/images/painel_lateral.png)

---

### 4. Gerenciador de Repertórios e Exportação
Organize o acervo geral (busca instantânea por número do slide, título ou trecho da letra), monte repertórios por arrastar e soltar e exporte para **PDF (PC ou Celular)**, **PPTX**, **ChordPro (`.CHO`)** ou **TXT**.

![Gerenciador de Repertórios](docs/images/gerenciador.png)

---

### 5. Configurações Personalizáveis
Defina fontes, tamanhos, cores de acordes, título, refrão, fundo dos slides (com presets prontos de **Tema Escuro** e **Tema Claro**) e dimensões padrão da apresentação.

![Tela de Configurações](docs/images/configuracoes.png)

---

## 💻 Requisitos e Instalação

1. **Sistema Operacional:** Windows 10 ou Windows 11.
2. **Microsoft PowerPoint:** Versões 2013, 2016, 2019, 2021, 2024 ou Microsoft 365 (Desktop).
3. Baixe o instalador [**Setup_GestorDeCifras.exe**](https://github.com/vpshard/GestorDeCifras/releases/latest/download/Setup_GestorDeCifras.exe), feche o PowerPoint e execute a instalação.
4. Ao abrir o PowerPoint, a aba **Gestor de Cifras** estará disponível no menu superior.

---

## 🔄 Atualizações Automáticas

O suplemento verifica novas versões automaticamente na inicialização e pela tela **Sobre** (`Gestor de Cifras > Sobre`), consultando diretamente a API oficial de Releases do GitHub para baixar e instalar as novidades com poucos cliques.

---

## 📋 Histórico de Versões (Últimas Releases)

### Novidades da v3.4.1
- **Temas Claro e Escuro independentes e personalizáveis:** edite e salve no próprio `.pptx` cores próprias para cada tema (`EscuroCor*` e `ClaroCor*`).
- **Restauração por tema:** o botão **Restaurar Padrão** redefine apenas o tema em edição sem apagar a personalização do outro.
- **Fluxo ágil de configuração:** botão **Salvar Padrão** mantém a janela aberta com feedback visual (`✓ Salvo!`) e novo botão **Aplicar em Todos os Slides** com cursor de espera (`WaitCursor`).
- **Alternância rápida de contraste:** o botão **Tema Claro / Escuro** faz troca direta de cores em toda a apresentação sem reclassificar texto via Regex, preservando a performance.
- **Persistência e segurança:** gravação segura via `CustomDocumentProperties` (`.Value`), detecção de alterações não salvas ao fechar a janela e aviso para salvar o arquivo `.pptx` em disco.
- **Dicionário de acordes ampliado:** suporte à notação brasileira `A4`/`D4`/`E4` (`sus4`), `A2` (`sus2`) e `A9` aberto com 2 dedos na 2ª casa (`-1, 0, 2, 2, 0, 0`).

* **v3.4.0** Adicionado suporte completo a **ChordPro** (importação múltipla via `{new_song}`/`{ns}` e exportação com alinhamento visual `BoundLeft`), **Dicionário Rápido de Acordes** em pop-up (Violão/Guitarra com múltiplas posições CAGED + Teclado + diminutos), **Alternância de Tema Claro/Escuro** em um clique, botão de ordenação **`SL`/`AZ`** no Painel Lateral e atualização do preset de Tema Claro.
* **v3.3.0:** Adicionado o **Importador de PDF** (com seleção de páginas, prévia editável e modo slide único ou 1 página por slide), refatoração da **Barra Flutuante** com ajuste automático de DPI e correção da verificação automática de atualizações via API do GitHub.
