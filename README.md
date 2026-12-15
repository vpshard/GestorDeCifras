# 🎸 Gestor de Cifras e Repertórios (Edição VSTO .NET)

Suplemento nativo para **Microsoft PowerPoint** desenvolvido em **C# / .NET (VSTO)** para gerenciamento de acervo musical, formatação milimétrica de cifras, transposição inteligente, organização em colunas e projeção contínua de repertórios em missas, cultos, celebrações e ensaios.

---

## ⬇️ Download e Instalação (Windows)

Compatível com **Microsoft PowerPoint 2013, 2016, 2019, 2021 e Microsoft 365** (32-bit e 64-bit):

* 👉 **[Baixar Instalador Oficial — Setup_GestorDeCifras.exe (v3.1.1)](https://github.com/vpshard/GestorDeCifras/releases/latest/download/Setup_GestorDeCifras.exe)**
* 📦 **[Ver todas as versões em Releases](https://github.com/vpshard/GestorDeCifras/releases)**

### Como instalar:
1. Baixe o arquivo **`Setup_GestorDeCifras.exe`** no link acima.
2. Execute o instalador (**não exige privilégios de Administrador**; caso o PowerPoint esteja aberto, ele será fechado automaticamente para concluir a instalação).
3. Abra o **Microsoft PowerPoint** e acesse a aba **Gestor de Cifras** na faixa de opções.

> **Nota para usuários da antiga versão VBA (`.ppam`):** O instalador detecta e remove automaticamente o suplemento legado para evitar abas duplicadas.

---

## ✨ Funcionalidades Completas

### 🎼 Transposição, Capotraste e Formatação de Cifras
* **Capotraste (Violão) e Transpose (Teclado) com Cálculo de Tom Real:** Insere etiquetas visuais de alto contraste (`CAPO 1ª (G#)` / `TRANSPOSE +1 (G#)`) no slide. Ao subir ou descer semitons, os acordes escritos permanecem intactos para facilitar a leitura do instrumentista, enquanto a casa/semitom e o **Tom Real** são recalculados automaticamente.
* **Transposição Inteligente de Acordes:** Transpõe cifras diretamente no slide preservando exatamente o alinhamento horizontal sobre as sílabas, absorvendo diferenças de largura entre acordes naturais, sustenidos (`#`) e bemóis (`b`).
* **Destaque de Refrão (`*`) com Compensação de Espaço:** Alterna o destaque em negrito e asterisco de refrão ajustando automaticamente a indentação da linha de acordes para que nenhuma cifra saia do lugar.

### 📰 Diagramação e Edição em Slides
* **Organização Automática em Colunas Lado a Lado:** Divide músicas extensas automaticamente em colunas ajustadas à largura exata do texto, sem ultrapassar a margem inferior do slide e sem separar uma linha de acordes da sua respectiva letra.
* **Quebrar e Juntar em Fluxo Contínuo:** Redistribui estrofes entre colunas e slides como um editor contínuo, mantendo a integridade dos pares acorde + letra.
* **Inserção Inteligente de QR Code:** Gera códigos QR para links de ensaio, áudio ou vídeo (YouTube, Spotify, Drive) detectando automaticamente áreas livres no slide para não sobrepor letras nem cifras.

### 📋 Acervo, Repertórios e Projeção
* **Painel Lateral Fixo (*Custom Task Pane*):** Painel acoplado diretamente à janela do PowerPoint para visualizar o repertório ativo, pesquisar rapidamente no acervo local e iniciar projeções sequenciais com duplo clique.
* **Barra Flutuante Não-Modal:** Barra compacta que acompanha o PowerPoint sem bloquear a edição, ocultando-se automaticamente durante a apresentação em tela cheia (`F5`) ou quando a janela é minimizada.
* **Restauração Automática da Janela após Projeção (`F5`):** Ao encerrar a apresentação de um repertório ou música específica, devolve automaticamente o PowerPoint ao modo normal e restaura as dimensões personalizadas da janela.

### 🌐 Importação Web e Atualizações
* **Importador Web Integrado (Microsoft Edge WebView2):** Permite buscar e importar letras cifradas diretamente da internet utilizando motor de navegação nativo embutido, evitando bloqueios de acesso e extraindo acordes com precisão.
* **Atualização Automática via GitHub Releases:** Ao abrir o PowerPoint, o suplemento verifica discretamente se há uma nova versão publicada, permitindo baixar e instalar a atualização com um clique.

---

## 📋 Histórico de Versões (Changelog)

### Versão 3.1.1 *(Atual)*
* **Capotraste e Transpose com Tom Real:** Novos botões **Capo** e **Transpose** na Ribbon e na Barra Flutuante com etiquetas visuais e recálculo automático do Tom Real.
* **Alinhamento Milimétrico:** Compensação automática ao alternar trechos de Refrão (`*`) e ajuste de largura para `#` e `b` na transposição.
* **Atualização Automática Direta:** Checagem e instalação integrada via GitHub Releases.
* **Melhorias de Interface e DPI:** Botão **Restaurar Padrão** nas Configurações, grupo *Edição & Transposição* centralizado na Ribbon e ajustes de escala em monitores de alta densidade.

### Versão 3.1.0
* Distribuição automática de músicas extensas em **Colunas** lado a lado.
* Botões **Quebrar** e **Juntar** em fluxo contínuo entre colunas.
* Geração e posicionamento inteligente de **QR Code** em áreas livres do slide.
* Atualização do Importador Web para **Edge WebView2**.
* Ocultação automática da Barra Flutuante durante o modo `F5`.

### Versão 3.0.0
* Reescrita completa para arquitetura nativa compilada **C# / .NET (VSTO)**, eliminando alertas de segurança de macros VBA.
* Novo **Painel Lateral Fixo** de repertórios e busca rápida no acervo.
* Barra Flutuante não-modal e restauração automática do modo de exibição após `F5`.
* Migração transparente com remoção automática do suplemento legado `GestorDeCifras.ppam`.

---

## 💬 Suporte, Dúvidas e Sugestões

Encontrou algum problema ou tem uma sugestão de melhoria?
* Abra uma solicitação na aba **[Issues do Projeto](https://github.com/vpshard/GestorDeCifras/issues)**

---

© 2026 **Valdemir Pereira da Silva**. Todos os direitos reservados.
