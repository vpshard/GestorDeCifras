# 📖 Manual de Uso — Gestor de Cifras e Repertórios (v3.4.0)

Este guia reúne o passo a passo prático para criar, importar, organizar e projetar suas cifras no Microsoft PowerPoint usando o **Gestor de Cifras e Repertórios**.

---

## 📑 Índice

1. [Primeiros Passos e Formatação Rápida](#1-primeiros-passos-e-formatação-rápida)
2. [Transposição, Capotraste e Transpose](#2-transposição-capotraste-e-transpose)
3. [Importação de Cifras (Web, PDF e ChordPro)](#3-importação-de-cifras-web-pdf-e-chordpro)
4. [Organização de Repertórios e Painel Lateral](#4-organização-de-repertórios-e-painel-lateral)
5. [Recursos ao Vivo (Tema Claro/Escuro e Dicionário de Acordes)](#5-recursos-ao-vivo-tema-claroescuro-e-dicionário-de-acordes)
6. [Exportação (PC, Celular, ChordPro e WhatsApp)](#6-exportação-pc-celular-chordpro-e-whatsapp)
7. [Configurações de Exibição e Cores (Temas Personalizáveis)](#7-configurações-de-exibição-e-cores-temas-personalizáveis)
8. [Configurações e Atualizações](#8-configurações-e-atualizações)

---

## 1. Primeiros Passos e Formatação Rápida

1. Abra uma apresentação nova ou existente no PowerPoint.
2. Acesse a aba **Gestor de Cifras** na Faixa de Opções (Ribbon) — ou abra a **Barra Flutuante** para manter as ferramentas sempre à mão.
3. Botão Colar Área cola a música já formatada ou Novo Slide para digitar música no slide.
4. Nos slides antigos, use o botão **`⚡ Tudo`**: ele padroniza automaticamente fontes, tamanhos, cores (cabeçalho, cifra, letra e refrão), alinhamento e espaçamentos do slide atual.
5. **Dica para músicas extensas:** clique em **`▥ Colunas`** para dividir a letra e os acordes em duas colunas lado a lado, evitando fontes pequenas demais na projeção.
6. **Refrão:** linhas iniciadas com o identificador configurado (padrão `*`) recebem automaticamente a cor e o destaque de refrão.

---

## 2. Transposição, Capotraste e Transpose

* **`Tom +1` / `Tom -1`:** Sobe ou desce meio tom em todos os acordes do slide atual (com suporte a `#` e `b`), preservando o alinhamento entre os acordes e as sílabas da letra.
* **`Capo` (Violão):** Adiciona ou ajusta a etiqueta visual (ex.: `CAPO 1ª (G#)`) e recalcula automaticamente o **Tom Real** sem alterar os acordes escritos no slide.
* **`Transpose` (Teclado):** Indica a transposição eletrônica do teclado (ex.: `TRANSPOSE +1 (G#)`) com cálculo automático do **Tom Real**.

---

## 3. Importação de Cifras (Web, PDF e ChordPro)

### Importar da Web
Clique em **`Importar Web`**, cole a URL da cifra e confirme. O suplemento baixa o conteúdo já formatado para o slide.

### Importar PDF Seletivo (`📄 Importar PDF`)
1. Selecione o arquivo `.pdf` desejado.
2. Informe apenas as páginas que quer extrair (exemplos: `7`, `7-8`, `2, 5-6`).
3. Confira ou ajuste o texto na **pré-visualização editável**.
4. Escolha o modo de importação:
   * **Tudo no mesmo slide** (1 música que ocupa mais de uma página).
   * **1 página por slide** (várias músicas no mesmo PDF).

### Importar ChordPro / TXT (`.cho`, `.chordpro`, `.pro`, `.crd`, `.txt`)
1. Clique em **`ChordPro / TXT`** (na Ribbon ou na Barra Flutuante).
2. Você pode selecionar **um ou vários arquivos** de uma vez.
3. Se um arquivo contiver várias músicas separadas pelas diretivas `{new_song}` ou `{ns}`, cada música será importada automaticamente em **um slide individual**.
4. Metadados como `{title:}`, `{artist:}`, `{key:}`, `{capo:}` e blocos de refrão (`{soc}` / `{eoc}`) são reconhecidos automaticamente.

---

## 4. Organização de Repertórios e Painel Lateral

### Gerenciador de Repertórios
* Monte repertórios inteiros (ex.: *Missa de Domingo*, *Grupo de Oração*, *Ensaio*) apenas **arrastando e soltando** as músicas do acervo geral — **sem duplicar slides** na apresentação.
* A busca instantânea filtra por **número do slide**, **título** ou **trecho da letra**.
* Você também pode duplicar, renomear e excluir repertórios diretamente no Gerenciador.

### Painel Lateral Integrado e Atalhos de Teclado
* Use o botão **`SL` / `AZ`** ao lado da Busca Rápida para alternar entre:
  * **`SL` (padrão):** ordem numérica dos slides.
  * **`AZ`:** ordem alfabética natural.
* **Atalhos rápidos nas listas do Painel Lateral:**
  * **`Enter`** → vai direto para o slide selecionado no editor.
  * **`Ctrl + Enter`** → inicia a apresentação/projeção a partir daquele slide.
  * Na caixa de busca, **`Enter`** ou **`↓`** move o foco diretamente para o primeiro resultado.

---

## 5. Recursos ao Vivo (Tema Claro/Escuro e Dicionário de Acordes)

### Tema Claro / Escuro em 1 Clique (`◐ Tema`)
Alterna todos os slides de fundo sólido da apresentação entre:
* **Tema Escuro:** ideal para palcos, igrejas e ambientes com pouca luz.
* **Tema Claro:** ideal para salas muito iluminadas ou projetores mais fracos.

O tema escolhido é salvo automaticamente nas propriedades do arquivo `.pptx`.

### Dicionário Rápido de Acordes (`🎸 Acorde`)
1. Selecione um acorde no texto do slide (ex.: `F#7`, `G#m7`, `C°`, `Bm7(b5)`) e clique em **`Acorde`** na Barra Flutuante ou em **`Dicionário de Acordes`** na Ribbon — ou digite qualquer acorde diretamente no pop-up.
2. Alterne entre **Violão / Guitarra** e **Teclado** (que destaca as notas que formam o acorde).
3. No modo Violão/Guitarra, use os botões **`◀` / `▶`** para navegar entre as diferentes posições disponíveis (abertas e móveis pelo Sistema CAGED).
4. Reconhece automaticamente acordes com pestana, **diminutos** (`°`, `º`, `o`, `dim7`) e **meio-diminutos** (`Ø`, `m7(b5)`).

---

## 6. Exportação (PC, Celular, ChordPro e WhatsApp)

A partir do **Gerenciador de Repertórios**, você pode exportar o repertório completo (ou slides selecionados) nos seguintes formatos:

* **PDF / PPTX (PC e Projeção):** versão completa (*Letra e Cifra*) ou limpa (*Somente Letra*), mantendo o layout horizontal original.
* **PDF Vertical (Celular / Smartphone):** formato retrato (`9:16`) com fonte grande e somente a letra, ideal para enviar aos cantores e assembleia pelo WhatsApp.
* **ChordPro (`.cho`):** exporta uma ou várias músicas (separadas por `{new_song}`) com alinhamento visual preservado pelas coordenadas reais do PowerPoint.
* **Texto para WhatsApp (`.txt`):** gera a lista numerada do repertório pronta para copiar e colar.

---

## 7. Configurações de Exibição e Cores (Temas Personalizáveis)

O suplemento permite personalizar independentemente as cores do **Tema Escuro** e do **Tema Claro** para cada arquivo `.pptx`. Todas as preferências ficam salvas nas propriedades do próprio documento.

1. Clique em **Configurações** na faixa de opções (ou na Barra Flutuante).
2. Escolha qual tema deseja editar clicando em **Tema Escuro** ou **Tema Claro**.
   - As cores padrão do **Tema Escuro** usam fundo carvão `(15, 15, 15)` para evitar o ofuscamento do preto absoluto em ambientes com pouca luz.
   - As cores padrão do **Tema Claro** usam fundo branco `(255, 255, 255)` e letras em preto `(0, 0, 0)` para máximo contraste em ambientes iluminados.
3. Clique nos quadrados coloridos para ajustar **Cifras**, **Letra Comum**, **Refrão**, **Cabeçalho** e **Cor de Fundo**.
   - As alterações são sincronizadas imediatamente em memória ao alternar entre os temas na janela.
   - O botão **Restaurar Padrão** volta às cores originais de fábrica **apenas do tema selecionado**, preservando a personalização do outro tema.
4. Escolha a ação desejada na barra inferior:
   - **Salvar Padrão:** grava as fontes e ambas as paletas na apresentação **sem fechar a janela**, exibindo a confirmação `"✓ Salvo!"`.
   - **Salvar e Aplicar no Slide Atual:** salva as configurações e formata completamente (fontes + cores) o slide selecionado.
   - **Aplicar em Todos os Slides:** solicita confirmação e aplica as cores do tema ativo em toda a apresentação de uma vez (com indicador de espera `WaitCursor`).

**Importante:** Ao alterar as cores de um tema, clique em **Aplicar em Todos os Slides** pelo menos uma vez para que os slides existentes passem a usar a nova paleta. Depois disso, o botão **Tema Claro / Escuro** fará a troca instantânea respeitando suas cores personalizadas.

**Proteção contra Perda de Configurações**
- Se você fechar a janela de **Configurações** com alterações não salvas, o suplemento perguntará se deseja **Salvar**, **Descartar** ou **Cancelar**.
- Ao salvar configurações na apresentação, o arquivo `.pptx` é marcado como modificado e, ao fechar a janela, o suplemento pode lembrá-lo de **salvar o arquivo PowerPoint em disco** para tornar as paletas permanentes.


## 8. Configurações e Atualizações

* **Configurações:** personalize fontes, tamanhos, cores (com presets prontos de **Tema Escuro** e **Tema Claro**) e identificador de refrão. As definições ficam salvas dentro da própria apresentação.
* **Atualizações Automáticas:** o suplemento verifica novas versões na inicialização e em **`Gestor de Cifras > Sobre`**, consultando diretamente as Releases oficiais do GitHub.
