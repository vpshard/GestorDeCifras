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
* **Dicionário Rápido de Acordes (Pop-up):** Exibe instantaneamente o diagrama de montagem para **Violão/Guitarra** (com múltiplas posições pelo Sistema CAGED e navegação `◀ / ▶`) e as notas no **Teclado**, com suporte a pestanas, acordes diminutos/meio-diminutos (`°`, `º`, `dim7`, `Ø`, `m7(b5)`), notação brasileira (`A4`, `D4`, `E4`, `A2`, `A9`) e leitura automática do acorde selecionado no slide.
* **Formatação Automática e Colunas:** Padroniza fontes, cores de acordes/refrão e espaçamentos com um clique (`⚡ Tudo`), além de dividir músicas extensas em colunas lado a lado (`▥ Colunas`).
* **Importação de Cifras (`.cho`, `.chordpro`, `.pro`, `.crd`, `.txt`, `.xml` e `.musicxml`):**
  * **ChordPro e Texto Estruturado:** Separa automaticamente várias músicas de um mesmo arquivo pelas diretivas `{new_song}` / `{ns}` ou `--- MUSICA ---` (1 música = 1 slide), enviando título e artista direto para o cabeçalho do slide e preservando `Tom`, `Capo` e refrões (`{soc}`/`{eoc}` ou `*`).
  * **MusicXML (`.xml` / `.musicxml`):** Converte partituras em slides com título, compositor, tom, baixos invertidos (`F/C`, `G/B`, `D/F#`) e quebra de linha automática (`<print new-system="yes"/>`).
* **Importador de PDF Seletivo (`📄 Importar PDF`):** Extrai cifras e letras diretamente de arquivos PDF escolhendo apenas as páginas desejadas (ex.: `7`, `7-8`, `2, 5-6`), com preservação do alinhamento horizontal dos acordes, pré-visualização editável e opção de importar **tudo no mesmo slide (1 música)** ou **1 página por slide (várias músicas)**.
* **Importação Direta da Web, Colar Área Inteligente e QR Code:** Baixa cifras diretamente de URLs com barra de progresso por etapas (download direto, versão de impressão, WebView2 e fallback). No botão **Colar Área**, o `NormalizadorWeb` reconstrói automaticamente cifras copiadas de sites que quebram uma palavra/sílaba ou acorde por linha. Também gera QR Codes de áudio/vídeo em áreas livres da tela.
* **Gerenciador Completo de Repertórios:** Cria, duplica, ordena (arrastar e soltar) e projeta repertórios inteiros em tela cheia sem precisar duplicar slides na apresentação.
* **Exportação Multiplataforma (PC, Celular e Formatos Abertos):**
  * **PC / Projeção (`.PDF` e `.PPTX`):** Exporta o repertório completo (`Letra e Cifra`) ou limpo (`Somente Letra`) mantendo o layout horizontal original.
  * **Celular / Smartphone (`.PDF` Vertical):** Gera um PDF em formato retrato (`9:16`) com fonte grande e somente a letra, ideal para distribuir aos cantores e assembleia via WhatsApp.
  * **ChordPro (`.CHO`):** Converte repertórios inteiros ou apenas os slides selecionados para o padrão universal ChordPro usando alinhamento visual pelas coordenadas reais do PowerPoint (`BoundLeft`/`BoundWidth`).
  * **Texto / WhatsApp (`.TXT`):** Exporta somente a lista numerada do repertório **ou** letra e cifras alinhadas com tags discretas (`--- MUSICA ---`, `Título:`, `Tom:`, `Capo:`), pronto para compartilhar e reimportar com 100% de fidelidade.

---

## 📸 Conheça a Interface

### 1. Aba Exclusiva na Faixa de Opções (Ribbon)
Acesso completo a todas as ferramentas de criação, importação (Web, PDF e Cifras `CHO / TXT / XML`), Dicionário de Acordes, Tema Claro/Escuro, transposição, formatação visual e configurações diretamente no menu do PowerPoint.

![Aba do Gestor de Cifras na Ribbon do PowerPoint](docs/images/aba_ribbon.png)

---

### 2. Barra Flutuante de Edição Rápida
Barra compacta e responsiva (com ajuste automático para diferentes monitores e escalas de DPI) organizada com cores funcionais para edição ágil durante o ensaio: `Tom +1/-1`, `Capo`, `Transpose`, `Refrão`, `Quebrar/Juntar linhas`, `Colunas`, `Cores`, `Tudo (Slide Atual)`, `Tema`, `Acorde`, `Importar Cifras`, `Importar Web` e `Importar PDF`.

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

### Novidades da v3.4.2
- **Importação de MusicXML (`.xml`, `.musicxml`):** Novo `ImportadorMusicXml` para converter partituras em slides com título, compositor, tom, baixos invertidos e quebra de linha automática (`<print new-system="yes"/>`).
- **Reconstrução de cifras da web (`NormalizadorWeb`):** Integrado ao botão **Colar Área** para reconstruir automaticamente textos copiados de sites que quebram uma palavra/sílaba ou acorde por linha.
- **Exportação aprimorada (`.CHO` e `.TXT`):** Escolha entre exportar todo o repertório ou apenas as músicas selecionadas; no `.TXT / WhatsApp`, opção entre somente títulos ou letra + cifras alinhadas com tags estruturadas (`--- MUSICA ---`, `Título:`, `Tom:`, `Capo:`) para reimportação fiel.
- **Barra de progresso na importação web:** Feedback visual de cada etapa no `ImportadorCifrasWeb` (download direto, versão de impressão, WebView2 e fallback).
- **Melhorias e correções:** Envio automático de título e artista para o cabeçalho do slide (`txtInfo`) sem sobrescrever a área de transferência, correção na leitura do cabeçalho de `.TXT` estruturado e atualização dos rótulos/tooltips da Ribbon e da barra flutuante.

* **v3.4.1:** Temas Claro e Escuro independentes e personalizáveis no `.pptx`, restauração por tema, botão **Aplicar em Todos os Slides** com `WaitCursor`, gravação segura via `CustomDocumentProperties`, detecção de alterações não salvas e dicionário ampliado (`A4`/`D4`/`E4`, `A2`, `A9`).
* **v3.4.0:** Adicionado suporte completo a **ChordPro** (importação múltipla via `{new_song}`/`{ns}` e exportação com alinhamento visual `BoundLeft`), **Dicionário Rápido de Acordes** em pop-up (Violão/Guitarra com múltiplas posições CAGED + Teclado + diminutos), **Alternância de Tema Claro/Escuro** em um clique, botão de ordenação **`SL`/`AZ`** no Painel Lateral e atualização do preset de Tema Claro.
* **v3.3.0:** Adicionado o **Importador de PDF** (com seleção de páginas, prévia editável e modo slide único ou 1 página por slide), refatoração da **Barra Flutuante** com ajuste automático de DPI e correção da verificação automática de atualizações via API do GitHub.
